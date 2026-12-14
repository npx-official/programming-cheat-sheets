# C++ — Cheat Sheet

> Modern C++ reference: C++20 core, C++23 additions marked. Value semantics, RAII, templates, STL.

## 1) Overview

- Multi-paradigm: procedural, OOP, generic, functional-style; compiled ahead of time to native code, zero-cost abstractions.
- Static, nominal typing; templates are compile-time duck typing.
- No GC: stack objects, RAII, smart pointers. Undefined behavior is not checked at runtime.
- Uses: systems, games, embedded, HPC, browsers, databases, trading, audio, ML runtimes.

| Standard | Year | Headline features |
|---|---|---|
| C++98/03 | 1998/2003 | STL, templates, exceptions, RTTI |
| C++11 | 2011 | move semantics, `auto`, lambdas, `nullptr`, smart pointers, threads |
| C++14 | 2014 | generic lambdas, `make_unique`, variable templates |
| C++17 | 2017 | structured bindings, `if constexpr`, folds, `optional/variant/any`, `string_view`, `filesystem` |
| C++20 | 2020 | concepts, ranges, modules, coroutines, `span`, `format`, `<=>`, `jthread` |
| C++23 | 2023 | `expected`, `print`, `flat_map`, `mdspan`, `stacktrace`, `ranges::to` |
| C++26 | 2026 | reflection, `std::execution`, contracts, `std::simd`, `inplace_vector` |

## 2) Install & Toolchain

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

- **REPL:** none in the standard toolchain; use `cling` (Clang interpreter) or a scratch `main.cpp`.
- **Packages:** vcpkg, Conan 2, system packages (`libfmt-dev`). **Build:** CMake (§25). **Lint/format:** §26.

## 3) Program Structure & Entry Point

```cpp
#include <iostream>

int main(int argc, char** argv) {          // exactly one entry point per program
    if (argc > 1) std::cout << argv[1] << '\n';
    std::cout << "hello\n";
    return 0;                              // 0 = success; implicit if omitted
}
```

- Comments: `// line`, `/* block */` (not nestable). `#if 0 ... #endif` disables a block.
- Identifiers: letters, digits, `_`; no leading digit; case-sensitive. `__x` and `_X` are reserved.
- `std::exit(code)` skips local destructors; `return` from `main` does not.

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

- **Translation units:** each `.cpp` compiles alone; headers are textually included. ODR: one definition per entity.
- Header guard (or `#pragma once`): `#ifndef PROJECT_FOO_HPP` / `#define PROJECT_FOO_HPP` … `#endif`.

## 4) Types & Literals

| Type | Typical size | Notes |
|---|---|---|
| `bool` | 1 | `true` / `false` |
| `char` | 1 | at least 8 bits; signedness is implementation-defined |
| `short` / `int` / `long` / `long long` | 2 / 4 / 4–8 / 8 | at least 16 / 16 / 32 / 64 bits |
| `float` / `double` / `long double` | 4 / 8 / 8–16 | IEEE-754 binary32/64; x86-64 long double is 80-bit in 16 bytes |
| `std::size_t` / `std::ptrdiff_t` | 8 | unsigned `sizeof` result / signed pointer difference |
| `std::int32_t`, `std::uint64_t`, … | exact | `<cstdint>`; only if the exact width exists |
| `char8_t` / `char16_t` / `char32_t` | 1/2/4 | UTF-8/16/32 code units (C++20 / C++11) |
| `std::byte` | 1 | raw memory, bitwise ops only (C++17) |
| `void` | — | no value; `void*` is an untyped pointer |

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

- `static_cast`: numerics, up/down casts, `void*` → `T*`. `dynamic_cast`: safe down/cross cast (RTTI). `const_cast`: add/remove `const`. `reinterpret_cast`: pointer ↔ integer, unrelated pointer types.

```cpp
auto x = 10;                 // int
auto& r = x;                 // int&
const auto& cr = x;          // const int&
decltype(x) y = 5;           // int
decltype((x)) z = x;         // int& (parenthesized expression)
auto [id, name] = pair;      // structured binding (C++17)
std::vector v{1, 2, 3};      // CTAD: std::vector<int> (C++17)
```

- `auto` drops `const` and references unless you write `auto&` / `const auto&`.

## 5) Variables, Constants, Scope, Lifetime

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

| Storage | Lifetime | Visibility |
|---|---|---|
| local automatic | end of block | block |
| `static` local | program end, initialized once | block |
| `static` global / anonymous namespace | program | translation unit |
| `thread_local` | per thread | as declared |
| `new` / `make_unique` | until delete / owner dies | via pointer |
| temporary | end of full expression | expression |

- Shadowing: an inner declaration hides an outer one (`-Wshadow`). Names in an anonymous namespace have internal linkage.
- `[[maybe_unused]]` silences unused warnings; `[[nodiscard]]` warns when a return value is dropped.

## 6) Operators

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

| Level (high → low) | Operators |
|---|---|
| 1 | `::` |
| 2 | `a++` `a--` `f()` `a[]` `.` `->` |
| 3 | `++a` `--a` `!` `~` unary `+ -` `*` `&` `sizeof` `new` `delete` casts |
| 4 | `.*` `->*` |
| 5 | `*` `/` `%` |
| 6 | `+` `-` |
| 7 | `<<` `>>` |
| 8 | `<=>` then `<` `<=` `>` `>=` then `==` `!=` |
| 9 | `&` then `^` then `\|` then `&&` then `\|\|` |
| 10 | `?:` `throw` `=` `+=` … `,` |

- Gotchas: `*p++` is `*(p++)`; `a & b == c` is `a & (b == c)`; `x << 2 + 1` is `x << 3`.
- Signed overflow is **UB**; unsigned wraps modulo 2^N. Don't overload `&&`, `||`, `,` — short-circuiting is lost.

## 7) Strings & Text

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

- **Encoding:** `std::string` is a byte container. UTF-8 works as bytes; `std::u8string` (C++20) is explicit UTF-8. No grapheme/case folding — use ICU.
- **Raw strings:** `R"(C:\path\no\escapes)"`, `R"delim(...)delim"`.

```cpp
#include <format>                              // C++20
std::string line = std::format("{} + {} = {}", 1, 2, 3);
std::format("{:08.3f}", 3.14159);              // "0003.142"
std::format("{:>8}", "hi");                    // "      hi"
#include <print>                               // C++23
std::print("hello {}\n", 42);
```

- Regex lives in `<regex>` (§22); it is correct but slow — prefer manual parsing on hot paths.

## 8) Collections & Data Structures

| Container | Header | Access | Insert / erase | Notes |
|---|---|---|---|---|
| `std::vector<T>` | `<vector>` | O(1) index | O(1) amortized at end, O(n) middle | contiguous, default choice |
| `std::array<T,N>` | `<array>` | O(1) | fixed size | no heap, knows its size |
| `std::deque<T>` | `<deque>` | O(1) index | O(1) both ends | chunked storage |
| `std::list<T>` | `<list>` | O(n) walk | O(1) at iterator | node per element, poor locality |
| `std::forward_list<T>` | `<forward_list>` | O(n) | O(1) after position | singly linked |
| `std::map<K,V>` / `std::set<T>` | `<map>` `<set>` | O(log n) | O(log n) | sorted, red-black tree |
| `std::multimap` / `multiset` | same | O(log n) | O(log n) | duplicate keys |
| `std::unordered_map` / `unordered_set` | `<unordered_map>` | O(1) avg, O(n) worst | O(1) avg | hash table, unstable order |
| `std::stack` / `queue` | `<stack>` `<queue>` | top/front O(1) | O(1) | adaptors over `deque` |
| `std::priority_queue<T>` | `<queue>` | top O(1) | push/pop O(log n) | binary heap |
| `std::flat_map` / `flat_set` | `<flat_map>` | O(log n) | O(n) | C++23, sorted vector, cache-friendly |
| `std::span<T>` | `<span>` | O(1) | — | non-owning contiguous view (C++20) |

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

- Prefer `vector` unless measured otherwise; `list` is rarely faster even for middle inserts.
- `vector<bool>` is a bitset: `operator[]` returns a proxy, not `bool&`. Use `vector<char>` when you need references.
- `map::operator[]` default-constructs; use `find`/`at`/`contains` for lookup only.

## 9) Control Flow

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

- `break` exits the innermost loop/switch; `continue` skips to the next iteration.
- No labeled `break`: use a flag, a helper function, or `goto` to one cleanup label.
- `switch` works on integers and enums, not strings; `-Wswitch` warns on missing enumerators.
- Range-for over a temporary is safe; mutating the container inside the loop is not.
- Coroutines (C++20): `co_await`, `co_yield`, `co_return`; `std::generator` (C++23) is the standard generator.

## 10) Functions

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

- `[this]` captures the current object; `[*this]` copies it (C++17). A lambda capturing by reference must not outlive its referents.
- Prefer lambdas over `std::bind`; `std::function` adds type erasure and possible allocation.
- Mark functions `noexcept` when they cannot throw — required for safe moves in containers.

## 11) Namespaces, Modules & Project Layout

```cpp
namespace app { namespace detail { int helper(); } int api(); }
namespace app::net { void connect(); }     // C++17 nested namespace
namespace { int file_private = 0; }        // anonymous: internal linkage
using app::api;                            // using-declaration
namespace fs = std::filesystem;            // namespace alias
using enum State;                          // C++20: bring enumerators into scope
```

- **ADL:** lookup finds functions in the namespace of their arguments — why `operator<<` works unqualified.
- Never `using namespace std;` in a header. `inline namespace v1` versions an API while keeping the `app::api` spelling.

```cpp
// math.cppm — modules (C++20)
export module math;
export int add(int a, int b) { return a + b; }
// main.cpp:  import math;  int main() { return add(1, 2); }
```

```text
g++ -std=c++20 -fmodules-ts -c math.cppm -o math.o && g++ -std=c++20 -fmodules-ts main.cpp math.o -o app
```

- Module support is still uneven; headers remain the portable default.

```text
project/  CMakeLists.txt  include/app/foo.hpp  src/foo.cpp  src/main.cpp  tests/test_foo.cpp
```

- Public headers under `include/`, private ones next to their `.cpp`; include what you use.

## 12) Classes & OOP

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

- Members initialize in **declaration order**, not initializer-list order (`-Wreorder`). Use `explicit` on single-argument constructors.

### Rule of 0 / 3 / 5

- **Rule of 0:** hold resources in self-managing members (`string`, `vector`, `unique_ptr`) — write none of the five.
- **Rule of 3:** destructor, copy ctor, copy assign travel together. **Rule of 5:** add `noexcept` move ctor + move assign.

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

- **RAII:** acquire in the constructor, release in the destructor. Destructors run on scope exit **and** during stack unwinding, so cleanup is automatic (as in `Buffer`).

### Operator Overloading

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

| Operator | Typical signature | Notes |
|---|---|---|
| `+ - * / %` | `T operator+(const T&, const T&)` | free function, both sides convert |
| `+= -= *= /=` | `T& operator+=(const T&)` | member, returns `*this` |
| `==` / `<=>` | `bool operator==(const T&) const` | `= default` generates `!=`; `<=>` generates all |
| `[]` `()` `->` | `T& operator[](std::size_t)` | `()` makes a functor; add `const` overloads |
| `<<` `>>` | `std::ostream& operator<<(std::ostream&, const T&)` | stream I/O, free function |
| `++` `--` | prefix `T&`, postfix `T(int)` | postfix returns the old value; `operator bool` should be `explicit` |

- Don't overload `&&`, `||`, `,`, or unary `&`. Symmetric binary operators belong in the class's namespace as free functions.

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

### Inheritance, Virtual Dispatch & RTTI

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

- `override` turns signature mismatches into errors; `final` stops overriding/inheritance.
- **Virtual destructor:** deleting a derived object through a base pointer without one is UB.
- **Object slicing:** passing or storing a `Derived` by value as `Base` copies only the base part — pass by reference/pointer.
- **Multiple inheritance:** allowed; ambiguous names need `Base::member`. `virtual public Base` fixes the diamond. Prefer composition.
- `-fno-rtti` disables `dynamic_cast`/`typeid`; `typeid(*p).name()` is mangled and non-portable.

## 13) Move Semantics

| Category | Meaning | Examples |
|---|---|---|
| lvalue | named object with an address | `x`, `*p`, `v[0]` |
| xvalue | expiring object, still identifiable | `std::move(x)` |
| prvalue | temporary, no identity | `42`, by-value return |
| rvalue | xvalue or prvalue | — |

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

- `std::move` is only a cast to `T&&` — it moves nothing itself. `std::move(const_obj)` silently copies. Reset a moved-from object before reuse.
- **Forwarding reference:** `T&&` where `T` is a deduced template parameter. Use `std::forward<T>` to preserve the value category; `std::move` for known rvalues.
- **Copy elision:** C++17 guarantees no copy/move from a prvalue (`return Widget{};`). NRVO (`return local;`) is optional but universal. `return std::move(local);` disables NRVO — a pessimization.
- Move constructors must be `noexcept`; `std::vector` reallocation otherwise falls back to copying.

## 14) Templates, Concepts & Metaprogramming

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

- Folds: `(pack + ...)` and `(... + pack)` expand to `a+b+c`; `(init + ... + pack)` to `init+a+b+c`; `(f(xs), ...)` to `f(a), f(b), f(c)`.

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

| Concept | Meaning |
|---|---|
| `std::same_as<A,B>` / `std::convertible_to<From,To>` | identical / implicit conversion |
| `std::integral<T>` / `std::floating_point<T>` | arithmetic category |
| `std::copyable<T>` / `std::movable<T>` | value semantics |
| `std::ranges::range<T>` / `std::invocable<F, Args...>` | has begin/end / callable |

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

- Prefer concepts for constraints; CRTP is for mixins and static interfaces with no vtable.

## 15) STL Algorithms, Iterators & Ranges

| Iterator category | Capabilities | Examples |
|---|---|---|
| input / output | single pass, read or write | `istream_iterator`, `back_inserter` |
| forward | multi-pass, forward only | `forward_list`, `unordered_map` |
| bidirectional | also `--` | `list`, `map`, `set` |
| random access | `+ n`, `[]`, `<` in O(1) | `vector`, `deque`, `array` |
| contiguous (C++20) | random access + contiguous storage | `vector`, `array`, `string`, `span` |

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

| Group | Algorithms |
|---|---|
| Non-modifying | `all_of` `any_of` `none_of` `count` `count_if` `find` `find_if` `for_each` `equal` `search` |
| Modifying | `copy` `copy_if` `fill` `transform` `generate` `iota` `remove` `remove_if` `unique` `replace` `reverse` `rotate` `shuffle` |
| Sorting / heap | `sort` `stable_sort` `partial_sort` `nth_element` `is_sorted` `make_heap` `push_heap` `pop_heap` |
| Binary search | `lower_bound` `upper_bound` `equal_range` `binary_search` |
| Min / max / numeric | `min` `max` `clamp` `min_element` `max_element` `accumulate` `reduce` `inner_product` `gcd` `lcm` |
| Set ops (sorted) | `set_union` `set_intersection` `set_difference` `includes` |
| `std::ranges::` | same names, take a range directly; projections (C++20) |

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

- Views are lazy and reference-like: never store or return one that views a local or temporary. Algorithms take half-open ranges `[first, last)`.

## 16) Smart Pointers & RAII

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

| Mistake | Consequence | Fix |
|---|---|---|
| `shared_ptr<T>(new T)` twice | two control blocks → double delete | `std::make_shared<T>()` |
| `shared_ptr` cycle | leak | make one edge a `weak_ptr` |
| `shared_ptr<T>(raw)` + `delete raw` | double free | one owner only |
| `unique_ptr<T>(new T[5])` | mismatched delete | `std::make_unique<T[]>(5)` |
| keeping `p.get()` after `p` dies | dangling pointer | keep the owner alive, or `lock()` |

- Prefer `make_unique`/`make_shared`; prefer `unique_ptr` unless ownership is truly shared. Pass `T&`/`T*` to non-owning functions; take `unique_ptr<T>` by value to consume ownership.

## 17) Error Handling & Exceptions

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

- Throw by value, catch by `const&`. Never throw pointers. If an exception escapes `noexcept`, `std::terminate` runs — mark destructors and moves `noexcept`.
- `std::exception_ptr` / `current_exception()` / `rethrow_exception()` transfer exceptions across threads; `std::throw_with_nested` chains causes.
- Exceptions are for exceptional conditions; `optional` means "maybe absent", `expected` means "expected failure".

| Guarantee | Promise |
|---|---|
| no-throw | cannot fail |
| strong | on throw, state unchanged (copy-and-swap, `vector::push_back`) |
| basic | no leaks, invariants hold, object may change |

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

## 18) Memory Model

| Aspect | Stack | Heap |
|---|---|---|
| Allocation | automatic, pointer bump | `new`/`malloc`, allocator |
| Speed | very fast | slower, fragmentation |
| Lifetime / size | scope / typically ~8 MB | until freed / available RAM |
| Ownership | compiler | RAII / smart pointers |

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

- **UB** (signed overflow, out-of-bounds, use-after-free, data race, uninitialized read, strict aliasing) lets the compiler do anything; sanitizers catch many cases.
- `std::pmr::vector<T>` + `std::pmr::monotonic_buffer_resource` gives arena allocation (C++17) for short-lived data. `std::byte` is the type for raw memory.

## 19) I/O, Files & Filesystem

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

| Manipulator | Effect |
|---|---|
| `'\n'` / `std::endl` | newline / newline **and flush** (slow in loops) |
| `std::setw(n)` / `std::setfill(c)` | field width (next output only) / fill char |
| `std::fixed` / `std::scientific` / `std::setprecision(n)` | float formatting |
| `std::hex` / `std::dec` / `std::boolalpha` / `std::quoted(s)` | base / `true`/`false` / quoted string |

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

- Pass `std::error_code&` overloads (`fs::remove(p, ec)`) to avoid exceptions. GCC 8 needs `-lstdc++fs`; newer toolchains do not.
- **JSON/CSV:** not in the standard library. Use `nlohmann/json`, RapidJSON, or simdjson.

## 20) Concurrency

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

| Mutex / lock | Use |
|---|---|
| `std::mutex` / `recursive_mutex` / `timed_mutex` | basic / re-entrant / `try_lock_for` |
| `std::shared_mutex` | readers-writer lock (C++17) |
| `std::lock_guard` / `unique_lock` | lock a scope / movable, unlock+relock, needed for condition_variable |
| `std::scoped_lock` | locks one or more mutexes deadlock-free (C++17) |
| `std::memory_order` | `relaxed` (atomicity only), `acquire` (later ops stay after load), `release` (earlier ops stay before store), `acq_rel`, `seq_cst` (default, total order) |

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

- **Data race:** two threads touch the same memory, at least one writes, no synchronization → UB. `volatile` is **not** synchronization.
- **Deadlock:** lock in a fixed global order or use `std::scoped_lock(m1, m2)`. **False sharing:** pad hot per-thread data with `alignas(64)`.
- `std::atomic_ref` (C++20) makes existing objects atomic.

## 21) Networking

No sockets API in the C++ standard library through C++23. Use POSIX sockets, Winsock, or a library: **Asio**, **libcurl** (HTTP), **OpenSSL** (TLS).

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

- **Timeouts:** always set (`SO_RCVTIMEO`/`SO_SNDTIMEO`, `CURLOPT_TIMEOUT`); blocking calls without one can hang.
- **TLS:** `https://` via libcurl uses OpenSSL/GnuTLS; never disable certificate verification in production.
- **URLs:** no standard parser; use `curl_url()` or encode carefully. Never trust a manually concatenated URL.

## 22) Time, Math, Random, Regex & Formatting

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

- **UUID:** no standard type — Boost.UUID or a v4 UUID built from `std::random_device` bytes (set version/variant bits).
- **Hashing:** `std::hash<T>` is for hash tables only; use OpenSSL `EVP_Digest*` or libsodium for SHA-256/BLAKE2. **Hex/Base64:** no standard API (nibble loop / OpenSSL `EVP_EncodeBlock`).
- **Environment / args / exit:** `std::getenv("HOME")` (`nullptr` if unset), `argc`/`argv`, `return` or `std::exit(code)`, `EXIT_SUCCESS`/`EXIT_FAILURE`. `std::atexit` handlers do not run on `std::abort`.

## 23) Standard Library Tour

| Header | Provides |
|---|---|
| `<iostream>` `<fstream>` `<sstream>` | console, file, string streams |
| `<iomanip>` | `setw`, `setprecision`, `put_time`, `quoted` |
| `<string>` `<string_view>` | owning text / non-owning view (C++17) |
| `<vector>` `<array>` `<deque>` `<list>` `<span>` | sequence containers and views |
| `<map>` `<set>` `<unordered_map>` `<unordered_set>` | ordered and hashed associative containers |
| `<queue>` `<stack>` | `queue`, `priority_queue`, `stack` adaptors |
| `<algorithm>` `<numeric>` `<ranges>` | algorithms / reductions / views (C++20) |
| `<iterator>` `<functional>` | iterator traits, `back_inserter` / `function`, `hash`, `greater` |
| `<memory>` | `unique_ptr`, `shared_ptr`, `weak_ptr`, `make_*`, allocators |
| `<optional>` `<variant>` `<any>` `<tuple>` `<utility>` | optional/sum types, pairs, `move`/`forward` |
| `<expected>` / `<stdexcept>` `<system_error>` | `expected<T,E>` (C++23) / exceptions, `error_code` |
| `<type_traits>` `<concepts>` | compile-time queries / standard concepts |
| `<thread>` `<mutex>` `<atomic>` `<future>` `<semaphore>` `<latch>` `<barrier>` | concurrency |
| `<chrono>` `<filesystem>` | clocks/calendar (C++20) / paths and files (C++17) |
| `<cmath>` `<random>` `<regex>` `<format>` `<print>` | math, RNG, regex, formatting |
| `<limits>` `<cstdint>` `<bit>` `<numbers>` | numeric limits, fixed-width ints, bit ops, constants (C++20) |
| `<source_location>` `<coroutine>` `<generator>` | caller file/line (C++20) / coroutines (C++20) / `generator` (C++23) |

## 24) Testing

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

- **Benchmarks:** Google Benchmark (`BENCHMARK`), or a `steady_clock` loop with a `DoNotOptimize`/`volatile` sink.
- **Mocking:** no built-in framework — abstract interfaces + fakes, or GoogleMock, FakeIt, Trompeloeil. Run CI under ASan/UBSan plus a separate TSan job.

## 25) Build Systems & Dependencies

| Flag | Purpose |
|---|---|
| `-std=c++20` / `-std=c++23` | language standard |
| `-Wall -Wextra -Wpedantic` | standard warnings |
| `-Wshadow -Wconversion -Wsign-conversion -Wnon-virtual-dtor` | stricter checks |
| `-Werror` | warnings as errors (use in CI) |
| `-O0` / `-O2` / `-O3` / `-Os` / `-g` | optimization level / debug info |
| `-DNDEBUG` / `-pthread` | disable `assert` / threads (compile and link) |
| `-fPIC -shared` / `-flto` / `-march=native` | shared library / LTO / local CPU tuning |
| `-fno-omit-frame-pointer` / `-fsanitize=address,undefined` | better traces / sanitizers |
| `-I dir` / `-L dir` / `-lname` | include path / library path / link library |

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

- **ABI:** not standardized. Mixing compilers, standard libraries (libstdc++ vs libc++), library versions, or `_GLIBCXX_USE_CXX11_ABI` values can fail to link or crash.
- Stable boundary: `extern "C"` API or a pure-virtual interface + factory; hide internals (PIMPL, `-fvisibility=hidden`).

## 26) Debugging, Sanitizers & Profiling

| gdb command | Action |
|---|---|
| `run [args]` / `break file.cpp:42` / `break func if x > 10` | start / breakpoints |
| `bt` / `frame 2` | backtrace / select frame |
| `next` / `step` / `finish` | step over / into / out |
| `print x` / `info locals` / `x/8xb ptr` | inspect values / memory |
| `watch counter` / `thread apply all bt` | break on variable change / all threads |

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

- **Logging:** no standard library — wrap `std::print`/`std::cerr` or use spdlog/fmt, with `std::source_location` for file/line.
- `std::stacktrace` (C++23) captures symbolic traces; `-D_GLIBCXX_ASSERTIONS` adds cheap container bounds checks.

## 27) Performance

- Measure first: `perf`, Google Benchmark, or a `steady_clock` loop.
- **Locality beats asymptotics:** `vector` + `sort` usually beats `list` even for middle operations.
- Allocation: `reserve()`, `emplace_back`, buffer reuse, `std::pmr` arenas for many small short-lived objects.
- Copies: `const T&` (or `string_view`/`span`) for read-only params; return by value and rely on elision/move.
- I/O: `'\n'` instead of `std::endl`; `sync_with_stdio(false)` for bulk console output.
- Flags: `-O2`/`-O3`, `-march=native` (local builds only), `-flto`, PGO (`-fprofile-generate` → `-fprofile-use`).
- `[[likely]]`/`[[unlikely]]` (C++20) only after profiling; pad hot per-thread data (`alignas(64)`) against false sharing.
- Zero-copy tools: `std::span`, `std::string_view`, `std::move`, `std::exchange`, `std::bit_cast`.

## 28) Security

- **Memory safety:** prefer `vector`, `array`, `span`; use `at()` when bounds are untrusted; avoid pointer arithmetic and raw `new[]`.
- **Integer overflow:** signed overflow is UB — validate sizes before arithmetic; use `__builtin_add_overflow` or wider types.
- **Format strings:** `std::format`/iostreams are type-safe; never pass user input as a `printf` format string.
- **Casts:** never `reinterpret_cast`/`const_cast` untrusted data to bypass types; `const_cast` on a truly const object is UB.
- **Command injection:** no `std::system()` with user input; use `fork`/`exec` with an argument vector.
- **Path traversal:** validate and canonicalize (`fs::weakly_canonical`) before opening user-supplied paths.
- **Secrets:** `std::fill`/`memset` can be optimized away; use `explicit_bzero` or `OPENSSL_cleanse`. Never roll your own crypto.
- **Deserialization:** validate lengths and schema; never `memcpy` untrusted bytes into structs.
- **Hardening:** `-fstack-protector-strong`, `-D_FORTIFY_SOURCE=2 -O2`, `-fPIE -pie`, `-Wl,-z,relro,-z,now`.
- **Dependencies:** pin versions, commit lockfiles, scan with `osv-scanner`/Dependabot.

## 29) C Interop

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

- `extern "C"` disables name mangling; it does not change calling conventions.
- **Layout:** struct layout is ABI-specific. Use fixed-width types and `static_assert(sizeof(S) == N)` at the boundary; avoid bitfields and `bool` in shared structs.
- **Callbacks:** C function pointer + `void* user_data`; the callback must not let exceptions escape into C.
- `void*` converts implicitly to `T*` in C but **not** in C++; C++ requires `static_cast`.

## 30) Idioms & Style

- **RAII everywhere:** no naked `new`/`delete`, no owning raw pointers, no manual `fopen` without a wrapper. **Rule of 0** by default; rule of 5 only in resource-managing types.
- **`const` correctness:** `const` member functions for observers, `const T&` for read-only parameters. **`auto`** for long types and iterators; explicit types at API boundaries.
- **Names:** types `PascalCase`, functions/variables `snake_case` or `camelCase`, members `member_`/`m_`, constants `kName`, macros `UPPER_CASE` only. Be consistent.
- **Headers:** `#pragma once`, include what you use, forward-declare, no `using namespace` in headers.
- `override` on every override, `final` on leaf classes, `nullptr` never `NULL`, `enum class` in APIs, `static_cast` never C-style casts, braces on every control body, `[[nodiscard]]` on functions whose result matters.
- Follow the **C++ Core Guidelines** for contentious rules.

## 31) Common Pitfalls & Version Timeline

| Pitfall | Example | Fix |
|---|---|---|
| Dangling reference | `const std::string& s = f();` (f returns ref to local) | return by value, or keep the owner alive |
| Dangling view | `std::string_view sv = std::string("tmp");` | bind the view to a live string |
| Iterator invalidation | `for (auto it = v.begin(); it != v.end(); ++it) v.push_back(1);` | index loop, or insert after iterating |
| Reference invalidation | `int& r = v[0]; v.push_back(2); r = 3;` | re-access `v[0]` after mutation |
| Uninitialized member | `struct S { int x; }; S s;` | `int x{};` |
| Signed/unsigned | `for (int i = 0; i < v.size(); ++i)` | `std::size_t` or `std::ssize(v)` |
| Empty underflow | `v[v.size() - 1]` on empty vector | check `!v.empty()` |
| Range-for copy | `for (auto x : big_vector)` | `for (const auto& x : big_vector)` |
| Object slicing | `void draw(Shape s); draw(circle);` | `void draw(const Shape& s)` |
| Missing virtual dtor | `Base* p = new Derived; delete p;` | `virtual ~Base() = default;` |
| `new[]`/`delete` mismatch | `int* p = new int[5]; delete p;` | `delete[]` or `std::vector` |
| Moved-from use | `auto b = std::move(a); use(a);` | reinitialize `a` |
| `move` of const | `std::move(const_obj)` copies silently | don't `const` objects you move |
| `return std::move(local)` | disables NRVO | `return local;` |
| `shared_ptr` cycle | `a->b = b; b->a = a;` | one edge is `weak_ptr` |
| Catching by value | `catch (std::exception e)` slices | `catch (const std::exception& e)` |
| `vector<bool>` proxy | `auto& b = vb[0];` does not compile | `std::deque<bool>` or `vector<char>` |
| Signed overflow | `int x = INT_MAX; x + 1;` | check first, or use unsigned/wider |

| Version | Key additions |
|---|---|
| C++98/03 | STL, `string`, exceptions, RTTI, templates |
| C++11 | `auto`, range-for, lambdas, move semantics, `nullptr`, `enum class`, smart pointers, threads, `constexpr` |
| C++14 | generic lambdas, `make_unique`, variable templates, binary literals and digit separators |
| C++17 | structured bindings, `if constexpr`, folds, `optional/variant/any`, `string_view`, `filesystem`, inline variables, `[[nodiscard]]`, CTAD |
| C++20 | concepts, ranges, modules, coroutines, `span`, `format`, `<=>`, `consteval`/`constinit`, `jthread`, `bit_cast`, `source_location`, `erase_if` |
| C++23 | `expected`, `print`/`println`, `flat_map`/`flat_set`, `mdspan`, `stacktrace`, `ranges::to`, `to_underlying`, `byteswap`, `generator`, `if consteval` |
| C++26 | reflection, `std::execution`, contracts, `std::simd`, `std::linalg`, `inplace_vector`, `hive` — check compiler support |

## 32) Command Appendix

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

## 33) Official Resources

- ISO C++ standard: <https://isocpp.org/std/the-standard> · draft: <https://eel.is/c++draft/>
- cppreference: <https://en.cppreference.com/w/cpp> · Core Guidelines: <https://isocpp.github.io/CppCoreGuidelines/>
- GCC: <https://gcc.gnu.org/onlinedocs/> · Clang: <https://clang.llvm.org/docs/>
- CMake: <https://cmake.org/cmake/help/latest/> · Conan: <https://docs.conan.io/2/> · vcpkg: <https://learn.microsoft.com/vcpkg/>
- GoogleTest: <https://google.github.io/googletest/> · Google Benchmark: <https://google.github.io/benchmark/>

