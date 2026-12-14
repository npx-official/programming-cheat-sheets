# C — Cheat Sheet

> C17 (ISO/IEC 9899:2018), C23 additions marked · GCC/Clang on Linux x86-64 (LP64).

## 1) Overview

C is a small, compiled, statically typed, imperative language with manual memory management. It is close to the machine and deliberately unsafe: no bounds checks, no null checks, no lifetime checks. Undefined behavior (UB) is part of the contract — the standard says nothing about what happens.

| Property | C |
|---|---|
| Paradigm | procedural, imperative, data-oriented |
| Typing | static, weak (implicit conversions), unsafe |
| Memory | manual (`malloc`/`free`), raw pointers |
| Execution | ahead-of-time native code, one `main` |
| Modules | translation units + headers, no namespaces |
| OOP | none — `struct` + free functions |
| Generics | none — `void *`, macros, `_Generic` |
| Errors | return codes + `errno`, `goto` cleanup |
| Runtime | none: no GC, no exceptions, no reflection |

Used for OS kernels, firmware, language runtimes, databases, codecs, drivers, CLI tools, and shared libraries consumed by every other language.

## 2) Standards and Versions

| Standard | Year | `__STDC_VERSION__` | Highlights |
|---|---|---|---|
| C89/C90 | 1990 | not defined | original: prototypes, `void *`, `<stdio.h>` |
| C95 | 1995 | `199512L` | wide characters, digraphs |
| C99 | 1999 | `199901L` | `//`, `long long`, VLAs, `<stdint.h>`, `<stdbool.h>`, designated initializers, compound literals, `restrict`, `inline`, flexible array members, `snprintf` |
| C11 | 2011 | `201112L` | `_Atomic` + `<stdatomic.h>`, `<threads.h>`, `_Generic`, `_Static_assert`, `_Alignas`/`_Alignof`, anonymous structs/unions, `aligned_alloc`, `gets` removed |
| C17 | 2018 | `201710L` | bug fixes and clarifications only |
| C23 | 2024 | `202311L` | `nullptr`, `bool`/`true`/`false`, `constexpr`, `auto` inference, `typeof`, `static_assert`, `alignas`/`alignof`, `thread_local`, `[[attributes]]`, `#embed`, `#elifdef`, `0b` literals, digit separators, `_BitInt(N)`, `strdup`, `char8_t` |

C17 is the safest portable default. C23 is supported by GCC 13+ and Clang 18+ (`-std=c23` in GCC 14+, `-std=gnu23` elsewhere). C2y is the next revision, in progress.

## 3) Install and Toolchain

```bash
sudo apt install build-essential gdb valgrind clang cmake pkg-config   # Debian/Ubuntu
sudo dnf group install "Development Tools"                             # Fedora
sudo pacman -S base-devel gdb valgrind clang cmake pkgconf             # Arch
xcode-select --install && brew install gcc cmake pkg-config            # macOS

cc --version        # cc is normally a symlink to gcc or clang
gcc --version
clang --version
```

C has **no REPL and no package manager**:

| Need | Tool |
|---|---|
| Quick scratch run | `tcc -run file.c` (TinyCC), Compiler Explorer |
| Dependencies | system packages, Conan, vcpkg, Meson wraps |
| Project init | write `Makefile` / `CMakeLists.txt`; `meson init` |
| Format | `clang-format -i *.c *.h` (`.clang-format`) |
| Lint | `clang-tidy *.c -- -std=c17`, `cppcheck --enable=all .` |
| Static analysis | `gcc -fanalyzer`, `scan-build make` |

```bash
mkdir hello && cd hello
printf '#include <stdio.h>\nint main(void){puts("hello");return 0;}\n' > main.c
cc -std=c17 -Wall -Wextra -O2 main.c -o hello && ./hello
```

## 4) Program Structure, Comments, Keywords

A program is one or more **translation units** (`.c` files) compiled separately and linked. Exactly one defines `main`.

```c
#include <stdio.h>       /* preprocessor: paste declarations */
#include "local.h"       /* quotes: current directory first */

#define MAX 100          /* object-like macro */

static int helper(int);  /* internal linkage: this TU only */

int main(int argc, char **argv) {
    (void)argv;              /* silence unused-parameter warnings */
    printf("%d\n", helper(MAX));
    return 0;                /* C99+: falling off main returns 0 too */
}
```

- Comments: `/* ... */` (does not nest) and `// ...` (C99).
- Identifiers: `[A-Za-z_][A-Za-z0-9_]*`, case-sensitive; the first 31 characters are significant (C99 guarantee). Leading `_` + uppercase, or any `__`, is reserved for the implementation.
- `main` forms: `int main(void)`, `int main(int argc, char **argv)`. Use `exit(EXIT_SUCCESS)` / `exit(EXIT_FAILURE)`; `atexit(fn)` runs on normal exit (not on `_Exit`, `abort`, or a signal).

| Standard | Added keywords |
|---|---|
| C89 | `auto break case char const continue default do double else enum extern float for goto if int long register return short signed sizeof static struct switch typedef union unsigned void volatile while` |
| C99 | `inline restrict _Bool _Complex _Imaginary` |
| C11 | `_Alignas _Alignof _Atomic _Generic _Noreturn _Static_assert _Thread_local` |
| C23 | `alignas alignof bool constexpr false nullptr static_assert thread_local true typeof typeof_unqual _BitInt _Decimal32 _Decimal64 _Decimal128` |

## 5) Preprocessor

Textual substitution before parsing; it knows nothing about types or scope.

```c
#include <stdio.h>        /* system paths: -I dirs, /usr/include */
#include "config.h"       /* current directory first, then -I paths */
#include_next <stdio.h>    /* GCC/Clang: continue after this directory */

#define BUFFER_SIZE 4096
#define SQUARE(x) ((x) * (x))            /* parentheses mandatory */
#define MAX(a, b) ((a) > (b) ? (a) : (b))
#define ARRAY_LEN(a) (sizeof(a) / sizeof((a)[0]))
```

- Function-like macros evaluate arguments every time they appear: `SQUARE(i++)` increments twice. Prefer `static inline`.
- No semicolon in the definition; the caller supplies it.
- Multi-statement macros need `do { ... } while (0)`:

```c
#define LOG(fmt, ...) do { \
    fprintf(stderr, "[%s:%d] " fmt "\n", __FILE__, __LINE__, __VA_ARGS__); \
} while (0)
```

```c
#define STR(x) #x                  /* stringize: STR(42) -> "42" */
#define XSTR(x) STR(x)             /* expand the argument first */
#define CAT(a, b) a##b             /* paste: CAT(foo, 1) -> foo1 */
#define LOG2(fmt, ...) fprintf(stderr, fmt "\n" __VA_OPT__(,) __VA_ARGS__) /* C23 */
#define LOG3(fmt, ...) fprintf(stderr, fmt "\n", ##__VA_ARGS__)            /* GNU */
```

`#` and `##` work only in function-like macros; `#` must precede a parameter, `##` cannot be first or last.

```c
#if defined(_WIN32)
#  define PATH_SEP '\\'
#elif defined(__linux__)
#  define PATH_SEP '/'
#else
#  error "unsupported platform"
#endif

#ifndef CONFIG_H
#define CONFIG_H
/* header body */
#endif

#ifdef NDEBUG
#  define ASSERT(x) ((void)0)
#else
#  define ASSERT(x) ((x) ? (void)0 : abort())
#endif
```

C23 adds `#elifdef NAME`, `#elifndef NAME`, and standardizes `#warning`. `defined(X)` is the only operator allowed in `#if`.

| Macro | Meaning |
|---|---|
| `__STDC__`, `__STDC_VERSION__` | conformance flag; `199901L`, `201112L`, `201710L`, `202311L` |
| `__STDC_HOSTED__` | `1` for a hosted implementation |
| `__FILE__`, `__LINE__` | current file and line |
| `__DATE__`, `__TIME__` | compile timestamp (breaks reproducible builds) |
| `__func__` | current function name (a `static const char[]`, not a macro) |
| `__GNUC__`, `__clang__`, `__x86_64__` | compiler / architecture detection |
| `NDEBUG` | defined ⇒ `assert` compiles to nothing |
| `__has_include(<x.h>)` | C23 / extension: header availability |

X-macros keep parallel tables in sync:

```c
#define COLORS(X) X(RED, 0xFF0000) X(GREEN, 0x00FF00) X(BLUE, 0x0000FF)
#define AS_ENUM(name, value) COLOR_##name,
enum Color { COLORS(AS_ENUM) COLOR_COUNT };
#define AS_NAME(name, value) [COLOR_##name] = #name,
static const char *const color_names[] = { COLORS(AS_NAME) };
```

| Pitfall | Bad | Good |
|---|---|---|
| Missing parentheses | `#define DOUBLE(x) x*2` → `DOUBLE(a+1)` = `a+1*2` | `((x)*2)` |
| Double evaluation | `MAX(i++, j++)` | `static inline int max(int a, int b)` |
| No statement wrapper | `#define INIT() a=1; b=2;` breaks `if` | `do { a=1; b=2; } while (0)` |
| Comma in argument | `MIN((struct P){1,2}, q)` splits args | wrap the argument in parentheses |
| Name shadowing | `#define len 10` then `int len;` | `const size_t len = 10;` |

Macros are not type-checked, are invisible to debuggers, and leak into every includer. Prefer `enum`, `static const`, and `static inline` except for conditional compilation and token pasting.

## 6) Types and Literals

Sizes are LP64 (Linux/macOS 64-bit). The standard guarantees only minimums: `char` = 1 byte, `short` ≥ 2, `int` ≥ 2, `long` ≥ 4, `long long` ≥ 8.

| Type | Bytes | Range (typical) | Notes |
|---|---|---|---|
| `_Bool` / `bool` | 1 | 0 or 1 | `<stdbool.h>`; keyword in C23 |
| `char` | 1 | -128…127 or 0…255 | signedness is implementation-defined |
| `unsigned char` | 1 | 0…255 | the byte type |
| `short` / `unsigned short` | 2 | ±32 767 / 0…65 535 | |
| `int` / `unsigned` | 4 | ±2.1e9 / 0…4.29e9 | usually 32-bit |
| `long` / `unsigned long` | 8 | ±9.22e18 | 4 bytes on 32-bit Windows |
| `long long` | 8 | ±9.22e18 | at least 64-bit |
| `float` / `double` | 4 / 8 | ~7 / ~15 digits | IEEE-754 binary32 / binary64 |
| `long double` | 16 | ~18 digits | x87 80-bit extended on x86-64 |
| `size_t` | 8 | 0…`SIZE_MAX` | `sizeof`, array sizes |
| `ptrdiff_t` | 8 | ± | pointer subtraction |
| `intptr_t` / `uintptr_t` | 8 | holds a pointer | `<stdint.h>` |
| `ssize_t` | 8 | ± | POSIX `read`/`write` result |

```c
#include <stdint.h>
#include <inttypes.h>
int8_t a = INT8_MIN;              /* -128 */
uint32_t b = UINT32_MAX;          /* 4294967295 */
int64_t c = INT64_C(9000000000);
printf("%" PRId64 " %zu %td\n", c, sizeof(int), (ptrdiff_t)(p - q));
```

```c
int d = 42, oct = 052, hex = 0x2A, bin = 0b101010;  /* 0b: C23 */
long l = 42L;  unsigned long long u = 42ULL;  float g = 1.5f;
double f = 1.5e3, h = 0x1.8p1;                      /* hex float: 3.0 */
char ch = 'A', nl = '\n', zero = '\0';
const char *s = "hello" " " "world";                 /* concatenated */
```

Escapes: `\n \t \r \0 \\ \' \" \a \b \f \v \xHH \ooo \uXXXX \UXXXXXXXX`. `'\0'` terminates strings; `'0'` is 48. Plain `char` strings are bytes (UTF-8 on Linux); `L"..."` is `wchar_t[]` (4 bytes on Linux, 2 on Windows), `u"..."` is `char16_t[]`, `U"..."` is `char32_t[]`, `u8"..."` is UTF-8 (`char8_t[]` in C23).

- Integer promotion: types narrower than `int` promote to `int` in arithmetic.
- Usual arithmetic conversions pick a common type (`int` → `unsigned` → `long` → `unsigned long` → `long long` → … → floating). Mixing signed and unsigned is a classic bug.
- Casts are unchecked: `(uint8_t)x` truncates, `(int)ptr` is implementation-defined, `(double)big_int` may lose precision.
- `(void)expr` discards a value. `void *` converts implicitly to any object pointer type (unlike C++).

## 7) Variables, Constants, Storage Classes, Qualifiers

```c
int g;                 /* file scope, external linkage, zero-initialized */
static int s;          /* file scope, internal linkage, zero-initialized */
extern int e;          /* declaration: defined in another TU */
const int k = 42;      /* read-only object, still external linkage */

void f(void) {
    int local = 1;          /* automatic storage, indeterminate value */
    static int calls;       /* static duration, initialized once to 0 */
    register int r = 2;     /* hint only; cannot take its address */
    _Thread_local int tls;  /* one instance per thread (C11) */
}
```

| Storage class | Scope | Lifetime | Linkage | Init |
|---|---|---|---|---|
| `auto` (default) | block | block | none | indeterminate |
| `register` | block | block | none | indeterminate |
| `static` (block) | block | program | none | zero |
| `static` (file) | file | program | internal | zero |
| `extern` | file/block | program | external | zero (definition) |
| `_Thread_local` | file/block | thread | as declared | zero |

- `const` means "not modified through this name"; it is **not** a compile-time constant (`const int n = 10; int a[n];` is a VLA). Use `#define`, `enum`, or C23 `constexpr int n = 10;`.
- `volatile` forces every access to memory: memory-mapped registers and signal flags. It gives no atomicity and no inter-thread ordering.
- `restrict` (C99) promises no aliasing through that pointer; violating it is UB.
- `_Atomic` (C11) gives atomic load/store/RMW.
- Shadowing is legal and silent; `-Wshadow` warns.

## 8) Operators and Precedence

| # | Operators | Associativity |
|---|---|---|
| 1 | `() [] -> .` postfix `++ --` | left |
| 2 | `! ~ ++ -- + - * & (type) sizeof` (prefix) | right |
| 3 | `* / %` | left |
| 4 | `+ -` | left |
| 5 | `<< >>` | left |
| 6 | `< <= > >=` | left |
| 7 | `== !=` | left |
| 8 | `&` | left |
| 9 | `^` | left |
| 10 | `\|` | left |
| 11 | `&&` | left |
| 12 | `\|\|` | left |
| 13 | `?:` | right |
| 14 | `= += -= *= /= %= &= \|= ^= <<= >>=` | right |
| 15 | `,` | left |

`*p++` is `*(p++)`; `*p++ = *q++` copies then advances both. Casts bind tighter than `*`; `sizeof` binds tighter than `*`, but `sizeof *p` is fine. Add parentheses when in doubt. Integer division truncates toward zero and `%` follows the dividend's sign.

```c
x |=  (1u << n);        /* set bit n */
x &= ~(1u << n);        /* clear bit n */
x ^=  (1u << n);        /* toggle bit n */
x & (x - 1)             /* clear lowest set bit (x != 0) */
x & -x                  /* isolate lowest set bit */
(x & (x - 1)) == 0      /* power of two (x != 0) */
__builtin_popcount(x)   /* GCC/Clang population count */
```

Shifting by `>= width` or a negative count is UB; left-shifting a negative value is UB. Use unsigned types for bit work. Division by zero is UB, and `INT_MIN / -1` overflows.

## 9) Pointers in Depth

A pointer is an address plus a type that tells the compiler how to interpret the pointee. On x86-64 every object pointer is 8 bytes. Stack grows down, heap grows up, globals live in `.data`/`.bss`, literals in `.rodata`, code in `.text`.

```c
int a[5] = {10, 20, 30, 40, 50};
int *p = a;          /* &a[0] */
p + 2 == &a[2];      /* scaled by sizeof(int) */
*(p + 2) == a[2];    /* p[2] is defined as *(p + 2) */
p[2] == 2[p];        /* commutative, legal, unreadable */

int *end = a + 5;    /* one past the last element: form it, never dereference */
ptrdiff_t n = end - a;   /* 5 */
```

- Arithmetic is defined only inside one array object (plus one-past-the-end); comparing pointers from different objects is UB.
- `p++` advances `sizeof *p` bytes; `(char *)p + 1` advances exactly one byte.
- `void *` arithmetic is a GNU extension; portable code casts to `char *`.
- Dereferencing NULL, a dangling, or a misaligned pointer is UB.

| | `int a[10]` | `int *p` |
|---|---|---|
| `sizeof` | 40 | 8 |
| assignable | no | yes |
| `&a` type | `int (*)[10]` | `int **` |
| function parameter | becomes `int *` | `int *` |

An array is **not** a pointer; it decays to a pointer to its first element in almost every expression — except `sizeof`, `_Alignof`, `&`, and string-literal initialization.

```c
int x = 1, *p = &x, **pp = &p;   /* **pp == 1 */
int m[3][4];
int (*row)[4] = m;               /* pointer to array of 4 ints */
int *flat[4];                    /* array of 4 pointers */

typedef int (*binop)(int, int);
static int add(int a, int b) { return a + b; }
static int apply(binop op, int a, int b) { return op(a, b); }
binop ops[] = { add, apply };    /* function pointers in a table */
```

`int (*f)(int)` is a pointer to function; `int *f(int)` is a function returning `int *`. Read declarations right to left. A function name decays to a pointer; `&f` and `f` are the same. Calling through the wrong function type is UB.

```c
const int *p1;        /* pointer to const int: *p1 = 5 is an error */
int *const p2;        /* const pointer: p2 = &y is an error */
const int *const p3;  /* both */
```

Read right to left: `p3` is a const pointer to const int.

`NULL` may be an integer constant of type `int`, which breaks `_Generic` and variadic calls. C23 adds `nullptr` of type `nullptr_t`: it converts to any pointer type (and `bool`), never to an integer. Use `nullptr` in C23, `NULL` otherwise; test with `if (!p)`.

Strict aliasing: the compiler assumes pointers of different types do not alias, so `*(uint32_t *)&f` is UB. Use `memcpy(&bits, &f, sizeof bits)`, a `union` (allowed in C), or `-fno-strict-aliasing`. `char *` may alias anything.

## 10) Arrays, Structs, Unions, Bitfields

```c
int a[5] = {1, 2, 3};              /* rest zero-initialized */
int b[] = {1, 2, 3};               /* size inferred: 3 */
int c[2][3] = {{1,2,3}, {4,5,6}};
char grid[3][4] = {"abc", "def"};  /* each row NUL-padded */
size_t n = sizeof a / sizeof a[0]; /* only for real arrays */

int vla[n];                        /* C99 VLA: stack, optional in C11 */
int *heap = malloc(n * sizeof *heap);
```

VLAs live on the stack and a large `n` crashes; C11 made them optional (`__STDC_NO_VLA__`). Prefer `malloc`.

```c
struct Point { int x, y; };

struct Point p = { .y = 2, .x = 1 };     /* designated initializer (C99) */
struct Point q = {0};                    /* all zero */
struct Point r = p;                      /* member-wise copy, padding included */
struct Point *pp = &p;
pp->x = 10;                              /* (*pp).x */
```

- Struct assignment copies the whole object, padding included; `memcmp` on structs is unreliable.
- Pass large structs by `const struct S *`; return small ones by value.
- Members are laid out in declaration order with alignment padding; reorder largest-first to shrink the struct. `offsetof(struct S, member)` gives byte offsets.
- Anonymous struct/union members (C11) let `v.x` and `v.v[0]` name the same storage.

```c
union Value { int i; double d; char bytes[8]; };
union Value u = { .i = 42 };   /* one member active at a time */
u.d = 3.14;                    /* now i is invalid */

enum Kind { K_INT, K_DOUBLE };
struct Number { enum Kind kind; union { int i; double d; } as; };  /* tagged union */
```

Reading a union member other than the last one written is implementation-defined (well-defined for a common initial sequence of structs).

```c
struct Flags {
    unsigned ready : 1;
    unsigned mode  : 3;   /* 0..7 */
    unsigned       : 4;   /* unnamed padding */
    unsigned error : 1;
};
```

Bitfield layout, order, and straddling are implementation-defined: never use them for wire formats or files. You cannot take the address of a bitfield.

```c
struct Str { size_t len; char data[]; };   /* flexible array member: last member */

struct Str *make(const char *s) {
    size_t n = strlen(s);
    struct Str *p = malloc(sizeof *p + n + 1);
    if (!p) return NULL;
    p->len = n;
    memcpy(p->data, s, n + 1);
    return p;
}
```

`sizeof(struct Str)` excludes `data`; allocate `sizeof *p + n * sizeof p->data[0]`. Such a struct cannot be an array element or a member of another struct.

Compound literals (C99): `(struct Point){1, 2}`, `(int[]){1,2,3}`. At file scope they have static duration; inside a function they live until the end of the block — never return a pointer to one.

## 11) Strings and `<string.h>`

C has no string type: a string is a `char` array terminated by `'\0'`, and its length is recomputed by scanning.

```c
char a[] = "hello";       /* writable array, 6 bytes */
char *b = "hello";        /* literal: do NOT modify (UB) */
const char *c = "hello";  /* correct type for a literal */
strlen(a);                /* 5, excludes the terminator */
sizeof a;                 /* 6, includes it */
```

| Function | Does | Trap |
|---|---|---|
| `strlen(s)` | length | O(n); UB if not terminated |
| `strcpy(d, s)` | copy | no bounds check |
| `strncpy(d, s, n)` | copy at most `n` | no NUL when `strlen(s) >= n`; zero-pads |
| `strcat(d, s)` | append | no bounds check |
| `strncat(d, s, n)` | append at most `n` chars | `n` is remaining chars, not buffer size |
| `strcmp(a, b)` / `strncmp` | compare | `<0`, `0`, `>0`; not locale-aware |
| `strchr(s, c)` / `strrchr` | first / last occurrence | `NULL` if absent |
| `strstr(hay, needle)` | substring | O(n·m) |
| `strtok(s, delim)` | split | modifies input, not reentrant; use `strtok_r` |
| `strspn` / `strcspn` / `strpbrk` | span / first char from set | |
| `memcpy(d, s, n)` | copy bytes | UB on overlap; use `memmove` |
| `memmove(d, s, n)` | overlap-safe copy | |
| `memcmp(a, b, n)` | compare bytes | not for structs with padding |
| `memset(p, c, n)` | fill bytes | `c` converts to `unsigned char` |
| `memchr(s, c, n)` | find byte | |
| `strerror(errnum)` | error text | not thread-safe; `strerror_r` |
| `strdup(s)` | malloc + copy | POSIX, standardized in C23; caller frees |

```c
snprintf(dst, sizeof dst, "%s", src);              /* copy, always terminated */

size_t used = strlen(dst);
snprintf(dst + used, sizeof dst - used, "%s", src); /* append */

int copy_str(char *dst, size_t cap, const char *src) {  /* explicit check */
    size_t n = strlen(src);
    if (n + 1 > cap) return -1;
    memcpy(dst, src, n + 1);
    return 0;
}
```

Never use `gets` (removed in C11), `sprintf`, `strcpy`, or `strcat` on untrusted input. `strncpy` is not a safe `strcpy`; it is a fixed-width field filler.

```c
char buf[64];
int n = snprintf(buf, sizeof buf, "%s=%d", key, value);
if (n < 0) { /* encoding error */ }
if ((size_t)n >= sizeof buf) { /* truncated: need n + 1 bytes */ }

int need = snprintf(NULL, 0, "%d-%s", id, name);   /* sizing pass */
char *s = malloc((size_t)need + 1);
if (s) snprintf(s, (size_t)need + 1, "%d-%s", id, name);
```

A growable buffer:

```c
struct Buf { char *data; size_t len, cap; };

int buf_append(struct Buf *b, const char *s) {
    size_t n = strlen(s);
    if (b->len + n + 1 > b->cap) {
        size_t cap = b->cap ? b->cap : 64;
        while (cap < b->len + n + 1) cap *= 2;
        char *p = realloc(b->data, cap);
        if (!p) return -1;
        b->data = p; b->cap = cap;
    }
    memcpy(b->data + b->len, s, n + 1);
    b->len += n;
    return 0;
}
```

Unicode: UTF-8 is the norm on Linux; `char` holds one byte, a code point takes 1–4 bytes, `strlen` counts bytes. `mbrtowc`/`wcrtomb` convert using the current locale (`setlocale(LC_ALL, "")`). `wchar_t` is 4 bytes on Linux, 2 on Windows — never write it to files. There is no regex in the C standard library; POSIX `<regex.h>` (`regcomp`/`regexec`) or PCRE2 covers that.

## 12) Control Flow

```c
if (x > 0) { } else if (x == 0) { } else { }

for (int i = 0; i < n; i++) { }   /* declaration in for: C99 */
while (cond) { }
do { } while (cond);               /* runs at least once */

switch (x) {
    case 1:
    case 2:          /* intentional fallthrough */
        f();
        break;
    case 3: { int tmp = 0; break; }
    default:
        break;
}
```

- `break` leaves the innermost loop or `switch`; `continue` jumps to the next iteration.
- No labeled breaks, no `for...in`. Use `goto` for a single cleanup exit:

```c
int rc = -1;
FILE *f = fopen(path, "r");
if (!f) goto out;
char *buf = malloc(n);
if (!buf) goto out_file;
if (read_all(f, buf, n) < 0) goto out_buf;
rc = 0;
out_buf: free(buf);
out_file: fclose(f);
out: return rc;
```

`goto` cannot jump into a block, over a VLA declaration, or past a variably modified initialization. It is the idiomatic C cleanup mechanism (used heavily in the Linux kernel).

- `switch` works on integers only; `case` labels are integer constant expressions, duplicates are errors.
- `-Wimplicit-fallthrough` catches missing `break`; `[[fallthrough]];` (C23) documents intent.
- GCC's `case 1 ... 5:` range is not portable.

## 13) Functions

```c
static int add(int a, int b);                  /* prototype */
int add(int a, int b) { return a + b; }         /* definition */

void swap(int *a, int *b) { int t = *a; *a = *b; *b = t; }

void print_all(const int *arr, size_t n);       /* array decays: pass the size */
int *make_array(size_t n);
```

- All arguments are passed by value; pass a pointer to mutate the caller's object.
- No default/named arguments, no overloading: use distinct names (`print_int`, `print_str`) or `_Generic`.
- No closures. Pass a `void *ctx` with a callback:

```c
typedef void (*visit_fn)(void *ctx, int value);
void for_each(int *a, size_t n, visit_fn fn, void *ctx) {
    for (size_t i = 0; i < n; i++) fn(ctx, a[i]);
}
```

```c
#include <stdarg.h>
int sum(int count, ...) {
    va_list ap;
    va_start(ap, count);
    int total = 0;
    for (int i = 0; i < count; i++) total += va_arg(ap, int);
    va_end(ap);
    return total;
}
```

`va_arg` must use the promoted type (`float` → `double`, `short` → `int`). The callee cannot know the count — pass it or a sentinel, as `printf` does with its format. Use `va_copy` to traverse twice.

- `static inline` in a header: internal-linkage fast path, no multiple-definition errors.
- `_Noreturn` / `[[noreturn]]` (C23) marks functions that never return (`exit`, `abort`, `longjmp`).
- Recursion consumes stack (typically 8 MB total); convert deep recursion to a loop.
- `int f();` declares unspecified parameters and disables checking — write `(void)` for no arguments.

## 14) Translation Units, Headers, Linkage

```text
project/
├── include/mylib.h      # public declarations
├── src/mylib.c          # definitions
├── src/main.c
├── tests/test_mylib.c
├── Makefile
└── CMakeLists.txt
```

A translation unit is one `.c` file after preprocessing. Each TU compiles to an object file; the linker resolves symbols across them.

```c
/* mylib.h */
#ifndef MYLIB_H
#define MYLIB_H
#include <stddef.h>

typedef struct mylib mylib;              /* opaque type */
extern int mylib_debug;                  /* declaration, defined in mylib.c */
mylib *mylib_new(size_t cap);
void   mylib_free(mylib *m);
int    mylib_push(mylib *m, int v);

static inline int mylib_clamp(int v, int lo, int hi) {
    return v < lo ? lo : (v > hi ? hi : v);
}
#endif /* MYLIB_H */
```

```c
/* mylib.c */
#include "mylib.h"
#include <stdlib.h>

int mylib_debug = 0;                     /* the one definition */
struct mylib { size_t len, cap; int *data; };

mylib *mylib_new(size_t cap) {
    mylib *m = malloc(sizeof *m);
    if (!m) return NULL;
    m->data = malloc(cap * sizeof *m->data);
    if (!m->data) { free(m); return NULL; }
    m->len = 0; m->cap = cap;
    return m;
}
void mylib_free(mylib *m) { if (m) { free(m->data); free(m); } }
```

Include guards (`#ifndef`/`#define`/`#endif`) are standard; `#pragma once` is supported by GCC, Clang, and MSVC but is not standard — faster and immune to guard typos. Never define objects or non-inline functions in a header: only declarations, `static inline`, macros, and typedefs.

| Declaration | Linkage | Visible from |
|---|---|---|
| `int f(void);` at file scope | external | all TUs |
| `static int f(void);` | internal | this TU only |
| `extern int g;` | external | declaration only |
| block-scope `extern int g;` | external | the global |

- `static` at file scope makes a symbol private.
- Tentative definitions (`int x;`) merge across TUs; two initialized definitions are a `multiple definition` link error.
- `inline` (C99) is subtle: an `inline` definition without `extern` emits no external symbol. Put `static inline` in headers and ordinary definitions in exactly one `.c`.
- C++ interop: wrap declarations in `extern "C" { ... }` when the header may be included from C++. C code cannot include C++ headers.
- C has no namespaces: prefix public symbols (`mylib_push`), keep internal ones `static`.

## 15) No OOP — the C Idioms

| OOP concept | C idiom |
|---|---|
| class | `struct` + free functions taking a pointer |
| method | `int stack_push(Stack *s, int v);` |
| constructor | `stack_new()` returning a heap pointer, or `stack_init(&s)` |
| destructor | `stack_free(Stack *s)` — called manually |
| encapsulation | opaque pointer: `typedef struct stack stack;` in the header |
| inheritance | embed the base struct as the first member |
| virtual method | struct of function pointers (vtable) |
| interface | vtable with `NULL` checks, or a set of function pointers |
| `this` | first parameter, conventionally `self` or the type name |

```c
/* opaque handle: callers cannot see or size the struct */
typedef struct db db;
db  *db_open(const char *path);
int  db_get(db *d, const char *key, char *out, size_t cap);
void db_close(db *d);
```

```c
/* vtable: runtime polymorphism */
struct Animal;
struct AnimalVTable {
    const char *(*name)(const struct Animal *);
    void (*speak)(const struct Animal *);
};
struct Animal { const struct AnimalVTable *vt; };

static void describe(const struct Animal *a) {
    printf("%s says ", a->vt->name(a));
    a->vt->speak(a);
}
```

```c
/* "inheritance" by embedding the base first */
struct Base { int id; };
struct Derived { struct Base base; int extra; };
struct Derived d = { .base = { .id = 1 }, .extra = 2 };
struct Base *b = (struct Base *)&d;   /* safe: first member */
```

Because the base is first, a `Base *` can be cast back to `Derived *` — the `container_of` pattern from the Linux kernel:

```c
#define container_of(ptr, type, member) \
    ((type *)((char *)(ptr) - offsetof(type, member)))
```

Every `_new`/`_open`/`_create` needs a matching `_free`/`_close`/`_destroy`, documented next to the declaration. Manual destruction is the biggest source of leaks.

## 16) Generics Without Templates

C has no templates. Tools, in order of preference: `void *` + element size (`qsort`, `bsearch`, containers), macros, `_Generic` (C11), and code generation (X-macros or a script emitting `int_vec.h`).

```c
#include <stdlib.h>

static int cmp_int(const void *a, const void *b) {
    int x = *(const int *)a, y = *(const int *)b;
    return (x > y) - (x < y);        /* never `x - y`: overflow */
}

int main(void) {
    int a[] = {3, 1, 2};
    size_t n = sizeof a / sizeof a[0];
    qsort(a, n, sizeof a[0], cmp_int);
    int key = 2;
    int *found = bsearch(&key, a, n, sizeof a[0], cmp_int);
    return found ? 0 : 1;
}
```

```c
/* _Generic: compile-time dispatch; every branch must be a valid expression */
#define type_name(x) _Generic((x), \
    _Bool: "bool", char: "char", int: "int", unsigned: "unsigned", \
    long: "long", long long: "long long", float: "float", double: "double", \
    char *: "char *", const char *: "const char *", default: "other")
```

C23 `typeof(expr)` makes macro-generated containers much easier:

```c
#define SWAP(a, b) do { typeof(a) _tmp = (a); (a) = (b); (b) = _tmp; } while (0)
```

`_Generic` selects on the type after lvalue conversion (top-level `const` dropped, arrays decayed) and cannot select on two arguments without nesting. `void *` containers lose type safety entirely.

```c
struct vec { void *data; size_t len, cap, elem; };

int vec_push(struct vec *v, const void *item) {
    if (v->len == v->cap) {
        size_t cap = v->cap ? v->cap * 2 : 8;
        void *p = realloc(v->data, cap * v->elem);
        if (!p) return -1;
        v->data = p; v->cap = cap;
    }
    memcpy((char *)v->data + v->len * v->elem, item, v->elem);
    v->len++;
    return 0;
}
void *vec_at(struct vec *v, size_t i) { return (char *)v->data + i * v->elem; }
```

## 17) Error Handling

C has no exceptions. Errors travel as return values, out-parameters, or `errno`.

```c
#include <errno.h>
#include <string.h>

int fd = open(path, O_RDONLY);
if (fd < 0) {
    fprintf(stderr, "open %s: %s\n", path, strerror(errno));
    return -1;
}
```

1. Return `0`/`-1` for predicates and `NULL` for pointers; document every non-zero value.
2. Set `errno = 0` before a call if you must distinguish "no error" from a stale value.
3. `errno` is meaningful only immediately after a failure; any successful call may overwrite it. Save it before cleanup.
4. Never ignore a return value: glibc marks `read`, `write`, and `system` with `warn_unused_result` (`-Wunused-result`).

```c
/* cleanup ladder: one exit point, reverse order of acquisition */
int process(const char *path) {
    int rc = -1;
    FILE *f = NULL;
    char *buf = NULL;

    f = fopen(path, "rb");
    if (!f) goto done;
    buf = malloc(BUF_SIZE);
    if (!buf) goto done;
    if (fread(buf, 1, BUF_SIZE, f) == 0 && ferror(f)) goto done;
    rc = 0;
done:
    free(buf);
    if (f) fclose(f);
    return rc;
}
```

`setjmp`/`longjmp` give non-local exit:

```c
#include <setjmp.h>
static jmp_buf jump;

static void deep(int n) {
    if (n == 0) longjmp(jump, 42);   /* unwinds the stack, runs no cleanup */
    deep(n - 1);
}
int main(void) {
    int code = setjmp(jump);          /* 0 first, 42 after longjmp */
    if (code == 0) deep(3);
    else printf("recovered: %d\n", code);
    return 0;
}
```

`longjmp` skips cleanup (leaks, locked mutexes); locals modified between `setjmp` and `longjmp` must be `volatile`. Do not `longjmp` out of a signal handler (`sigsetjmp`/`siglongjmp` exist but are delicate). Legitimate uses: parser bail-out, test frameworks. Prefer `goto` cleanup for ordinary errors.

```c
#include <assert.h>
assert(p != NULL);                                   /* runtime, removed by NDEBUG */
_Static_assert(sizeof(int) == 4, "need 32-bit int");  /* C11, compile time */
static_assert(sizeof(void *) == 8, "need 64-bit");    /* C23 spelling */
```

`assert` must not have side effects: with `-DNDEBUG` the expression disappears. Use `_Static_assert` for layout assumptions and `assert` for programmer errors, not input validation.

| Code | Value | Meaning |
|---|---|---|
| `EPERM` / `ENOENT` | 1 / 2 | not permitted / no such file |
| `EINTR` | 4 | interrupted by a signal — retry |
| `EIO` / `EBADF` | 5 / 9 | I/O error / bad descriptor |
| `EAGAIN` / `EWOULDBLOCK` | 11 | try again (non-blocking, empty pipe) |
| `ENOMEM` | 12 | out of memory |
| `EACCES` | 13 | permission denied |
| `EFAULT` | 14 | bad address |
| `EEXIST` | 17 | file exists |
| `ENOTDIR` / `EISDIR` | 20 / 21 | not a directory / is a directory |
| `EINVAL` | 22 | invalid argument |
| `EMFILE` / `ENFILE` | 24 / 23 | per-process / system file limit |
| `ENOSPC` | 28 | no space left on device |
| `ESPIPE` | 29 | illegal seek (pipe, socket) |
| `EPIPE` | 32 | broken pipe (also raises `SIGPIPE`) |
| `EDOM` / `ERANGE` | 33 / 34 | math domain / result range |
| `ENOSYS` / `ENOTEMPTY` | 38 / 39 | not implemented / directory not empty |
| `EOVERFLOW` / `EILSEQ` | 75 / 84 | value too large / invalid byte sequence |
| `EADDRINUSE` | 98 | address already in use |
| `ENETUNREACH` / `EHOSTUNREACH` | 101 / 113 | network / host unreachable |
| `ECONNRESET` / `ETIMEDOUT` | 104 / 110 | reset by peer / timed out |
| `ECONNREFUSED` / `EINPROGRESS` | 111 / 115 | refused / in progress |

Numbers are Linux-specific; always compare against the `E*` names. `strerror(errno)` returns the message; `perror(prefix)` prints `prefix: message` to stderr.

## 18) Memory Management

| Function | Purpose | Notes |
|---|---|---|
| `malloc(n)` | allocate `n` bytes | uninitialized; `NULL` on failure |
| `calloc(n, sz)` | allocate and zero | checks `n * sz` overflow |
| `realloc(p, n)` | resize | may move; `realloc(p, 0)` is implementation-defined |
| `free(p)` | release | `free(NULL)` is a no-op; double free is UB |
| `aligned_alloc(align, n)` | aligned block (C11) | `n` must be a multiple of `align` |
| `posix_memalign(&p, align, n)` | aligned block (POSIX) | returns an error code, not `errno` |

```c
int *a = malloc(n * sizeof *a);        /* sizeof *a, never sizeof(int) */
if (!a) return -1;
memset(a, 0, n * sizeof *a);           /* or calloc(n, sizeof *a) */
free(a);
a = NULL;

if (n > SIZE_MAX / sizeof *a) return -1;   /* overflow check before allocating */

void *tmp = realloc(p, new_size);          /* never p = realloc(p, ...) */
if (!tmp) { free(p); return -1; }           /* p is still valid on failure */
p = tmp;
```

- `malloc(0)` may return `NULL` or a unique pointer; both are valid.
- `malloc` returns memory aligned for any fundamental type (`max_align_t`, usually 16). Use `aligned_alloc`/`posix_memalign` for SIMD (32/64) or page alignment (`sysconf(_SC_PAGESIZE)`).
- `alloca` (GCC/Clang, non-standard) allocates on the stack and frees on return — never in a loop or with unbounded sizes.
- `free` needs the exact pointer returned by `malloc` (not `p + 1`); there is no free-and-null.

Pools allocate one big block and hand out fixed-size chunks; arenas bump an offset and free everything at once (ideal for per-request parsing). Pool free-list in one line: store the next pointer in the free chunk itself.

```c
struct Pool { unsigned char *base; size_t chunk, used, count; void *free_list; };

void *pool_alloc(struct Pool *p) {
    if (p->free_list) {
        void *node = p->free_list;
        p->free_list = *(void **)node;   /* first word holds the next pointer */
        return node;
    }
    if (p->used == p->count) return NULL;
    return p->base + p->used++ * p->chunk;
}
void pool_free(struct Pool *p, void *node) {
    *(void **)node = p->free_list;
    p->free_list = node;
}
```

| Bug | Example | Detection |
|---|---|---|
| leak | `p = malloc(...)` then `p` overwritten | ASan/LSan, Valgrind |
| use-after-free | `free(p); p->x = 1;` | ASan, Valgrind |
| double free | `free(p); free(p);` | ASan, glibc abort |
| overflow / underflow | `a[n] = 0;` for an `n`-element array | ASan, stack protector |
| uninitialized read | `int x; if (x) ...` | MSan, Valgrind |
| dangling pointer | returning `&local` | compiler warning, ASan |
| mismatched free | `free(p + 1)`, allocator mix | ASan |
| stack overflow | deep recursion, large VLA | crash, `ulimit -s` |
| fragmentation | many small mixed-size alloc/free | arena or pool |

```bash
cc -fsanitize=address,undefined -fno-omit-frame-pointer -g app.c   # ASan + UBSan
cc -fsanitize=memory -g app.c                                      # MSan (Clang)
cc -fsanitize=thread -g app.c                                      # TSan
valgrind --leak-check=full --track-origins=yes ./app
```

## 19) I/O: stdio and POSIX

```c
#include <stdio.h>

printf("int=%d hex=%#x str=%s ptr=%p\n", 42, 42, "hi", (void *)&x);
fprintf(stderr, "error: %s\n", msg);
int n = snprintf(buf, sizeof buf, "%zu", len);   /* never sprintf */
puts("line");                                     /* adds '\n' */
fputs("no newline", stdout);
putchar('\n');
```

| Format | Type | Format | Type |
|---|---|---|---|
| `%d`, `%i` | `int` | `%zu` | `size_t` |
| `%u`, `%o`, `%x` | `unsigned` | `%zd` | `ssize_t` |
| `%ld`, `%lu` | `long` | `%jd` | `intmax_t` |
| `%lld`, `%llu` | `long long` | `%td` | `ptrdiff_t` |
| `%f`, `%e`, `%g`, `%a` | `double` | `%c` | `int` → `unsigned char` |
| `%Lf` | `long double` | `%s` | `char *` |
| `%p` | `void *` | `%n` | writes a count — **never** with untrusted formats |

Width and precision: `%08.3f`, `%-10s`, `%.*s` (precision from an argument), `%*d` (width from an argument).

```c
char line[256];
while (fgets(line, sizeof line, stdin)) {   /* keeps '\n' if it fits */
    line[strcspn(line, "\n")] = '\0';
    puts(line);
}
int x;
if (scanf("%d", &x) != 1) { /* input error */ }

errno = 0;
char *end;
long v = strtol(s, &end, 10);
if (end == s || *end != '\0' || errno == ERANGE) { /* invalid */ }
```

`scanf` traps: it returns the number of assignments (or `EOF`); `%s` has no width limit (use `%255s`); `%c` does not skip whitespace (use `" %c"`); a failed conversion leaves input in the buffer. `fgets` + `strtol`/`strtod` is far more robust.

```c
size_t n = fread(buf, 1, sizeof buf, f);   /* items read; short at EOF/error */
if (n < sizeof buf && ferror(f)) { /* real error */ }
fwrite(buf, 1, n, f);
fflush(f);                                  /* flush the userspace buffer */
fseek(f, 0, SEEK_END);
long size = ftell(f);                       /* fseeko/ftello beyond 2 GB */
rewind(f);
```

- `feof` becomes true only *after* a read hits EOF; loop on the read result, not on `feof`.
- Text vs binary mode matters on Windows (`\n` ↔ `\r\n`); on Linux there is no difference.
- `fread`/`fwrite` know nothing about padding or endianness; never dump a struct as-is.

```c
#include <fcntl.h>
#include <unistd.h>

int fd = open(path, O_RDONLY | O_CLOEXEC);
if (fd < 0) { perror("open"); return -1; }

char buf[4096];
ssize_t n;
while ((n = read(fd, buf, sizeof buf)) > 0) {
    ssize_t off = 0;
    while (off < n) {                          /* write may be short */
        ssize_t w = write(STDOUT_FILENO, buf + off, (size_t)(n - off));
        if (w < 0) { if (errno == EINTR) continue; perror("write"); close(fd); return -1; }
        off += w;
    }
}
if (n < 0) perror("read");
close(fd);
```

| | stdio | POSIX |
|---|---|---|
| handle | `FILE *` | `int fd` |
| buffering | user-space, automatic | none (kernel page cache only) |
| open / read / write | `fopen` / `fread` / `fwrite` | `open` / `read` / `write` |
| seek | `fseek` / `ftell` | `lseek` / `pread` / `pwrite` |
| extra | `printf` formatting | `fcntl`, `poll`, `mmap`, sockets, pipes |

Always handle `EINTR` and short reads/writes. `O_CLOEXEC` prevents descriptor leaks into `exec`ed children; `O_EXCL | O_CREAT` creates atomically (lock files). `fsync` forces data to disk; `fdatasync` skips metadata. Permissions come from `open`'s `mode` (e.g. `0644`), masked by `umask`.

## 20) Filesystem, Directories, `mmap`

```c
#include <sys/stat.h>
#include <dirent.h>

struct stat st;
if (stat(path, &st) == -1) { perror("stat"); }
if (S_ISREG(st.st_mode)) printf("file %lld bytes\n", (long long)st.st_size);
if (S_ISDIR(st.st_mode)) printf("directory\n");

mkdir("out", 0755);   /* EEXIST if it exists */
unlink("file");       /* remove a file */
rmdir("dir");         /* remove an empty directory */
rename("a", "b");
chmod("file", 0644);
```

`lstat` does not follow symlinks. `st_mtim` (nanosecond mtime) is POSIX.1-2008; `st_mtime` is seconds.

```c
DIR *d = opendir(".");
if (!d) { perror("opendir"); return 1; }
struct dirent *e;
while ((e = readdir(d))) {
    if (!strcmp(e->d_name, ".") || !strcmp(e->d_name, "..")) continue;
    printf("%s\n", e->d_name);
}
closedir(d);
```

`readdir` returns internal storage overwritten by the next call; copy `d_name` if you keep it. Directory order is unspecified. `getcwd(buf, size)`, `chdir(path)`, and `realpath(path, NULL)` (malloc'd, free it) round out path handling; `PATH_MAX` is not guaranteed.

```c
#include <sys/mman.h>
int fd = open("data.bin", O_RDONLY);
struct stat st;
fstat(fd, &st);
char *p = mmap(NULL, (size_t)st.st_size, PROT_READ, MAP_PRIVATE, fd, 0);
if (p == MAP_FAILED) { perror("mmap"); close(fd); return 1; }
/* p[0] .. p[st.st_size - 1] are valid */
munmap(p, (size_t)st.st_size);
close(fd);
```

`MAP_PRIVATE` = copy-on-write; `MAP_SHARED` = writes visible to other mappings and the file; `MAP_ANONYMOUS` with `fd = -1` gives zero-filled memory. Access beyond the file size (rounded to a page) raises `SIGBUS`. `msync(p, len, MS_SYNC)` flushes; `madvise` tunes paging. `mmap` is not automatically faster than `read` — it wins for random access to large files and shared memory.

## 21) Processes, Signals, Pipes

```c
#include <unistd.h>
#include <sys/wait.h>

pid_t pid = fork();
if (pid < 0) { perror("fork"); return 1; }
if (pid == 0) {                         /* child */
    execlp("ls", "ls", "-l", (char *)NULL);
    _exit(127);                         /* exec failed */
}
int status;
if (waitpid(pid, &status, 0) < 0) { perror("waitpid"); }
if (WIFEXITED(status))   printf("exit %d\n", WEXITSTATUS(status));
if (WIFSIGNALED(status)) printf("signal %d\n", WTERMSIG(status));
```

- `fork` duplicates the address space (copy-on-write); the child gets copies of memory, descriptors, and signal dispositions.
- Between `fork` and `exec` only async-signal-safe calls are safe: `exec*`, `_exit`, `dup2`, `close`, `write`.
- `exec` family: `l` = varargs list, `v` = array, `p` = search `PATH`, `e` = explicit `envp`.
- `system()` runs `/bin/sh -c` — never pass untrusted input. `posix_spawn` is the portable, thread-safe alternative to `fork` + `exec`.
- Orphans are reparented to PID 1; zombies remain until the parent waits. Ignore `SIGCHLD` or reap with `waitpid(-1, ..., WNOHANG)` in a loop.

```c
int fds[2];
if (pipe(fds) == -1) { perror("pipe"); return 1; }
if (fork() == 0) {
    close(fds[0]);                     /* child: read end unused */
    dup2(fds[1], STDOUT_FILENO);       /* stdout -> pipe */
    close(fds[1]);
    execlp("ls", "ls", (char *)NULL);
    _exit(127);
}
close(fds[1]);                          /* parent: write end unused */
char buf[4096];
ssize_t n;
while ((n = read(fds[0], buf, sizeof buf)) > 0) fwrite(buf, 1, (size_t)n, stdout);
close(fds[0]);
wait(NULL);
```

Close unused ends or the reader never sees EOF. A pipe holds 64 KiB by default; writers block when full.

```c
#include <signal.h>
static volatile sig_atomic_t stop = 0;

static void on_sigint(int sig) {
    (void)sig;
    stop = 1;                 /* only async-signal-safe work here */
}
int main(void) {
    struct sigaction sa = {0};
    sa.sa_handler = on_sigint;
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = SA_RESTART;         /* restart interrupted syscalls */
    sigaction(SIGINT, &sa, NULL);
    while (!stop) { /* work */ }
    return 0;
}
```

Handlers may call only async-signal-safe functions (`write`, `_exit`, `signal`, `sigaction`, atomics on `sig_atomic_t`); `printf`, `malloc`, and `free` are not safe. `volatile sig_atomic_t` is the portable flag type. Common signals: `SIGINT`, `SIGTERM`, `SIGKILL` (uncatchable), `SIGSEGV`, `SIGBUS`, `SIGPIPE`, `SIGCHLD`, `SIGHUP`, `SIGUSR1/2`. `SIGPIPE` kills by default — ignore it when writing to sockets and handle `EPIPE`. `kill(pid, sig)`, `raise(sig)`, `alarm(sec)`. Prefer `sigaction` over `signal` (portable semantics, `SA_RESTART`, `SA_SIGINFO`).

## 22) Concurrency

```c
#include <threads.h>
#include <stdatomic.h>
#include <stdio.h>

static atomic_int counter;

static int worker(void *arg) {
    (void)arg;
    for (int i = 0; i < 100000; i++)
        atomic_fetch_add_explicit(&counter, 1, memory_order_relaxed);
    return 0;
}
int main(void) {
    thrd_t t[4];
    for (int i = 0; i < 4; i++) thrd_create(&t[i], worker, NULL);
    for (int i = 0; i < 4; i++) thrd_join(t[i], NULL);
    printf("%d\n", atomic_load(&counter));
    return 0;
}
```

Compile with `-pthread` (glibc implements `<threads.h>` on top of pthreads).

```c
mtx_t m;
mtx_init(&m, mtx_plain);        /* or mtx_recursive */
mtx_lock(&m);
/* critical section */
mtx_unlock(&m);
mtx_destroy(&m);

cnd_t cv;
cnd_init(&cv);
while (!ready) cnd_wait(&cv, &m);   /* always loop: spurious wakeups */
cnd_signal(&cv);                     /* wake one */
cnd_broadcast(&cv);                  /* wake all */
cnd_destroy(&cv);
```

```c
#include <pthread.h>
static pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
static long total;

static void *worker(void *arg) {
    (void)arg;
    for (int i = 0; i < 100000; i++) {
        pthread_mutex_lock(&lock);
        total++;
        pthread_mutex_unlock(&lock);
    }
    return NULL;
}
```

| pthread | C11 threads | Purpose |
|---|---|---|
| `pthread_create` / `pthread_join` | `thrd_create` / `thrd_join` | start / wait |
| `pthread_mutex_t` | `mtx_t` | mutual exclusion |
| `pthread_cond_t` | `cnd_t` | condition variable |
| `pthread_rwlock_t` | — | readers/writer lock |
| `pthread_once_t` | `once_flag` | run once |
| `pthread_key_t` | `tss_t` | thread-local storage |
| `pthread_self` | `thrd_current` | current thread id |

```c
#include <stdatomic.h>
atomic_int ai = 0;
atomic_bool flag = false;
atomic_store(&ai, 1);
int v = atomic_load(&ai);
atomic_exchange(&ai, 2);
atomic_fetch_add(&ai, 1);

int expected = 2;
if (atomic_compare_exchange_strong(&ai, &expected, 3)) { /* swapped */ }
```

| Order | Guarantees | Use |
|---|---|---|
| `memory_order_relaxed` | atomicity only, no ordering | counters, statistics |
| `memory_order_acquire` | later accesses stay after the load | consumer side |
| `memory_order_release` | earlier accesses stay before the store | producer side |
| `memory_order_acq_rel` | both | read-modify-write |
| `memory_order_seq_cst` | total order (default) | when in doubt |

A plain `int` shared without synchronization is a data race = UB, even if it "works" on x86. `volatile` neither fixes races nor makes access atomic. `atomic_flag` is the only type guaranteed lock-free (`atomic_is_lock_free` tests others). `atomic_thread_fence(order)` orders surrounding operations.

| Problem | Cause | Fix |
|---|---|---|
| data race | unsynchronized access | mutex or atomics; detect with TSan |
| deadlock | locks acquired in different orders | global lock order, try-lock with timeout |
| lost wakeup | signal before wait | predicate + mutex; signal while holding the lock |
| false sharing | independent variables on one cache line | pad to 64 bytes (`alignas(64)`) |
| thundering herd | `broadcast` to many waiters | `signal` one, or per-worker queues |

Thread pool: fixed worker array, one mutex, one condition variable, one task queue; workers loop `while (!shutdown) { pop task or wait; run; }`, then join.

## 23) Networking (POSIX Sockets)

```c
#include <sys/socket.h>
#include <netdb.h>
#include <unistd.h>

int tcp_connect(const char *host, const char *port) {
    struct addrinfo hints = {0}, *res, *rp;
    hints.ai_family = AF_UNSPEC;        /* IPv4 or IPv6 */
    hints.ai_socktype = SOCK_STREAM;
    if (getaddrinfo(host, port, &hints, &res) != 0) return -1;

    int fd = -1;
    for (rp = res; rp; rp = rp->ai_next) {
        fd = socket(rp->ai_family, rp->ai_socktype, rp->ai_protocol);
        if (fd < 0) continue;
        if (connect(fd, rp->ai_addr, rp->ai_addrlen) == 0) break;
        close(fd);
        fd = -1;
    }
    freeaddrinfo(res);
    return fd;
}
```

```c
#include <sys/socket.h>
#include <netinet/in.h>

int s = socket(AF_INET, SOCK_STREAM, 0);
int one = 1;
setsockopt(s, SOL_SOCKET, SO_REUSEADDR, &one, sizeof one);

struct sockaddr_in addr = {0};
addr.sin_family = AF_INET;
addr.sin_addr.s_addr = htonl(INADDR_ANY);
addr.sin_port = htons(8080);

if (bind(s, (struct sockaddr *)&addr, sizeof addr) < 0) { perror("bind"); return 1; }
if (listen(s, 128) < 0) { perror("listen"); return 1; }

for (;;) {
    struct sockaddr_in peer;
    socklen_t len = sizeof peer;
    int c = accept(s, (struct sockaddr *)&peer, &len);
    if (c < 0) { perror("accept"); continue; }
    char buf[1024];
    ssize_t n = read(c, buf, sizeof buf - 1);
    if (n > 0) {
        buf[n] = '\0';
        dprintf(c, "HTTP/1.1 200 OK\r\nContent-Length: 2\r\n\r\nok");
    }
    close(c);
}
```

- `htons`/`htonl` convert to network byte order; `ntohs`/`ntohl` back. Always for ports and addresses.
- `send`/`recv` are `write`/`read` plus flags; both can return short counts — loop. `shutdown(fd, SHUT_WR)` sends FIN while still reading.
- `SOCK_DGRAM` = UDP: `sendto`/`recvfrom`, no connection, no delivery guarantee.
- Timeouts: `setsockopt(fd, SOL_SOCKET, SO_RCVTIMEO, &tv, sizeof tv)`, or `poll`/`epoll` for many sockets.
- Addresses: `inet_pton(AF_INET, "127.0.0.1", &addr.sin_addr)`, `inet_ntop` to format.
- HTTP: parsing status lines, headers, `Content-Length`, and chunked encoding by hand is a project — use libcurl for clients, libevent/libuv or a framework for servers.
- TLS: no standard-library support. Use OpenSSL (`SSL_CTX_new`, `SSL_new`, `SSL_set_fd`, `SSL_read`/`SSL_write`), mbedTLS, or libsodium. Always verify certificates (`SSL_CTX_set_verify` with `SSL_VERIFY_PEER`).

## 24) Time, Math, Random, Encoding, Environment

```c
#include <time.h>
time_t now = time(NULL);
struct tm *lt = localtime(&now);       /* static storage: copy it */
char buf[32];
strftime(buf, sizeof buf, "%Y-%m-%d %H:%M:%S", lt);

struct timespec ts;
clock_gettime(CLOCK_MONOTONIC, &ts);   /* POSIX: measure intervals */
double secs = (double)ts.tv_sec + (double)ts.tv_nsec / 1e9;
timespec_get(&ts, TIME_UTC);           /* C11 wall clock */
```

`time_t` is seconds since the Unix epoch; `clock()` measures CPU time. `localtime`/`gmtime`/`strftime` are not thread-safe (POSIX adds `_r` variants). `CLOCK_MONOTONIC` never jumps — use it for timeouts and benchmarks. `nanosleep` (POSIX) or `thrd_sleep` (C11) for sub-second sleeps.

```c
#include <math.h>
double r = sqrt(2.0), p = pow(2.0, 10.0);
double h = hypot(3.0, 4.0);        /* 5.0, overflow-safe */
double m = fmod(7.0, 3.0);         /* 1.0 */
int    e = (int)lround(2.5);       /* 3: round half away from zero */
```

Link with `-lm` on Linux. `isnan`, `isinf`, `isfinite`, `signbit`; `NAN`, `INFINITY`, `HUGE_VAL`. Never compare floats with `==`; use `fabs(a - b) <= 1e-9 * fmax(1.0, fmax(fabs(a), fabs(b)))`.

```c
#include <stdlib.h>
srand((unsigned)time(NULL));      /* seed once */
int r = rand() % 100;             /* poor quality and biased */
```

`rand()` is not thread-safe, not cryptographic, and `RAND_MAX` may be only 32767. Use `random()`/`srandom()` (POSIX), `arc4random()` (BSD, glibc 2.36+), or a PRNG library (xoshiro, PCG). For security use `getrandom()` or `/dev/urandom`. Unbiased bounded random = rejection sampling: draw `r`, reject `r >= RAND_MAX - RAND_MAX % n`, then `r % n`.

Hashing: no standard-library hash. OpenSSL `SHA256(data, len, out)` or `EVP_*` for streaming; libsodium `crypto_generichash` (BLAKE2b). Hex: loop with `"0123456789abcdef"` or `snprintf("%02x", byte)`. Base64: OpenSSL `EVP_EncodeBlock` or the 3→4 byte table. Passwords: never a plain hash — Argon2 (libargon2), scrypt, or bcrypt. Endianness: `htons`/`htonl` for the network; detect with `__BYTE_ORDER__`.

```c
char *home = getenv("HOME");            /* NULL if unset; do not free */
setenv("MODE", "test", 1);              /* POSIX; overwrite = 1 */
extern char **environ;                  /* the whole environment */
```

`getopt` (POSIX) parses flags: `while ((c = getopt(argc, argv, "vo:")) != -1)` with `optind`, `optarg`, `opterr`; `getopt_long` adds `--long` options. Exit codes: `0` success, `1` general error, `2` usage error, `126` not executable, `127` not found, `128 + N` killed by signal N. Use `EXIT_SUCCESS`/`EXIT_FAILURE` in C.

## 25) Standard Library Tour

| Header | Key contents |
|---|---|
| `<stdio.h>` | `FILE`, `printf`/`snprintf`, `fopen`/`fclose`, `fgets`, `fread`/`fwrite`, `fseek`/`ftell`, `perror` |
| `<stdlib.h>` | `malloc`/`calloc`/`realloc`/`free`, `strtol`/`strtod`, `qsort`/`bsearch`, `rand`/`srand`, `exit`/`atexit`, `getenv`, `system` |
| `<string.h>` | `memcpy`/`memmove`/`memset`, `strlen`, `strcmp`, `strcpy`/`strncpy`, `strchr`/`strstr`, `strtok`, `strerror` |
| `<stdint.h>` / `<inttypes.h>` | `int8_t`…`uint64_t`, `intptr_t`, `INT32_MAX`, `SIZE_MAX`, `PRId64` |
| `<stddef.h>` | `size_t`, `ptrdiff_t`, `offsetof`, `NULL`, `max_align_t` |
| `<limits.h>` / `<float.h>` | `INT_MAX`, `CHAR_BIT`, `DBL_EPSILON`, `FLT_MAX` |
| `<stdbool.h>` / `<ctype.h>` | `bool`, `true`, `false`; `isdigit`, `isalpha`, `isspace`, `tolower` |
| `<math.h>` / `<time.h>` | `sqrt`, `pow`, `fabs`, `floor`, `fmod`; `time`, `clock_gettime`, `strftime` |
| `<assert.h>` / `<errno.h>` | `assert`, `static_assert`; `errno`, `EINVAL`, `ERANGE` |
| `<signal.h>` / `<setjmp.h>` | `signal`, `sigaction`, `sig_atomic_t`; `jmp_buf`, `setjmp`, `longjmp` |
| `<stdarg.h>` / `<stdatomic.h>` | `va_list`, `va_start`, `va_arg`; `atomic_int`, `memory_order_*` |
| `<threads.h>` / `<stdalign.h>` | `thrd_t`, `mtx_t`, `cnd_t`; `alignas`, `alignof` |
| `<uchar.h>` / `<wchar.h>` | `char16_t`, `char32_t`, `mbrtoc32`; wide strings |
| `<complex.h>` / `<locale.h>` | `double complex`, `cabs`; `setlocale`, `LC_ALL` |

POSIX adds `<unistd.h>`, `<fcntl.h>`, `<pthread.h>`, `<sys/socket.h>`, `<sys/stat.h>`, `<dirent.h>`, `<sys/mman.h>`, `<poll.h>`, `<regex.h>`, `<getopt.h>`.

## 26) Testing

```c
#include <stdio.h>

static int failures;
#define CHECK(cond) do { \
    if (!(cond)) { \
        fprintf(stderr, "%s:%d: CHECK failed: %s\n", __FILE__, __LINE__, #cond); \
        failures++; \
    } \
} while (0)

static void test_add(void) {
    CHECK(add(2, 3) == 5);
    CHECK(add(-1, 1) == 0);
}
int main(void) {
    test_add();
    if (failures) { fprintf(stderr, "%d failure(s)\n", failures); return 1; }
    puts("all tests passed");
    return 0;
}
```

| Framework | Notes |
|---|---|
| Unity | tiny, embedded-friendly assertion macros |
| CMocka | Unity-style plus mocks |
| Check | fork-based isolation, autotools/CMake integration |
| Criterion | modern, parallel, parameterized, TAP/JUnit output |
| Greatest | header-only, no allocation |

Table-driven tests: an array of `{input, expected}` structs and one loop. Mocking: link a fake implementation, or inject function pointers. Coverage:

```bash
cc -O0 -g --coverage -o test test.c && ./test
gcov test.c
lcov --capture --directory . --output-file coverage.info
genhtml coverage.info --output-directory out
```

Fuzzing: libFuzzer (`clang -fsanitize=fuzzer,address`) or AFL++ — the highest-value test for parsers. Benchmarks: `clock_gettime(CLOCK_MONOTONIC)`, many iterations, accumulate into a `volatile` sink to defeat dead-code elimination.

## 27) Build: Compiler, Make, CMake, pkg-config

| Flag | Meaning |
|---|---|
| `-std=c17` / `-std=c23` | language standard (`gnu17` enables extensions) |
| `-Wall -Wextra -Wpedantic` | the sane warning set |
| `-Werror` | warnings are errors (use in CI) |
| `-O0` / `-O1` / `-O2` / `-O3` / `-Os` / `-Og` | optimization (`-Og` = debug-friendly) |
| `-g` / `-g3` | debug info (`-g3` includes macros) |
| `-DNAME=value` / `-UNAME` | define / undefine a macro |
| `-I dir` / `-isystem dir` | include path (system: warnings suppressed) |
| `-L dir` / `-lname` | library search path / link library |
| `-c` / `-o file` | compile only / output name |
| `-E` / `-S` | preprocess only / emit assembly |
| `-fPIC` / `-shared` | position-independent code / shared library |
| `-static` / `-pthread` | static link / threads |
| `-fsanitize=address,undefined` | ASan + UBSan |
| `-fno-omit-frame-pointer` | keep frame pointers (profilers, sanitizers) |
| `-flto` / `-march=native` | link-time optimization / tune for this machine |
| `-MMD -MP` | generate `.d` dependency files for Make |
| `-Wl,-rpath,'$ORIGIN/../lib'` | runtime library search path |

Extra warnings: `-Wshadow -Wconversion -Wsign-conversion -Wcast-qual -Wstrict-prototypes -Wmissing-prototypes -Wformat=2 -Wundef -Wdouble-promotion`.

```bash
cc -std=c17 -O2 -fPIC -c foo.c bar.c            # objects
ar rcs libfoo.a foo.o bar.o                     # static library
cc main.o -L. -lfoo -o app

cc -shared -fPIC -Wl,-soname,libfoo.so.1 -o libfoo.so.1.0 foo.o bar.o
ln -sf libfoo.so.1.0 libfoo.so.1 && ln -sf libfoo.so.1 libfoo.so
cc main.o -L. -lfoo -Wl,-rpath,'$ORIGIN' -o app
```

- Static: code copied into the executable, no runtime dependency, larger binary, LGPL implications.
- Shared: one copy in memory, update without relinking, requires `-fPIC` and runtime resolution (`ld.so`, `ldconfig`, `LD_LIBRARY_PATH`, rpath).
- `nm -D libfoo.so` lists exported dynamic symbols; `-fvisibility=hidden` plus `__attribute__((visibility("default")))` exports only the public API.
- Never change a public struct layout or function signature in a shared library without a soname bump.

```make
CC      ?= cc
CFLAGS  ?= -std=c17 -O2 -g -Wall -Wextra -MMD -MP
LDLIBS  ?= -lm
SRC := $(wildcard src/*.c)
OBJ := $(SRC:src/%.c=build/%.o)
DEP := $(OBJ:.o=.d)

app: $(OBJ)
	$(CC) $(LDFLAGS) -o $@ $^ $(LDLIBS)
build/%.o: src/%.c | build
	$(CC) $(CFLAGS) -c $< -o $@
build:
	mkdir -p $@
clean:
	rm -rf build app
.PHONY: clean
-include $(DEP)
```

Automatic variables: `$@` target, `$<` first prerequisite, `$^` all prerequisites, `$*` stem. `=` recursive expansion, `:=` immediate, `?=` only if unset, `+=` append.

```cmake
cmake_minimum_required(VERSION 3.20)
project(app C)
set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)
add_executable(app src/main.c src/util.c)
target_include_directories(app PRIVATE include)
target_compile_options(app PRIVATE -Wall -Wextra)
target_link_libraries(app PRIVATE m)

find_package(PkgConfig REQUIRED)
pkg_check_modules(CURL REQUIRED IMPORTED_TARGET libcurl)
target_link_libraries(app PRIVATE PkgConfig::CURL)
```

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug   # Debug, Release, RelWithDebInfo
cmake --build build -j
ctest --test-dir build --output-on-failure
```

`pkg-config --cflags --libs libcurl` prints the flags; `PKG_CONFIG_PATH` adds `.pc` directories. With CMake use `find_package(Threads REQUIRED)` + `Threads::Threads` for pthreads.

## 28) Debugging and Profiling

```bash
cc -std=c17 -g3 -O0 -fno-omit-frame-pointer main.c -o main
gdb ./main
gdb --args ./main arg1 arg2
gdb ./main core
```

| gdb command | Short | Does |
|---|---|---|
| `run` | `r` | start the program |
| `break main` / `break f.c:42` | `b` | set a breakpoint |
| `tbreak` | | one-shot breakpoint |
| `watch x` / `rwatch x` | | break when `x` is written / read |
| `continue` | `c` | resume |
| `next` / `step` | `n` / `s` | step over / into |
| `finish` / `until 50` | | run to return / to line 50 |
| `print x` / `print/x x` | `p` | evaluate, print in hex |
| `ptype struct S` | | show a type |
| `info locals` / `info args` | | show variables |
| `x/16xb ptr` | | examine 16 bytes of memory |
| `backtrace` / `frame 2` | `bt` | call stack / select frame |
| `list` / `disassemble` | `l` | source / machine code |
| `set var x = 5` / `call f(1)` | | modify a variable / call a function |
| `info threads` / `thread 2` | | list / switch threads |
| `attach PID` / `detach` | | attach to a running process |
| `layout src` | | TUI source view |

Core dumps: `ulimit -c unlimited`, then `gdb ./app core` and `bt`. The kernel path is `/proc/sys/kernel/core_pattern`; systemd-coredump stores them under `/var/lib/systemd/coredump` (`coredumpctl gdb`).

```bash
strace -f -e trace=openat,read,write ./app     # system calls
ltrace ./app                                    # library calls
objdump -d -M intel ./app                       # disassembly
readelf -h -S -s -d ./app                       # ELF headers, sections, symbols, dynamic
nm ./app                                        # symbol table
ldd ./app                                       # shared-library dependencies
size ./app                                      # text/data/bss sizes
file ./app; strings ./app | head
addr2line -e ./app -f 0x401136                  # address -> file:line
```

```bash
perf record -g ./app && perf report             # sampling profiler
perf stat ./app                                 # counters, cache misses
valgrind --tool=callgrind ./app && callgrind_annotate callgrind.out.*
gprof ./app gmon.out                            # requires -pg
clang-tidy src/*.c -- -std=c17 -Iinclude
cppcheck --enable=all --suppress=missingIncludeSystem src
scan-build --use-cc=clang make
gcc -fanalyzer -c src/*.c
```

Sanitizers are the highest-value tool: `-fsanitize=address` (overflows, UAF, leaks), `undefined` (signed overflow, misaligned access, null deref), `thread` (races), `memory` (uninitialized reads, Clang only). Tune with `ASAN_OPTIONS=detect_leaks=1:abort_on_error=1`.

## 29) Performance

- Measure first: `perf`, `callgrind`, or a `clock_gettime` harness. Intuition about hotspots is usually wrong.
- Complexity beats micro-optimization: O(n log n) sort over O(n²), hash map over linear scan.
- Cache locality dominates: sequential access, arrays of structs vs struct of arrays, keep hot data under ~32 KiB per core (L1).
- Allocation is expensive: batch with arenas/pools, reuse buffers, avoid `malloc` in inner loops.
- `-O2` is the default choice; `-O3` helps vectorizable loops and sometimes hurts; `-Os` for size; `-flto` for cross-TU inlining; `-march=native` only for local builds.
- `restrict` and `const` help the optimizer; avoid aliasing between input and output buffers.
- Prefer `memcpy`/`memset` over hand loops — libc uses SIMD.
- Branch prediction: sort data before branchy loops, use branchless arithmetic (`(x > y) - (x < y)`).
- I/O: buffered stdio or large `read`/`write`; `mmap` for random access; `sendfile`/`splice` for zero-copy.
- Strings: cache `strlen`, avoid `strcat` in loops (O(n²)), use length-prefixed buffers internally.
- Concurrency: measure scaling; a mutex-protected counter can be slower than one thread. Shard counters, use per-thread arenas, avoid false sharing.

## 30) Security

- **Buffer overflows**: every copy needs a destination size — `snprintf`, `fgets`, checked `memcpy`; build with `-D_FORTIFY_SOURCE=3 -fstack-protector-strong`.
- **Integer overflow**: check before allocating or indexing (`n > SIZE_MAX / size`); use `__builtin_add_overflow`/`__builtin_mul_overflow`.
- **Format strings**: never `printf(user_input)` — use `printf("%s", user_input)`; `%n` writes memory.
- **Command injection**: `system()`/`popen()` go through `/bin/sh`; use `execvp` with an argument vector.
- **Path traversal**: reject `..`, resolve with `realpath`, verify the result is under the intended root.
- **TOCTOU**: `access()` then `open()` is racy; open first, then `fstat` the descriptor; use `O_NOFOLLOW`.
- **Secrets**: never commit keys; read from the environment or a `0600` file; erase with `explicit_bzero`/`memset_s` (plain `memset` may be optimized away).
- **Crypto**: none in the C standard library. Use libsodium or OpenSSL; never invent a cipher; compare MACs in constant time (`CRYPTO_memcmp`, `sodium_memcmp`).
- **Randomness**: `rand()` is predictable; use `getrandom()`/`arc4random_buf()` for tokens.
- **Files**: create with the narrowest mode, respect `umask`, use `mkstemp` (never `tmpnam`).
- **Dependencies**: track versions, run `cve-bin-tool` or `osv-scanner`; link dynamically for security updates.
- **Hardening**: `-fPIE -pie`, `-Wl,-z,relro,-z,now`, `-fstack-clash-protection`, `-D_FORTIFY_SOURCE=3`.

## 31) Idioms and Style

- `snake_case` for functions, variables, and types (`typedef struct foo foo;`); `UPPER_CASE` for macros and enum constants.
- Prefix public symbols with the library name (`mylib_push`); keep everything else `static`.
- One header per module, include guards, declarations only; include what you use.
- Return `int` status (`0` success, `-1` error with `errno`), or a pointer with `NULL` on failure.
- `goto` cleanup in functions that acquire more than one resource.
- `const` on every pointer you do not modify; `static` on every internal function.
- Prefer `sizeof *p` over `sizeof(type)`; `size_t` for sizes and indices.
- Initialize at declaration; use `{0}` for structs.
- Keep functions under ~50 lines; one allocation owner per object; document ownership at the declaration.
- Compile with `-Wall -Wextra -Wpedantic -Werror` in CI and run sanitizers on every test run.
- Format with `clang-format` and enforce it in CI.

## 32) Common Pitfalls

| Pitfall | Example | Fix |
|---|---|---|
| Assignment in condition | `if (x = 5)` | `if (x == 5)`, `-Wparentheses` |
| Missing `break` | `switch` falls through | `-Wimplicit-fallthrough`, `[[fallthrough]]` |
| `sizeof` a pointer | `malloc(sizeof p)` | `malloc(sizeof *p)` |
| Off-by-one | `for (i = 0; i <= n; i++) a[i]` | `i < n` |
| Signed/unsigned mix | `for (unsigned i = n; i >= 0; i--)` loops forever | `int i`, or `i != 0` |
| `strncpy` not terminated | `strncpy(dst, src, sizeof dst)` | `snprintf(dst, sizeof dst, "%s", src)` |
| `scanf("%d", x)` | missing `&` | `scanf("%d", &x)`, check the return |
| `gets` | unbounded read | `fgets(buf, sizeof buf, stdin)` |
| Dangling pointer | returning `&local` | heap copy, or fill a caller buffer |
| `free` then use | `free(p); p->x = 1;` | `p = NULL`, ASan |
| Double free | two owners free one pointer | single ownership, `p = NULL` |
| Leak on error path | early `return` skips `free` | single cleanup label |
| Integer overflow | `int mid = (lo + hi) / 2` | `lo + (hi - lo) / 2` |
| Uninitialized read | `int x; if (x) ...` | initialize; MSan/Valgrind |
| Float equality | `if (f == 0.1)` | epsilon comparison |
| `strlen` in loop | `for (i = 0; i < strlen(s); i++)` | cache the length |
| Macro double eval | `MAX(i++, j++)` | inline function |
| `realloc` leak | `p = realloc(p, n)` | use a temporary |
| Wrong `printf` type | `printf("%d", (long)x)` | match the format, `-Wformat` |
| Missing `fclose`/`close` | descriptor exhaustion | cleanup ladder |
| `char` signedness | `int c = getchar(); if (c == EOF)` | store in `int` |
| Shift UB | `1 << 31` on `int` | `1u << 31` |
| Strict aliasing | `*(float *)&i` | `memcpy` |

## 33) Command Appendix

```bash
# compile and run
cc -std=c17 -Wall -Wextra -Wpedantic -O2 -g main.c -o main && ./main
cc -std=c17 -E main.c            # preprocess
cc -std=c17 -S main.c            # assembly
cc -std=c17 -c main.c            # object file
cc -std=c17 -fsyntax-only main.c # parse only

# diagnostics
cc -fanalyzer -c main.c
clang-tidy main.c -- -std=c17
cppcheck --enable=all main.c
clang-format -i main.c

# sanitizers
cc -fsanitize=address,undefined -g main.c -o main
cc -fsanitize=thread -g main.c -o main
cc -fsanitize=memory -g main.c -o main

# memory tools
valgrind --leak-check=full --track-origins=yes ./main
valgrind --tool=callgrind ./main

# debug
gdb ./main
gdb -p $(pidof main)
coredumpctl gdb

# inspect binaries
file main; ldd main; nm main; readelf -d main; objdump -d main
strace -f ./main; ltrace ./main

# libraries
ar rcs libfoo.a foo.o
cc -shared -fPIC -o libfoo.so foo.o
pkg-config --cflags --libs libcurl

# build systems
make -j$(nproc)
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build -j
meson setup build && meson compile -C build && meson test -C build

# coverage and profiling
cc --coverage -g main.c -o main && ./main && gcov main.c
perf record -g ./main && perf report
```

## 34) Official Resources

- ISO C standard (C23): <https://www.iso.org/standard/82075.html>; WG14: <https://www.open-std.org/jtc1/sc22/wg14/>
- cppreference C reference: <https://en.cppreference.com/w/c>
- GCC manual: <https://gcc.gnu.org/onlinedocs/gcc/>
- Clang documentation: <https://clang.llvm.org/docs/>
- GNU C Library manual: <https://www.gnu.org/software/libc/manual/>
- POSIX.1-2017: <https://pubs.opengroup.org/onlinepubs/9699919799/>
- Linux man-pages: <https://man7.org/linux/man-pages/>
- Valgrind manual: <https://valgrind.org/docs/manual/manual.html>
- GDB documentation: <https://sourceware.org/gdb/documentation/>
- CMake documentation: <https://cmake.org/documentation/>
- GNU Make manual: <https://www.gnu.org/software/make/manual/>
- AddressSanitizer: <https://github.com/google/sanitizers/wiki/AddressSanitizer>



