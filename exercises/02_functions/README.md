# Functions

Here, you'll learn how to write functions and how the Rust compiler can help you debug errors even
in more complex code.

## Further information

- [How Functions Work](https://doc.rust-lang.org/book/ch03-03-how-functions-work.html)

---

## 이론 정리

### 함수의 구조

```text
fn sale_price(price: i64) -> i64 {      ← 시그니처: 이름, 매개변수, 반환 타입
    if is_even(price) {                  ┐
        price - 10                       │
    } else {                             │ 본문: 블록 식
        price - 3                        │
    }                                    ┘
}
```

- **시그니처**는 함수 바깥과 맺는 계약이다. 타입을 전부 직접 적는다.
- **본문**은 구현이다. 안에서는 타입 추론이 동작한다.

호출하는 쪽은 시그니처만 보고, 본문은 시그니처만 지키면 된다.
이 분리 덕분에 본문을 고쳐도 호출하는 코드가 깨지지 않는다.

### 함수 정의와 위치 (functions1)

```rust
fn main() {
    call_me(); // 아래에 정의된 함수를 호출해도 된다
}

fn call_me() {
    println!("Hello");
}
```

- 함수 이름은 `snake_case`로 쓴다.
- **정의 위치는 상관없다.**
  함수는 아이템이라, 컴파일러가 파일 안의 아이템을 모두 파악한 뒤에
  호출을 연결한다.
  C는 파일을 위에서 아래로 한 번만 읽던 구조라
  호출하기 전에 선언(프로토타입)이 필요하고, 그래서 헤더 파일이 있다.
  Rust에는 헤더가 없고 시그니처가 선언과 정의를 겸한다.
- 반환 타입을 생략하면 `()`(유닛 타입)를 반환한다.
  `fn call_me() -> ()`와 같다.

함수 안에 함수를 정의할 수도 있다.
다만 안쪽 함수는 바깥 함수의 지역 변수를 쓸 수 없다.
위치만 안쪽일 뿐 독립된 아이템이기 때문이다.

```rust
fn main() {
    let n = 3;
    fn inner() -> i32 {
        n + 1 // 에러: can't capture dynamic environment in a fn item
    }
}
```

주변 변수를 가져다 쓰려면 **클로저**를 쓴다(18_iterators에서 자주 나온다).

```rust
let k = 10;
let add_k = |x: i32| x + k; // k를 붙잡는다
add_k(1);                   // 11
```

### 매개변수에는 타입이 필수 (functions2)

```rust
fn call_me(num: u8) {
    for i in 0..num {
        println!("Ring! Call number {}", i + 1);
    }
}
```

`let`과 달리 매개변수 타입은 생략할 수 없다.
`fn call_me(num)`이라고 쓰면 문법 에러가 난다.
Rust가 시그니처의 타입을 추론하지 않는 데는 이유가 있다.

- **에러 위치가 정확해진다.**
  시그니처가 고정돼 있으니 호출하는 쪽이 틀렸는지 본문이 틀렸는지 바로 안다.
  전체를 추론하는 언어에서는 한 군데 실수가 엉뚱한 곳의 에러로 나타난다.
- **계약이 실수로 바뀌지 않는다.**
  본문을 고쳤는데 함수의 타입이 따라 바뀌어
  호출하는 코드가 전부 깨지는 일이 없다.
- **문서가 된다.** 본문을 읽지 않고도 무엇을 받고 무엇을 돌려주는지 안다.

타입 선택이 곧 허용하는 값의 범위다.
횟수처럼 음수가 될 수 없는 값을 부호 없는 정수로 받으면
"음수 횟수"라는 잘못된 상태가 아예 표현되지 않는다.
이때 `u8`은 0~255라서 `call_me(256)`은 컴파일 에러가 난다.

`0..num`은 **범위(range)** 다. 끝 값을 포함하지 않는다.

```rust
for i in 0..3 { }  // 0, 1, 2
for i in 0..=3 { } // 0, 1, 2, 3
```

### 인자는 값으로 전달된다

함수를 호출하면 인자 값이 매개변수로 **복사**되어 들어간다.
함수 안에서 매개변수를 바꿔도 호출한 쪽의 변수는 그대로다.

```rust
fn change(mut n: i32) { // mut: 함수 안에서 n을 바꿀 수 있다
    n += 1;
    println!("안: {n}"); // 6
}

let v = 5;
change(v);
println!("밖: {v}");     // 5
```

매개변수의 `mut`는 시그니처의 일부가 아니다.
함수 안에서 그 이름을 가변으로 잡겠다는 뜻일 뿐,
호출하는 쪽에는 아무 영향이 없다.

정수처럼 작은 값은 복사되지만, `String`이나 `Vec` 같은 값은
복사 대신 **소유권이 이동**한다.
06_move_semantics의 주제다.

인자가 여러 개면 **왼쪽부터 차례로** 계산한 뒤 호출한다.

```rust
add(a(), b()); // a() 실행 → b() 실행 → add 실행
```

### 호출은 정확히 맞아야 한다 (functions3)

```rust
call_me(5);
```

인자 개수와 타입이 시그니처와 정확히 같아야 한다.

```rust
fn add(a: i32, b: i32) -> i32 { a + b }

add(1);
// 에러: this function takes 2 arguments but 1 argument was supplied

add(1, 2.0);
// 에러: expected `i32`, found floating-point number
```

Rust 함수에 **없는 것** 세 가지와 대신 쓰는 방법:

| 없는 것 | 대신 쓰는 것 |
| --- | --- |
| 기본 인자 | 이름이 다른 함수, `Option` 인자, 빌더 패턴 |
| 오버로딩 (같은 이름, 다른 시그니처) | 이름이 다른 함수, 제네릭과 트레이트 |
| 가변 인자 | 슬라이스 `&[T]`, 매크로 |

오버로딩이 없어서 함수 이름 하나는 항상 함수 하나를 가리킨다.
호출 코드를 보고 "어느 버전이 불릴까"를 따질 필요가 없다.
표준 라이브러리도 이 방식이다:
`Vec::new()`와 `Vec::with_capacity(n)`처럼 이름으로 구분한다.

### 반환 타입은 `->` 뒤에 적는다 (functions4)

```rust
fn is_even(num: i64) -> bool {
    num % 2 == 0
}

fn sale_price(price: i64) -> i64 {
    if is_even(price) {
        price - 10
    } else {
        price - 3
    }
}
```

값을 돌려주는 함수는 `-> 타입`이 필수다.
빼먹으면 반환 타입이 `()`로 간주되어 에러가 난다.

```rust
fn f() {
    5 // 에러: expected `()`, found integer
}     // 도움말: try adding a return type: `-> i32`
```

여기서 `if`는 **식**이라서 값을 만든다.
각 분기의 마지막 값이 `if` 전체의 값이 되고,
그 `if`가 함수 본문의 마지막에 있으니 함수의 반환값이 된다.

### 호출 스택: 함수가 호출되고 돌아오는 과정

`sale_price(51)`을 호출하면 아래 순서로 진행된다.

```mermaid
sequenceDiagram
    participant M as main
    participant S as sale_price
    participant E as is_even
    M->>S: sale_price(51)
    S->>E: is_even(51)
    E-->>S: false
    Note over S: else 분기: 51 - 3
    S-->>M: 48
```

함수를 호출할 때마다 그 함수의 매개변수와 지역 변수를 담는
**스택 프레임**이 스택 위에 쌓이고, 함수가 끝나면 사라진다.

```mermaid
flowchart LR
    subgraph T1["sale_price 호출 직후"]
        direction TB
        A2["sale_price<br/>price = 51"]
        A1["main<br/>original_price = 51"]
    end
    subgraph T2["is_even 호출 직후"]
        direction TB
        B3["is_even<br/>num = 51"]
        B2["sale_price<br/>price = 51"]
        B1["main<br/>original_price = 51"]
    end
    subgraph T3["둘 다 반환한 뒤"]
        direction TB
        C1["main<br/>original_price = 51"]
    end
    T1 --> T2 --> T3
```

- 스택은 할당과 해제가 매우 빠르다. 맨 위 위치만 옮기면 되기 때문이다.
- 지역 변수가 함수가 끝나면 사라지는 이유가 이것이다.
  프레임이 통째로 없어진다.
- 스택 크기는 한정돼 있다(메인 스레드 기본 8MB 정도).
  재귀가 너무 깊으면 `stack overflow`로 프로그램이 죽는다.

### 식과 문: 세미콜론의 의미 (functions5)

Rust 코드를 읽는 데 가장 중요한 구분이다.

- **식(expression)**: 계산해서 값을 만든다.
- **문(statement)**: 동작만 하고 값을 만들지 않는다.

| 식 | 문 |
| --- | --- |
| `5`, `num * num`, `a + b` | `let x = 5;` |
| 함수 호출 `square(3)` | 식 뒤에 `;`를 붙인 것 |
| `if`, `match`, `loop` | 아이템 선언 (`fn`, `struct` 등) |
| 블록 `{ ... }` | |

Rust는 **식 중심 언어**다.
C에서는 문인 `if`와 블록도 Rust에서는 값을 만드는 식이다.

블록 `{ }`의 값은 **마지막 식**이고, 함수 본문도 블록이다.
그래서 마지막 식이 곧 반환값이 된다.

```mermaid
flowchart TD
    A["블록 { ... } 의 값은?"] --> B{"마지막 줄에<br/>세미콜론이 있는가?"}
    B -- "없다 (식)" --> C["그 식의 값"]
    B -- "있다 (문)" --> D["() 유닛"]
```

```rust
fn square(num: i32) -> i32 {
    num * num      // 세미콜론 없음 → 블록의 값 → 반환값
}

fn square_broken(num: i32) -> i32 {
    num * num;     // 세미콜론 → 값이 버려짐 → 블록의 값은 ()
}                  // 에러: mismatched types
                   // 도움말: remove this semicolon to return this value
```

세미콜론은 "줄의 끝" 표시가 아니라 **"이 값을 버린다"는 연산**에 가깝다.

블록이 식이라는 점은 함수 밖에서도 쓸 수 있다.
임시 변수를 블록 안에 가둬 두고 결과만 꺼낼 때 유용하다.

```rust
let y = {
    let x = 3;
    x + 1      // y = 4, x는 블록 밖에서 보이지 않는다
};
```

`let`은 문이라 값이 없다. 대입도 값이 `()`다.
그래서 C의 `a = b = 5` 같은 연쇄 대입은 Rust에서 쓰지 않는다.

```rust
let a = (let b = 1); // 에러: expected expression, found `let` statement

let mut q = 0;
let r = (q = 5);     // r은 5가 아니라 ()
```

### `return`과 절대 돌아오지 않는 타입 `!`

`return`은 함수 중간에서 일찍 빠져나갈 때 쓴다.
마지막 값은 세미콜론 없는 식으로 두는 것이 관용적이다.

```rust
fn abs(x: i32) -> i32 {
    if x >= 0 {
        return x;  // 일찍 반환
    }
    -x             // 마지막 식으로 반환
}
```

위 코드에서 `if` 블록은 `else`가 없으니 값이 `()`여야 하는데,
안에 `return x;`가 있어도 문제가 없다.
`return`은 그 자리에 값을 남기지 않고 함수를 떠나 버리기 때문이다.

이렇게 "절대 값을 만들지 않는" 식의 타입을 **never 타입 `!`** 이라고 한다.
`return`, `panic!()`, 무한 `loop`가 여기에 속한다.
`!`는 어떤 타입 자리에도 들어갈 수 있다.

```rust
let v: i32 = if ok { 5 } else { return; };       // else 분기의 타입은 !
let w: i32 = if ok { 1 } else { panic!("no") };  // 마찬가지
```

함수의 반환 타입으로도 쓸 수 있다.
"이 함수는 호출하면 돌아오지 않는다"는 뜻이다.

```rust
fn fail() -> ! {
    panic!("boom")
}
```

### 함수도 값이다

함수 이름은 그 자체로 값이고, 타입은 `fn(매개변수) -> 반환`이다.
변수에 담거나 다른 함수에 넘길 수 있다.

```rust
fn square(n: i32) -> i32 { n * n }

fn apply(f: fn(i32) -> i32, v: i32) -> i32 {
    f(v)
}

let f: fn(i32) -> i32 = square;
f(4);             // 16
apply(square, 5); // 25
```

18_iterators에서 `map`, `filter`에 함수나 클로저를 넘길 때 이 개념을 쓴다.

### 더 생각해 볼 것: `square`는 안전한가

```rust
fn square(num: i32) -> i32 {
    num * num
}
```

`square(50_000)`은 25억이라 `i32` 범위(약 21억)를 넘는다.
디버그 빌드에서는 `attempt to multiply with overflow`로 패닉하고,
릴리스 빌드에서는 조용히 틀린 값이 나온다.

시그니처로 이 가능성을 드러내는 방법이 있다.

```rust
fn square(num: i32) -> Option<i32> {
    num.checked_mul(num) // 넘치면 None
}
```

"실패할 수 있다"를 반환 타입에 적어 호출하는 쪽이 처리하게 만드는 것이
Rust다운 설계다. 12_options와 13_error_handling의 주제다.
