# If

`if`, the most basic (but still surprisingly versatile!) type of control flow, is what you'll learn here.

## Further information

- [Control Flow - if expressions](https://doc.rust-lang.org/book/ch03-05-control-flow.html#if-expressions)

---

## 이론 정리

### `if`는 문이 아니라 식이다 (if1)

```rust
fn bigger(a: i32, b: i32) -> i32 {
    if a > b { a } else { b }
}
```

`if`는 값을 만든다.
실행된 분기의 마지막 식이 `if` 전체의 값이 되고,
그 `if`가 함수 본문의 마지막 식이니 반환값이 된다.

C, Java에서 `if`는 문이라 값을 만들지 못한다.
그래서 값을 고르는 용도로 삼항 연산자(`a > b ? a : b`)가 따로 있다.
Rust는 `if` 자체가 식이므로 삼항 연산자가 없다.

변수에 바로 담을 수도 있다.
이때 `if` 전체가 `let` 문의 일부라서 끝에 `;`가 붙는다.

```rust
let kind = if n % 2 == 0 { "even" } else { "odd" };
```

이 방식이 `let mut`보다 나은 이유:

```rust
// 피할 방식: 임시 값으로 초기화한 뒤 덮어쓴다
let mut kind = "";
if n % 2 == 0 { kind = "even"; } else { kind = "odd"; }

// 권장 방식: 처음부터 올바른 값으로, 불변으로
let kind = if n % 2 == 0 { "even" } else { "odd" };
```

의미 없는 초기값(`""`)이 필요 없고, 변수가 불변으로 남으며,
분기 하나에서 대입을 빠뜨리는 실수가 컴파일 에러로 잡힌다.

참고로 `bigger`와 같은 일을 하는 표준 기능이 이미 있다.
`a.max(b)` 또는 `std::cmp::max(a, b)`다.

### 조건은 반드시 `bool`

```rust
let n = 3;
// if n { }       // 에러: expected `bool`, found `i32`
if n != 0 { }     // OK
```

C나 JavaScript처럼 `0`, 빈 문자열, `null`을 거짓으로 취급하는
규칙(truthy/falsy)이 없다.
조건에는 `bool` 타입만 올 수 있으므로 비교를 직접 적어야 한다.

이 규칙 덕분에 C의 고전적인 버그 하나가 컴파일 에러가 된다.
`==`를 `=`로 잘못 쓰는 실수다.

```rust
if x = 5 { } // 에러: expected `bool`, found `()`
             // 도움말: you might have meant to compare for equality
```

Rust에서 대입식의 값은 `()`이고, `()`는 `bool`이 아니다.
C에서는 `if (x = 5)`가 "5를 대입하고, 5는 참"으로 조용히 통과한다.

문법 차이도 있다.

- **조건에 괄호가 필요 없다.**
  `if (a > b)`라고 쓰면 동작은 하지만
  `unnecessary parentheses` 경고가 난다.
- **중괄호는 생략할 수 없다.**
  분기 안의 코드가 한 줄이어도 `{ }`가 필요하다.
  C의 "중괄호 없는 if에 줄을 추가했다가 생기는 버그"가 원천적으로 없다.

### 비교 연산자와 논리 연산자

| 연산자 | 의미 |
| --- | --- |
| `==`, `!=` | 같다, 다르다 |
| `<`, `<=`, `>`, `>=` | 크기 비교 |
| `&&`, `\|\|`, `!` | 그리고, 또는, 아니다 |

**양쪽 타입이 같아야 비교할 수 있다.**
정수와 실수도 바로 비교하지 못한다.

```rust
let a = 1;
let b = 1.0;
if a == b { } // 에러: can't compare `{integer}` with `{float}`
```

**비교는 이어 쓸 수 없다.**
수학의 `a < b < c`는 `&&`로 나눠 쓴다.

```rust
if a < b < c { }      // 에러: comparison operators cannot be chained
if a < b && b < c { } // OK
```

**`&&`와 `||`는 필요한 만큼만 계산한다(단락 평가).**
왼쪽만으로 결과가 정해지면 오른쪽은 실행하지 않는다.

```mermaid
flowchart LR
    subgraph AND["A && B"]
        direction LR
        A1{"A"} -- "거짓" --> A2["결과: 거짓<br/>B는 실행 안 함"]
        A1 -- "참" --> A3{"B"}
        A3 --> A4["결과: B의 값"]
    end
    subgraph OR["A || B"]
        direction LR
        O1{"A"} -- "참" --> O2["결과: 참<br/>B는 실행 안 함"]
        O1 -- "거짓" --> O3{"B"}
        O3 --> O4["결과: B의 값"]
    end
```

이 성질을 이용해 "앞 조건이 참일 때만 안전한 검사"를 뒤에 둔다.

```rust
// v가 비어 있으면 v[0]은 패닉하지만, 앞 조건이 먼저 걸러 준다
if !v.is_empty() && v[0] > 0 { }
```

**실수는 `==`로 비교하지 않는다.**
실수는 2진수로 저장되어 0.1 같은 값을 정확히 표현하지 못한다.

```rust
let x = 0.1 + 0.2;          // 0.30000000000000004
x == 0.3;                   // false
(x - 0.3_f64).abs() < 1e-9; // true: 차이가 충분히 작은지로 비교한다
```

### 모든 분기의 타입이 같아야 한다 (if2, if3)

Rust는 실행하기 전에 모든 식의 타입을 확정한다.
`if`가 값을 만드는 이상, 어느 분기가 실행되든
그 값의 타입은 하나여야 한다.

```mermaid
flowchart TD
    A["if 식의 타입 정하기"] --> B{"else가 있는가?"}
    B -- "없다" --> C{"if 분기의 값이<br/>() 인가?"}
    C -- "예" --> D["타입: ()"]
    C -- "아니오" --> E["에러: if may be missing<br/>an else clause"]
    B -- "있다" --> F{"모든 분기의<br/>타입이 같은가?"}
    F -- "예" --> G["타입: 그 공통 타입"]
    F -- "아니오" --> H["에러: if and else have<br/>incompatible types"]
```

```rust
fn picky_eater(food: &str) -> &str {
    if food == "strawberry" {
        "Yummy!"
    } else {
        1              // 에러: expected `&str`, found integer
    }
}
```

if3의 원래 코드도 같은 문제다.
분기마다 `1`(정수), `2.0`(실수), `"Unknown"`(문자열)이 섞여 있어서
`identifier`의 타입을 하나로 정할 수 없다.

```rust
let x = if c { 1 } else { 2.0 };
// 에러: `if` and `else` have incompatible types
//       expected integer, found floating-point number
```

Python이나 JavaScript에서는 분기마다 다른 타입을 돌려줘도 실행은 된다.
대신 그 값을 쓰는 쪽에서 "지금 숫자인가 문자열인가"를 매번 확인해야 하고,
빠뜨리면 실행 중에 터진다.
Rust는 이 확인을 컴파일러가 대신 한다.

정말로 "숫자일 수도, 문자열일 수도 있는 값"이 필요하면
그 사실을 타입으로 만든다. 08_enums에서 배운다.

**예외: 값을 만들지 않는 분기.**
`return`, `panic!()`처럼 그 자리를 떠나 버리는 분기는
타입 검사에서 빠진다(never 타입 `!`).

```rust
let n: i32 = if ok { 5 } else { return; }; // else는 값을 만들지 않으니 OK
```

### `else` 없는 `if`의 값은 `()`

```rust
let x = if cond { 5 };  // 에러: `if` may be missing an `else` clause
if cond {
    println!("hi");     // 값으로 쓰지 않으면 else 없이 OK
}
```

`else`를 생략하면 조건이 거짓일 때의 값은 `()`다.
그러면 참인 분기도 `()`여야 타입이 맞는다.
그래서 **값을 만드는 `if`는 항상 `else`까지 써야 한다**.
`else if`로 끝나는 것도 안 된다. 마지막은 반드시 `else`다.

### `else if` 체인의 실제 구조

`else if`는 별도 문법이 아니라 **`else` 안에 `if`가 들어 있는 것**이다.

```rust
if a {
    1
} else if b {
    2
} else {
    3
}

// 위는 아래와 같다
if a {
    1
} else {
    if b { 2 } else { 3 }
}
```

그래서 위에서부터 차례로 검사하고, **처음 참인 분기 하나만** 실행한다.

```mermaid
flowchart TD
    A{"animal == crab ?"} -- "참" --> R1["1"]
    A -- "거짓" --> B{"animal == gopher ?"}
    B -- "참" --> R2["2"]
    B -- "거짓" --> C{"animal == snake ?"}
    C -- "참" --> R3["3"]
    C -- "거짓" --> R4["4 (else)"]
```

순서가 의미를 가진다는 점에 주의한다.
조건이 겹치면 먼저 적은 쪽이 이긴다.

```rust
if score >= 60 {
    "pass"
} else if score >= 90 {
    "excellent" // 절대 실행되지 않는다. 90 이상은 위에서 이미 걸린다
} else {
    "fail"
}
```

컴파일러는 이런 논리 오류를 잡아 주지 않는다.
좁은 조건을 먼저, 넓은 조건을 나중에 둔다.

### `if`의 한계와 `match`

if3은 문자열을 숫자 코드(`1`, `2`, `3`)로 바꿨다가 다시 비교한다.
이 방식의 문제:

- 숫자에 의미가 없다. `2`가 무엇인지 코드를 따라가야 안다.
- 두 `if` 체인이 숫자로만 연결돼 있어서,
  한쪽만 고치면 조용히 어긋난다.
- 새 동물을 추가할 때 한 곳을 빠뜨려도 컴파일러가 모른다.

실제 Rust 코드에서는 `enum`과 `match`로 쓴다.

```rust
enum Habitat { Beach, Burrow, Desert, Unknown }

let habitat = match animal {
    "crab" => Habitat::Beach,
    "gopher" => Habitat::Burrow,
    "snake" => Habitat::Desert,
    _ => Habitat::Unknown,
};
```

| | `if` / `else if` | `match` |
| --- | --- | --- |
| 조건 | 임의의 `bool` 식 | 값 하나를 패턴과 대조 |
| 빠진 경우 검사 | 없음 | 있음 (컴파일 에러) |
| 어울리는 곳 | 조건이 한두 개, 서로 다른 조건 | 한 값의 여러 경우 나누기 |

`match`는 모든 경우를 다뤘는지 컴파일러가 확인한다.
`enum`에 새 종류를 추가하면, 그것을 처리하지 않은 `match`가
전부 컴파일 에러로 드러난다.

범위와 추가 조건도 쓸 수 있다.

```rust
match score {
    90..=100 => "A",
    80..=89 => "B",
    s if s < 80 => "C", // 가드: 패턴에 조건을 덧붙인다
    _ => "?",
}
```

### 미리 보기: `if let`

`if`의 조건 자리에 패턴을 쓸 수도 있다.
"값이 이 모양일 때만, 안의 값을 꺼내서 실행"한다.
12_options에서 본격적으로 쓴다.

```rust
let opt = Some(3);

if let Some(n) = opt {
    println!("{n}"); // 값이 있을 때만 실행되고, n으로 꺼내 쓴다
}
```

### 문자열 비교

`food == "strawberry"`처럼 `&str`은 `==`로 **내용**을 비교한다.
Java는 `==`가 주소를 비교하기 때문에 `equals()`를 써야 하지만,
Rust에는 그런 함정이 없다.

`==`가 무엇을 하는지는 `PartialEq` 트레이트가 정한다.
타입마다 "같다"의 의미를 직접 정의할 수 있고,
직접 만든 타입은 `#[derive(PartialEq)]`를 붙여야 `==`를 쓸 수 있다.

크기 비교(`<`, `>`)는 사전 순서가 아니라 **바이트 값 순서**다.
대문자가 소문자보다 앞선다.

```rust
"apple" < "banana"; // true
"Zebra" < "apple";  // true: 'Z'(90)가 'a'(97)보다 작다
```

### 미리 보기: 반환 타입 `&str`에 숨은 것

```rust
fn picky_eater(food: &str) -> &str { ... }
```

이 함수가 돌려주는 `"Yummy!"`는 프로그램에 박혀 있는 문자열이라
프로그램이 끝날 때까지 살아 있다.
그런데 시그니처는 그 사실을 말하지 않는다.
참조를 하나 받아 참조를 돌려주는 함수는
"반환값이 인자에서 나왔다"고 컴파일러가 가정한다.

그래서 아래 코드는 실제로는 문제가 없는데도 거부된다.

```rust
let reply;
{
    let food = String::from("potato");
    reply = picky_eater(&food);
}                    // food가 여기서 사라진다
println!("{reply}"); // 에러: `food` does not live long enough
```

반환 타입을 `&'static str`로 적으면
"인자와 무관하게 항상 유효한 문자열"이라는 뜻이 되어 통과한다.
시그니처가 계약이라는 말의 또 다른 예다.
컴파일러는 본문이 아니라 시그니처만 보고 호출하는 쪽을 검사한다.
16_lifetimes에서 자세히 다룬다.

### clippy가 알려 주는 `if` 습관

```rust
if is_ready == true { }               // → if is_ready { }
let ok = if x > 0 { true } else { false }; // → let ok = x > 0;
```

비교식은 그 자체로 `bool` 값이다.
`true`와 다시 비교하거나 `if`로 감쌀 필요가 없다.
