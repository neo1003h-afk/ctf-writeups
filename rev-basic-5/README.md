# rev-basic-5

> Dreamhack / Reversing / rev-basic-5
> 핵심 기법: **이웃 바이트 합 검증 → 널 종단자 앵커 체인 역산**

## 문제 유형
입력값의 **이웃한 두 바이트의 합**을 미리 저장된 정답값과 비교하는 체인(chain) 검증.

## 분석

검증 함수(F5)를 열면 이런 구조:

```c
for (i = 0; i < 24; i++) {        // 0x18 = 24
    if (input[i] + input[i+1] != stored[i])
        return 0;                 // Wrong
}
return 1;                         // Correct
```

즉 모든 i에 대해 `input[i] + input[i+1] == stored[i]` 를 만족해야 한다.

## 핵심 아이디어 — 체인 역산

미지수들이 서로 엮여 있어서 **앞에서부터는 못 푼다.**
하지만 문자열의 마지막 칸이 **널 종단자(0x00)** 라는 점이 열쇠다.

- `input[23] = 0` (문자열 끝 = 앵커)
- `input[i] = stored[i] - input[i+1]`  ← **뒤에서부터** 한 칸씩 역산

## 풀이 코드

```python
stored = [0xAD,0xD8,0xCB,0xCB,0x9D,0x97,0xCB,0xC4,0x92,0xA1,
          0xD2,0xD7,0xD2,0xD6,0xA8,0xA5,0xDC,0xC7,0xAD,0xA3,
          0xA1,0x98,0x4C,0x00]

inp = [0]*24
inp[23] = 0                            # 널 종단자 앵커
for i in range(22, -1, -1):
    inp[i] = (stored[i] - inp[i+1]) & 0xFF

flag = ''.join(chr(c) for c in inp if c)
print(flag)                            # All_l1fe_3nds_w1th_NULL
```

## Flag
```
DH{All_l1fe_3nds_w1th_NULL}
```

## 배운 것
- 이웃 바이트를 엮은 검증은 **고정점(널 종단자)을 앵커로 역방향 복구**한다.
- 테마가 곧 힌트: "All life ends with NULL" = 모든 문자열은 0x00으로 끝난다.
