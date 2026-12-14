# Intro

Rust uses the `print!` and `println!` macros to print text to the console.

## Further information

- [Hello World](https://doc.rust-lang.org/rust-by-example/hello.html)
- [Formatted print](https://doc.rust-lang.org/rust-by-example/hello/print.html)

---

## 이론 정리

### `fn main()`

실행 파일은 `main` 함수에서 시작한다. 인자를 받지 않고, 기본적으로 아무것도 반환하지 않는다(반환 타입 `()`).
`main`이 끝나면 프로그램이 종료된다.

### 왜 `println`이 아니라 `println!`인가

이름 뒤의 `!`는 함수가 아니라 **매크로**라는 표시다.
매크로는 컴파일 시점에 다른 코드로 펼쳐지므로 함수로는 못 하는 일을 할 수 있다.

- **가변 개수의 인자**: Rust 함수는 인자 개수가 고정이지만 `println!`은 0개든 10개든 받는다.
- **컴파일 시점 검사**: 포맷 문자열의 `{}` 개수와 인자 개수가 다르거나, 출력할 수 없는 타입을 넘기면 실행 전에 컴파일 에러가 난다.

### 출력 매크로 종류

| 매크로 | 동작 |
| --- | --- |
| `print!` | 표준 출력, 줄바꿈 없음 |
| `println!` | 표준 출력 + 줄바꿈 |
| `eprint!` / `eprintln!` | 표준 에러로 출력 (에러 메시지용) |
| `format!` | 출력하지 않고 `String`을 만들어 반환 |

### 포맷 문자열

```rust
let name = "Ferris";
let age = 7;

println!("{} is {} years old", name, age); // 순서대로 채움
println!("{name} is {age} years old");     // 변수 이름을 직접 넣기 (Rust 2021+)
println!("{0} {1} {0}", "a", "b");          // 위치 지정 → a b a
println!("{n}!", n = 3);                    // 이름 붙인 인자
```

`{name}`처럼 중괄호 안에는 **변수 이름만** 쓸 수 있다. `{age + 1}`, `{user.name}` 같은 식은 안 되므로 `{}`에 인자로 넘긴다.

### `{}`와 `{:?}`의 차이

- `{}`는 **Display**: 사용자에게 보여 주는 형태. 숫자, 문자열 등은 기본 지원하지만, 직접 만든 타입은 직접 구현해야 한다.
- `{:?}`는 **Debug**: 개발자용 형태. `Vec`, 튜플 등을 찍을 때 쓴다. 직접 만든 타입은 `#[derive(Debug)]`를 붙이면 된다.
- `{:#?}`는 Debug를 여러 줄로 보기 좋게 출력한다.

```rust
let v = vec![1, 2, 3];
// println!("{}", v);  // 에러: Vec은 Display를 구현하지 않음
println!("{:?}", v);   // [1, 2, 3]
```

### 자주 쓰는 포맷 옵션

```rust
println!("[{:>5}]", 42);     // [   42]  오른쪽 정렬, 너비 5
println!("[{:<5}]", 42);     // [42   ]  왼쪽 정렬
println!("[{:^5}]", 42);     // [ 42  ]  가운데 정렬
println!("[{:05}]", 42);     // [00042]  0으로 채우기
println!("{:.2}", 3.14159);  // 3.14     소수점 2자리
println!("{:b} {:x}", 10, 255); // 1010 ff  2진수, 16진수
println!("{{}}");            // {}       중괄호 자체를 출력
```
