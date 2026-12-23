# rev-basic-2 (Reversing Basic Challenge #2)

> Dreamhack Wargame — Reversing | 도구: IDA Free (정적 분석)

입력 문자열을 정해진 방식으로 검증해 `Correct` / `Wrong`을 출력하는 바이너리.
`Correct`를 출력하는 입력값(정답)을 찾아 `DH{정답}` 형식으로 인증한다.

![problem](./images/00_problem.png)

## 1. main 분석

- `scanf("%256s", v4)`로 입력을 받아 검증 함수 `sub_140001000`에 전달
- 반환값이 참이면 `Correct`, 거짓이면 `Wrong`

![main graph](./images/01_main_graph.png)

```c
memset(v4, 0, sizeof(v4));
sub_1400011B0("Input : ");       // 출력
sub_140001210("%256s", v4);      // 입력
if ( sub_140001000(v4) != 0 )    // 검증 함수
    puts("Correct");
else
    puts("Wrong");
```

![main decompile](./images/02_main_decompile.png)

핵심은 검증 함수 `sub_140001000`.

## 2. 검증 함수 분석 — for + 배열 비교

```c
__int64 __fastcall sub_140001000(__int64 a1) {
    int i;
    for ( i = 0; (unsigned __int64)i < 0x12; ++i ) {
        if ( *(_DWORD *)&aC[4 * i] != *(unsigned __int8 *)(a1 + i) )
            return 0;              // 하나라도 다르면 실패
    }
    return 1;                      // 전부 같으면 성공
}
```

- `0x12` = 18번 반복
- `a1[i]` = 입력 문자 1개
- `aC[4*i]` = 미리 저장된 정답 배열 (4바이트 간격)
- **입력을 저장된 배열과 한 글자씩 비교**하는 구조

![check decompile](./images/03_check_decompile.png)

`[base + index*4]` 배열 접근 패턴. (godbolt로 학습한 for+배열 패턴과 동일)

## 3. 정답 데이터 (aC 배열)

`.data` 영역의 `aC`를 확인하면 각 글자가 `db 'X',0` + `align 4`로 **4바이트씩** 저장돼 있다. (코드의 `4*i`와 일치)

```
aC db 'C',0 / aO db 'o',0 / aM db 'm',0 / aP db 'p',0 / a4 db '4',0
aR db 'r',0 / aE db 'e',0 / '_' / aT db 't',0 / 'h' / 'e' / '_'
aA db 'a',0 / aR db 'r',0 / aR db 'r',0 / a4 db '4',0 / aY db 'y',0
```

→ `C o m p 4 r e _ t h e _ a r r 4 y`

## 4. 함정 — 글자 17개 vs 루프 18번

데이터는 17글자인데 루프는 18번(`i < 0x12`)이다. 왜 통과될까?

- 입력은 `scanf("%256s")` → 끝에 **널 종단자 `\0`(값 0)** 자동 부착
- 18번째(`aC[17]`)는 `align`으로 생긴 **패딩 0**
- 즉 입력의 널 종단자(0) == 데이터 패딩(0) → 통과

> F5 코드의 `0x12`만 믿지 말고 `.data`를 직접 확인해야 보이는 트릭.

## 5. 정답 / 플래그

```
Comp4re_the_arr4y   (= "Compare the array" leet)
```

```
DH{Comp4re_the_arr4y}
```

![correct](./images/04_correct.png)

## 배운 점

- 디컴파일의 반복 횟수와 실제 데이터 개수가 다를 수 있다 → `.data` 직접 확인
- `align` 패딩 + 널 종단자가 맞물리는 검증 트릭
- for + 배열 패턴을 어셈블리에서 즉시 식별
