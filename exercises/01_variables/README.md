# Variables

In Rust, variables are immutable by default.
When a variable is immutable, once a value is bound to a name, you can't change that value.
You can make them mutable by adding `mut` in front of the variable name.

## Further information

- [Variables and Mutability](https://doc.rust-lang.org/book/ch03-01-variables-and-mutability.html)

---

## 이론 정리

### 한눈에 보기: 무엇으로 선언할까

```mermaid
flowchart TD
    A{"값이 컴파일 시점에<br/>정해지는가?"}
    A -- "아니오" --> B{"선언한 뒤<br/>값을 바꾸는가?"}
    A -- "예" --> C{"고정된 메모리 주소나<br/>전역 가변 상태가 필요한가?"}
    B -- "아니오" --> D["let"]
    B -- "같은 타입으로 여러 번" --> E["let mut"]
    B -- "한 번 변환, 타입이 바뀜" --> F["let 으로 섀도잉"]
    C -- "아니오" --> G["const"]
    C -- "예" --> H["static"]
```

### `let`: 값에 이름 붙이기 (variables1)

Rust에서 변수는 `let`으로만 만든다.
`x = 5;`처럼 `let` 없이 쓰면 "새 변수 선언"이 아니라
"기존 변수에 대입"으로 해석되므로, `x`가 없으면 에러가 난다.
Python처럼 대입이 곧 선언인 언어와 다른 점이다.
덕분에 변수 이름에 오타를 내면 새 변수가 조용히 생기는 대신 에러가 난다.

Rust 문서는 "변수를 만든다" 대신
**값을 이름에 바인딩(bind)한다**는 표현을 쓴다.
값이 먼저 있고, 이름은 그 값을 가리키는 꼬리표라는 관점이다.
이 관점은 뒤에서 소유권(값의 주인이 누구인가)을 배울 때 그대로 이어진다.

`let`의 왼쪽은 사실 이름이 아니라 **패턴**이다.
그래서 값을 풀어서 여러 이름에 한꺼번에 바인딩할 수 있다.

```rust
let (a, b) = (1, "two"); // a = 1, b = "two"
```

### 초기화 전에는 읽을 수 없다 (variables2)

```rust
let x: i32;
// println!("{x}"); // 에러: used binding `x` isn't initialized
x = 10;             // 선언 후 한 번 초기화하는 것은 mut 없이도 가능
println!("{x}");
```

C에서는 초기화하지 않은 변수를 읽으면 메모리에 남아 있던 쓰레기 값이 나온다.
Rust는 이것을 컴파일 시점에 막는다.
컴파일러가 실행 경로를 모두 따라가면서
**읽는 지점에 도달하는 모든 경로에서 값이 들어갔는지** 확인한다.

```mermaid
flowchart TD
    A["let x: i32;"] --> B{"조건"}
    B -- "참" --> C["x = 1;"]
    B -- "거짓" --> D["대입 없음"]
    C --> E["println!(x)"]
    D --> E
    E --> F["에러: 거짓 경로에서는<br/>x에 값이 없다"]
```

```rust
let x: i32;
if condition {
    x = 1;
}
println!("{x}"); // 에러: used binding `x` is possibly-uninitialized
```

`else`에서도 대입하면 모든 경로가 채워져서 통과한다.
다만 이런 경우에는 `let x = if condition { 1 } else { 2 };`가 더 Rust답다.

### 타입 추론과 타입 표기 (variables3)

`let x = 5;`처럼 타입을 생략하면 컴파일러가 추론한다.
추론은 선언 줄만 보지 않고 **함수 본문 전체**를 본다.

```rust
fn takes_u8(_: u8) {}

let x = 5;
takes_u8(x);    // 이 줄 때문에 x는 u8로 확정된다 (크기 1바이트)

let y = 5;      // 아무 단서가 없다 → 기본값 i32 (크기 4바이트)
```

컴파일러는 `5`를 처음에 "아직 정해지지 않은 정수"로 둔다.
에러 메시지에서 이 상태가 `{integer}`로 보인다.

```rust
let x = 5;
x.pow(2); // 에러: can't call method `pow` on ambiguous numeric type `{integer}`
```

메서드를 찾으려면 타입이 먼저 확정돼야 하는데,
아직 `{integer}` 상태라서 생기는 에러다.
`let x: i32 = 5;`나 `5_i32`처럼 타입을 적어 주면 해결된다.

| 값 | 단서가 없을 때 기본 타입 |
| --- | --- |
| 정수 `5` | `i32` |
| 실수 `5.0` | `f64` |

타입을 적는 방법은 두 가지다.

```rust
let a: u8 = 5;        // 이름 뒤에 표기
let b = 5u8;          // 리터럴 뒤에 접미사
let c = 1_000_000;    // _ 는 읽기용 구분자 (값에 영향 없음)
let d = 0xff;         // 16진수 255
let e = 0b1010;       // 2진수 10
```

### 정수 타입과 오버플로

| 타입 | 크기 | 범위 |
| --- | --- | --- |
| `i8` / `u8` | 1바이트 | -128 ~ 127 / 0 ~ 255 |
| `i16` / `u16` | 2바이트 | 약 ±3만 / 0 ~ 65,535 |
| `i32` / `u32` | 4바이트 | 약 ±21억 / 0 ~ 약 42억 |
| `i64` / `u64` | 8바이트 | 약 ±922경 / 0 ~ 약 1,844경 |
| `i128` / `u128` | 16바이트 | 매우 큼 |
| `isize` / `usize` | 포인터 크기 | 64비트 컴퓨터에서는 `i64` / `u64`와 같음 |

- `i`는 부호 있음(signed), `u`는 부호 없음(unsigned)이다.
- 인덱스와 길이는 항상 `usize`다.
- 무엇을 쓸지 모르겠으면 `i32`가 기본 선택이다.

**숫자 타입끼리 자동으로 변환되지 않는다.**
`i32`를 `i64` 자리에 넣는 것처럼 손실이 없는 경우도 직접 적어야 한다.

```rust
let x: i32 = 5;
// let y: i64 = x;     // 에러: expected `i64`, found `i32`
let y: i64 = x.into(); // 손실 없는 변환
let z = 300_i32 as u8; // as는 넘치는 비트를 잘라 낸다 → 44
```

범위를 넘으면 어떻게 될까. 세 가지 경우가 있다.

| 상황 | 결과 |
| --- | --- |
| 리터럴이 범위를 넘음 (`let x: u8 = 256;`) | 컴파일 에러 |
| 실행 중 연산이 넘침, 디버그 빌드 | 패닉 (`attempt to add with overflow`) |
| 실행 중 연산이 넘침, 릴리스 빌드 | 조용히 한 바퀴 돎 (255 + 1 → 0) |

릴리스에서 검사를 빼는 이유는 속도다.
넘칠 수 있는 연산이라면 의도를 드러내는 메서드를 쓴다.

```rust
let n: u8 = 255;
n.checked_add(1);    // None      넘치면 None
n.wrapping_add(1);   // 0         한 바퀴 돎
n.saturating_add(1); // 255       최댓값에서 멈춤
```

### 불변이 기본, 바꾸려면 `mut` (variables4)

```rust
let x = 3;
// x = 5;     // 에러: cannot assign twice to immutable variable `x`
let mut y = 3;
y = 5;        // OK
```

기본이 불변인 이유:

- **읽기 쉬워진다**: `mut`가 없는 변수는 선언 이후 값이 바뀌지 않는다.
  코드 어디에서 바뀌는지 찾을 필요가 없다.
- **의도가 드러난다**: `mut`가 붙은 변수만 "이 값은 바뀐다"는 신호가 된다.
  `mut`를 붙이고 한 번도 바꾸지 않으면
  `variable does not need to be mutable` 경고가 난다.
- **동시성의 기반이다**: 바뀌지 않는 값은 여러 스레드가 동시에 읽어도 안전하다.
  뒤에 배울 빌림 규칙("불변 참조는 여러 개, 가변 참조는 하나")도
  가변성을 명시적으로 구분하는 데서 출발한다.

`mut`는 **값이 아니라 바인딩(이름)의 속성**이다.
같은 값이라도 어떤 이름으로 잡느냐에 따라 바꿀 수 있는지가 달라진다.

```rust
let y = 1;
let mut z = y; // 값을 새 이름 z로 옮기면서 가변으로 잡는다
z += 1;        // z = 2
```

### 섀도잉: 같은 이름으로 새 변수 만들기 (variables5)

```rust
let number = "T-H-R-E-E"; // &str
let number = 3;           // i32: 앞의 number를 가리는 새 변수
```

두 번째 `let`은 기존 변수를 수정하지 않고 **같은 이름의 새 변수**를 만든다.
이전 변수는 가려져서(shadowed) 이 이름으로는 더 이상 접근할 수 없다.

```mermaid
flowchart LR
    subgraph M["let mut x = 1; x = 2;"]
        direction TB
        M1["x 자리 하나"] -- "값만 교체" --> M2["1 → 2"]
    end
    subgraph S["let x = 1; let x = 2;"]
        direction TB
        S1["첫 번째 x 자리: 1<br/>(가려짐, 아직 존재)"]
        S2["두 번째 x 자리: 2<br/>(이름 x가 가리킴)"]
    end
```

| | `mut` | 섀도잉 |
| --- | --- | --- |
| 변수 개수 | 하나를 수정 | 새로 하나 더 생성 |
| 타입 변경 | 불가 | 가능 |
| 이후 불변성 | 계속 가변 | 새 변수도 기본 불변 |

타입을 바꾸려고 `mut`를 쓰면 에러가 난다.

```rust
let mut t = "   ";
t = t.len(); // 에러: expected `&str`, found `usize`
```

섀도잉은 **같은 의미의 값을 다른 형태로 변환**할 때 주로 쓴다.
`input_str`, `input_num`처럼 이름을 늘리지 않아도 되고,
변환이 끝난 뒤에는 다시 불변이 되어 실수로 바꿀 일이 없다.

```rust
let input = "42";
let input: i32 = input.parse().unwrap();
```

섀도잉은 블록 `{ }` 범위를 따른다.
안쪽 블록에서 가린 이름은 블록이 끝나면 바깥 변수로 돌아온다.

```rust
let x = 1;
{
    let x = x * 10;
    println!("{x}"); // 10
}
println!("{x}");     // 1
```

**가려진 값은 바로 사라지지 않는다.**
이름으로 접근할 수 없을 뿐, 값 자체는 스코프가 끝날 때까지 살아 있다.
파일이나 잠금처럼 "해제 시점"이 중요한 값을 섀도잉할 때 알아 둘 점이다.

### 스코프와 해제 순서

변수는 선언된 블록이 끝나면 사라지고,
**선언한 순서의 반대로** 해제된다.
나중에 만든 것이 먼저 만든 것을 참조할 수 있기 때문이다.

```rust
{
    let a = ...; // 1번째로 생성
    let b = ...; // 2번째로 생성
}                // b 해제 → a 해제
```

값이 사라질 때 자동으로 정리 코드가 실행되는 것이 Rust 메모리 관리의 핵심이다.
가비지 컬렉터도 `free()`도 없이, 스코프만으로 해제 시점이 정해진다.

### `const`: 컴파일 시점 상수 (variables6)

```rust
const MAX_POINTS: u32 = 100_000;
const SECS_PER_DAY: u32 = 60 * 60 * 24; // 컴파일할 때 계산된다 → 86400
```

- **타입 표기가 필수다.**
  `const`는 함수 시그니처처럼 **아이템**이다
  (모듈 수준에 선언하는 것: `fn`, `struct`, `const`, `static` 등).
  여러 함수와 다른 모듈에서 쓰이므로,
  사용처를 보고 추론하지 않고 선언만 보고 타입이 확정되어야 한다.
- **값은 컴파일 시점에 계산할 수 있어야 한다.**
  실행 중에 정해지는 값을 넣으면
  `attempt to use a non-constant value in a constant` 에러가 난다.
- **사용처에 값이 그대로 박힌다.**
  메모리의 한 자리를 차지하는 변수가 아니라 이름 붙은 값이다.
- **이름은 `SCREAMING_SNAKE_CASE`**로 쓴다. 다르게 쓰면 경고가 난다.

함수 호출은 원래 상수식에 쓸 수 없지만,
`const fn`으로 선언한 함수는 컴파일 시점에 실행할 수 있다.

```rust
const fn square(n: u32) -> u32 {
    n * n
}
const AREA: u32 = square(12); // 컴파일할 때 144로 계산된다
```

`const`는 배열 길이처럼 **컴파일 시점에 값이 필요한 자리**에도 쓸 수 있다.
`let` 변수로는 안 된다.

```rust
const N: usize = 3;
let arr = [0; N]; // 길이 3인 배열
```

### `let` / `const` / `static` 비교

| | `let` | `const` | `static` |
| --- | --- | --- | --- |
| 타입 표기 | 생략 가능 | 필수 | 필수 |
| 선언 위치 | 함수 안 | 어디든 (전역 포함) | 어디든 (전역 포함) |
| 값 결정 시점 | 실행 중 | 컴파일 시점 | 컴파일 시점 |
| 메모리 | 스택 | 사용처마다 값이 박힘 | 프로그램 전체에서 한 자리 |
| 수명 | 스코프가 끝날 때까지 | 해당 없음 | 프로그램이 끝날 때까지 |
| 가변 | `mut` | 불가 | `static mut` (`unsafe`) |

대부분의 전역 상수는 `const`로 충분하다.
`static`은 고정된 주소가 필요하거나 전역 상태가 필요할 때 쓴다.

`static mut`을 읽고 쓰려면 `unsafe`가 필요하다.
여러 스레드가 동시에 바꾸면 데이터 경쟁이 생기는데,
컴파일러가 이를 막아 줄 수 없기 때문이다.
전역 카운터 같은 것은 `unsafe` 없이 원자적 타입으로 만든다.

```rust
use std::sync::atomic::{AtomicU32, Ordering};

static COUNTER: AtomicU32 = AtomicU32::new(0);

COUNTER.fetch_add(1, Ordering::Relaxed); // mut 없이 안전하게 증가
```

### 사용하지 않는 변수: `_x`와 `_`의 차이

선언만 하고 쓰지 않으면 `unused variable` 경고가 난다.
일부러 안 쓰는 변수는 이름 앞에 `_`를 붙여 경고를 끈다.

그런데 `_x`와 `_`는 동작이 다르다.

| | `let _x = 값;` | `let _ = 값;` |
| --- | --- | --- |
| 바인딩 | 한다 | 하지 않는다 |
| 값이 사라지는 시점 | 스코프가 끝날 때 | 그 줄에서 즉시 |

지금은 차이가 드러나지 않지만,
잠금(`Mutex`)처럼 "살아 있는 동안 효과가 유지되는" 값에서는 중요하다.
`let _ = lock();`은 잠그자마자 풀어 버린다.
