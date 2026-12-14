# Functions

Here, you'll learn how to write functions and how the Rust compiler can help you debug errors even
in more complex code.

## Further information

- [How Functions Work](https://doc.rust-lang.org/book/ch03-03-how-functions-work.html)

---

## 이론 정리

### 함수 정의와 위치 (functions1)

```rust
fn call_me() {
    println!("Hello");
}
```

- 함수 이름은 `snake_case`로 쓴다.
- **정의 위치는 상관없다.** 함수는 아이템이라 컴파일러가 파일 안의 아이템을 모두 파악한 뒤 호출을 연결한다. `main`보다 아래에 정의해도 되고, C처럼 미리 선언할 필요가 없다.
- 반환 타입을 생략하면 반환 타입은 `()`(유닛 타입, "의미 있는 값 없음")이다. `fn call_me() -> ()`와 같다.

### 매개변수에는 타입이 필수 (functions2)

```rust
fn call_me(num: u8) { ... }
```

`let`과 달리 매개변수 타입은 생략할 수 없다. 함수 시그니처는 함수 바깥과 맺는 계약이라, 호출하는 쪽과 본문 양쪽이 시그니처만 보고 타입을 알 수 있어야 한다. 덕분에 타입 추론이 함수 하나 안에서 끝나고, 에러 메시지도 정확한 위치를 가리킨다.

여러 개면 쉼표로 나열하고, 각각 타입을 따로 적는다: `fn f(x: i32, y: i32)`.

타입 선택이 값의 범위를 정한다. 횟수처럼 음수가 될 수 없는 값은 부호 없는 정수(`u8`, `u32`, `u64`, `usize`)가 자연스럽다. 이때 `u8`은 0~255라서 `call_me(256)`은 컴파일 에러가 난다.

### 호출할 때는 인자 개수와 타입이 정확히 맞아야 한다 (functions3)

```rust
call_me(5);
```

Rust에는 기본 인자, 가변 인자, 오버로딩(같은 이름에 다른 시그니처)이 없다. 인자가 하나 모자라도, 타입이 달라도 컴파일 에러다. 정수 리터럴 `5`는 매개변수 타입 `u8`을 보고 `u8`로 추론된다.

기본값이 필요하면 이름이 다른 함수를 따로 만들거나, 나중에 배울 `Option`이나 빌더 패턴을 쓴다. 매크로(`println!` 등)는 예외적으로 가변 인자를 받는다.

### 반환 타입은 `->` 뒤에 적는다 (functions4)

```rust
fn sale_price(price: i64) -> i64 {
    if is_even(price) {
        price - 10
    } else {
        price - 3
    }
}
```

반환 타입도 추론하지 않으므로 값을 돌려주는 함수는 `-> 타입`이 필수다.

여기서 `if`는 **식**이라서 값을 만든다. 각 가지의 마지막 값이 `if` 전체의 값이 되고, 그 `if`가 함수 본문의 마지막에 있으니 함수의 반환값이 된다. 그래서 두 가지의 타입이 같아야 한다.

### 식(expression)과 문(statement): 세미콜론의 의미 (functions5)

Rust 코드를 이해하는 핵심 개념이다.

- **식**: 값을 만든다. `5`, `num * num`, `a + b`, `if ... { } else { }`, `{ ... }` 블록, 함수 호출 등.
- **문**: 동작만 하고 값을 만들지 않는다. `let x = 5;`, 그리고 **식 뒤에 `;`를 붙인 것**.

함수 본문 `{ }`도 블록 식이고, 블록의 값은 **마지막 식**이다.

```rust
fn square(num: i32) -> i32 {
    num * num      // 세미콜론 없음 → 이 값이 블록의 값 → 반환값
}

fn square_broken(num: i32) -> i32 {
    num * num;     // 세미콜론 → 문이 되어 값이 버려짐 → 블록의 값은 ()
}                  // 에러: i32를 반환해야 하는데 ()가 나옴
```

이 에러 메시지에는 `remove this semicolon to return this value`라는 제안이 함께 나온다.

`return`도 있다. 중간에 일찍 빠져나갈 때 주로 쓰고, 마지막 값은 세미콜론 없는 식으로 두는 것이 관용적이다.

```rust
fn abs(x: i32) -> i32 {
    if x >= 0 {
        return x;  // 일찍 반환
    }
    -x             // 마지막 식으로 반환
}
```

블록이 식이라는 점은 함수 밖에서도 쓸 수 있다.

```rust
let y = {
    let x = 3;
    x + 1          // y = 4
};
```
