# rev-basic-0

> **Dreamhack** · Reversing · `rev-basic` (Level 1)

사용자에게 문자열을 입력받아 검증 후 `Correct` 또는 `Wrong`을 출력하는 프로그램이 주어진다.
`Correct`를 출력하는 입력값을 찾아 `DH{input}` 형식으로 제출하는 문제.

## Challenge Info

| 항목 | 내용 |
|------|------|
| Platform | Dreamhack (Wargame) |
| Category | Reversing |
| Difficulty | `rev-basic-0` (Level 1) |
| Tool | IDA Free 9.5 (Hex-Rays Decompiler) |
| Flag Format | `DH{input}` |

![problem](images/01_problem.png)

## TL;DR

입력값을 하드코딩된 문자열 `"Compar3_the_str1ng"` 과 `strcmp`로 비교한다.
그 문자열이 곧 정답.

```
DH{Compar3_the_str1ng}
```

## Analysis

### 1. `main`

바이너리를 IDA로 열고 `main`을 **F5(Hex-Rays Decompiler)**로 디컴파일.

![main](images/02_main.png)

```c
int __fastcall main(int argc, const char **argv, const char **envp)
{
  char v4[256]; // 입력 버퍼

  memset(v4, 0, sizeof(v4));
  sub_140001190("Input : ", ...);          // printf
  sub_1400011F0("%256s", v4);               // scanf -> v4
  if ( (unsigned int)sub_140001000(v4) != 0 )
    puts("Correct");
  else
    puts("Wrong");
  return 0;
}
```

- `v4`에 사용자 입력을 받음
- `sub_140001000(v4)`의 반환값이 `0`이 아니면 `Correct`
- → 검증 로직은 `sub_140001000`에 존재

### 2. `sub_140001000` — 검증 함수

![strcmp](images/03_strcmp.png)

```c
_BOOL8 __fastcall sub_140001000(const char *a1)
{
  return strcmp(a1, "Compar3_the_str1ng") == 0;
}
```

- `strcmp(a1, "Compar3_the_str1ng") == 0`
- `strcmp`은 두 문자열이 **일치하면 0**을 반환
- 따라서 입력이 `"Compar3_the_str1ng"` 과 같을 때만 `true(1)`을 반환 → `main`에서 `Correct`

> 어셈블리 레벨에서는 `call strcmp` 후 반환값을 비교(ZF)해 분기하는 구조이며,
> Hex-Rays 디컴파일러가 이를 `strcmp(...) == 0` 한 줄로 복원한다.

## Solution

입력이 고정 문자열과 직접 비교되므로, 그 문자열 자체가 정답이다.

```
Input: Compar3_the_str1ng
```

> leetspeak 주의: `Compar3` (e → 3), `str1ng` (i → 1)

## Flag

```
DH{Compar3_the_str1ng}
```

## Takeaways

- IDA Hex-Rays(F5)로 어셈블리를 C 의사코드로 변환해 빠르게 분석
- `strcmp(x, "literal") == 0` 패턴 = 입력과 고정 문자열 비교 → 정답이 바이너리에 평문으로 존재
- 리버싱 기본 흐름: **파일 로드 → `main` 식별 → 검증 함수 추적 → 조건 역산**
