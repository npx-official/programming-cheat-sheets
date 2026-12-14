# Rust — Cheat Sheet

> Rust 2021/2024 editions · `rustup` + `cargo` · ownership, zero-cost abstractions, no GC.

## 1) Overview

- **Paradigm**: multi-paradigm — imperative, functional (iterators, ADTs), generic, trait-based. No classes, no inheritance.
- **Typing**: static, strong, nominal; local inference; no implicit numeric conversions; no `null`.
- **Memory**: no GC — ownership and borrowing checked at compile time; stack by default, heap via smart pointers; deterministic RAII.
- **Execution**: AOT to native code via LLVM (`rustc`); tiny runtime; `#![no_std]` possible.
- **Concurrency**: threads with data-race freedom enforced by `Send`/`Sync`; `async`/`await` on futures plus a runtime (tokio, smol).
- **Errors**: `Option<T>` for absence, `Result<T, E>` for failure, `panic!` for bugs; no exceptions.
- **Editions**: 2015, 2018, 2021, 2024 (1.85+), opt-in per crate; new stable release every 6 weeks.

## 2) Install and Toolchain

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh   # install rustup
rustup update                       # update toolchains
rustup show                         # active toolchain, targets, components
rustup default stable
rustup toolchain install nightly
rustup override set nightly         # pin per directory
rustup component add clippy rustfmt rust-analyzer
rustc hello.rs -o hello && ./hello
rustc --edition 2024 hello.rs
rustc --explain E0382               # explain an error code
```

| Tool | Role |
|---|---|
| `rustup` | toolchain / component / target manager |
| `rustc` | compiler (LLVM backend) |
| `cargo` | build system, package manager, test runner |
| `rust-analyzer` | LSP server for editors |
| `clippy` | linter (500+ lints) |
| `rustfmt` | formatter |
| `rustdoc` | docs + doc tests |
| `miri` | UB detector for `unsafe` (nightly) |
| `rust-gdb` / `rust-lldb` | debugger wrappers with pretty-printers |

Editions are set in `Cargo.toml` (`edition = "2024"`); `cargo new` picks the newest your toolchain supports.

## 3) Project Structure, Entry Point, Comments, Keywords

```text
app/
├── Cargo.toml            # manifest
├── src/
│   ├── main.rs           # binary crate root -> fn main()
│   ├── lib.rs            # library crate root
│   └── math.rs           # module `math`
├── tests/integration.rs  # integration tests
```

```rust
fn main() { println!("hello {}", "night"); }


fn main() -> Result<(), Box<dyn std::error::Error>> {
    let n: i32 = "42".parse()?;
    println!("{n}");
    Ok(())
}
```

```rust
// line comment
/* block comment, /* nestable */ still a comment */
/// Outer doc comment — documents the next item, runs as a doc test.
//! Inner doc comment — documents the enclosing module or crate.
```

- Naming: `snake_case` functions/variables/modules, `CamelCase` types/traits/enums, `SCREAMING_SNAKE_CASE` consts/statics, `'a` lifetimes.
- `// SAFETY:` explains why an `unsafe` block is sound.
- Keywords: `as break const continue crate else enum extern false fn for if impl in let loop match mod move mut pub ref return self Self static struct super trait true type unsafe use where while async await dyn`. Reserved: `abstract become box do final macro override priv typeof unsized virtual yield try gen`.

## 4) Types and Literals

| Type | Size | Range |
|---|---|---|
| `i8` / `u8` | 1 B | −128…127 / 0…255 |
| `i16` / `u16` | 2 B | −32 768…32 767 / 0…65 535 |
| `i32` / `u32` | 4 B | ±2 147 483 648 / 0…4 294 967 295 (`i32` default) |
| `i64` / `u64` | 8 B | ±9.22×10¹⁸ / 0…1.84×10¹⁹ |
| `i128` / `u128` | 16 B | ±1.7×10³⁸ / 0…3.4×10³⁸ |
| `isize` / `usize` | word | pointer-sized; `usize` for lengths/indexing |

| Type | Note |
|---|---|
| `f32` / `f64` | IEEE-754, 4 B / 8 B (`f64` default) |
| `bool` | `true` / `false`, 1 byte |
| `char` | Unicode scalar value, 4 B: `'A'`, `'\u{1F600}'` |
| `()` / `!` | unit type / never type (diverging expressions) |

```rust
let dec = 98_222;             // i32 by default
let hex = 0xff; let oct = 0o77; let bin = 0b1111_0000;
let byte = b'A';              // u8 = 65

let t: (i32, &str, bool) = (1, "a", true);
let arr: [i32; 3] = [1, 2, 3];    // fixed size, stack
let slice: &[i32] = &arr[1..];    // unsized view: pointer + length
let r: &i32 = &a;                 // shared reference
let m: &mut i32 = &mut value;     // exclusive reference
let p: *const i32 = &a;           // raw pointer (deref needs unsafe)
type Kilometers = i64;            // alias: same type
struct Meters(f64);               // newtype: distinct type, zero cost
```

- `str` is an unsized UTF-8 slice; `&str` borrows it, `String` owns a growable buffer. `&[T]`/`&mut [T]` are slices; arrays coerce to slices.
- References are non-null, aligned and valid for their lifetime.

```rust
let x = 300_i32 as u8;             // 44 — truncation, unchecked
let f = 3.99_f64 as i32;           // 3 — truncates toward zero
let sat = 1e30_f64 as i64;         // i64::MAX — float->int saturates (1.45+)
let n: i32 = "42".parse().unwrap();   // FromStr
let n = i32::from(7u8);               // From / Into, infallible
let k = u8::try_from(300i32);         // Result<u8, TryFromIntError>
```

`as` is lossy and unchecked; `From`/`Into` are total; `TryFrom`/`TryInto` return `Result`. Never use `as` where `try_from` is correct.

## 5) Variables, Constants, Scope, Shadowing

```rust
let x = 5;                 // immutable
let mut y = 10;            // mutable
y += 1;
let x = x + 1;             // shadowing: new binding, may change type

const MAX: u32 = 100;      // compile-time constant, inlined
static NAME: &str = "npx"; // fixed address, one instance
static mut COUNTER: u32 = 0;   // unsafe to access; avoid
```

- `const` is inlined at each use; `static` has one address and can be `mut` (unsafe) or `thread_local!`.
- Shadowing is not mutation: the old binding stays alive but inaccessible until scope end.
- Block scope: `{ let inner = 1; }` drops `inner` at `}`; uninitialized `let` is allowed if proven assigned before use.

## 6) Operators and Precedence

| Group | Operators |
|---|---|
| Arithmetic | `+ - * / %`, unary `-` |
| Comparison | `== != < > <= >=` |
| Logical | `&& \|\| !` (short-circuit) |
| Bitwise | `& \| ^ ! << >>` |
| Assignment | `= += -= *= /= %= &= \|= ^= <<= >>=` |
| Range / try / ref | `..` `..=` · `?` · `&` `&mut` `*` · `as` |

No `++`/`--` (use `+= 1`). No ternary — `if` is an expression: `let m = if x > 0 { "pos" } else { "neg" };`

| Level | Operators |
|---|---|
| 1 | `::` `.` `.0` `()` `[]` |
| 2 | `?` |
| 3 | unary `- ! * & &mut` |
| 4 | `as` |
| 5 | `* / %` |
| 6 | `+ -` |
| 7 | `<< >>` |
| 8 | `&` then `^` then `\|` |
| 9 | `== != < > <= >=` |
| 10 | `&&` then `\|\|` |
| 11 | `.. ..=` |
| 12 | `= += …`, `return break` closures |

Integer overflow: **debug builds panic**, release builds wrap unless `overflow-checks = true`; use `wrapping_*`, `saturating_*`, `checked_*`, `overflowing_*`.

## 7) Strings and Text

```rust
let lit: &'static str = "hello";           // borrowed, immutable
let owned: String = String::from("hello"); // heap, growable

owned.len();                  // bytes, not chars
owned.chars().count();        // Unicode scalar values
owned.as_bytes(); owned.as_str();
owned.push('!'); owned.push_str(" more");
owned.insert_str(0, ">> "); owned.pop(); owned.truncate(3);
owned.to_uppercase(); owned.trim(); owned.trim_end_matches('!');
owned.contains("ell"); owned.starts_with("he"); owned.ends_with("lo");
owned.find("ll");             // Option<usize> byte index
owned.split(',').collect::<Vec<_>>();
owned.split_whitespace(); owned.lines();
owned.chars().rev().collect::<String>();
owned.repeat(3); owned.strip_prefix("he");   // Option<&str>

let sub = &owned[0..2];       // byte range, panics off a char boundary
owned.get(0..2);              // Option<&str>, never panics
owned.chars().nth(1);         // Option<char>

let joined = ["a", "b"].join("-");
let padded = format!("|{:>8}|{:<8}|{:^8}|", "r", "l", "c");
let num = format!("{:#x} {:.3} {:e} {:08}", 255, 3.14159, 1234.5, 42);
```

Formatting: `{}` display, `{:?}` debug, `{:#?}` pretty, `{:>N}`/`{:<N}`/`{:^N}` align, `{:0N}` pad, `{:.N}` precision, `{:e}` exponent, `{:x}`/`{:X}` hex, `{:b}` binary, `{:o}` octal, `{:p}` pointer; captured identifiers `{name}` since 1.58.

Unicode: `String` is UTF-8, so `s[0]` is a compile error and byte slicing can panic. Iterate with `.chars()`, `.bytes()`, `.char_indices()`; convert with `String::from_utf8(vec)?` / `str::from_utf8(&bytes)?`.

```rust
let included = include_str!("../data.txt");   // compile-time embedding
let re = regex::Regex::new(r"^\d{4}-\d{2}-\d{2}$").unwrap();  // regex crate
re.is_match("2026-12-14");
```

## 8) Collections and Data Structures

```rust
let mut v: Vec<i32> = vec![3, 1, 2];
v.push(4); v.pop();               // Option<i32>
v.insert(1, 9); v.remove(0);      // O(n)
v.retain(|&x| x > 1);
v.sort(); v.sort_by(|a, b| b.cmp(a)); v.dedup();
v.contains(&3);
v.binary_search(&3);              // Result<usize, usize>, sorted input
v.first(); v.last(); v.get(10);   // Option<&T> — no panic
```

```rust
use std::collections::{VecDeque, HashMap, HashSet, BTreeMap, BTreeSet, BinaryHeap};


let mut m: HashMap<&str, i32> = HashMap::new();
m.insert("a", 1); m.get("a"); m.contains_key("a");
*m.entry("b").or_insert(0) += 1;                  // insert-or-update
m.entry("c").and_modify(|v| *v += 10).or_insert(1);
for (k, val) in &m { }

let mut bt = BTreeMap::new();
bt.insert(3, "c"); bt.range(1..=3);               // ordered range

let mut set: HashSet<i32> = [1, 2, 2].into_iter().collect();
set.insert(3); set.contains(&2); set.union(&other).count();

let mut heap = BinaryHeap::new();
heap.push(5); heap.peek(); heap.pop();            // max-heap
```

| Structure | Access | Insert | Remove | Ordered | Use for |
|---|---|---|---|---|---|
| `Vec<T>` | O(1) index | O(1) amortized push, O(n) middle | O(1) end, O(n) middle | no | default sequence |
| `VecDeque<T>` | O(1) ends | O(1) both ends | O(1) both ends | no | queue / deque |
| `HashMap<K,V>` | O(1) avg | O(1) avg | O(1) avg | no | fastest key→value |
| `BTreeMap<K,V>` | O(log n) | O(log n) | O(log n) | sorted | ranges, stable order |
| `HashSet<T>` / `BTreeSet<T>` | O(1) / O(log n) | same | same | no / yes | membership |
| `BinaryHeap<T>` | O(1) peek | O(log n) | O(log n) pop | heap order | priority queue |


```rust
let v = vec![1, 2, 3, 4, 5, 6];
let doubled: Vec<i32> = v.iter().map(|x| x * 2).collect();
let evens: Vec<i32> = v.iter().copied().filter(|x| x % 2 == 0).collect();
let total: i32 = v.iter().sum();
let acc = v.iter().fold(0, |acc, &x| acc + x);
let pairs: Vec<(usize, i32)> = v.iter().copied().enumerate().collect();
v.iter().find(|&&x| x > 3); v.iter().position(|&x| x == 3);
v.iter().any(|&x| x > 5); v.iter().all(|&x| x > 0);
let last3: Vec<i32> = v.iter().rev().take(3).copied().collect();
let parsed: Result<Vec<i32>, _> = ["1", "2"].iter().map(|s| s.parse::<i32>()).collect();
```

- Iterators are lazy: adapters build a pipeline, a consumer (`collect`, `sum`, `for`, `count`) drives it.
- `for x in &v` → `&T`, `&mut v` → `&mut T`, `v` → `T` (consumes); equals `.iter()`, `.iter_mut()`, `.into_iter()`.
- `collect()` can target `Vec`, `HashMap`, `String`, `Result<Vec<_>, E>`, `Option<_>`.

## 9) Control Flow and Pattern Matching

```rust
if x > 0 { } else if x == 0 { } else { }
let label = if ok { "yes" } else { "no" };    // if is an expression

for i in 0..5 { }              // 0..4
for i in 0..=5 { }             // 0..5
for (i, item) in v.iter().enumerate() { }
for item in &mut v { *item += 1; }
while cond { }
while let Some(x) = stack.pop() { }
loop { if done { break; } }

'outer: for i in 0..3 {
    for j in 0..3 {
        if j == 1 { continue 'outer; }
        if i == 2 { break 'outer; }
    }
}
```

```rust
enum Msg { Quit, Move { x: i32, y: i32 }, Write(String) }

fn handle(m: Msg) -> String {
    match m {
        Msg::Quit => "quit".into(),
        Msg::Move { x: 0, y: 0 } => "origin".into(),
        Msg::Move { x, y } => format!("{x},{y}"),
        Msg::Write(s) if s.is_empty() => "empty".into(),
        Msg::Write(s) => s,
    }
}
```

`match`: arms must return the same type; matching must be **exhaustive** (`_` or all variants); checked top to bottom; `|` or-patterns; `n @ 1..=5` binds a sub-pattern; guards are `if` expressions.

```rust
match n {
    x @ 1..=5 => println!("small {x}"),
    0 | 10 | 20 => println!("round"),
    x if x % 2 == 0 => println!("even {x}"),
    _ => println!("other"),
}
let Point { x, y } = p;                 // struct destructuring
let (a, b) = (1, 2);
match slice { [] => "empty", [one] => "one", [first, .., last] => "many" }
```

```rust
if let Some(x) = opt { println!("{x}"); }
if let Ok(v) = res { println!("{v}"); }
let Some(x) = opt else { return; };            // let-else, since 1.65
let Ok(n) = "42".parse::<i32>() else { return; };
if let Some(x) = opt && x > 10 { println!("{x}"); }   // let-chains, 1.88
```

## 10) Functions and Closures

```rust
fn add(a: i64, b: i64) -> i64 { a + b }        // last expression returns
fn nothing() { }                               // returns ()
fn diverge() -> ! { panic!("never returns") }
fn apply(f: impl Fn(i32) -> i32, x: i32) -> i32 { f(x) }
fn make_adder(n: i32) -> impl Fn(i32) -> i32 { move |x| x + n }

fn main() {
    let double = |x: i32| x * 2;
    let mut count = 0;
    let mut inc = || count += 1;               // FnMut: mutable borrow
    inc(); inc();
    drop(inc);
    println!("{count}");                       // 2
    let owned = String::from("x");
    let consume = move || owned;               // FnOnce: takes ownership
    let _ = consume();
}
```

- **No default/named arguments, no overloading, no variadics** in safe Rust. Use `Option<T>` params, a builder, traits, or macros.
- Closures: `Fn` (callable via `&self`), `FnMut` (`&mut self`), `FnOnce` (consumes). Every `Fn` is `FnMut` and `FnOnce`.
- Return closures as `impl Fn(..) -> ..` or `Box<dyn Fn(..) -> ..>`; store them in structs as `Box<dyn Fn()>`.
- Function pointers: `fn(i32) -> i32`; non-capturing closures coerce to them. Tail calls are not guaranteed — rewrite deep recursion as a loop.
- Attributes: `#[inline]`, `#[must_use]`, `#[deprecated]`, `#[cfg(test)]`, `#[allow(dead_code)]`, `#[track_caller]`.

## 11) Modules, Crates, Workspaces

```rust
// src/lib.rs — crate root
pub mod math;                 // loads src/math.rs or src/math/mod.rs
mod internal;                 // private module
pub use math::{add, sub};     // re-export public API
pub(crate) fn helper() {}     // visible in this crate only

// src/math.rs
pub fn add(a: i32, b: i32) -> i32 { a + b }
pub fn sub(a: i32, b: i32) -> i32 { a - b }
```

```rust
use crate::math::add;
use super::internal::helper;
use std::io::Result as IoResult;    // alias
```

- Visibility defaults to private; `pub`, `pub(crate)`, `pub(super)`, `pub(in path)` widen it.
- Paths: `crate::` (crate root), `super::` (parent), `self::` (current), `::std` (external, 2018+).
- A crate is one compilation unit: `lib`, `bin`, `proc-macro`, `cdylib`/`staticlib` for FFI.

```toml
# Cargo.toml
[package]
name = "app"
version = "0.1.0"
edition = "2024"

[dependencies]
serde = { version = "1", features = ["derive"] }
serde_json = "1"
anyhow = "1"


[features]
default = ["json"]
json = ["dep:serde_json"]      # dep: syntax since 1.60
```

```toml
# workspace root — shared lockfile and target dir
[workspace]
members = ["crates/core", "crates/cli"]
resolver = "2"                 # edition 2024 defaults to resolver "3"

# member crate
[dependencies]
serde = { workspace = true }
core = { path = "../core" }
```

- Features are additive and **unified** across the graph; never let one feature break another crate's build.
- `cfg` gates: `#[cfg(feature = "json")]`, `#[cfg(unix)]`, `#[cfg(target_os = "linux")]`, `#[cfg(debug_assertions)]`.

## 12) Structs, Enums, impl — the OOP Equivalent

```rust
#[derive(Debug, Clone, PartialEq, Eq, Default)]
pub struct Config {
    pub host: String,      // public field
    retries: u32,          // private field
}

impl Config {
    pub fn new(host: impl Into<String>) -> Self {       // constructor idiom
        Self { host: host.into(), retries: 3 }
    }
    pub fn retries(&self) -> u32 { self.retries }       // getter
    pub fn set_retries(&mut self, n: u32) { self.retries = n; }
}

impl std::fmt::Display for Config {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "{}:{}", self.host, self.retries)
    }
}

impl Default for Config { fn default() -> Self { Self::new("localhost") } }
struct Meters(f64);        // tuple struct / newtype
```

```rust
#[derive(Debug, Clone, Copy, PartialEq)]
enum Shape {
    Circle(f64),                  // tuple variant
    Rect { w: f64, h: f64 },      // struct variant
    Empty,                        // unit variant
}

impl Shape {
    fn area(&self) -> f64 {
        match self {
            Shape::Circle(r) => std::f64::consts::PI * r * r,
            Shape::Rect { w, h } => w * h,
            Shape::Empty => 0.0,
        }
    }
}

```

- **No inheritance.** Reuse = composition + traits; polymorphism = `dyn Trait` or generics.
- Receivers: `self` (consumes), `&self`, `&mut self`, or none (associated function).
- Constructors are convention (`new`, `with_*`, `from_*`); `Default::default()` is the standard empty value.
- Fields are private outside the module unless `pub`; privacy is per-module, not per-struct.
- `Drop` is the destructor (`impl Drop for T { fn drop(&mut self) {} }`); it runs on scope exit and cannot be called directly — `drop(x)` is `mem::drop`.
- `#[non_exhaustive]` blocks exhaustive construction/matching downstream.

## 13) Traits

```rust
trait Summary {
    fn summarize(&self) -> String;                  // required
    fn preview(&self) -> String {                   // default method
        let s = self.summarize();
        format!("{}...", &s[..s.len().min(10)])
    }
}

trait Named: Summary { fn name(&self) -> &str; }    // supertrait

trait Container {
    type Item;                                      // associated type
    const CAPACITY: usize = 0;                      // associated const
    fn get(&self, i: usize) -> Option<&Self::Item>;
}

impl Summary for Config {
    fn summarize(&self) -> String { format!("config {}", self.host) }
}

fn notify_dyn(item: &dyn Summary) { println!("{}", item.summarize()); } // dynamic

let items: Vec<Box<dyn Summary>> = vec![
    Box::new(Config::new("a")),
    Box::new(Shape::Circle(1.0)),
];
for i in &items { println!("{}", i.summarize()); }
```

- `impl Trait` parameter = static dispatch (monomorphized); `&dyn Trait` / `Box<dyn Trait>` = vtable dispatch. `Vec<Box<dyn Trait>>` holds heterogeneous types.
- **Object safety**: `dyn` needs no generic methods, no `Self`-returning methods, no associated consts. Opt methods out with `where Self: Sized`.
- **Blanket impl**: `impl<T: Display> MyTrait for T { ... }` implements a trait for every type meeting a bound.
- **Operator overloading** uses `std::ops`: `Add`, `Sub`, `Mul`, `Div`, `Rem`, `Neg`, `AddAssign`, `Index`, `IndexMut`, `Deref`, `PartialEq`, `PartialOrd`.

```rust
use std::ops::Add;

#[derive(Debug, Clone, Copy, PartialEq)]
struct Vec2 { x: f64, y: f64 }

impl Add for Vec2 {
    type Output = Vec2;
    fn add(self, rhs: Vec2) -> Vec2 {
        Vec2 { x: self.x + rhs.x, y: self.y + rhs.y }
    }
}
```

| Derive | Gives / requires |
|---|---|
| `Debug` | `{:?}` formatting |
| `Clone` / `Copy` | `.clone()` / implicit bitwise copy (no heap fields) |
| `PartialEq` / `Eq` | `==`, `!=` / full equivalence (no floats) |
| `PartialOrd` / `Ord` | `<`, `>` / total order (`Ord` needs `Eq`) |
| `Hash` / `Default` | map key / `Default::default()` |

`serde` adds `Serialize`/`Deserialize`; `thiserror` adds `Error`.

## 14) Generics

```rust
fn largest<T: PartialOrd>(list: &[T]) -> &T {
    let mut max = &list[0];
    for item in list { if item > max { max = item; } }
    max
}

struct Pair<T> { a: T, b: T }

impl<T: std::fmt::Display + PartialOrd> Pair<T> {
    fn show_max(&self) {
        if self.a > self.b { println!("{}", self.a); } else { println!("{}", self.b); }
    }
}

fn convert<T, U>(t: T) -> U where T: Into<U> { t.into() }
struct Buffer<const N: usize> { data: [u8; N] }   // const generics (1.51+)

```

- Bounds: `T: Clone + Send + 'static`, inline or in a `where` clause. Higher-ranked: `F: for<'a> Fn(&'a str) -> &'a str`.
- Associated types (`Iterator<Item = i32>`) when there is exactly one logical implementation per type.
- `impl Trait` works in argument and return position; in traits (RPITIT) and `async fn` in traits since 1.75 (not object-safe).
- GATs (`type Item<'a>;`) since 1.65. `PhantomData<T>` marks an unused type parameter. Monomorphization is fast but grows binaries; `dyn` trades speed for size.

## 15) Error Handling

```rust
fn find(id: u32) -> Option<String> {
    if id == 1 { Some("night".into()) } else { None }
}

let name = find(1).unwrap_or_else(|| "anon".into());
let n = find(2).map(|s| s.len()).unwrap_or_default();

fn parse(s: &str) -> Result<i32, std::num::ParseIntError> { s.trim().parse::<i32>() }

fn run() -> Result<(), Box<dyn std::error::Error>> {
    let n = parse("42")?;                            // ? propagates
    let s = std::fs::read_to_string("f.txt")?;       // converted via From
    println!("{n} {}", s.len());
    Ok(())
}
```

| Call | `Option<T>` | `Result<T, E>` |
|---|---|---|
| `unwrap()` / `expect("msg")` | panic on `None` | panic on `Err` |
| `unwrap_or(x)` / `unwrap_or_default()` | fallback value | fallback value |
| `unwrap_or_else(f)` | lazy fallback | lazy fallback |
| `?` | early return `None` | early return `Err(From::from(e))` |
| `map` / `and_then` | transform / chain | transform / chain |
| `ok_or(e)` / `ok()` | Option → Result | Result → Option |

```rust
use std::fmt;

#[derive(Debug)]
enum AppError { Io(std::io::Error), Parse(std::num::ParseIntError), Missing(String) }

impl fmt::Display for AppError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            AppError::Io(e) => write!(f, "io: {e}"),
            AppError::Parse(e) => write!(f, "parse: {e}"),
            AppError::Missing(k) => write!(f, "missing key: {k}"),
        }
    }
}

impl std::error::Error for AppError {
    fn source(&self) -> Option<&(dyn std::error::Error + 'static)> {
        match self { AppError::Io(e) => Some(e), AppError::Parse(e) => Some(e), _ => None }
    }
}

impl From<std::io::Error> for AppError {
    fn from(e: std::io::Error) -> Self { AppError::Io(e) }
}

fn load() -> Result<i32, AppError> {
    let text = std::fs::read_to_string("config.txt")?;   // From<io::Error>
    let n: i32 = text.trim().parse()?;                   // From<ParseIntError>
    if n < 0 { return Err(AppError::Missing("n".into())); }
    Ok(n)
}

fn main() -> Result<(), AppError> { println!("{}", load()?); Ok(()) }
```

- Panic family: `panic!`, `assert!`, `assert_eq!`, `assert_ne!`, `debug_assert!`, `unreachable!`, `todo!`, `unimplemented!`, `dbg!(expr)` (prints and returns the value).
- `Box<dyn Error>` / `Box<dyn Error + Send + Sync>` is the quick "any error" type; requires `Debug`.
- **`anyhow`** (binaries): `anyhow::Result<T>`, `anyhow!("msg")`, `.context("while loading")?`, `bail!`.
- **`thiserror`** (libraries): `#[derive(thiserror::Error, Debug)]`, `#[error("io: {0}")]`, `#[from]`.
- Cleanup is RAII; `Drop` runs on scope exit and during unwinding (unless `panic = "abort"`). No `finally`.
- Panics across FFI are UB — `catch_unwind` or abort. `Result` is `#[must_use]`.

## 16) Ownership and Lifetimes — Deep Dive

```rust
// move: ownership transfers, source becomes invalid
let a = vec![1, 2, 3];
let b = a;
// println!("{a:?}");          // error[E0382]: borrow of moved value

// copy: Copy types duplicate implicitly
let x = 5;
let y = x;                     // both usable
// Copy: integers, floats, bool, char, (), &T, tuples/arrays of Copy

// clone: explicit deep copy


// borrows: shared or exclusive, never both
let mut s = String::from("hello");
let r1 = &s; let r2 = &s;
println!("{r1} {r2}");         // last use -> borrow ends (NLL)
let m = &mut s;
m.push('!');
```

**Rules**: one owner per value; any number of `&T` **or** one `&mut T`; references never outlive the owner; moves invalidate the source, and `Drop` types cannot be `Copy`.

**Lifetime elision**, in order: (1) each elided input lifetime becomes a distinct parameter; (2) exactly one input lifetime is assigned to all elided outputs; (3) `&self`/`&mut self` provides the output lifetime.

```rust
fn first_word(s: &str) -> &str { ... }          // -> fn first_word<'a>(s: &'a str) -> &'a str
fn pick(a: &str, b: &str) -> &str { ... }       // ERROR: ambiguous output lifetime

fn longest<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() >= b.len() { a } else { b }
}

struct Parser<'a> { input: &'a str, pos: usize }

impl<'a> Parser<'a> {
    fn new(input: &'a str) -> Self { Self { input, pos: 0 } }
    fn rest(&self) -> &'a str { &self.input[self.pos..] }   // tied to 'a
}

```

- `'static` as a reference lifetime = valid for the whole program (literals, leaked memory); as a bound `T: 'static` = contains no non-static references.
- Lifetimes are erased at runtime; they only constrain the borrow checker.
- Self-referential/cyclic data: `Rc<RefCell<T>>`, arena crates, or indices instead of references.

**Interior mutability** — mutate through `&T` when the compiler cannot prove it statically:

```rust
use std::cell::{Cell, RefCell};

let c = Cell::new(0);              // Copy values, no borrows handed out
c.set(c.get() + 1);

let list = RefCell::new(vec![1, 2]);
list.borrow_mut().push(3);         // runtime-checked exclusive borrow
let len = list.borrow().len();     // runtime-checked shared borrow
// let a = list.borrow(); let b = list.borrow_mut();   // panics at runtime
```

**Drop order**: locals drop in reverse declaration order; struct fields drop in declaration order after the struct's own `drop`. `drop(x)` moves and drops now; `let _ = x;` does not. Use `mem::{take, replace, swap, forget, ManuallyDrop}` for controlled moves/leaks.

**Temporary lifetime extension**: `let t = &String::from("x");` extends the temporary to the end of the block, but `let s = String::from("x").as_str();` fails (E0716). Bind the owner first.

## 17) Smart Pointers and Interior Mutability

| Type | Ownership | Thread-safe | Cost | Use |
|---|---|---|---|---|
| `Box<T>` | single, heap | if `T: Send` | one allocation | recursive types, trait objects |
| `Rc<T>` | shared, refcount | no (`!Send`) | non-atomic counter | single-thread graphs |
| `Arc<T>` | shared, refcount | yes | atomic counter | sharing across threads |
| `Cell<T>` | single, `Copy` | no (`!Sync`) | zero | counters behind `&self` |
| `RefCell<T>` | single, dynamic borrow | no (`!Sync`) | runtime flag | mutating through `&T` |
| `Mutex<T>` / `RwLock<T>` | shared, locks | yes | OS lock | cross-thread mutable state |
| `Weak<T>` | non-owning | like `Rc`/`Arc` | counter | break cycles, caches |
| `Cow<'a, B>` | borrowed or owned | depends | none until owned | copy-on-write APIs |

```rust
use std::cell::RefCell;
use std::rc::{Rc, Weak};
use std::sync::Arc;


let shared = Rc::new(RefCell::new(vec![1, 2]));   // Rc<RefCell<T>> pattern
let handle = Rc::clone(&shared);
handle.borrow_mut().push(3);
println!("{:?}", shared.borrow());            // [1, 2, 3]

let strong = Rc::new(5);
let weak: Weak<i32> = Rc::downgrade(&strong);
weak.upgrade();                               // Option<Rc<i32>>
drop(strong);
assert!(weak.upgrade().is_none());

use std::borrow::Cow;
fn normalize(s: &str) -> Cow<'_, str> {
    if s.contains(' ') { Cow::Owned(s.replace(' ', "_")) } else { Cow::Borrowed(s) }
}

let data = Arc::new(vec![1, 2, 3]);
let clone = Arc::clone(&data);
std::thread::spawn(move || println!("{:?}", clone));
```

- `Deref` coercion: `&Box<T>`/`&Rc<T>`/`&Arc<T>` → `&T`, `&String` → `&str`, `&Vec<T>` → `&[T]`.
- `RefCell` borrows are runtime-checked: a second `borrow_mut()` panics; use `try_borrow*` in fallible paths.
- `Rc` cycles leak (count never hits zero) — use `Weak` for back-edges. `Rc`/`RefCell` are neither `Send` nor `Sync`.
- `Box::leak` gives `&'static mut T`; `Box::pin` pins for self-referential/future types.

## 18) I/O, Files, and Serde

```rust
use std::fs::{self, File, OpenOptions};
use std::io::{self, BufRead, BufReader, BufWriter, Read, Write};

fn main() -> io::Result<()> {
    let text = fs::read_to_string("in.txt")?;
    let bytes: Vec<u8> = fs::read("in.bin")?;
    fs::write("out.txt", &text)?;

    let mut out = BufWriter::new(File::create("out.txt")?);
    writeln!(out, "lines: {}", text.lines().count())?;
    out.flush()?;

    for (i, line) in BufReader::new(File::open("in.txt")?).lines().enumerate() {
        println!("{}: {}", i + 1, line?);
    }


    let mut input = String::new();
    io::stdin().read_line(&mut input)?;
    print!("{}", input.trim()); io::stdout().flush()?;
    eprintln!("debug output goes to stderr");

    fs::create_dir_all("out/nested")?;
    Ok(())
}
```

```rust
use std::path::{Path, PathBuf};

let p = Path::new("data").join("file.txt");     // PathBuf
let pb: PathBuf = p.with_extension("json");
p.exists(); p.is_file(); p.is_dir();
p.file_name(); p.file_stem(); p.extension(); p.parent();   // Option<...>
p.display(); p.to_str();                        // Option<&str>
```

- `Read`: `read`, `read_to_end`, `read_to_string`, `read_exact`; `BufRead`: `read_line`, `lines`; `Write`: `write_all`, `writeln!`, `flush`.
- Wrap files in `BufReader`/`BufWriter` for many small operations; flush explicitly, since drop swallows flush errors.
- `Path`/`PathBuf` are the `&str`/`String` pair for OS paths and are not necessarily UTF-8.

```rust
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize)]
struct Config {
    name: String,
    #[serde(default)] retries: u32,
    #[serde(rename = "timeoutMs")] timeout_ms: u64,
    #[serde(skip_serializing_if = "Option::is_none")] proxy: Option<String>,
}

let json = serde_json::to_string(&cfg)?;
let back: Config = serde_json::from_str(&json)?;
let value: serde_json::Value = serde_json::from_str(r#"{"a": 1}"#)?;
```

| Format | Crate | API |
|---|---|---|
| JSON | `serde_json` | `to_string`, `from_str`, `to_writer`, `from_reader`, `Value`, `json!` |
| TOML / YAML | `toml` / `serde_yaml` | `to_string`, `from_str` |
| CSV | `csv` | `Reader::from_path`, `deserialize`, `Writer` |
| Temp files | `tempfile` | `NamedTempFile::new()?`, `tempdir()?` |
| Binary | `bincode`, `rmp-serde` | `to_vec`, `from_slice` |

Serde attributes: `rename`, `rename_all = "camelCase"`, `default`, `skip`, `flatten`, `tag`, `alias`, `deny_unknown_fields`.

## 19) Concurrency

```rust
use std::sync::{Arc, Mutex};
use std::thread;

let counter = Arc::new(Mutex::new(0));
let mut handles = vec![];
for _ in 0..4 {
    let c = Arc::clone(&counter);
    handles.push(thread::spawn(move || {     // move closure owns c
        let mut n = c.lock().unwrap();       // guard released at scope end
        *n += 1;
    }));
}
for h in handles { h.join().unwrap(); }
println!("{}", *counter.lock().unwrap());    // 4

use std::sync::mpsc;
let (tx, rx) = mpsc::channel();
for i in 0..3 {
    let tx = tx.clone();
    thread::spawn(move || { tx.send(i * 10).unwrap(); });
}
drop(tx);                                     // close the last sender
for msg in rx { println!("{msg}"); }          // ends when all senders drop

use std::sync::atomic::{AtomicUsize, Ordering};
static HITS: AtomicUsize = AtomicUsize::new(0);
HITS.fetch_add(1, Ordering::Relaxed);
HITS.load(Ordering::Acquire);
HITS.compare_exchange(0, 1, Ordering::SeqCst, Ordering::SeqCst);

let mut data = vec![1, 2, 3];
thread::scope(|s| { s.spawn(|| println!("{:?}", data)); });   // 1.63+
```

- `Send`: safe to move across threads. `Sync`: safe to share `&T`. `Rc`/`RefCell` are neither.
- `Ordering`: use `SeqCst` unless you can justify weaker; `Relaxed` only for independent counters; `Acquire`/`Release` to publish data.
- Deadlock: lock two mutexes in opposite orders in two threads. Lock in a global order or use `try_lock` timeouts.
- Holding a `std::sync::MutexGuard` across `.await` is a compile error (not `Send`) — use `tokio::sync::Mutex`.
- Poisoning: a panic while holding a `Mutex` makes later `lock()` return `Err(PoisonError)`; `.unwrap()` re-panics.
- Extras: `Barrier`, `Condvar`, `OnceLock` (1.70), `LazyLock` (1.80), `parking_lot`, `crossbeam`, `rayon`.

## 20) Async / Await

```rust
use std::time::Duration;
use tokio::time::{sleep, timeout};

async fn work(id: u32) -> u32 {
    sleep(Duration::from_millis(10)).await;
    id * 2
}

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let a = tokio::spawn(work(1));
    let b = tokio::spawn(work(2));
    println!("{} {}", a.await?, b.await?);

    let both = tokio::join!(work(3), work(4));          // wait for all
    println!("{:?}", both);

    match timeout(Duration::from_secs(1), work(5)).await {
        Ok(v) => println!("{v}"),
        Err(_) => println!("timed out"),
    }

    let (tx, mut rx) = tokio::sync::mpsc::channel(8);
    tokio::spawn(async move { tx.send(42).await.unwrap() });
    if let Some(v) = rx.recv().await { println!("{v}"); }

    tokio::select! {                                    // first branch wins
        v = work(6) => println!("done {v}"),
        _ = sleep(Duration::from_millis(5)) => println!("timeout"),
    }

    Ok(())
}
```

- `async fn` returns an anonymous `Future<Output = T>`; nothing runs until `.await`ed by an executor.
- A runtime is required: `tokio`, `async-std`, `smol`. `#[tokio::main]` builds one; `(flavor = "current_thread")` for single-threaded.
- Never block inside async: no `thread::sleep`, no blocking I/O, no `std::sync::Mutex` across `.await`. Use `spawn_blocking` / `tokio::fs`.
- Cancellation = dropping the future; state can be lost mid-way, so make operations idempotent.
- `futures` crate: `join!`, `try_join!`, `select!`, `FutureExt::boxed`, `StreamExt` (`next`, `buffered`).
- `async fn` in traits (1.75) and async closures (1.85) are stable but not dyn-compatible. A future is `Send` only if everything held across `.await` is `Send`.

## 21) Networking

```rust
use std::io::{Read, Write};
use std::net::{TcpListener, TcpStream, UdpSocket};
use std::time::Duration;

let listener = TcpListener::bind("127.0.0.1:8080")?;
for stream in listener.incoming() {
    let mut stream = stream?;
    let mut buf = [0u8; 1024];
    stream.read(&mut buf)?;
    stream.write_all(b"HTTP/1.1 200 OK\r\nContent-Length: 2\r\n\r\nhi")?;
}

let mut stream = TcpStream::connect("example.com:80")?;
stream.set_read_timeout(Some(Duration::from_secs(5)))?;
stream.write_all(b"GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n")?;
let mut response = String::new();
stream.read_to_string(&mut response)?;

let sock = UdpSocket::bind("0.0.0.0:9000")?;      // UDP
let mut buf = [0u8; 512];
let (n, addr) = sock.recv_from(&mut buf)?;
sock.send_to(&buf[..n], addr)?;
```

```rust

let client = reqwest::Client::builder()
    .timeout(std::time::Duration::from_secs(10))
    .build()?;
let resp = client.get("https://example.com/api")
    .header("Accept", "application/json")
    .query(&[("page", "1")])
    .send().await?;
let json: serde_json::Value = resp.json().await?;
```

| Need | Crate |
|---|---|
| HTTP client | `reqwest` (blocking + async), `ureq` (sync, small) |
| HTTP server | `axum`, `actix-web`, `warp`, `hyper` (low level) |
| TLS | `rustls` (pure Rust), `native-tls` (OS) |
| URL parsing | `url` (`Url::parse`, `.join`, `.query_pairs`) |
| WebSocket | `tokio-tungstenite`, `axum::extract::ws` |

- `std` has raw TCP/UDP only — no HTTP client, no URL parser, no TLS.
- Addresses: `"127.0.0.1:80".parse::<SocketAddr>()`, `"example.com:443".to_socket_addrs()`.
- Always set timeouts; the OS default can hang for minutes.

## 22) Time, Math, Random, Environment, Process

```rust
use std::time::{Duration, Instant, SystemTime, UNIX_EPOCH};

let start = Instant::now();
let elapsed: Duration = start.elapsed();
let epoch = SystemTime::now().duration_since(UNIX_EPOCH)?.as_secs();

let x = 2.0_f64;
x.sqrt(); x.abs(); x.powi(3); x.floor(); x.ceil(); x.round(); x.clamp(0.0, 1.0);
std::f64::consts::PI; f64::INFINITY; f64::NAN;

let n: i32 = 42;
n.abs(); n.pow(2); n.signum(); n.leading_zeros(); n.count_ones();
i32::MAX; i32::MIN; u8::MAX;
n.checked_add(1); n.saturating_mul(2); n.wrapping_sub(1); n.overflowing_add(1);

let mut rng = rand::rng();                   // rand 0.9
let dice: u32 = rng.random_range(1..=6);
// rand 0.8 names: thread_rng(), gen_range(1..=6), gen()

let id = uuid::Uuid::new_v4();

use std::collections::hash_map::DefaultHasher;
use std::hash::{Hash, Hasher};
let mut h = DefaultHasher::new();
"abc".hash(&mut h);
let digest = h.finish();

use sha2::{Digest, Sha256};
println!("{:x}", Sha256::digest(b"data"));
// base64::engine::general_purpose::STANDARD.encode(bytes)
// hex::encode(bytes)
```

```rust
use std::env;
use std::process::{Command, ExitCode};

let args: Vec<String> = env::args().collect();

unsafe { env::set_var("KEY", "value") };      // unsafe in edition 2024

let out = Command::new("git").args(["status", "--short"]).output()?;
println!("{}", String::from_utf8_lossy(&out.stdout));
let ok = Command::new("false").status()?.success();

std::process::exit(2);                        // no destructors run
fn main() -> ExitCode { ExitCode::SUCCESS }
```

- `Instant` is monotonic (timeouts, benchmarks); `SystemTime` is wall-clock and can jump.
- `chrono`: `Utc::now()`, `Local::now()`, `.format("%Y-%m-%d %H:%M:%S")`, `NaiveDate::from_ymd_opt(2026, 12, 14)`.
- `env::args()` panics on non-UTF-8; use `args_os()` for paths. `Command` does not use a shell, so arguments are not re-parsed.
- Exit codes: `0` success, `ExitCode::FAILURE` = 1; `process::exit` skips `Drop` (flush first).

## 23) Standard Library Tour

| Module | Gives you |
|---|---|
| `std::fmt` | `Display`, `Debug`, `write!`, `format!` |
| `std::io` | `Read`, `Write`, `BufRead`, `stdin`/`stdout`/`stderr` |
| `std::fs` | `File`, `read`, `write`, `read_dir`, `metadata`, `copy`, `remove_*` |
| `std::path` | `Path`, `PathBuf`, `Component` |
| `std::env` / `std::process` | `args`, `var`, `vars`; `Command`, `exit`, `ExitCode` |
| `std::time` | `Duration`, `Instant`, `SystemTime`, `UNIX_EPOCH` |
| `std::thread` | `spawn`, `join`, `scope`, `sleep`, `available_parallelism` |
| `std::sync` | `Arc`, `Mutex`, `RwLock`, `mpsc`, `OnceLock`, `LazyLock` |
| `std::collections` | `Vec`, `VecDeque`, `HashMap`, `BTreeMap`, `HashSet`, `BTreeSet`, `BinaryHeap` |
| `std::iter` | `Iterator`, `IntoIterator`, `FromIterator`, `repeat`, `once` |
| `std::option` / `std::result` | `Option`, `Result`, combinators, `?` |
| `std::string` / `std::str` | `String`, `FromUtf8Error`, `from_utf8`, `parse` |
| `std::vec` / `std::boxed` | `Vec`, `Drain`, `Box`, `Box::leak`, `Box::pin` |
| `std::rc` / `std::cell` | `Rc`, `Weak`; `Cell`, `RefCell`, `OnceCell` |
| `std::cmp` / `std::hash` | `Ord`, `PartialOrd`, `Ordering`, `Reverse`; `Hash`, `Hasher` |
| `std::num` | `ParseIntError`, `NonZeroU32`, `Wrapping`, `Saturating` |
| `std::ffi` / `std::os` | `CStr`, `CString`, `OsStr`, `OsString`; `PermissionsExt` |
| `std::mem` / `std::ptr` | `size_of`, `swap`, `take`, `forget`; `null`, `read`, `write` |
| `std::convert` / `std::borrow` | `From`, `Into`, `TryFrom`, `AsRef`; `Borrow`, `Cow` |
| `std::error` / `std::panic` | `Error`, `source`; `catch_unwind`, `set_hook` |

## 24) Testing and Benchmarks

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn add_works() {
        assert_eq!(add(1, 2), 3);
        assert!(add(0, 0) == 0, "zero plus zero");
    }

    #[test]
    #[should_panic(expected = "boom")]
    fn panics_with_message() { panic!("boom"); }

    #[test]
    fn returns_result() -> Result<(), Box<dyn std::error::Error>> {
        let n: i32 = "42".parse()?;
        assert_eq!(n, 42);
        Ok(())
    }

    #[test]
}
```

```rust
// tests/integration.rs — uses the crate as an external user
use my_crate::add;

#[test]
fn public_api() { assert_eq!(add(2, 2), 4); }
```

```bash
cargo test                          # unit + integration + doc tests
cargo test add_works                # filter by name
cargo test -- --nocapture           # show stdout
cargo test -- --ignored             # only #[ignore]
```

- Doc tests: code in `///` fences is compiled and run; ` ```no_run `, ` ```ignore `, ` ```compile_fail ` control it.
- Table-driven: loop over `[(input, expected); N]`, or use `rstest` for parametrized cases.
- Mocking: `mockall` (`#[automock]`, `.expect_method().returning(...)`), `wiremock`/`httpmock` for HTTP, trait fakes otherwise.
- Coverage: `cargo llvm-cov` (cargo-llvm-cov), `cargo tarpaulin` on Linux.

```rust
// benches/add.rs, with [[bench]] name = "add" harness = false
use criterion::{black_box, criterion_group, criterion_main, Criterion};

fn bench_add(c: &mut Criterion) {
    c.bench_function("add", |b| b.iter(|| black_box(1 + 2)));
}

criterion_group!(benches, bench_add);
criterion_main!(benches);
```

## 25) Build, Dependencies, Publishing

```bash
cargo new app / cargo new --lib mylib / cargo init
cargo build                    # debug -> target/debug/
cargo build --release          # optimized -> target/release/
cargo check                    # type-check only, fastest loop
cargo run -- arg1 arg2
cargo clean
cargo fix --edition

cargo add serde --features derive
cargo remove serde
cargo update                       # bump within semver ranges
cargo update -p serde --precise 1.0.210
cargo tree                         # dependency graph
cargo tree -i serde                # who depends on serde
cargo tree -d                      # duplicate versions
```

| Requirement | Meaning |
|---|---|
| `"1.2.3"` | `^1.2.3` → `>=1.2.3, <2.0.0` |
| `"0.2.3"` | `>=0.2.3, <0.3.0` (0.x is special) |
| `"~1.2"` | `>=1.2.0, <1.3.0` |
| `"=1.2.3"` | exactly `1.2.3` |
| `">=1.2, <1.5"` | explicit range |
| `"*"` | any version (avoid) |

```toml
[profile.release]
opt-level = 3
lto = "thin"            # or true for max optimization
codegen-units = 1       # better code, slower compile
panic = "abort"         # smaller binary, no unwinding
strip = true            # drop symbols (1.59+)
```

- `Cargo.lock` records exact versions: commit for binaries, optional for libraries.
- `[patch]` overrides a dependency source; `.cargo/config.toml` holds aliases, registries, rustflags.
- Publishing needs `description`, `license`, and `src/lib.rs`: `cargo package --list`, `cargo publish --dry-run`, `cargo login`, `cargo publish`, `cargo yank --version 0.1.0`.
- Versions are immutable on crates.io; docs.rs builds with `--all-features`.
- Workspace: `cargo build -p member`, `cargo test --workspace`, `cargo publish -p member`.

## 26) Debugging, Profiling, Performance

```bash
RUST_BACKTRACE=1 cargo run            # backtrace on panic
RUST_LOG=debug cargo run              # with env_logger / tracing-subscriber
cargo clippy --all-targets -- -D warnings
cargo fmt --check
cargo expand                          # macro-expanded source
cargo +nightly miri test              # UB detection
rust-gdb ./target/debug/app
cargo flamegraph --bin app
cargo llvm-cov --html                 # coverage
```

- `dbg!(x)` prints `file:line` plus the value to stderr and returns `x`; `{:#?}` pretty-prints any `Debug` value.
- Miri catches use-after-free, out-of-bounds, uninitialized reads and aliasing violations in `unsafe` code (slow, nightly).
- Sanitizers: `RUSTFLAGS="-Zsanitizer=address" cargo +nightly run` (nightly).
- `cargo check` for fast feedback, `clippy` for correctness/idioms, `rustfmt` to keep diffs clean.
- Logging: `log` + `env_logger` (simple), `tracing` + `tracing-subscriber` (structured, async-aware).

Performance checklist: pre-allocate (`Vec::with_capacity`); take `&str`/`&[T]`; iterators compile to the same code as loops; avoid `clone()` in hot paths and `collect()` you immediately re-iterate; prefer `Option<&T>` returns; use a fast hasher for non-adversarial keys; `Box` large enum variants; `#[inline]` tiny cross-crate fns; LTO + `codegen-units = 1` for release. Measure with `criterion`, `perf`, `flamegraph`, `hyperfine`.

## 27) Security

- **Validate at the boundary**: parse into typed values (`u32`, enums, newtypes); never trust lengths, paths or IDs.
- **Injection**: parameterized queries (`sqlx::query!`, `diesel`); for processes use `Command::new(prog).arg(x)`, never `sh -c` with user input.
- **Path traversal**: reject `..`, `fs::canonicalize` and check the prefix, or inspect `Path::components()`.
- **Secrets**: env or a secret store; never commit `.env`, `*.pem`, `*.key`. `Debug` derives can leak — implement it manually for credential types.
- **Crypto**: `ring`, `rustls`, `sha2`, `aes-gcm`, `argon2`, `ed25519-dalek`; never implement primitives; compare with `subtle::ConstantTimeEq`.
- **Randomness**: `rand::rng()` for tokens, `OsRng` for keys; never a fixed seed for security.
- **Deserialization**: serde is not a sandbox — bound input size, `deny_unknown_fields` where appropriate, no `bincode` on untrusted input without limits.
- **Overflow / panics as DoS**: `checked_*` for sizes, `overflow-checks = true` in parsers, no `unwrap()` on attacker input.
- **Unsafe**: minimize, annotate `// SAFETY:`, gate with `#![forbid(unsafe_code)]` where possible.
- **Dependencies**: `cargo audit` (RustSec), `cargo deny check` (licenses, bans, sources), `cargo tree -d`.
- **Files/TLS**: `PermissionsExt::set_mode(0o600)` for secrets, `tempfile` for temp files, never disable certificate verification outside tests.

## 28) Unsafe and FFI

```rust
let x = 42;
let p: *const i32 = &x;          // creating raw pointers is safe

/// # Safety
/// `p` must be valid, aligned, and point to an initialized `i32`.
unsafe fn read(p: *const i32) -> i32 {
}

#[repr(C)]
struct Point { x: f64, y: f64 }  // C-compatible layout

unsafe extern "C" {              // edition 2024 requires `unsafe extern`
    fn abs(input: i32) -> i32;
}

#[unsafe(no_mangle)]             // edition 2024 attribute form
pub extern "C" fn add(a: i32, b: i32) -> i32 { a + b }

```

- `unsafe` unlocks: deref raw pointers, call unsafe fns, touch `static mut`, implement unsafe traits, read union fields. It does **not** disable the borrow checker.
- **Soundness**: pointers non-null, aligned, dereferenceable, initialized; `&mut T` unique; no data races; no uninitialized reads (`MaybeUninit`); lifetimes upheld; `repr(Rust)` layout is unspecified.
- `unsafe_op_in_unsafe_fn` warns in edition 2024 — use explicit `unsafe { }` inside `unsafe fn`.
- `mem::transmute` reinterprets bits and is almost always wrong; prefer `from_ne_bytes`, `to_bits`, `pointer::cast`.
- `union U { a: u32, b: f32 }` — reading any field is unsafe; use for FFI/layout only.
- `bindgen` (C headers → Rust), `cbindgen` (Rust → C headers), `cxx`/`pyo3` (safe C++/Python bridges).
- `Box::into_raw` + `Box::from_raw` hand ownership across FFI; `CString`/`CStr` for NUL-terminated strings.
- Keep exported symbols `panic = "abort"` or catch panics at the boundary — unwinding across FFI is UB.

## 29) Macros

```rust
macro_rules! square {
    ($x:expr) => { $x * $x };
}

macro_rules! hashmap {
    ($($k:expr => $v:expr),* $(,)?) => {{
        let mut m = std::collections::HashMap::new();
        $( m.insert($k, $v); )*
        m
    }};
}

macro_rules! getters {
    ($($field:ident),* $(,)?) => {
        $( pub fn $field(&self) -> &str { &self.$field } )*
    };
}

struct User { name: String, email: String }
impl User { getters!(name, email); }

fn main() {
    println!("{}", square!(4));
    let m = hashmap! { "a" => 1, "b" => 2 };
}
```

- Fragment specifiers: `expr`, `stmt`, `ty`, `pat`, `path`, `ident`, `tt`, `item`, `literal`, `block`, `meta`, `vis`, `lifetime`.
- Repetition: `$( ... )*` zero+, `+` one+, `?` optional; separators `$( ... ),*`; trailing comma `$(,)?`.
- Hygiene: identifiers created inside the macro do not collide with call-site names; use `$crate::` for the defining crate's items.
- `macro_rules!` is textual and order-sensitive; `#[macro_export]` puts it at the crate root; `#[macro_use]` imports from a crate.
- `macro_rules!` cannot create identifiers or inspect types — that requires procedural macros.

| Proc macro | Form | Example |
|---|---|---|
| derive | `#[proc_macro_derive(Foo)]` | `#[derive(Serialize)]` |
| attribute | `#[proc_macro_attribute]` | `#[tokio::main]`, `#[test]` |

Proc-macro crates set `proc-macro = true` and can only export macro functions; the usual stack is `syn` (parse), `quote` (emit), `proc-macro2` (testable tokens). Macros expand before type checking; inspect with `cargo expand`.

## 30) Idioms and Style

| Item | Convention |
|---|---|
| Functions, variables, modules, crates | `snake_case` |
| Types, traits, enum variants | `CamelCase` |
| Constants, statics | `SCREAMING_SNAKE_CASE` |
| Lifetimes | short lowercase: `'a`, `'de` |
| Constructor | `new`, `with_capacity`, `from_*` |
| Conversion | `From`/`Into` (infallible), `TryFrom` (fallible), `as_*` (cheap borrow), `to_*` (copy), `into_*` (consume) |
| Getter | `fn name(&self) -> &str` — no `get_` prefix |
| Builder | `Config::builder().host("x").build()` |
| Errors | `thiserror` in libraries, `anyhow` in binaries |
| Parameters | `&str` not `&String`, `&[T]` not `&Vec<T>`, `impl AsRef<Path>` for paths |

- Run `cargo fmt` and `cargo clippy -- -D warnings` in CI; enable `clippy::pedantic` selectively.
- Prefer `?` over `match` for propagation, `if let`/`let else` over nested `match` for one variant.
- Keep `unsafe` blocks small and annotated; re-export a curated API with `pub use`; document every public item with a runnable example.

## 31) Common Pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Use after move | `E0382: borrow of moved value` | borrow, `clone()`, or restructure ownership |
| `&mut` plus `&` alive | `E0502: cannot borrow as mutable` | shorten scopes, split structs, `RefCell` |
| Returning a ref to a local | `E0515` / `E0106` | return owned data or add a lifetime parameter |
| `unwrap()` in production | panic on `None`/`Err` | `?`, `expect("context")`, handle the case |
| Indexing `v[i]` | panic out of bounds | `v.get(i)` → `Option<&T>` |
| Integer overflow | debug panic, release wrap | `checked_*`, `saturating_*`, `overflow-checks` |
| `String` vs `&str` | needless allocation, type errors | take `&str`, return `String` when owning |
| Temporary dropped early | `E0716` | bind the owner to a `let` first |
| `RefCell` double borrow | runtime panic | `try_borrow`, restructure, or `Cell` |
| `Rc` cycle | memory leak | `Weak` for back-references |
| `Mutex` double lock | deadlock | drop the guard or use one lock |
| Lock held across `.await` | future not `Send`, stalls | scope the guard, `tokio::sync::Mutex` |
| `clone()` everywhere | slow, hides bugs | borrow; clone only at API boundaries |
| Float equality | `0.1 + 0.2 != 0.3` | epsilon compare or integers |
| `HashMap` order | nondeterministic tests/output | `BTreeMap` or sort keys |
| `as` truncation | silent data loss | `try_from` / `try_into` |
| `drop` skipped | `process::exit`, `mem::forget`, `panic=abort` | flush/cleanup explicitly |
| `?` in `main` | needs a `Result` return type | `fn main() -> Result<(), E>` |

## 32) Version Timeline and Modern Features

| Version | Feature |
|---|---|
| 1.0 (2015) | first stable release, edition 2015 |
| 1.31 (2018) | edition 2018, `dyn Trait`, NLL borrow checker |
| 1.39 (2019) | `async`/`await` |
| 1.45 (2020) | saturating float→int `as` casts |
| 1.51 (2021) | const generics (MVP) |
| 1.56 (2021) | edition 2021, disjoint closure captures |
| 1.62 (2022) | `cargo add` |
| 1.63 (2022) | scoped threads, `array::from_fn` |
| 1.65 (2022) | `let`-`else`, GATs |
| 1.70 (2023) | `OnceLock`, `Option::is_some_and` |
| 1.75 (2023) | `async fn` in traits, RPITIT |
| 1.80 (2024) | `LazyLock`, `LazyCell` |
| 1.85 (2025) | edition 2024, async closures |
| 1.88 (2025) | let-chains in `if`/`while` |

Edition 2024: `unsafe extern` blocks, `#[unsafe(no_mangle)]`, `gen` reserved, `static mut` references denied, tail-expression temporary scopes, RPIT lifetime capture changes, `unsafe_op_in_unsafe_fn` warn-by-default.

## 33) Command Appendix

```bash
# toolchain
rustup update && rustup show
rustup default stable
rustup override set nightly
rustup component add clippy rustfmt rust-analyzer
rustup component add miri --toolchain nightly

# project
cargo new app / cargo new --lib mylib / cargo init

# build and run
cargo build            # debug -> target/debug/
cargo build --release  # optimized
cargo check            # type-check only
cargo run -- args

# test and bench
cargo test
cargo test name -- --nocapture
cargo test --workspace
cargo +nightly miri test

# quality
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo audit && cargo deny check
cargo expand

# docs
cargo doc --no-deps --open

# dependencies
cargo add serde --features derive
cargo update -p serde --precise 1.0.210
cargo tree
cargo tree -d

# debug and profile
RUST_BACKTRACE=1 cargo run
rust-gdb ./target/debug/app
cargo flamegraph --bin app

# publish
cargo login
cargo publish --dry-run
cargo publish
cargo yank --version 0.1.0
```

## 34) Official Resources

- The Rust Programming Language (book): https://doc.rust-lang.org/book/
- Standard library API: https://doc.rust-lang.org/std/
- Language reference: https://doc.rust-lang.org/reference/
- Cargo book: https://doc.rust-lang.org/cargo/
- Clippy lint list: https://doc.rust-lang.org/clippy/
- Edition guide: https://doc.rust-lang.org/edition-guide/
- The Rustonomicon (unsafe): https://doc.rust-lang.org/nomicon/
- RustSec advisories: https://rustsec.org/
- Crates registry: https://crates.io/ · docs: https://docs.rs/
- Release notes: https://releases.rs/ · blog: https://blog.rust-lang.org/
- Project home: https://www.rust-lang.org/
