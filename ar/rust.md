# Rust — Cheat Sheet

> Rust 2021/2024 · `rustup`, `cargo`.

## 1) المشروع

```bash
cargo new app
cd app
cargo run
cargo build --release
cargo test
cargo fmt
cargo clippy -- -D warnings
cargo add serde serde_json
```

```rust
fn main() {
    println!("hello {}", "night");
}
```

## 2) المتغيرات والأنواع

```rust
let x = 5;            // غير قابل للتعديل
let mut y = 10;       // قابل للتعديل
y += 1;

const MAX: u32 = 100;
static NAME: &str = "npx";

let n: i64 = -42;
let f: f64 = 3.14;
let b: bool = true;
let c: char = 'A';
let s: &str = "literal";          // مرجع نصي ثابت
let owned: String = String::from("hello");
let t: (i32, &str) = (1, "a");
let arr: [i32; 3] = [1, 2, 3];
let v: Vec<i32> = vec![1, 2, 3];
```

| النوع | ملاحظة |
|---|---|
| `i8 i16 i32 i64 i128 isize` | موقّع |
| `u8 u16 u32 u64 u128 usize` | غير موقّع |
| `f32 f64` | عشري |
| `bool` `char` | |
| `String` | مملوك، قابل للنمو |
| `&str` | شريحة نصية |
| `Option<T>` | قيمة أو لا شيء |
| `Result<T, E>` | نجاح أو خطأ |

## 3) الملكية والاستعارة (Ownership)

```rust
let s1 = String::from("hi");
let s2 = s1;            // نقل (move) — s1 لم يعد صالحاً
// println!("{s1}");    // خطأ وقت الترجمة

let s3 = s2.clone();    // نسخة

fn take(s: String) { }          // يملك
fn borrow(s: &String) { }       // يستعير للقراءة
fn change(s: &mut String) { s.push('!'); }

let mut name = String::from("n");
change(&mut name);

let r = &name;          // مراجع مشتركة متعددة مسموحة
// let m = &mut name;   // خطأ مع وجود &name حي
```

قواعد:
- مالك واحد لكل قيمة.
- إما مراجع `&T` متعددة أو مرجع `&mut T` واحد (وليس معاً).
- المراجع لا تعيش أطول من الأصل.

### Lifetimes

```rust
fn longest<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() > b.len() { a } else { b }
}

struct Parser<'a> {
    input: &'a str,
}
```

## 4) التحكم والمطابقة

```rust
if x > 0 { } else if x == 0 { } else { }

for i in 0..5 { }          // 0..4
for i in 0..=5 { }         // 0..5
for item in &v { }
while cond { }
loop { break; }

match value {
    0 => println!("zero"),
    1 | 2 => println!("one or two"),
    n if n > 10 => println!("big {n}"),
    3..=9 => println!("mid"),
    _ => println!("other"),
}
```

```rust
let Some(x) = opt else { return; };
let Ok(v) = res else { return; };
```

## 5) Option و Result

```rust
fn find(id: u32) -> Option<String> {
    if id == 1 { Some("night".into()) } else { None }
}

let name = find(1).unwrap_or_else(|| "anon".into());
if let Some(n) = find(1) { println!("{n}"); }

fn parse(s: &str) -> Result<i32, std::num::ParseIntError> {
    s.trim().parse::<i32>()
}

let n = parse("42")?;          // داخل دالة ترجع Result
```

## 6) الدوال والـclosures

```rust
fn add(a: i64, b: i64) -> i64 { a + b }

fn div(a: f64, b: f64) -> Option<f64> {
    (b != 0.0).then(|| a / b)
}

let double = |x: i32| x * 2;
let sum: i32 = (1..=5).map(|x| x * x).sum();
```

## 7) Structs وEnums

```rust
#[derive(Debug, Clone, PartialEq)]
struct Point { x: f64, y: f64 }

impl Point {
    fn new(x: f64, y: f64) -> Self { Self { x, y } }
    fn dist(&self) -> f64 { (self.x.powi(2) + self.y.powi(2)).sqrt() }
}

enum Shape {
    Circle(f64),
    Rect { w: f64, h: f64 },
}

fn area(s: &Shape) -> f64 {
    match s {
        Shape::Circle(r) => std::f64::consts::PI * r * r,
        Shape::Rect { w, h } => w * h,
    }
}
```

## 8) Traits وGenerics

```rust
trait Describe {
    fn describe(&self) -> String;
}

impl Describe for Point {
    fn describe(&self) -> String { format!("({}, {})", self.x, self.y) }
}

fn print_all<T: Describe>(items: &[T]) {
    for i in items { println!("{}", i.describe()); }
}

fn print_dyn(items: &[Box<dyn Describe>]) {
    for i in items { println!("{}", i.describe()); }
}
```

## 9) الحاويات والتكرار

```rust
let mut v = vec![3, 1, 2];
v.push(4); v.pop();
v.sort();
v.iter().map(|x| x * 2).filter(|x| *x > 2).collect::<Vec<_>>();

let mut m = std::collections::HashMap::new();
m.insert("a", 1);
m.entry("b").or_insert(2);
for (k, val) in &m { }

let set: std::collections::HashSet<i32> = [1, 2, 2].into_iter().collect();
```

## 10) سلاسل وI/O

```rust
use std::io::{self, Write};

let mut input = String::new();
io::stdin().read_line(&mut input).expect("read");
let text = input.trim();

let joined = ["a", "b"].join("-");
let s = format!("{}-{}", 1, 2);

let file = std::fs::read_to_string("data.txt")?;
std::fs::write("out.txt", "hello\n")?;
```

## 11) الخيوط

```rust
use std::thread;
use std::sync::{Arc, Mutex};

let counter = Arc::new(Mutex::new(0));
let mut handles = vec![];

for _ in 0..4 {
    let c = Arc::clone(&counter);
    handles.push(thread::spawn(move || {
        let mut n = c.lock().unwrap();
        *n += 1;
    }));
}
for h in handles { h.join().unwrap(); }
```

## 12) Cargo وmodules

```toml
# Cargo.toml
[dependencies]
serde = { version = "1", features = ["derive"] }
serde_json = "1"
```

```rust
mod math;
use math::add;
pub fn hello() {}
```

```rust
// src/main.rs
use std::collections::HashMap;
```

## 13) أخطاء شائعة

| الخطأ | الحل |
|---|---|
| استخدام بعد `move` | `.clone()` أو إعادة تصميم الملكية |
| `&mut` مع `&` في نفس الوقت | نطاق أقصر أو `RefCell` |
| `unwrap()` في الإنتاج | `?` أو `expect("context")` |
| نسخ ثقيل غير ضروري | تمرير `&T` |
| فهرسة `v[i]` قد تفشل | `v.get(i)` |
| `String` مقابل `&str` | المعاملات `&str` |
| `return` في آخر تعبير | بدون `;` |

## 14) أدوات

```bash
cargo doc --open
cargo tree
cargo audit
rustc --explain E0382
```
