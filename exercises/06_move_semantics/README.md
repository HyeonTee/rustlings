# Move Semantics

These exercises are adapted from [pnkfelix](https://github.com/pnkfelix)'s [Rust Tutorial](https://pnkfelix.github.io/rust-examples-icfp2014/) -- Thank you Felix!!!

## Further information

For this section, the book links are especially important.

- [Ownership](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html)
- [Reference and borrowing](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html)

---

## 이론 정리

### 소유권이 푸는 문제

힙 메모리는 누군가 해제해야 한다.
언어마다 "누가, 언제"를 정하는 방식이 다르다.

| 방식 | 언어 | 대가 |
| --- | --- | --- |
| 프로그래머가 직접 | C, C++ | 실수하면 메모리 누수, 이중 해제, 해제 후 사용 |
| 가비지 컬렉터 | Java, Python, Go | 실행 중 비용, 해제 시점을 알 수 없음 |
| 소유권 | Rust | 컴파일러의 규칙을 배워야 함 |

Rust는 규칙 세 개로 해제 시점을 컴파일할 때 확정한다.

1. 모든 값에는 **소유자**(변수)가 하나 있다.
2. 소유자는 한 번에 **하나뿐**이다.
3. 소유자가 스코프를 벗어나면 값은 **해제**된다(drop).

```rust
{
    let v = vec![1, 2, 3];  // v가 힙 메모리의 소유자
}                           // v가 스코프를 벗어난다 → 힙 메모리 해제
```

C의 `free`를 컴파일러가 `}` 자리에 대신 넣어 주는 셈이다.
실행 중 검사가 아니라서 비용이 없다.

### 이동(move)

```rust
let s1 = String::from("hi");
let s2 = s1;           // 소유권이 s1에서 s2로 이동한다
println!("{s1}");      // 에러: borrow of moved value: `s1`
```

`String`은 05에서 본 `Vec`과 구조가 같다.
스택에 24바이트(주소, 길이, 용량)가 있고 글자들은 힙에 있다.
`let s2 = s1;`은 스택의 24바이트만 복사하고,
**`s1`을 더 이상 쓸 수 없는 것으로 표시**한다.

```mermaid
flowchart LR
    subgraph B["let s2 = s1; 이후"]
        direction TB
        S1["s1 (무효)<br/>쓸 수 없다"]
        S2["s2<br/>ptr, len 2, cap 2"]
    end
    subgraph H["힙"]
        D["h i"]
    end
    S2 --> D
```

왜 무효로 만드는가.
둘 다 유효하면 같은 힙 메모리의 소유자가 둘이 되고,
스코프가 끝날 때 두 번 해제하게 된다(이중 해제).
규칙 2가 이것을 막는다.

다른 언어와 비교하면 이렇다.

| 언어 | `b = a` (힙 데이터를 가진 값) |
| --- | --- |
| Python, Java | 같은 객체를 둘이 가리킨다. GC가 정리한다 |
| C++ | 힙 데이터까지 전부 복사한다 (깊은 복사) |
| Rust | 소유권을 넘기고 원래 변수는 무효가 된다 |

Rust에서 대입은 항상 싸다. 힙 데이터는 절대 몰래 복사되지 않는다.
비싼 복사는 `clone()`을 직접 적어야만 일어난다.

**이동이 일어나는 곳.**
대입만이 아니다.

```rust
let v1 = v0;              // 대입
take(v0);                 // 함수 인자로 넘기기
return v0;                // 함수에서 반환하기
for x in v0 { }           // 값으로 순회하기 (05_vecs)
let f = move || v0.len(); // move 클로저가 붙잡기
```

**이동 후에 다시 넣으면 다시 쓸 수 있다.**
무효가 되는 것은 변수가 아니라 그 안의 값이다.

```rust
let mut t = String::from("x");
let u = t;                // t는 비어 있는 상태
t = String::from("y");    // 새 값을 넣었다
println!("{t} {u}");      // y x
```

### 함수와 소유권 (move_semantics1, move_semantics3)

함수에 값을 넘기는 것은 매개변수에 대입하는 것과 같다.
그래서 소유권이 함수 안으로 이동한다.

```rust
fn fill_vec(vec: Vec<i32>) -> Vec<i32> {
    let mut vec = vec;
    vec.push(88);
    vec
}

let vec0 = vec![22, 44, 66];
let vec1 = fill_vec(vec0);  // vec0은 이제 쓸 수 없다
```

```mermaid
sequenceDiagram
    participant T as 호출한 쪽
    participant F as fill_vec
    Note over T: vec0이 벡터를 소유
    T->>F: fill_vec(vec0)로 소유권 이동
    Note over T: vec0은 무효
    Note over F: vec이 벡터를 소유<br/>push(88)
    F->>T: 반환으로 소유권 이동
    Note over T: vec1이 벡터를 소유
```

소유권이 오가는 동안 벡터의 원소는 복사되지 않는다.
스택의 24바이트만 오간다.

**원래 문제의 에러.**
매개변수 `vec`이 불변이라 `push`를 할 수 없었다.

```text
cannot borrow `vec` as mutable, as it is not declared as mutable
```

고치는 방법 두 가지는 뜻이 같다.

```rust
fn fill_vec(vec: Vec<i32>) -> Vec<i32> {
    let mut vec = vec;  // 1번: 가변 변수로 옮겨 담는다 (섀도잉)
    ...
}

fn fill_vec(mut vec: Vec<i32>) -> Vec<i32> {  // 3번: 매개변수에 mut
    ...
}
```

**`mut`는 바인딩의 속성이지 값의 속성이 아니다**(01_variables).
호출한 쪽의 `vec0`이 불변이어도 상관없다.
소유권을 넘겨받았으니 받은 쪽이 어떻게 쓸지 정한다.
매개변수의 `mut`는 시그니처의 일부가 아니라서,
호출하는 쪽에서 보면 두 함수는 완전히 같다.

### `clone` (move_semantics2)

```rust
let vec0 = vec![22, 44, 66];
let vec1 = fill_vec(vec0.clone());  // 복제본을 넘긴다

assert_eq!(vec0, [22, 44, 66]);     // vec0은 그대로
assert_eq!(vec1, [22, 44, 66, 88]);
```

`clone()`은 힙 데이터까지 복사해서 독립된 값을 새로 만든다.
소유자가 둘이지만 서로 다른 메모리를 소유하므로 규칙에 맞는다.

이 문제는 내용이 다른 두 벡터가 동시에 필요해서 복제가 정답이다.
하지만 `clone`은 원소 수만큼 비용이 든다.
이동 에러를 만났을 때 고르는 순서는 다음과 같다.

```mermaid
flowchart TD
    A["값을 넘긴 뒤에도<br/>계속 써야 한다"] --> B{"받는 쪽이<br/>읽기만 하는가?"}
    B -- "예" --> C["&amp;로 빌려준다"]
    B -- "아니오" --> D{"원본이<br/>바뀌어도 되는가?"}
    D -- "예" --> E["&amp;mut으로 빌려준다<br/>또는 넘겼다가 돌려받는다"]
    D -- "아니오: 둘 다 필요" --> F["clone()으로 복제한다"]
```

### `Copy`: 이동하지 않는 타입

```rust
let a = 5;
let b = a;
println!("{a} {b}");  // 5 5: a를 계속 쓸 수 있다
```

정수는 힙 데이터가 없다. 스택의 비트가 값의 전부다.
비트를 복사하면 완전한 복제본이 되고, 해제할 것도 없으니
원래 변수를 무효로 만들 이유가 없다.
이런 타입에는 `Copy` 트레이트가 붙어 있고, 대입하면 복사된다.

| `Copy`인 타입 | `Copy`가 아닌 타입 |
| --- | --- |
| 정수, 실수, `bool`, `char` | `String`, `Vec<T>`, `Box<T>` |
| `Copy`만 담은 튜플, 배열 | `String`을 담은 튜플, 배열 |
| 공유 참조 `&T` | 가변 참조 `&mut T` |

기준은 "비트만 복사해도 안전한가"다.
힙 메모리나 파일처럼 해제할 자원을 가진 타입은 `Copy`가 될 수 없다.

04에서 배열을 대입하면 전체가 복사된 것,
05에서 `let n = v[0];`은 되고 `String` 벡터에서는 안 된 것이
모두 이 구분 때문이다.

직접 만든 타입은 기본이 이동이다.
모든 필드가 `Copy`일 때만 `Copy`를 붙일 수 있다.

```rust
#[derive(Debug, Clone, Copy)]
struct P { x: i32, y: i32 }       // OK

#[derive(Clone, Copy)]
struct S { name: String }
// 에러: the trait `Copy` cannot be implemented for this type
```

| | `Copy` | `Clone` |
| --- | --- | --- |
| 일어나는 때 | 대입, 인자 전달 시 자동 | `.clone()`을 호출할 때만 |
| 하는 일 | 비트 복사 | 타입이 정한 대로 (힙까지 복사) |
| 비용 | 항상 싸다 | 클 수 있다 |

### 빌림(borrow)과 참조

소유권을 넘기지 않고 값을 쓰게 해 주는 것이 빌림이다.
`&`로 참조를 만들고, 참조가 사라져도 값은 해제되지 않는다.

```rust
fn get_char(data: &String) -> char {  // 빌린다
    data.chars().last().unwrap()
}

let data = "Rust is great!".to_string();
get_char(&data);       // 빌려준다
println!("{data}");    // 여전히 쓸 수 있다
```

참조는 두 종류다.

| | `&T` (공유 참조) | `&mut T` (가변 참조) |
| --- | --- | --- |
| 할 수 있는 일 | 읽기 | 읽기와 쓰기 |
| 동시에 몇 개 | 여러 개 | 하나뿐 |
| `Copy` 여부 | `Copy` | 아니다 (이동한다) |
| 원본 변수 조건 | 없음 | `let mut`이어야 한다 |

**빌림 규칙.**
어느 시점에든 다음 둘 중 하나만 가능하다.

- 공유 참조 `&T` 여러 개
- 가변 참조 `&mut T` 하나

"읽는 사람은 여럿이어도 되지만, 쓰는 사람이 있으면 혼자여야 한다."
누군가 읽는 도중에 값이 바뀌는 일을 컴파일 시점에 없앤다.

```rust
let mut s = String::from("a");
let r = &s;
s.push_str("b");
// 에러: cannot borrow `s` as mutable
//       because it is also borrowed as immutable
println!("{r}");
```

05에서 본 "참조가 살아 있는 동안 `push` 금지"가 바로 이 규칙이다.
`push_str`이 재할당을 일으키면 `r`은 해제된 메모리를 가리키게 된다.
같은 규칙이 여러 스레드가 한 값을 동시에 고치는 것(데이터 경쟁)도
막는다.

### 빌림은 마지막 사용에서 끝난다 (move_semantics4)

```rust
let mut x = Vec::new();
let y = &mut x;
y.push(42);        // y를 마지막으로 쓰는 곳. 빌림이 여기서 끝난다
let z = &mut x;    // 그래서 새로 빌릴 수 있다
z.push(13);
assert_eq!(x, [42, 13]);
```

원래 순서에서는 `y`와 `z`를 둘 다 만든 뒤에 `y`를 썼다.

```rust
let y = &mut x;
let z = &mut x;
y.push(42);
// 에러: cannot borrow `x` as mutable more than once at a time
```

```text
원래 순서 (에러)              고친 순서

let y = &mut x;  ─┐ y         let y = &mut x;  ─┐ y
let z = &mut x;   │ ─┐ z      y.push(42);      ─┘
y.push(42);      ─┘  │        let z = &mut x;  ─┐ z
z.push(13);         ─┘        z.push(13);      ─┘

y와 z의 구간이 겹친다         겹치지 않는다
```

빌림이 살아 있는 구간은 **만든 곳부터 마지막으로 쓴 곳까지**다.
중괄호 스코프의 끝까지가 아니다.
변수 `y`는 함수 끝까지 존재하지만,
다시 쓰이지 않으면 빌림은 이미 끝난 것으로 본다.
두 구간이 겹치지 않도록 줄 순서만 바꾸면 통과하는 이유다.

마지막 줄 `assert_eq!(x, ...)`도 같은 원리다.
그 시점에 `y`와 `z`의 빌림이 모두 끝났으므로 `x`를 직접 쓸 수 있다.

### 빌릴지 가져갈지 정하기 (move_semantics5)

```rust
// 소유권을 가져가면 안 된다
fn get_char(data: &String) -> char {
    data.chars().last().unwrap()
}

// 소유권을 가져가야 한다
fn string_uppercase(mut data: String) {
    data = data.to_uppercase();
    println!("{data}");
}

let data = "Rust is great!".to_string();
get_char(&data);         // 빌려준다. data는 유효
string_uppercase(data);  // 넘긴다. data는 여기서 끝
```

두 호출의 순서를 바꾸면 에러다.
이미 넘긴 값은 빌려줄 수 없다.

시그니처만 보고 호출 뒤에 값이 어떻게 되는지 알 수 있다.

| 매개변수 | 뜻 | 호출 후 원본 |
| --- | --- | --- |
| `x: T` | 가져간다 | 쓸 수 없다 (`Copy`면 그대로) |
| `x: &T` | 읽기만 한다 | 그대로 |
| `x: &mut T` | 고친다 | 바뀌었을 수 있다 |

C에서 `f(p)`를 보고 `p`가 가리키는 것이 바뀌는지, 해제되는지 알려면
`f`의 문서나 본문을 읽어야 한다.
Rust는 호출하는 줄의 `&`, `&mut`, 아무것도 없음이 그것을 말해 준다.

함수를 만들 때는 가장 약한 권한부터 고른다.
읽기만 하면 `&T`, 고쳐야 하면 `&mut T`,
값을 저장하거나 소비해야 할 때만 `T`를 받는다.

**`&String`보다 `&str`.**
파일 맨 위의 `#![allow(clippy::ptr_arg)]`는
clippy가 `&String`을 지적하지 않게 꺼 둔 것이다.
05에서 `&Vec<T>` 대신 `&[T]`를 받는 것과 같은 이유로,
실제 코드에서는 `&str`로 받는다.
`&String`은 `&str`로 자동 변환되므로 호출하는 쪽은 바뀌지 않는다.

### 참조는 값보다 오래 살 수 없다

빌림 규칙의 나머지 절반이다.
참조가 가리키는 값이 먼저 사라지면 컴파일 에러다.

```rust
let r;
{
    let s = String::from("a");
    r = &s;
}                  // s가 여기서 해제된다
println!("{r}");   // 에러: `s` does not live long enough
```

지역 변수의 참조를 반환하는 것도 같은 이유로 안 된다.

```rust
fn dangle() -> &String {
    let s = String::from("a");
    &s             // s는 함수가 끝나면 해제된다
}
// 에러: missing lifetime specifier
// 도움말: this function's return type contains a borrowed value,
//         but there is no value for it to be borrowed from
```

C에서는 이 코드가 컴파일되고, 해제된 스택을 가리키는 포인터를
돌려준다(댕글링 포인터).
Rust에서는 참조 대신 값을 반환해 소유권을 넘긴다.

```rust
fn make() -> String {
    String::from("a")
}
```

03_if의 미리 보기에서 본 `&'static str` 이야기가 이것과 이어진다.
16_lifetimes에서 자세히 다룬다.

### 해제 시점과 순서

값은 소유자가 스코프를 벗어날 때 해제된다.
같은 스코프의 변수들은 선언의 역순으로 해제된다(01_variables).

```rust
{
    let _a = D("a");
    let _b = D("b");
    println!("end of scope");
}
// 출력: end of scope / drop b / drop a
```

이동한 값은 원래 변수의 스코프가 아니라
**새 소유자**를 따라간다.
일찍 해제하고 싶으면 `drop(x)`를 부른다.
`drop`은 특별한 기능이 아니라 값을 받아서 그냥 끝나는 함수다.

```rust
pub fn drop<T>(_x: T) {}
```

소유권이 함수 안으로 이동하고, 함수가 끝나면서 해제된다.
이 챕터의 규칙만으로 설명되는 한 줄이다.

메모리만이 아니라 파일, 소켓, 잠금도 같은 방식으로 정리된다.
`close()`를 빠뜨릴 수 없다는 것이 소유권의 또 다른 이점이다.

### 자주 만나는 에러와 고치는 법

| 에러 메시지 | 상황 | 고치는 법 |
| --- | --- | --- |
| `borrow of moved value` | 넘긴 값을 다시 썼다 | 빌려주거나, 돌려받거나, `clone` |
| `cannot borrow as mutable more than once` | `&mut` 두 개가 겹친다 | 앞의 것을 다 쓴 뒤 만든다 |
| `cannot borrow as mutable because it is also borrowed as immutable` | 읽는 중에 고쳤다 | 읽기를 끝낸 뒤 고친다 |
| `cannot borrow as mutable, as it is not declared as mutable` | `mut`가 없다 | `let mut` 또는 `mut` 매개변수 |
| `cannot move out of ... behind a shared reference` | 빌린 것에서 꺼내려 했다 | `clone` 하거나 참조로 쓴다 |
| `does not live long enough` | 참조가 값보다 오래 산다 | 값의 스코프를 넓히거나 값을 반환 |

에러 메시지의 `help:` 줄이 대개 고치는 법을 직접 알려 준다.
다만 `consider cloning`은 항상 통과하는 방법일 뿐
항상 옳은 방법은 아니다. 위의 순서도로 먼저 판단한다.
