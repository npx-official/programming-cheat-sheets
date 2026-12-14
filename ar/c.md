# C — Cheat Sheet

> C17 (ISO/IEC 9899:2018) مع الإشارة إلى إضافات C23 · GCC/Clang على Linux x86-64 (LP64).

## 1) نظرة عامة

C لغة صغيرة، مُترجَمة، ثابتة الأنواع، إجرائية، وإدارة الذاكرة فيها يدوية. قريبة من الآلة وغير آمنة عن قصد: لا فحص لحدود المصفوفات، ولا للمؤشرات الفارغة، ولا لعمر الكائنات. السلوك غير المُعرَّف (UB) جزء من العقد — المعيار لا يحدد ما يحدث.

| الخاصية | C |
|---|---|
| النمط | إجرائي، توجيهي بالبيانات |
| الأنواع | ثابتة، ضعيفة (تحويلات ضمنية)، غير آمنة |
| الذاكرة | يدوية (`malloc`/`free`)، مؤشرات خام |
| التنفيذ | ترجمة مسبقة إلى كود أصلي، دالة `main` واحدة |
| الوحدات | وحدات ترجمة + ترويسات، بلا namespaces |
| الكائنات | لا يوجد OOP — `struct` + دوال حرة |
| العمومية | لا قوالب — `void *`، ماكروات، `_Generic` |
| الأخطاء | قيم إرجاع + `errno`، تنظيف بـ`goto` |
| زمن التشغيل | لا GC، لا استثناءات، لا انعكاس |

تُستخدم في أنظمة التشغيل، البرامج الثابتة، بيئات تشغيل اللغات، قواعد البيانات، المراميز، التعريفات، أدوات سطر الأوامر، والمكتبات المشتركة التي تستهلكها كل اللغات الأخرى.

## 2) المعايير والإصدارات

| المعيار | السنة | `__STDC_VERSION__` | أبرز الميزات |
|---|---|---|---|
| C89/C90 | 1990 | غير معرّف | النموذج الأصلي: prototypes، `void *`، `<stdio.h>` |
| C95 | 1995 | `199512L` | المحارف العريضة، digraphs |
| C99 | 1999 | `199901L` | `//`، `long long`، VLAs، `<stdint.h>`، `<stdbool.h>`، designated initializers، compound literals، `restrict`، `inline`، flexible array members، `snprintf` |
| C11 | 2011 | `201112L` | `_Atomic` + `<stdatomic.h>`، `<threads.h>`، `_Generic`، `_Static_assert`، `_Alignas`/`_Alignof`، anonymous structs/unions، `aligned_alloc`، إزالة `gets` |
| C17 | 2018 | `201710L` | إصلاحات وتوضيحات فقط |
| C23 | 2024 | `202311L` | `nullptr`، `bool`/`true`/`false`، `constexpr`، استنتاج `auto`، `typeof`، `static_assert`، `alignas`/`alignof`، `thread_local`، `[[attributes]]`، `#embed`، `#elifdef`، لواحق `0b`، فواصل الأرقام، `_BitInt(N)`، `strdup`، `char8_t` |

C17 هو الافتراضي الآمن للكود المحمول. C23 مدعوم في GCC 13+ وClang 18+ (`-std=c23` في GCC 14+، و`-std=gnu23` فيما عداه). C2y هو الإصدار التالي قيد الإعداد.

## 3) التثبيت والأدوات

```bash
sudo apt install build-essential gdb valgrind clang cmake pkg-config   # Debian/Ubuntu
sudo dnf group install "Development Tools"                             # Fedora
sudo pacman -S base-devel gdb valgrind clang cmake pkgconf             # Arch
xcode-select --install && brew install gcc cmake pkg-config            # macOS

cc --version        # cc is normally a symlink to gcc or clang
gcc --version
clang --version
```

C **بلا REPL وبلا مدير حزم**:

| الحاجة | الأداة |
|---|---|
| تشغيل سريع للتجربة | `tcc -run file.c` (TinyCC)، Compiler Explorer |
| الاعتماديات | حزم النظام، Conan، vcpkg، Meson wraps |
| إنشاء مشروع | اكتب `Makefile` / `CMakeLists.txt`؛ `meson init` |
| التنسيق | `clang-format -i *.c *.h` (`.clang-format`) |
| الفحص | `clang-tidy *.c -- -std=c17`، `cppcheck --enable=all .` |
| التحليل الساكن | `gcc -fanalyzer`، `scan-build make` |

```bash
mkdir hello && cd hello
printf '#include <stdio.h>\nint main(void){puts("hello");return 0;}\n' > main.c
cc -std=c17 -Wall -Wextra -O2 main.c -o hello && ./hello
```

## 4) بنية البرنامج والتعليقات والكلمات المحجوزة

البرنامج وحدة ترجمة واحدة أو أكثر (`.c`) تُترجم منفصلة ثم تُربط. واحدة فقط تُعرّف `main`.

```c
#include <stdio.h>       /* the preprocessor pastes the definitions */
#include "local.h"       /* quotes: current directory first */

#define MAX 100          /* object-like macro */

static int helper(int);  /* internal linkage: this TU only */

int main(int argc, char **argv) {
    (void)argv;              /* silence unused-parameter warnings */
    printf("%d\n", helper(MAX));
    return 0;                /* C99+: reaching end of main also returns 0 */
}
```

- التعليقات: `/* ... */` (لا تتداخل) و`// ...` (C99).
- المعرّفات: `[A-Za-z_][A-Za-z0-9_]*`، حساسة لحالة الأحرف؛ أول 31 محرفاً مهمة (ضمان C99). الأسماء التي تبدأ بـ`_` ثم حرف كبير، أو تحتوي `__`، محجوزة للتنفيذ.
- صيغ `main`: `int main(void)` و`int main(int argc, char **argv)`. استخدم `exit(EXIT_SUCCESS)` / `exit(EXIT_FAILURE)`؛ و`atexit(fn)` يعمل عند الخروج الطبيعي (وليس مع `_Exit` أو `abort` أو إشارة).

| المعيار | الكلمات المضافة |
|---|---|
| C89 | `auto break case char const continue default do double else enum extern float for goto if int long register return short signed sizeof static struct switch typedef union unsigned void volatile while` |
| C99 | `inline restrict _Bool _Complex _Imaginary` |
| C11 | `_Alignas _Alignof _Atomic _Generic _Noreturn _Static_assert _Thread_local` |
| C23 | `alignas alignof bool constexpr false nullptr static_assert thread_local true typeof typeof_unqual _BitInt _Decimal32 _Decimal64 _Decimal128` |

## 5) المعالج الأولي

استبدال نصي قبل التحليل؛ لا يعرف الأنواع ولا النطاقات.

```c
#include <stdio.h>        /* system paths: -I dirs and /usr/include */
#include "config.h"       /* current directory first, then -I paths */
#include_next <stdio.h>    /* GCC/Clang: continue after this directory */

#define BUFFER_SIZE 4096
#define SQUARE(x) ((x) * (x))            /* parentheses are mandatory */
#define MAX(a, b) ((a) > (b) ? (a) : (b))
#define ARRAY_LEN(a) (sizeof(a) / sizeof((a)[0]))
```

- الماكرو الشبيه بالدالة يقيّم وسيطه في كل ظهور: `SQUARE(i++)` يزيد مرتين. فضّل `static inline`.
- لا فاصلة منقوطة في التعريف؛ المستدعي يضيفها.
- الماكرو متعدد العبارات يحتاج `do { ... } while (0)`:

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

`#` و`##` يعملان في الماكرو الشبيه بالدالة فقط؛ `#` يجب أن يسبق وسيطاً، و`##` لا يكون أولاً ولا آخراً.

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

C23 يضيف `#elifdef NAME` و`#elifndef NAME` ويوحّد `#warning`. `defined(X)` هو المعامل الوحيد المسموح في `#if`.

| الماكرو | المعنى |
|---|---|
| `__STDC__`, `__STDC_VERSION__` | علم المطابقة؛ `199901L`، `201112L`، `201710L`، `202311L` |
| `__STDC_HOSTED__` | `1` لتنفيذ مستضاف كامل |
| `__FILE__`, `__LINE__` | الملف والسطر الحاليان |
| `__DATE__`, `__TIME__` | وقت الترجمة (يعطّل البناء القابل للتكرار) |
| `__func__` | اسم الدالة الحالية (`static const char[]` وليس ماكرو) |
| `__GNUC__`, `__clang__`, `__x86_64__` | كشف المترجم/المعمارية |
| `NDEBUG` | تعريفه يجعل `assert` لا تُنتج كوداً |
| `__has_include(<x.h>)` | C23/امتداد: فحص توفر الترويسة |

ماكروات X تحافظ على تناسق الجداول المتوازية:

```c
#define COLORS(X) X(RED, 0xFF0000) X(GREEN, 0x00FF00) X(BLUE, 0x0000FF)
#define AS_ENUM(name, value) COLOR_##name,
enum Color { COLORS(AS_ENUM) COLOR_COUNT };
#define AS_NAME(name, value) [COLOR_##name] = #name,
static const char *const color_names[] = { COLORS(AS_NAME) };
```

| المزلق | سيئ | جيد |
|---|---|---|
| أقواس ناقصة | `#define DOUBLE(x) x*2` → `DOUBLE(a+1)` = `a+1*2` | `((x)*2)` |
| تقييم مزدوج | `MAX(i++, j++)` | `static inline int max(int a, int b)` |
| بلا غلاف عبارة | `#define INIT() a=1; b=2;` يكسر `if` | `do { a=1; b=2; } while (0)` |
| فاصلة في الوسيط | `MIN((struct P){1,2}, q)` تقسم الوسائط | ضع الوسيط بين أقواس |
| حجب اسم | `#define len 10` ثم `int len;` | `const size_t len = 10;` |

الماكروات لا تُفحص أنواعها، ولا تظهر في المنقّح، وتتسرب لكل ملف يضم الترويسة. فضّل `enum` و`static const` و`static inline` عدا الترجمة الشرطية ولصق الرموز.

## 6) الأنواع والثوابت الحرفية

الأحجام وفق LP64 (Linux/macOS 64-bit). المعيار يضمن الحد الأدنى فقط: `char` = بايت، `short` ≥ 2، `int` ≥ 2، `long` ≥ 4، `long long` ≥ 8.

| النوع | البايت | المدى (نمطي) | ملاحظات |
|---|---|---|---|
| `_Bool` / `bool` | 1 | 0 أو 1 | `<stdbool.h>`؛ كلمة محجوزة في C23 |
| `char` | 1 | -128…127 أو 0…255 | الإشارة يحددها التنفيذ |
| `unsigned char` | 1 | 0…255 | نوع البايت |
| `short` / `unsigned short` | 2 | ±32 767 / 0…65 535 | |
| `int` / `unsigned` | 4 | ±2.1e9 / 0…4.29e9 | عادةً 32-bit |
| `long` / `unsigned long` | 8 | ±9.22e18 | 4 بايت على Windows 32-bit |
| `long long` | 8 | ±9.22e18 | 64-bit على الأقل |
| `float` / `double` | 4 / 8 | ~7 / ~15 خانة | IEEE-754 binary32 / binary64 |
| `long double` | 16 | ~18 خانة | x87 80-bit على x86-64 |
| `size_t` | 8 | 0…`SIZE_MAX` | `sizeof` وأحجام المصفوفات |
| `ptrdiff_t` | 8 | ± | فرق مؤشرين |
| `intptr_t` / `uintptr_t` | 8 | يحمل مؤشراً | `<stdint.h>` |
| `ssize_t` | 8 | ± | نتيجة `read`/`write` في POSIX |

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

المحارف الهاربة: `\n \t \r \0 \\ \' \" \a \b \f \v \xHH \ooo \uXXXX \UXXXXXXXX`. `'\0'` يُنهي النصوص؛ `'0'` تساوي 48. نصوص `char` العادية بايتات (UTF-8 على Linux)؛ `L"..."` نوعها `wchar_t[]` (4 بايت على Linux و2 على Windows)، و`u"..."` نوعها `char16_t[]`، و`U"..."` نوعها `char32_t[]`، و`u8"..."` بترميز UTF-8 (`char8_t[]` في C23).

- ترقية الأعداد الصحيحة: الأنواع الأضيق من `int` تُرقّى إلى `int` في الحساب.
- التحويلات الحسابية المعتادة تختار نوعاً مشتركاً (`int` → `unsigned` → `long` → `unsigned long` → `long long` → … → عشري). خلط المُوقَّع وغير المُوقَّع خطأ شائع.
- التحويل الصريح بلا فحص: `(uint8_t)x` يقتطع، `(int)ptr` يحدده التنفيذ، `(double)big_int` قد يفقد دقة.
- `(void)expr` يتجاهل القيمة. `void *` يتحول ضمنياً إلى أي مؤشر كائن (بخلاف C++).

## 7) المتغيرات والثوابت وفئات التخزين والمحددات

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

| فئة التخزين | النطاق | العمر | الارتباط | التهيئة |
|---|---|---|---|---|
| `auto` (افتراضي) | كتلة | كتلة | لا يوجد | غير محددة |
| `register` | كتلة | كتلة | لا يوجد | غير محددة |
| `static` (كتلة) | كتلة | البرنامج | لا يوجد | صفر |
| `static` (ملف) | ملف | البرنامج | داخلي | صفر |
| `extern` | ملف/كتلة | البرنامج | خارجي | صفر (التعريف) |
| `_Thread_local` | ملف/كتلة | الخيط | حسب التعريف | صفر |

- `const` تعني «لا يُعدَّل عبر هذا الاسم» وليست ثابتاً وقت الترجمة (`const int n = 10; int a[n];` مصفوفة VLA). استخدم `#define` أو `enum` أو `constexpr int n = 10;` في C23.
- `volatile` تجبر كل وصول على الذاكرة: سجلات memory-mapped وأعلام معالجات الإشارات. لا توفر ذرّية ولا ترتيباً بين الخيوط.
- `restrict` (C99) تعِد بعدم وجود aliasing عبر المؤشر؛ مخالفتها UB.
- `_Atomic` (C11) توفّر تحميلاً/تخزيناً/RMW ذرّياً.
- الحجب (shadowing) قانوني وصامت؛ `-Wshadow` ينبّه.

## 8) المعاملات والأولوية

| # | المعاملات | الترابط |
|---|---|---|
| 1 | `() [] -> .` واللاحقة `++ --` | يسار |
| 2 | `! ~ ++ -- + - * & (type) sizeof` (بادئة) | يمين |
| 3 | `* / %` | يسار |
| 4 | `+ -` | يسار |
| 5 | `<< >>` | يسار |
| 6 | `< <= > >=` | يسار |
| 7 | `== !=` | يسار |
| 8 | `&` | يسار |
| 9 | `^` | يسار |
| 10 | `\|` | يسار |
| 11 | `&&` | يسار |
| 12 | `\|\|` | يسار |
| 13 | `?:` | يمين |
| 14 | `= += -= *= /= %= &= \|= ^= <<= >>=` | يمين |
| 15 | `,` | يسار |

`*p++` تعني `*(p++)`؛ و`*p++ = *q++` تنسخ ثم تقدم المؤشرين. التحويل يلتصق أقوى من `*`؛ و`sizeof` أقوى من `*` لكن `sizeof *p` سليم. أضف أقواساً عند الشك. القسمة الصحيحة تقتطع نحو الصفر و`%` تتبع إشارة المقسوم.

```c
x |=  (1u << n);        /* set bit n */
x &= ~(1u << n);        /* clear bit n */
x ^=  (1u << n);        /* toggle bit n */
x & (x - 1)             /* clear lowest set bit (x != 0) */
x & -x                  /* isolate lowest set bit */
(x & (x - 1)) == 0      /* power of two (x != 0) */
__builtin_popcount(x)   /* GCC/Clang population count */
```

الإزاحة بمقدار `>= width` أو بعدد سالب UB؛ وإزاحة قيمة سالبة لليسار UB. استخدم الأنواع غير المُوقَّعة للبتات. القسمة على صفر UB، و`INT_MIN / -1` يفيض.

## 9) المؤشرات بعمق

المؤشر عنوان مع نوع يخبر المترجم كيف يفسر الكائن المشار إليه. كل مؤشر كائن 8 بايت على x86-64. المكدس ينمو لأسفل، الكومة لأعلى، العوامر في `.data`/`.bss`، النصوص في `.rodata`، والكود في `.text`.

```c
int a[5] = {10, 20, 30, 40, 50};
int *p = a;          /* &a[0] */
p + 2 == &a[2];      /* scaled by sizeof(int) */
*(p + 2) == a[2];    /* p[2] is defined as *(p + 2) */
p[2] == 2[p];        /* commutative, legal, unreadable */

int *end = a + 5;    /* one past the last element: form it, never dereference */
ptrdiff_t n = end - a;   /* 5 */
```

- الحساب معرّف داخل مصفوفة واحدة فقط (مع واحد بعد النهاية)؛ مقارنة مؤشرات من كائنات مختلفة UB.
- `p++` يتقدم `sizeof *p` بايت؛ `(char *)p + 1` يتقدم بايتاً واحداً.
- حساب `void *` امتداد GNU؛ الكود المحمول يحوّل إلى `char *`.
- تفكيك NULL أو مؤشر معلّق أو غير محاذٍ UB.

| | `int a[10]` | `int *p` |
|---|---|---|
| `sizeof` | 40 | 8 |
| قابل للإسناد | لا | نعم |
| نوع `&a` | `int (*)[10]` | `int **` |
| وسيط دالة | يصبح `int *` | `int *` |

المصفوفة **ليست** مؤشراً؛ إنها كائن متصل، وتتحول إلى مؤشر لأول عنصر في معظم التعبيرات — عدا `sizeof` و`_Alignof` و`&` وتهيئة نص حرفي.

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

`int (*f)(int)` مؤشر لدالة؛ `int *f(int)` دالة تُرجع `int *`. اقرأ التعريف من اليمين لليسار. اسم الدالة يتحول إلى مؤشر؛ `&f` و`f` نفس القيمة. النداء عبر نوع دالة خاطئ UB.

```c
const int *p1;        /* pointer to const int: *p1 = 5 is an error */
int *const p2;        /* const pointer: p2 = &y is an error */
const int *const p3;  /* both */
```

اقرأ من اليمين: `p3` مؤشر ثابت إلى int ثابت.

`NULL` قد يكون ثابتاً صحيحاً من النوع `int`، ما يكسر `_Generic` والوسائط المتغيرة. C23 يضيف `nullptr` من النوع `nullptr_t`: يتحول لأي مؤشر (وإلى `bool`) ولا يتحول أبداً إلى عدد صحيح. استخدم `nullptr` في C23 و`NULL` فيما عداه؛ واختبر بـ`if (!p)`.

Strict aliasing: المترجم يفترض أن مؤشرات الأنواع المختلفة لا تتشارك العنوان، لذا `*(uint32_t *)&f` UB. استخدم `memcpy(&bits, &f, sizeof bits)` أو `union` (مسموح في C) أو `-fno-strict-aliasing`. `char *` قد يشارك أي نوع.

## 10) المصفوفات والـstructs والـunions وحقول البت

```c
int a[5] = {1, 2, 3};              /* rest zero-initialized */
int b[] = {1, 2, 3};               /* size inferred: 3 */
int c[2][3] = {{1,2,3}, {4,5,6}};
char grid[3][4] = {"abc", "def"};  /* each row NUL-padded */
size_t n = sizeof a / sizeof a[0]; /* only for real arrays */

int vla[n];                        /* C99 VLA: stack, optional in C11 */
int *heap = malloc(n * sizeof *heap);
```

VLA تعيش على المكدس و`n` الكبيرة تُسقط البرنامج؛ C11 جعلتها اختيارية (`__STDC_NO_VLA__`). فضّل `malloc`.

```c
struct Point { int x, y; };

struct Point p = { .y = 2, .x = 1 };     /* designated initializer (C99) */
struct Point q = {0};                    /* all zero */
struct Point r = p;                      /* member-wise copy, padding included */
struct Point *pp = &p;
pp->x = 10;                              /* (*pp).x */
```

- إسناد الـstruct ينسخ الكائن كاملاً مع الحشو؛ لذا `memcmp` على structs غير موثوق.
- مرّر الـstructs الكبيرة بـ`const struct S *`؛ وأعد الصغيرة بالقيمة.
- الأعضاء تُرتَّب بترتيب التعريف مع حشو المحاذاة؛ رتّب الأكبر أولاً لتقليص الحجم. `offsetof(struct S, member)` يعطي الإزاحة بالبايت.
- الأعضاء المجهولة من struct/union (C11) تجعل `v.x` و`v.v[0]` نفس التخزين.

```c
union Value { int i; double d; char bytes[8]; };
union Value u = { .i = 42 };   /* one member active at a time */
u.d = 3.14;                    /* now i is invalid */

enum Kind { K_INT, K_DOUBLE };
struct Number { enum Kind kind; union { int i; double d; } as; };  /* tagged union */
```

قراءة عضو union غير آخر ما كُتب يحددها التنفيذ (معرّفة للبادئة المشتركة بين structs).

```c
struct Flags {
    unsigned ready : 1;
    unsigned mode  : 3;   /* 0..7 */
    unsigned       : 4;   /* unnamed padding */
    unsigned error : 1;
};
```

ترتيب حقول البت وامتدادها عبر وحدة التخزين يحدده التنفيذ: لا تستخدمها في صيغ الشبكة أو الملفات. لا يمكن أخذ عنوان حقل بت.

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

`sizeof(struct Str)` لا يشمل `data`؛ احجز `sizeof *p + n * sizeof p->data[0]`. هذا الـstruct لا يكون عنصر مصفوفة ولا عضواً في struct آخر.

Compound literals (C99): `(struct Point){1, 2}` و`(int[]){1,2,3}`. في نطاق الملف عمرها ثابت؛ وداخل دالة تعيش حتى نهاية الكتلة — لا تُرجع مؤشراً إليها.

## 11) النصوص و`<string.h>`

لا يوجد نوع نص في C: النص مصفوفة `char` منتهية بـ`'\0'`، وطوله يُحسب بالمسح.

```c
char a[] = "hello";       /* writable array, 6 bytes */
char *b = "hello";        /* literal: do NOT modify (UB) */
const char *c = "hello";  /* correct type for a literal */
strlen(a);                /* 5, excludes the terminator */
sizeof a;                 /* 6, includes it */
```

| الدالة | الوظيفة | المزلق |
|---|---|---|
| `strlen(s)` | الطول | O(n)؛ UB إن لم تُنهَ |
| `strcpy(d, s)` | نسخ | بلا فحص حدود |
| `strncpy(d, s, n)` | نسخ حتى `n` | لا يضع NUL إذا `strlen(s) >= n`؛ يحشو أصفاراً |
| `strcat(d, s)` | إلحاق | بلا فحص حدود |
| `strncat(d, s, n)` | إلحاق حتى `n` محرفاً | `n` عدد المحارف المتبقية لا حجم المخزن |
| `strcmp(a, b)` / `strncmp` | مقارنة | `<0`، `0`، `>0`؛ ليست حسب اللغة |
| `strchr(s, c)` / `strrchr` | أول/آخر ظهور | `NULL` إن غاب |
| `strstr(hay, needle)` | بحث فرعي | O(n·m) |
| `strtok(s, delim)` | تقسيم | يعدّل المدخل، غير قابل لإعادة الاستدعاء؛ استخدم `strtok_r` |
| `strspn` / `strcspn` / `strpbrk` | امتداد / أول محرف من مجموعة | |
| `memcpy(d, s, n)` | نسخ بايتات | UB عند التداخل؛ استخدم `memmove` |
| `memmove(d, s, n)` | نسخ آمن للتداخل | |
| `memcmp(a, b, n)` | مقارنة بايتات | ليست للـstructs ذات الحشو |
| `memset(p, c, n)` | تعبئة بايتات | `c` يُحوَّل إلى `unsigned char` |
| `memchr(s, c, n)` | البحث عن بايت | |
| `strerror(errnum)` | نص الخطأ | غير آمن للخيوط؛ `strerror_r` |
| `strdup(s)` | حجز ونسخ | POSIX، معياري في C23؛ على المستدعي التحرير |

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

لا تستخدم `gets` (أُزيلت في C11) ولا `sprintf` ولا `strcpy` ولا `strcat` على مدخل غير موثوق. `strncpy` ليست `strcpy` آمنة؛ بل لتعبئة حقل ثابت العرض.

```c
char buf[64];
int n = snprintf(buf, sizeof buf, "%s=%d", key, value);
if (n < 0) { /* encoding error */ }
if ((size_t)n >= sizeof buf) { /* truncated: need n + 1 bytes */ }

int need = snprintf(NULL, 0, "%d-%s", id, name);   /* sizing pass */
char *s = malloc((size_t)need + 1);
if (s) snprintf(s, (size_t)need + 1, "%d-%s", id, name);
```

مخزن نامٍ:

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

Unicode: UTF-8 هو المعتاد على Linux؛ `char` تحمل بايتاً، نقطة الترميز 1–4 بايت، و`strlen` تعد البايتات لا المحارف. `mbrtowc`/`wcrtomb` تحوّلان حسب اللغة الحالية (`setlocale(LC_ALL, "")`). `wchar_t` 4 بايت على Linux و2 على Windows — لا تكتبها في الملفات. لا regex في المكتبة المعيارية؛ POSIX `<regex.h>` (`regcomp`/`regexec`) أو PCRE2.

## 12) التحكم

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

- `break` يخرج من أقرب حلقة أو `switch`؛ `continue` يقفز للدورة التالية.
- لا توجد تسميات للخروج ولا `for...in`. استخدم `goto` لمخرج تنظيف واحد:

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

`goto` لا يقفز داخل كتلة، ولا فوق تعريف VLA، ولا فوق تهيئة متغيرة التعديل. وهو أسلوب التنظيف المعتاد في C (يُستخدم بكثافة في نواة Linux).

- `switch` يعمل على الأعداد الصحيحة فقط؛ تسميات `case` ثوابت صحيحة، وتكرارها خطأ.
- `-Wimplicit-fallthrough` يكشف `break` الناقص؛ و`[[fallthrough]];` (C23) توثّق السقوط المتعمد.
- مدى `case 1 ... 5:` امتداد GCC غير محمول.

## 13) الدوال

```c
static int add(int a, int b);                  /* prototype */
int add(int a, int b) { return a + b; }         /* definition */

void swap(int *a, int *b) { int t = *a; *a = *b; *b = t; }

void print_all(const int *arr, size_t n);       /* array decays: pass the size */
int *make_array(size_t n);
```

- كل الوسائط تُمرَّر بالقيمة؛ مرّر مؤشراً لتعديل كائن المستدعي.
- لا وسائط افتراضية ولا مسماة ولا تحميل زائد: استخدم أسماء مختلفة (`print_int`، `print_str`) أو `_Generic`.
- لا closures. مرّر `void *ctx` مع دالة النداء:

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

`va_arg` يجب أن يستخدم النوع المرفَّق (`float` → `double`، `short` → `int`). الدالة لا تعرف عدد الوسائط — مرّر العدد أو علامة نهاية، كما يفعل `printf` بصيغته. استخدم `va_copy` للمرور مرتين.

- `static inline` في الترويسة: ارتباط داخلي وسرعة بلا أخطاء تعريف مزدوج.
- `_Noreturn` / `[[noreturn]]` (C23) لدوال لا تعود (`exit`، `abort`، `longjmp`).
- الاستدعاء الذاتي يستهلك المكدس (عادةً 8 MB)؛ حوّل العمق الكبير إلى حلقة.
- `int f();` يعلن وسائط غير محددة ويعطّل الفحص — اكتب `(void)` عند عدم وجود وسائط.

## 14) وحدات الترجمة والترويسات والارتباط

```text
project/
├── include/mylib.h      # public declarations
├── src/mylib.c          # definitions
├── src/main.c
├── tests/test_mylib.c
├── Makefile
└── CMakeLists.txt
```

وحدة الترجمة هي ملف `.c` بعد المعالجة. كل وحدة تُترجم إلى ملف كائن؛ والرابط يحل الرموز بينها.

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

حارسات الترويسة (`#ifndef`/`#define`/`#endif`) معيارية؛ و`#pragma once` مدعومة في GCC وClang وMSVC لكنها غير معيارية — أسرع ومحصّنة ضد أخطاء الحارسة. لا تعرّف كائنات أو دوال غير inline في ترويسة: فقط تصريحات و`static inline` وماكروات وtypedefs.

| التصريح | الارتباط | مرئي من |
|---|---|---|
| `int f(void);` في نطاق الملف | خارجي | كل الوحدات |
| `static int f(void);` | داخلي | هذه الوحدة فقط |
| `extern int g;` | خارجي | تصريح فقط |
| `extern int g;` داخل كتلة | خارجي | يشير للعام |

- `static` في نطاق الملف تجعل الرمز خاصاً.
- التعريفات المؤقتة (`int x;`) تُدمج بين الوحدات؛ تعريفان مهيآن ينتجان خطأ رابط `multiple definition`.
- `inline` (C99) دقيقة: تعريف `inline` بلا `extern` لا يُصدر رمزاً خارجياً. ضع `static inline` في الترويسات والتعريفات العادية في ملف `.c` واحد.
- للتعامل مع C++: لفّ التصريحات في `extern "C" { ... }` إذا قد تُضم من C++. كود C لا يضم ترويسات C++.
- لا namespaces في C: ابدأ الرموز العامة باسم المكتبة (`mylib_push`) واجعل الداخلية `static`.

## 15) لا OOP — أساليب C

| مفهوم OOP | أسلوب C |
|---|---|
| class | `struct` + دوال حرة تأخذ مؤشراً |
| method | `int stack_push(Stack *s, int v);` |
| constructor | `stack_new()` تُرجع مؤشر كومة، أو `stack_init(&s)` |
| destructor | `stack_free(Stack *s)` — تُستدعى يدوياً |
| encapsulation | مؤشر معتم: `typedef struct stack stack;` في الترويسة |
| inheritance | تضمين الـstruct الأساسي كأول عضو |
| virtual method | struct من مؤشرات الدوال (vtable) |
| interface | vtable مع فحص `NULL`، أو مجموعة مؤشرات دوال |
| `this` | الوسيط الأول، عادةً `self` أو اسم النوع |

```c
/* opaque handle: caller cannot see the struct or its size */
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

لأن الأساس أولاً، يمكن تحويل `Base *` عائداً إلى `Derived *` — نمط `container_of` الشهير في نواة Linux:

```c
#define container_of(ptr, type, member) \
    ((type *)((char *)(ptr) - offsetof(type, member)))
```

كل `_new`/`_open`/`_create` تحتاج `_free`/`_close`/`_destroy` مقابلها، موثقة بجانب التصريح. التحرير اليدوي أكبر مصدر للتسريبات.

## 16) عمومية بلا قوالب

لا قوالب في C. الأدوات بالترتيب المفضل: `void *` + حجم العنصر (`qsort`، `bsearch`، الحاويات)، الماكروات، `_Generic` (C11)، وتوليد الكود (X-macros أو سكربت يُصدر `int_vec.h`).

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
/* _Generic: compile-time dispatch; each branch is a valid expression */
#define type_name(x) _Generic((x), \
    _Bool: "bool", char: "char", int: "int", unsigned: "unsigned", \
    long: "long", long long: "long long", float: "float", double: "double", \
    char *: "char *", const char *: "const char *", default: "other")
```

`typeof(expr)` في C23 يسهّل الحاويات المولدة بالماكرو:

```c
#define SWAP(a, b) do { typeof(a) _tmp = (a); (a) = (b); (b) = _tmp; } while (0)
```

`_Generic` تختار النوع بعد تحويل lvalue (إسقاط `const` العلوي وتحلل المصفوفات) ولا تختار على وسيطين دون تداخل. حاويات `void *` تفقد أمان الأنواع كلياً.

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

## 17) معالجة الأخطاء

لا استثناءات في C. الأخطاء تعود كقيم إرجاع أو وسائط إخراج أو عبر `errno`.

```c
#include <errno.h>
#include <string.h>

int fd = open(path, O_RDONLY);
if (fd < 0) {
    fprintf(stderr, "open %s: %s\n", path, strerror(errno));
    return -1;
}
```

1. أعد `0`/`-1` للفحوص و`NULL` للمؤشرات؛ ووثّق كل قيمة غير صفرية.
2. اضبط `errno = 0` قبل النداء إذا أردت تمييز «لا خطأ» عن قيمة قديمة.
3. `errno` ذات معنى بعد الفشل مباشرة فقط؛ أي نداء ناجح قد يستبدلها. احفظها قبل التنظيف.
4. لا تتجاهل قيمة إرجاع: glibc تعلّم `read` و`write` و`system` بـ`warn_unused_result` (`-Wunused-result`).

```c
/* cleanup ladder: single exit, reverse order of acquisition */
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

`setjmp`/`longjmp` توفّران خروجاً غير محلي:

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

`longjmp` تتخطى التنظيف (تسريبات، mutexات مقفلة)؛ والمتغيرات المحلية المعدلة بين `setjmp` و`longjmp` يجب أن تكون `volatile`. لا تستخدم `longjmp` من معالج إشارة (`sigsetjmp`/`siglongjmp` موجودة لكنها حساسة). استخدامات مشروعة: خروج المحلل، أطر الاختبار. فضّل تنظيف `goto` للأخطاء العادية.

```c
#include <assert.h>
assert(p != NULL);                                   /* runtime, removed by NDEBUG */
_Static_assert(sizeof(int) == 4, "need 32-bit int");  /* C11, compile time */
static_assert(sizeof(void *) == 8, "need 64-bit");    /* C23 spelling */
```

`assert` يجب ألا تحمل آثاراً جانبية: مع `-DNDEBUG` يختفي التعبير كلياً. استخدم `_Static_assert` لافتراضات التخطيط و`assert` لأخطاء المبرمج لا لمدخلات المستخدم.

| الرمز | القيمة | المعنى |
|---|---|---|
| `EPERM` / `ENOENT` | 1 / 2 | غير مسموح / لا يوجد ملف |
| `EINTR` | 4 | قاطعته إشارة — أعد المحاولة |
| `EIO` / `EBADF` | 5 / 9 | خطأ إدخال/إخراج / واصف سيئ |
| `EAGAIN` / `EWOULDBLOCK` | 11 | أعد المحاولة (غير حاجز، أنبوب فارغ) |
| `ENOMEM` | 12 | نفدت الذاكرة |
| `EACCES` | 13 | إذن مرفوض |
| `EFAULT` | 14 | عنوان سيئ |
| `EEXIST` | 17 | الملف موجود |
| `ENOTDIR` / `EISDIR` | 20 / 21 | ليس مجلداً / هو مجلد |
| `EINVAL` | 22 | وسيط غير صالح |
| `EMFILE` / `ENFILE` | 24 / 23 | حد الملفات للعملية / للنظام |
| `ENOSPC` | 28 | لا مساحة على الجهاز |
| `ESPIPE` | 29 | بحث غير قانوني (أنبوب، مقبس) |
| `EPIPE` | 32 | أنبوب مكسور (يرفع `SIGPIPE` أيضاً) |
| `EDOM` / `ERANGE` | 33 / 34 | نطاق رياضي / نطاق النتيجة |
| `ENOSYS` / `ENOTEMPTY` | 38 / 39 | غير منفذ / المجلد غير فارغ |
| `EOVERFLOW` / `EILSEQ` | 75 / 84 | قيمة كبيرة / تسلسل بايتات غير صالح |
| `EADDRINUSE` | 98 | العنوان مستخدم |
| `ENETUNREACH` / `EHOSTUNREACH` | 101 / 113 | الشبكة / المضيف غير قابل للوصول |
| `ECONNRESET` / `ETIMEDOUT` | 104 / 110 | أعاد الطرف الآخر الضبط / انتهت المهلة |
| `ECONNREFUSED` / `EINPROGRESS` | 111 / 115 | رُفض الاتصال / قيد التنفيذ |

الأرقام خاصة بـLinux؛ قارن دائماً بأسماء `E*`. `strerror(errno)` تعيد النص؛ و`perror(prefix)` تطبع `prefix: message` إلى stderr.

## 18) إدارة الذاكرة

| الدالة | الوظيفة | ملاحظات |
|---|---|---|
| `malloc(n)` | حجز `n` بايت | غير مهيأة؛ `NULL` عند الفشل |
| `calloc(n, sz)` | حجز وتصفير | تفحص فيض `n * sz` |
| `realloc(p, n)` | تغيير الحجم | قد تنقل؛ `realloc(p, 0)` يحدده التنفيذ |
| `free(p)` | تحرير | `free(NULL)` لا تفعل شيئاً؛ التحرير المزدوج UB |
| `aligned_alloc(align, n)` | كتلة محاذاة (C11) | `n` من مضاعفات `align` |
| `posix_memalign(&p, align, n)` | كتلة محاذاة (POSIX) | تعيد رمز خطأ لا `errno` |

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

- `malloc(0)` قد تعيد `NULL` أو مؤشراً فريداً؛ كلاهما صالح.
- `malloc` تعيد ذاكرة محاذاة لأي نوع أساسي (`max_align_t`، عادةً 16). استخدم `aligned_alloc`/`posix_memalign` لـSIMD (32/64) أو محاذاة الصفحات (`sysconf(_SC_PAGESIZE)`).
- `alloca` (GCC/Clang، غير معيارية) تحجز على المكدس وتُحرر عند العودة — لا تستخدمها في حلقة أو بأحجام غير محدودة.
- `free` تحتاج المؤشر نفسه الذي أعادته `malloc` (لا `p + 1`)؛ لا يوجد تحرير-وتصفير.

البِرك (pools) تحجز كتلة كبيرة وتوزع قطعاً ثابتة الحجم؛ والأرينات (arenas) تزيد إزاحة وتحرر كل شيء دفعة واحدة (مثالية لتحليل كل طلب). قائمة التحرير في البركة تُخزَّن داخل القطعة نفسها.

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

| الخطأ | المثال | الكشف |
|---|---|---|
| تسريب | `p = malloc(...)` ثم استبدال `p` | ASan/LSan، Valgrind |
| استخدام بعد التحرير | `free(p); p->x = 1;` | ASan، Valgrind |
| تحرير مزدوج | `free(p); free(p);` | ASan، إجهاض glibc |
| فيض/نقص الحدود | `a[n] = 0;` لمصفوفة `n` عنصراً | ASan، حماية المكدس |
| قراءة غير مهيأة | `int x; if (x) ...` | MSan، Valgrind |
| مؤشر معلّق | إرجاع `&local` | تحذير المترجم، ASan |
| تحرير غير متطابق | `free(p + 1)`، خلط الموزعات | ASan |
| فيض المكدس | استدعاء عميق، VLA كبيرة | انهيار، `ulimit -s` |
| تفتت | حجز/تحرير صغير مختلط الأحجام | arena أو pool |

```bash
cc -fsanitize=address,undefined -fno-omit-frame-pointer -g app.c   # ASan + UBSan
cc -fsanitize=memory -g app.c                                      # MSan (Clang)
cc -fsanitize=thread -g app.c                                      # TSan
valgrind --leak-check=full --track-origins=yes ./app
```

## 19) الإدخال/الإخراج: stdio وPOSIX

```c
#include <stdio.h>

printf("int=%d hex=%#x str=%s ptr=%p\n", 42, 42, "hi", (void *)&x);
fprintf(stderr, "error: %s\n", msg);
int n = snprintf(buf, sizeof buf, "%zu", len);   /* never sprintf */
puts("line");                                     /* adds '\n' */
fputs("no newline", stdout);
putchar('\n');
```

| الصيغة | النوع | الصيغة | النوع |
|---|---|---|---|
| `%d`, `%i` | `int` | `%zu` | `size_t` |
| `%u`, `%o`, `%x` | `unsigned` | `%zd` | `ssize_t` |
| `%ld`, `%lu` | `long` | `%jd` | `intmax_t` |
| `%lld`, `%llu` | `long long` | `%td` | `ptrdiff_t` |
| `%f`, `%e`, `%g`, `%a` | `double` | `%c` | `int` → `unsigned char` |
| `%Lf` | `long double` | `%s` | `char *` |
| `%p` | `void *` | `%n` | يكتب عدّاداً — **ممنوع** مع صيغ غير موثوقة |

العرض والدقة: `%08.3f`، `%-10s`، `%.*s` (الدقة من وسيط)، `%*d` (العرض من وسيط).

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

مزالق `scanf`: تعيد عدد الإسنادات (أو `EOF`)؛ `%s` بلا حد عرض (استخدم `%255s`)؛ `%c` لا تتخطى الفراغات (استخدم `" %c"`)؛ والتحويل الفاشل يترك المدخل في المخزن. `fgets` مع `strtol`/`strtod` أكثر متانة.

```c
size_t n = fread(buf, 1, sizeof buf, f);   /* items read; short at EOF/error */
if (n < sizeof buf && ferror(f)) { /* real error */ }
fwrite(buf, 1, n, f);
fflush(f);                                  /* flush the userspace buffer */
fseek(f, 0, SEEK_END);
long size = ftell(f);                       /* fseeko/ftello beyond 2 GB */
rewind(f);
```

- `feof` تصبح صحيحة فقط *بعد* قراءة تصل للنهاية؛ كرّر على نتيجة القراءة لا على `feof`.
- وضع النص مقابل الثنائي يهم على Windows (`\n` ↔ `\r\n`)؛ لا فرق على Linux.
- `fread`/`fwrite` لا تعرف الحشو ولا ترتيب البايتات؛ لا تكتب struct كما هو.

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
| المقبض | `FILE *` | `int fd` |
| التخزين المؤقت | في المستخدم، تلقائي | لا شيء (صفحات النواة فقط) |
| فتح/قراءة/كتابة | `fopen` / `fread` / `fwrite` | `open` / `read` / `write` |
| البحث | `fseek` / `ftell` | `lseek` / `pread` / `pwrite` |
| إضافات | تنسيق `printf` | `fcntl`، `poll`، `mmap`، مقابس، أنابيب |

تعامل دائماً مع `EINTR` والقراءات/الكتابات القصيرة. `O_CLOEXEC` يمنع تسرب الواصفات إلى أبناء `exec`؛ و`O_EXCL | O_CREAT` ينشئ ذرّياً (ملفات القفل). `fsync` تفرض الوصول للقرص؛ و`fdatasync` تتخطى البيانات الوصفية. الأذونات من وسيط `mode` في `open` (مثل `0644`) مقنّعة بـ`umask`.

## 20) نظام الملفات والمجلدات و`mmap`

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

`lstat` لا تتبع الروابط الرمزية. `st_mtim` (دقة نانوثانية) من POSIX.1-2008؛ و`st_mtime` بالثواني.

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

`readdir` تعيد تخزيناً داخلياً يُستبدل بالنداء التالي؛ انسخ `d_name` إن احتفظت به. ترتيب المجلد غير محدد. `getcwd(buf, size)` و`chdir(path)` و`realpath(path, NULL)` (محجوزة، حررها) تكمل التعامل مع المسارات؛ و`PATH_MAX` غير مضمون.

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

`MAP_PRIVATE` = نسخ عند الكتابة؛ `MAP_SHARED` = الكتابات مرئية لبقية التعيينات وللملف؛ `MAP_ANONYMOUS` مع `fd = -1` تعطي ذاكرة مصفّرة. الوصول بعد حجم الملف (مقرّباً لصفحة) يرفع `SIGBUS`. `msync(p, len, MS_SYNC)` تفرغ؛ و`madvise` تضبط الترقيم. `mmap` ليست أسرع تلقائياً من `read` — تتفوق في الوصول العشوائي للملفات الكبيرة والذاكرة المشتركة.

## 21) العمليات والإشارات والأنابيب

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

- `fork` تنسخ فضاء العناوين (نسخ عند الكتابة)؛ الابن يحصل على نسخ من الذاكرة والواصفات وتصرفات الإشارات.
- بين `fork` و`exec` الآمن فقط ما هو async-signal-safe: `exec*`، `_exit`، `dup2`، `close`، `write`.
- عائلة `exec`: `l` قائمة متغيرة، `v` مصفوفة، `p` تبحث في `PATH`، `e` بيئة صريحة.
- `system()` تشغّل `/bin/sh -c` — لا تمرر مدخلات غير موثوقة. `posix_spawn` بديل محمول وآمن للخيوط عن `fork` + `exec`.
- الأيتام يُتبنّون بـPID 1؛ والزومبي يبقى حتى ينتظر الأب. تجاهل `SIGCHLD` أو اجمع بـ`waitpid(-1, ..., WNOHANG)` في حلقة.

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

أغلق الأطراف غير المستخدمة وإلا لن يرى القارئ EOF أبداً. سعة الأنبوب 64 KiB افتراضياً؛ والكاتب يحجب عند الامتلاء.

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

المعالجات تستدعي فقط الدوال الآمنة للإشارات (`write`، `_exit`، `signal`، `sigaction`، ذرّيات على `sig_atomic_t`)؛ `printf` و`malloc` و`free` غير آمنة. `volatile sig_atomic_t` هو نوع العلم المحمول. الإشارات الشائعة: `SIGINT`، `SIGTERM`، `SIGKILL` (لا تُلتقط)، `SIGSEGV`، `SIGBUS`، `SIGPIPE`، `SIGCHLD`، `SIGHUP`، `SIGUSR1/2`. `SIGPIPE` تقتل افتراضياً — تجاهلها عند الكتابة للمقابس وعالج `EPIPE`. `kill(pid, sig)`، `raise(sig)`، `alarm(sec)`. فضّل `sigaction` على `signal` (دلالات محمولة، `SA_RESTART`، `SA_SIGINFO`).

## 22) التزامن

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

ترجم بـ`-pthread` (glibc تنفذ `<threads.h>` فوق pthreads).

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

| pthread | خيوط C11 | الغرض |
|---|---|---|
| `pthread_create` / `pthread_join` | `thrd_create` / `thrd_join` | بدء / انتظار |
| `pthread_mutex_t` | `mtx_t` | استبعاد متبادل |
| `pthread_cond_t` | `cnd_t` | متغير شرط |
| `pthread_rwlock_t` | — | قفل قراء/كتّاب |
| `pthread_once_t` | `once_flag` | تنفيذ مرة واحدة |
| `pthread_key_t` | `tss_t` | تخزين خاص بالخيط |
| `pthread_self` | `thrd_current` | معرّف الخيط الحالي |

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

| الترتيب | الضمانات | الاستخدام |
|---|---|---|
| `memory_order_relaxed` | ذرّية فقط بلا ترتيب | عدادات وإحصاءات |
| `memory_order_acquire` | الوصولات اللاحقة بعد التحميل | جهة المستهلك |
| `memory_order_release` | الوصولات السابقة قبل التخزين | جهة المنتج |
| `memory_order_acq_rel` | كلاهما | قراءة-تعديل-كتابة |
| `memory_order_seq_cst` | ترتيب كلي (افتراضي) | عند الشك |

`int` عادي مشترك بلا مزامنة = سباق بيانات = UB، حتى لو «عمل» على x86. `volatile` لا تصلح السباقات ولا تجعل الوصول ذرّياً. `atomic_flag` النوع الوحيد المضمون بلا أقفال (`atomic_is_lock_free` تفحص غيره). `atomic_thread_fence(order)` ترتب العمليات المحيطة.

| المشكلة | السبب | الحل |
|---|---|---|
| سباق بيانات | وصول بلا مزامنة | mutex أو ذرّيات؛ اكشفه بـTSan |
| جمود | أقفال بترتيب مختلف | ترتيب أقفال عالمي، try-lock بمهلة |
| استيقاظ ضائع | إشارة قبل الانتظار | شرط + mutex، أشر مع حمل القفل |
| تجويع | قفل أو جدولة غير عادلة | قفل عادل، طوابير |
| مشاركة كاذبة | متغيرات مستقلة على سطر تخزين واحد | حشو إلى 64 بايت (`alignas(64)`) |
| قطيع صاخب | `broadcast` لكثيرين | `signal` لواحد أو طابور لكل عامل |

بركة خيوط: مصفوفة عمال ثابتة، mutex واحد، متغير شرط واحد، وطابور مهام؛ العمال يكررون `while (!shutdown) { pop task or wait; run; }` ثم join.

## 23) الشبكات (مقابس POSIX)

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

- `htons`/`htonl` تحوّلان إلى ترتيب بايتات الشبكة؛ `ntohs`/`ntohl` تعيدان. دائماً للمنافذ والعناوين.
- `send`/`recv` مثل `write`/`read` مع أعلام؛ كلاهما قد يعيد عدداً قصيراً — كرّر. `shutdown(fd, SHUT_WR)` يرسل FIN مع إبقاء القراءة.
- `SOCK_DGRAM` = UDP: `sendto`/`recvfrom`، بلا اتصال وبلا ضمان تسليم.
- المهلات: `setsockopt(fd, SOL_SOCKET, SO_RCVTIMEO, &tv, sizeof tv)`، أو `poll`/`epoll` لعدد كبير من المقابس.
- العناوين: `inet_pton(AF_INET, "127.0.0.1", &addr.sin_addr)`، و`inet_ntop` للتنسيق.
- HTTP: تحليل سطور الحالة والترويسات و`Content-Length` وchunked يدوياً مشروع بحد ذاته — استخدم libcurl للعملاء، وlibevent/libuv أو إطار عمل للخوادم.
- TLS: لا دعم في المكتبة المعيارية. استخدم OpenSSL (`SSL_CTX_new`، `SSL_new`، `SSL_set_fd`، `SSL_read`/`SSL_write`) أو mbedTLS أو libsodium. تحقق من الشهادات دائماً (`SSL_CTX_set_verify` مع `SSL_VERIFY_PEER`).

## 24) الوقت والرياضيات والعشوائية والترميز والبيئة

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

`time_t` ثوانٍ منذ عصر Unix؛ و`clock()` تقيس زمن المعالج. `localtime`/`gmtime`/`strftime` غير آمنة للخيوط (POSIX تضيف `_r`). `CLOCK_MONOTONIC` لا تقفز — استخدمها للمهلات والقياسات. `nanosleep` (POSIX) أو `thrd_sleep` (C11) للنوم دون الثانية.

```c
#include <math.h>
double r = sqrt(2.0), p = pow(2.0, 10.0);
double h = hypot(3.0, 4.0);        /* 5.0, overflow-safe */
double m = fmod(7.0, 3.0);         /* 1.0 */
int    e = (int)lround(2.5);       /* 3: round half away from zero */
```

اربط بـ`-lm` على Linux. `isnan`، `isinf`، `isfinite`، `signbit`؛ و`NAN`، `INFINITY`، `HUGE_VAL`. لا تقارن العوائم بـ`==`؛ استخدم `fabs(a - b) <= 1e-9 * fmax(1.0, fmax(fabs(a), fabs(b)))`.

```c
#include <stdlib.h>
srand((unsigned)time(NULL));      /* seed once */
int r = rand() % 100;             /* poor quality and biased */
```

`rand()` غير آمنة للخيوط، غير تعمية، وقد يكون `RAND_MAX` 32767 فقط. استخدم `random()`/`srandom()` (POSIX)، `arc4random()` (BSD، glibc 2.36+)، أو مكتبة PRNG (xoshiro، PCG). للأمان استخدم `getrandom()` أو `/dev/urandom`. العشوائية المحدودة بلا انحياز = أخذ العينات بالرفض: اسحب `r`، ارفض `r >= RAND_MAX - RAND_MAX % n`، ثم `r % n`.

التعمية: لا دالة تعمية في المكتبة المعيارية. OpenSSL `SHA256(data, len, out)` أو `EVP_*` للتدفق؛ libsodium `crypto_generichash` (BLAKE2b). Hex: حلقة بـ`"0123456789abcdef"` أو `snprintf("%02x", byte)`. Base64: OpenSSL `EVP_EncodeBlock` أو جدول 3→4 بايت. كلمات المرور: لا تعمية عادية — Argon2 (libargon2) أو scrypt أو bcrypt. ترتيب البايتات: `htons`/`htonl` للشبكة؛ اكشفه بـ`__BYTE_ORDER__`.

```c
char *home = getenv("HOME");            /* NULL if unset; do not free */
setenv("MODE", "test", 1);              /* POSIX; overwrite = 1 */
extern char **environ;                  /* the whole environment */
```

`getopt` (POSIX) يحلل الأعلام: `while ((c = getopt(argc, argv, "vo:")) != -1)` مع `optind` و`optarg` و`opterr`؛ و`getopt_long` يضيف `--long`. رموز الخروج: `0` نجاح، `1` خطأ عام، `2` خطأ استخدام، `126` غير قابل للتنفيذ، `127` غير موجود، `128 + N` قُتل بالإشارة N. استخدم `EXIT_SUCCESS`/`EXIT_FAILURE` في C.

## 25) جولة في المكتبة المعيارية

| الترويسة | المحتويات الأساسية |
|---|---|
| `<stdio.h>` | `FILE`، `printf`/`snprintf`، `fopen`/`fclose`، `fgets`، `fread`/`fwrite`، `fseek`/`ftell`، `perror` |
| `<stdlib.h>` | `malloc`/`calloc`/`realloc`/`free`، `strtol`/`strtod`، `qsort`/`bsearch`، `rand`/`srand`، `exit`/`atexit`، `getenv`، `system` |
| `<string.h>` | `memcpy`/`memmove`/`memset`، `strlen`، `strcmp`، `strcpy`/`strncpy`، `strchr`/`strstr`، `strtok`، `strerror` |
| `<stdint.h>` / `<inttypes.h>` | `int8_t`…`uint64_t`، `intptr_t`، `INT32_MAX`، `SIZE_MAX`، `PRId64` |
| `<stddef.h>` | `size_t`، `ptrdiff_t`، `offsetof`، `NULL`، `max_align_t` |
| `<limits.h>` / `<float.h>` | `INT_MAX`، `CHAR_BIT`، `DBL_EPSILON`، `FLT_MAX` |
| `<stdbool.h>` / `<ctype.h>` | `bool`، `true`، `false`؛ `isdigit`، `isalpha`، `isspace`، `tolower` |
| `<math.h>` / `<time.h>` | `sqrt`، `pow`، `fabs`، `floor`، `fmod`؛ `time`، `clock_gettime`، `strftime` |
| `<assert.h>` / `<errno.h>` | `assert`، `static_assert`؛ `errno`، `EINVAL`، `ERANGE` |
| `<signal.h>` / `<setjmp.h>` | `signal`، `sigaction`، `sig_atomic_t`؛ `jmp_buf`، `setjmp`، `longjmp` |
| `<stdarg.h>` / `<stdatomic.h>` | `va_list`، `va_start`، `va_arg`؛ `atomic_int`، `memory_order_*` |
| `<threads.h>` / `<stdalign.h>` | `thrd_t`، `mtx_t`، `cnd_t`؛ `alignas`، `alignof` |
| `<uchar.h>` / `<wchar.h>` | `char16_t`، `char32_t`، `mbrtoc32`؛ النصوص العريضة |
| `<complex.h>` / `<locale.h>` | `double complex`، `cabs`؛ `setlocale`، `LC_ALL` |

POSIX تضيف `<unistd.h>`، `<fcntl.h>`، `<pthread.h>`، `<sys/socket.h>`، `<sys/stat.h>`، `<dirent.h>`، `<sys/mman.h>`، `<poll.h>`، `<regex.h>`، `<getopt.h>`.

## 26) الاختبار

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

| الإطار | ملاحظات |
|---|---|
| Unity | صغير، مناسب للأنظمة المدمجة، ماكروات تحقق |
| CMocka | بنمط Unity مع mocks |
| Check | عزل بـfork، تكامل autotools/CMake |
| Criterion | حديث، متوازٍ، معلمي، مخرجات TAP/JUnit |
| Greatest | ترويسة واحدة، بلا حجز |

اختبارات مدفوعة بجدول: مصفوفة من structs `{input, expected}` وحلقة واحدة. المحاكاة: اربط تنفيذاً بديلاً للاعتمادية، أو احقن مؤشرات دوال. التغطية:

```bash
cc -O0 -g --coverage -o test test.c && ./test
gcov test.c
lcov --capture --directory . --output-file coverage.info
genhtml coverage.info --output-directory out
```

التشويش: libFuzzer (`clang -fsanitize=fuzzer,address`) أو AFL++ — أعلى قيمة للاختبار في المحللات. القياس: `clock_gettime(CLOCK_MONOTONIC)`، تكرارات كثيرة، واجمع النتائج في مصرف `volatile` لمنع حذف الكود الميت.

## 27) البناء: المترجم وMake وCMake وpkg-config

| العلم | المعنى |
|---|---|
| `-std=c17` / `-std=c23` | معيار اللغة (`gnu17` يفعّل الامتدادات) |
| `-Wall -Wextra -Wpedantic` | مجموعة التحذيرات المعقولة |
| `-Werror` | التحذيرات أخطاء (في CI) |
| `-O0` / `-O1` / `-O2` / `-O3` / `-Os` / `-Og` | مستوى التحسين (`-Og` مناسب للتنقيح) |
| `-g` / `-g3` | معلومات التنقيح (`-g3` تشمل الماكروات) |
| `-DNAME=value` / `-UNAME` | تعريف / إلغاء ماكرو |
| `-I dir` / `-isystem dir` | مسار تضمين (النظام: تحذيرات مكتومة) |
| `-L dir` / `-lname` | مسار المكتبات / ربط مكتبة |
| `-c` / `-o file` | ترجمة فقط / اسم الخرج |
| `-E` / `-S` | معالجة فقط / إخراج التجميع |
| `-fPIC` / `-shared` | كود مستقل الموقع / مكتبة مشتركة |
| `-static` / `-pthread` | ربط ساكن / خيوط |
| `-fsanitize=address,undefined` | ASan + UBSan |
| `-fno-omit-frame-pointer` | إبقاء مؤشرات الإطار (المحللات، sanitizers) |
| `-flto` / `-march=native` | تحسين وقت الربط / ضبط لهذه الآلة |
| `-MMD -MP` | توليد ملفات `.d` لـMake |
| `-Wl,-rpath,'$ORIGIN/../lib'` | مسار بحث المكتبات وقت التشغيل |

تحذيرات إضافية: `-Wshadow -Wconversion -Wsign-conversion -Wcast-qual -Wstrict-prototypes -Wmissing-prototypes -Wformat=2 -Wundef -Wdouble-promotion`.

```bash
cc -std=c17 -O2 -fPIC -c foo.c bar.c            # objects
ar rcs libfoo.a foo.o bar.o                     # static library
cc main.o -L. -lfoo -o app

cc -shared -fPIC -Wl,-soname,libfoo.so.1 -o libfoo.so.1.0 foo.o bar.o
ln -sf libfoo.so.1.0 libfoo.so.1 && ln -sf libfoo.so.1 libfoo.so
cc main.o -L. -lfoo -Wl,-rpath,'$ORIGIN' -o app
```

- ساكنة: الكود يُنسخ في الملف التنفيذي، بلا اعتمادية وقت تشغيل، ملف أكبر، تبعات LGPL.
- مشتركة: نسخة واحدة في الذاكرة، تحديث بلا إعادة ربط، تحتاج `-fPIC` وحلاً وقت التشغيل (`ld.so`، `ldconfig`، `LD_LIBRARY_PATH`، rpath).
- `nm -D libfoo.so` تسرد الرموز الديناميكية المصدرة؛ `-fvisibility=hidden` مع `__attribute__((visibility("default")))` تصدّر الواجهة العامة فقط.
- لا تغيّر تخطيط struct عام أو توقيع دالة في مكتبة مشتركة دون رفع soname.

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

المتغيرات التلقائية: `$@` الهدف، `$<` أول متطلب، `$^` كل المتطلبات، `$*` الجذع. `=` توسيع مؤجل، `:=` فوري، `?=` إن لم يكن معرّفاً، `+=` إلحاق.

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

`pkg-config --cflags --libs libcurl` تطبع الأعلام؛ و`PKG_CONFIG_PATH` تضيف مجلدات `.pc`. في CMake استخدم `find_package(Threads REQUIRED)` مع `Threads::Threads` لـpthreads.

## 28) التنقيح والتحليل

```bash
cc -std=c17 -g3 -O0 -fno-omit-frame-pointer main.c -o main
gdb ./main
gdb --args ./main arg1 arg2
gdb ./main core
```

| أمر gdb | المختصر | الوظيفة |
|---|---|---|
| `run` | `r` | بدء البرنامج |
| `break main` / `break f.c:42` | `b` | نقطة توقف |
| `tbreak` | | نقطة توقف لمرة واحدة |
| `watch x` / `rwatch x` | | توقف عند الكتابة / القراءة |
| `continue` | `c` | متابعة |
| `next` / `step` | `n` / `s` | خطوة فوق / داخل |
| `finish` / `until 50` | | حتى العودة / حتى السطر 50 |
| `print x` / `print/x x` | `p` | تقييم، طباعة سداسية عشرية |
| `ptype struct S` | | عرض نوع |
| `info locals` / `info args` | | عرض المتغيرات |
| `x/16xb ptr` | | فحص 16 بايتاً من الذاكرة |
| `backtrace` / `frame 2` | `bt` | مكدس الاستدعاء / اختيار إطار |
| `list` / `disassemble` | `l` | المصدر / كود الآلة |
| `set var x = 5` / `call f(1)` | | تعديل متغير / استدعاء دالة |
| `info threads` / `thread 2` | | سرد / تبديل الخيوط |
| `attach PID` / `detach` | | الاتصال بعملية جارية |
| `layout src` | | واجهة TUI للمصدر |

تفريغات النواة: `ulimit -c unlimited` ثم `gdb ./app core` و`bt`. المسار في `/proc/sys/kernel/core_pattern`؛ وsystemd-coredump يخزنها في `/var/lib/systemd/coredump` (`coredumpctl gdb`).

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

Sanitizers أعلى قيمة: `-fsanitize=address` (فيض الحدود، UAF، التسريبات)، `undefined` (فيض موقّع، محاذاة خاطئة، تفكيك null)، `thread` (السباقات)، `memory` (قراءات غير مهيأة، Clang فقط). اضبطها بـ`ASAN_OPTIONS=detect_leaks=1:abort_on_error=1`.

## 29) الأداء

- قِس أولاً: `perf` أو `callgrind` أو مقياس `clock_gettime`. الحدس بشأن نقاط السخونة غالباً خاطئ.
- التعقيد يتغلب على التحسين الدقيق: ترتيب O(n log n) بدل O(n²)، جدول تجزئة بدل مسح خطي.
- محلية الذاكرة المؤقتة تحكم: وصول متسلسل، مصفوفات structs مقابل struct of arrays، أبقِ البيانات الساخنة تحت ~32 KiB لكل نواة (L1).
- الحجز مكلف: جمّع بالأرينات/البِرك، أعد استخدام المخازن، تجنب `malloc` في الحلقات الداخلية.
- `-O2` الخيار الافتراضي؛ `-O3` يساعد الحلقات القابلة للتوجيه وقد يضر؛ `-Os` للحجم؛ `-flto` للتضمين بين الوحدات؛ `-march=native` للبناء المحلي فقط.
- `restrict` و`const` تساعدان المحسّن؛ وتجنب تداخل مخازن الإدخال والإخراج.
- فضّل `memcpy`/`memset` على الحلقات اليدوية — libc تستخدم SIMD.
- توقع الفروع: رتب البيانات قبل الحلقات المتفرعة، واستخدم حساباً بلا فروع (`(x > y) - (x < y)`).
- الإدخال/الإخراج: stdio المخزنة أو `read`/`write` كبيرة؛ `mmap` للوصول العشوائي؛ `sendfile`/`splice` للنسخ الصفري.
- النصوص: خزّن `strlen`، تجنب `strcat` في الحلقات (O(n²))، واستخدم مخازن بادئتها الطول داخلياً.
- التزامن: قِس التوسع؛ عداد محمي بـmutex قد يكون أبطأ من خيط واحد. جزّئ العدادات، استخدم أرينات لكل خيط، وتجنب المشاركة الكاذبة.

## 30) الأمان

- **فيض المخازن**: كل نسخ يحتاج حجم وجهة — `snprintf`، `fgets`، `memcpy` بفحص؛ ابنِ بـ`-D_FORTIFY_SOURCE=3 -fstack-protector-strong`.
- **فيض الأعداد**: افحص قبل الحجز أو الفهرسة (`n > SIZE_MAX / size`)؛ استخدم `__builtin_add_overflow`/`__builtin_mul_overflow`.
- **صيغ الطباعة**: لا `printf(user_input)` — استخدم `printf("%s", user_input)`؛ و`%n` تكتب في الذاكرة.
- **حقن الأوامر**: `system()`/`popen()` تمران عبر `/bin/sh`؛ استخدم `execvp` بمتجه وسائط.
- **اجتياز المسارات**: ارفض `..`، حل بـ`realpath`، وتأكد أن الناتج تحت الجذر المقصود.
- **TOCTOU**: `access()` ثم `open()` سباق؛ افتح أولاً ثم `fstat` الواصف؛ واستخدم `O_NOFOLLOW`.
- **الأسرار**: لا تُودع المفاتيح؛ اقرأها من البيئة أو ملف `0600`؛ وامسحها بـ`explicit_bzero`/`memset_s` (`memset` العادية قد تُحذف بالتحسين).
- **التعمية**: لا شيء في المكتبة المعيارية. استخدم libsodium أو OpenSSL؛ لا تخترع شيفرة؛ وقارن MACs بزمن ثابت (`CRYPTO_memcmp`، `sodium_memcmp`).
- **العشوائية**: `rand()` متوقعة؛ استخدم `getrandom()`/`arc4random_buf()` للرموز.
- **الملفات**: أنشئ بأضيق وضع، احترم `umask`، واستخدم `mkstemp` (لا `tmpnam`).
- **الاعتماديات**: تتبع الإصدارات، شغّل `cve-bin-tool` أو `osv-scanner`؛ واربط ديناميكياً لتحديثات الأمان.
- **التقوية**: `-fPIE -pie`، `-Wl,-z,relro,-z,now`، `-fstack-clash-protection`، `-D_FORTIFY_SOURCE=3`.

## 31) الأساليب والتنسيق

- `snake_case` للدوال والمتغيرات والأنواع (`typedef struct foo foo;`)؛ و`UPPER_CASE` للماكروات وثوابت enum.
- ابدأ الرموز العامة باسم المكتبة (`mylib_push`)؛ واجعل الباقي `static`.
- ترويسة واحدة لكل وحدة، حارسات تضمين، تصريحات فقط؛ اضمم ما تستخدمه.
- أعد حالة `int` (`0` نجاح، `-1` خطأ مع `errno`)، أو مؤشراً بـ`NULL` عند الفشل.
- استخدم تنظيف `goto` في الدوال التي تكتسب أكثر من مورد.
- `const` على كل مؤشر لا تعدله؛ و`static` على كل دالة داخلية.
- فضّل `sizeof *p` على `sizeof(type)`؛ و`size_t` للأحجام والفهارس.
- هيّئ عند التعريف؛ واستخدم `{0}` للـstructs.
- أبقِ الدوال تحت ~50 سطراً؛ مالك واحد للحجز لكل كائن؛ ووثّق الملكية عند التصريح.
- ترجم بـ`-Wall -Wextra -Wpedantic -Werror` في CI وشغّل sanitizers في كل اختبار.
- نسّق بـ`clang-format` وافرضه في CI.

## 32) المزالق الشائعة

| المزلق | المثال | الحل |
|---|---|---|
| إسناد في الشرط | `if (x = 5)` | `if (x == 5)`، `-Wparentheses` |
| `break` ناقص | `switch` يسقط | `-Wimplicit-fallthrough`، `[[fallthrough]]` |
| `sizeof` مؤشر | `malloc(sizeof p)` | `malloc(sizeof *p)` |
| خطأ حد واحد | `for (i = 0; i <= n; i++) a[i]` | `i < n` |
| خلط موقّع/غير موقّع | `for (unsigned i = n; i >= 0; i--)` بلا نهاية | `int i` أو `i != 0` |
| `strncpy` بلا إنهاء | `strncpy(dst, src, sizeof dst)` | `snprintf(dst, sizeof dst, "%s", src)` |
| `scanf("%d", x)` | نسيان `&` | `scanf("%d", &x)` مع فحص الإرجاع |
| `gets` | قراءة بلا حد | `fgets(buf, sizeof buf, stdin)` |
| مؤشر معلّق | إرجاع `&local` | نسخة كومة أو تعبئة مخزن المستدعي |
| استخدام بعد التحرير | `free(p); p->x = 1;` | `p = NULL`، ASan |
| تحرير مزدوج | مالكان يحرران مؤشراً | ملكية واحدة، `p = NULL` |
| تسريب في مسار الخطأ | `return` مبكر يتخطى `free` | تسمية تنظيف واحدة |
| فيض عدد صحيح | `int mid = (lo + hi) / 2` | `lo + (hi - lo) / 2` |
| قراءة غير مهيأة | `int x; if (x) ...` | هيّئ؛ MSan/Valgrind |
| مساواة عوائم | `if (f == 0.1)` | مقارنة بإبسيلون |
| `strlen` في حلقة | `for (i = 0; i < strlen(s); i++)` | خزّن الطول |
| تقييم ماكرو مزدوج | `MAX(i++, j++)` | دالة inline |
| تسريب `realloc` | `p = realloc(p, n)` | استخدم مؤقتاً |
| نوع `printf` خاطئ | `printf("%d", (long)x)` | طابق الصيغة، `-Wformat` |
| نسيان `fclose`/`close` | نفاد الواصفات | سلم تنظيف |
| إشارة `char` | `int c = getchar(); if (c == EOF)` | خزّن في `int` |
| إزاحة UB | `1 << 31` على `int` | `1u << 31` |
| strict aliasing | `*(float *)&i` | `memcpy` |

## 33) ملحق الأوامر

```bash
# build and run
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

# debugging
gdb ./main
gdb -p $(pidof main)
coredumpctl gdb

# inspecting executables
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

# coverage and analysis
cc --coverage -g main.c -o main && ./main && gcov main.c
perf record -g ./main && perf report
```

## 34) المصادر الرسمية

- معيار ISO C (C23): <https://www.iso.org/standard/82075.html>؛ WG14: <https://www.open-std.org/jtc1/sc22/wg14/>
- مرجع cppreference لـC: <https://en.cppreference.com/w/c>
- دليل GCC: <https://gcc.gnu.org/onlinedocs/gcc/>
- توثيق Clang: <https://clang.llvm.org/docs/>
- دليل GNU C Library: <https://www.gnu.org/software/libc/manual/>
- POSIX.1-2017: <https://pubs.opengroup.org/onlinepubs/9699919799/>
- صفحات man في Linux: <https://man7.org/linux/man-pages/>
- دليل Valgrind: <https://valgrind.org/docs/manual/manual.html>
- توثيق GDB: <https://sourceware.org/gdb/documentation/>
- توثيق CMake: <https://cmake.org/documentation/>
- دليل GNU Make: <https://www.gnu.org/software/make/manual/>
- AddressSanitizer: <https://github.com/google/sanitizers/wiki/AddressSanitizer>




