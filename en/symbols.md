# Symbols — Cheat Sheet

> A deep reference for symbols in C, C++, Python, JavaScript, Go, and Rust: operators, precedence, pointers, formatting, escapes, ASCII, regex, math notation, logic, shell, and encoding.

## 1) Operators across C / C++ / Python / JavaScript / Go / Rust

| Symbol | C / C++ | Python | JavaScript | Go | Rust | Meaning |
|---|---|---|---|---|---|---|
| `+` | ✅ numeric | ✅ numeric, concat | ✅ numeric, string concat via coercion | ✅ numeric, string concat | ✅ numeric, `String + &str` | addition |
| `-` | ✅ | ✅ | ✅ | ✅ | ✅ | subtraction; unary minus in all six |
| `*` | ✅ multiply; also pointer declare/deref in C/C++ | ✅ multiply, sequence repetition | ✅ multiply | ✅ multiply; also pointer declare/deref | ✅ multiply; also deref | multiplication |
| `/` | int/int truncates toward zero; otherwise floating | always true division (`int/int` → `float`) | always floating (`Number`) | int/int truncates; otherwise floating | int/int truncates, panics on /0 | division |
| `//` | ❌ line comment | ✅ floor division (`-7 // 2 == -4`) | ❌ line comment | ❌ line comment | ❌ line comment | floor division only in Python here |
| `%` | ✅ remainder, sign of dividend | ✅ modulo, sign of divisor; also old-style formatting | ✅ remainder, sign of dividend | ✅ remainder, sign of dividend | ✅ remainder, sign of dividend | remainder / modulo |
| `**` | ❌ use `pow()` | ✅ power, right-associative | ✅ power since ES2016, right-associative | ❌ use `math.Pow` | ❌ use `pow()` | exponentiation |
| `++` / `--` | ✅ prefix and postfix expressions | ❌ use `+= 1` | ✅ prefix and postfix | ✅ statement only, not an expression | ❌ use `+= 1` | increment / decrement by 1 |
| `+= -= *= /= %= &= \|= ^= <<= >>=` | ✅ compound assignment | ✅ compound assignment | ✅ compound assignment | ✅ compound assignment | ✅ compound assignment | assign after operation |
| `==` `!=` | ✅ | ✅ (also chained: `1 < x < 10`) | ✅ loose equality with coercion | ✅ | ✅ | equality / inequality |
| `===` `!==` | ❌ | ❌ | ✅ strict equality, no coercion | ❌ | ❌ | strict equality (JavaScript only here) |
| `<` `<=` `>` `>=` | ✅ | ✅ (also chained comparisons) | ✅ | ✅ | ✅ | ordering comparison |
| `&&` `\|\|` `!` | ✅ short-circuit logical | ❌ use `and` / `or` / `not` | ✅ short-circuit logical | ✅ short-circuit logical | ✅ short-circuit logical | logical AND / OR / NOT |
| `and` `or` `not` | ❌ | ✅ truthiness-based, return an operand | ❌ | ❌ | ❌ | logical (Python) |
| `&` `\|` `^` `~` | ✅ bitwise (also address/reference for `&`) | ✅ bitwise on ints/bools; `&`/`\|` are set ops | ✅ bitwise, 32-bit | ✅ bitwise | ✅ bitwise (also reference for `&`) | bitwise AND / OR / XOR / NOT |
| `<<` `>>` | ✅ shift; overshift is undefined for signed types | ✅ arbitrary-precision shift | ✅ shift count is taken modulo 32 | ✅ shift; unsigned count | ✅ shift; overflow panics in debug | left / right bit shift |
| `?:` | ✅ ternary `cond ? a : b` | ❌ use `a if cond else b` | ✅ ternary | ❌ no ternary; use `if` statement | ❌ use `if` expression | conditional expression |
| `a if c else b` | ❌ | ✅ conditional expression | ❌ | ❌ | ❌ | conditional expression (Python) |
| `??` | ❌ | ❌ idiom is `x or default` (fails for `0`/`""`) | ✅ nullish coalescing (ES2020): null/undefined only | ❌ | ❌ (note: Rust `?` is error propagation) | fallback only for null/undefined |
| `?.` | ❌ | ❌ use `getattr(obj, "x", None)` | ✅ optional chaining (ES2020) | ❌ | ❌ | safe member access on null/undefined |
| `:=` | ❌ | ✅ walrus: assignment expression, Python 3.8+ | ❌ | ✅ short variable declaration, not an expression | ❌ | assign inside an expression (Python) / declare (Go) |
| `...` | ✅ variadic `...` in C/C++; C++ pack expansion | ✅ unpacking `*args`, `**kwargs`, display `...` | ✅ spread / rest `...` | ✅ variadic parameter marker only | ❌ | spread, rest, variadic, unpacking; see §17 |
| `\|>` | ❌ | ❌ proposed, not standard Python | ❌ pipeline proposal, not standard JS | ❌ | ❌ | pipeline in Elixir (`\|>`); shell uses `\|` instead |
| `<=>` | ✅ three-way comparison, C++20 spaceship | ❌ implement `__lt__` etc. or `functools.total_ordering` | ❌ | ❌ | ❌ | returns `<=>` ordering (`<`, `==`, `>` result) |
| `=>` | ❌ | ❌ | ✅ arrow function `x => x + 1` | ❌ | ✅ match arm `pat => expr` | arrow function / match arm |
| `->` | ptr member `p->m`; also C++ trailing return type | return-type annotation `def f() -> int:` | ❌ | channel direction `<-chan`, `chan<-` | return type `fn f() -> T` | arrow |
| `.` | member access | attribute / module member | member access | member / package qualifier | field / method | dot |
| `::` | scope resolution | ❌ use module dots | ❌ (labels use single `:`) | ❌ use package dots | path separator `std::vec::Vec` | scope / path |
| `#` | preprocessor directive | comment | private field `#x` | ❌ | attribute `#[derive(...)]` | hash |
| `$` | ❌ | ❌ | template placeholder `${expr}` | ❌ | ❌ | dollar |
| `@` | ❌ | decorator `@dec`; matmul `a @ b` | ❌ in stable core syntax | ❌ | ❌ | at |
| `,` | argument/declarator separator; also comma operator | separator; also builds tuples | separator; also comma operator | separator (no comma operator) | separator (no comma operator) | comma |
| `;` | statement terminator | statement separator, usually omitted | statement terminator (ASI can insert) | terminator, inserted automatically at line ends | terminator for statements | semicolon |
| `:` | label, ternary part, bit-field, base list | blocks, slices, dicts, annotations | ternary part, labels, object keys | case type in type switch, slice bounds | path `::`, type ascription `x: T` | colon |

Common compound examples:

```python
x = 7
x /= 2          # 3.5 (true division)
x = 7 // 2      # 3 (floor toward -infinity)
print(2 ** 3 ** 2)   # 512: ** is right-associative
print(-7 % 2)        # 1 in Python (sign of divisor)
```

## 2) Operator precedence and associativity

Precedence decides which operator binds tighter; associativity decides how
operators of the same precedence group. Higher in each table binds tighter.

### C / C++ (highest to lowest)

| # | Operators | Associativity |
|---|---|---|
| 1 | `::` scope | left |
| 2 | `()` `[]` `.` `->` postfix `++` `--` | left |
| 3 | prefix `++` `--` `!` `~` unary `+` `-` `*` `&` `sizeof` cast `(T)` | right |
| 4 | `.*` `->*` pointer-to-member (C++) | left |
| 5 | `*` `/` `%` | left |
| 6 | `+` `-` | left |
| 7 | `<<` `>>` | left |
| 8 | `<=>` (C++20), `<` `<=` `>` `>=` | left |
| 9 | `==` `!=` | left |
| 10 | `&` | left |
| 11 | `^` | left |
| 12 | `\|` | left |
| 13 | `&&` | left |
| 14 | `\|\|` | left |
| 15 | `?:` ternary | right |
| 16 | `=` `+=` `-=` `*=` `/=` `%=` `&=` `\|=` `^=` `<<=` `>>=` | right |
| 17 | `,` comma | left |

### Python (highest to lowest)

| # | Operators | Associativity |
|---|---|---|
| 1 | `()` `[]` `{}` `.` calls, subscripts, attribute access | left |
| 2 | `await` | right (prefix) |
| 3 | `**` power | right |
| 4 | unary `+x` `-x` `~x` | right |
| 5 | `*` `@` (matmul) `/` `//` `%` | left |
| 6 | `+` `-` | left |
| 7 | `<<` `>>` | left |
| 8 | `&` | left |
| 9 | `^` | left |
| 10 | `\|` | left |
| 11 | comparisons `in` `not in` `is` `is not` `<` `<=` `>` `>=` `!=` `==` | chained, non-associative feel |
| 12 | `not` | right |
| 13 | `and` | left |
| 14 | `or` | left |
| 15 | conditional expression `a if c else b` | right |
| 16 | `lambda` | right (loosest) |
| — | `:=` walrus | very low: parenthesize, e.g. `if (n := len(s)) > 3:` |

> Python power quirk: `-2 ** 2 == -4` because `**` binds tighter than the
> unary minus on its left, but `2 ** -2 == 0.25` because the right operand
> of `**` may be unary. Chained comparisons differ from C: `1 < x < 10`
> means `(1 < x) and (x < 10)`, and each operand is evaluated only once.

### JavaScript (highest to lowest, simplified but stable)

| # | Operators | Associativity / note |
|---|---|---|
| 1 | grouping `(...)`, member `.` `[]`, optional chain `?.`, call `()`, `new` with arguments | left |
| 2 | postfix `++` `--` | left; `x++` returns the old value |
| 3 | unary `!` `~` `+` `-`, prefix `++` `--`, `typeof` `void` `delete` `await` | right |
| 4 | `**` exponentiation | right; a unary expression may not be its left operand (`-2 ** 2` throws) |
| 5 | `*` `/` `%` | left |
| 6 | `+` `-` | left; `+` also concatenates strings |
| 7 | `<<` `>>` `>>>` | left; counts modulo 32, `>>>` is unsigned right shift |
| 8 | `<` `<=` `>` `>=` `instanceof` `in` | left |
| 9 | `==` `!=` `===` `!==` | left; prefer `===` / `!==` |
| 10 | `&` | left |
| 11 | `^` | left |
| 12 | `\|` | left |
| 13 | `&&` | left, short-circuit |
| 14 | `\|\|` | left, short-circuit |
| 15 | `??` nullish coalescing | left; cannot mix with `&&`/`\|\|` unparenthesized |
| 16 | `?:` ternary | right |
| 17 | assignment `=` `+=` `-=` `*=` `/=` `%=` `**=` `<<=` `>>=` `>>>=` `&=` `^=` `\|=` `&&=` `\|\|=` `??=`, also `yield`, `yield*`, arrow `=>` | right |
| 18 | spread `...` in calls/literals | — (not a binary operator) |
| 19 | `,` comma / sequence | left (lowest) |

### Associativity rules that matter daily

| Pattern | Direction | Example and result |
|---|---|---|
| Assignments `a = b = c` | right-associative | `a` and `b` both get `c`; also `a += b += c` style chains in C-like languages |
| Ternary `a ? b : c ? d : e` | right-associative | parses as `a ? b : (c ? d : e)` in C/C++/JavaScript |
| Power `2 ** 3 ** 2` | right-associative | `2 ** (3 ** 2) == 512`, not `(2 ** 3) ** 2 == 64` |
| Prefix unary `!!x`, `~~x`, `- -x` | right-associative | `!!x` is `!(!x)`; `~~x` truncates toward zero in JavaScript |
| Most binary arithmetic `10 - 3 - 2` | left-associative | `(10 - 3) - 2 == 5` |
| Python conditional `a if c else b if d else e` | right-associative | `a if c else (b if d else e)` |
| Member/call chains `a.b().c[0]` | left-associative | evaluated left to right |

```python
result = 10 - 3 - 2        # 5, left-associative
power = 2 ** 3 ** 2        # 512, right-associative
label = "a" if False else "b" if True else "c"  # "b"
```

## 3) Pointers, references, and member access — deep

The same glyph changes job by language and by position. This is the section
where C/C++ `&` and `*`, Rust `&`/`*`, Go `&`/`*`, and JavaScript (none)
must not be confused.

| Symbol / form | C | C++ | Python | JavaScript | Go | Rust |
|---|---|---|---|---|---|---|
| `&x` | address of `x` | address of `x` | ❌ (objects are referenced; no address operator) | ❌ | address of `x` | shared reference to `x` (creates a borrow) |
| `*p` | dereference pointer `p` | dereference pointer `p` | ❌ multiplication / repetition only | ❌ multiplication only | dereference pointer `p` | dereference a reference/pointer (autoref usually hides it) |
| `T* p` declaration | pointer to `T` | pointer to `T` | ❌ | ❌ | pointer to `T`: `var p *int` | raw pointer `*const T` / `*mut T` (unsafe to use) |
| `T&` / `&T` | ❌ (C has no references) | reference `int& r = x;` (lvalue) | ❌ implicit references only | ❌ | ❌ (pointers serve this role) | shared reference `&T`; `&mut T` mutable reference |
| `T&&` | ❌ | rvalue reference (move semantics) | ❌ | ❌ | ❌ | ❌ (use ownership / moves instead) |
| `p->m` | member `m` through pointer `p` | member `m` through pointer `p` | ❌ that means subtraction / annotation elsewhere | ❌ subtraction | ❌ Go uses `p.m` automatically | ❌ use `p.m` (auto-deref) |
| `p.m` / `obj.m` | direct member | direct member | attribute access | property access | field; also works through a pointer | field / method, auto-derefs |
| `.*` / `->*` | ❌ | pointer-to-member access: `(obj).*pm`, `p->*pm` | ❌ | ❌ | ❌ | ❌ |
| `&&x` (Rust) / `&&` param style | ❌ | rvalue reference / forwarded ref | ❌ | ❌ | ❌ | `&&T` is a reference to a reference (double borrow) |
| Function pointer | `int (*f)(int)` | `int (*f)(int)`, also `std::function` | functions are objects | functions are objects | `func(int) int` type | `fn(i32) -> i32` type |

```cpp
int x = 42;
int &r = x;              // reference: alias for x, must be initialized
r = 7;                   // x is now 7
const int &cr = 42;      // const lvalue ref can bind a temporary
int &&rr = std::move(x); // rvalue ref (illustrative; x becomes moved-from)
auto *p = &x;            // pointer deduced by auto with *
auto &q = x;             // reference deduced by auto with &
```

```rust
let mut x = 42;
let r: &i32 = &x;        // shared borrow (immutable reference)
let m: &mut i32 = &mut x; // mutable borrow; only one at a time
println!("{}", *r);      // dereference to read the i32
let raw: *const i32 = &x; // raw pointer: unsafe to deref
```

## 4) Formatting deep — printf (C / C++)

Form: `%[flags][width][.precision][length]specifier`. Every `%` starts a
conversion; `%%` prints a literal percent sign and consumes no argument.

### Conversion specifiers

| Specifier | Argument type | Output | Example |
|---|---|---|---|
| `%d` `%i` | `int` (signed decimal) | `-42`, `42` | `printf("%d", 42)` |
| `%u` | `unsigned int` | `42` | `printf("%u", 42u)` |
| `%o` | `unsigned int` | octal `52` | `printf("%o", 42u)` |
| `%x` / `%X` | `unsigned int` | hex `2a` / `2A` | `printf("%x", 42u)` |
| `%f` / `%F` | `double` (promoted) | fixed decimal; `F` uppercases INF/NAN | `%f` defaults to 6 places |
| `%e` / `%E` | `double` | scientific `1.234500e+02` | exponent has at least two digits |
| `%g` / `%G` | `double` | shortest of `%e`/`%f` | trailing zeros removed |
| `%a` / `%A` | `double` | hexadecimal floating point (C99) | `0x1.8p+1` for 3.0 |
| `%c` | `int` converted to `unsigned char` | single character | `printf("%c", 'A')` |
| `%s` | `char*` (`const char*`) | null-terminated string | stops at `\0` |
| `%p` | `void*` | implementation-defined, typically hex address | `printf("%p", (void*)p)` |
| `%n` | `int*` | writes chars printed so far into `*arg` | dangerous; avoid with untrusted format strings |
| `%%` | none | literal `%` | `printf("%d%%", 95)` → `95%` |

### Flags

| Flag | Meaning | Notes |
|---|---|---|
| `-` | left-justify within the field width | overrides `0`; the default for numbers is right-justify |
| `+` | always show a sign (`+` or `-`) | numeric conversions only |
| ` ` (space) | leading space when no sign is printed | ignored when `+` is present |
| `#` | alternate form | `0x`/`0X` prefix for `%x`/`%X`, leading `0` for `%o`, guaranteed decimal point for `%f`/`%e`/`%g` |
| `0` | pad with zeros instead of spaces | zeros go after any sign/prefix; ignored with `-`, and ignored for integer conversions when a precision is given |

### Width and precision

| Form | Meaning | Example |
|---|---|---|
| `%5d` | minimum field width 5, space-padded | `printf("%5d", 42)` → three spaces then `42` |
| `%-5d` | left-justify in width 5 | `42` then three spaces |
| `%05d` | zero-pad to width 5 | `00042` |
| `%08.3f` | width 8, precision 3 (digits after the point) | `0003.142` for pi (width includes sign and point) |
| `%.2f` | precision 2 | rounds to two decimal places |
| `%.3d` | integer precision = minimum digits | `042`; precision overrides the `0` flag for integers |
| `%.5s` | string precision = maximum characters printed | truncates a long string (still requires a valid `char*`) |
| `%*d` | width taken from an `int` argument | `printf("%*d", w, n)` |
| `%.*f` | precision taken from an `int` argument | `printf("%.*f", 2, x)` |
| `%*.*f` | both width and precision from arguments | `printf("%*.*f", w, p, x)` |

### Length modifiers (between precision and specifier)

| Modifier | Signed int form | Unsigned form | Floating form | Argument type it selects |
|---|---|---|---|---|
| (none) | `%d` | `%u` | `%f` | `int` / `unsigned int` / `double` |
| `hh` | `%hhd` | `%hhu` | — | `signed char` / `unsigned char` (passed promoted to `int`) |
| `h` | `%hd` | `%hu` | — | `short` / `unsigned short` (passed promoted to `int`) |
| `l` (ell) | `%ld` | `%lu` | `%lf` | `long` / `unsigned long`; with `%f` in `printf`, `double` (same as `%f`) |
| `ll` | `%lld` | `%llu` | — | `long long` / `unsigned long long` |
| `j` | `%jd` | `%ju` | — | `intmax_t` / `uintmax_t` |
| `z` | `%zd` | `%zu` | — | `ssize_t` / `size_t` (e.g. `strlen` results) |
| `t` | `%td` | `%tu` | — | `ptrdiff_t` / unsigned counterpart |
| `L` | — | — | `%Lf` `%Le` `%La` | `long double` |

> Mismatched length is undefined behavior: printing a `long long` with
> `%d`, or a `size_t` with `%u` on a platform where they differ, corrupts
> output or crashes. Formats like `%zu`, `%lld`, `%jd` exist precisely to
> prevent that. `printf("%lf", x)` with `double` is fine and equals `%f`;
> `scanf` is where `%lf` changes meaning (see §5).

## 5) Formatting deep — scanf (C) and its pitfalls

`scanf` mirrors `printf` but has one extra job: it must know where to write,
so `scanf` arguments are pointers. The same specifier letters mostly apply.

| Specifier | Target type | Reads | Skips leading whitespace? |
|---|---|---|---|
| `%d` | `int*` | signed decimal integer | yes |
| `%i` | `int*` | decimal, octal (`0` prefix), or hex (`0x` prefix) | yes |
| `%u` | `unsigned int*` | unsigned decimal | yes |
| `%o` | `unsigned int*` | unsigned octal | yes |
| `%x` `%X` | `unsigned int*` | unsigned hex | yes |
| `%f` `%e` `%g` | `float*` | floating input (all three accept any float form) | yes |
| `%lf` `%le` `%lg` | `double*` | floating input; `l` is required for `double` | yes |
| `%Lf` | `long double*` | floating input | yes |
| `%c` | `char*` | exactly one character | **no** — reads newlines and spaces too |
| `%s` | `char*` buffer | one whitespace-delimited token, then writes `\0` | yes |
| `%[...]` | `char*` buffer | scanset: longest run of listed chars, or `[^...]` excluded set | no (unless a space precedes it) |
| `%p` | `void**` | pointer value (input form is implementation-defined) | yes |
| `%n` | `int*` | stores number of characters read so far | consumes no input |
| `%%` | none | matches a literal `%` in the input | — |

Common scanf pitfalls:

| Pitfall | Why it happens | Fix |
|---|---|---|
| `%s` buffer overflow | `%s` writes the whole token plus `\0` with no bound | always give a width: `char buf[64]; scanf("%63s", buf);` (width = size − 1) |
| Leftover newline after `%d` | `%d` stops before the newline; the next `%c`/`%s`/`gets` reads it | use `" %c"` (leading space skips whitespace) or consume the newline deliberately |
| `%c` eats spaces | `%c` is the only common conversion that does not skip whitespace | write `scanf(" %c", &ch)` when you want skipping, plain `%c` when you truly want the next byte |
| Forgetting `&` | `scanf` needs a pointer: `int x; scanf("%d", x)` writes through a garbage address | `scanf("%d", &x)` for scalars; arrays/strings decay to pointers already |
| `%i` octal surprise | input `010` is read as octal 8, and `09` stops at `0` | use `%d` unless you really want base auto-detection |
| Wrong length for the type | `%f` into a `double`, `%d` into a `long long`, `%zu` confusion | `%lf` for `double*`, `%lld` for `long long*`, `%zu` for `size_t*` |
| Ignoring the return value | `scanf` returns the count of successful assignments (or `EOF`) | check `if (scanf("%d", &x) != 1) { /* handle EOF/error */ }` |
| Format/argument count mismatch | extra or missing arguments cause undefined behavior | count conversions (excluding `%%` and `%n`) and match them exactly |

## 6) Formatting deep — Python format spec and f-strings

Python format-spec mini-language (inside `f"{value:spec}"`, also used by
`str.format` and `format(value, spec)`):

```text
[[fill]align][sign][#][0][width][grouping][.precision][type]
```

| Component | Values | Meaning |
|---|---|---|
| `fill` | any single character except `{` `}` (with an align) | padding character; default is space |
| `align` | `<` left, `>` right, `^` center, `=` pad after sign (numbers only) | default is right for numbers, left for strings |
| `sign` | `+` always sign, `-` sign only for negatives, ` ` (space) leading space for positives | `-` is the default |
| `#` | alternate form | `0x`/`0o`/`0b` prefixes, guaranteed decimal point for floats |
| `0` | zero padding | shorthand for fill `0` with align `=` when no align is given |
| `width` | integer or `{nested}` | minimum field width; value is never truncated by width alone |
| `grouping` | `,` thousands separator, `_` underscore separator | `_` also works in numeric literals: `1_000_000` |
| `.precision` | `.n` | digits after the decimal point for `f`/`e`/`%`; maximum characters for `s`; significant digits for `g` |
| `type` | `s d b c o x X e E f F g G n %` (and empty) | see the type table below |

| Type | Meaning | Example |
|---|---|---|
| `s` | string | `f"{name:>10s}"` |
| `d` | decimal integer | `f"{42:,d}"` → `42` |
| `b` | binary integer | `f"{5:b}"` → `101` |
| `c` | character from a code point | `f"{65:c}"` → `A` |
| `o` | octal integer | `f"{8:o}"` → `10` |
| `x` / `X` | hex integer, lower/upper | `f"{255:x}"` → `ff` |
| `e` / `E` | scientific notation | `f"{12345:.2e}"` → `1.23e+04` |
| `f` / `F` | fixed-point float | `f"{3.14159:.2f}"` → `3.14` |
| `g` / `G` | general, shortest round-trip form | `f"{1000000:g}"` → `1e+06` |
| `n` | locale-aware number | thousands separator depends on locale |
| `%` | percentage: value × 100, then `%` | `f"{0.256:.1%}"` → `25.6%` |
| (empty) | type-appropriate default | `str()` for strings, general format for numbers |

```python
x = 42
name = "Ada"
print(f"{x:03d}")        # 042 (zero-pad, width 3, decimal)
print(f"{x:+d}")         # +42
print(f"{x: d}")         # space then 42
print(f"{x:#b} {x:#o} {x:#x}")  # 0b101010 0o52 0x2a
print(f"{1234567:,}")    # 1,234,567
print(f"{1234567:_}")    # 1_234_567
print(f"{3.14159:.2f}")  # 3.14
print(f"{0.256:.1%}")    # 25.6%
print(f"{name:*^11}")    # *****Ada***** (fill *, center, width 11)
print(f"{-42:05d}")      # -0042 (zeros after the sign)
nested = f"{x:{5}d}"    # width may itself be a replacement field
```

### f-string conversions and the debug `=`

| Form | Meaning | Example with `s = "café"` |
|---|---|---|
| `f"{s!s}"` | `str(value)` (the default) | `café` |
| `f"{s!r}"` | `repr(value)`: quotes and escapes made visible | `'café'` |
| `f"{s!a}"` | `ascii(value)`: non-ASCII shown as `\x`/`\u` escapes | `'caf\xe9'` |
| `f"{s=}"` | debug form (Python 3.8+): writes `s=` plus the value, keeping spaces | `s='café'` |
| `f"{s=!r}"`, `f"{pi=: .2f}"` | debug `=` combined with a conversion and/or a format spec | spaces around the spec are typographic only in the output of the value part |

## 7) Formatting deep — JavaScript template literals and C++ iomanip

### JavaScript template literals

| Form | Meaning | Example |
|---|---|---|
| `` `text ${expr} more` `` | interpolation: any expression inside `${...}` is stringified | `` `sum=${a + b}` `` |
| multiline literal | real newlines inside the backticks are kept | `` `line1\nline2` `` written across two source lines |
| `` \` `` and `\${` | escapes that stop the end/placeholder meaning | `` `price: \${5}` `` prints `${5}` literally |
| escapes still work | `\n`, `\t`, `\u{1F600}` behave as in normal strings | `` `emoji \u{1F600}` `` |
| tagged template | `tag` receives `(strings, ...values)` and returns the final string | `` tag`x=${v}` `` |
| `String.raw` | tagged template that keeps backslashes literal | `` String.raw`C:\temp\n` `` |

```javascript
const a = 2, b = 3;
const s = `sum=${a + b} product=${a * b}`;   // "sum=5 product=6"
const multi = `first line
second line`;                                  // newline preserved
function shout(strings, ...values) {
  return strings.join("").toUpperCase() + values.join(",").toUpperCase();
}
console.log(String.raw`path C:\temp\new`);   // backslashes kept literal
```

| `Number.prototype.toString(radix)` | Result |
|---|---|
| `(255).toString()` | `"255"` (radix defaults to 10) |
| `(255).toString(16)` | `"ff"` |
| `(255).toString(2)` | `"11111111"` |
| `(35).toString(36)` | `"z"` (digits then letters, radix 2–36) |
| `parseInt("ff", 16)` | `255` (the inverse direction) |

### C++ iomanip (brief)

| Manipulator | Header | Effect | Sticky? |
|---|---|---|---|
| `std::setw(n)` | `<iomanip>` | minimum field width for the next insertion only | no — resets after one item |
| `std::setfill(c)` | `<iomanip>` | padding character (default space) | yes, until changed |
| `std::left` / `std::right` / `std::internal` | `<ios>` | alignment; `internal` pads after sign/prefix | yes |
| `std::fixed` | `<ios>` | fixed-point notation with `setprecision` digits after the point | yes |
| `std::setprecision(n)` | `<iomanip>` | digits after the point with `fixed`/`scientific`; significant digits otherwise | yes |
| `std::scientific` | `<ios>` | scientific notation | yes |
| `std::hex` / `std::dec` / `std::oct` | `<ios>` | number base for integers | yes |
| `std::showbase` / `std::uppercase` / `std::showpos` | `<ios>` | `0x` prefix in hex, `0` in octal; uppercase hex letters; always show `+` | yes |
| `std::setprecision` with `std::defaultfloat` | `<ios>` | back to general `%g`-like formatting | yes |

## 8) Escape sequences — complete table

| Escape | Name / code point | Meaning |
|---|---|---|
| `\a` | BEL, U+0007 | alert / bell (C, C++; Python/JS also support it) |
| `\b` | BS, U+0008 | backspace |
| `\f` | FF, U+000C | form feed |
| `\n` | LF, U+000A | newline (line feed) |
| `\r` | CR, U+000D | carriage return (move to line start) |
| `\t` | HT, U+0009 | horizontal tab |
| `\v` | VT, U+000B | vertical tab |
| `\\` | U+005C | literal backslash |
| `\'` | U+0027 | single quote inside a single-quoted literal |
| `\"` | U+0022 | double quote inside a double-quoted literal |
| `\?` | U+003F | literal `?`; in C it prevents trigraph interpretation |
| `\0` … `\777` | octal | 1–3 octal digits; `\0` is NUL (U+0000). C consumes up to 3 digits |
| `\xHH` | hex byte | C/C++: **unlimited** hex digits are consumed (greedy — `"\x41B"` is one escape); Python/JS `\x` takes exactly 2 digits |
| `\uHHHH` | Unicode BMP | exactly 4 hex digits: `\u0041` is `A`, `\u00E9` is `é` |
| `\UHHHHHHHH` | Unicode code point | exactly 8 hex digits (C/C++, Python): `\U0001F600` |
| `\u{...}` | Unicode code point (JavaScript) | 1–6 hex digits inside braces: `\u{1F600}` is the emoji; does not exist in C |
| `\N{name}` | Unicode by name (Python) | e.g. `\N{SNOWMAN}`, `\N{LATIN SMALL LETTER E WITH ACUTE}` |
| `\<newline>` | line continuation | in C a backslash-newline splices lines; in Python it continues an expression outside strings |

Raw string forms (no escape processing):

| Language | Raw form | Example |
|---|---|---|
| Python | `r"..."` / `r'...'` prefix | `r"C:\temp\new"` keeps every backslash; a raw string still cannot end in an odd number of backslashes |
| C++ (C++11) | `R"delim(...)delim"` | `R"(C:\path\n)"` — content is literal until `)delim"` |
| JavaScript | `` String.raw`...` `` tagged template | `` String.raw`C:\temp\n` `` |
| Go | backtick string `` `...` `` | `` `C:\temp\n` `` — literal except that backticks cannot appear inside, and `\r` is stripped |

```python
s = "\n\t\\ \x41 é \U0001F600"   # newline, tab, backslash, space, A, é, emoji
emoji = "\N{GRINNING FACE}"      # by Unicode name
path = r"C:\temp\n"              # literal backslashes, no newline
```

## 9) Character classes and ASCII summary

ASCII is a 7-bit code (0–127). Bytes 32–126 are printable; 0–31 and 127 are
control characters. The printable range is, in order:

Printable ASCII is codes 32-126: space (32), punctuation (33-47, 58-64, 91-96, 123-126), digits 0-9 (48-57), uppercase A-Z (65-90), and lowercase a-z (97-122). Code 127 (DEL) is non-printable.

| Range | Class | Notes |
|---|---|---|
| `0`–`31` | control characters | names in the table below; several have escape letters in C-like strings |
| `32` | space | the only printable whitespace in ASCII; other whitespace uses codes 9–13 |
| `33`–`47` | punctuation | `! " # $ % & ' ( ) * + , - . /` |
| `48`–`57` | digits `0`–`9` | contiguous, so `c - '0'` converts a digit character to its value |
| `58`–`64` | punctuation | `: ; < = > ? @` |
| `65`–`90` | uppercase letters `A`–`Z` | `A` is 65; lowercase starts 32 codes later |
| `91`–`96` | punctuation | `[ \ ] ^ _ `` ` |
| `97`–`122` | lowercase letters `a`–`z` | contiguous; `c - 'a'`, and `tolower(c)` = `c + 32` for ASCII letters |
| `123`–`126` | punctuation | `{ \| } ~` |
| `127` | DEL | delete; historically “rubout”, still non-printable |

Control characters 0–31 (decimal code, abbreviation, name, C escape):

| Code | Abbr. | Name | Escape |
|---|---|---|---|
| 0-1 | NUL / SOH | null / start of heading | `\0` for NUL |
| 2-3 | STX / ETX | start of text / end of text | — |
| 4-5 | EOT / ENQ | end of transmission / enquiry | — |
| 6-7 | ACK / BEL | acknowledge / bell | `\a` for BEL |
| 8-9 | BS / HT | backspace / horizontal tab | `\b`, `\t` |
| 10-11 | LF / VT | line feed (newline) / vertical tab | `\n`, `\v` |
| 12-13 | FF / CR | form feed / carriage return | `\f`, `\r` |
| 14-15 | SO / SI | shift out / shift in | — |
| 16-17 | DLE / DC1 | data link escape / device control 1 (XON) | — |
| 18-19 | DC2 / DC3 | device control 2 / device control 3 (XOFF) | — |
| 20-21 | DC4 / NAK | device control 4 / negative acknowledge | — |
| 22-23 | SYN / ETB | synchronous idle / end of transmission block | — |
| 24-25 | CAN / EM | cancel / end of medium | — |
| 26-27 | SUB / ESC | substitute (DOS EOF) / escape | `\x1B`, `\033` for ESC |
| 28-29 | FS / GS | file separator / group separator | — |
| 30-31 | RS / US | record separator / unit separator | — |

Common character classes (used in regex §10 and in `ctype`/string helpers):

| Class | ASCII meaning | Unicode-aware meaning |
|---|---|---|
| digit | `0`–`9` | any Unicode decimal digit |
| upper / lower | `A`–`Z` / `a`–`z` | Unicode uppercase/lowercase letters |
| alpha | letters only | Unicode letters |
| alnum | letters + digits | letters or decimal digits |
| word | `[A-Za-z0-9_]` | letters, digits, underscore, marks |
| space | ` \t\n\v\f\r` | Unicode whitespace |
| punct | ASCII punctuation `!"#$%&'()*+,-./:;<=>?@[\]^_\`{\|}~` | Unicode punctuation |
| printable | codes 32–126 | not a control character |

## 10) Regular-expression metacharacters

| Pattern | Meaning |
|---|---|
| `\d` | digit: `[0-9]` (Unicode decimal digits in Python 3 / PCRE by default) |
| `\D` | non-digit |
| `\w` | word character: `[A-Za-z0-9_]` (plus Unicode letters/digits/underscore) |
| `\W` | non-word character |
| `\s` | whitespace: space, tab, newline, carriage return, form feed, vertical tab |
| `\S` | non-whitespace |
| `\b` | word boundary (zero-width position between word and non-word) |
| `\B` | non-boundary (zero-width) |
| `\A` / `\z` / `\Z` | absolute start / absolute end / end (before a final newline) — engine-dependent |
| `.` | any single character except newline (with DOTALL/`s` flag: including newline) |
| `*` | zero or more of the preceding atom (greedy); `*?` is lazy |
| `+` | one or more; `+?` is lazy |
| `?` | zero or one; `??` is lazy; `(?:...)` uses it for non-capturing groups |
| `{n}` | exactly `n` repetitions |
| `{n,}` | at least `n` repetitions |
| `{n,m}` | between `n` and `m` repetitions; `{n,m}?` is lazy |
| `[...]` | character class: one character from the set, e.g. `[abc]`, `[a-z0-9]` |
| `[^...]` | negated class: one character **not** in the set, e.g. `[^0-9]` |
| `()` | capturing group: groups alternation/quantifiers and saves the match |
| `(?:...)` | non-capturing group: grouping without saving |
| `\|` | alternation: left or right alternative (in BRE grep, bare `\|` is literal and `\|` alternation needs `-E`) |
| `^` | start of string (start of line with multiline flag `m`) |
| `$` | end of string (end of line with `m`; in many engines also just before a final newline) |
| `\` + char | escape: makes a metacharacter literal (`\.` `\\` `\(`) or introduces a class (`\d` `\w` `\s` `\b`) |

```python
import re
text = "Order 42: total $1,234.50"
print(re.findall(r"\d+", text))        # ['42', '1', '234', '50']
print(re.findall(r"\b\w{3}\b", text))  # three-letter words
print(re.search(r"\$[\d,]+\.\d{2}", text).group())  # the price, with groups
```

> Engine matters. POSIX basic grep (`grep`) treats `+ ? \| ( ) { }` as
> literals and needs `-E` (extended) for them; `grep -P` selects the PCRE
> engine where `\d \w \s \b` work. Python `re`, JavaScript, and Perl all use
> PCRE-like syntax where `\d \w \s` are built in. In POSIX classes, use
> `[[:digit:]]`, `[[:alpha:]]`, `[[:space:]]` instead of `\d`/`\w`/`\s`.

## 11) Math symbols ↔ programming (expanded)

| Symbol | Name / meaning | Programming equivalent |
|---|---|---|
| `∑` | summation | loop accumulator; Python `sum(...)`; C++ `std::accumulate` |
| `∏` | product | loop accumulator; Python `math.prod(...)` |
| `√x` | square root | C/C++ `sqrt(x)`; Python `math.sqrt(x)` or `x ** 0.5`; JavaScript `Math.sqrt(x)` |
| `∛x` | cube root | `x ** (1/3)` with care for negatives; C++ `std::cbrt(x)` |
| `xⁿ` | power n | Python/JS `x ** n`; C/C++/Go/Rust `pow(x, n)` / `x.pow(n)` (ints) |
| `∫` | integral | numerical quadrature loop; no direct operator in any of the six |
| `∂` | partial derivative | finite differences of a function of several variables |
| `∇` | gradient / nabla | vector of partial derivatives (concept only in code) |
| `Δ` | delta: change, discriminant, Laplacian | variable name `delta`; `b*b - 4*a*c` for the quadratic discriminant |
| `θ` | theta, an angle | variable name `theta` in radians |
| `π` | pi | C/C++ `M_PI` (with `_USE_MATH_DEFINES` on MSVC) or `std::numbers::pi` (C++20); Python `math.pi`; Go `math.Pi`; Rust `std::f64::consts::PI`; JS `Math.PI` |
| `λ` | lambda | Python `lambda x: ...`; C++ `[&](auto x){...}`; JS `(x) => ...`; Rust closure `\|x\| ...` |
| `∞` | infinity | C/C++ `INFINITY` / `std::numeric_limits<double>::infinity()`; Python `math.inf`; Go `math.Inf(1)`; Rust `f64::INFINITY`; JS `Infinity` |
| `≈` | approximately equal | `abs(a - b) < eps` (never `==` on floats to mean “close”) |
| `≠` | not equal | `!=` in all six |
| `≡` | identically equal / congruent | `===` in JavaScript for value-and-type identity; `is` in Python for object identity |
| `≤` `≥` | less-or-equal / greater-or-equal | `<=` `>=` in all six |
| `≪` `≫` | much less / much greater | manual thresholds, e.g. `a << b` is a shift in code — unrelated meaning |
| `±` | plus-minus | two cases: `x + d` and `x - d`, or a range `+/-` in a comment |
| `·` | dot product / multiplication | `*` in code; `np.dot(a, b)` / `a @ b` for vectors in Python |
| `×` | multiplication | `*` in all six |
| `÷` | division | `/` in all six (see §1 for int vs float rules) |
| `→` | maps to / tends to | `->` return type (Rust, Python annotations, C++); function `f: A → B` is `func(A) B` / `fn(A) -> B` |
| `⇒` | implies | `if` / `=>` comment shorthand; implication as a formula is `!a \|\| b` |
| `⇔` | if and only if | `(a ⇒ b) && (b ⇒ a)`; no single operator in the six |
| `↔` | bidirectional / equivalent | `&&` both directions; in code a two-way arrow is documentation only |
| `∀` | for all | loop over every element; Python `all(...)` |
| `∃` | there exists | search loop with early exit; Python `any(...)` |
| `∈` | element of | Python `x in s`; other languages: `contains` / manual search |
| `∉` | not an element of | Python `x not in s` |
| `⊆` | subset or equal | Python `a <= b` for sets; manual `a.issubset(b)` |
| `⊂` | proper subset | `a < b` for Python sets (subset and not equal) |
| `⊃` variants | superset relations | Python `a >= b` (superset), `a > b` (proper superset) |
| `∪` | union | Python sets `a \| b`; C++ set union via `std::set_union` |
| `∩` | intersection | Python sets `a & b`; C++ `std::set_intersection` |
| `∅` | empty set | Python `set()`; C++ empty `std::set`; Go `map[T]struct{}{}` idiom |
| `⊕` | XOR (exclusive or) | `^` bitwise in all six; `^^` is logical XOR in C-like boolean contexts only |
| `⊗` | tensor product | `numpy.tensordot` / `einsum`; no scalar operator |
| `⊥` | bottom / false / perpendicular | boolean `false`; in logic `⊥` is the always-false constant |
| `⊤` | top / true | boolean `true` |
| `⟂` | perpendicular / independent | dot product equals zero: `a · b == 0` |
| `°` | degrees | multiply by `π/180` to get radians (all math libraries take radians) |
| `′` | prime: arcminute, derivative | variable name like `x_prime`; in code a trailing `'` is a char literal in C-like languages |
| `″` | double prime: arcsecond, second derivative | variable name like `x_doubleprime`; two `'` characters in code |

## 12) Logic truth tables and set/bitwise laws

`A`, `B` are boolean values; `1` means true, `0` means false.

| A | B | AND `A && B` | OR `A \|\| B` | XOR `A ^ B` | NAND `!(A && B)` | NOR `!(A \|\| B)` | `A ⇒ B` |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 1 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

| A | NOT `!A` / `not A` |
|---|---|
| 0 | 1 |
| 1 | 0 |

Set and bitwise laws (same shape in set theory and in bitwise code):

| Law | Statement | Bitwise / Python set form |
|---|---|---|
| Commutative | `A ∧ B = B ∧ A`, `A ∪ B = B ∪ A` | `a & b == b & a`, `a \| b == b \| a` |
| Associative | `(A ∧ B) ∧ C = A ∧ (B ∧ C)` | `a & (b & c) == (a & b) & c` |
| Distributive | `A ∧ (B ∨ C) = (A ∧ B) ∨ (A ∧ C)` | `a & (b \| c) == (a & b) \| (a & c)` |
| Idempotent | `A ∧ A = A`, `A ∪ A = A` | `a & a == a`, `a \| a == a` |
| Identity | `A ∧ ⊤ = A`, `A ∪ ∅ = A` | `a & -1 == a`, `a \| 0 == a` (Python ints) |
| Complement | `A ∧ ¬A = ⊥`, `A ∪ ¬A = ⊤` | `a & ~a == 0`, `a \| ~a == -1` (Python) |
| Absorption | `A ∧ (A ∨ B) = A` | `a & (a \| b) == a` |
| XOR cancel | `A ⊕ A = ⊥`, `A ⊕ ⊥ = A` | `a ^ a == 0`, `a ^ 0 == a` |
| De Morgan | `¬(A ∧ B) = ¬A ∨ ¬B` | `~(a & b) == (~a) \| (~b)` |
| De Morgan (dual) | `¬(A ∨ B) = ¬A ∧ ¬B` | `~(a \| b) == (~a) & (~b)` |

## 13) Shell and terminal symbols — deep

These are POSIX shell / bash symbols. Windows PowerShell differs for some
of them; where a meaning is bash-specific it says so.

| Symbol | Meaning | Example |
|---|---|---|
| `$` | prompt for a regular user; also variable expansion prefix | `$HOME`, `${HOME}` |
| `#` | prompt for root (interactive shells); comment start in scripts | `root@host#`, `# turn off` |
| `~` | home directory | `cd ~`, `~/notes.txt` |
| `> file` | redirect stdout to `file`, truncating/creating it | `ls > out.txt` |
| `>> file` | append stdout to `file` | `echo done >> log.txt` |
| `< file` | redirect stdin from `file` | `sort < names.txt` |
| `<<EOF` | heredoc: following lines up to `EOF` become stdin | see the heredoc example below |
| `<<< word` | here-string: `word` (plus newline) becomes stdin | `grep pat <<< "$text"` |
| `2> file` | redirect stderr (fd 2) to `file`, truncating | `cmd 2> err.log` |
| `2>> file` | append stderr to `file` | `cmd 2>> err.log` |
| `&> file` | redirect stdout and stderr together (bash) | `cmd &> all.log` |
| `> file 2>&1` | send stderr to wherever stdout currently goes | order matters: this exact sequence merges both streams |
| `\|` | pipe: stdout of the left command becomes stdin of the right | `cat f \| wc -l` |
| `\|&` | pipe **both** stdout and stderr (bash) | `cmd \|& tee log` |
| `&&` | run the right command only if the left succeeded (exit 0) | `make && make test` |
| `\|\|` | run the right command only if the left failed (non-zero) | `cmd \|\| echo failed` |
| `&` | run in the background | `sleep 10 &` |
| `;` | command separator: run left, then right regardless | `cd /tmp; ls` |
| `*` | glob: any string (including empty) | `*.py`, `src/*.md` |
| `?` | glob: exactly one character | `file?.txt`, `???` |
| `[...]` | glob character class/range: one char from the set or range | `[a-z]*`, `[0-9].txt`, `[!x]*` (`!` negates) |
| `{a,b,c}` | brace expansion: comma alternatives | `echo {red,green,blue}` |
| `{1..10}` | brace expansion: numeric sequence | `mkdir photos/{01..12}` |
| `{start..end..step}` | brace expansion with step | `{1..9..2}` → `1 3 5 7 9` |
| `( ... )` | subshell grouping: runs in a child shell | `(cd /tmp; ls)` does not change your directory |
| `..` | parent directory | `cd ..` |
| `.` | current directory (as a path) | `./run.sh` |
| `./` | current-directory prefix: run a program from here | `./a.out` |
| `../` | parent-directory prefix | `../shared/lib.py` |
| `!!` | history expansion: the previous command (bash interactive) | type `!!` to rerun; `!42`, `!grep` rerun by number/prefix |
| `\` | escape the next character (literal, no special meaning) | `echo \*` prints `*`; also line continuation at end of line |
| `$?` | exit status of the last command (`0` = success) | `echo $?` |
| `$$` | PID of the current shell | `echo $$` |
| `$!` | PID of the last background job | `sleep 5 & echo $!` |
| `$#` | number of positional parameters (`$@`/`$*` count) | in scripts |
| `$@` / `$*` | all positional parameters, quoted-separately / joined | `"$@"` is the safe form in scripts |

File-descriptor redirection table (the numbers are part of the symbol):

| FD | Stream | Write it as | Typical use |
|---|---|---|---|
| 0 | stdin | `cmd < in.txt`, `cmd 0< in.txt` | feed input from a file |
| 1 | stdout | `cmd > out.txt`, `cmd 1> out.txt` | capture normal output (the default for `>`) |
| 2 | stderr | `cmd 2> err.txt` | capture errors separately from output |
| 1 and 2 | both | `cmd > both.txt 2>&1` or `cmd &> both.txt` | one combined log; `2>&1` must come **after** `>` |

```bash
cat <<'EOF' > notes.txt
Literal $HOME is not expanded when the delimiter is quoted.
Second line here.
EOF

grep -c error app.log > count.txt 2> errors.txt
make test 2>&1 | tee build.log
cd project && make && make test || echo "build failed"
ls *.py | head -5
```

## 14) Punctuation and semantics: `;` `:` `,` `.` in languages

| Symbol | C / C++ | Python | JavaScript | Go | Rust |
|---|---|---|---|---|---|
| `;` | ends a statement; also empty statement; required after `struct`/`class` bodies | separates statements on one line; normally omitted (discouraged) | ends a statement (ASI may insert it at newlines) | ends statements; compiler inserts semicolons at line ends automatically | ends statements; expressions omit it to return a value |
| `:` | label `done:`, ternary second part `?:`, bit-field width, C++ base/access list | block header `if x:`, slice `a[1:3]`, dict `{"k": v}`, annotation `x: int` | ternary second part, object key, `case`, labels | slice bounds `a[1:3]`, type switch case | type ascription `let x: i32`, struct fields, match arms context |
| `,` | separates declarators/arguments; comma operator evaluates left-to-right and yields the right value | separates items; also builds tuples (`1, 2` is `(1, 2)`) | separates arguments; comma operator also exists | separates items; **no comma operator** | separates items; **no comma operator** |
| `.` | member access; also decimal point in `3.14` | attribute access; decimal point; module qualifier | property access; decimal point | package qualifier and field access; decimal point | field/method access; range `1..3` and `1..=3` |
| `..` | ❌ (three dots `...` is variadic, §17) | ❌ two dots are not an operator | ❌ | ❌ | range (`1..4` excludes end, `1..=4` includes it) |
| `...` | variadic parameter list; C++ parameter-pack expansion | Ellipsis literal `...`; unpacking shows as `*`/`**` instead | spread/rest in arrays, objects, calls, parameters | only as the final variadic marker `args ...T` | ❌ (`..` / `..=` are the range forms) |

```python
a, b = 1, 2        # comma builds a tuple; unpacking splits it
pair = (1, 2)
x = xs[1:3]        # colon slices; step form xs[::2]
if x:              # colon opens the block; indentation does the rest
    pass
```

## 15) Comment symbols per language

| Language | Line comment | Block comment | Doc comment convention |
|---|---|---|---|
| C | `// ...` | `/* ... */` (no nesting) | `/** ... */` by convention |
| C++ | `// ...` | `/* ... */` (no nesting) | `///` or `/** */` by convention (Doxygen) |
| Python | `# ...` | none (use a string literal for block text) | docstrings `"""..."""` |
| JavaScript | `// ...` | `/* ... */` (no nesting) | `/** ... */` JSDoc |
| Go | `// ...` | `/* ... */` (no nesting) | `//` lines directly above a declaration |
| Rust | `// ...` | `/* ... */` (**nests**: `/* outer /* inner */ */`) | `///` outer doc, `//!` inner (module) doc |
| SQL | `-- ...` | `/* ... */` | — |
| HTML | — (no line form) | `<!-- ... -->` | — |
| CSS | — (no line form in classic CSS) | `/* ... */` | — |
| Shell / Bash | `# ...` | none (use `: <<'EOF'` heredoc trick) | `#` header blocks by convention |
| Lua / Haskell | `-- ...` | `--[[ ... ]]` (Lua) / `{- ... -}` (Haskell) | — |

```c
// line comment: everything after // is ignored
/* block comment
   across lines */
int x = 5; // trailing comment
```

> First-line special case: `#!/usr/bin/env python3` (the shebang) starts
> with `#` but is not a comment to the operating system — it names the
> interpreter that should run the script. Block comments do not nest in
> C, C++, JavaScript, or Go, so `/* /* */` ends at the first `*/`.
> Rust is the exception: its block comments nest.

## 16) Encoding symbols: hex, binary, octal, base64, UTF-8

| Symbol / form | Meaning | Example |
|---|---|---|
| `0x` prefix | hexadecimal literal | `0xFF` = 255; digits `0-9` then `a-f`/`A-F`; `0xff` byte = `11111111` |
| `0b` prefix | binary literal | `0b1010` = 10 (C++14, Python 3, JS ES6, Go, Rust); underscores allowed: `0b1111_1111` |
| `0o` prefix | octal literal | `0o17` = 15 (Python 3, JS ES6, Go, Rust) |
| leading `0` | legacy octal (C/C++/Go/JS sloppy heritage) | `017` = 15, `0755` file permissions; `08` is invalid octal — a classic bug |
| `0X` / `0B` / `0O` | uppercase prefix | accepted in C-like languages; style varies |
| `_` in literals | digit group separator (no numeric effect) | `1_000_000`, `0xDEAD_BEEF`, `0b1111_0000` |
| `%` + hex pair | percent-encoding in URLs | `%20` is a space, `%2F` is `/` |

Base64 (RFC 4648 standard alphabet):

| Position | Characters |
|---|---|
| values 0–25 | `A`–`Z` |
| values 26–51 | `a`–`z` |
| values 52–61 | `0`–`9` |
| value 62 | `+` (URL-safe variant: `-`) |
| value 63 | `/` (URL-safe variant: `_`) |
| padding | `=` pads the output to a multiple of 4 characters: 1 leftover input byte → `==`, 2 leftover bytes → `=` |

```text
"f"      -> "Zg=="     (1 byte  -> 2 chars + "==")
"fo"     -> "Zm8="     (2 bytes -> 3 chars + "=")
"foo"    -> "Zm9v"     (3 bytes -> 4 chars, no padding)
"foobar" -> "Zm9vYmFy"
```

| Encoding fact | Detail |
|---|---|
| UTF-8 | variable-length: ASCII characters are 1 byte (0x00–0x7F), others take 2–4 bytes; backward-compatible with ASCII, self-synchronizing |
| BOM (byte order mark) | U+FEFF written as `EF BB BF` at the start of a UTF-8 file; the text-file variety is a signature, not content. Some editors/Windows tools emit it — strip it when reading (Python: codec `utf-8-sig`) |
| UTF-16 BOM | `FF FE` (little-endian) or `FE FF` (big-endian) at file start; tells the reader the byte order |
| Hex encoding | each byte becomes two hex digits: `0xFF` byte → `"ff"`; easy to eyeball, doubles the size |
| Base64 size | output is about 4/3 the input size (plus padding), so it suits embedding binary in text/JSON/URLs |

```python
import base64
raw = b"foobar"
enc = base64.b64encode(raw)            # b'Zm9vYmFy'
url = base64.urlsafe_b64encode(raw)    # '-' and '_' instead of '+' and '/'
print(base64.b64decode(enc))           # b'foobar'
text = "héllo".encode("utf-8-sig")     # bytes start with the BOM EF BB BF
print(text.decode("utf-8-sig"))        # BOM consumed on decode
```

## 17) Language-specific symbols

### C / C++ preprocessor and beyond

| Symbol | Meaning |
|---|---|
| `#include <stdio.h>` | include a system header (angle brackets) |
| `#include "local.h"` | include a local header (quotes search the project first) |
| `#define NAME value` | object-like macro |
| `#define F(x) ((x) + 1)` | function-like macro; note the parentheses discipline |
| `#ifdef` / `#ifndef` / `#endif` | conditional inclusion / include guards |
| `#if` / `#elif` / `#else` | preprocessor conditionals on constants |
| `#` inside a macro | stringify the argument: `#x` becomes a string literal |
| `##` inside a macro | token pasting: glue two tokens into one |
| `...` | variadic macro/function arguments (`__VA_ARGS__` in macros) |
| `::` | scope resolution: `std::cout`, `Class::member` |
| `->*` / `.*` | access through a pointer-to-member (§3) |
| `<=>` | three-way comparison operator, C++20 (§1) |
| `template <typename T>` | the angle brackets `< >` form the template argument list |
| `&&` in a parameter list | rvalue reference parameter (§3) |
| `sizeof` / `alignof` | size / alignment in bytes of a type or object |

```c
#define MAX(a, b) ((a) > (b) ? (a) : (b))
#define STR(x) #x          // stringify: STR(hi) -> "hi"
#define CAT(a, b) a##b     // paste: CAT(foo, bar) -> foobar
```

### Python-specific symbols

| Symbol | Meaning |
|---|---|
| `#` | comment (§15) |
| `"""..."""` | module/class/function docstring |
| `@decorator` | apply a decorator to the function/class below it |
| `*args` / `**kwargs` | collect extra positional / keyword arguments |
| `f(*args, **kwargs)` | re-expand collected arguments at a call |
| `a, *rest = seq` | unpacking with a starred tail (or head: `*head, last = seq`) |
| `a @ b` | matrix multiplication (`__matmul__`) |
| `_` | throwaway variable name; in the REPL, the last result |
| `...` | the Ellipsis singleton; placeholder body of a stub |
| `->` | return-type annotation |
| `:=` | walrus operator, assignment expression (3.8+) |
| `\|` in annotations | union type `int \| str` (3.10+; also `X \| Y` at runtime for types) |
| `~` | bitwise NOT on ints; invert (`__invert__`) on objects |
| `//` | floor division (§1) |
| `!r` `!s` `!a` `=` | f-string conversions and debug form (§6) |

```python
def total(*nums, scale=1, **meta):
    return sum(nums) * scale

pair = (1, 2, 3)
first, *rest = pair       # first == 1, rest == [2, 3]
x: int | str = 5          # union annotation, Python 3.10+
```

### JavaScript, Go, and Rust specifics

| Symbol | Language | Meaning |
|---|---|---|
| `` ` `` backtick | JavaScript | template literal (§7) |
| `${...}` | JavaScript | interpolation / placeholder inside a template literal |
| `=>` | JavaScript | arrow function; Rust: match arm (§1) |
| `?.` / `??` / `??=` | JavaScript | optional chaining / nullish coalescing / nullish assignment (ES2020) |
| `&&=` / `\|\|=` | JavaScript | logical AND/OR assignment (ES2021) |
| `...` (spread) | JavaScript | spread into arrays/objects/calls; rest in parameters |
| `#field` | JavaScript | truly private class field/method (ES2022) |
| `:=` | Go | short variable declaration (§1) |
| `<-` | Go | channel receive (`v := <-ch`) and send (`ch <- v`); direction matters |
| `chan<- T`, `<-chan T` | Go | send-only / receive-only channel types |
| `defer` | Go | run the call when the enclosing function returns |
| `*T` / `&x` | Go | pointer type / address-of (§3) |
| `&T` / `&mut T` / `*const T` / `*mut T` | Rust | shared / mutable reference, raw const/mutable pointer (§3) |
| `->` | Rust | return type after the parameter list |
| `=>` | Rust | match arm separator |
| `::` | Rust | path separator (`std::collections::HashMap`) |
| `\|x\| x + 1` | Rust | closure parameters between pipes — looks like bitwise OR |
| `?` | Rust | error/option propagation operator, not a ternary (§1) |
| `..` / `..=` | Rust | exclusive / inclusive ranges (§14) |
| `#[derive(Debug)]` | Rust | attribute; `#` starts it |

```rust
let add_one = |x: i32| x + 1;   // closure: pipes delimit the parameter list
let opt: Option<i32> = Some(3);
fn get() -> Option<i32> {
    let v = opt?;               // ? returns early with None on failure
    Some(v + 1)
}
```

## 18) Common pitfalls

| Pitfall | Wrong mental model | Reality |
|---|---|---|
| `//` | “division everywhere” | comment in C/C++/JavaScript/Go/Rust; floor division only in Python |
| `=` vs `==` | assignment doubles as comparison | `==` compares, `=` assigns (and is an expression in C-like languages: `if (x = 5)` assigns!). Python raises instead: `if x = 5:` is a syntax error — use `:=` deliberately |
| `&` vs `&&` | interchangeable “and” | `&` is bitwise/address/reference; `&&` is short-circuit logical and returns a boolean (C-like) or an operand (Python `and`, JS `&&`) |
| `\|` vs `\|\|` | interchangeable “or” | `\|` is bitwise (or set union in Python); `\|\|` short-circuits and does not evaluate the right side when the left decides |
| `/` on integers | “always a float” | C/C++/Go/Rust: `7 / 2 == 3`; Python: `3.5`; JavaScript: `3.5`. Use `//` (Python) or explicit casting for the other meaning |
| `%` sign on negatives | one rule everywhere | C/JS/Go/Rust `%` is a remainder (sign of the dividend: `-7 % 2 == -1`); Python `%` is modulo (sign of the divisor: `1`). Floor-division this differs by language too |
| `%` formatting vs modulo | “`%d` is modulo” | in `printf`/`scanf` and old-style Python `"..." % x`, `%` starts a conversion (§4–§6); `%%` escapes it; f-strings do not use `%` at all except the `%` type |
| `*` role confusion | one meaning for `*` | multiply, dereference, pointer declaration, repetition (Python), unpacking (`*args`), wildcard (shell/regex) — position and language decide |
| `&` role confusion | one meaning for `&` | address-of, reference declaration, bitwise AND, logical AND (as `&&`), background job (shell), HTML entity start (`&amp;`) |
| JavaScript `==` | harmless equality check | loose equality coerces types: `0 == ""`, `null == undefined` are true. Use `===`/`!==` unless coercion is the point |
| Python `is` vs `==` | identity checks equality | `is` compares object identity; use `==` for values, `is None` only for the None singleton |
| Go `:=` vs Python `:=` | same walrus | Go `:=` declares variables and is a statement/declaration context; Python `:=` assigns inside an expression. Go code with `x := x + 1` redeclares or errors where Python would reuse |
| Rust `?` vs JS `?.`/`??` | “optional anything” | Rust `?` propagates `Result`/`Option` errors; JS `?.` short-circuits nullish chains; JS `??` picks a fallback only for `null`/`undefined` (not `0`/`""`/`false`) |
| C `char*` `%s` length | precision bounds the read | `%.5s` in `printf` limits *printing*; in `scanf` only a width like `%63s` bounds the *write* — and the width must leave room for `\0` |
| Shell `>` truncation | “append a little” | `>` truncates the target file immediately, even if the command then fails; use `>>` deliberately |
| `2>&1` order | either order works | `cmd > both 2>&1` merges stderr into the file; `cmd 2>&1 > both` sends stderr to the terminal. The copy happens at the moment the redirection is processed, left to right |
| Octal literals | `010` means ten | legacy leading-`0` octal: `010 == 8`, and `08` is malformed. Prefer `0o10` where supported (§16) |
| `**` on the left of unary | `-2 ** 2 == 4` | Python: `-4` (`**` binds tighter on the left); JavaScript: SyntaxError. Write `(-2) ** 2` or `-(2 ** 2)` to say what you mean |
| Comma operator surprises | commas only separate | in C/C++/JavaScript a comma expression evaluates and discards all but the last value; Go and Rust have no comma operator, they only separate |

```python
# Python traps, side by side
print(7 / 2)      # 3.5
print(7 // 2)     # 3
print(-7 % 2)     # 1  (modulo: sign of divisor)
print(-7 // 2)    # -4 (floor toward -infinity)
print(2 ** 3 ** 2)  # 512, right-associative
print(-2 ** 2)    # -4
```


