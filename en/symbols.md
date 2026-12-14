# Symbols — Cheat Sheet

> A reference for symbols in C, C++, and Python: operators, precedence, formatting, escapes, and math notation.

## 1) Operators across languages

| Symbol | C / C++ | Python | Meaning |
|---|---|---|---|
| `+` | ✅ | ✅ | addition (and string/list concatenation in Python) |
| `-` | ✅ | ✅ | subtraction |
| `*` | ✅ | ✅ | multiplication; in Python also string/list repetition |
| `/` | integer division (int) | always float division | division |
| `//` | ❌ (line comment) | ✅ | floor division |
| `%` | ✅ | ✅ | remainder |
| `**` | ❌ | ✅ | exponentiation |
| `++` / `--` | ✅ | ❌ | increment/decrement |
| `+= -= *= /=` | ✅ | ✅ | compound assignment |
| `== !=` | ✅ | ✅ | equality/inequality |
| `< <= > >=` | ✅ | ✅ | comparison |
| `&&` / `\|\|` / `!` | ✅ | ❌ | logical (C/C++) |
| `and` / `or` / `not` | ❌ | ✅ | logical (Python) |
| `& \| ^ ~` | ✅ | ✅ | bitwise |
| `<< >>` | ✅ | ✅ | bit shift |
| `?:` | ✅ | ❌ | ternary conditional |
| `a if c else b` | ❌ | ✅ | conditional expression |
| `,` | separator/operator | separator | comma |
| `;` | statement terminator | statement separator (rare) | semicolon |
| `:` | label / bitfield | block start / slice | colon |
| `->` | member pointer | function return (type hint) | arrow |
| `.` | member | member/module | dot |
| `::` | C++ scope | ❌ | scope |
| `#` | preprocessor | comment | hash |
| `@` | ❌ | decorator / matrix multiplication | at |
| `:=` | ❌ | walrus (assignment expression) | assignment inside an expression |

> In C++ `//` is a line comment, and in Python `#` is a line comment.

## 2) Operator precedence

### C / C++ (highest to lowest)

| # | Operators |
|---|---|
| 1 | `::` |
| 2 | `()` `[]` `.` `->` `++` `--` (postfix) |
| 3 | `!` `~` `+` `-` `*` `&` `++` `--` `sizeof` `(cast)` |
| 4 | `.*` `->*` (C++) |
| 5 | `*` `/` `%` |
| 6 | `+` `-` |
| 7 | `<<` `>>` |
| 8 | `<` `<=` `>` `>=` |
| 9 | `==` `!=` |
| 10 | `&` |
| 11 | `^` |
| 12 | `\|` |
| 13 | `&&` |
| 14 | `\|\|` |
| 15 | `?:` |
| 16 | `=` and its compounds |
| 17 | `,` |

### Python (highest to lowest)

| # | Operators |
|---|---|
| 1 | `()` `[]` `{}` `.` |
| 2 | `await` |
| 3 | `**` |
| 4 | `+x` `-x` `~x` |
| 5 | `*` `@` `/` `//` `%` |
| 6 | `+` `-` |
| 7 | `<<` `>>` |
| 8 | `&` |
| 9 | `^` |
| 10 | `\|` |
| 11 | comparisons: `in` `not in` `is` `is not` `<` `<=` `>` `>=` `!=` `==` |
| 12 | `not` |
| 13 | `and` |
| 14 | `or` |
| 15 | `if … else` |
| 16 | `lambda` |

> `:=` has low precedence and is best wrapped in parentheses: `if (n := len(s)) > 3:`.

## 3) Pointer and reference symbols

| Symbol | Meaning | Example |
|---|---|---|
| `&x` | address of a variable | `int *p = &x;` |
| `*p` | dereference | `*p = 5;` |
| `p->m` | member through a pointer | `p->age` |
| `p.m` | direct member | `obj.age` |
| `T*` | pointer to T | `char *s` |
| `T&` | reference (C++) | `int &r = x` |
| `T&&` | rvalue reference (C++) | move |
| `int (*f)(int)` | function pointer | |
| `&` | reference in C++ | `void f(int& x)` |

> In C++ `&` after the type = reference, and before the variable = address.

## 4) Formatting symbols — printf

| Symbol | Type | Example |
|---|---|---|
| `%d` `%i` | int | `printf("%d", 42)` |
| `%u` | unsigned | |
| `%ld` `%lld` | long / long long | |
| `%zu` | size_t | |
| `%x` `%X` | hex | `ff` / `FF` |
| `%o` | octal | |
| `%f` `%e` `%g` | float/double | `%f` defaults to six decimal places |
| `%c` | char | |
| `%s` | string | |
| `%p` | pointer | |
| `%%` | percent sign | |
| `%5d` | width 5 | |
| `%-5d` | left align | |
| `%05d` | leading zeros | |
| `%.2f` | two decimal places | |
| `%*d` | width from an argument | `printf("%*d", w, n)` |

## 5) Formatting symbols — Python f-strings

| Format | Result |
|---|---|
| `f"{x}"` | default string |
| `f"{x:03d}"` | `007` |
| `f"{x:>8}"` | right align |
| `f"{x:<8}"` | left align |
| `f"{x:^8}"` | center align |
| `f"{x:,}"` | thousands separators |
| `f"{x:.2f}"` | two decimal places |
| `f"{x:e}"` | scientific notation |
| `f"{x:%}"` | percentage |
| `f"{x:b}"` | binary |
| `f"{x:o}"` | octal |
| `f"{x:x}"` / `X` | hexadecimal |
| `f"{x!r}"` | repr |
| `f"{x=}"` | `x=42` |

## 6) Escape sequences (Strings)

| Symbol | Meaning |
|---|---|
| `\n` | newline |
| `\t` | Tab |
| `\r` | carriage return |
| `\\` | backslash |
| `\'` `\"` | quote mark |
| `\0` | NUL (C string terminator) |
| `\x41` | hex byte (`A`) |
| `\u0041` | Unicode (`A`) |
| `\N{SNOWMAN}` | by name (Python) |
| `\a` `\b` `\f` `\v` | bell/backspace/… |

Raw strings:

```python
path = r"C:\temp\new"      # no escape interpretation
```

## 7) C-specific symbols

| Symbol | Meaning |
|---|---|
| `#include` | include a header |
| `#define` | macro |
| `#ifdef` / `#ifndef` / `#endif` | preprocessor conditionals |
| `##` | token pasting in a macro |
| `#` | stringify a macro argument |
| `...` | variadic arguments |
| `?:` | ternary conditional |
| `sizeof` | size in bytes |
| `->` | member through a pointer |

## 8) Python-specific symbols

| Symbol | Meaning |
|---|---|
| `#` | comment |
| `"""..."""` | multi-line string / docstring |
| `:` | block start or slice |
| `;` | statement separator (discouraged) |
| `@decorator` | decorator |
| `*args` | variable positional arguments |
| `**kwargs` | variable keyword arguments |
| `*a, b = ...` | unpacking |
| `_` | ignored variable / last result in the REPL |
| `...` | Ellipsis / placeholder |
| `->` | return type |
| `:=` | walrus |
| `|` | union of types (3.10+) |

## 9) Math symbols ↔ programming

| Symbol | Meaning | C / C++ | Python |
|---|---|---|---|
| `∑` | sum | loop / `accumulate` | `sum()` |
| `∏` | product | loop | `math.prod()` |
| `√x` | square root | `sqrt(x)` | `x ** 0.5` or `math.sqrt` |
| `xⁿ` | power | `pow(x,n)` | `x ** n` |
| `≠` | not equal | `!=` | `!=` |
| `≤` `≥` | less/greater than or equal | `<=` `>=` | `<=` `>=` |
| `∈` | belongs to | manual search | `x in s` |
| `∪` `∩` | union/intersection | — | `\|` / `&` for sets |
| `∅` | empty set | — | `set()` |
| `∞` | infinity | `INFINITY` | `math.inf` |
| `π` | pi | `M_PI` | `math.pi` |
| `λ` | lambda | C++ lambda | `lambda` |
| `→` | leads to | `->` | `->` |
| `⇒` | implies | comment | comment |
| `∀` `∃` | for all/there exists | loop/search | `all()` / `any()` |
| `∂` | partial derivative | — | — |
| `∫` | integral | — | — |
| `±` | plus/minus | `+/-` | `+/-` |
| `×` `÷` | multiply/divide | `*` `/` | `*` `/` |
| `⊕` | XOR | `^` | `^` |

## 10) Common terminal symbols

| Symbol | Meaning |
|---|---|
| `$` | regular user prompt |
| `#` | root prompt |
| `~` | home directory |
| `>` `>>` | redirect / append |
| `\|` | pipe |
| `&` | run in the background |
| `&&` `\|\|` | conditional chaining |
| `*` `?` | wildcards |
| `..` | parent directory |
| `./` | current directory |
| `;` | command separator |
| `!!` | last command (bash) |
