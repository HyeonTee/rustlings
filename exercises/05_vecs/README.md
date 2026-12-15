# Vectors

Vectors are one of the most-used Rust data structures. In other programming
languages, they'd simply be called Arrays, but since Rust operates on a
bit of a lower level, an array in Rust is stored on the stack (meaning it
can't grow or shrink, and the size needs to be known at compile time),
and a Vector is stored in the heap (where these restrictions do not apply).

Vectors are a bit of a later chapter in the book, but we think that they're
useful enough to talk about them a bit earlier. We shall be talking about
the other useful data structure, hash maps, later.

## Further information

- [Storing Lists of Values with Vectors](https://doc.rust-lang.org/book/ch08-01-vectors.html)
- [`iter_mut`](https://doc.rust-lang.org/std/primitive.slice.html#method.iter_mut)
- [`map`](https://doc.rust-lang.org/std/iter/trait.Iterator.html#method.map)

---

## 이론 정리

### `Vec<T>`는 무엇인가 (vecs1)

```rust
let a = [10, 20, 30, 40];      // 배열: [i32; 4]
let v = vec![10, 20, 30, 40];  // 벡터: Vec<i32>
```

`Vec<T>`는 **길이가 변하는 배열**이다.
Python의 `list`, Java의 `ArrayList`, C++의 `std::vector`에 해당한다.
원소 타입 `T`는 하나로 정해져 있어서 서로 다른 타입을 섞을 수 없다.

```rust
let v = vec![1, "a"];  // 에러: expected integer, found `&str`
```

배열과 달리 원시 타입이 아니라 표준 라이브러리에 정의된 구조체다.
`Vec` 값 자체는 필드 세 개짜리 24바이트이고,
실제 원소들은 힙에 따로 놓인다.

```mermaid
flowchart LR
    subgraph ST["스택: v (24바이트)"]
        direction TB
        P["ptr: 주소"]
        L["len: 4"]
        C["cap: 4"]
    end
    subgraph HP["힙"]
        direction LR
        H0["10"] ~~~ H1["20"] ~~~ H2["30"] ~~~ H3["40"]
    end
    P --> H0
```

- **len**: 지금 들어 있는 원소 개수
- **cap**(용량): 재할당 없이 담을 수 있는 개수

원소가 몇 개든 `Vec` 값의 크기는 24바이트로 같다.
그래서 길이가 실행 중에 변해도 지역 변수로 둘 수 있다.
04에서 본 슬라이스 참조(주소 + 길이)에 용량이 하나 더 붙은 모양이다.

`Vec`이 스코프를 벗어나면 힙 메모리가 자동으로 해제된다.
C의 `free`도, Java의 가비지 컬렉터도 필요 없다.
다음 챕터에서 배울 소유권이 이것을 가능하게 한다.

### 만드는 방법

```rust
let v = vec![10, 20, 30, 40];       // 값을 나열
let z = vec![0; 5];                 // [0, 0, 0, 0, 0]
let e: Vec<i32> = Vec::new();       // 빈 벡터
let c: Vec<i32> = Vec::with_capacity(10);  // 비어 있지만 자리는 10개
let t = a.to_vec();                 // 배열, 슬라이스를 복사해서
let s: Vec<i32> = (1..=5).collect();  // 반복자에서
```

`vec!`는 매크로다(`!`가 붙는다).
함수는 인자 개수가 고정이라 "원소를 몇 개든 받는" 문법을
만들 수 없어서 매크로로 제공한다.
배열 리터럴과 문법이 같아서 `[값; 개수]` 형태도 쓸 수 있다.

**빈 벡터는 타입을 알려 줘야 한다.**
원소가 없으면 `T`를 추론할 단서가 없다.

```rust
let v = Vec::new();
// 에러: type annotations needed for `Vec<_>`
```

타입을 적거나, 뒤에서 `push`를 하면 그 값으로 추론된다.

```rust
let mut v = Vec::new();
v.push(1);  // 여기서 Vec<i32>로 정해진다
```

**`vec!`와 `Vec::new()` + `push`의 차이.**
결과는 같지만 `vec!`는 필요한 만큼 한 번만 할당하고,
변수를 불변으로 둘 수 있다.
값을 처음부터 알고 있으면 `vec!`를 쓴다.

### 용량과 재할당

`push`를 했는데 용량이 꽉 차 있으면,
더 큰 힙 공간을 새로 잡고 원소를 전부 옮긴 뒤 옛 공간을 버린다.
매번 하나씩 늘리면 너무 느리므로 용량을 두 배씩 늘린다.

```rust
let mut w = Vec::new();
for i in 0..17 {
    w.push(i);
}
// 용량 변화: 0 → 4 → 8 → 16 → 32
```

```mermaid
flowchart LR
    A["len 4, cap 4<br/>꽉 참"] -- "push" --> B["새 공간 확보<br/>cap 8"]
    B --> C["원소 4개를<br/>새 공간으로 복사"]
    C --> D["옛 공간 해제"]
    D --> E["새 원소 추가<br/>len 5, cap 8"]
```

두 배씩 늘리기 때문에 재할당은 드물게 일어나고,
`push` 한 번의 평균 비용은 상수 시간이다.
최종 크기를 미리 알면 `Vec::with_capacity(n)`으로
재할당을 아예 없앨 수 있다.

**재할당은 원소의 주소를 바꾼다.**
그래서 원소를 가리키는 참조가 살아 있는 동안에는
`push`를 할 수 없다.

```rust
let mut v = vec![1, 2, 3];
let first = &v[0];
v.push(4);
// 에러: cannot borrow `v` as mutable
//       because it is also borrowed as immutable
println!("{first}");
```

`push`가 재할당을 일으키면 `first`는 해제된 메모리를 가리키게 된다.
C++에서는 이 코드가 컴파일되고 실행 중에 알 수 없는 동작을 한다
(반복자 무효화).
Rust는 "빌려 준 동안에는 고칠 수 없다"는 규칙으로 컴파일 시점에 막는다.
같은 이유로 순회하면서 그 벡터에 `push`하는 것도 에러다.

### 넣고 빼기

고치는 메서드는 모두 `let mut`이 필요하다.

```rust
let v = vec![1, 2, 3];
v.push(4);
// 에러: cannot borrow `v` as mutable, as it is not declared as mutable
```

| 메서드 | 동작 | 비용 |
| --- | --- | --- |
| `push(x)` | 끝에 추가 | 평균 상수 |
| `pop()` | 끝에서 꺼냄. `Option<T>` | 상수 |
| `insert(i, x)` | `i` 자리에 끼워 넣음 | 뒤 원소를 모두 민다 |
| `remove(i)` | `i` 자리를 꺼냄 | 뒤 원소를 모두 당긴다 |
| `extend(iter)` | 여러 개를 끝에 추가 | 추가하는 개수만큼 |
| `truncate(n)` | 앞의 `n`개만 남김 | |
| `clear()` | 전부 지움. 용량은 그대로 | |
| `retain(f)` | 조건에 맞는 것만 남김 | 전체 한 번 순회 |

`pop`이 `Option`을 돌려주는 것에 주목한다.
빈 벡터에서 꺼내면 패닉이 아니라 `None`이다.

```rust
let mut m = vec![1, 2, 3];
m.pop();   // Some(3)
m.clear();
m.pop();   // None
```

앞쪽에 자주 넣고 빼야 하면 `Vec` 대신 `VecDeque`를 쓴다.

### 읽기

배열과 같다. 인덱스는 `usize`이고 범위 검사를 한다.

```rust
let v = vec![1, 2, 3];
v[0];        // 1
v[3];        // 패닉: index out of bounds: the len is 3 but the index is 3
v.get(0);    // Some(&1)
v.get(9);    // None
v.first();   // Some(&1)
v.last();    // Some(&3)
```

배열과 다른 점은 길이를 컴파일러가 모른다는 것이다.
배열 `a[5]`는 컴파일 에러였지만 `v[3]`은 실행해야 드러난다.
인덱스가 외부 입력에서 오면 `get`으로 받아 `None`을 처리한다.

**`Vec`은 슬라이스로 쓸 수 있다.**
`&Vec<i32>`는 `&[i32]`가 필요한 자리에서 자동으로 변환된다.
04에서 본 슬라이스 메서드(`len`, `contains`, `sort`, `windows` 등)를
`Vec`에서 그대로 쓸 수 있는 이유다.
vecs1의 테스트 `assert_eq!(a, *v)`에서 `*v`가 바로 이 변환을
손으로 한 것이다. `*v`의 타입은 슬라이스 `[i32]`다.

### 참조 `&`와 순회 (vecs2)

```rust
fn vec_loop(input: &[i32]) -> Vec<i32> {
    let mut output = Vec::new();
    for element in input {
        output.push(element * 2);
    }
    output
}
```

여기서 `element`의 타입은 `i32`가 아니라 `&i32`다.

**`&`의 두 자리.**

```rust
let x = 5;    // x: i32
let r = &x;   // r: &i32
*r;           // 5 (i32)
```

- 값 앞의 `&`: 그 값을 빌려 참조를 만든다.
- 타입 앞의 `&`: "참조"라는 타입이다. `i32`와 `&i32`는 다른 타입이다.
- `*`: 참조에서 원래 값을 꺼낸다. `&`의 반대다.

**`for`는 순회 대상에 따라 원소를 다르게 준다.**

| 코드 | 원소 타입 | 순회 후 `v` |
| --- | --- | --- |
| `for x in v` | `T` | 쓸 수 없다 (소비됨) |
| `for x in &v` | `&T` | 그대로 |
| `for x in &mut v` | `&mut T` | 그대로 (값은 바뀔 수 있다) |

빌린 것을 순회하면 원소도 빌린 것으로 나온다.
컬렉션을 소유하지 않았으니 원소를 꺼내 줄 권한이 없기 때문이다.
`input`은 `&[i32]`로 이미 빌린 것이라 둘째 줄에 해당한다.

```mermaid
flowchart TD
    A["for x in 대상"] --> B{"대상의 타입은?"}
    B -- "Vec&lt;T&gt;, [T; N]<br/>소유한 값" --> C["x: T<br/>원소를 꺼내 간다"]
    B -- "&amp;Vec&lt;T&gt;, &amp;[T]<br/>빌린 것" --> D["x: &amp;T<br/>읽기만 한다"]
    B -- "&amp;mut Vec&lt;T&gt;, &amp;mut [T]<br/>가변으로 빌린 것" --> E["x: &amp;mut T<br/>*x = ... 로 고친다"]
```

메서드로 쓰면 각각 `into_iter()`, `iter()`, `iter_mut()`이다.
`for x in &v`와 `for x in v.iter()`는 같다.

**값으로 순회하면 벡터가 사라진다.**

```rust
let v = vec![String::from("a")];
for e in v {}
println!("{}", v.len());  // 에러: borrow of moved value: `v`
```

계속 써야 하면 `&v`로 순회한다.

**`&i32`를 `i32`로 쓰는 방법.**

```rust
for element in input {
    output.push(element);   // 에러: expected `i32`, found `&i32`
    output.push(*element);  // OK: 역참조
}

for &element in input {     // 패턴에서 &를 벗긴다
    output.push(element);   // element: i32
}
```

**`*` 없이 되는 경우와 안 되는 경우.**

| 상황 | `*` | 이유 |
| --- | --- | --- |
| `element * 2` | 불필요 | 산술 연산은 `&i32`용으로도 구현돼 있다 |
| `element.abs()` | 불필요 | 메서드 호출은 자동으로 역참조한다 |
| `println!("{element}")` | 불필요 | 참조는 가리키는 값을 출력한다 |
| `element == 2` | 필요 | can't compare `&i32` with `{integer}` |
| `output.push(element)` | 필요 | 타입이 정확히 `i32`여야 한다 |

**제자리에서 고치기.**
새 벡터를 만들지 않고 원소를 직접 바꾸려면 가변으로 빌려 순회한다.

```rust
let mut v = vec![1, 2, 3];
for x in &mut v {
    *x *= 2;       // 대입할 때는 *가 반드시 필요하다
}
// v는 [2, 4, 6]
```

### `iter().map().collect()` (vecs2)

```rust
fn vec_map(input: &[i32]) -> Vec<i32> {
    input.iter().map(|element| element * 2).collect()
}
```

세 단계로 나뉜다.

```mermaid
flowchart LR
    A["input<br/>&amp;[i32]"] -- "iter()" --> B["반복자<br/>&amp;i32를 하나씩"]
    B -- "map(클로저)" --> C["반복자<br/>i32를 하나씩"]
    C -- "collect()" --> D["Vec&lt;i32&gt;"]
```

1. **`iter()`**: 원소를 하나씩 내어 주는 반복자를 만든다.
   빌려서 순회하므로 `&i32`가 나온다.
2. **`map(f)`**: 나오는 값마다 `f`를 적용하는 새 반복자를 만든다.
3. **`collect()`**: 반복자를 끝까지 돌려 컬렉션에 모은다.

`|element| element * 2`는 클로저, 즉 이름 없는 함수다.
`|`와 `|` 사이가 매개변수이고 그 뒤가 본문이다.
매개변수와 반환 타입은 쓰는 곳에서 추론된다(02_functions 참고).

**반복자는 게으르다.**
`map`까지만 쓰면 아무 일도 일어나지 않는다.
`collect`, `sum`, `for`처럼 값을 실제로 요구하는 것이 있어야 돌아간다.

```rust
v.iter().map(|x| x * 2);
// 경고: unused `Map` that must be used
//       iterators are lazy and do nothing unless consumed
```

덕분에 `map`과 `filter`를 여러 개 이어도 중간 벡터가 생기지 않고,
원소 하나가 모든 단계를 통과한 뒤 다음 원소로 넘어간다.
컴파일러가 이것을 손으로 쓴 `for` 루프와 같은 기계어로 만든다.

**`collect`는 무엇을 만들지 알려 줘야 한다.**
`Vec`뿐 아니라 `String`, `HashMap` 등 여러 컬렉션으로 모을 수 있어서
목표 타입이 필요하다.

```rust
let d = v.iter().map(|x| x * 2).collect();
// 에러: type annotations needed

let d: Vec<i32> = v.iter().map(|x| x * 2).collect();     // 변수에 적기
let d = v.iter().map(|x| x * 2).collect::<Vec<_>>();     // 터보피시
```

`vec_map`에서는 반환 타입 `Vec<i32>`가 그 역할을 한다.
`Vec<_>`의 `_`는 "원소 타입은 추론해 달라"는 뜻이다.

**자주 쓰는 반복자 메서드.**

```rust
let v = vec![1, 2, 3];
v.iter().sum::<i32>();              // 6
v.iter().max();                     // Some(&3)
v.iter().any(|&x| x > 2);           // true
v.iter().filter(|x| **x % 2 == 1);  // 1, 3만 통과
v.iter().enumerate();               // (0, &1), (1, &2), (2, &3)
```

`filter`의 클로저는 원소의 참조를 받는다.
`iter()`가 이미 `&i32`를 내어 주므로 `&&i32`가 되어 `**x`가 필요하다.
`.copied()`를 끼워 넣으면 `i32`로 다룰 수 있다.

```rust
let odd: Vec<i32> = v.iter().copied().filter(|x| x % 2 == 1).collect();
```

**루프와 반복자 중 무엇을 쓸까.**
둘의 속도는 같다.
"각 원소를 바꿔 새 컬렉션을 만든다"처럼 변환이 목적이면 반복자가
의도를 더 잘 드러내고 `mut` 변수도 필요 없다.
중간에 빠져나가거나 여러 상태를 갱신하는 복잡한 흐름은 `for`가 읽기 쉽다.
18_iterators에서 본격적으로 다룬다.

### 매개변수는 `&[T]`로 받는다

vecs2의 함수들은 `&Vec<i32>`가 아니라 `&[i32]`를 받는다.
테스트가 배열(`&input`)을 넘길 수 있는 것도 그 덕분이다.

| 매개변수 타입 | 받을 수 있는 것 | 쓰는 경우 |
| --- | --- | --- |
| `&[T]` | 배열, `Vec`, 그 일부 | 읽기만 할 때 (기본) |
| `&mut [T]` | 위와 같음 | 원소를 고칠 때 |
| `&mut Vec<T>` | `Vec`만 | 길이를 바꿀 때 (`push` 등) |
| `Vec<T>` | `Vec`만. 호출한 쪽은 잃는다 | 소유권을 넘겨받을 때 |

`&Vec<T>`는 쓸 이유가 없다.
`&[T]`가 할 수 있는 일만 할 수 있으면서 받는 대상만 좁아진다.
clippy도 `ptr_arg` 경고로 알려 준다.

### 배열, 슬라이스, 벡터 비교

| | `[T; N]` | `&[T]` | `Vec<T>` |
| --- | --- | --- | --- |
| 길이를 아는 시점 | 컴파일 | 실행 | 실행 |
| 길이 변경 | 불가 | 불가 | 가능 |
| 데이터 소유 | 소유 | 빌림 | 소유 |
| 데이터 위치 | 변수 자리(스택) | 남의 것 | 힙 |
| 값의 크기 | `T` 크기 × `N` | 16바이트 | 24바이트 |

고르는 기준은 단순하다.
길이가 고정이고 작으면 배열, 그 밖에는 `Vec`,
함수가 읽기만 한다면 매개변수는 슬라이스다.

### 미리 보기: 원소를 꺼내 올 수 없는 경우

```rust
let v = vec![String::from("a")];
let s = v[0];
// 에러: cannot move out of index of `Vec<String>`
```

`i32`는 복사되므로 `let n = v[0];`이 되지만,
`String`은 복사되지 않아서 꺼내면 벡터에 구멍이 생긴다.
`&v[0]`으로 빌리거나 `v[0].clone()`으로 복제한다.
왜 그런지가 다음 챕터 06_move_semantics의 주제다.
