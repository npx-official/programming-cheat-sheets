# C++ — Cheat Sheet

> مرجع C++ حديث: جوهر C++20 مع تمييز إضافات C++23. دلالات القيمة، RAII، القوالب، والمكتبة القياسية.

## 1) نظرة عامة

- متعدد الأنماط: إجرائي، كائني، عام (generic)، وأسلوب وظيفي؛ يُترجم مسبقاً إلى كود أصلي بتجريدات بلا كلفة.
- أنواع ثابتة واسمية؛ القوالب تعمل كـ duck typing وقت الترجمة.
- لا جامع قمامة: كائنات المكدس، RAII، والمؤشرات الذكية. السلوك غير المعرّف لا يُفحص وقت التشغيل.
- الاستخدامات: الأنظمة، الألعاب، الأنظمة المدمجة، الحوسبة العالية، المتصفحات، قواعد البيانات، التداول، الصوت، تشغيل نماذج التعلّم.

| المعيار | السنة | أبرز الميزات |
|---|---|---|
| C++98/03 | 1998/2003 | STL، القوالب، الاستثناءات، RTTI |
| C++11 | 2011 | دلالات النقل، `auto`، اللامبدا، `nullptr`، المؤشرات الذكية، الخيوط |
| C++14 | 2014 | لامبدا عامة، `make_unique`، قوالب المتغيرات |
| C++17 | 2017 | structured bindings، `if constexpr`، fold، `optional/variant/any`، `string_view`، `filesystem` |
| C++20 | 2020 | concepts، ranges، modules، coroutines، `span`، `format`، `<=>`، `jthread` |
| C++23 | 2023 | `expected`، `print`، `flat_map`، `mdspan`، `stacktrace`، `ranges::to` |
| C++26 | 2026 | reflection، `std::execution`، contracts، `std::simd`، `inplace_vector` |

## 2) التثبيت وسلسلة الأدوات

```bash
sudo apt install build-essential g++ clang cmake ninja-build gdb valgrind   # Debian/Ubuntu
sudo dnf install gcc-c++ clang cmake ninja-build gdb valgrind               # Fedora
brew install gcc llvm cmake ninja                                          # macOS
# Windows: Visual Studio Build Tools (MSVC) or MSYS2/MinGW-w64
```

```bash
g++ --version && clang++ --version && cmake --version
g++ -std=c++20 -O2 -Wall -Wextra -Wpedantic main.cpp -o main && ./main
clang++ -std=c++23 -O2 main.cpp -o main
g++ -std=c++20 -c main.cpp -o main.o     # compile only; -E preprocess; -S assembly
```

- **REPL:** لا يوجد في سلسلة الأدوات القياسية؛ استخدم `cling` (مفسّر مبني على Clang) أو ملف `main.cpp` مؤقت.
- **الحزم:** vcpkg و Conan 2 وحزم النظام (`libfmt-dev`). **البناء:** CMake (§25). **التنسيق والفحص:** §26.

## 3) هيكل البرنامج ونقطة الدخول

```cpp
#include <iostream>

int main(int argc, char** argv) {          // exactly one entry point per program
    if (argc > 1) std::cout << argv[1] << '\n';
    std::cout << "hello\n";
    return 0;                              // 0 = success; implicit if omitted
}
```

- التعليقات: `// سطر` و`/* كتلة */` (غير قابلة للتداخل). `#if 0 ... #endif` لتعطيل كتلة.
- المعرّفات: حروف وأرقام و`_`؛ لا تبدأ برقم؛ حساسة لحالة الأحرف. `__x` و`_X` محجوزة.
- `std::exit(code)` يتجاوز هدم الكائنات المحلية؛ `return` من `main` لا يفعل ذلك.

```text
alignas alignof and and_eq asm auto bitand bitor bool break case catch char char8_t
char16_t char32_t class compl concept const consteval constexpr constinit const_cast
continue co_await co_return co_yield decltype default delete do double dynamic_cast
else enum explicit export extern false float for friend goto if import inline int long
module mutable namespace new noexcept not not_eq nullptr operator or or_eq private
protected public register reinterpret_cast requires return short signed sizeof static
static_assert static_cast struct switch template this thread_local throw true try
typedef typeid typename union unsigned using virtual void volatile wchar_t while xor xor_eq
```

- **وحدات الترجمة:** كل `.cpp` يُترجم منفرداً؛ الهيدرات تُضمَّن نصياً. قاعدة ODR: تعريف واحد لكل كيان في البرنامج.
- حارس الهيدر (أو `#pragma once`): `#ifndef PROJECT_FOO_HPP` / `#define PROJECT_FOO_HPP` … `#endif`.

## 4) الأنواع والقيم الحرفية

| النوع | الحجم المعتاد | ملاحظات |
|---|---|---|
| `bool` | 1 | `true` / `false` |
| `char` | 1 | 8 بتات على الأقل؛ الإشارة معرّفة حسب التنفيذ |
| `short` / `int` / `long` / `long long` | 2 / 4 / 4–8 / 8 | 16 / 16 / 32 / 64 بت على الأقل |
| `float` / `double` / `long double` | 4 / 8 / 8–16 | IEEE-754 binary32/64؛ على x86-64 النوع الممتد 80 بت داخل 16 بايت |
| `std::size_t` / `std::ptrdiff_t` | 8 | ناتج `sizeof` غير الموقّع / فرق المؤشرات الموقّع |
| `std::int32_t`، `std::uint64_t`، … | دقيق | `<cstdint>`؛ فقط إن وُجد العرض الدقيق |
| `char8_t` / `char16_t` / `char32_t` | 1/2/4 | وحدات ترميز UTF-8/16/32 (C++20 / C++11) |
| `std::byte` | 1 | ذاكرة خام، عمليات بتية فقط (C++17) |
| `void` | — | بلا قيمة؛ `void*` مؤشر بلا نوع |

```cpp
#include <cstdint>
int dec = 42, hex = 0x2A, bin = 0b1010'1010;   // C++14 binary + digit separators
unsigned u = 42u;  long long big = 42LL;
double d = 3.14;  float f = 3.14f;  double sci = 1e-3;
char c = 'A';  const char* cs = "C string";  std::string s = "std::string";
auto sv = "literal"sv;                          // std::string_view (C++17)

enum Color { Red, Green, Blue };                     // unscoped: names leak, converts to int
enum class State : std::uint8_t { Idle, Run, Stop }; // scoped, fixed underlying type
int n = static_cast<int>(State::Run);
auto raw = std::to_underlying(State::Run);           // C++23

union Bits { std::uint32_t u; float f; };            // one active member at a time
std::optional<int> maybe = 5;                        // C++17: empty or one value
if (maybe) std::cout << *maybe;
std::variant<int, std::string> v = 7;                // C++17: type-safe tagged union
v = "text";  std::cout << std::get<std::string>(v) << std::holds_alternative<int>(v);
std::any a = 42;  std::cout << std::any_cast<int>(a);   // C++17: type-erased any
```

```cpp
int i = 3.9;                        // implicit narrowing: i == 3
int j{3.9};                         // ERROR: brace init forbids narrowing
auto p1 = static_cast<double>(i);              // numeric, up/down cast
auto p2 = dynamic_cast<Derived*>(base);        // checked, needs polymorphism + RTTI
auto p3 = const_cast<char*>(cstr);             // remove const
auto p4 = reinterpret_cast<std::uintptr_t>(ptr);  // bit reinterpretation
```

- `static_cast`: التحويلات الرقمية والصعود/الهبوط و`void*` إلى `T*`. `dynamic_cast`: هبوط آمن (RTTI). `const_cast`: إضافة/إزالة `const`. `reinterpret_cast`: مؤشر ↔ عدد وأنواع مؤشرات غير مترابطة.

```cpp
auto x = 10;                 // int
auto& r = x;                 // int&
const auto& cr = x;          // const int&
decltype(x) y = 5;           // int
decltype((x)) z = x;         // int& (parenthesized expression)
auto [id, name] = pair;      // structured binding (C++17)
std::vector v{1, 2, 3};      // CTAD: std::vector<int> (C++17)
```

- `auto` يُسقط `const` والمراجع ما لم تكتب `auto&` أو `const auto&`.

## 5) المتغيرات والثوابت والنطاق والعمر

```cpp
int a;                  // uninitialized — reading it is UB
int b{};                // value-initialized to 0 (prefer)
int c{42};              // brace init, rejects narrowing
std::vector<int> v(10); // 10 value-initialized elements
std::vector<int> w{10}; // one element: 10

const int k = 5;                            // runtime constant
constexpr int N = 100;                      // compile-time constant
consteval int sq(int x) { return x * x; }   // C++20: must be constant-evaluated
constinit static int counter = 0;           // C++20: constant init, not const
static int file_local = 0;                  // internal linkage
thread_local int tls = 0;                   // one per thread
inline int global_counter = 0;              // C++17: one definition across TUs
```

| التخزين | العمر | الظهور |
|---|---|---|
| محلي تلقائي | نهاية الكتلة | الكتلة |
| `static` محلي | نهاية البرنامج، يُهيأ مرة | الكتلة |
| `static` عام / فضاء مجهول | البرنامج | وحدة الترجمة |
| `thread_local` | لكل خيط | حسب الإعلان |
| `new` / `make_unique` | حتى الحذف / موت المالك | عبر المؤشر |
| مؤقت | نهاية التعبير الكامل | التعبير |

- التظليل: الإعلان الداخلي يخفي الخارجي (`-Wshadow`). الأسماء في فضاء مجهول لها ربط داخلي.
- `[[maybe_unused]]` يكتم تحذيرات عدم الاستخدام؛ `[[nodiscard]]` يحذّر عند إهمال القيمة المُعادة.

## 6) المعاملات

```cpp
int a = 7, b = 2;
a + b; a - b; a * b; a / b;    // integer division truncates: 3
a % b;                          // 1 (sign follows the dividend)
a << 1; a >> 1;  a & b; a | b; a ^ b; ~a;
!a; a && b; a || b;             // logical, short-circuit
a == b; a != b; a < b; a >= b;  a <=> b;   // C++20 three-way: <0, ==0, >0
++a; a--;  a = b; a += b; a -= b; a *= b; a /= b; a %= b;
(a > b) ? a : b;
```

| المستوى (عالٍ → منخفض) | المعاملات |
|---|---|
| 1 | `::` |
| 2 | `a++` `a--` `f()` `a[]` `.` `->` |
| 3 | `++a` `--a` `!` `~` أحادي `+ -` `*` `&` `sizeof` `new` `delete` التحويلات |
| 4 | `.*` `->*` |
| 5 | `*` `/` `%` |
| 6 | `+` `-` |
| 7 | `<<` `>>` |
| 8 | `<=>` ثم `<` `<=` `>` `>=` ثم `==` `!=` |
| 9 | `&` ثم `^` ثم `\|` ثم `&&` ثم `\|\|` |
| 10 | `?:` `throw` `=` `+=` … `,` |

- مزالق: `*p++` تعني `*(p++)`؛ `a & b == c` تعني `a & (b == c)`؛ `x << 2 + 1` تعني `x << 3`.
- تجاوز الحد الموقّع **سلوك غير معرّف**؛ غير الموقّع يلتف بمعامل 2^N. لا تُحمّل `&&` أو `||` أو `,` — يُفقد الاختصار.

## 7) النصوص ومعالجتها

```cpp
#include <string>
std::string s = "hello";
s += " world";  s.size();  s.empty();  s.capacity();
s[0];  s.at(0);                  // at() throws std::out_of_range
s.substr(1, 4);                  // "ello" (pos, len)
s.find("world");                 // std::string::npos if absent
s.starts_with("he");  s.ends_with("ld");   // C++20
s.replace(0, 5, "hi");  s.insert(2, "X");  s.erase(0, 1);
s.c_str();                       // const char*, NUL-terminated
std::stoi("42");  std::stod("3.14");  std::to_string(42);
```

```cpp
void print(std::string_view sv);   // C++17: non-owning view, no allocation
std::string_view sv = s;           // valid only while s is alive and unmodified
```

- **الترميز:** `std::string` حاوية بايتات. يعمل UTF-8 كبايتات؛ `std::u8string` (C++20) صريح لـ UTF-8. لا دعم لتجميع الحروف أو تغيير الحالة — استخدم ICU.
- **النصوص الخام:** `R"(C:\path\no\escapes)"` و`R"delim(...)delim"`.

```cpp
#include <format>                              // C++20
std::string line = std::format("{} + {} = {}", 1, 2, 3);
std::format("{:08.3f}", 3.14159);              // "0003.142"
std::format("{:>8}", "hi");                    // "      hi"
#include <print>                               // C++23
std::print("hello {}\n", 42);
```

- التعبيرات النمطية في `<regex>` (§22)؛ صحيحة لكنها بطيئة — فضّل التحليل اليدوي في المسارات الحرجة.

## 8) الحاويات وهياكل البيانات

| الحاوية | الهيدر | الوصول | الإدراج/الحذف | ملاحظات |
|---|---|---|---|---|
| `std::vector<T>` | `<vector>` | O(1) بالفهرس | O(1) مطفأ في النهاية، O(n) في الوسط | متجاورة، الخيار الافتراضي |
| `std::array<T,N>` | `<array>` | O(1) | حجم ثابت | بلا كومة، يعرف حجمه |
| `std::deque<T>` | `<deque>` | O(1) بالفهرس | O(1) من الطرفين | تخزين مقسّم |
| `std::list<T>` | `<list>` | O(n) للمرور | O(1) عند المكرر | عقدة لكل عنصر، locality ضعيف |
| `std::forward_list<T>` | `<forward_list>` | O(n) | O(1) بعد الموضع | قائمة مفردة |
| `std::map<K,V>` / `std::set<T>` | `<map>` `<set>` | O(log n) | O(log n) | مرتبة، شجرة حمراء-سوداء |
| `std::multimap` / `multiset` | نفسها | O(log n) | O(log n) | مفاتيح مكررة |
| `std::unordered_map` / `unordered_set` | `<unordered_map>` | O(1) متوسط، O(n) أسوأ | O(1) متوسط | جدول تجزئة، ترتيب غير مستقر |
| `std::stack` / `queue` | `<stack>` `<queue>` | top/front O(1) | O(1) | محوّلات فوق `deque` |
| `std::priority_queue<T>` | `<queue>` | top O(1) | push/pop O(log n) | كومة ثنائية |
| `std::flat_map` / `flat_set` | `<flat_map>` | O(log n) | O(n) | C++23، متجه مرتب، صديق للكاش |
| `std::span<T>` | `<span>` | O(1) | — | عرض غير مالك لبيانات متجاورة (C++20) |

```cpp
std::vector<int> v{3, 1, 4, 1, 5};
v.push_back(9);  v.pop_back();  v.emplace_back(7);   // construct in place
v.reserve(100);  v.size();  v.empty();  v.capacity();
v.clear();                                            // size 0, capacity kept

std::map<std::string, int> m;
m["a"] = 1;                    // default-inserts if missing
m.try_emplace("c", 3);         // C++17: no temporary if key exists
if (auto it = m.find("a"); it != m.end()) std::cout << it->second;

std::unordered_map<std::string, int> um;
um.reserve(64);  um.insert({"b", 2});  um.contains("b");  // contains: C++20
```

```cpp
#include <span>
void consume(std::span<const int> data) { for (int x : data) std::cout << x; }
std::vector<int> v{1, 2, 3};
consume(v);                    // accepts vector, array, C array
```

- فضّل `vector` ما لم يوجد قياس يبرر غيره؛ `list` نادراً ما تكون أسرع حتى في الإدراج الوسطي.
- `vector<bool>` عبارة عن bitset: `operator[]` يعيد proxy لا `bool&`. استخدم `vector<char>` عند الحاجة لمراجع حقيقية.
- `map::operator[]` ينشئ القيمة الافتراضية؛ استخدم `find`/`at`/`contains` للبحث فقط.

## 9) التحكم في التدفق

```cpp
if (x > 0) { } else if (x == 0) { } else { }
if (auto it = m.find(key); it != m.end()) use(it->second);   // C++17 init-statement
if constexpr (std::is_integral_v<T>) { /* compiled only for integral T */ }

switch (code) {
    case 1: do_one(); [[fallthrough]];       // explicit fallthrough
    case 2: do_two(); break;
    default: break;
}
while (cond) { }  do { } while (cond);
for (int i = 0; i < n; ++i) { }
for (const auto& item : container) { }       // range-for
for (auto&& [k, val] : map) { }              // structured binding
```

- `break` يخرج من الحلقة/الـ switch الداخلية؛ `continue` يقفز للدورة التالية.
- لا يوجد `break` مُسمّى: استخدم علماً أو دالة مساعدة أو `goto` إلى تسمية تنظيف واحدة.
- `switch` يعمل على الأعداد والتعدادات لا النصوص؛ `-Wswitch` يحذّر من التعدادات الناقصة.
- range-for فوق مؤقت آمنة؛ تعديل الحاوية داخل الحلقة ليس كذلك.
- Coroutines (C++20): `co_await` و`co_yield` و`co_return`؛ `std::generator` (C++23) هو نوع المولّد القياسي.

## 10) الدوال

```cpp
int add(int a, int b = 0);                    // declaration, default argument
int add(int a, int b) { return a + b; }
void swap(int& a, int& b) noexcept;           // references avoid copies
void log(const std::string& msg);             // const& for read-only non-trivial types
[[nodiscard]] int compute();                  // warns if result is ignored
inline int fast(int x) { return x * 2; }      // ODR-safe in headers
constexpr int square(int x) { return x * x; } // usable at compile time
void print(int);  void print(double);         // overloading
int fact(int n) { return n <= 1 ? 1 : n * fact(n - 1); }
int (*fp)(int, int) = &add;                   // function pointer

template <typename F>
void repeat(int n, F f) { for (int i = 0; i < n; ++i) f(i); }   // higher-order
```

```cpp
auto add2   = [](int a, int b) { return a + b; };
auto by_val = [k = 2](int x) { return x * k; };      // init-capture (C++14)
auto by_ref = [&total](int x) { total += x; };       // capture by reference
auto all    = [=, &total] { return total; };         // default by value, total by ref
auto mut    = [n = 0]() mutable { return ++n; };     // mutable state
auto generic = [](auto a, auto b) { return a + b; }; // generic lambda (C++14)
std::sort(v.begin(), v.end(), [](int a, int b) { return a > b; });
auto size_of = []<typename T>(const std::vector<T>& v) { return v.size(); };  // C++20
```

- `[this]` يلتقط الكائن الحالي؛ `[*this]` ينسخه (C++17). اللامبدا التي تلتقط بالمرجع يجب ألا تعيش أطول من مراجعها.
- فضّل اللامبدا على `std::bind`؛ `std::function` يضيف محواً للنوع وقد يخصص ذاكرة.
- علّم الدوال `noexcept` عندما لا ترمي — مطلوب لنقل آمن داخل الحاويات.

## 11) الفضاءات والوحدات وتخطيط المشروع

```cpp
namespace app { namespace detail { int helper(); } int api(); }
namespace app::net { void connect(); }     // C++17 nested namespace
namespace { int file_private = 0; }        // anonymous: internal linkage
using app::api;                            // using-declaration
namespace fs = std::filesystem;            // namespace alias
using enum State;                          // C++20: bring enumerators into scope
```

- **ADL:** البحث يجد الدوال في فضاء معاملاتها — لهذا يعمل `operator<<` دون تأهيل.
- لا تكتب `using namespace std;` في هيدر. `inline namespace v1` يصدّر إصداراً من الواجهة مع إبقاء `app::api`.

```cpp
// math.cppm — modules (C++20)
export module math;
export int add(int a, int b) { return a + b; }
// main.cpp:  import math;  int main() { return add(1, 2); }
```

```text
g++ -std=c++20 -fmodules-ts -c math.cppm -o math.o && g++ -std=c++20 -fmodules-ts main.cpp math.o -o app
```

- دعم الوحدات لا يزال متفاوتاً؛ الهيدرات تبقى الخيار المحمول.

```text
project/  CMakeLists.txt  include/app/foo.hpp  src/foo.cpp  src/main.cpp  tests/test_foo.cpp
```

- الهيدرات العامة تحت `include/` والخاصة بجوار ملفات `.cpp`؛ ضمّن ما تستخدمه فقط.

## 12) الأصناف والبرمجة الكائنية

```cpp
class Account {
public:
    Account() = default;                              // default ctor
    explicit Account(double balance) : balance_(balance) {}  // no implicit conversion
    virtual ~Account() = default;                     // virtual destructor
    double balance() const noexcept { return balance_; }
    virtual void deposit(double amount) { balance_ += amount; }
    static Account open(double initial) { return Account{initial}; }  // factory
protected:
    double balance_{0.0};                             // in-class initializer
};
class Savings final : public Account {                // final: cannot be inherited
public:
    using Account::Account;                           // inherit constructors
    void deposit(double amount) override { Account::deposit(amount * 1.01); }  // checked
};
```

```cpp
struct Point {
    int x, y;
    Point() : x(0), y(0) {}                       // default
    Point(int x_, int y_) : x(x_), y(y_) {}       // parameterized
    Point(int v) : Point(v, v) {}                 // delegating ctor
    explicit Point(double) = delete;              // forbid silent conversion
};
```

- تُهيأ الأعضاء بترتيب **الإعلان** لا بترتيب قائمة التهيئة (`-Wreorder`). استخدم `explicit` على البواني أحادية المعامل.

### قاعدة 0 / 3 / 5

- **قاعدة 0:** احتفظ بالموارد في أعضاء تدير نفسها (`string`، `vector`، `unique_ptr`) — لا تكتب أياً من الخمسة.
- **قاعدة 3:** الهادم وباني النسخ وإسناد النسخ تسير معاً. **قاعدة 5:** أضف باني النقل وإسناد النقل بـ`noexcept`.

```cpp
class Buffer {
public:
    explicit Buffer(std::size_t n) : data_(new int[n]{}), size_(n) {}
    ~Buffer() { delete[] data_; }                                   // RAII: release
    Buffer(const Buffer& o) : data_(new int[o.size_]), size_(o.size_) {
        std::copy(o.data_, o.data_ + size_, data_);
    }
    Buffer& operator=(const Buffer& o) { if (this != &o) { Buffer tmp(o); swap(tmp); } return *this; }
    Buffer(Buffer&& o) noexcept : data_(o.data_), size_(o.size_) { o.data_ = nullptr; o.size_ = 0; }
    Buffer& operator=(Buffer&& o) noexcept {
        if (this != &o) { delete[] data_; data_ = o.data_; size_ = o.size_; o.data_ = nullptr; o.size_ = 0; }
        return *this;
    }
    void swap(Buffer& o) noexcept { std::swap(data_, o.data_); std::swap(size_, o.size_); }
private:
    int* data_;
    std::size_t size_;
};
```

- **RAII:** احصل على المورد في الباني وأطلقه في الهادم. الهادمات تعمل عند الخروج من النطاق **وأثناء** فك المكدس، فالتنظيف تلقائي (كما في `Buffer`).

### تحميل المعاملات

```cpp
struct Vec2 {
    double x{}, y{};
    Vec2 operator+(const Vec2& o) const { return {x + o.x, y + o.y}; }
    Vec2& operator+=(const Vec2& o) { x += o.x; y += o.y; return *this; }
    bool operator==(const Vec2&) const = default;       // C++20
    auto operator<=>(const Vec2&) const = default;      // C++20: <, <=, >, >=
    double& operator[](std::size_t i) { return i == 0 ? x : y; }
    Vec2& operator++() { ++x; ++y; return *this; }      // prefix
    Vec2 operator++(int) { auto t = *this; ++*this; return t; }  // postfix
    explicit operator bool() const { return x != 0 || y != 0; }
    friend std::ostream& operator<<(std::ostream& os, const Vec2& v) {
        return os << '(' << v.x << ", " << v.y << ')';
    }
};
```

| المعامل | التوقيع المعتاد | ملاحظات |
|---|---|---|
| `+ - * / %` | `T operator+(const T&, const T&)` | دالة حرة، الطرفان قابلان للتحويل |
| `+= -= *= /=` | `T& operator+=(const T&)` | عضو، يعيد `*this` |
| `==` / `<=>` | `bool operator==(const T&) const` | `= default` يولّد `!=`؛ `<=>` يولّد الجميع |
| `[]` `()` `->` | `T& operator[](std::size_t)` | `()` تجعله functor؛ أضف نسخاً `const` |
| `<<` `>>` | `std::ostream& operator<<(std::ostream&, const T&)` | إدخال/إخراج، دالة حرة |
| `++` `--` | بادئة `T&`، لاحقة `T(int)` | اللاحقة تعيد القيمة القديمة؛ `operator bool` يجب أن يكون `explicit` |

- لا تُحمّل `&&` أو `||` أو `,` أو `&` الأحادية. المعاملات الثنائية المتماثلة مكانها فضاء الصنف كدوال حرة.

```cpp
class Widget {
    friend class Inspector;                        // grants access to privates
public:
    static int count() { return count_; }          // static member function
    inline static int count_ = 0;                  // C++17 inline static data member
    struct Config { int width = 80; };             // nested type
    enum class Mode { Fast, Safe };                // nested enum
    using Callback = void (*)(int);                // nested alias
};
```

### الوراثة والإرسال الافتراضي و RTTI

```cpp
class Shape {
public:
    virtual ~Shape() = default;              // REQUIRED for polymorphic deletion
    virtual double area() const = 0;         // pure virtual -> abstract class
};
class Circle : public Shape {
public:
    explicit Circle(double r) : r_(r) {}
    double area() const override { return 3.14159265358979 * r_ * r_; }
private:
    double r_;
};
void print_area(const Shape& s) { std::cout << s.area(); }   // dynamic dispatch
std::vector<std::unique_ptr<Shape>> shapes;
shapes.push_back(std::make_unique<Circle>(2.0));

struct Base { virtual ~Base() = default; };
struct D1 : Base { int a = 1; };
struct D2 : Base { int b = 2; };
Base* p = new D1;
if (auto* d = dynamic_cast<D1*>(p)) std::cout << d->a;   // nullptr on failure
try { D2& r = dynamic_cast<D2&>(*p); }                    // reference cast throws
catch (const std::bad_cast&) { std::cout << "not a D2\n"; }
std::cout << typeid(*p).name() << '\n';                   // implementation-defined
delete p;
```

- `override` يحوّل عدم تطابق التوقيع إلى خطأ ترجمة؛ `final` يمنع التجاوز أو الوراثة.
- **الهادم الافتراضي:** حذف كائن مشتق عبر مؤشر أساسي دون هادم افتراضي سلوك غير معرّف.
- **تقطيع الكائن:** تمرير أو تخزين `Derived` بالقيمة كـ`Base` ينسخ الجزء الأساسي فقط — مرّر بالمرجع أو المؤشر.
- **الوراثة المتعددة:** مسموحة؛ الأسماء الملتبسة تحتاج `Base::member`. الوراثة الافتراضية `virtual public Base` تحل المعيّن ولكن بكلفة. فضّل التركيب.
- `-fno-rtti` يعطّل `dynamic_cast`/`typeid`؛ `typeid(*p).name()` مشوّه وغير محمول.

## 13) دلالات النقل

| الفئة | المعنى | أمثلة |
|---|---|---|
| lvalue | كائن مسمّى له عنوان | `x`، `*p`، `v[0]` |
| xvalue | كائن على وشك الانتهاء وله هوية | `std::move(x)` |
| prvalue | مؤقت بلا هوية | `42`، إعادة بالقيمة |
| rvalue | xvalue أو prvalue | — |

```cpp
#include <utility>
std::string a = "hello";
std::string b = std::move(a);        // b steals the buffer; a is "valid but unspecified"
std::vector<int> v2 = std::move(v1); // O(1), no element copies

template <typename T>
void sink(T&& v) { target(std::forward<T>(v)); }       // forwarding reference + perfect forwarding
template <typename... Args>
auto make(Args&&... args) { return std::make_unique<Widget>(std::forward<Args>(args)...); }
```

- `std::move` مجرد تحويل إلى `T&&` — لا ينقل شيئاً بنفسه. `std::move(const_obj)` ينسخ بصمت. أعد تهيئة الكائن المنقول قبل استخدامه.
- **مرجع التمرير (forwarding reference):** `T&&` حيث `T` وسيط قالب مستنتج. استخدم `std::forward<T>` للحفاظ على فئة القيمة؛ و`std::move` للـ rvalues المعروفة.
- **حذف النسخ (copy elision):** C++17 يضمن عدم النسخ/النقل من prvalue (`return Widget{};`). NRVO (`return local;`) اختياري لكنه معمّم. `return std::move(local);` يعطّل NRVO — وهو إضرار بالأداء.
- بواني النقل يجب أن تكون `noexcept`؛ وإلا عادت `std::vector` للنسخ عند إعادة التوزيع.

## 14) القوالب والمفاهيم والبرمجة الوصفية

```cpp
template <typename T>
T max_of(T a, T b) { return a > b ? a : b; }
template <typename T, std::size_t N>
constexpr std::size_t array_size(const T (&)[N]) noexcept { return N; }
template <typename T = int> struct Box { T value{}; };   // default template argument

template <typename T> struct Printer { static void print(const T& v) { std::cout << v; } };
template <> struct Printer<bool> { static void print(bool v) { std::cout << (v ? "true" : "false"); } };
template <typename T> struct Printer<T*> { static void print(T* p) { std::cout << static_cast<const void*>(p); } };
```

```cpp
template <typename... Ts>
auto sum_all(Ts... xs) { return (xs + ... + 0); }          // C++17 fold
template <typename... Ts>
void log_all(const Ts&... xs) { ((std::cout << xs << ' '), ...); }   // comma fold
template <typename... Ts>
constexpr std::size_t count_args(Ts...) { return sizeof...(Ts); }
```

- الطيّات: `(pack + ...)` و`(... + pack)` تتوسع إلى `a+b+c`؛ `(init + ... + pack)` إلى `init+a+b+c`؛ `(f(xs), ...)` إلى `f(a), f(b), f(c)`.

```cpp
#include <type_traits>
template <typename T, typename = std::enable_if_t<std::is_integral_v<T>>>   // SFINAE
T twice(T v) { return v * 2; }

template <typename T, typename = void> struct has_size : std::false_type {};   // detection idiom
template <typename T>
struct has_size<T, std::void_t<decltype(std::declval<T>().size())>> : std::true_type {};

template <typename T> void describe(const T& v) {   // C++17: compile-time branch
    if constexpr (std::is_arithmetic_v<T>) std::cout << "number";
    else std::cout << "object";
}
```

```cpp
#include <concepts>                                   // C++20
template <typename T> concept Number = std::is_arithmetic_v<T>;
template <typename T> concept Sized = requires(T t) {
    { t.size() } -> std::convertible_to<std::size_t>;
};
template <Number T>
T clamp_to(T v, T lo, T hi) { return v < lo ? lo : (v > hi ? hi : v); }
template <typename T> requires Sized<T> && Number<typename T::value_type>
void summarize(const T& c);
void print_all(const std::ranges::range auto& r);     // constrained auto
```

| المفهوم | المعنى |
|---|---|
| `std::same_as<A,B>` / `std::convertible_to<From,To>` | تماثل الأنواع / تحويل ضمني |
| `std::integral<T>` / `std::floating_point<T>` | فئة حسابية |
| `std::copyable<T>` / `std::movable<T>` | دلالات القيمة |
| `std::ranges::range<T>` / `std::invocable<F, Args...>` | يملك begin/end / قابل للنداء |

```cpp
std::is_integral_v<T>;  std::is_pointer_v<T>;  std::is_same_v<A, B>;
std::is_base_of_v<Base, Derived>;  std::decay_t<T>;  std::remove_reference_t<T>;
std::conditional_t<Cond, A, B>;  std::enable_if_t<Cond, T>;  std::underlying_type_t<E>;
```

```cpp
template <typename Derived> struct Counted {      // CRTP: mixin + static polymorphism
    static inline int alive = 0;
    Counted() { ++alive; }  Counted(const Counted&) { ++alive; }  ~Counted() { --alive; }
};
struct Widget : Counted<Widget> {};
template <typename D> struct Shape {
    double area() const { return static_cast<const D*>(this)->area_impl(); }
};
struct Circle : Shape<Circle> { double r{}; double area_impl() const { return 3.14159 * r * r; } };
```

- فضّل concepts للقيود؛ CRTP للـ mixins والواجهات الثابتة بلا vtable.

## 15) خوارزميات STL والمكررات والـ Ranges

| فئة المكرر | الإمكانات | أمثلة |
|---|---|---|
| input / output | تمريرة واحدة، قراءة أو كتابة | `istream_iterator`، `back_inserter` |
| forward | عدة تمريرات، للأمام فقط | `forward_list`، `unordered_map` |
| bidirectional | كذلك `--` | `list`، `map`، `set` |
| random access | `+ n` و`[]` و`<` بـ O(1) | `vector`، `deque`، `array` |
| contiguous (C++20) | وصول عشوائي + تخزين متجاور | `vector`، `array`، `string`، `span` |

```cpp
#include <algorithm>
#include <numeric>
#include <iterator>
std::sort(v.begin(), v.end());  std::sort(v.begin(), v.end(), std::greater<>{});
std::ranges::sort(v);                                   // C++20: whole container
auto it = std::find(v.begin(), v.end(), 4);
bool any_even = std::any_of(v.begin(), v.end(), [](int n) { return n % 2 == 0; });
int total = std::accumulate(v.begin(), v.end(), 0);
int c     = std::clamp(15, 0, 10);                      // C++17: 10
std::iota(v.begin(), v.end(), 0);  std::reverse(v.begin(), v.end());
auto it2 = std::lower_bound(v.begin(), v.end(), 3);     // first >= 3 (sorted input)
bool found = std::binary_search(v.begin(), v.end(), 3);
std::vector<int> out;
std::transform(v.begin(), v.end(), std::back_inserter(out), [](int n) { return n * n; });
std::copy_if(v.begin(), v.end(), std::back_inserter(out), [](int n) { return n > 2; });
auto n = std::ssize(v);                                 // C++20: signed size
```

```cpp
// Remove-erase: remove/unique only move elements, they do not shrink the container
v.erase(std::remove(v.begin(), v.end(), 4), v.end());
std::erase(v, 4);                                      // C++20
std::erase_if(v, [](int x) { return x % 2 == 0; });    // C++20
```

| المجموعة | الخوارزميات |
|---|---|
| غير معدّلة | `all_of` `any_of` `none_of` `count` `count_if` `find` `find_if` `for_each` `equal` `search` |
| معدّلة | `copy` `copy_if` `fill` `transform` `generate` `iota` `remove` `remove_if` `unique` `replace` `reverse` `rotate` `shuffle` |
| ترتيب / كومة | `sort` `stable_sort` `partial_sort` `nth_element` `is_sorted` `make_heap` `push_heap` `pop_heap` |
| بحث ثنائي | `lower_bound` `upper_bound` `equal_range` `binary_search` |
| أدنى/أقصى/رقمية | `min` `max` `clamp` `min_element` `max_element` `accumulate` `reduce` `inner_product` `gcd` `lcm` |
| عمليات المجموعات (مرتبة) | `set_union` `set_intersection` `set_difference` `includes` |
| `std::ranges::` | نفس الأسماء، تأخذ نطاقاً مباشرة؛ مع projections (C++20) |

```cpp
#include <ranges>
struct Person { std::string name; int age; };
std::vector<Person> people{{"ann", 30}, {"bob", 20}};
std::ranges::sort(people, {}, &Person::age);           // projection: sort by age

auto squares = v | std::views::filter([](int n) { return n % 2 == 0; })
                 | std::views::transform([](int n) { return n * n; })
                 | std::views::take(3);
for (int x : std::views::iota(1, 6)) std::cout << x;   // 1 2 3 4 5
auto flat = matrix | std::views::join;                 // flatten range of ranges
auto vec = std::views::iota(1, 5) | std::ranges::to<std::vector<int>>();      // C++23
for (auto [i, x] : std::views::enumerate(v)) std::cout << i << ':' << x;       // C++23
```

- العروض (views) كسولة ومرجعية: لا تخزّن أو تُعِد عرضاً يشير إلى محلي أو مؤقت. الخوارزميات تأخذ نطاقات نصف مفتوحة `[first, last)`.

## 16) المؤشرات الذكية و RAII

```cpp
#include <memory>
auto u = std::make_unique<int>(42);     // unique ownership (C++14)
auto s = std::make_shared<int>(7);      // shared ownership, one allocation
std::weak_ptr<int> w = s;               // non-owning observer
u.reset();                              // delete now; get() observes without owning
std::cout << s.use_count();
if (auto locked = w.lock()) std::cout << *locked;   // shared_ptr or nullptr

auto del = [](std::FILE* f) { if (f) std::fclose(f); };   // custom deleter
std::unique_ptr<std::FILE, decltype(del)> fp(std::fopen("a.txt", "r"), del);
auto w2 = std::move(u);                          // unique_ptr is move-only
auto arr = std::make_unique<int[]>(10);          // delete[] is used
```

| الخطأ | النتيجة | الإصلاح |
|---|---|---|
| `shared_ptr<T>(new T)` مرتين | كتابتا تحكم → حذف مزدوج | `std::make_shared<T>()` |
| دورة `shared_ptr` | تسريب | اجعل أحد الطرفين `weak_ptr` |
| `shared_ptr<T>(raw)` مع `delete raw` | تحرير مزدوج | مالك واحد فقط |
| `unique_ptr<T>(new T[5])` | حذف غير متطابق | `std::make_unique<T[]>(5)` |
| الاحتفاظ بـ`p.get()` بعد موت `p` | مؤشر معلّق | أبقِ المالك حياً أو استخدم `lock()` |

- فضّل `make_unique`/`make_shared`؛ وفضّل `unique_ptr` ما لم تكن الملكية مشتركة فعلاً. مرّر `T&`/`T*` للدوال غير المالكة؛ وخذ `unique_ptr<T>` بالقيمة لاستهلاك الملكية.

## 17) معالجة الأخطاء والاستثناءات

```text
std::exception
├── std::logic_error   (invalid_argument, domain_error, length_error, out_of_range)
├── std::runtime_error (range_error, overflow_error, underflow_error, system_error)
├── std::bad_alloc, std::bad_cast, std::bad_weak_ptr, std::bad_function_call
├── std::bad_optional_access, std::bad_variant_access (C++17), std::regex_error
```

```cpp
#include <stdexcept>
try { throw std::runtime_error("boom"); }
catch (const std::out_of_range& e) { std::cerr << "range: " << e.what() << '\n'; }  // derived first
catch (const std::exception& e) { std::cerr << "error: " << e.what() << '\n'; }      // by const&
catch (...) { throw; }                          // rethrow preserves the original type

class AppError : public std::runtime_error {    // custom exception
public:
    AppError(const std::string& msg, int code) : std::runtime_error(msg), code_(code) {}
    int code() const noexcept { return code_; }
private:
    int code_;
};
```

- ارمِ بالقيمة والتقط بـ`const&`. لا ترمِ مؤشرات. إذا خرج استثناء من دالة `noexcept` يُستدعى `std::terminate` — علّم الهادمات والنقل بـ`noexcept`.
- `std::exception_ptr` و`current_exception()` و`rethrow_exception()` تنقل الاستثناءات بين الخيوط؛ `std::throw_with_nested` يسلسل الأسباب.
- الاستثناءات للحالات الاستثنائية؛ `optional` تعني "ربما غائب"، و`expected` تعني "فشل متوقع".

| الضمان | الوعد |
|---|---|
| no-throw | لا يمكن أن يفشل |
| strong | عند الرمي تبقى الحالة كما هي (copy-and-swap، `vector::push_back`) |
| basic | لا تسريب، الثوابت محفوظة، قد يتغير الكائن |

```cpp
#include <expected>                              // C++23
std::expected<int, std::string> parse_id(const std::string& s) {
    try { return std::stoi(s); } catch (...) { return std::unexpected("invalid id"); }
}
auto r = parse_id("42");
if (r) std::cout << *r; else std::cerr << r.error();

#include <system_error>
std::error_code ec = std::make_error_code(std::errc::invalid_argument);
if (ec) std::cerr << ec.message() << '\n';
#include <cassert>
assert(ptr != nullptr);                           // disabled by NDEBUG
static_assert(sizeof(int) == 4, "expected 32-bit int");
```

## 18) نموذج الذاكرة

| الجانب | المكدس | الكومة |
|---|---|---|
| التخصيص | تلقائي، تحريك مؤشر | `new`/`malloc`، مُخصص |
| السرعة | سريع جداً | أبطأ، تشظٍّ |
| العمر / الحجم | النطاق / عادةً ~8 ميغابايت | حتى التحرير / ذاكرة متاحة |
| الملكية | المترجم | RAII / المؤشرات الذكية |

```cpp
int  local = 1;                        // stack
int* heap  = new int(2);  delete heap; // heap — prefer make_unique
int* arr = new int[10];  delete[] arr; // new[] pairs with delete[]
alignas(64) int line[16];              // over-aligned variable

void* raw = ::operator new(sizeof(int));
int*  p   = new (raw) int(7);          // placement new: construct in given storage
p->~int();  ::operator delete(raw);    // explicit destructor, then free storage

#include <bit>
#include <span>
auto bits  = std::bit_cast<std::uint64_t>(3.14);     // C++20: type-punning, no UB
auto bytes = std::as_bytes(std::span{&bits, 1});      // C++20: object as std::byte
```

- **السلوك غير المعرّف** (تجاوز الموقّع، الخروج عن الحدود، الاستخدام بعد التحرير، تسابق البيانات، قراءة غير مهيأة، خرق strict aliasing) يمنح المترجم حرية كاملة؛ أدوات الفحص تكشف كثيراً منه.
- `std::pmr::vector<T>` مع `std::pmr::monotonic_buffer_resource` يوفر تخصيصاً من ساحة (C++17) للبيانات قصيرة العمر. `std::byte` هو نوع الذاكرة الخام.

## 19) الإدخال/الإخراج والملفات ونظام الملفات

```cpp
#include <iostream>
#include <iomanip>
#include <fstream>
#include <sstream>
std::ios::sync_with_stdio(false);              // optional speedup; don't mix with printf
std::cout << std::fixed << std::setprecision(2) << 3.14159 << '\n';   // 3.14
std::cout << std::setw(8) << std::setfill('0') << 42 << '\n';         // 00000042
std::cout << std::hex << 255 << std::dec << ' ' << std::boolalpha << true << '\n';

std::string name;  int age;
if (!(std::cin >> name >> age)) return 1;      // token read; check failure
std::getline(std::cin >> std::ws, name);       // whole line, skip leading whitespace

std::ifstream in("data.txt");
if (!in) { std::cerr << "open failed\n"; return 1; }
for (std::string line; std::getline(in, line);) std::cout << line << '\n';

std::ofstream out("out.txt", std::ios::app);   // modes: in, out, app, ate, trunc, binary
out << "line\n";
if (!out) { std::cerr << "write failed\n"; return 1; }

std::vector<int> v{1, 2, 3};                   // binary write
std::ofstream bin("data.bin", std::ios::binary);
bin.write(reinterpret_cast<const char*>(v.data()), static_cast<std::streamsize>(v.size() * sizeof(v[0])));
```

| المعامل | التأثير |
|---|---|
| `'\n'` / `std::endl` | سطر جديد / سطر جديد **مع تفريغ** (بطيء في الحلقات) |
| `std::setw(n)` / `std::setfill(c)` | عرض الحقل (للإخراج التالي فقط) / حرف الملء |
| `std::fixed` / `std::scientific` / `std::setprecision(n)` | تنسيق الأعداد العشرية |
| `std::hex` / `std::dec` / `std::boolalpha` / `std::quoted(s)` | الأساس / `true`/`false` / نص بين علامات |

```cpp
std::istringstream iss("42 3.14 hello");
int i; double d; std::string w;  iss >> i >> d >> w;
std::ostringstream oss;  oss << "id=" << i << " name=" << w;  std::string result = oss.str();
std::stringstream ss("a,b,,c");                // split a CSV line
std::string cell;
while (std::getline(ss, cell, ',')) std::cout << '[' << cell << "]\n";
```

```cpp
#include <filesystem>                          // C++17
namespace fs = std::filesystem;
fs::path p = "out/logs/app.log";
p.filename(); p.stem(); p.extension(); p.parent_path();
if (!fs::exists(p)) fs::create_directories(p.parent_path());
std::cout << fs::file_size(p) << " bytes\n";
fs::rename("a.txt", "b.txt");  fs::remove("b.txt");  fs::remove_all("out/tmp");
fs::copy("a.txt", "c.txt", fs::copy_options::overwrite_existing);
for (const auto& e : fs::directory_iterator(".")) std::cout << e.path() << '\n';
for (const auto& e : fs::recursive_directory_iterator(".")) if (e.is_regular_file()) std::cout << e.path() << '\n';
fs::path tmp = fs::temp_directory_path() / "work.tmp";   // temp file path
fs::permissions(p, fs::perms::owner_read | fs::perms::owner_write);
```

- استخدم نسخ `std::error_code&` (`fs::remove(p, ec)`) لتجنب الاستثناءات. GCC 8 يحتاج `-lstdc++fs`؛ الأدوات الأحدث لا تحتاجه.
- **JSON/CSV:** ليست في المكتبة القياسية. استخدم `nlohmann/json` أو RapidJSON أو simdjson.

## 20) التزامن

```cpp
#include <thread>
#include <mutex>
#include <atomic>
std::mutex m;  int counter = 0;
void work() { std::lock_guard<std::mutex> lock(m); ++counter; }   // scoped lock
int main() {
    std::thread t1(work), t2(work);
    t1.join(); t2.join();                       // thread dtor calls terminate if joinable
    std::atomic<int> safe{0};
    safe.fetch_add(1, std::memory_order_relaxed);
}
```

```cpp
#include <stop_token>                           // C++20: auto-join + cooperative cancellation
void worker(std::stop_token st) { while (!st.stop_requested()) { /* ... */ } }
std::jthread jt(worker);  jt.request_stop();    // joins in its destructor
```

| القفل / المزامنة | الاستخدام |
|---|---|
| `std::mutex` / `recursive_mutex` / `timed_mutex` | أساسي / إعادة دخول / `try_lock_for` |
| `std::shared_mutex` | قفل قارئ-كاتب (C++17) |
| `std::lock_guard` / `unique_lock` | قفل نطاق / قابل للنقل، فتح وإعادة قفل، لازم لـ condition_variable |
| `std::scoped_lock` | يقفل متغيراً أو أكثر دون جمود (C++17) |
| `std::memory_order` | `relaxed` (ذرّية فقط)، `acquire` (العمليات اللاحقة تبقى بعد التحميل)، `release` (السابقة تبقى قبل التخزين)، `acq_rel`، `seq_cst` (الافتراضي، ترتيب كلي) |

```cpp
template <typename T> class BlockingQueue {
public:
    void push(T v) { { std::lock_guard lock(m_); q_.push(std::move(v)); } cv_.notify_one(); }
    T pop() {
        std::unique_lock lock(m_);
        cv_.wait(lock, [this] { return !q_.empty(); });   // predicate handles spurious wakeups
        T v = std::move(q_.front()); q_.pop(); return v;
    }
private:
    std::mutex m_;  std::condition_variable cv_;  std::queue<T> q_;
};
std::once_flag once;  std::call_once(once, [] { /* run exactly once */ });
```

```cpp
#include <future>
auto fut = std::async(std::launch::async, [] { return 42; });
int value = fut.get();                        // waits; rethrows stored exceptions
std::promise<int> prom;  std::future<int> f = prom.get_future();
std::thread t([p = std::move(prom)]() mutable { p.set_value(7); });
std::cout << f.get();  t.join();
std::packaged_task<int(int, int)> task([](int a, int b) { return a + b; });   // wraps a callable
auto tf = task.get_future();  std::thread t2(std::move(task), 2, 3);
std::cout << tf.get();  t2.join();
```

```cpp
// Thread pool: includes <thread> <mutex> <condition_variable> <queue> <vector> <functional>
class ThreadPool {
public:
    explicit ThreadPool(unsigned n = std::thread::hardware_concurrency()) {
        for (unsigned i = 0; i < n; ++i) workers_.emplace_back([this] { worker(); });
    }
    ~ThreadPool() { { std::lock_guard lock(m_); stop_ = true; } cv_.notify_all(); for (auto& w : workers_) w.join(); }
    void submit(std::function<void()> job) { { std::lock_guard lock(m_); jobs_.push(std::move(job)); } cv_.notify_one(); }
private:
    void worker() {
        for (;;) {
            std::function<void()> job;
            { std::unique_lock lock(m_); cv_.wait(lock, [this] { return stop_ || !jobs_.empty(); });
              if (stop_ && jobs_.empty()) return; job = std::move(jobs_.front()); jobs_.pop(); }
            job();
        }
    }
    std::vector<std::thread> workers_;  std::queue<std::function<void()>> jobs_;
    std::mutex m_;  std::condition_variable cv_;  bool stop_ = false;
};
```

- **تسابق البيانات:** خيطان يصلان لنفس الذاكرة، أحدهما يكتب، بلا مزامنة → سلوك غير معرّف. `volatile` **ليست** مزامنة.
- **الجمود (deadlock):** اقفل بترتيب عام ثابت أو استخدم `std::scoped_lock(m1, m2)`. **المشاركة الكاذبة:** اعزل بيانات كل خيط الساخنة بـ`alignas(64)`.
- `std::atomic_ref` (C++20) يجعل كائناً موجوداً ذرّياً.

## 21) الشبكات

لا توجد واجهة مقابس في المكتبة القياسية حتى C++23. استخدم مقابس POSIX أو Winsock أو مكتبة: **Asio**، **libcurl** (HTTP)، **OpenSSL** (TLS).

```cpp
#include <arpa/inet.h>
#include <netdb.h>
#include <netinet/in.h>
#include <sys/socket.h>
#include <unistd.h>
int connect_tcp(const char* host, const char* port) {
    addrinfo hints{};  hints.ai_family = AF_UNSPEC;  hints.ai_socktype = SOCK_STREAM;
    addrinfo* res = nullptr;
    if (getaddrinfo(host, port, &hints, &res) != 0) return -1;
    int fd = -1;
    for (addrinfo* p = res; p; p = p->ai_next) {
        fd = ::socket(p->ai_family, p->ai_socktype, p->ai_protocol);
        if (fd < 0) continue;
        if (::connect(fd, p->ai_addr, p->ai_addrlen) == 0) break;
        ::close(fd);  fd = -1;
    }
    freeaddrinfo(res);
    return fd;                    // -1 on failure; then send/recv/close(fd)
}
```

```cpp
// Server: socket -> setsockopt(SO_REUSEADDR) -> bind -> listen -> accept
sockaddr_in addr{};  addr.sin_family = AF_INET;
addr.sin_addr.s_addr = htonl(INADDR_ANY);  addr.sin_port = htons(8080);
int s = ::socket(AF_INET, SOCK_STREAM, 0);  int yes = 1;
::setsockopt(s, SOL_SOCKET, SO_REUSEADDR, &yes, sizeof yes);
::bind(s, reinterpret_cast<sockaddr*>(&addr), sizeof addr);  ::listen(s, 128);
int client = ::accept(s, nullptr, nullptr);   // blocks until a connection arrives
```

```cpp
// HTTP GET with libcurl (-lcurl)
#include <curl/curl.h>
static size_t write_cb(char* ptr, size_t size, size_t nmemb, void* userdata) {
    static_cast<std::string*>(userdata)->append(ptr, size * nmemb);
    return size * nmemb;
}
std::string http_get(const std::string& url) {
    CURL* curl = curl_easy_init();  std::string body;
    if (!curl) return body;
    curl_easy_setopt(curl, CURLOPT_URL, url.c_str());
    curl_easy_setopt(curl, CURLOPT_WRITEFUNCTION, write_cb);
    curl_easy_setopt(curl, CURLOPT_WRITEDATA, &body);
    curl_easy_setopt(curl, CURLOPT_TIMEOUT, 10L);          // always set a timeout
    curl_easy_setopt(curl, CURLOPT_FOLLOWLOCATION, 1L);
    CURLcode rc = curl_easy_perform(curl);  curl_easy_cleanup(curl);
    return rc == CURLE_OK ? body : std::string{};
}
```

- **المهلات:** اضبطها دائماً (`SO_RCVTIMEO`/`SO_SNDTIMEO`، `CURLOPT_TIMEOUT`)؛ النداء الحاجب بلا مهلة قد يتعلّق للأبد.
- **TLS:** `https://` عبر libcurl يستخدم OpenSSL/GnuTLS؛ لا تعطّل التحقق من الشهادة في الإنتاج.
- **الروابط:** لا محلل قياسي؛ استخدم `curl_url()` أو رمّز بعناية. لا تثق برابط مُركّب يدوياً.

## 22) الوقت والرياضيات والعشوائية والتنسيق

```cpp
#include <chrono>
#include <iomanip>
using namespace std::chrono_literals;
auto t0 = std::chrono::steady_clock::now();       // monotonic: use for durations
std::this_thread::sleep_for(150ms);
auto dt = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::steady_clock::now() - t0);
std::cout << dt.count() << " ms\n";
auto now = std::chrono::system_clock::now();      // wall clock
std::time_t tt = std::chrono::system_clock::to_time_t(now);
std::cout << std::put_time(std::localtime(&tt), "%Y-%m-%d %H:%M:%S") << '\n';
// C++20 calendar: year_month_day ymd{floor<days>(system_clock::now())};
//   int(ymd.year()), unsigned(ymd.month()), unsigned(ymd.day())   (GCC 13+, Clang 17+)
```

```cpp
#include <cmath>
std::sqrt(2.0);  std::pow(2.0, 10);  std::abs(-3);  std::hypot(3.0, 4.0);
std::floor(2.7);  std::ceil(2.1);  std::round(2.5);  std::numeric_limits<double>::infinity();

#include <random>
std::random_device rd;  std::mt19937 gen(rd());   // NOT cryptographic: use OpenSSL RAND_bytes
std::uniform_int_distribution<int> die(1, 6);
int roll = die(gen);  std::shuffle(deck.begin(), deck.end(), gen);
```

```cpp
#include <regex>
std::regex re(R"((\d{4})-(\d{2})-(\d{2}))");
std::smatch m;  std::string date = "2026-12-14";
if (std::regex_search(date, m, re)) std::cout << m[1] << '/' << m[2] << '/' << m[3];
std::string out = std::regex_replace(date, re, "$3.$2.$1");   // 14.12.2026
bool full = std::regex_match(std::string("abc123"), std::regex(R"([a-z]+\d+)"));

#include <format>
std::string line = std::format("{} + {} = {}", 1, 2, 3);   // C++20; {:08.3f}, {:>8}, {:#x}
#include <print>                                             // C++23
std::print("hello {}\n", 42);
```

- **UUID:** لا يوجد نوع قياسي — استخدم Boost.UUID أو ابنِ UUID v4 من بايتات `std::random_device` (مع ضبط بتات الإصدار والنسخة).
- **التجزئة:** `std::hash<T>` لجداول التجزئة فقط؛ استخدم OpenSSL `EVP_Digest*` أو libsodium لـ SHA-256/BLAKE2. **Hex/Base64:** لا واجهة قياسية (حلقة nibble / `EVP_EncodeBlock`).
- **البيئة/المعاملات/الخروج:** `std::getenv("HOME")` (`nullptr` إن لم توجد)، `argc`/`argv`، `return` أو `std::exit(code)`، `EXIT_SUCCESS`/`EXIT_FAILURE`. معالجات `std::atexit` لا تعمل عند `std::abort`.

## 23) جولة في المكتبة القياسية

| الهيدر | ما يقدمه |
|---|---|
| `<iostream>` `<fstream>` `<sstream>` | إدخال/إخراج الطرفية والملفات والنصوص |
| `<iomanip>` | `setw`، `setprecision`، `put_time`، `quoted` |
| `<string>` `<string_view>` | نص مالك / عرض غير مالك (C++17) |
| `<vector>` `<array>` `<deque>` `<list>` `<span>` | حاويات متتالية وعروض |
| `<map>` `<set>` `<unordered_map>` `<unordered_set>` | حاويات ترابطية مرتبة ومجزأة |
| `<queue>` `<stack>` | محوّلات `queue` و`priority_queue` و`stack` |
| `<algorithm>` `<numeric>` `<ranges>` | الخوارزميات / التخفيضات / العروض (C++20) |
| `<iterator>` `<functional>` | سمات المكرر و`back_inserter` / `function` و`hash` و`greater` |
| `<memory>` | `unique_ptr`، `shared_ptr`، `weak_ptr`، `make_*`، المخصصات |
| `<optional>` `<variant>` `<any>` `<tuple>` `<utility>` | أنواع اختيارية/مجموعية، أزواج، `move`/`forward` |
| `<expected>` / `<stdexcept>` `<system_error>` | `expected<T,E>` (C++23) / الاستثناءات و`error_code` |
| `<type_traits>` `<concepts>` | استعلامات وقت الترجمة / المفاهيم القياسية |
| `<thread>` `<mutex>` `<atomic>` `<future>` `<semaphore>` `<latch>` `<barrier>` | التزامن |
| `<chrono>` `<filesystem>` | الساعات/التقويم (C++20) / المسارات والملفات (C++17) |
| `<cmath>` `<random>` `<regex>` `<format>` `<print>` | الرياضيات، العشوائية، Regex، التنسيق |
| `<limits>` `<cstdint>` `<bit>` `<numbers>` | حدود الأنواع، أعداد ثابتة العرض، عمليات بتية، ثوابت (C++20) |
| `<source_location>` `<coroutine>` `<generator>` | موقع الاستدعاء (C++20) / coroutines (C++20) / `generator` (C++23) |

## 24) الاختبار

```cpp
// GoogleTest: link -lgtest -lgtest_main -pthread
#include <gtest/gtest.h>
TEST(MathTest, AddWorks) {
    EXPECT_EQ(2 + 2, 4);              // EXPECT continues, ASSERT aborts
    std::vector<int> v{1, 2, 3};
    ASSERT_FALSE(v.empty());
    EXPECT_EQ(v.size(), 3u);
}
class PosTest : public ::testing::TestWithParam<int> {};
TEST_P(PosTest, IsPositive) { EXPECT_GT(GetParam(), 0); }   // table-driven
INSTANTIATE_TEST_SUITE_P(Values, PosTest, ::testing::Values(1, 2, 3));
```

```cpp
#include <catch2/catch_test_macros.hpp>          // Catch2 v3: CHECK continues, REQUIRE aborts
TEST_CASE("vector grows", "[vector]") { std::vector<int> v; REQUIRE(v.empty()); v.push_back(1); CHECK(v.size() == 1); }
```

```cmake
enable_testing()
add_executable(tests tests/test_core.cpp)
target_link_libraries(tests PRIVATE core GTest::gtest_main)
include(GoogleTest)
gtest_discover_tests(tests)
```

```bash
ctest --test-dir build --output-on-failure
./build/tests --gtest_filter='MathTest.*'
g++ -std=c++20 --coverage -O0 -g src/*.cpp tests/*.cpp -lgtest -lgtest_main -pthread -o tests
./tests && gcov -r tests-test_core.gcda      # coverage
```

- **المقاييس:** Google Benchmark (`BENCHMARK`)، أو حلقة `steady_clock` مع مصرف `DoNotOptimize`/`volatile`.
- **المحاكاة (mocking):** لا إطار مدمج — واجهات مجردة + بدائل وهمية، أو GoogleMock وFakeIt وTrompeloeil. شغّل CI تحت ASan/UBSan مع مهمة TSan منفصلة.

## 25) أنظمة البناء والاعتماديات

| العَلَم | الغرض |
|---|---|
| `-std=c++20` / `-std=c++23` | معيار اللغة |
| `-Wall -Wextra -Wpedantic` | التحذيرات القياسية |
| `-Wshadow -Wconversion -Wsign-conversion -Wnon-virtual-dtor` | فحوصات أشد |
| `-Werror` | التحذيرات كأخطاء (في CI) |
| `-O0` / `-O2` / `-O3` / `-Os` / `-g` | مستوى التحسين / معلومات التصحيح |
| `-DNDEBUG` / `-pthread` | تعطيل `assert` / الخيوط (ترجمة وربط) |
| `-fPIC -shared` / `-flto` / `-march=native` | مكتبة مشتركة / تحسين وقت الربط / ضبط للمعالج المحلي |
| `-fno-omit-frame-pointer` / `-fsanitize=address,undefined` | آثار أفضل / أدوات فحص |
| `-I dir` / `-L dir` / `-lname` | مسار التضمين / مسار المكتبات / ربط مكتبة |

```cmake
cmake_minimum_required(VERSION 3.20)
project(app LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)         # compile_commands.json for clangd
add_library(core STATIC src/core.cpp)         # or SHARED / INTERFACE
target_include_directories(core PUBLIC include)
target_compile_features(core PUBLIC cxx_std_20)
target_compile_options(core PRIVATE -Wall -Wextra -Wpedantic)
add_executable(app src/main.cpp)
target_link_libraries(app PRIVATE core)

include(FetchContent)                         # pull GoogleTest at configure time
FetchContent_Declare(googletest GIT_REPOSITORY https://github.com/google/googletest.git GIT_TAG v1.14.0)
FetchContent_MakeAvailable(googletest)
enable_testing()
add_executable(tests tests/test_core.cpp)
target_link_libraries(tests PRIVATE core GTest::gtest_main)
include(GoogleTest)
gtest_discover_tests(tests)
install(TARGETS app RUNTIME DESTINATION bin)
```

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build --parallel && ctest --test-dir build --output-on-failure
cmake --install build --prefix /usr/local

conan profile detect --force                  # Conan 2; conanfile.txt: [requires] fmt/10.2.1, [generators] CMakeDeps, CMakeToolchain
conan install . --output-folder=build --build=missing
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE=build/conan_toolchain.cmake

vcpkg install fmt                             # vcpkg; manifest vcpkg.json: {"dependencies": ["fmt"]}
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE="$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake"
```

```bash
g++ -std=c++20 -c -fPIC foo.cpp -o foo.o
ar rcs libfoo.a foo.o                    # static archive
g++ -shared -o libfoo.so foo.o           # shared object
g++ main.cpp -L. -lfoo -Wl,-rpath,'$ORIGIN' -o app
nm -C libfoo.a | grep foo                # symbols, demangled
ldd ./app                                # shared dependencies
```

- **ABI:** غير معياري. خلط المترجمات أو المكتبات القياسية (libstdc++ مقابل libc++) أو إصدارات المكتبات أو قيم `_GLIBCXX_USE_CXX11_ABI` قد يفشل في الربط أو ينهار.
- الحد المستقر: واجهة `extern "C"` أو واجهة افتراضية خالصة + دالة مصنع؛ أخفِ التفاصيل (PIMPL، `-fvisibility=hidden`).

## 26) التصحيح وأدوات الفحص والأداء

| أمر gdb | الإجراء |
|---|---|
| `run [args]` / `break file.cpp:42` / `break func if x > 10` | التشغيل / نقاط التوقف |
| `bt` / `frame 2` | التتبّع العكسي / اختيار الإطار |
| `next` / `step` / `finish` | خطوة فوق / داخل / خارج |
| `print x` / `info locals` / `x/8xb ptr` | فحص القيم / الذاكرة |
| `watch counter` / `thread apply all bt` | توقف عند تغيّر متغير / كل الخيوط |

```bash
g++ -std=c++20 -g -O0 main.cpp -o app && gdb ./app
ulimit -c unlimited && gdb ./app core       # inspect a crash dump

# Sanitizers (separate builds; ASan and TSan are mutually exclusive)
g++ -std=c++20 -g -O1 -fsanitize=address,undefined -fno-omit-frame-pointer main.cpp -o app_asan
g++ -std=c++20 -g -O1 -fsanitize=thread main.cpp -o app_tsan
ASAN_OPTIONS=detect_leaks=1:abort_on_error=1 ./app_asan
UBSAN_OPTIONS=print_stacktrace=1 ./app_asan

valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes ./app
clang-tidy src/*.cpp -p build --checks='-*,bugprone-*,modernize-*,performance-*,readability-*' --fix
clang-format -i src/*.cpp include/*.hpp          # --dry-run --Werror in CI
cppcheck --enable=warning,performance,portability --std=c++20 src/
perf record -g ./app && perf report
perf stat ./app
```

- **التسجيل:** لا مكتبة قياسية — غلّف `std::print`/`std::cerr` أو استخدم spdlog/fmt مع `std::source_location` لاسم الملف والسطر.
- `std::stacktrace` (C++23) يلتقط تتبعات رمزية؛ `-D_GLIBCXX_ASSERTIONS` يضيف فحوصات حدود رخيصة للحاويات.

## 27) الأداء

- قِس أولاً: `perf` أو Google Benchmark أو حلقة `steady_clock`.
- **المحلية تتغلب على التعقيد:** `vector` + `sort` عادةً أفضل من `list` حتى في العمليات الوسطية.
- التخصيص: `reserve()` و`emplace_back` وإعادة استخدام المخازن وساحات `std::pmr` للكائنات الصغيرة قصيرة العمر.
- النسخ: `const T&` (أو `string_view`/`span`) للمعاملات للقراءة فقط؛ أعد بالقيمة واعتمد على الحذف/النقل.
- الإدخال/الإخراج: `'\n'` بدل `std::endl`؛ `sync_with_stdio(false)` للإخراج الكثيف.
- الأعلام: `-O2`/`-O3`، `-march=native` (للبناء المحلي فقط)، `-flto`، PGO (`-fprofile-generate` ثم `-fprofile-use`).
- `[[likely]]`/`[[unlikely]]` (C++20) بعد القياس فقط؛ اعزل بيانات كل خيط (`alignas(64)`) ضد المشاركة الكاذبة.
- أدوات بلا نسخ: `std::span` و`std::string_view` و`std::move` و`std::exchange` و`std::bit_cast`.

## 28) الأمان

- **سلامة الذاكرة:** فضّل `vector` و`array` و`span`؛ استخدم `at()` عندما تكون الحدود غير موثوقة؛ تجنّب حساب المؤشرات و`new[]` الخام.
- **تجاوز الأعداد:** تجاوز الموقّع سلوك غير معرّف — تحقق من الأحجام قبل الحساب؛ استخدم `__builtin_add_overflow` أو أنواعاً أوسع.
- **نصوص التنسيق:** `std::format` وتدفقات iostream آمنة نوعياً؛ لا تمرر إدخال المستخدم كنص تنسيق لـ`printf`.
- **التحويلات:** لا تستخدم `reinterpret_cast`/`const_cast` على بيانات غير موثوقة لتجاوز الأنواع؛ `const_cast` على كائن ثابت فعلياً سلوك غير معرّف.
- **حقن الأوامر:** لا `std::system()` بإدخال المستخدم؛ استخدم `fork`/`exec` مع متجه معاملات.
- **اختراق المسارات:** تحقق وطبّع (`fs::weakly_canonical`) قبل فتح مسارات يوفرها المستخدم.
- **الأسرار:** `std::fill`/`memset` قد يُحذفان بالتحسين؛ استخدم `explicit_bzero` أو `OPENSSL_cleanse`. لا تكتب تشفيرك بنفسك.
- **فك التسلسل:** تحقق من الأطوال والمخطط؛ لا تنسخ بايتات غير موثوقة إلى بنى بـ`memcpy`.
- **التقوية:** `-fstack-protector-strong`، `-D_FORTIFY_SOURCE=2 -O2`، `-fPIE -pie`، `-Wl,-z,relro,-z,now`.
- **الاعتماديات:** ثبّت الإصدارات، التزم بملفات القفل، وافحص بـ`osv-scanner`/Dependabot.

## 29) التفاعل مع C

```cpp
// C-compatible header, usable from C and C++
#ifndef MATHLIB_H
#define MATHLIB_H
#ifdef __cplusplus
extern "C" {
#endif
int ml_add(int a, int b);
typedef void (*ml_cb)(int value, void* user);
#ifdef __cplusplus
}
#endif
#endif
// mathlib.cpp:  #include "mathlib.h"  extern "C" int ml_add(int a, int b) { return a + b; }
```

```cpp
#include <cstdlib>
void* raw = std::malloc(sizeof(int));
if (!raw) return;
int* p = static_cast<int*>(raw);              // void* -> T*: static_cast is enough
*p = 42;  std::free(raw);
auto addr = reinterpret_cast<std::uintptr_t>(p);   // pointer -> integer
auto back = reinterpret_cast<int*>(addr);          // integer -> pointer
auto del = [](std::FILE* f) { if (f) std::fclose(f); };
std::unique_ptr<std::FILE, decltype(del)> fp(std::fopen("a.txt", "r"), del);   // RAII for C handles
```

- `extern "C"` يعطّل تشويه الأسماء؛ ولا يغيّر اصطلاحات النداء.
- **التخطيط:** تخطيط البنى خاص بـABI. استخدم أنواعاً ثابتة العرض و`static_assert(sizeof(S) == N)` عند الحد؛ تجنّب bitfields و`bool` في البنى المشتركة.
- **الاستدعاءات العكسية:** مؤشر دالة C مع `void* user_data`؛ يجب ألا يتسرب استثناء إلى C.
- `void*` يتحول ضمنياً إلى `T*` في C لكن **ليس** في C++؛ C++ تتطلب `static_cast`.

## 30) الأساليب والأسلوب البرمجي

- **RAII في كل مكان:** لا `new`/`delete` عارية، ولا مؤشرات خام مالكة، ولا `fopen` يدوي بلا غلاف. **قاعدة 0** افتراضياً؛ وقاعدة 5 فقط في الأنواع التي تدير موارد.
- **صحة `const`:** دوال الأعضاء `const` للمراقبين، و`const T&` للمعاملات للقراءة فقط. **`auto`** للأنواع الطويلة والمكررات؛ أنواع صريحة عند حدود الواجهة.
- **الأسماء:** الأنواع `PascalCase`، الدوال/المتغيرات `snake_case` أو `camelCase`، الأعضاء `member_`/`m_`، الثوابت `kName`، الماكروهات `UPPER_CASE` فقط. كن متسقاً.
- **الهيدرات:** `#pragma once`، ضمّن ما تستخدمه، قدّم الإعلانات المسبقة، ولا `using namespace` في الهيدرات.
- `override` على كل تجاوز، `final` على الأصناف الطرفية، `nullptr` لا `NULL`، `enum class` في الواجهات، `static_cast` لا تحويلات C، أقواس على كل جسم تحكم، `[[nodiscard]]` على الدوال ذات النتائج المهمة.
- اتبع **C++ Core Guidelines** في القواعد الخلافية.

## 31) الأخطاء الشائعة والجدول الزمني

| الخطأ | المثال | الإصلاح |
|---|---|---|
| مرجع معلّق | `const std::string& s = f();` (f تعيد مرجعاً لمحلي) | أعد بالقيمة أو أبقِ المالك حياً |
| عرض معلّق | `std::string_view sv = std::string("tmp");` | اربط العرض بنص حي |
| إبطال المكرر | `for (auto it = v.begin(); it != v.end(); ++it) v.push_back(1);` | حلقة فهرس أو أدرج بعد المرور |
| إبطال المرجع | `int& r = v[0]; v.push_back(2); r = 3;` | أعد الوصول إلى `v[0]` بعد التعديل |
| عضو غير مهيأ | `struct S { int x; }; S s;` | `int x{};` |
| موقّع/غير موقّع | `for (int i = 0; i < v.size(); ++i)` | `std::size_t` أو `std::ssize(v)` |
| نقص تحت الصفر | `v[v.size() - 1]` على متجه فارغ | تحقق `!v.empty()` |
| نسخ في range-for | `for (auto x : big_vector)` | `for (const auto& x : big_vector)` |
| تقطيع الكائن | `void draw(Shape s); draw(circle);` | `void draw(const Shape& s)` |
| هادم افتراضي ناقص | `Base* p = new Derived; delete p;` | `virtual ~Base() = default;` |
| عدم تطابق `new[]`/`delete` | `int* p = new int[5]; delete p;` | `delete[]` أو `std::vector` |
| استخدام المنقول | `auto b = std::move(a); use(a);` | أعد تهيئة `a` |
| نقل الثابت | `std::move(const_obj)` ينسخ بصمت | لا تجعل ما تنقله `const` |
| `return std::move(local)` | يعطّل NRVO | `return local;` |
| دورة `shared_ptr` | `a->b = b; b->a = a;` | أحد الطرفين `weak_ptr` |
| الالتقاط بالقيمة | `catch (std::exception e)` يقطع الكائن | `catch (const std::exception& e)` |
| proxy الـ`vector<bool>` | `auto& b = vb[0];` لا تُترجم | `std::deque<bool>` أو `vector<char>` |
| تجاوز الموقّع | `int x = INT_MAX; x + 1;` | تحقق أولاً أو استخدم غير موقّع/أوسع |

| الإصدار | أبرز الإضافات |
|---|---|
| C++98/03 | STL، `string`، الاستثناءات، RTTI، القوالب |
| C++11 | `auto`، range-for، اللامبدا، دلالات النقل، `nullptr`، `enum class`، المؤشرات الذكية، الخيوط، `constexpr` |
| C++14 | لامبدا عامة، `make_unique`، قوالب المتغيرات، القيم الثنائية وفواصل الأرقام |
| C++17 | structured bindings، `if constexpr`، fold، `optional/variant/any`، `string_view`، `filesystem`، المتغيرات inline، `[[nodiscard]]`، CTAD |
| C++20 | concepts، ranges، modules، coroutines، `span`، `format`، `<=>`، `consteval`/`constinit`، `jthread`، `bit_cast`، `source_location`، `erase_if` |
| C++23 | `expected`، `print`/`println`، `flat_map`/`flat_set`، `mdspan`، `stacktrace`، `ranges::to`، `to_underlying`، `byteswap`، `generator`، `if consteval` |
| C++26 | reflection، `std::execution`، contracts، `std::simd`، `std::linalg`، `inplace_vector`، `hive` — تحقق من دعم المترجم |

## 32) ملحق الأوامر

```bash
# Compile / warnings / hardening
g++ -std=c++20 -O2 -Wall -Wextra -Wpedantic main.cpp -o main && ./main
clang++ -std=c++23 -O2 main.cpp -o main
g++ -std=c++20 -Wall -Wextra -Wshadow -Wconversion -Werror main.cpp
g++ -std=c++20 -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -fPIE -pie main.cpp -o app
g++ -std=c++20 -E main.cpp | less      # -S: assembly, -c: object file, -M: dependencies
```

```bash
# Libraries / build / packages
g++ -std=c++20 -c -fPIC foo.cpp -o foo.o && ar rcs libfoo.a foo.o
g++ -shared -fPIC foo.cpp -o libfoo.so && g++ main.cpp -L. -lfoo -o app
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build --parallel
ctest --test-dir build --output-on-failure && cmake --install build --prefix /usr/local
conan install . --output-folder=build --build=missing    # Conan 2
vcpkg install fmt                                        # vcpkg
```

```bash
# Debug / sanitize / profile / lint
g++ -std=c++20 -g -O0 main.cpp -o app && gdb ./app
g++ -std=c++20 -g -O1 -fsanitize=address,undefined -fno-omit-frame-pointer main.cpp -o app_asan
g++ -std=c++20 -g -O1 -fsanitize=thread main.cpp -o app_tsan
valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes ./app
clang-tidy src/*.cpp -p build --checks='-*,bugprone-*,modernize-*,performance-*' --fix
clang-format -i src/*.cpp include/*.hpp
perf record -g ./app && perf report
```

## 33) مصادر رسمية

- معيار ISO C++: <https://isocpp.org/std/the-standard> · المسودة: <https://eel.is/c++draft/>
- cppreference: <https://en.cppreference.com/w/cpp> · إرشادات النواة: <https://isocpp.github.io/CppCoreGuidelines/>
- GCC: <https://gcc.gnu.org/onlinedocs/> · Clang: <https://clang.llvm.org/docs/>
- CMake: <https://cmake.org/cmake/help/latest/> · Conan: <https://docs.conan.io/2/> · vcpkg: <https://learn.microsoft.com/vcpkg/>
- GoogleTest: <https://google.github.io/googletest/> · Google Benchmark: <https://google.github.io/benchmark/>

