# Rust — Cheat Sheet

> إصدارات Rust 2021/2024 · إدارة `rustup` + `cargo` · الملكية، تجريدات بصفر تكلفة، بلا جامع قمامة.

## 1) نظرة عامة

- **النموذج**: متعدد الأنماط — أمري (imperative)، وظيفي (مكررات وأنواع بيانات جبرية ADT)، تعميم (generic)، قائم على السمات. لا صفوف ولا وراثة.
- **نظام الأنواع**: ثابت (static) وقوي واسمي (nominal)، مع استنتاج محلي للأنواع، ممنوع التحويل الرقمي الضمني، ولا يوجد `null`.
- **الذاكرة**: لا جامع قمامة — الملكية والاستعارة تُفحصان وقت الترجمة، المكدس افتراضياً والكومة عبر المؤشرات الذكية، وتنظيف حتمي عبر RAII.
- **التنفيذ**: ترجمة مسبقة (AOT) إلى كود أصلي عبر LLVM (`rustc`)، زمن تشغيل ضئيل، وإمكانية `#![no_std]` للأنظمة المدمجة.
- **التزامن**: خيوط مع منع سباقات البيانات عبر `Send`/`Sync`، و`async`/`await` على الـ futures مع زمن تشغيل (tokio، smol).
- **الأخطاء**: `Option<T>` للغياب، `Result<T, E>` للفشل، `panic!` للأخطاء البرمجية؛ لا استثناءات.
- **الإصدارات (editions)**: 2015، 2018، 2021، 2024 (من 1.85+ باختيار كل crate)، ونسخة مستقرة جديدة كل 6 أسابيع approx.
- **الاستخدامات الشائعة**: أنظمة وخوادم، أدوات سطر أوامر، واجهات خلفية للويب، أنظمة مدمجة، واجهات أصلية عبر FFI، ومترجمات ومحركات.

## 2) التثبيت وسلسلة الأدوات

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
rustc --explain E0382                # explain an error code
```

| الأداة | الدور |
|---|---|
| `rustup` | مدير سلاسل الأدوات والمكونات والأهداف (targets) |
| `rustc` | المترجم (واجهة LLVM الخلفية) |
| `cargo` | نظام البناء، مدير الحزم، مشغّل الاختبارات |
| `rust-analyzer` | خادم LSP للمحررات |
| `clippy` | المدقق الإملائي/اللِنتر (أكثر من 500 قاعدة) |
| `rustfmt` | منسّق الكود |
| `rustdoc` | الوثائق واختبارات الوثائق (doc tests) |
| `miri` | كاشف السلوك غير المعرّف في `unsafe` (nightly) |
| `rust-gdb` / `rust-lldb` | أغلفة مصحح مع طابعات مهيأة لأنواع Rust |

تُضبط الإصدارات في `Cargo.toml` (`edition = "2024"`)، والأمر `cargo new` يختار أحدث إصدار يدعمه toolchain المثبت لديك. استخدم `rustup run nightly cargo ...` أو `cargo +nightly ...` لتشغيل أمر على سلسلة nightly دون تغيير الافتراضي، و`rustup target add wasm32-unknown-unknown` للتجميع لأهداف أخرى.

## 3) بنية المشروع ونقطة الدخول والتعليقات والكلمات المحجوزة

```text
app/
|-- Cargo.toml            # manifest
|-- src/
|   |-- main.rs           # binary crate root -> fn main()
|   |-- lib.rs            # library crate root
|   `-- math.rs           # module `math`
|-- tests/
|   `-- integration.rs    # integration tests
`-- benches/
    `-- add.rs            # benchmarks
```

```rust
fn main() { println!("hello {}", "night"); }

// main may also return a Result and propagate errors with ?
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let n: i32 = "42".parse()?;
    println!("{n}");
    Ok(())
}
```

```rust
// line comment
/* block comment, /* nestable */ still a comment */
/// Outer doc comment -- documents the next item, runs as a doc test.
//! Inner doc comment -- documents the enclosing module or crate.
```

- التسمية: `snake_case` للدوال والمتغيرات والوحدات، و`CamelCase` للأنواع والسمات والتعدادات، و`SCREAMING_SNAKE_CASE` للثوابت والثوابت الساكنة، و`'a` لفترات الحياة (lifetimes).
- التعليق `// SAFETY:` يشرح لماذا كتلة `unsafe` سليمة.
- الكلمات المحجوزة العاملة: `as break const continue crate else enum extern false fn for if impl in let loop match mod move mut pub ref return self Self static struct super trait true type unsafe use where while async await dyn`.
- الكلمات المحجوزة المستقبلية: `abstract become box do final macro override priv typeof unsized virtual yield try gen`.

## 4) الأنواع والأحرف الحرفية

| النوع | الحجم | المدى |
|---|---|---|
| `i8` / `u8` | 1 بايت | −128...127 / 0...255 |
| `i16` / `u16` | 2 بايت | −32 768...32 767 / 0...65 535 |
| `i32` / `u32` | 4 بايت | ±2 147 483 648 / 0...4 294 967 295 (`i32` الافتراضي) |
| `i64` / `u64` | 8 بايت | ±9.22×10^18 / 0...1.84×10^19 |
| `i128` / `u128` | 16 بايت | ±1.7×10^38 / 0...3.4×10^38 |
| `isize` / `usize` | كلمة الجهاز | بحجم المؤشر؛ `usize` للأطوال والفهارس |

| النوع | ملاحظة |
|---|---|
| `f32` / `f64` | IEEE-754، 4/8 بايت (`f64` الافتراضي) |
| `bool` | `true` / `false`، بايت واحد |
| `char` | قيمة يونيكود قياسية (scalar)، 4 بايت: `'A'`، `'\u{1F600}'` |
| `()` / `!` | نوع الوحدة (unit) / النوع الذي لا يعود أبداً (never) |

```rust
let dec = 98_222;             // i32 by default
let hex = 0xff;
let oct = 0o77;
let bin = 0b1111_0000;
let byte = b'A';              // u8 = 65
let raw = r"C:\path\to\file"; // raw string, no escapes

let a = 5_i32;
let t: (i32, &str, bool) = (1, "a", true);
let arr: [i32; 3] = [1, 2, 3];    // fixed size, stack
let slice: &[i32] = &arr[1..];    // unsized view: pointer + length
let r: &i32 = &a;                 // shared reference
let m: &mut i32 = &mut a;         // exclusive reference
let p: *const i32 = &a;           // raw pointer (deref needs unsafe)
type Kilometers = i64;            // alias: same type
struct Meters(f64);               // newtype: distinct type, zero cost
```

- النوع `str` شريحة UTF-8 غير محددة الحجم؛ النوع `&str` يستعيرها، والنوع `String` يملك مخزناً قابلاً للنمو على الكومة. النوعان `&[T]` و`&mut [T]` شريحتان (slices)، والمصفوفات تتحول تلقائياً إلى شرائح.
- المراجع غير فارغة أبداً (non-null)، ومحاذاة صحيحة، وصالحة طوال فترة حياتها.

```rust
let x = 300_i32 as u8;             // 44 -- truncation, unchecked
let f = 3.99_f64 as i32;           // 3 -- truncates toward zero
let sat = 1e30_f64 as i64;         // i64::MAX -- float->int saturates (1.45+)
let n: i32 = "42".parse().unwrap(); // FromStr
let m = i32::from(7u8);            // From / Into, infallible
let k = u8::try_from(300i32);      // Result<u8, TryFromIntError>
let s = String::from("x");
let b = s.as_bytes();              // &[u8]
let owned = b.to_vec();            // Vec<u8>
```

العامل `as` مُفقد للمعلومات وغير مُتحقق منه؛ النوعان `From`/`Into` كاملان (لا فشل)؛ والنوعان `TryFrom`/`TryInto` يعيدان `Result`. لا تستخدم `as` أبداً حيث `try_from` هي الصحيحة. ترتيب النوع `(A, B)` زوج (tuple) والوصول عبر `.0` و`.1` أو تفكيك النمط، ومصفوفة `[T; N]` طولها ثابت وقت الترجمة بينما `Vec<T>` يتغير حجمه زمن التشغيل.

## 5) المتغيرات والثوابت والنطاق والتظليل

```rust
let x = 5;                 // immutable by default
let mut y = 10;            // mutable binding
y += 1;
let x = x + 1;             // shadowing: new binding, may change type

const MAX: u32 = 100;      // compile-time constant, inlined at each use
static NAME: &str = "npx"; // fixed address, one instance for the program
static mut COUNTER: u32 = 0; // unsafe to access; avoid in new code
```

- الثابت `const` يُدمج في كل موضع استعمال، بينما `static` له عنوان واحد ويمكن أن يكون `mut` (بوصول غير آمن) أو `thread_local!` لكل خيط.
- التظليل (shadowing) ليس تعديلاً: الربط القديم يبقى حياً لكن يتعذر الوصول إليه حتى نهاية النطاق، ويمكن أن يغيّر النوع.
- نطاق الكتلة: `{ let inner = 1; }` يُنزِل `inner` عند `}`. يجوز ترك `let` دون تهيئة إذا أُثبت التعيين قبل الاستعمال. قابلية التعديل خاصية للربط (binding) لا للقيمة، والقيمة نفسها قد تُعدّل عبر مرجع `&mut` أو قابلية داخلية.

## 6) العوامل والأولوية

| المجموعة | العوامل |
|---|---|
| حسابي | `+ - * / %`، أحادي `-` |
| مقارنة | `== != < > <= >=` |
| منطقي | `&& \|\| !` (تقصير داري short-circuit) |
| بتّي | `& \| ^ ! << >>` |
| إسناد | `= += -= *= /= %= &= \|= ^= <<= >>=` |
| نطاق / محاولة / مرجع | `..` `..=` · `?` · `&` `&mut` `*` · `as` |

لا يوجد `++`/`--` (استخدم `+= 1`). لا يوجد عامل ثلاثي — الشرط `if` تعبير (expression): `let m = if x > 0 { "pos" } else { "neg" };`. العامل `!` المحذّر يعني عدم المساواة للأنواع القابلة للمقارنة، ويعني النفي المنطقي/البتّي حسب النوع، ولا يوجد عامل انتماء `in` للمجموعات في العوامل (يُستخدم في حلقة `for` أو دوال).

| المستوى | العوامل |
|---|---|
| 1 | `::` `.` `.0` `()` `[]` |
| 2 | `?` |
| 3 | أحادي `- ! * & &mut` |
| 4 | `as` |
| 5 | `* / %` |
| 6 | `+ -` |
| 7 | `<< >>` |
| 8 | `&` ثم `^` ثم `\|` |
| 9 | `== != < > <= >=` |
| 10 | `&&` ثم `\|\|` |
| 11 | `.. ..=` |
| 12 | `= += ...`، `return`، `break`، الإغلاقات |

فيض الأعداد الصحيحة: **بنى التصحيح تسبب هلعاً (panic)**، وبنى الإصدار تلتف (wrap) ما لم يُفعّل `overflow-checks = true`؛ استخدم `wrapping_*`، `saturating_*`، `checked_*`، `overflowing_*` لتقرير نتيجة صريحة. القسمة على صفر عدد صحيح تسبب هلعاً دائماً، والعائمات تنتج `inf`/`NaN`.

## 7) السلاسل النصية والنصوص

```rust
let lit: &'static str = "hello";           // borrowed, immutable
let owned: String = String::from("hello"); // heap, growable

let n_bytes = owned.len();                 // bytes, not chars
let n_chars = owned.chars().count();       // Unicode scalar values
let bytes = owned.as_bytes();
let view = owned.as_str();
owned.push('!');
owned.push_str(" more");
owned.insert_str(0, ">> ");
owned.pop();
owned.truncate(3);
let upper = owned.to_uppercase();
let trimmed = owned.trim();
let cut = owned.trim_end_matches('!');
let has = owned.contains("ell");
let starts = owned.starts_with("he");
let ends = owned.ends_with("lo");
let idx = owned.find("ll");               // Option<usize> byte index
let parts: Vec<&str> = owned.split(',').collect();
let words: Vec<&str> = owned.split_whitespace().collect();
let lines: Vec<&str> = owned.lines().collect();
let rev: String = owned.chars().rev().collect();
let tripled = owned.repeat(3);
let stripped = owned.strip_prefix("he"); // Option<&str>
```

```rust
let sub = &owned[0..2];       // byte range, panics off a char boundary
let safe = owned.get(0..2);   // Option<&str>, never panics
let ch = owned.chars().nth(1); // Option<char>
```

```rust
let joined = ["a", "b"].join("-");
let padded = format!("|{:>8}|{:<8}|{:^8}|", "r", "l", "c");
let num = format!("{:#x} {:.3} {:e} {:08}", 255, 3.14159, 1234.5, 42);
let who = "night";
let hello = format!("hello {who}"); // captured identifier, since 1.58
```

التنسيق: `{}` للعرض `Display`، و`{:?}` للتصحيح `Debug`، و`{:#?}` للتصحيح المهيأ، و`{:>N}`/`{:<N}`/`{:^N}` للمحاذاة، و`{:0N}` للحشو بالأصفار، و`{:.N}` للدقة، و`{:e}` للأس، و`{:x}`/`{:X}` للست عشري، و`{:b}` للثنائي، و`{:o}` للثماني، و`{:p}` للمؤشر.

اليونيكود: النوع `String` هو UTF-8، لذا `s[0]` خطأ وقت الترجمة وقد يسبب تجزيء البايت هلعاً. كرّر عبر `.chars()`، و`.bytes()`، و`.char_indices()`؛ وحوّل عبر `String::from_utf8(vec)?` و`str::from_utf8(&bytes)?`. لا يوجد تجميع نص ككائن منفصل — سلسلة البناء هي `String` نفسها مع `with_capacity` عند معرفة الحجم مسبقاً.

```rust
let included = include_str!("../data.txt");   // compile-time embedding of a text file
let included_bytes = include_bytes!("../data.bin"); // compile-time embedding of bytes
// with the `regex` crate:
let re = regex::Regex::new(r"^\d{4}-\d{2}-\d{2}$").unwrap();
let ok = re.is_match("2026-12-14");
let found = re.find("date 2026-12-14 done");
```

## 8) الحاويات وبنى البيانات

```rust
let mut v: Vec<i32> = vec![3, 1, 2];
v.push(4);
let last = v.pop();              // Option<i32>
v.insert(1, 9);                  // O(n)
v.remove(0);                     // O(n)
v.retain(|&x| x > 1);
v.sort();
v.sort_by(|a, b| b.cmp(a));
v.dedup();
let has3 = v.contains(&3);
let pos = v.binary_search(&3);   // Result<usize, usize>, sorted input
let first = v.first();           // Option<&T>
let last_ref = v.last();         // Option<&T>
let tenth = v.get(10);           // Option<&T>, no panic
let mut fixed = [0; 4];          // array repeat syntax
let with_cap = Vec::with_capacity(16);
```

```rust
use std::collections::{VecDeque, HashMap, HashSet, BTreeMap, BTreeSet, BinaryHeap};

let mut m: HashMap<&str, i32> = HashMap::new();
m.insert("a", 1);
let got = m.get("a");            // Option<&i32>
let has_key = m.contains_key("a");
*m.entry("b").or_insert(0) += 1; // insert-or-update idiom
m.entry("c").and_modify(|v| *v += 10).or_insert(1);
for (k, val) in &m { println!("{k}={val}"); }

let mut bt = BTreeMap::new();
bt.insert(3, "c");
let range: Vec<_> = bt.range(1..=3).collect(); // ordered range

let mut set: HashSet<i32> = [1, 2, 2].into_iter().collect();
set.insert(3);
let in_set = set.contains(&2);

let mut heap = BinaryHeap::new();
heap.push(5);
let top = heap.peek();           // Option<&i32>, max-heap
let popped = heap.pop();

let mut dq: VecDeque<i32> = VecDeque::new();
dq.push_back(1);
dq.push_front(0);
let front = dq.pop_front();
let back = dq.pop_back();
```

| البنية | الوصول | الإدخال | الإزالة | مرتبة | الأنسب لـ |
|---|---|---|---|---|---|
| `Vec<T>` | O(1) فهرس | O(1) إلحاق مستهلَك، O(n) وسط | O(1) طرف، O(n) وسط | لا | التسلسل الافتراضي |
| `VecDeque<T>` | O(1) أطراف | O(1) طرفان | O(1) طرفان | لا | طابور / deque |
| `HashMap<K,V>` | O(1) متوسط | O(1) متوسط | O(1) متوسط | لا | أسرع مفتاح ← قيمة |
| `BTreeMap<K,V>` | O(log n) | O(log n) | O(log n) | نعم | نطاقات وترتيب ثابت |
| `HashSet<T>` / `BTreeSet<T>` | O(1) / O(log n) | مماثل | مماثل | لا / نعم | العضوية |
| `BinaryHeap<T>` | O(1) قمة | O(log n) | O(log n) pop | ترتيب كومة | طابور أولوية |

```rust
let v = vec![1, 2, 3, 4, 5, 6];
let doubled: Vec<i32> = v.iter().map(|x| x * 2).collect();
let evens: Vec<i32> = v.iter().copied().filter(|x| x % 2 == 0).collect();
let total: i32 = v.iter().sum();
let acc = v.iter().fold(0, |acc, &x| acc + x);
let pairs: Vec<(usize, i32)> = v.iter().copied().enumerate().collect();
let found = v.iter().find(|&&x| x > 3);
let is_pos = v.iter().position(|&x| x == 3);
let any_big = v.iter().any(|&x| x > 5);
let all_pos = v.iter().all(|&x| x > 0);
let last3: Vec<i32> = v.iter().rev().take(3).copied().collect();
let parsed: Result<Vec<i32>, _> =
    ["1", "2"].iter().map(|s| s.parse::<i32>()).collect();
let zipped: Vec<_> = (1..=3).zip(['a', 'b', 'c']).collect();
```

- المكررات (iterators) كسولة: المحولات تُنشئ خط أنابيب، والمستهلك (`collect`، `sum`، `for`، `count`) يقوده.
- الحلقة `for x in &v` تعطي `&T`، و`&mut v` تعطي `&mut T`، و`v` تعطي `T` (تستهلك)؛ وهي تساوي `.iter()`، و`.iter_mut()`، و`.into_iter()` على التوالي.
- الدالة `collect()` تستهدف `Vec`، و`HashMap`، و`String`، و`Result<Vec<_>, E>`، و`Option<_>`. المجموعات `HashMap`/`HashSet` تتطلب أن يكون المفتاح `Eq + Hash`، وأنواع `BTree*` تتطلب `Ord`.

## 9) تدفق التحكم ومطابقة الأنماط

```rust
let x = 1;
if x > 0 { println!("pos"); } else if x == 0 { println!("zero"); } else { println!("neg"); }
let label = if x > 0 { "pos" } else { "neg" };   // if is an expression

for i in 0..5 { println!("{i}"); }              // 0..4 exclusive end
for i in 0..=5 { println!("{i}"); }             // 0..5 inclusive end
for (i, item) in v.iter().enumerate() { println!("{i}: {item}"); }
for item in &mut v { *item += 1; }
while x > 0 { break; }
while let Some(n) = stack.pop() { println!("{n}"); }
loop { if done { break; } }
```

```rust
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

في `match`: يجب أن تعيد الأذرع النوع نفسه، والمطابقة يجب أن تكون شاملة (exhaustive) عبر `_` أو كل المتغيرات، وتُفحص من الأعلى إلى الأسفل، ونمط `|` بديل (or-pattern)، والربط `n @ 1..=5` يربط نمطاً فرعياً، والحراس (guards) تعابير `if` بعد النمط.

```rust
let n = 3;
match n {
    x @ 1..=5 => println!("small {x}"),
    0 | 10 | 20 => println!("round"),
    x if x % 2 == 0 => println!("even {x}"),
    _ => println!("other"),
}
let Point { x, y } = p;                 // struct destructuring
let (a, b) = (1, 2);                    // tuple destructuring
match slice {
    [] => println!("empty"),
    [one] => println!("one {one}"),
    [first, .., last] => println!("many {first}..{last}"),
    _ => return,
}
```

```rust
if let Some(x) = opt { println!("{x}"); }
if let Ok(v) = res { println!("{v}"); }
let Some(x) = opt else { return; };            // let-else, since 1.65
let Ok(n) = "42".parse::<i32>() else { return; };
if let Some(x) = opt && x > 10 { println!("{x}"); } // let-chains, since 1.88
```

لا توليد ثنائي (generators) في Rust — البديل هو المكررات والإغلاقات، والوظائف غير المتزامنة `async fn` التي تنتج futures. الحلقة `loop` هي الوحيدة التي تعيد قيمة عبر `break value`.

## 10) الدوال والإغلاقات

```rust
fn add(a: i64, b: i64) -> i64 { a + b }        // last expression returns, no semicolon
fn nothing() { }                               // returns ()
fn diverge() -> ! { panic!("never returns") }
fn apply(f: impl Fn(i32) -> i32, x: i32) -> i32 { f(x) }
fn make_adder(n: i32) -> impl Fn(i32) -> i32 { move |x| x + n }

fn demo() {
    let double = |x: i32| x * 2;
    let mut count = 0;
    let mut inc = || count += 1;               // FnMut: mutable borrow
    inc();
    inc();
    drop(inc);
    println!("{count}");                       // 2
    let owned = String::from("x");
    let consume = move || owned;               // FnOnce: takes ownership
    let _ = consume();
}
```

- **لا وسائط افتراضية ولا وسائط مسماة ولا تحميل زائد ولا معاملات variadic** في Rust الآمنة. استخدم معاملات `Option<T>`، أو نمط المنشئ (builder)، أو السمات، أو الماكروات.
- الإغلاقات: `Fn` (تُستدعى عبر `&self`)، و`FnMut` (`&mut self`)، و`FnOnce` (تستهلك). كل `Fn` تفي بـ `FnMut` و`FnOnce`.
- أعِد الإغلاقات كـ `impl Fn(..) -> ..` أو `Box<dyn Fn(..) -> ..>`؛ وخزّنها في البنى كـ `Box<dyn Fn()>`. العودة المتكررة العميقة (tail recursion) غير مضمونة — أعد كتابة التكرار العميق كحلقة.
- مؤشرات الدوال: `fn(i32) -> i32`؛ الإغلاقات غير الملتقطة تتحول إليها. الاستدعاء الذاتي ممكن، والاستدعاء المتبادل يحتاج إلى وسيط صريح.
- السمات: `#[inline]`، و`#[must_use]`، و`#[deprecated]`، و`#[cfg(test)]`، و`#[allow(dead_code)]`، و`#[track_caller]`. لا مزيّنات (decorators) بالمعنى البايثوني — السمات (attributes) هي البديل.

## 11) الوحدات والحزم المقسمة ومساحات العمل

```rust
// src/lib.rs -- crate root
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
use std::io::Result as IoResult; // alias on import
```

- الرؤية خاصة افتراضياً؛ و`pub`، و`pub(crate)`، و`pub(super)`، و`pub(in path)` توسّعها. الخصوصية على مستوى الوحدة لا على مستوى البنية.
- المسارات: `crate::` (جذر الحزمة)، و`super::` (الأب)، و`self::` (الحالية)، و`::std` (خارجية، 2018+). الإصدار 2018+ جعل `use` مطلقاً دون الحاجة إلى `::` الصريح.
- الـ crate وحدة ترجمة واحدة: `lib`، و`bin`، و`proc-macro`، و`cdylib`/`staticlib` لـ FFI.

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
# workspace root -- shared lockfile and target dir
[workspace]
members = ["crates/core", "crates/cli"]
resolver = "2"                 # edition 2024 defaults to resolver "3"

# member crate
[dependencies]
serde = { workspace = true }
core = { path = "../core" }
```

- الميزات (features) جمعية و**موحّدة** عبر الرسم البياني للتبعيات؛ لا تدع ميزة واحدة تكسر بناء حزمة أخرى. بوابات `cfg`: `#[cfg(feature = "json")]`، و`#[cfg(unix)]`، و`#[cfg(target_os = "linux")]`، و`#[cfg(debug_assertions)]`.

## 12) البنى والتعدادات وimpl — بديل الكائنات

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
    pub fn retries(&self) -> u32 { self.retries }       // getter, no get_ prefix
    pub fn set_retries(&mut self, n: u32) { self.retries = n; }
}

impl std::fmt::Display for Config {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "{}:{}", self.host, self.retries)
    }
}

impl Default for Config {
    fn default() -> Self { Self::new("localhost") }
}
struct Meters(f64);        // tuple struct / newtype wrapper
struct Pair<T> { first: T, second: T }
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

- **لا وراثة.** إعادة الاستخدام = تركيب (composition) + سمات؛ وتعدد الأشكال = `dyn Trait` أو التعميم (generics).
- المستقبِلات: `self` (يستهلك)، و`&self`، و`&mut self`، أو لا شيء (دالة مرتبطة associated function).
- المنشئات اصطلاح: `new`، و`with_*`، و`from_*`؛ و`Default::default()` هو القيمة الفارغة القياسية. الحقول خاصة خارج الوحدة ما لم تكن `pub`.
- المدمّر هو `Drop` (`impl Drop for T { fn drop(&mut self) {} }`)؛ يعمل عند الخروج من النطاق ولا يُستدعى مباشرة — والدالة `drop(x)` هي `std::mem::drop`.
- السمة `#[non_exhaustive]` تمنع البناء الشامل والمطابقة الشاملة من خارج الحزمة.

## 13) السمات (Traits)

```rust
trait Summary {
    fn summarize(&self) -> String;                  // required method
    fn preview(&self) -> String {                   // default method
        let s = self.summarize();
        format!("{}...", &s[..s.len().min(10)])
    }
}

trait Named: Summary { fn name(&self) -> &str; }    // supertrait bound

trait Container {
    type Item;                                      // associated type
    const CAPACITY: usize = 0;                      // associated const
    fn get(&self, i: usize) -> Option<&Self::Item>;
}

impl Summary for Config {
    fn summarize(&self) -> String { format!("config {}", self.host) }
}

fn notify_dyn(item: &dyn Summary) { println!("{}", item.summarize()); } // dynamic dispatch

let items: Vec<Box<dyn Summary>> = vec![
    Box::new(Config::new("a")),
    Box::new(Shape::Circle(1.0)),
];
for i in &items { println!("{}", i.summarize()); }
```

- المعامل `impl Trait` = إرسال ثابت (static dispatch، مومّورف مُترجم لكل نوع)؛ و`&dyn Trait` / `Box<dyn Trait>` = إرسال جدولي عبر vtable. النوع `Vec<Box<dyn Trait>>` يحتفظ بأنواع غير متجانسة.
- **سلامة الكائن (object safety)**: تتطلب `dyn` ألا توجد دوال عامة (generic methods)، ولا دوال تعيد `Self`، ولا ثوابت مرتبطة. أخرِج الدوال عنها بقيد `where Self: Sized`.
- **التنفيذ الشامل (blanket impl)**: `impl<T: Display> MyTrait for T { ... }` تنفّذ سمة لكل نوع يحقق قيداً.
- **تحميل العوامل** يستخدم `std::ops`: `Add`، و`Sub`، و`Mul`، و`Div`، و`Rem`، و`Neg`، و`AddAssign`، و`Index`، و`IndexMut`، و`Deref`، و`PartialEq`، و`PartialOrd`.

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

| الاشتقاق | يعطي / يتطلب |
|---|---|
| `Debug` | تنسيق `{:?}` |
| `Clone` / `Copy` | `.clone()` / نسخ بتّي ضمني (بلا حقول كومة) |
| `PartialEq` / `Eq` | `==`، `!=` / تكافؤ كامل (لا عوائم) |
| `PartialOrd` / `Ord` | `<`، `>` / ترتيب كلي (`Ord` يتطلب `Eq`) |
| `Hash` / `Default` | مفتاح خريطة / `Default::default()` |

الحزمة `serde` تضيف `Serialize`/`Deserialize`، والحزمة `thiserror` تضيف `Error`. القاعدة الذهبية: لا تنفّذ سمة واحدة محلياً إلا إذا كانت السمة أو النوع محلياً في حزمتك (قاعدة اليتيم orphan rule).

## 14) التعميم (Generics)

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

- القيود (bounds): `T: Clone + Send + 'static` مضمّنة أو في جملة `where`. قيود أعلى رتبة: `F: for<'a> Fn(&'a str) -> &'a str`.
- الأنواع المرتبطة (`Iterator<Item = i32>`) عندما يوجد تنفيذ منطقي واحد بالضبط لكل نوع.
- الصيغة `impl Trait` تعمل في موضعي الوسيط والإرجاع؛ وفي السمات (RPITIT) و`async fn` داخل السمات منذ 1.75 (ليست آمنة للكائنات dyn).
- الأنواع المرتبطة العامة GATs (`type Item<'a>;`) منذ 1.65. النوع `PhantomData<T>` يعلّم معامل نوع غير مستخدم. المومّورفة سريعة لكنها تضخّم الثنائيات؛ و`dyn` تقايض السرعة بالحجم.

## 15) معالجة الأخطاء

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

| الاستدعاء | `Option<T>` | `Result<T, E>` |
|---|---|---|
| `unwrap()` / `expect("msg")` | هلع عند `None` | هلع عند `Err` |
| `unwrap_or(x)` / `unwrap_or_default()` | قيمة احتياطية | قيمة احتياطية |
| `unwrap_or_else(f)` | احتياطي كسول | احتياطي كسول |
| `?` | عودة مبكرة بـ `None` | عودة مبكرة بـ `Err(From::from(e))` |
| `map` / `and_then` | تحويل / تسلسل | تحويل / تسلسل |
| `ok_or(e)` / `ok()` | Option ← Result | Result ← Option |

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
        match self {
            AppError::Io(e) => Some(e),
            AppError::Parse(e) => Some(e),
            _ => None,
        }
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

- عائلة الهلع (panic): `panic!`، و`assert!`، و`assert_eq!`، و`assert_ne!`، و`debug_assert!`، و`unreachable!`، و`todo!`، و`unimplemented!`، و`dbg!(expr)` (يطبع ويعيد القيمة).
- النوع `Box<dyn Error>` / `Box<dyn Error + Send + Sync>` هو نوع "أي خطأ" السريع؛ يتطلب `Debug`.
- الحزمة **`anyhow`** (الثنائيات): `anyhow::Result<T>`، و`anyhow!("msg")`، و`.context("while loading")?`، و`bail!`.
- الحزمة **`thiserror`** (المكتبات): `#[derive(thiserror::Error, Debug)]`، و`#[error("io: {0}")]`، و`#[from]`.
- التنظيف RAII؛ و`Drop` يعمل عند الخروج من النطاق وأثناء الفك (unwinding) ما لم يُضبط `panic = "abort"`. لا يوجد `finally` — حزم النطاق تتكفل بذلك.
- الهلع عبر حدود FFI سلوك غير معرّف — استخدم `catch_unwind` أو الإجهاض. النوع `Result` موسوم بـ `#[must_use]`.

## 16) الملكية وفترات الحياة — تعمّق

```rust
// move: ownership transfers, source becomes invalid
let a = vec![1, 2, 3];
let b = a;
// println!("{a:?}");          // error[E0382]: borrow of moved value

// copy: Copy types duplicate implicitly
let x = 5;
let y = x;                     // both x and y remain usable
// Copy types: integers, floats, bool, char, (), &T, tuples/arrays of Copy elements

// clone: explicit deep copy
let c = b.clone();

// borrows: shared or exclusive, never both at the same time
let mut s = String::from("hello");
let r1 = &s;
let r2 = &s;
println!("{r1} {r2}");         // last use ends the borrow (NLL)
let m = &mut s;
m.push('!');
```

**القواعد**: مالك واحد لكل قيمة؛ أي عدد من `&T` **أو** `&mut T` واحد؛ المراجع لا تعيش أطول من المالك؛ النقل يُبطل المصدر، وأنواع `Drop` لا يمكن أن تكون `Copy`.

**حذف فترات الحياة (lifetime elision)** بالترتيب: (1) كل فترة حياة محذوفة للمدخلات تصبح معاملاً مميزاً؛ (2) فترة حياة مدخلة واحدة بالضبط تُسند إلى كل المخرجات المحذوفة؛ (3) المستقبِل `&self`/`&mut self` يزوّد فترة حياة الإرجاع.

```rust
fn first_word(s: &str) -> &str { s.split_whitespace().next().unwrap_or("") }
// expands to: fn first_word<'a>(s: &'a str) -> &'a str
// fn pick(a: &str, b: &str) -> &str { }  // ERROR: ambiguous output lifetime

fn longest<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() >= b.len() { a } else { b }
}

struct Parser<'a> { input: &'a str, pos: usize }

impl<'a> Parser<'a> {
    fn new(input: &'a str) -> Self { Self { input, pos: 0 } }
    fn rest(&self) -> &'a str { &self.input[self.pos..] }   // tied to 'a
}
```

```rust
// 'static lifetime: valid for the whole program (literals, leaked memory)
// T: 'static bound: contains no non-static references
fn require_static<T: 'static>(value: T) { drop(value); }

fn dangling() -> &'static str {
    "a string literal lives forever"
}
```

- فترات الحياة تُمحى زمن التشغيل؛ هي تقيد فاحص الاستعارة فقط ولا تُكلّف شيئاً.
- البيانات ذاتية الإشارة أو الدائرية: استخدم `Rc<RefCell<T>>`، أو حزم arena، أو فهارس (indices) بدل المراجع. الحلقة `let s = String::...as_str()` دون ربط المالك تفشل بـ E0716 — اربط المالك أولاً.

**قابلية التغيير الداخلية (interior mutability)** — عدّل عبر `&T` عندما لا يستطيع المترجم إثبات ذلك ثابتاً:

```rust
use std::cell::{Cell, RefCell};

let c = Cell::new(0);              // Copy values, no borrows handed out
c.set(c.get() + 1);

let list = RefCell::new(vec![1, 2]);
list.borrow_mut().push(3);         // runtime-checked exclusive borrow
let len = list.borrow().len();     // runtime-checked shared borrow
// let a = list.borrow(); let b = list.borrow_mut(); // panics at runtime
```

**ترتيب الإنزال (drop order)**: المحليات تُنزَل بترتيب عكسي للإعلان؛ وحقول البنية تُنزَل بترتيب الإعلان بعد `drop` البنية نفسه. الدالة `drop(x)` تنقل وتُنزِل فوراً؛ أما `let _ = x;` فلا تُنزِل. استخدم `std::mem::{take, replace, swap, forget, ManuallyDrop}` للنقل المنضبط والتسريبات المقصودة.

**تمديد حياة المؤقتات (temporary lifetime extension)**: التعبير `let t = &String::from("x");` يمدد المؤقت حتى نهاية الكتلة، لكن `let s = String::from("x").as_str();` يفشل (E0716). قاعدة عملية: اربط المالك في `let` أولاً ثم استعِر منه. امتداد حياة المؤقتات في Rust 2024 يختلف قليلاً لتعابير ذيل `if`/`match` — راجع دليل الإصدار.

## 17) المؤشرات الذكية وقابلية التغيير الداخلية

| النوع | الملكية | آمن خيطياً | التكلفة | الاستخدام |
|---|---|---|---|---|
| `Box<T>` | مفرد، كومة | إذا كان `T: Send` | تخصيص واحد | أنواع متكررة، كائنات سمات |
| `Rc<T>` | مشتركة بعدّاد | لا (`!Send`) | عدّاد غير ذري | رسوم أحادية الخيط |
| `Arc<T>` | مشتركة بعدّاد | نعم | عدّاد ذري | مشاركة عبر الخيوط |
| `Cell<T>` | مفرد، `Copy` | لا (`!Sync`) | صفر | عدّادات خلف `&self` |
| `RefCell<T>` | مفرد، استعارة ديناميكية | لا (`!Sync`) | علم زمن تشغيل | تعديل عبر `&T` |
| `Mutex<T>` / `RwLock<T>` | مشتركة بأقفال | نعم | قفل نظام | حالة قابلة للتعديل عبر الخيوط |
| `Weak<T>` | غير مالك | مثل `Rc`/`Arc` | عدّاد | كسر الدورات، التخزين المؤقت |
| `Cow<'a, B>` | مستعار أو مملوك | يعتمد | صفر حتى الامتلاك | واجهات نسخ-عند-الكتابة |

```rust
use std::cell::RefCell;
use std::rc::{Rc, Weak};
use std::sync::Arc;

let shared = Rc::new(RefCell::new(vec![1, 2]));   // Rc<RefCell<T>> idiom
let handle = Rc::clone(&shared);
handle.borrow_mut().push(3);
println!("{:?}", shared.borrow());            // [1, 2, 3]

let strong = Rc::new(5);
let weak: Weak<i32> = Rc::downgrade(&strong);
let upgraded = weak.upgrade();                // Option<Rc<i32>>
drop(strong);
assert!(weak.upgrade().is_none());
```

```rust
use std::borrow::Cow;
fn normalize(s: &str) -> Cow<'_, str> {
    if s.contains(' ') { Cow::Owned(s.replace(' ', "_")) } else { Cow::Borrowed(s) }
}

let data = Arc::new(vec![1, 2, 3]);
let clone = Arc::clone(&data);
std::thread::spawn(move || println!("{:?}", clone));
let boxed: Box<i32> = Box::new(7);
let leaked: &'static mut i32 = Box::leak(Box::new(9));
```

- **تحويل Deref**: النوع `&Box<T>`/`&Rc<T>`/`&Arc<T>` يتحول إلى `&T`، و`&String` إلى `&str`، و`&Vec<T>` إلى `&[T]` — لذا تعمل دوال الشريح على المالك.
- استعارات `RefCell` تُفحص زمن التشغيل: استعارة `borrow_mut()` ثانية تسبب هلعاً؛ استخدم `try_borrow*` في مسارات قابلة للفشل.
- دورات `Rc` تتسرب (العدّاد لا يصل صفراً أبداً) — استخدم `Weak` للحواف العكسية. النوعان `Rc`/`RefCell` ليسا `Send` ولا `Sync`.
- الدالة `Box::leak` تعطي `&'static mut T`؛ و`Box::pin` تثبّت لأنواع ذاتية الإشارة أو لـ futures. المؤشرات الخام `*const T` و`*mut T` تُنشأ بأمان لكن فكّها يتطلب `unsafe`.

## 18) الإدخال/الإخراج والملفات وSerde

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
    print!("{}", input.trim());
    io::stdout().flush()?;
    eprintln!("debug output goes to stderr");

    fs::create_dir_all("out/nested")?;
    Ok(())
}
```

```rust
use std::path::{Path, PathBuf};

let p = Path::new("data").join("file.txt");     // PathBuf
let pb: PathBuf = p.with_extension("json");
let _ = (p.exists(), p.is_file(), p.is_dir());
let _ = (p.file_name(), p.file_stem(), p.extension(), p.parent()); // Option<...>
let _ = (p.display(), p.to_str());                                  // display / Option<&str>
let _ = pb;
```

- السمة `Read`: `read`، و`read_to_end`، و`read_to_string`، و`read_exact`؛ والسمة `BufRead`: `read_line`، و`lines`؛ والسمة `Write`: `write_all`، و`writeln!`، و`flush`.
- غلّف الملفات بـ `BufReader`/`BufWriter` للعمليات الصغيرة الكثيرة؛ وصفّح صراحةً، لأن الإنزال يبتلع أخطاء التفريغ. الدالة `OpenOptions::new().read(true).write(true).create(true).open(path)?` تفتح بأذونات مضبوطة.
- النوعان `Path`/`PathBuf` هما نظير `&str`/`String` لمسارات النظام، وليسا بالضرورة UTF-8 — استخدم `to_str()` عند الحاجة إلى UTF-8 صريح.

```rust
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize)]
struct Config {
    name: String,
    #[serde(default)] retries: u32,
    #[serde(rename = "timeoutMs")] timeout_ms: u64,
    #[serde(skip_serializing_if = "Option::is_none")] proxy: Option<String>,
}

fn demo(cfg: &Config) -> Result<(), Box<dyn std::error::Error>> {
    let json = serde_json::to_string(cfg)?;
    let back: Config = serde_json::from_str(&json)?;
    let value: serde_json::Value = serde_json::from_str(r#"{"a": 1}"#)?;
    println!("{} {}", json, value["a"]);
    Ok(())
}
```

| التنسيق | الحزمة | الواجهة |
|---|---|---|
| JSON | `serde_json` | `to_string`، `from_str`، `to_writer`، `from_reader`، `Value`، `json!` |
| TOML / YAML | `toml` / `serde_yaml` | `to_string`، `from_str` |
| CSV | `csv` | `Reader::from_path`، `deserialize`، `Writer` |
| ملفات مؤقتة | `tempfile` | `NamedTempFile::new()?`، `tempdir()?` |
| ثنائي | `bincode`، `rmp-serde` | `to_vec`، `from_slice` |

سمات Serde: `rename`، و`rename_all = "camelCase"`، و`default`، و`skip`، و`flatten`، و`tag`، و`alias`، و`deny_unknown_fields`. التسلسل لا يبني صندوق رمل — حمّل الحدود والحجم أدناه (القسم 27).

## 19) التزامن

```rust
use std::sync::{Arc, Mutex};
use std::thread;

let counter = Arc::new(Mutex::new(0));
let mut handles = vec![];
for _ in 0..4 {
    let c = Arc::clone(&counter);
    handles.push(thread::spawn(move || {     // move closure owns c
        let mut n = c.lock().unwrap();       // guard released at end of scope
        *n += 1;
    }));
}
for h in handles { h.join().unwrap(); }
println!("{}", *counter.lock().unwrap());    // 4
```

```rust
use std::sync::mpsc;
let (tx, rx) = mpsc::channel();
for i in 0..3 {
    let tx = tx.clone();
    thread::spawn(move || { tx.send(i * 10).unwrap(); });
}
drop(tx);                                     // close the last sender
for msg in rx { println!("{msg}"); }          // ends when all senders drop
```

```rust
use std::sync::atomic::{AtomicUsize, Ordering};
static HITS: AtomicUsize = AtomicUsize::new(0);
HITS.fetch_add(1, Ordering::Relaxed);
let seen = HITS.load(Ordering::Acquire);
let _ = HITS.compare_exchange(0, 1, Ordering::SeqCst, Ordering::SeqCst);

let mut data = vec![1, 2, 3];
thread::scope(|s| { s.spawn(|| println!("{:?}", data)); }); // scoped threads, since 1.63
```

- `Send`: آمن للنقل عبر الخيوط. `Sync`: آمن لمشاركة `&T`. النوعان `Rc`/`RefCell` ليسا أيّاً منهما.
- الترتيب `Ordering`: استخدم `SeqCst` ما لم تستطع تبرير أضعف؛ و`Relaxed` للعدادات المستقلة فقط؛ و`Acquire`/`Release` لنشر البيانات.
- الجمود (deadlock): قفل مُغيلين (mutex) بترتيب معكوس في خيطين — اقفل بترتيب عام ثابت، أو استخدم مهلات `try_lock`.
- مسك حارس `std::sync::MutexGuard` عبر `.await` خطأ وقت الترجمة (ليس `Send`) — استخدم `tokio::sync::Mutex`.
- التسميم (poisoning): هلع أثناء مسك `Mutex` يجعل `lock()` اللاحقة تعيد `Err(PoisonError)`؛ و`.unwrap()` يعيد الهلع. إضافات: `Barrier`، و`Condvar`، و`OnceLock` (منذ 1.70)، و`LazyLock` (منذ 1.80)، والحزم `parking_lot`، و`crossbeam`، و`rayon` للتوازي بالبيانات.

## 20) العمليات غير المتزامنة وAwait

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

- الدالة `async fn` تعيد `Future<Output = T>` مجهولة النوع؛ لا شيء يعمل حتى يُنتظر عبر `.await` من منفّذ (executor).
- زمن تشغيل مطلوب: `tokio`، و`async-std`، و`smol`. السمة `#[tokio::main]` تبنيه؛ و`(flavor = "current_thread")` للأحادي الخيط.
- لا تحجب أبداً داخل async: لا `thread::sleep`، ولا إدخال/إخراج حاجب، ولا `std::sync::Mutex` عبر `.await`. استخدم `spawn_blocking` / `tokio::fs`.
- الإلغاء = إسقاط الـ future؛ قد تفقد الحالة في المنتصف، لذا اجعل العمليات قابلة لإعادة التنفيذ بأمان (idempotent).
- حزمة `futures`: الماكروات `join!`، و`try_join!`، و`select!`، و`FutureExt::boxed`، و`StreamExt` (`next`، `buffered`).
- الدوال `async fn` داخل السمات (منذ 1.75) والإغلاقات غير المتزامنة (منذ 1.85) مستقرة لكنها ليست متوافقة مع dyn. الـ future تكون `Send` فقط إذا كان كل ما يُمسك عبر `.await` هو `Send`.

## 21) الشبكات

```rust
use std::io::{Read, Write};
use std::net::{TcpListener, TcpStream, UdpSocket};
use std::time::Duration;

fn serve() -> std::io::Result<()> {
    let listener = TcpListener::bind("127.0.0.1:8080")?;
    for stream in listener.incoming() {
        let mut stream = stream?;
        let mut buf = [0u8; 1024];
        stream.read(&mut buf)?;
        stream.write_all(b"HTTP/1.1 200 OK\r\nContent-Length: 2\r\n\r\nhi")?;
    }
    Ok(())
}

fn fetch() -> std::io::Result<()> {
    let mut stream = TcpStream::connect("example.com:80")?;
    stream.set_read_timeout(Some(Duration::from_secs(5)))?;
    stream.write_all(b"GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n")?;
    let mut response = String::new();
    stream.read_to_string(&mut response)?;
    println!("{response}");
    Ok(())
}

fn udp() -> std::io::Result<()> {
    let sock = UdpSocket::bind("0.0.0.0:9000")?;      // UDP server socket
    let mut buf = [0u8; 512];
    let (n, addr) = sock.recv_from(&mut buf)?;
    sock.send_to(&buf[..n], addr)?;
    Ok(())
}
```

```rust
async fn http_get() -> Result<(), Box<dyn std::error::Error>> {
    let client = reqwest::Client::builder()
        .timeout(std::time::Duration::from_secs(10))
        .build()?;
    let resp = client.get("https://example.com/api")
        .header("Accept", "application/json")
        .query(&[("page", "1")])
        .send().await?;
    let json: serde_json::Value = resp.json().await?;
    println!("{json}");
    Ok(())
}
```

| الحاجة | الحزمة |
|---|---|
| عميل HTTP | `reqwest` (حاجب + async)، `ureq` (متزامن، صغير) |
| خادم HTTP | `axum`، و`actix-web`، و`warp`، و`hyper` (منخفض المستوى) |
| TLS | `rustls` (Rust نقي)، `native-tls` (نظام التشغيل) |
| تحليل URL | `url` (`Url::parse`، `.join`، `.query_pairs`) |
| WebSocket | `tokio-tungstenite`، `axum::extract::ws` |

- المكتبة القياسية توفر TCP/UDP خام فقط — لا عميل HTTP ولا محلل URL ولا TLS. العناوين: `"127.0.0.1:80".parse::<std::net::SocketAddr>()`، و`"example.com:443".to_socket_addrs()`.
- اضبط المهلات دائماً؛ افتراضي نظام التشغيل قد يعلّق دقائق. الـ UDP بلا اتصال؛ والـ TCP موثوق ومرتب، والقراءة الجزئية ممكنة فاستخدم `read_exact` أو حلقة قراءة.

## 22) الوقت والرياضيات والعشوائية والبيئة والعمليات

```rust
use std::time::{Duration, Instant, SystemTime, UNIX_EPOCH};

fn timing() -> Result<(), Box<dyn std::error::Error>> {
    let start = Instant::now();
    let elapsed: Duration = start.elapsed();
    let epoch = SystemTime::now().duration_since(UNIX_EPOCH)?.as_secs();
    println!("{elapsed:?} {epoch}");
    Ok(())
}

fn math() -> Result<(), Box<dyn std::error::Error>> {
    let x = 2.0_f64;
    let _ = (x.sqrt(), x.abs(), x.powi(3), x.floor(), x.ceil(), x.round());
    let _ = (x.clamp(0.0, 1.0), std::f64::consts::PI, f64::INFINITY, f64::NAN);
    let n: i32 = 42;
    let _ = (n.abs(), n.pow(2), n.signum(), n.leading_zeros(), n.count_ones(), i32::MAX);
    let _ = (n.checked_add(1), n.saturating_mul(2), n.wrapping_sub(1), n.overflowing_add(1));
    Ok(())
}
```

```rust
fn random_and_hash() -> Result<(), Box<dyn std::error::Error>> {
    use rand::Rng;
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
    println!("{dice} {id} {digest:x} {:x}", Sha256::digest(b"data"));
    // base64::engine::general_purpose::STANDARD.encode(bytes)
    // hex::encode(bytes)
    Ok(())
}
```

```rust
use std::env;
use std::process::{Command, ExitCode};

fn process() -> Result<ExitCode, Box<dyn std::error::Error>> {
    let args: Vec<String> = env::args().collect();

    unsafe { env::set_var("KEY", "value") };      // unsafe in edition 2024

    let out = Command::new("git").args(["status", "--short"]).output()?;
    println!("{}", String::from_utf8_lossy(&out.stdout));
    let ok = Command::new("false").status()?.success();
    println!("{args:?} ok={ok}");
    Ok(ExitCode::SUCCESS)
}

fn main() -> ExitCode {
    // std::process::exit(2);                    // no destructors run
    ExitCode::SUCCESS
}
```

- اللحظة `Instant` رتيبة (مهلات، قياسات)؛ و`SystemTime` ساعة حائط قد تقفز. الحزمة `chrono`: `Utc::now()`، و`Local::now()`، و`.format("%Y-%m-%d %H:%M:%S")`، و`NaiveDate::from_ymd_opt(2026, 12, 14)`.
- الدالة `env::args()` تهلع عند UTF-8 غير صالح؛ استخدم `args_os()` للمسارات. الأمر `Command` لا يستخدم shell، لذا الوسائط لا تُعاد تحليلها كأوامر.
- أكواد الخروج: `0` نجاح، و`ExitCode::FAILURE` = 1؛ والدالة `process::exit` تتخطى `Drop` (صفّح/نظّف أولاً).
- متغيرات البيئة: `env::var("KEY")` تعيد `Result<String, VarError>`، و`env::var_os` للبايتات الخام، و`env::vars()` تكرر الكل.

## 23) جولة في المكتبة القياسية

| الوحدة | ما تعطيك |
|---|---|
| `std::fmt` | `Display`، و`Debug`، و`write!`، و`format!` |
| `std::io` | `Read`، و`Write`، و`BufRead`، و`stdin`/`stdout`/`stderr` |
| `std::fs` | `File`، و`read`، و`write`، و`read_dir`، و`metadata`، و`copy`، و`remove_*` |
| `std::path` | `Path`، و`PathBuf`، و`Component` |
| `std::env` / `std::process` | `args`، و`var`، و`vars`؛ و`Command`، و`exit`، و`ExitCode` |
| `std::time` | `Duration`، و`Instant`، و`SystemTime`، و`UNIX_EPOCH` |
| `std::thread` | `spawn`، و`join`، و`scope`، و`sleep`، و`available_parallelism` |
| `std::sync` | `Arc`، و`Mutex`، و`RwLock`، و`mpsc`، و`OnceLock`، و`LazyLock` |
| `std::collections` | `Vec`، و`VecDeque`، و`HashMap`، و`BTreeMap`، و`HashSet`، و`BTreeSet`، و`BinaryHeap` |
| `std::iter` | `Iterator`، و`IntoIterator`، و`FromIterator`، و`repeat`، و`once` |
| `std::option` / `std::result` | `Option`، و`Result`، والمدمجات، و`?` |
| `std::string` / `std::str` | `String`، و`FromUtf8Error`، و`from_utf8`، و`parse` |
| `std::vec` / `std::boxed` | `Vec`، و`Drain`، و`Box`، و`Box::leak`، و`Box::pin` |
| `std::rc` / `std::cell` | `Rc`، و`Weak`؛ و`Cell`، و`RefCell`، و`OnceCell` |
| `std::cmp` / `std::hash` | `Ord`، و`PartialOrd`، و`Ordering`، و`Reverse`؛ و`Hash`، و`Hasher` |
| `std::num` | `ParseIntError`، و`NonZeroU32`، و`Wrapping`، و`Saturating` |
| `std::ffi` / `std::os` | `CStr`، و`CString`، و`OsStr`، و`OsString`؛ ووسوم إذن |
| `std::mem` / `std::ptr` | `size_of`، و`swap`، و`take`، و`forget`؛ و`null`، و`read`، و`write` |
| `std::convert` / `std::borrow` | `From`، و`Into`، و`TryFrom`، و`AsRef`؛ و`Borrow`، و`Cow` |
| `std::error` / `std::panic` | `Error`، و`source`؛ و`catch_unwind`، و`set_hook` |

## 24) الاختبار والقياس المرجعي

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
}
```

```rust
// tests/integration.rs -- uses the crate as an external user
use my_crate::add;

#[test]
fn public_api() { assert_eq!(add(2, 2), 4); }
```

```bash
cargo test                          # unit + integration + doc tests
cargo test add_works                # filter by name
cargo test -- --nocapture           # show stdout
cargo test -- --ignored             # only #[ignore]
cargo test --lib                    # library tests only
cargo test --workspace              # every workspace member
```

- اختبارات الوثائق: الكود داخل أسوار `///` يُترجم ويُشغّل؛ والوسوم `no_run`، و`ignore`، و`compile_fail` تتحكم بها.
- الجدولة (table-driven): مرور على `[(input, expected); N]`، أو الحزمة `rstest` للحالات المُعامَلية. المحاكاة: `mockall` (`#[automock]`، `.expect_method().returning(...)`)، و`wiremock`/`httpmock` لـ HTTP، وبدائل سماتية (trait fakes) خلاف ذلك.
- التغطية: `cargo llvm-cov` (أداة cargo-llvm-cov)، و`cargo tarpaulin` على لينكس.

```rust
// benches/add.rs, with [[bench]] name = "add" harness = false in Cargo.toml
use criterion::{black_box, criterion_group, criterion_main, Criterion};

fn bench_add(c: &mut Criterion) {
    c.bench_function("add", |b| b.iter(|| black_box(1 + 2)));
}

criterion_group!(benches, bench_add);
criterion_main!(benches);
```

```bash
cargo bench                         # criterion benchmarks in benches/
```

## 25) البناء والتبعيات والنشر

```bash
cargo new app                       # new binary crate (or: cargo new --lib mylib / cargo init)
cargo build                         # debug -> target/debug/
cargo build --release               # optimized -> target/release/
cargo check                         # type-check only, fastest loop
cargo run -- arg1 arg2
cargo clean
cargo fix --edition
cargo add serde --features derive
cargo remove serde
cargo update                        # bump within semver ranges
cargo update -p serde --precise 1.0.210
cargo tree                          # dependency graph
cargo tree -i serde                 # who depends on serde
cargo tree -d                       # duplicate versions
```

| المتطلب | المعنى |
|---|---|
| `"1.2.3"` | `^1.2.3` ← `>=1.2.3, <2.0.0` |
| `"0.2.3"` | `>=0.2.3, <0.3.0` (الـ 0.x خاصة) |
| `"~1.2"` | `>=1.2.0, <1.3.0` |
| `"=1.2.3"` | بالضبط `1.2.3` |
| `">=1.2, <1.5"` | نطاق صريح |
| `"*"` | أي إصدار (تجنّب) |

```toml
[profile.release]
opt-level = 3
lto = "thin"            # or true for max optimization
codegen-units = 1       # better code, slower compile
panic = "abort"         # smaller binary, no unwinding
strip = true            # drop symbols (1.59+)
```

- الملف `Cargo.lock` يسجل الإصدارات الدقيقة: يُلتزم به للثنائيات، واختياري للمكتبات. القسم `[patch]` يتجاوز مصدر تبعية؛ والملف `.cargo/config.toml` يحمل الأسماء المستعارة والسجلات و`rustflags`.
- النشر يحتاج `description`، و`license`، و`src/lib.rs`: والأوامر `cargo package --list`، و`cargo publish --dry-run`، و`cargo login`، و`cargo publish`، و`cargo yank --version 0.1.0`.
- الإصدارات غير قابلة للتغيير على crates.io؛ وdocs.rs يبني بـ `--all-features`. مساحة العمل: `cargo build -p member`، و`cargo test --workspace`، و`cargo publish -p member`.

## 26) التصحيح والتنميط والأداء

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

- الدالة `dbg!(x)` تطبع `file:line` مع القيمة إلى stderr وتعيد `x`؛ والتنسيق `{:#?}` يطبع مهيأً أي قيمة `Debug`.
- الأداة Miri تلتقط الاستعمال بعد التحرير، وتجاوز الحدود، وقراءات غير مهيأة، وانتهاكات الاستعارة في كود `unsafe` (بطيئة، nightly).
- المعقّمات (sanitizers): `RUSTFLAGS="-Zsanitizer=address" cargo +nightly run` (nightly).
- التسجيل (logging): `log` + `env_logger` (بسيط)، و`tracing` + `tracing-subscriber` (منظم وواعٍ بـ async). استخدم `cargo check` لتغذية راجعة سريعة، و`clippy` للصحة والاصطلاحات، و`rustfmt` لنظافة الفروق.

قائمة أداء: خصّص مسبقاً (`Vec::with_capacity`)؛ خذ `&str`/`&[T]`؛ المكررات تتجمع كالحلقات نفسها؛ تجنّب `clone()` في المسارات الساخنة و`collect()` الذي ستعيد تكراره فوراً؛ فضّل عودة `Option<&T>`؛ استخدم مُجزّئاً سريعاً للمفاتيح غير الخصومية؛ ضَع `Box` لمتغيرات التعداد الكبيرة؛ و`#[inline]` للدوال الصغيرة عبر الحزم؛ والـ LTO مع `codegen-units = 1` للإصدار. قِس بـ `criterion`، و`perf`، و`flamegraph`، و`hyperfine`.

## 27) الأمان

- **تحقق عند الحد**: حلّل إلى قيم مكتوبة (`u32`، تعدادات، newtypes)؛ لا تثق أبداً بالأطوال أو المسارات أو المعرفات من مدخلات المهاجم.
- **الحقن**: استعلامات مُعامَلية (`sqlx::query!`، و`diesel`)؛ وللعمليات استخدم `Command::new(prog).arg(x)`، وأبداً `sh -c` مع إدخال مستخدم.
- **اجتياز المسار (path traversal)**: ارفض `..`، و`fs::canonicalize` ثم تحقق من البادئة، أو افحص `Path::components()`.
- **الأسرار**: البيئة أو مخزن أسرار؛ لا تلتزم أبداً بـ `.env`، و`*.pem`، و`*.key`. اشتقاقات `Debug` قد تُسرّب — نفّذها يدوياً لأنواع الاعتماد.
- **التشفير**: الحزم `ring`، و`rustls`، و`sha2`، و`aes-gcm`، و`argon2`، و`ed25519-dalek`؛ لا تنفّذ البدائيات أبداً؛ قارن بـ `subtle::ConstantTimeEq`.
- **العشوائية**: `rand::rng()` للرموز، و`OsRng` للمفاتيح؛ وأبداً بذرة ثابتة للأمان.
- **فك التسلسل**: Serde ليس صندوق رمل — حدّ الحجم المدخل، و`deny_unknown_fields` حيث يناسب، ولا `bincode` على إدخال غير موثوق دون حدود.
- **الفيض/الهلع كحجب خدمة**: `checked_*` للأحجام، و`overflow-checks = true` في المحللات، ولا `unwrap()` على إدخال مهاجم.
- **`unsafe`**: قلّله، علّق بـ `// SAFETY:`، واحظره بـ `#![forbid(unsafe_code)]` حيث أمكن.
- **التبعيات**: `cargo audit` (RustSec)، و`cargo deny check` (التراخيص والمحظورات والمصادر)، و`cargo tree -d`. للملفات/TLS: `PermissionsExt::set_mode(0o600)` للأسرار، و`tempfile` للملفات المؤقتة، ولا تعطّل تحقق الشهادات أبداً خارج الاختبارات.

## 28) Unsafe وFFI

```rust
let x = 42;
let p: *const i32 = &x;          // creating raw pointers is safe

/// # Safety
/// `p` must be valid, aligned, and point to an initialized `i32`.
unsafe fn read_ptr(p: *const i32) -> i32 {
    unsafe { *p }
}

#[repr(C)]
struct Point { x: f64, y: f64 }  // C-compatible layout

unsafe extern "C" {              // edition 2024 requires `unsafe extern`
    fn abs(input: i32) -> i32;
}

#[unsafe(no_mangle)]             // edition 2024 attribute form
pub extern "C" fn add(a: i32, b: i32) -> i32 { a + b }
```

- كلمة `unsafe` تفتح: فك المؤشرات الخام، واستدعاء دوال غير آمنة، ولمس `static mut`، وتنفيذ سمات غير آمنة، وقراءة حقول الاتحادات (unions). وهي **لا** تعطل فاحص الاستعارة.
- **السلامة (soundness)**: المؤشرات غير فارغة، ومحاذية، وقابلة للفك، ومهيأة؛ والمرجع `&mut T` وحيد؛ لا سباقات بيانات؛ لا قراءات غير مهيأة (`MaybeUninit`)؛ وفترات الحياة محترمة؛ وتخطيط `repr(Rust)` غير محدد.
- التحذير `unsafe_op_in_unsafe_fn` يظهر في إصدار 2024 — استخدم كتل `unsafe { }` صريحة داخل `unsafe fn`.
- الدالة `mem::transmute` تعيد تفسير البتات وغالباً خاطئة؛ فضّل `from_ne_bytes`، و`to_bits`، و`pointer::cast`.
- الاتحاد `union U { a: u32, b: f32 }` — قراءة أي حقل غير آمنة؛ استخدمها لـ FFI والتخطيط فقط.
- الأدوات: `bindgen` (عناوين C ← Rust)، و`cbindgen` (Rust ← عناوين C)، و`cxx`/`pyo3` (جسور C++/Python آمنة). الدالتان `Box::into_raw` + `Box::from_raw` تنقلان الملكية عبر FFI؛ و`CString`/`CStr` للنصوص المنتهية بـ NUL.
- حافظ على الرموز المصدَّرة بـ `panic = "abort"` أو التقط الهلع عند الحد — فك الهلع عبر FFI سلوك غير معرّف.

## 29) الماكروات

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
    let _ = m;
}
```

- محددات الشذرات (fragment specifiers): `expr`، و`stmt`، و`ty`، و`pat`، و`path`، و`ident`، و`tt`، و`item`، و`literal`، و`block`، و`meta`، و`vis`، و`lifetime`.
- التكرار: `$( ... )*` صفر فأكثر، و`+` واحد فأكثر، و`?` اختياري؛ والفواصل `$( ... ),*`؛ والفاصلة الختامية بلا أثر `$(,)?`.
- الصحة (hygiene): المعرفات المولدة داخل الماكرو لا تتصادم مع أسماء موقع الاستدعاء؛ استخدم `$crate::` لعناصر الحزمة المعرّفة.
- الماكرو `macro_rules!` نصي وحساس للترتيب؛ والسمة `#[macro_export]` تضعه في جذر الحزمة؛ والسمة `#[macro_use]` تستورده من حزمة.
- الماكرو `macro_rules!` لا يستطيع توليد معرفات ولا فحص الأنواع — ذلك يحتاج ماكروات إجرائية (procedural).

| الماكرو الإجرائي | الشكل | مثال |
|---|---|---|
| derive | `#[proc_macro_derive(Foo)]` | `#[derive(Serialize)]` |
| attribute | `#[proc_macro_attribute]` | `#[tokio::main]`، و`#[test]` |
| function-like | `#[proc_macro]` | `json!`، و`format!`-like user macros |

حزم الماكرو الإجرائية تضبط `proc-macro = true` ولا تصدّر إلا دوال ماكرو؛ والمكدس المعتاد `syn` (تحليل)، و`quote` (توليد)، و`proc-macro2` (رموز قابلة للاختبار). الماكروات تتوسع قبل فحص الأنواع؛ افحصها بـ `cargo expand`.

## 30) الاصطلاحات والأسلوب

| العنصر | الاصطلاح |
|---|---|
| الدوال والمتغيرات والوحدات والحزم | `snake_case` |
| الأنواع والسمات ومتغيرات التعداد | `CamelCase` |
| الثوابت والثوابت الساكنة | `SCREAMING_SNAKE_CASE` |
| فترات الحياة | صغيرة قصيرة: `'a`، و`'de` |
| المنشئ (constructor) | `new`، و`with_capacity`، و`from_*` |
| التحويل | `From`/`Into` (غير فاشل)، و`TryFrom` (فاشل)، و`as_*` (استعارة رخيصة)، و`to_*` (نسخ)، و`into_*` (استهلاك) |
| الجالب (getter) | `fn name(&self) -> &str` — بلا بادئة `get_` |
| المنشئ المتسلسل (builder) | `Config::builder().host("x").build()` |
| الأخطاء | `thiserror` في المكتبات، و`anyhow` في الثنائيات |
| المعاملات | `&str` لا `&String`، و`&[T]` لا `&Vec<T>`، و`impl AsRef<Path>` للمسارات |

- شغّل `cargo fmt` و`cargo clippy -- -D warnings` في CI؛ وفعّل `clippy::pedantic` انتقائياً.
- فضّل `?` على `match` في النشر، و`if let`/`let else` على `match` المتداخلة لمتغير واحد.
- حافظ على كتل `unsafe` صغيرة ومعلّقة؛ وأعد تصدير واجهة منتقاة بـ `pub use`؛ ووثّق كل عنصر عام بمثال قابل للتشغيل.

## 31) الأخطاء الشائعة

| الخطأ | العرَض | الإصلاح |
|---|---|---|
| الاستعمال بعد النقل | `E0382: borrow of moved value` | استعِر، أو `.clone()`، أو أعد هيكلة الملكية |
| `&mut` مع `&` حي | `E0502: cannot borrow as mutable` | قصّر النطاقات، قسّم البنية، أو `RefCell` |
| إعادة مرجع إلى محلي | `E0515` / `E0106` | أعِد بيانات مملوكة أو أضف معامل فترة حياة |
| `unwrap()` في الإنتاج | هلع عند `None`/`Err` | `?`، أو `expect("context")`، أو عالِج الحالة |
| فهرسة `v[i]` | هلع خارج الحدود | `v.get(i)` ← `Option<&T>` |
| فيض الأعداد الصحيحة | هلع تصحيح، التفاف إصدار | `checked_*`، `saturating_*`، `overflow-checks` |
| `String` مقابل `&str` | تخصيص زائد، أخطاء أنواع | خذ `&str`، وأعِد `String` عند الامتلاك |
| إنزال المؤقت مبكراً | `E0716` | اربط المالك بـ `let` أولاً |
| استعارة `RefCell` مزدوجة | هلع زمن تشغيل | `try_borrow`، أو هيكلة، أو `Cell` |
| دورة `Rc` | تسريب ذاكرة | `Weak` للمراجع العكسية |
| قفل `Mutex` مزدوج | جمود | أنزِل الحارس أو استخدم قفلاً واحداً |
| قفل مُمسك عبر `.await` | الـ future ليست `Send`، توقف | حدّد نطاق الحارس، أو `tokio::sync::Mutex` |
| `clone()` في كل مكان | بطء، إخفاء أخطاء | استعِر؛ انسخ عند حدود الواجهة فقط |
| مساواة العوائم | `0.1 + 0.2 != 0.3` | قارن بإبسيلون أو استخدم أعداداً صحيحة |
| ترتيب `HashMap` | اختبارات/مخرجات غير محددة | `BTreeMap` أو رتّب المفاتيح |
| اقتطاع `as` | فقدان صامت للبيانات | `try_from` / `try_into` |
| تخطّي `drop` | `process::exit`، `mem::forget`، `panic=abort` | صفّح/نظّف صراحةً |
| `?` في `main` | يحتاج نوع إرجاع `Result` | `fn main() -> Result<(), E>` |

## 32) الجدول الزمني للإصدارات والميزات الحديثة

| الإصدار | الميزة |
|---|---|
| 1.0 (2015) | أول إصدار مستقر، إصدار 2015 |
| 1.31 (2018) | إصدار 2018، و`dyn Trait`، وفاحص استعار NLL |
| 1.39 (2019) | `async`/`await` |
| 1.45 (2020) | تشبع تحويلات `as` من عائم ← صحيح |
| 1.51 (2021) | التعميم الثابت (MVP للـ const generics) |
| 1.56 (2021) | إصدار 2021، والتقاط إغلاقات منفصل (disjoint captures) |
| 1.62 (2022) | `cargo add` |
| 1.63 (2022) | الخيوط ذات النطاق، و`array::from_fn` |
| 1.65 (2022) | `let`-`else`، وGATs |
| 1.70 (2023) | `OnceLock`، و`Option::is_some_and` |
| 1.75 (2023) | `async fn` في السمات، وRPITIT |
| 1.80 (2024) | `LazyLock`، و`LazyCell` |
| 1.85 (2025) | إصدار 2024، والإغلاقات غير المتزامنة |
| 1.88 (2025) | سلاسل let في `if`/`while` |

إصدار 2024: كتل `unsafe extern`، والصيغة `#[unsafe(no_mangle)]`، وحجز `gen`، ومنع مراجع `static mut`، ونطاقات مؤقتات تعابير الذيل، وتغيرات التقاط فترات RPIT، وتحذير `unsafe_op_in_unsafe_fn` افتراضياً.

## 33) ملحق الأوامر

```bash
# toolchain
rustup update && rustup show
rustup default stable
rustup override set nightly
rustup component add clippy rustfmt rust-analyzer
rustup component add miri --toolchain nightly

# project
cargo new app
cargo new --lib mylib
cargo init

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
cargo bench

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

## 34) الموارد الرسمية

- كتاب لغة Rust (The Rust Programming Language): https://doc.rust-lang.org/book/
- واجهة المكتبة القياسية: https://doc.rust-lang.org/std/
- مرجع اللغة: https://doc.rust-lang.org/reference/
- كتاب Cargo: https://doc.rust-lang.org/cargo/
- قائمة قواعد Clippy: https://doc.rust-lang.org/clippy/
- دليل الإصدارات: https://doc.rust-lang.org/edition-guide/
- دليل Rustonomicon للـ unsafe: https://doc.rust-lang.org/nomicon/
- تنبيهات RustSec: https://rustsec.org/
- سجل الحزم: https://crates.io/ · الوثائق: https://docs.rs/
- ملاحظات الإصدار: https://releases.rs/ · المدونة: https://blog.rust-lang.org/
- الموقع الرسمي للمشروع: https://www.rust-lang.org/

