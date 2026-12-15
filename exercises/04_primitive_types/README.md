# Primitive Types

Rust has a couple of basic types that are directly implemented into the
compiler. In this section, we'll go through the most important ones.

## Further information

- [Data Types](https://doc.rust-lang.org/book/ch03-02-data-types.html)
- [The Slice Type](https://doc.rust-lang.org/book/ch04-03-slices.html)

---

## 이론 정리

### 원시 타입 한눈에 보기

원시 타입은 라이브러리가 아니라 컴파일러에 직접 들어 있는 타입이다.
`use` 없이 어디서나 쓸 수 있고, 리터럴 문법(`true`, `'a'`, `[1, 2]`)이 있다.

```mermaid
flowchart TD
    P["원시 타입"] --> S["스칼라: 값 하나"]
    P --> C["복합: 값 여러 개"]
    S --> S1["정수<br/>i8 ~ i128, u8 ~ u128<br/>isize, usize"]
    S --> S2["실수<br/>f32, f64"]
    S --> S3["bool"]
    S --> S4["char"]
    C --> C1["배열 [T; N]<br/>같은 타입, 길이 고정"]
    C --> C2["튜플 (A, B, ...)<br/>다른 타입 가능, 길이 고정"]
    C --> C3["슬라이스 [T], str<br/>길이를 실행 중에 안다<br/>항상 참조로 쓴다"]
```

| 타입 | 크기(바이트) | 비고 |
| --- | --- | --- |
| `bool` | 1 | `true`, `false` |
| `char` | 4 | 유니코드 문자 하나 |
| `i32`, `f32` | 4 | 정수 기본 타입은 `i32` |
| `f64` | 8 | 실수 기본 타입 |
| `usize` | 8 | 인덱스와 길이에 쓴다 (64비트 기준) |
| `[i32; 5]` | 20 | 원소 크기 × 개수 |
| `(u8, u32)` | 8 | 정렬 때문에 5가 아니다 |
| `()` | 0 | 값이 없음을 나타내는 빈 튜플 |
| `&i32` | 8 | 주소 |
| `&[i32]`, `&str` | 16 | 주소 + 길이 |

크기는 `std::mem::size_of::<T>()`로 직접 확인할 수 있다.

### `bool` (primitive_types1)

```rust
let is_morning = true;
let is_evening = !is_morning; // false
```

문제의 요구는 "`is_morning`의 반대"다.
`false`라고 직접 적어도 통과하지만, `!is_morning`으로 적어야
`is_morning`을 바꿨을 때 `is_evening`이 따라 바뀐다.
값이 아니라 **관계**를 코드로 적는 것이다.

**정수와 섞이지 않는다.**
C에서 `bool`은 사실상 정수지만 Rust에서는 별개의 타입이다.

```rust
let n = true as i32;  // 1: bool → 정수는 as로 가능
let b = 1 as bool;    // 에러: cannot cast `i32` as `bool`
let b = 1 != 0;       // 정수 → bool은 비교로 만든다
```

**`!`는 타입에 따라 뜻이 다르다.**
`bool`에서는 논리 부정이고, 정수에서는 모든 비트를 뒤집는다.
C는 이 둘을 `!`와 `~`로 나누지만 Rust는 `!` 하나다.

```rust
!true;  // false
!0u8;   // 255
!5i32;  // -6
```

**`&`, `|`와 `&&`, `||`의 차이.**
`bool`에는 `&`, `|`, `^`도 쓸 수 있다.
결과는 같지만 단락 평가를 하지 않아서 양쪽을 항상 계산한다.
조건식에는 `&&`, `||`를 쓴다.

### `char` (primitive_types2)

```rust
let a = 'C';    // char: 작은따옴표, 문자 하나
let b = "C";    // &str: 큰따옴표, 문자열
```

따옴표 종류가 타입을 가른다.
Python이나 JavaScript처럼 둘을 섞어 쓸 수 없다.

```rust
let c: char = "a"; // 에러: expected `char`, found `&str`
let c = 'ab';      // 에러: character literal may only contain one codepoint
```

**`char`는 4바이트다.**
C의 `char`는 1바이트라 ASCII 한 글자만 담는다.
Rust의 `char`는 유니코드 스칼라 값 하나를 담으므로
한글, 한자, 이모지도 모두 `char` 하나다.

```rust
'a'.is_alphabetic();   // true
'가'.is_alphabetic();  // true
'9'.is_numeric();      // true
'½'.is_numeric();      // true: 유니코드 기준의 "숫자"
'½'.is_ascii_digit();  // false: 0~9만 인정
'*'.is_alphabetic();   // false
'😉'.is_alphabetic();  // false
```

`is_alphabetic`과 `is_numeric`은 유니코드 전체를 기준으로 판단한다.
영문자와 `0`~`9`만 원하면 `is_ascii_alphabetic`,
`is_ascii_digit`을 쓴다.

**`char`와 문자열 안의 글자는 크기가 다르다.**
`char`는 항상 4바이트지만, 문자열(`&str`, `String`)은 UTF-8로 저장해서
글자마다 1~4바이트를 쓴다.

| 글자 | `char` 크기 | 문자열 안에서의 크기 |
| --- | --- | --- |
| `'a'` | 4 | 1 |
| `'가'` | 4 | 3 |
| `'😉'` | 4 | 4 |

```rust
"가".len();          // 3: 글자 수가 아니라 바이트 수
"한글".chars().count(); // 2: 글자 수는 chars()로 센다
```

그래서 문자열은 `s[0]`처럼 정수로 인덱싱할 수 없고,
글자 단위로 다루려면 `chars()`를 거친다.
09_strings에서 자세히 다룬다.

**숫자와의 변환.**

```rust
'A' as u32;              // 65: char → 코드 포인트
97u8 as char;            // 'a': u8만 as로 char가 된다
char::from_u32(0xAC00);  // Some('가')
char::from_u32(0xD800);  // None: 문자가 아닌 값
'7'.to_digit(10);        // Some(7): 글자 '7'을 숫자 7로
'x'.to_digit(10);        // None
b'a';                    // 97: u8 타입의 바이트 리터럴
```

`u32`를 `as char`로 바꿀 수 없는 이유는
모든 `u32` 값이 유효한 문자는 아니기 때문이다.
실패할 수 있는 변환은 `Option`을 돌려주는 함수로만 제공한다.
`'7' as u32`는 7이 아니라 55(코드 포인트)라는 점도 주의한다.

**"글자 하나"가 `char` 하나가 아닐 수도 있다.**
`é`는 한 글자로 저장할 수도, `e`와 결합용 악센트 두 개로
저장할 수도 있다. 화면에는 똑같이 보인다.

```rust
"é".chars().count();        // 1
"e\u{301}".chars().count(); // 2
```

### 배열 (primitive_types3)

```rust
let a = [1, 2, 3];   // 값을 나열한다. 타입은 [i32; 3]
let b = [1; 101];    // [값; 개수]: 1을 101개. 타입은 [i32; 101]
```

**길이가 타입의 일부다.**
`[i32; 3]`과 `[i32; 4]`는 서로 다른 타입이다.

```rust
let a: [i32; 3] = [1, 2];
// 에러: expected an array with a size of 3, found one with a size of 2
```

길이를 컴파일 시점에 알기 때문에 배열은 통째로 스택에 놓인다.
`[i32; 101]`은 정확히 404바이트를 차지하고, 힙 할당이 없다.
그 대신 길이를 실행 중에 바꿀 수 없다.
늘었다 줄었다 해야 하면 `Vec`을 쓴다(05_vecs).

| | 배열 `[T; N]` | `Vec<T>` |
| --- | --- | --- |
| 길이 | 컴파일 시점에 고정 | 실행 중에 변함 |
| 저장 위치 | 스택(변수가 있는 곳) | 힙 |
| 어울리는 곳 | 요일, 좌표, 고정 크기 버퍼 | 그 외 대부분 |

**`[값; 개수]`는 값을 복사해서 채운다.**
그래서 값이 `Copy` 타입이어야 한다.

```rust
let a = [String::new(); 3];
// 에러: the trait bound `String: Copy` is not satisfied
```

**인덱스는 `usize`이고, 범위 검사를 한다.**

```rust
let a = [1, 2, 3, 4, 5];
let i: i32 = 1;
a[i];  // 에러: the type `[{integer}]` cannot be indexed by `i32`
a[5];  // 에러: this operation will panic at runtime
```

상수 인덱스가 범위를 벗어나면 컴파일 에러다.
실행 중에 정해지는 인덱스가 벗어나면 패닉한다.

```text
index out of bounds: the len is 5 but the index is 9
```

C는 이 경우 옆 메모리를 그대로 읽거나 써 버린다.
버퍼 오버플로 취약점의 원인이다.
Rust는 매번 검사해서 프로그램을 멈추는 쪽을 택했다.
패닉 대신 `Option`으로 받고 싶으면 `get`을 쓴다.

```rust
a.get(1);  // Some(&2)
a.get(9);  // None
```

**배열은 값이다.**
원소가 `Copy`면 배열도 `Copy`라서, 대입하면 전체가 복사된다.
C에서 배열 이름이 포인터로 바뀌는 것과 다르다.

```rust
let b = [1, 2, 3];
let mut c = b;  // 전체 복사
c[0] = 99;
// b는 [1, 2, 3], c는 [99, 2, 3]
```

함수에 큰 배열을 넘길 때 복사를 피하려면 슬라이스 `&[T]`로 받는다.

**출력과 순회.**
배열은 `Display`가 없어서 `{}`로 찍을 수 없다. `{:?}`를 쓴다.

```rust
println!("{a:?}");                 // [1, 2, 3, 4, 5]
for x in a { }                     // 값으로 순회
for (i, x) in a.iter().enumerate() { }  // 인덱스와 함께
```

`for i in 0..a.len() { a[i] }`보다 위 방식이 낫다.
인덱스 실수가 없고 범위 검사도 생략된다.

### 슬라이스 (primitive_types4)

```rust
let a = [1, 2, 3, 4, 5];
let nice_slice = &a[1..4];  // [2, 3, 4]
```

슬라이스는 **남의 데이터 일부를 빌려 보는 창**이다.
데이터를 복사하지 않고, 시작 위치와 길이만 기억한다.

| 표기 | 결과 | 뜻 |
| --- | --- | --- |
| `&a[1..4]` | `[2, 3, 4]` | 시작 포함, 끝 미포함 |
| `&a[..2]` | `[1, 2]` | 처음부터 |
| `&a[3..]` | `[4, 5]` | 끝까지 |
| `&a[..]` | `[1, 2, 3, 4, 5]` | 전체 |
| `&a[0..=2]` | `[1, 2, 3]` | `..=`는 끝 포함 |

끝을 포함하지 않는 이유는 계산이 단순해지기 때문이다.
`a[i..j]`의 길이는 `j - i`이고,
`a[..k]`와 `a[k..]`는 겹치지도 빠지지도 않게 둘로 나뉜다.

**`[T]`는 크기를 모르는 타입이다.**
배열 `[i32; 5]`는 길이가 타입에 있지만
슬라이스 `[i32]`는 타입에 길이가 없다.
범위가 실행 중에 정해질 수 있어서(`&v[..n]`) 타입에 적을 수가 없다.
지역 변수는 크기를 알아야 스택에 놓을 수 있으므로,
`[i32]`를 변수에 직접 담지 못한다.

```rust
let s = a[1..4];
// 에러: the size for values of type `[{integer}]`
//       cannot be known at compilation time
// 도움말: consider borrowing here
```

그래서 항상 참조 `&[i32]`로 쓴다.
이 참조는 주소와 길이를 함께 담은 16바이트짜리 값이다.
보통 참조(8바이트)보다 커서 팻 포인터(fat pointer)라고 부른다.

```mermaid
flowchart LR
    subgraph S["nice_slice: &[i32] (16바이트)"]
        direction TB
        P["주소"]
        L["길이: 3"]
    end
    subgraph A["a: [i32; 5] (20바이트)"]
        direction LR
        A0["1"] ~~~ A1["2"] ~~~ A2["3"] ~~~ A3["4"] ~~~ A4["5"]
    end
    P --> A1
```

길이는 사라진 것이 아니라 타입에서 값으로 자리를 옮겼다.
`s.len()`이 답을 알고, 범위를 벗어난 접근을 잡아낼 수 있는 이유다.

```text
range end index 9 out of range for slice of length 5
```

C에서는 배열을 함수에 넘길 때 포인터와 길이를 따로 넘기고,
둘이 어긋나지 않게 하는 것은 프로그래머 책임이다.
Rust의 슬라이스는 그 둘을 하나로 묶은 것이다.

**함수 매개변수는 슬라이스로 받는다.**
`&[i32]` 하나로 배열, `Vec`, 그 일부를 모두 받을 수 있다.

```rust
fn sum(v: &[i32]) -> i32 {
    v.iter().sum()
}

let a = [1, 2, 3, 4, 5];
let v = vec![1, 2, 3];
sum(&a);       // 15: &[i32; 5]가 &[i32]로 자동 변환된다
sum(&v);       // 6:  &Vec<i32>도 마찬가지
sum(&a[1..3]); // 5
```

`fn sum(v: [i32; 5])`로 쓰면 길이 5인 배열만 받고 매번 복사한다.
`fn sum(v: &Vec<i32>)`로 쓰면 배열을 넘길 수 없다.

**문제의 `assert_eq!([2, 3, 4], nice_slice)`가 되는 이유.**
왼쪽은 배열 `[i32; 3]`, 오른쪽은 슬라이스 `&[i32]`로 타입이 다르다.
보통은 타입이 다르면 `==`를 쓸 수 없지만,
표준 라이브러리가 배열과 슬라이스 사이의 비교를 따로 구현해 두었다.
길이와 원소가 모두 같으면 같다.

**가변 슬라이스.**
`&mut`로 빌리면 창을 통해 원본을 고칠 수 있다.

```rust
let mut m = [1, 2, 3, 4, 5];
let t = &mut m[1..3];
t[0] = 20;
t[1] = 30;
// m은 [1, 20, 30, 4, 5]
```

**자주 쓰는 메서드.**
배열과 `Vec`의 메서드 대부분은 사실 슬라이스의 메서드다.

```rust
s.len();          s.is_empty();
s.first();        s.last();        // Option<&T>
s.contains(&3);                    // 03_if의 리스트 풀이에서 쓴 것
s.get(1..3);                       // 범위도 Option으로 받을 수 있다
a.split_at(2);                     // ([1, 2], [3, 4, 5])
a.windows(2);                      // [1, 2] [2, 3] [3, 4] [4, 5]
a.chunks(2);                       // [1, 2] [3, 4] [5]
m.sort();         m.reverse();     // &mut 슬라이스에서
```

**`&str`은 문자열 슬라이스다.**
구조가 같다. 주소와 길이를 담은 16바이트 참조이고,
`str`은 `[u8]`에 "올바른 UTF-8"이라는 조건이 붙은 타입이다.
범위는 글자가 아니라 바이트 단위라서, 글자 중간을 자르면 패닉한다.

```rust
let h = "hello world";
&h[0..5];     // "hello"
&"한글"[0..1];
// 패닉: byte index 1 is not a char boundary;
//       it is inside '한' (bytes 0..3) of `한글`
```

### 튜플 (primitive_types5, primitive_types6)

```rust
let cat = ("Furry McFurson", 3.5);  // 타입은 (&str, f64)
```

튜플은 **타입이 달라도 되는 값들을 순서대로 묶은 것**이다.
배열과 마찬가지로 길이가 고정이고 타입의 일부다.

값을 꺼내는 방법은 두 가지다.

```rust
// 1. 구조 분해: 한 문장으로 전부 꺼낸다 (primitive_types5가 요구한 방식)
let (name, age) = cat;

// 2. 인덱스: 하나만 꺼낸다 (primitive_types6)
let name = cat.0;
let age = cat.1;
```

primitive_types5는 `.0`, `.1`로도 통과하지만
문제가 연습시키려는 것은 1번이다.
`let`의 왼쪽은 이름이 아니라 **패턴**이라는 점(01_variables)이
여기서 쓰인다.
필요 없는 자리는 `_`로 버리고, 나머지를 통째로 버릴 때는 `..`를 쓴다.

```rust
let (_, second, _) = (1, 2, 3);
let (first, ..) = (1, "a", 2.5);
```

개수가 맞지 않으면 컴파일 에러다.

```rust
let (a, b) = (1, 2, 3);  // 에러: mismatched types
```

**인덱스가 `[1]`이 아니라 `.1`인 이유.**
배열은 원소 타입이 모두 같아서 `a[i]`의 타입이 `i`와 무관하다.
그래서 `i`가 실행 중에 정해져도 된다.
튜플은 자리마다 타입이 달라서, 몇 번째인지를 컴파일 시점에 알아야
결과 타입을 정할 수 있다.
`.1`은 변수를 쓸 수 없는 필드 이름이다.
그 덕분에 범위를 벗어나면 패닉이 아니라 컴파일 에러가 된다.

```rust
let n = (1, 2, 3);
n.3;  // 에러: no field `3` on type `({integer}, {integer}, {integer})`
      // 참고: available fields are: `0`, `1`, `2`
```

| | 배열 | 튜플 |
| --- | --- | --- |
| 원소 타입 | 모두 같다 | 달라도 된다 |
| 접근 | `a[i]`, `i`는 실행 중 값 가능 | `t.0`, 상수만 가능 |
| 범위 초과 | 패닉 (상수면 컴파일 에러) | 항상 컴파일 에러 |
| 순회 | `for`로 가능 | 불가능 |

**여러 값 반환.**
튜플이 가장 많이 쓰이는 곳이다.

```rust
fn min_max(v: &[i32]) -> (i32, i32) {
    let mut lo = v[0];
    let mut hi = v[0];
    for &x in v {
        if x < lo { lo = x; }
        if x > hi { hi = x; }
    }
    (lo, hi)
}

let (lo, hi) = min_max(&[3, 1, 5]);
```

C에서는 포인터 매개변수로 결과를 받거나 구조체를 따로 만들어야 한다.

**두 변수 교환.**
임시 변수 없이 한 줄로 쓴다.

```rust
let (mut p, mut q) = (1, 2);
(p, q) = (q, p);  // p는 2, q는 1
```

**원소가 하나인 튜플은 쉼표가 필요하다.**

```rust
let one = (5,);  // 튜플 (i32,)
let num = (5);   // 그냥 5. 괄호는 수식의 괄호다
```

**`()`는 원소가 0개인 튜플이다.**
02_functions에서 본 유닛 타입이 바로 이것이다.
값이 하나뿐이라 정보를 담지 않고, 크기도 0바이트다.

**비교와 출력.**
원소가 모두 비교 가능하면 튜플도 비교할 수 있다.
크기 비교는 앞자리부터 차례로 한다.
출력은 배열처럼 `{:?}`만 된다.

```rust
(1, "a") == (1, "a");  // true
(1, 2) < (1, 3);       // true
println!("{cat:?}");   // ("Furry McFurson", 3.5)
```

**튜플과 구조체.**
`cat.0`은 그것이 이름인지 나이인지 말해 주지 않는다.
함수 안에서 잠깐 쓰거나 바로 구조 분해할 값에는 튜플이 좋고,
여러 곳에서 쓰이는 데이터는 필드에 이름이 있는 구조체가 낫다
(07_structs).

### 숫자 타입 보충: 실수와 변환

정수 타입 표와 오버플로는 01_variables에서 다뤘다.
여기서는 나머지를 정리한다.

**실수는 `f64`가 기본이다.**
`f32`보다 정밀하고 요즘 CPU에서는 속도 차이도 거의 없다.

```rust
7 / 2;      // 3: 정수끼리 나누면 소수점 아래를 버린다
7.0 / 2.0;  // 3.5
-7 / 2;     // -3: 0 쪽으로 버린다 (Python의 //는 -4)
-7 % 3;     // -1: 나머지의 부호는 왼쪽 값을 따른다
```

**타입이 다른 숫자는 섞어 쓸 수 없다.**
암묵적 변환이 전혀 없다.
`i32`를 `i64`에 넣는 안전한 경우조차 직접 적어야 한다.

```rust
let x = 1 + 1.0;  // 에러: cannot add a float to an integer
let a: i32 = 5;
let b: i64 = a;   // 에러: expected `i64`, found `i32`
```

C는 이런 변환을 조용히 해 주는데,
부호 있는 수와 없는 수를 비교하다 생기는 버그가 대표적인 부작용이다.

**변환 방법 세 가지.**

```mermaid
flowchart TD
    A["숫자 타입을 바꿔야 한다"] --> B{"값이 항상<br/>들어가는가?"}
    B -- "예: i32 → i64" --> C["i64::from(x)<br/>실패할 수 없다"]
    B -- "아니오: i32 → u8" --> D{"안 들어가면<br/>어떻게 할까?"}
    D -- "알아야 한다" --> E["u8::try_from(x)<br/>Result를 돌려준다"]
    D -- "잘려도 된다" --> F["x as u8<br/>조용히 잘린다"]
```

`as`는 실패하지 않는 대신 값을 조용히 바꾼다.

```rust
3.99_f64 as i32;   // 3: 소수점 아래를 버린다
300_i32 as u8;     // 44: 아래 8비트만 남긴다
-1_i32 as u8;      // 255
1e10_f64 as i32;   // 2147483647: 범위를 넘으면 끝값에 붙는다
f64::NAN as i32;   // 0
```

값이 들어가는지 확실하지 않으면 `try_from`을 쓴다.

```rust
u8::try_from(200);  // Ok(200)
u8::try_from(300);  // Err(..)
```

**실수의 특수한 값.**
정수를 0으로 나누면 패닉하지만 실수는 패닉하지 않는다.

```rust
1.0_f64 / 0.0;         // inf
0.0_f64 / 0.0;         // NaN
f64::NAN == f64::NAN;  // false: NaN은 자기 자신과도 다르다
x.is_nan();            // NaN 검사는 이것으로 한다
```

NaN 때문에 실수는 "모든 값을 순서대로 세울 수 있다"는 성질이 없다.
그래서 `Vec<f64>`에는 `sort()`를 쓸 수 없다.
`PartialEq`와 `Eq`, `PartialOrd`와 `Ord`가 따로 있는 이유이며,
15_traits 이후에 다시 만난다.
