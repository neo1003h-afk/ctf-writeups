# rev-basic-1

> **Dreamhack** · Reversing · `rev-basic` (Level 1)

문자열을 입력받아 검증 후 `Correct` 또는 `Wrong`을 출력하는 프로그램.
`Correct`를 출력하는 입력값을 찾아 `DH{input}` 형식으로 제출.

## Challenge Info

| 항목 | 내용 |
|------|------|
| Platform | Dreamhack (Wargame) |
| Category | Reversing |
| Difficulty | `rev-basic-1` (Level 1) |
| Tool | IDA Free 9.5 (Hex-Rays Decompiler) |
| Flag Format | `DH{input}` |

## TL;DR

입력을 **한 글자씩(배열 인덱싱)** 하드코딩된 ASCII 값과 비교한다. 그 값들을 디코딩하면 정답.

```
DH{Compar3_the_ch4ract3r}
```

## Analysis

### 1. `main`

IDA로 열어 `main`을 F5로 디컴파일.

![main](images/01_main.png)

```c
sub_140001440("%256s", v4);              // 입력 받기
if ( (unsigned int)sub_140001000(v4) != 0 )
    puts("Correct");
else
    puts("Wrong");
```

- 입력을 `v4`에 받아 `sub_140001000(v4)`로 검증
- 반환값이 `0`이 아니면 `Correct` → 검증 로직은 `sub_140001000`에 존재

### 2. `sub_140001000` — 검증 함수

![array compare](images/02_array.png)

```c
_BOOL8 sub_140001000(_BYTE *a1)
{
  if ( *a1   != 67  ) return false;   // 'C'
  if ( a1[1] != 111 ) return false;   // 'o'
  if ( a1[2] != 109 ) return false;   // 'm'
  // ... 한 글자씩 ASCII 비교 ...
  if ( a1[20] == 114 )
      return a1[21] == 0;             // 널 종단 확인
  return false;
}
```

- `a1[i] != value` → 입력의 i번째 글자를 **고정 ASCII 값과 비교** (배열 인덱싱)
- 하나라도 다르면 `return false`(Wrong), 전부 일치해야 Correct
- 즉 **정답 = 각 글자가 지정된 ASCII 값인 문자열**

### 3. ASCII 디코딩

```
67 111 109 112 97 114 51 95 116 104 101 95 99 104 52 114 97 99 116 51 114
 C   o   m   p  a   r  3  _   t   h   e  _  c   h  4   r  a   c   t  3  r
```

```bash
python3 -c "print(''.join(chr(c) for c in [67,111,109,112,97,114,51,95,116,104,101,95,99,104,52,114,97,99,116,51,114]))"
# -> Compar3_the_ch4ract3r
```

## Flag

```
DH{Compar3_the_ch4ract3r}
```

![correct](images/03_correct.png)

## rev-basic-0 vs rev-basic-1

| | 검증 방식 |
|---|---|
| rev-basic-0 | `strcmp(input, "...")` — 통째 비교 |
| rev-basic-1 | `a1[i] != value` 반복 — **한 글자씩(배열 인덱싱)** |

같은 "정답 문자열 숨기기"지만 구현이 다르다.

## Takeaways

- `a1[i]` / `[base + index]` = **배열 원소 접근 패턴** → 리버싱에서 "한 글자씩 처리"로 읽는다
- 비교 대상이 코드에 평문 ASCII로 박혀 있으면, 그 값들이 곧 정답
- ASCII 디코딩은 `python3 -c "chr()"` 한 줄로 빠르게
