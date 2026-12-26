# rev-basic-4 (Reversing Basic Challenge #4)

> Dreamhack Wargame — Reversing | 도구: IDA Free
> 핵심: 입력에 **니블 스왑(nibble swap)** 변환을 건 뒤 비교 → 자기 역연산으로 복원

![correct](./images/00_correct.png)

## 1. main 분석

입력(`sub_140001220`)을 검증 함수(`sub_140001000`)에 전달, 반환값으로 Correct/Wrong.
(`sub_1400011C0`은 `"Input : "` 출력 함수 — 입력 함수와 혼동 주의)

![main](./images/01_main.png)

## 2. 검증 함수 — 니블 스왑

```c
for ( i = 0; i < 0x1C; ++i ) {   // 0x1C = 28
    if ( ((16 * input[i]) | (input[i] >> 4)) != byte_140003000[i] )
        return 0;
}
```

![check](./images/02_check.png)

- `16 * x` = `x << 4` (아래 니블 → 위로)
- `x >> 4` (위 니블 → 아래로)
- `|` → 위/아래 4비트(니블) 교환 = **니블 스왑** (예: `0xAB → 0xBA`)

## 3. 역산

니블 스왑은 **자기 역연산** (두 번 하면 원래대로, XOR과 같은 성질):
```
입력[i] = (저장값[i] << 4 | 저장값[i] >> 4) & 0xFF
```

## 4. 풀이 코드

```python
stored = [0x24,0x27,0x13,0xC6,0xC6,0x13,0x16,0xE6,0x47,0xF5,
          0x26,0x96,0x47,0xF5,0x46,0x27,0x13,0x26,0x26,0xC6,
          0x56,0xF5,0xC3,0xC3,0xF5,0xE3,0xE3,0x00]

def swap(x):
    return (x << 4 | x >> 4) & 0xFF

flag = ''.join(chr(swap(s)) for s in stored)
print("정답:", flag)
```

![solve](./images/03_solve.png)
![result](./images/04_result.png)

## 5. 정답 / 플래그

28번 중 마지막(index 27) = `0x00` 널 종단자 → 정답 27글자.
```
Br1ll1ant_bit_dr1bble_<<_>>
```
```
DH{Br1ll1ant_bit_dr1bble_<<_>>}
```

## 배운 점

- 비트 시프트(`<<` `>>`)와 니블 개념
- 니블 스왑 = 자기 역연산
- 분석 → Python 역산 코드 작성까지 직접 수행
