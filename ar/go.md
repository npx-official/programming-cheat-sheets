# Go — Cheat Sheet

> Go 1.24 / 1.25 · اللغة والمكتبة القياسية والتزامن وسلسلة الأدوات والأمان في ملف واحد.

## 1) نظرة عامة

| الجانب | التفصيل |
|---|---|
| النموذج | أمري (imperative) متزامن موجّه للتركيب؛ لا أصناف ولا وراثة ولا استثناءات |
| نظام الأنواع | ثابت وشديد؛ تحويلات صريحة؛ الواجهات تُحقَّق ضمنياً (بنيوياً) |
| التنفيذ | مُجمَّع مسبقاً إلى ثنائي أصيل ثابت؛ بناء سريع جداً |
| الذاكرة | جامعة قمامة (GC) متزامنة mark-sweep؛ تحليل الهروب يختار المكدّس أو الكومة |
| التزامن | Goroutines وقنوات (CSP) إضافة إلى `sync` و`sync/atomic` و`context` |
| الإصدارات | 1.22 (فبراير 2024)، 1.23 (أغسطس 2024)، 1.24 (فبراير 2025)، 1.25 (أغسطس 2025)؛ وعد توافق Go 1 |
| الاستخدامات الشائعة | واجهات CLI وAPI وخدمات شبكية، أدوات بنية تحتية/DevOps، خلفيات سحابية |

```go
import "runtime"
runtime.Version()   // "go1.25.0"
runtime.GOOS        // "linux"
runtime.GOARCH      // "amd64"
runtime.NumCPU()    // logical CPUs
```

> تصمّم Go لصالح كود مقروء صريح: `gofmt` ينهي جدالات التنسيق، والأخطاء قيم عادية، والقاعدة: لا تتواصل بمشاركة الذاكرة؛ شارك الذاكرة بالتواصل.

## 2) التثبيت وسلسلة الأدوات

```bash
# Install from https://go.dev/dl/ (official installer or tarball).
go version
go env GOROOT GOPATH GOMODCACHE GOPROXY GOTOOLCHAIN
go env -w GOFLAGS=-mod=mod        # persist a setting in the user env file
go env -u GOFLAGS                 # remove it
# Side-by-side versions using the official wrapper:
go install golang.org/dl/go1.24.6@latest && go1.24.6 download
# Version managers: asdf, mise, or the toolchain line in go.mod (Go 1.21+).
```

| الأداة | الدور |
|---|---|
| `go build` | ترجمة الحزم والاعتماديات |
| `go run` | الترجمة إلى مجلد مؤقت ثم التنفيذ |
| `go install` | الترجمة والتثبيت في `GOBIN` (أو `GOPATH/bin`) |
| `go test` | الاختبارات والقياس المرجعي وfuzz والتغطية |
| `gofmt` و`go vet` | التنسيق القياسي وفحوص ساكنة مدمجة |
| `go doc` و`go tool` | وثائق الطرفية؛ و`pprof` و`trace` و`cover` و`nm` و`objdump` |

```bash
go mod init example.com/app     # create go.mod
go mod tidy                     # add missing, drop unused requirements
go mod download                 # fetch modules into the module cache
go mod vendor                   # copy dependencies into vendor/
go mod verify                   # verify the module cache
go mod why -m github.com/x/y    # why is this module needed
go list -m all                  # selected versions of the module graph
go get github.com/google/uuid@latest
go get github.com/x/y@v1.2.3
go get github.com/x/y@none       # remove a dependency
go mod edit -replace=old=new@v0.0.0
```

```bash
go run .                 # compile and run the current package
go run ./cmd/api         # run a specific package
go build -o bin/app .    # build one binary
go build ./...           # build every package (discard binaries)
go install ./cmd/...     # build and install binaries
gofmt -l -w .            # list, then rewrite, unformatted files
go fmt ./...             # gofmt wrapper
go generate ./...        # run //go:generate directives
go doc fmt.Println
go clean -cache -testcache -modcache
```

> يعمل `go install pkg@version` خارج أي وحدة، وهو طريقة تثبيت أدوات CLI: `go install golang.org/x/tools/gopls@latest`.

### GOPATH مقابل الوحدات (modules)

```text
GOPATH mode (pre-1.11, off by default since 1.16)     modules
code lived in $GOPATH/src/<import path>               any directory with go.mod
dependencies in $GOPATH/src, no versions              go.mod + go.sum, module cache
GO111MODULE=off/on/auto                               modules always on (1.16+)
```

ما يزال `GOPATH` يوفّر `GOPATH/bin` (الثنائيات المثبّتة) و`GOPATH/pkg/mod` (ذاكرة الوحدات المنزّلة `GOMODCACHE`).

## 3) بنية البرنامج والتعليقات والمعرّفات

```go
// Package main is a command.
package main
import (
    "fmt"
    "os"
)
const version = "1.0.0"
// main is the entry point of an executable.
func main() {
    if len(os.Args) > 1 && os.Args[1] == "--version" { fmt.Println(version); return }
    fmt.Println("hello")
}
```

- يبدأ كل ملف بـ `package name`؛ والتنفيذيات تستخدم `package main` إضافة إلى `func main()`.؛ لا تأخذ `main` وسائط ولا تعيد شيئاً؛ أكواد الخروج تأتي من `os.Exit`.
- التعليقات: `//` سطر و`/* */` كتلة. تعليقات الوثائق تبدأ باسم المعلَن: `// Parse reads ...`.؛ التوجيهات (directives): `//go:build linux` و`//go:generate stringer -type=Kind` و`//go:embed`.
- تُدرَج فاصلات منقوطة ضمنياً في نهايات الأسطر بعد رموز معيّنة؛ ويجب أن يبقى قوس الفتح في السطر نفسه مع `if`/`for`/`func`/`switch`.

المعرّفات: حروف Unicode وأرقام و`_`؛ لا تبدأ برقم؛ حسّاسة لحالة الأحرف. المُصدَّر (exported) يبدأ بحرف كبير (مرئي خارج الحزمة) وغير المُصدَّر يبدأ بحرف صغير.
الكلمات المحفوظة (25): `break case chan const continue default defer else fallthrough for func go goto if import interface map package range return select struct switch type var`.
المعرّفات المعلنة مسبقاً: `any bool byte comparable complex64 complex128 error float32 float64 int int8 int16 int32 int64 rune string uint uint8 uint16 uint32 uint64 uintptr` إضافة إلى `true false iota nil` إضافة إلى `append cap clear close complex copy delete imag len make max min new panic print println real recover`.

ترتيب الملف المعتاد: جملة الحزمة، الاستيرادات، الثوابت، المتغيرات، الأنواع، الدوال.

## 4) الأنواع والقيم الحرفية

| النوع | الحجم | المدى / ملاحظات |
|---|---|---|
| `int8`/`int16`/`int32`/`int64` | 1/2/4/8 بايت | −128…127؛ −32,768…32,767؛ −2³¹…2³¹−1؛ −2⁶³…2⁶³−1 |
| `int` | 4 أو 8 بايت | حجم كلمة المنصة (64 بت في معظم الأهداف) |
| `uint8`/`uint16`/`uint32`/`uint64` | 1/2/4/8 بايت | 0…255 (`byte`)؛ 0…65,535؛ 0…2³²−1؛ 0…2⁶⁴−1 (`rune` هو `int32`) |
| `uintptr` | كلمة | عدد صحيح لبتات المؤشر، لاستخدام `unsafe` فقط |
| `float32` | 4 بايت | ~7 أرقام عشرية |
| `float64` | 8 بايت | ~15–17 رقماً عشرياً، IEEE-754 مزدوج |
| `complex64` / `complex128` | 8 / 16 بايت | `complex(float32, float32)` / `complex(float64, float64)` |
| `bool` | 1 بايت | `true` و`false` |
| `string` | ترويسة 16 بايت | تسلسل بايتات UTF-8 غير قابل للتعديل |

```go
// integer literals
42, 0b1010, 0o755, 0x1F, 1_000_000
// floating point
3.14, 1e-9, .5, 0x1p-2
// runes and strings
'A', '\n', '\u00e9', '\x41'
"text", "quote: \"", `raw\nstring`
// composite literals
[3]int{1, 2, 3}; []string{"a", "b"}
map[string]int{"a": 1}; struct{ X int }{1}
```

قيمنا الصفرية (zero values):

```go
var i int              // 0
var f float64          // 0
var s string           // ""
var b bool             // false
var p *int             // nil
var sl []int           // nil, len 0, cap 0
var m map[string]int   // nil: reads work, writes panic
var c chan int         // nil: send and receive block forever
var fn func()          // nil: calling panics
var iface any          // nil
```

التحويلات دائماً صريحة:

```go
i := 42
f := float64(i)
u := uint8(300)          // 44 — truncation, no error
s := string(rune(65))    // "A"
b := []byte("abc")
r := []rune("héllo")
x := any(3.14)
n := x.(float64)         // panics if the dynamic type is not float64
n, ok := x.(float64)     // safe form
const big = 1 << 40
var small int32 = int32(big) // compiles only if the value fits
```

لا تحويل رقمي ضمني: يلزم `int64(myInt32)`. الثوابت غير المُنمَّطة (untyped) تتحوّل تلقائياً عند قابلية التمثيل.

الأنواع المُعرَّفة مقابل الأسماء المستعارة:

```go
type Celsius float64          // new defined type; distinct from float64
type ID = int64               // alias: identical to int64
type Handler func(*Request)   // function type
type Grid [][]int             // slice type
func (c Celsius) String() string { return fmt.Sprintf("%.1f°C", float64(c)) }
```

لنوع `Celsius` نوع أساسي `float64` لكنه لا يرث عملياته: يلزم `float64(c) + 1.0`.

تأكيد النوع وتبديل الأنواع (type switch):

```go
var v any = "hi"
s, ok := v.(string)
switch x := v.(type) {
case string:
    fmt.Println("string", x)
case int, int64:
    fmt.Println("integer")       // x keeps the interface type here
case nil:
    fmt.Println("nil")
default:
    fmt.Printf("other %T\n", x)
}
```

`iota` (ترقيم داخل كتلة `const`):

```go
type Weekday int
const (
    Sunday Weekday = iota  // 0
    Monday                 // 1
    Tuesday                // 2
)
const (
    _  = iota              // skip 0
    KB = 1 << (10 * iota)  // 1024
    MB                     // 1048576
    GB
)
type Flag uint8
const (
    Read  Flag = 1 << iota // 1
    Write                  // 2
    Exec                   // 4
)
```

الأنواع القابلة للمقارنة: المنطقيات والأعداد والسلاسل والمؤشرات والقنوات والواجهات، والمصفوفات/البنى التي عناصرها/حقولها قابلة للمقارنة. الشرائح والخرائط والدوال تُقارَن بـ`nil` فقط.

## 5) المتغيرات والثوابت والنطاق

```go
var a int              // declared, zero value
var b, c = 1, "x"      // multiple, types inferred
var (
    d = 3.14
    e bool
)
f := 10                // short declaration: functions only
f, g := 20, 30         // at least one new variable on the left
_, _ = f, g            // blank identifier discards values
const Pi = 3.14159
const (
    A = 1
    B = A * 2
)
const MaxInt = int(^uint(0) >> 1)   // typed constant expression
```

- يتطلب `:=` متغيراً جديداً واحداً على الأقل، وهو ممنوع على مستوى الحزمة.؛ الإسناد جملة (statement)؛ و`a, b = b, a` يبدّل القيمتين.
- المتغيرات المحلية والاستيرادات غير المستخدمة أخطاء ترجمة؛ والإعلانات غير المستخدمة على مستوى الحزمة مقبولة.؛ النطاق: كتلة الحزمة، كتلة الدالة، كتل `if`/`for`/`switch`/`select`، و`{}` الصريحة.؛ التظليل (shadowing) يُنشئ متغيراً جديداً في الكتلة الداخلية:

```go
err := do()
if err != nil {
    err := wrap(err)   // new err; the outer one is untouched (often a bug)
    _ = err
}
```

- تُهيَّأ متغيرات مستوى الحزمة بترتيب الاعتماد ثم ترتيب المصدر؛ وتعمل `init()` بعد المتغيرات وقبل `main` بترتيب الاستيراد.؛ يتطلب `const` قيمة ثابتة وقت الترجمة؛ استخدم `var` لقيم وقت التشغيل.؛ العمر: تهرب القيمة المحلية إلى الكومة عندما يتجاوز عنوانها عمر الدالة.

## 6) المشغّلات

```go
a + b, a - b, a * b, a / b, a % b
a & b, a | b, a ^ b, a &^ b   // AND, OR, XOR, AND NOT (bit clear)
a << n, a >> n                // shifts; count must be unsigned or untyped
!ok, -x, +x, ^x               // logical NOT, negation, bitwise complement
&v, *p                        // address-of, dereference
<-ch                          // channel receive
a == b, a != b, a < b, a <= b, a > b, a >= b
a && b, a || b                // short-circuit
a = b, a += b, a -= b, a *= b, a /= b, a %= b
a &= b, a |= b, a ^= b, a &^= b, a <<= n, a >>= n
a++                           // statement only, not an expression
```

الأولوية من الأعلى إلى الأدنى:

| المستوى | المشغّلات |
|---|---|
| 5 | `* / % << >> & &^` |
| 4 | `+ - \| ^` |
| 3 | `== != < <= > >=` |
| 2 | `&&` |
| 1 | `\|\|` |

المشغّلات الأحادية `+ - ! ^ * & <-` تربط أشدّ من أي مشغّل ثنائي. استخدم الأقواس عند مزج `&` مع `==` أو الإزاحات مع الحساب.

- لا يوجد مشغّل شرطي ثلاثي: استخدم `if` أو دالة مساعدة.؛ لا تحميل زائد للمشغّلات؛ `+` تجمع السلاسل وتجمع الأعداد.؛ القسمة الصحيحة تقتطع نحو الصفر؛ و`%` يأخذ إشارة المقسوم.؛ `==` يقارن البنى/المصفوفات حقلاً بحقل؛ والشرائح والخرائط والدوال غير قابلة للمقارنة إلا بـ`nil`.
- مساواة المؤشرات تقارن العناوين لا القيم المُشار إليها.

## 7) السلاسل النصية والنص

```go
s := "héllo"
len(s)                     // 6 bytes, not 5 runes
s[0]                       // byte 0x68 ('h')
s[1:3]                     // "é" (2 bytes)
for i, r := range s {      // i = byte index, r = rune
    fmt.Println(i, r)
}
[]rune(s)                  // [104 233 108 108 111]
string([]rune(s)[1:])      // "éllo"
utf8.RuneCountInString(s)  // 5
utf8.ValidString(s)        // true
```

السلاسل غير قابلة للتعديل. الجمع داخل حلقة `O(n²)` — استخدم `strings.Builder`:

```go
var b strings.Builder
b.Grow(64)
for i := 0; i < 3; i++ {
    fmt.Fprintf(&b, "item-%d,", i)
}
out := b.String()
b.Reset()
```

| الدالة | الغرض |
|---|---|
| `Contains` و`HasPrefix` و`HasSuffix` | اختبارات الاحتواء |
| `Index` و`LastIndex` و`Count` | المواضع والمرات |
| `Split` و`SplitN` و`Fields` | التقسيم على فاصل / مسافات بيضاء |
| `Join` و`Repeat` | التجميع |
| `Replace` و`ReplaceAll` و`NewReplacer` | الاستبدالات |
| `ToLower` و`ToUpper` و`EqualFold` | معالجة حالة الأحرف |
| `TrimSpace` و`Trim` و`TrimPrefix` و`TrimSuffix` | التشذيب |
| `Cut` و`CutPrefix` و`CutSuffix` | التقسيم حول فاصل (1.18/1.20) |
| `Map` | تحويل حرفاً بحرف (rune) |

```go
strconv.Itoa(42)                          // "42"
strconv.Atoi("42")                        // 42, nil
strconv.ParseInt("ff", 16, 64)            // 255, nil
strconv.ParseFloat("3.14", 64)            // 3.14, nil
strconv.FormatFloat(3.14159, 'f', 2, 64)  // "3.14"
strconv.ParseBool("true")                 // true, nil
strconv.Quote("a\nb")                     // "\"a\\nb\""
strconv.Unquote(`"hi"`)                   // hi, nil
```

أفعال `fmt`:

| الفعل | المعنى |
|---|---|
| `%v` | التنسيق الافتراضي |
| `%+v` | بنية مع أسماء الحقول |
| `%#v` | تمثيل بصيغة Go |
| `%T` | النوع الديناميكي |
| `%d` و`%b` و`%o` و`%x` و`%X` و`%c` | قواعد الأعداد الصحيحة؛ وrune كمحرف |
| `%q` | سلسلة/rune مقتبسة |
| `%s` و`%t` | سلسلة أو `[]byte`؛ ومنطقي |
| `%f` و`%.2f` و`%e` و`%g` و`%p` | أعداد عشرية؛ وعنوان مؤشر |
| `%w` | تغليف خطأ (في `fmt.Errorf` فقط) |
| `%08d` و`%-10s` و`%6.3f` | العرض والمحاذاة والدقة |
| `%%` | علامة نسبة حرفية |

```go
re := regexp.MustCompile(`(?P<year>\d{4})-(\d{2})`)
m := re.FindStringSubmatch("2026-12")
m[1]                                  // "2026"
re.MatchString("x")                   // bool
re.ReplaceAllString("a1b2", "#")      // "a#b#"
```

جمّع التعبيرات النمطية مرة واحدة على مستوى الحزمة؛ و`MustCompile` يُهلع (panic) على النمط غير الصالح.

```go
unicode.IsLetter(r), unicode.IsDigit(r), unicode.IsSpace(r)
unicode.ToUpper(r)
utf8.DecodeRuneInString(s)
```

استخدم `unicode/utf8` للتحقق من الصلاحية وعدّ الحروف؛ وتضيف `golang.org/x/text` طيّ حالة الأحرف والتطبيع (normalization).

## 8) المجموعات

المصفوفات ثابتة الطول ودلالتها بالقيمة:

```go
var a [3]int              // [0 0 0]
b := [3]int{1, 2, 3}
c := [...]int{1, 2, 3}    // length inferred
a == b                    // element-wise comparison
```

الإسناد واستدعاءات الدوال تنسخ المصفوفة كاملة. استخدم الشرائح في الواجهات البرمجية.

الشرائح ترويسة 24 بايت (مؤشر، len، cap) فوق مصفوفة داعمة:

```go
s := []int{1, 2, 3}
s = append(s, 4, 5)
s[1:3]                     // shares the backing array
s[:2], s[2:], s[:0]
s[1:3:4]                   // full slice expression: cap limited to 3
len(s), cap(s)
copy(dst, src)             // copies min(len(dst), len(src))
s = slices.Clone(s); s = slices.Delete(s, 1, 3) // remove [1,3)
slices.Contains(s, 4); slices.Index(s, 4)
slices.Sort(s)
slices.SortFunc(people, func(a, b Person) int { return cmp.Compare(a.Age, b.Age) })
slices.BinarySearch(s, 4)  // (index, found)
slices.Equal(a, b); slices.Max(s), slices.Min(s)
```

يضاعف `append` الشرائح الصغيرة وينمّي الكبيرة بنحو 25%؛ والسعة تفصيل تنفيذي. و`make([]T, 0, n)` يتجنّب النسخ المتكرر.

فخّ الاستعارة (aliasing) — الشرائح الفرعية تشارك الذاكرة نفسها:

```go
a := []int{1, 2, 3, 4}
b := a[1:3]        // len 2, cap 3, same memory
b = append(b, 99)  // writes a[3]
// a is now [1 2 3 99]
```

انسخ عند الحاجة إلى الاستقلال: `b := slices.Clone(a[1:3])`. والشريحة الفرعية تُبقي المصفوفة الداعمة كاملة حيّة؛ انسخها إن كانت طويلة العمر وصغيرة.

الخرائط:

```go
m := make(map[string]int)
m["a"] = 1
v := m["a"]
v, ok := m["missing"]      // 0, false
delete(m, "a")
clear(m)                   // 1.21
len(m)
for k, v := range m { }    // iteration order is randomized
```

- المفاتيح يجب أن تكون قابلة للمقارنة؛ والقيم أي نوع.؛ قراءة خريطة `nil` سليمة؛ والكتابة تُهلع — دائماً `make` أو حرفية (literal).؛ يعمل `m[k]++` (قراءة-تعديل-كتابة).؛ عناصر الخرائط غير قابلة للعنونة: `m["a"].Field = 1` لا يُترجم؛ خزّن مؤشراً أو أعد إسناد البنية كاملة.
- المجموعات (sets): `set := map[string]struct{}{}`؛ والاختبار بـ`_, ok := set[k]`؛ والإزالة بـ`delete(set, k)`.

حزمتا `slices` و`maps` (منذ 1.21):

```go
slices.Sort, slices.Contains, slices.Index, slices.Compact, slices.Reverse
maps.Clone, maps.Copy, maps.Equal, maps.DeleteFunc
keys := slices.Collect(maps.Keys(m))   // 1.23: Keys returns iter.Seq
maps.Insert(dst, src)                  // 1.23
```

| العملية | مصفوفة | شريحة | خريطة |
|---|---|---|---|
| فهرسة / بحث | O(1) | O(1) | متوسط O(1) |
| append | — | مُطفأ O(1) | — |
| إدراج/حذف من الوسط | O(n) | O(n) | — |
| تكرار مرتّب | O(n) | O(n) | O(n log n) بعد فرز المفاتيح |
| الذاكرة | مضمّنة | ترويسة + مصفوفة داعمة | دلاء، بنحو 2× حمل زائد |

الحاويات:

```go
// container/heap: min-heap driven by Less
type IntHeap []int
func (h IntHeap) Len() int           { return len(h) }
func (h IntHeap) Less(i, j int) bool { return h[i] < h[j] }
func (h IntHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }
func (h *IntHeap) Push(x any)        { *h = append(*h, x.(int)) }
func (h *IntHeap) Pop() any { old := *h; n := len(old); x := old[n-1]; *h = old[:n-1]; return x }
h := &IntHeap{3, 1, 2}
heap.Init(h)
heap.Push(h, 0)
min := heap.Pop(h).(int)
l := list.New()          // doubly linked list
l.PushBack(1)
l.PushFront(0)
for e := l.Front(); e != nil; e = e.Next() { fmt.Println(e.Value) }
r := ring.New(3)         // fixed-size circular buffer
```

تبني `container/heap` قوائم أولوية؛ و`container/list` نادراً ما يلزم (الشرائح أسرع)؛ و`container/ring` تناسب المخازن الدائرية الثابتة.

الفرز:

```go
sort.Ints(nums)
sort.Strings(names)
sort.Slice(people, func(i, j int) bool { return people[i].Age < people[j].Age })
sort.SliceStable(people, less)
sort.Search(n, func(i int) bool { return nums[i] >= target })
```

فضّل `slices.Sort` / `slices.SortFunc` (منذ 1.21) للشرائح المُنمَّطة؛ فـ`sort.Slice` يستخدم الانعكاس (reflection) وهو أبطأ.

المكرِّرات (iterators، منذ 1.23):

```go
func Backward[E any](s []E) iter.Seq[E] {
    return func(yield func(E) bool) {
        for i := len(s) - 1; i >= 0; i-- {
            if !yield(s[i]) { return }
        }
    }
}
for v := range Backward([]int{1, 2, 3}) {
    fmt.Println(v)
}
```

## 9) التحكم في التدفق

```go
if err := do(); err != nil {
    return err
}
if x := f(); x > 0 {
} else if x == 0 {
} else {
}
for i := 0; i < 10; i++ { }
for cond { }
for { break }
for i, v := range slice { _, _ = i, v }; for k, v := range m { _, _ = k, v }
for i, r := range str { _, _ = i, r }; for v := range ch { _ = v }
for i := range 5 { _ = i }     // 1.22: 0..4
for v := range seq { _ = v }   // 1.23: range over func
outer:
for i := 0; i < 3; i++ {
    for j := 0; j < 3; j++ {
        if j == 1 {
            continue outer
        }
        if i == 2 {
            break outer
        }
    }
}
```

```go
switch x {
case 1, 2:
case 3:
    fallthrough          // must be the last statement in the case
default:
}
switch {
case x > 10:
case x > 5:
default:
}
switch v := x.(type) {
case int:
    _ = v
case string:
    _ = v
case nil:
}
```

- يقيّم `switch` الحالات من الأعلى إلى الأدنى؛ والأولى المطابقة تفوز.؛ لا يُسمح بـ`fallthrough` في تبديل الأنواع ولا في الحالة الأخيرة.
- في تبديل الأنواع، يحمل `v` النوع المطابِق داخل كل حالة أحادية النوع؛ وفي حالة متعددة الأنواع يبقى على نوع الواجهة.؛ `break` داخل `select`/`switch` يكسر تلك الجملة؛ والتسميات تكسر الحلقة المغلِّفة.؛ لا يستطيع `goto` القفز فوق إعلانات متغيرات أو إلى داخل كتلة أخرى.

## 10) الدوال و`defer` و`panic`

```go
func add(a, b int) int { return a + b }
func divmod(a, b int) (q, r int) {
    q = a / b; r = a % b
    return // bare return uses the named results
}
func sum(nums ...int) int {
    total := 0
    for _, n := range nums { total += n }
    return total
}
sum(1, 2, 3)
xs := []int{1, 2, 3}
sum(xs...)               // spread a slice into a variadic parameter
func apply(f func(int) int, x int) int { return f(x) }
func counter() func() int {
    n := 0; return func() int { n++; return n }
}
```

يمكن للنتائج المسمّاة إضافة إلى `defer` تعديل الخطأ المُعاد:

```go
func readFile(name string) (data []byte, err error) {
    f, err := os.Open(name)
    if err != nil {
        return nil, err
    }
    defer func() {
        if cerr := f.Close(); cerr != nil && err == nil {
            err = cerr
        }
    }()
    return io.ReadAll(f)
}
```

قواعد `defer`:

- تُقيَّم الوسائط عند تنفيذ `defer` لا عند تنفيذ الاستدعاء المؤجَّل.؛ تعمل الاستدعاءات المؤجَّلة LIFO عند عودة الدالة، بما في ذلك أثناء `panic`.؛ الإغلاقات (closures) المؤجَّلة قد تعدّل النتائج المسمّاة.؛ `defer` داخل حلقة يؤجّل حتى عودة الدالة — استخرج دالة أو أغلق صراحة:

```go
for _, name := range names {
    func() {
        f, err := os.Open(name)
        if err != nil { return }
        defer f.Close()
        // use f
    }()
}
```

الهلع والاسترداد (panic/recover):

```go
func safeDiv(a, b int) (res int, err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("recovered: %v", r)
        }
    }()
    return a / b, nil
}
```

- يفكّ `panic` المكدّس مشغّلاً الاستدعاءات المؤجَّلة؛ والهلع غير المستردّ يُسقط البرنامج.؛ يعمل `recover` فقط عند استدعائه مباشرة من دالة مؤجَّلة؛ وفي غير ذلك يعيد `nil`.
- الهلع لأخطاء المبرمج ومخالفات الثوابت (invariants)، لا للإخفاقات المتوقعة.؛ كود المكتبات يعيد أخطاء؛ أما `main` وحدود الـgoroutines فقد تستردّ للتسجيل والخروج النظيف.؛ منذ 1.21 يصبح `panic(nil)` من نوع `*runtime.PanicNilError`، فيتحقق `recover() != nil`.

قيم الدوال وتعابير الأساليب:

```go
f := strings.ToUpper   // function value
g := p.Move            // method value: receiver bound now
h := (*Point).Move     // method expression: receiver is the first argument
h(&p, 1, 2)
```

لا معاملات افتراضية ولا وسائط مسمّاة عند الاستدعاء؛ والخيارات الوظيفية (§12) تحلّ محلها. الدوال العليا (higher-order) والمتغيرات المتغيرة (variadic) وإعادة القيم المتعددة هي التعبير المعياري.

## 11) الحزم والوحدات والرؤية

- حزمة واحدة لكل مجلد؛ وكل ملف في المجلد يشارك اسم الحزمة.؛ أسماء الحزم قصيرة وصغيرة الأحرف بلا شرطة سفلية: `http` و`json` و`strconv`.؛ المعرّفات المُصدَّرة تبدأ بحرف كبير؛ وكل ما عداها خاص بالحزمة.؛ حزم `internal/` قابلة للاستيراد فقط من كود جذره والد `internal`.
- مسار الاستيراد = مسار الوحدة + المجلد الفرعي.

```go
import (
    "fmt"
    "net/http"
    "github.com/google/uuid"
    "golang.org/x/sync/errgroup"
    app "example.com/app/internal/config"  // alias
    _ "example.com/app/internal/driver"    // side effects only
)
```

`go.mod`:

```go
module example.com/app
go 1.24.0
toolchain go1.25.0
require (
    github.com/google/uuid v1.6.0
    golang.org/x/sync v0.10.0
)
replace example.com/old => ../local/old
exclude github.com/bad/mod v1.0.1
```

- يثبّت `go.sum` بصمات الوحدات؛ التزم الملفين في المستودع.؛ الإصدار الرئيسي 2+ يذهب في المسار: `example.com/lib/v2`.؛ `go mod tidy` هو مصدر الحقيقة للمتطلبات.؛ يُستخدم `vendor/` تلقائياً عند وجوده و`go >= 1.14`.

التخطيط النموذجي:

```text
app/
├── go.mod
├── go.sum
├── cmd/
│   └── api/main.go
├── internal/
│   ├── config/
│   └── store/
├── api/openapi.yaml
├── testdata/
└── README.md
```

تحتفظ `cmd/` بالثنائيات، وتحتفظ `internal/` بالكود الخاص، وتتجاهل سلسلة الأدوات `testdata/`، و`pkg/` اتفاق اختياري للمكتبات العامة (غير مطلوب).

الرؤية لكل معرّف لا لكل عضو نوع: الحقول غير المُصدَّرة غير قابلة للوصول خارج الحزمة، لكن الأساليب المُصدَّرة قد تعرّض السلوك بأمان.

## 12) البنْى (structs) والأساليب والتضمين

```go
type Point struct {
    X, Y float64
}
p := Point{X: 1, Y: 2}
q := Point{1, 2}          // positional
r := &Point{X: 3}         // pointer to a literal
p.X = 10
type User struct {
    ID        int64     `json:"id" db:"id"`
    Name      string    `json:"name"`
    CreatedAt time.Time `json:"created_at"`
}
```

الأساليب (methods):

```go
func (p Point) Dist() float64 { return math.Hypot(p.X, p.Y) }  // value receiver
func (p *Point) Move(dx, dy float64) { p.X += dx; p.Y += dy }  // pointer receiver
```

| المستقبِل (receiver) | في مجموعة أساليب `T` | في مجموعة أساليب `*T` | يُستخدم لـ |
|---|---|---|---|
| `func (t T)` | نعم | نعم | قيم صغيرة غير قابلة للتعديل |
| `func (t *T)` | لا | نعم | التعديل، البنى الكبيرة، المُغلقات (mutexes) |

- يعمل `p.Move(...)` على متغير قابل للعنونة (بـ`&p` ضمنياً)؛ ولا يُترجم `Point{1, 2}.Move(...)`.؛ القيمة المخزّنة في واجهة تحقق فقط واجهات مجموعة أساليب `T`؛ وأساليب المستقبِل المؤشري تتطلب `*T`.
- لا تنسخ بنية تحوي `sync.Mutex` أو `sync.WaitGroup` أو `sync.Pool`؛ مرّر `*T`. ويُبلّغ `go vet` عن ذلك.؛ المُنشئات اتفاق: `func NewUser(name string) *User`.؛ لا مُدمِّرات: استخدم `defer` للتنظيف. يوجد `runtime.SetFinalizer` لكنه غير موثوق.

التضمين تركيب لا وراثة:

```go
type Base struct{ ID int }
func (b Base) Describe() string { return fmt.Sprintf("id=%d", b.ID) }
type Member struct {
    Base                 // embedded: fields and methods are promoted
    Name string
}
m := Member{Base: Base{ID: 1}, Name: "night"}
m.ID          // promoted field
m.Describe()  // promoted method
```

- النوع الخارجي يفوز عند تصادم الأسماء؛ والوصول إلى الداخلي يكون `m.Base.ID`.؛ تضمين واجهة في بنية يوفّر مجموعة أساليبها؛ وتضمين `*T` يرقّي مجموعة أساليب المؤشر.؛ فضّل الحقول المسمّاة ما لم يقصد الترقية.

الخيارات الوظيفية (functional options):

```go
type Server struct {
    addr    string
    timeout time.Duration
}
type Option func(*Server)
func WithTimeout(d time.Duration) Option {
    return func(s *Server) { s.timeout = d }
}
func NewServer(addr string, opts ...Option) *Server {
    s := &Server{addr: addr, timeout: 30 * time.Second}
    for _, opt := range opts { opt(s) }
    return s
}
srv := NewServer(":8080", WithTimeout(5*time.Second))
```

البنْى المجهولة والمقارنة:

```go
point := struct{ X, Y int }{1, 2}
type A struct {
    N int
    S string
}
fmt.Println(A{1, "a"} == A{1, "a"})   // true: all fields comparable
```

وسوم البنى (struct tags) سلاسل خلف الحقول مثل `` `json:"id"` `` تقود `encoding/json` و`reflect` والمكتبات الأخرى.

## 13) الواجهات (interfaces)

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}
type ReadWriter interface {
    Reader          // embedding
    Writer
}
type Stringer interface{ String() string }
var _ fmt.Stringer = (*User)(nil)   // compile-time assertion
```

- التحقق ضمني: لا كلمة `implements`. النوع يحقق واجهة عندما تحوي مجموعة أساليبه أساليبها.؛ قيمة الواجهة تحمل (نوعاً ديناميكياً، قيمة)؛ وقيمتها الصفرية `nil`.؛ `any` هو `interface{}`: يقبل كل شيء ولا يعرّض شيئاً.؛ اقبل الواجهات وأعد الأنواع العينية (عادة).
- اجعل الواجهات صغيرة (1–3 أساليب) وعرّفها حيث تُستهلَك.؛ تأكيد النوع وتبديل الأنواع مشمولان في §4.؛ تعتمد `errors.Is`/`errors.As` على واجهات `Is` و`As` و`Unwrap`.

واجهات قياسية شائعة:

| الواجهة | الأسلوب | يستخدمها |
|---|---|---|
| `io.Reader` | `Read([]byte) (int, error)` | ملفات وشبكة وضغط |
| `io.Writer` | `Write([]byte) (int, error)` | ملفات ومخازن مؤقتة وHTTP |
| `io.Closer` | `Close() error` | ملفات واتصالات |
| `fmt.Stringer` | `String() string` | الطباعة |
| `error` | `Error() string` | الأخطاء |
| `http.Handler` | `ServeHTTP(ResponseWriter, *Request)` | خوادم HTTP |
| `sort.Interface` | `Len` و`Less` و`Swap` | الفرز القديم |
| `encoding.TextMarshaler` | `MarshalText() ([]byte, error)` | مفاتيح خرائط وJSON |

فخّ الواجهة المعدومة (nil interface):

```go
type MyErr struct{}
func (e *MyErr) Error() string { return "boom" }
func bad() error {
    var e *MyErr = nil
    return e // non-nil interface holding a nil pointer
}
fmt.Println(bad() == nil)   // false
```

أعد `nil` غير المُنمَّط عند غياب الخطأ.

مجموعات الأنواع والقيود (منذ 1.18):

```go
type Number interface {
    ~int | ~int64 | ~float64
}
func Sum[T Number](xs []T) T {
    var total T
    for _, x := range xs {
        total += x
    }
    return total
}
```

- الواجهة الحاوية حدوداً نوعية (type terms) لا تُستخدم إلا قيداً لا نوع قيمة.؛ `~T` تعني «النوع الأساسي هو T»، فيطابق `type MyInt int`.؛ `comparable` يسمح بـ`==` و`!=` ومفاتيح الخرائط.؛ `cmp.Ordered` (منذ 1.21) يغطي كل الأنواع المدمجة المرتّبة.

## 14) العموميات (Generics)

```go
func Map[T, U any](xs []T, f func(T) U) []U {
    out := make([]U, 0, len(xs))
    for _, x := range xs { out = append(out, f(x)) }
    return out
}
func Filter[T any](xs []T, keep func(T) bool) []T {
    out := make([]T, 0, len(xs))
    for _, x := range xs {
        if keep(x) { out = append(out, x) }
    }
    return out
}
type Stack[T any] struct {
    items []T
}
func (s *Stack[T]) Push(v T) { s.items = append(s.items, v) }
func (s *Stack[T]) Pop() (T, bool) {
    var zero T
    if len(s.items) == 0 { return zero, false }
    v := s.items[len(s.items)-1]
    s.items = s.items[:len(s.items)-1]
    return v, true
}
nums := Map([]int{1, 2}, strconv.Itoa)
st := &Stack[int]{}
st.Push(1)
```

القيود:

```go
type Integer interface{ ~int | ~int8 | ~int16 | ~int32 | ~int64 }
func Max[T cmp.Ordered](a, b T) T {
    if a > b {
        return a
    }
    return b
}
func Keys[K comparable, V any](m map[K]V) []K {
    out := make([]K, 0, len(m))
    for k := range m {
        out = append(out, k)
    }
    return out
}
```

- الاستدلال على النوع يعمل من الوسائط؛ والتصريح الصريح `Map[int, string](xs, f)`.؛ الأنواع العمومية: `type Set[T comparable] map[T]struct{}`.
- لا تستطيع الأساليب إعلان معاملات نوع خاصة بها، بل تستخدم معاملات المستقبِل فقط.؛ لا تخصيص (specialization) ولا تحميل زائد؛ يُجمَّع تنفيذ واحد (استنساخ GC-shape).
- استخدم `var zero T` للقيمة الصفرية؛ ولا يُقارَن `T` بـ`nil` ما لم يسمح القيد.؛ تبديل الأنواع على `T` يتطلب تحويلاً: `switch v := any(x).(type)`.؛ الأسماء المستعارة العمومية تتطلب 1.24+ (`type A[T any] = B[T]`).؛ العموميات تناسب الحاويات والخوارزميات؛ والواجهات تناسب السلوك. لا تُعمِّم بإفراط.

## 15) الأخطاء

```go
var ErrNotFound = errors.New("not found")   // sentinel
func Find(id int) (*User, error) {
    u, err := db.Lookup(id)
    if err != nil {
        return nil, fmt.Errorf("find user %d: %w", id, err)
    }
    if u == nil {
        return nil, ErrNotFound
    }
    return u, nil
}
u, err := Find(7)
if err != nil {
    if errors.Is(err, ErrNotFound) {
        // handle missing user
    }
    var qerr *QueryError
    if errors.As(err, &qerr) { log.Println(qerr.Code) }
    return err
}
```

- `error` واجهة بأسلوب واحد: `Error() string`.؛ غلّف بـ`%w` للإبقاء على السلسلة؛ و`%v` يسطّح قصداً.؛ أفعال `%w` متعددة (منذ 1.20) تنتج `Unwrap() []error`؛ و`errors.Is`/`errors.As` تمشيان كل فرع.؛ تجمع `errors.Join(err1, err2)` (منذ 1.20) الأخطاء متخطّيةً المعدومات.
- تقارن `errors.Is` بالهوية أو أسلوب `Is`؛ وتطابق `errors.As` نوعاً وتسند الهدف.؛ لا تطابق أبداً على نصوص الأخطاء؛ عرّف الحراس (sentinels) أو الأنواع.؛ الحراس قيم على مستوى الحزمة `var ErrX = errors.New(...)`؛ وثّقها.؛ عالِج الخطأ مرة واحدة: إما تسجيله أو إعادته، لا كليهما.

نوع خطأ مخصص:

```go
type ValidationError struct {
    Field string
    Msg   string
}
func (e *ValidationError) Error() string {
    return fmt.Sprintf("%s: %s", e.Field, e.Msg)
}
func (e *ValidationError) Unwrap() error { return ErrInvalid }
```

- أضف سياقاً في كل طبقة: `fmt.Errorf("load config: %w", err)`.؛ التقط أخطاء الإغلاق/التفريغ عند الكتابة:

```go
if _, err := w.Write(data); err != nil { return err }
return w.Close()
```

- سياسة الهلع: اهلع فقط لأخطاء المبرمج غير القابلة للاسترداد؛ واستردّ عند حدود الـgoroutine ووسيط HTTP؛ ولا تبتلع هلعاً مستردّاً بصمت أبداً.

## 16) الذاكرة والمؤشرات وGC

```go
x := 42
p := &x          // *int
*p = 43          // x is now 43
q := new(int)    // *int pointing at the zero value
fmt.Println(*q)  // 0
```

- كل وسيط يُمرَّر بالقيمة؛ والمؤشرات تسمح للدالة بتعديل متغير المتصل.؛ إعادة مؤشر إلى محلي آمنة: تحليل الهروب ينقل القيمة إلى الكومة.؛ `&T{}` و`new(T)` يخصصان كليهما؛ و`&T{...}` يسمح بالتهيئة.؛ لا حساب مؤشرات (pointer arithmetic). `unsafe.Pointer` و`uintptr` لكود منخفض المستوى فقط.
- GC: تعليم وتمسّع (mark-sweep) ثلاثي الألوان متزامن، غير جيلي، وتوقفات أقل من ميلي ثانية معتاداً.؛ `GOGC` (نسبة مئوية، افتراضي 100)، و`GOMEMLIMIT` (حد كومة ناعم، منذ 1.19)، و`debug.SetGCPercent`.
- تجبر `runtime.GC()` دورة (نادراً ما تفيد)؛ و`runtime.ReadMemStats` للأرقام.؛ المُنهيات (finalizers، `runtime.SetFinalizer`) غير قابلة للتنبؤ؛ فضّل `Close` الصريح.
- يعيد `sync.Pool` استخدام كائنات مؤقتة؛ وقد تُسقَط محتوياته عند أي GC.؛ ترتيب الحقول يؤثر في الحشو (padding)؛ ويقيسه `unsafe.Sizeof` و`unsafe.Offsetof`.؛ تغليف الواجهات (boxing) و`reflect` يخصصان؛ تجنّبهما في المسارات الساخنة.؛ يطبع `go build -gcflags="-m"` قرارات الهروب (`-m -m` للتفصيل).

## 17) الإدخال/الإخراج والملفات والبيئة والتسجيل

الكونسول:

```go
fmt.Print("no newline")
fmt.Println("line")
fmt.Printf("%s=%d\n", "n", 7)
fmt.Fprintf(os.Stderr, "error: %v\n", err)
s := fmt.Sprintf("%.2f", 3.14159)
```

تقبل `fmt.Fprint` و`fmt.Fprintf` و`fmt.Fprintln` أي `io.Writer`.

الملفات:

```go
data, err := os.ReadFile("in.txt")
if err != nil {
    return err
}
if err := os.WriteFile("out.txt", data, 0o644); err != nil {
    return err
}
f, err := os.Open("in.txt")   // read-only
if err != nil {
    return err
}
defer f.Close()
f, err = os.OpenFile("log.txt", os.O_CREATE|os.O_WRONLY|os.O_APPEND, 0o600)
if err != nil {
    return err
}
defer f.Close()
os.Mkdir("dir", 0o755); os.MkdirAll("a/b/c", 0o755)
os.Remove("file"); os.RemoveAll("dir"); os.Rename("a", "b")
info, err := os.Stat("file")   // info.Size(), info.Mode(), info.IsDir()
os.Chmod("file", 0o600)
```

المسارات والمجلدات:

```go
filepath.Join("a", "b", "c.txt")   // a/b/c.txt with the OS separator
filepath.Dir("/a/b/c.txt")         // /a/b
filepath.Base("/a/b/c.txt")        // c.txt
filepath.Ext("c.txt")              // .txt
filepath.Abs(".")                  // absolute path
filepath.Clean("a/../b")           // b
filepath.WalkDir(root, func(path string, d fs.DirEntry, err error) error {
    if err != nil {
        return err
    }
    if d.IsDir() && d.Name() == ".git" {
        return fs.SkipDir
    }
    return nil
})
os.MkdirTemp("", "app-*")          // caller removes it
os.CreateTemp("", "app-*.log")
os.UserHomeDir()
os.UserConfigDir()
```

`bufio`:

```go
sc := bufio.NewScanner(f)
sc.Buffer(make([]byte, 0, 64*1024), 1<<20)   // raise the 64 KiB default limit
for sc.Scan() { _ = sc.Text() }
if err := sc.Err(); err != nil { return err }
r := bufio.NewReader(f)
line, err := r.ReadString('\n'); _ = line
w := bufio.NewWriter(f); defer w.Flush()
```

لا تنسَ `w.Flush()` قبل الإغلاق، ولا `sc.Err()` بعد الحلقة؛ فالماسح يتوقف صامتاً عند تجاوز الحد.

`io`:

```go
io.Copy(dst, src)          // uses ReadFrom/WriteTo fast paths
io.CopyN(dst, src, 1024)
io.ReadAll(r)              // whole stream; only for bounded input
io.LimitReader(r, 1<<20)
io.MultiWriter(w1, w2); io.TeeReader(r, logWriter)
io.Discard                 // /dev/null writer
errors.Is(err, io.EOF)
```

`embed`:

```go
import "embed"
//go:embed static/*
var static embed.FS
//go:embed version.txt
var version string
http.Handle("/static/", http.StripPrefix("/static/", http.FileServer(http.FS(static))))
```

الأنماط نسبية إلى ملف المصدر؛ والبادئة `all:` تُدخل الملفات النقطية.

الوسائط والأعلام والبيئة:

```go
os.Args        // [prog, arg1, ...]
os.Exit(1)     // deferred functions do NOT run
port := flag.Int("port", 8080, "listen port"); debug := flag.Bool("debug", false, "debug mode")
timeout := flag.Duration("timeout", 5*time.Second, "request timeout")
flag.Parse(); flag.Args() // positional arguments
v := os.Getenv("APP_ENV"); v, ok := os.LookupEnv("APP_ENV")
os.Setenv("APP_ENV", "prod")
```

التسجيل (logging):

```go
log.Printf("started on %s", addr); log.SetFlags(log.LstdFlags | log.Lshortfile)
log.Fatal(err)   // logs then os.Exit(1)
logger := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{Level: slog.LevelInfo}))
slog.SetDefault(logger)
logger.Info("request", "method", "GET", "path", "/health", "ms", 12)
logger.Error("db failed", "err", err)
logger = logger.With("request_id", id)
```

`slog` (منذ 1.21) منظّم ومتدرّج: `slog.String` و`slog.Int` و`slog.Bool` و`slog.Duration` و`slog.Any` و`slog.Group` و`slog.Default()`.

الوقت والرياضيات والعشوائية والتجزئة والترميز (مكملات يومية):

```go
now := time.Now(); d := time.Since(start); time.Sleep(100 * time.Millisecond)
t := time.Date(2026, 12, 14, 9, 30, 0, 0, time.UTC)
s := t.Format("2006-01-02 15:04:05") // reference layout
parsed, err := time.Parse(time.RFC3339, s); dur, err := time.ParseDuration("1h30m")
timer := time.NewTimer(time.Second); ticker := time.NewTicker(time.Minute)
math.Sqrt(2), math.Abs(-3), math.Max(1, 2); big.NewInt(123456789) // math/big for huge integers
n := rand.IntN(100)                        // math/rand/v2 (1.22+), seeded automatically
xs := []int{1, 2, 3}; rand.Shuffle(len(xs), func(i, j int) { xs[i], xs[j] = xs[j], xs[i] })
sum := sha256.Sum256([]byte("data")); hex.EncodeToString(sum[:])
enc := base64.StdEncoding.EncodeToString(data); crc := crc32.ChecksumIEEE(data)
```

ملاحظات: التخطيط المرجعي للوقت هو لحظة النموذج `Mon Jan 2 15:04:05 2006`؛ و`time.Duration` عدد صحيح نانوي؛ وللأسرار استخدم `crypto/rand` لا `math/rand/v2`؛ ومعرّفات UUID حزمة خارجية (`github.com/google/uuid`).

## 18) التسلسل (serialization) والقوالب

JSON:

```go
type User struct {
    ID        int64     `json:"id"`
    Name      string    `json:"name"`
    Email     string    `json:"email,omitempty"`
    Password  string    `json:"-"`
    Score     int       `json:",string"`   // encode as a JSON string
    CreatedAt time.Time `json:"created_at"`
}
b, err := json.Marshal(u); b, err = json.MarshalIndent(u, "", "  "); err = json.Unmarshal(b, &u)
dec := json.NewDecoder(r.Body); dec.DisallowUnknownFields(); dec.UseNumber()
if err := dec.Decode(&u); err != nil { return err }
enc := json.NewEncoder(w); enc.SetEscapeHTML(false); enc.SetIndent("", "  "); enc.Encode(u)
```

- الوسوم: `-` يتخطى حقلاً، و`omitempty` يتخطى القيم الصفرية (لا البنْى الفارغة)، و`,string` يقتبس الأعداد والمنطقيات.؛ `omitzero` (منذ 1.24) يتخطى أيضاً البنْى الصفرية والقيم الصفرية الأخرى.
- السلوك المخصص: نفّذ `MarshalJSON() ([]byte, error)` و`UnmarshalJSON([]byte) error`.؛ يؤجّل `json.RawMessage` الفكّ؛ ويحفظ `json.Number` نص العدد.؛ مفاتيح الخرائط سلاسل أو تنفّذ `encoding.TextMarshaler`.؛ يُرمّز `time.Time` بصيغة RFC 3339؛ ويُرمّز `[]byte` بـbase64.
- الحقول غير المعروفة تُتجاهَل ما لم يُضبَط `DisallowUnknownFields`.؛ فكّ الترميز إلى `any` يعطي `float64` للأعداد ما لم تُستخدم `UseNumber`.

XML:

```go
type Note struct {
    XMLName xml.Name `xml:"note"`
    To      string   `xml:"to"`
    Body    string   `xml:"body"`
    ID      string   `xml:"id,attr"`
    Inner   string   `xml:",innerxml"`
}
b, err := xml.MarshalIndent(n, "", "  "); err = xml.Unmarshal(b, &n)
```

تدعم الوسوم `,attr` و`,chardata` و`,innerxml` و`,comment` ومسارات متداخلة مثل `xml:"parent>child"`.

CSV:

```go
r := csv.NewReader(f)
r.Comma = ';'; r.FieldsPerRecord = -1 // allow variable field counts
records, err := r.ReadAll(); _ = records
for {
    rec, err := r.Read()
    if errors.Is(err, io.EOF) { break }
    if err != nil {
        return err
    }
    _ = rec
}
w := csv.NewWriter(f); w.Write([]string{"id", "name"}); w.Flush()
if err := w.Error(); err != nil {
    return err
}
```

لا أنواع في CSV: حلّل الحقول بـ`strconv`. واستخدم `encoding/csv` وفق RFC 4180 بدل التقسيم اليدوي.

`database/sql`:

```go
import (
    "database/sql"
    _ "github.com/jackc/pgx/v5/stdlib"   // driver registration
)
db, err := sql.Open("pgx", dsn)
if err != nil {
    return err
}
defer db.Close()
db.SetMaxOpenConns(25); db.SetMaxIdleConns(25); db.SetConnMaxLifetime(5 * time.Minute)
ctx, cancel := context.WithTimeout(ctx, 3*time.Second)
defer cancel()
var name string
err = db.QueryRowContext(ctx,
    "SELECT name FROM users WHERE id = $1", id).Scan(&name)
if errors.Is(err, sql.ErrNoRows) {
    // not found
}
rows, err := db.QueryContext(ctx, "SELECT id, name FROM users")
if err != nil {
    return err
}
defer rows.Close()
for rows.Next() {
    var id int64; var name string
    if err := rows.Scan(&id, &name); err != nil { return err }
}
if err := rows.Err(); err != nil {
    return err
}
res, err := db.ExecContext(ctx, "UPDATE users SET name = $1 WHERE id = $2", name, id)
n, _ := res.RowsAffected()
```

- لا يتصل `sql.Open`؛ و`db.PingContext` يتحقق من الاتصال.؛ محجوزات (placeholders) خاصة بالمشغّل (driver): `?` لـMySQL/SQLite و`$1` لـPostgreSQL.؛ مرّر الوسائط دائماً؛ لا تُقحم القيم في نص SQL أبداً.؛ تحتاج `NULL` إلى `sql.NullString` أو `sql.NullInt64` أو مؤشر.
- `rows.Close()` إلزامي (defer) ويجب فحص `rows.Err()`.

القوالب (templates):

```go
tmpl := template.Must(template.ParseFiles("page.html"))
err := tmpl.ExecuteTemplate(w, "page.html", data)
// page.html
// <h1>{{.Title}}</h1>
// {{range .Items}}<li>{{.}}</li>{{end}}
// {{if .Admin}}<a href="/admin">admin</a>{{end}}
// {{with .User}}<p>{{.Name}}</p>{{end}}
```

- يُهرب `html/template` حسب السياق (HTML والسمات وJS وURLs)؛ ولا يهرب `text/template`.؛ تتجاوز `template.HTML` و`template.URL` و`template.JS` الهروب — محتوى موثوق فقط.؛ `{{-` و`-}}` تقصّ المسافات البيضاء المحيطة.؛ `{{define "name"}}...{{end}}` يعلن قالباً؛ و`{{template "name" .}}` يستدعيه.
- `{{with .User}}` يعيد ربط النقطة (dot)؛ و`{{range}}` يكرّر فوق الشرائح والخرائط والقنوات.؛ حلّل القوالب مرة عند بدء التشغيل ونفّذها لكل طلب.

## 19) التزامن (concurrency)

الـGoroutines:

```go
go doWork()
go func(x int) { fmt.Println(x) }(i)
var wg sync.WaitGroup
for i := 0; i < 3; i++ {
    wg.Add(1)
    go func() {
        defer wg.Done()
        work(i)
    }()
}
wg.Wait()
```

مع `go 1.22+` في `go.mod` يحصل كل تكرار على متغير حلقة خاص (loopvar)، فتلتقط الإغلاقات قيماً مميزة. قبل 1.22 مرّر `i` وسيطاً أو ظلّله (`i := i`). انظر المزالق (§26).

القنوات:

```go
ch := make(chan int)        // unbuffered: send blocks until a receive
buf := make(chan int, 10)   // buffered: send blocks when full
go func() {
    defer close(ch)
    for i := 0; i < 3; i++ {
        ch <- i
    }
}()
for v := range ch { fmt.Println(v) }   // ends when ch is closed
v, ok := <-ch               // ok is false when closed and drained
close(ch)                   // sender only; a second close panics
```

- الإرسال على قناة مغلقة يُهلع؛ والاستقبال منها يعيد القيمة الصفرية و`false`.؛ القناة المعدومة (nil) تحجب للأبد، وهو نافع لتعطيل حالة `select`.؛ `len(ch)` و`cap(ch)` لقطات؛ لا تستخدمهما للمزامنة أبداً.؛ الأنواع الاتجاهية: `chan<- int` (إرسال فقط)، `<-chan int` (استقبال فقط).

`select`:

```go
select {
case v := <-ch:
    _ = v
case ch2 <- 42:
case <-time.After(2 * time.Second):
case <-ctx.Done():
    return ctx.Err()
default:
    // non-blocking path
}
```

- يختار `select` عشوائياً بين الحالات الجاهزة.؛ يخصص `time.After` مؤقّتاً لكل استدعاء؛ وفي الحلقات استخدم `time.NewTimer` مع `Stop` أو سياقاً.

`sync`:

```go
var mu sync.Mutex
mu.Lock(); counter++; mu.Unlock()
var rw sync.RWMutex
rw.RLock()   // many concurrent readers
rw.RUnlock()
rw.Lock()    // one writer
rw.Unlock()
var once sync.Once
once.Do(func() { initDB() })
var wg sync.WaitGroup
wg.Add(1)
go func() { defer wg.Done() }()
wg.Wait()
var pool = sync.Pool{New: func() any { return make([]byte, 1024) }}
b := pool.Get().([]byte); pool.Put(b)
var m sync.Map          // Load/Store/LoadOrStore/Delete/Range
m.Store("k", 1); v, ok := m.Load("k")
```

- `sync.Mutex` غير قابل لإعادة الدخول (reentrant) ويجب عدم نسخه.؛ تناسب `sync.Map` أعباء القراءة الغالبة أو المفاتيح المنفصلة؛ وخريطة عادية مع `RWMutex` غالباً أسرع.؛ قد تُجمَع عناصر `sync.Pool` عند أي GC؛ صفّر الحالة قبل إعادة الاستخدام.

الذرّيات (atomics):

```go
var n atomic.Int64
n.Add(1)
n.Load()
n.Store(0)
n.CompareAndSwap(old, new)
var flag atomic.Bool
flag.Store(true)
var p atomic.Pointer[Config]
p.Store(cfg)
cfg := p.Load()
```

تحلّ الأنواع الذرّية (منذ 1.19) محل `atomic.AddInt64(&x, 1)`. الذرّيات تعطي ترتيباً لا إقصاءً متبادلاً.

الأنماط (patterns):

```go
// worker pool
jobs := make(chan Job)
var wg sync.WaitGroup
for i := 0; i < runtime.NumCPU(); i++ {
    wg.Add(1)
    go func() {
        defer wg.Done()
        for j := range jobs { process(j) }
    }()
}
for _, j := range allJobs {
    jobs <- j
}
close(jobs)
wg.Wait()
// pipeline
func gen(nums ...int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for _, n := range nums { out <- n }
    }()
    return out
}
func square(in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for n := range in { out <- n * n }
    }()
    return out
}
for v := range square(gen(1, 2, 3)) {
    fmt.Println(v)
}
```

`errgroup` (`golang.org/x/sync/errgroup`):

```go
g, ctx := errgroup.WithContext(ctx)
for _, u := range urls {
    u := u
    g.Go(func() error { return fetch(ctx, u) })
}
if err := g.Wait(); err != nil {
    return err
}
```

يحدّ `g.SetLimit(8)` التزامن.

كاشف السباقات (race detector):

```bash
go test -race ./...
go run -race .
go build -race -o app-race .
```

يُبلّغ عن مخالفات happens-before وقت التشغيل، لذا لا يجد إلا سباقات تحدث فعلاً. الحمل النموذجي 5–10×.

الجمود (deadlocks): كل الـgoroutines محجوبة. أسباب شائعة: قنوات غير مخزّنة بلا مستقبِل، وترتيب قفل غير متناسق، و`WaitGroup` لا يبلغ الصفر أبداً.

## 20) السياق (context)

```go
ctx := context.Background()          // root; never nil
ctx, cancel := context.WithCancel(ctx); defer cancel()
ctx, cancel = context.WithTimeout(ctx, 5*time.Second); defer cancel()
ctx, cancel = context.WithDeadline(ctx, time.Now().Add(time.Minute)); defer cancel()
ctx = context.WithValue(ctx, userKey{}, userID)   // key: unexported type
id, ok := ctx.Value(userKey{}).(int64)
select {
case <-ctx.Done():
    return ctx.Err()                 // Canceled or DeadlineExceeded
case res := <-work:
    return res
}
```

- مرّر `ctx` أول معامل: `func Do(ctx context.Context, ...)`.؛ لا تخزّن سياقاً في بنية أبداً ولا تمرّر `nil`؛ استخدم سياقاً مؤقتاً حتى تقرر الجذر المناسب.؛ استدعِ `cancel` دائماً (defer) لتحرير المؤقّت والgoroutine الابنة.؛ `WithValue` لبيانات طلبية (معرّفات تتبع، مصادقة) لا معاملات اختيارية.
- `context.Cause` و`WithCancelCause` (منذ 1.20) ينقلان سبباً جذرياً.؛ `context.AfterFunc` و`context.WithoutCancel` (منذ 1.21).؛ يُلغى `r.Context()` عند انقطاع عميل HTTP.؛ لا تستخدم سياقاً لعمل خلفي طويل العمر ما لم يكن له عمر صريح.

## 21) الشبكات (networking)

خادم HTTP:

```go
mux := http.NewServeMux()
mux.HandleFunc("GET /health", func(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "text/plain"); w.WriteHeader(http.StatusOK); io.WriteString(w, "ok")
})
mux.HandleFunc("GET /users/{id}", func(w http.ResponseWriter, r *http.Request) {
    id := r.PathValue("id")          // 1.22
    _ = id
})
mux.Handle("POST /items", auth(http.HandlerFunc(createItem)))
srv := &http.Server{
    Addr:              ":8080",
    Handler:           mux,
    ReadHeaderTimeout: 5 * time.Second,
    ReadTimeout:       15 * time.Second,
    WriteTimeout:      15 * time.Second,
    IdleTimeout:       60 * time.Second,
    MaxHeaderBytes:    1 << 20,
}
log.Fatal(srv.ListenAndServe())
```

- أنماط 1.22: `METHOD /path/{param}` و`{rest...}` و`{$}` للمسار الدقيق؛ والأنماط المتصارعة تُهلع عند التسجيل.؛ `http.HandlerFunc` يكيّف دالة؛ و`http.Handler` تتطلب `ServeHTTP`.؛ اضبط الترويسات قبل `WriteHeader`؛ أول `Write` يعني 200 ضمنياً.؛ يكتب `http.Error(w, msg, code)` خطأ نصياً عادياً.
- حدّد الأجسام: `r.Body = http.MaxBytesReader(w, r.Body, 1<<20)`.؛ فكّ JSON بـ`json.NewDecoder(r.Body)` وافحص الخطأ.

الوسائط (middleware):

```go
func logging(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        next.ServeHTTP(w, r)
        slog.Info("http", "method", r.Method, "path", r.URL.Path, "dur", time.Since(start))
    })
}
func auth(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        if r.Header.Get("Authorization") == "" { http.Error(w, "unauthorized", http.StatusUnauthorized); return }
        next.ServeHTTP(w, r)
    })
}
handler := logging(auth(mux))
```

إيقاف رشيق (graceful shutdown):

```go
ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
defer stop()
go func() {
    if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
        log.Fatal(err)
    }
}()
<-ctx.Done()
shutdownCtx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()
if err := srv.Shutdown(shutdownCtx); err != nil {
    log.Fatal(err)
}
```

عميل HTTP:

```go
client := &http.Client{
    Timeout: 10 * time.Second,
    Transport: &http.Transport{
        MaxIdleConns:        100,
        MaxIdleConnsPerHost: 10,
        IdleConnTimeout:     90 * time.Second,
        TLSHandshakeTimeout: 5 * time.Second,
    },
}
req, err := http.NewRequestWithContext(ctx, http.MethodPost, url, bytes.NewReader(body))
if err != nil {
    return err
}
req.Header.Set("Content-Type", "application/json")
resp, err := client.Do(req)
if err != nil {
    return err
}
defer resp.Body.Close()
if resp.StatusCode >= 400 {
    b, _ := io.ReadAll(io.LimitReader(resp.Body, 4<<10))
    return fmt.Errorf("http %d: %s", resp.StatusCode, b)
}
var out Result
if err := json.NewDecoder(resp.Body).Decode(&out); err != nil {
    return err
}
```

- يستخدم `http.Get` و`http.Post` الـ`http.DefaultClient` بلا مهلة — تجنّبهما في الإنتاج.؛ أغلق الجسم دائماً؛ واسحبه (drain) إن أريد إعادة استخدام الاتصال.؛ أعد استخدام `http.Client` واحد (يملك مجمّع الاتصالات).

`net` (TCP/UDP):

```go
ln, err := net.Listen("tcp", ":9000")
if err != nil { return err }
defer ln.Close()
for {
    conn, err := ln.Accept()
    if err != nil { return err }
    go handle(conn)
}
conn, err := net.DialTimeout("tcp", "example.com:80", 3*time.Second)
conn.SetDeadline(time.Now().Add(5 * time.Second))
pc, err := net.ListenPacket("udp", ":9001")
buf := make([]byte, 1500)
n, addr, err := pc.ReadFrom(buf)
_, err = pc.WriteTo(buf[:n], addr)
```

URL:

```go
u, err := url.Parse("https://example.com/a%20b?x=1&y=2")
u.Scheme, u.Host, u.Path, u.RawQuery
u.Query().Get("x")            // "1"
v := u.JoinPath("v2", "items") // 1.19, returns *url.URL
q := url.Values{"q": {"go"}, "page": {"2"}}
u.RawQuery = q.Encode()
url.PathEscape("a/b")         // a%2Fb
url.QueryEscape("a b")        // a+b
```

TLS:

```go
cfg := &tls.Config{MinVersion: tls.VersionTLS12}
srv := &http.Server{Addr: ":8443", Handler: mux, TLSConfig: cfg}
log.Fatal(srv.ListenAndServeTLS("cert.pem", "key.pem"))
ln, err := tls.Listen("tcp", ":9443", cfg)
client := &http.Client{Transport: &http.Transport{TLSClientConfig: &tls.Config{MinVersion: tls.VersionTLS12}}}
```

- يعطّل `InsecureSkipVerify: true` التحقق من الشهادة — لا تستخدمه في الإنتاج أبداً.؛ اضبط `MinVersion` على TLS 1.2+ ودع Go يختار مجموعات الشفرات.

## 22) الاختبار والقياس المرجعي وfuzz والتغطية

الاختبارات في ملفات `*_test.go` داخل الحزمة نفسها؛ وتُشغَّل بـ`testing` القياسية:

```bash
go test ./...; go test -v -run TestParse ./internal/parser
go test -run 'TestParse/(empty|bad)' -v .
go test -count=1 ./...          # disable the test cache
go test -race -cover ./...
go test -coverprofile=cover.out ./... && go tool cover -html=cover.out; go test -short ./... # honor testing.Short()
```

```go
// add_test.go
func TestAdd(t *testing.T) {
    tests := []struct {
        name string
        a, b int
        want int
    }{
        {"positive", 1, 2, 3},
        {"zero", 0, 0, 0},
        {"negative", -1, 1, 0},
    }
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            if got := Add(tt.a, tt.b); got != tt.want { t.Errorf("Add(%d, %d) = %d, want %d", tt.a, tt.b, got, tt.want) }
        })
    }
}
func TestParseParallel(t *testing.T) {
    t.Parallel()
    if _, err := Parse("bad"); err == nil {
        t.Fatal("expected error")
    }
}
// ExampleAdd documents the function and is checked by go test.
// Output:
// 3
func ExampleAdd() {
    fmt.Println(Add(1, 2))
}
```

- الاختبارات الجدولية (table-driven) مع `t.Run` هي النمط المعياري؛ واستخدم `t.Helper()` في دوال مساعدة لتُبلَّغ سطور المتصل.؛ `t.Fatal` يوقف الاختبار فوراً؛ و`t.Error` يعلّم الإخفاق ويواصل.
- `t.Parallel()` يشغّل اختبارات فرعية متوازية بلا مشاركة حالة.؛ ضع بيانات الاختبار في `testdata/` (تُتجاهَل الثنائيات) وحمّلها بمسارات نسبية.
- لاختبار HTTP استخدم `net/http/httptest`: `httptest.NewRequest` و`httptest.NewRecorder` للمعالجات، و`httptest.NewServer` لعملاء حقيقيين ضد خادم تجريبي.؛ للسخرية (mocking) فضّل الواجهات الصغيرة المُحقَنة على مديريات عالمية؛ ولا مديريات مدمجة للسخرية في المكتبة القياسية.

القياس المرجعي (benchmarks):

```go
func BenchmarkAdd(b *testing.B) {
    for i := 0; i < b.N; i++ {
        Add(1, 2)
    }
}
func BenchmarkParse(b *testing.B) {
    input := []byte("2026-12-14")
    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        if _, err := Parse(string(input)); err != nil { b.Fatal(err) }
    }
    b.ReportAllocs()
}
```

```bash
go test -run '^$' -bench . -benchmem ./...   # -run ^$ skips tests
go test -run '^$' -bench Parse -benchtime=2s .
go test -cpuprofile cpu.prof -run '^$' -bench . .
go tool pprof -top cpu.prof
```

- دع `b.N` يقرر التكرارات؛ ولا تضبطها يدوياً.؛ قارن بإصدارات سابقة: `go test -bench . -count=10 | tee before.txt` ثم `benchstat` (أداة خارجية `golang.org/x/perf/cmd/benchstat`).

الاختبار العشوائي الموجه (fuzzing، منذ 1.18):

```go
func FuzzParse(f *testing.F) {
    f.Add("42")
    f.Add("-1")
    f.Fuzz(func(t *testing.T, s string) {
        n, err := Parse(s)
        if err == nil && strconv.Itoa(n) != s {
            // canonical forms only, if that is the contract
            _ = n
        }
    })
}
```

```bash
go test -fuzz FuzzParse -fuzztime 30s .; go test -run FuzzParse .        # replay the seed corpus as unit tests
```

- تُحفَظ البذور (`f.Add`) مضمّنة في المصدر؛ والمدخلات المثيرة للاهتمام تُكتب في `$GOCACHE/fuzz` وتُنسَخ إلى `testdata/fuzz/FuzzParse/` عند الإصلاح لتصبح اختبارات انحدار.؛ Fuzz خواصاً (invariants) لا قيماً متوقعة: لا هلع، عدم تطابق جولة ذهاب/عودة، أخطاء غير متوقعة.

## 23) البناء والنشر والأداء

```bash
go build -o bin/app ./cmd/api
go build -ldflags "-s -w" -o bin/app .                  # strip symbol/DWARF tables
go build -ldflags "-X main.version=1.2.3" .             # inject a variable value
go build -trimpath -o bin/app .                         # drop filesystem paths
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -o app-linux-arm64 .
go version -m bin/app                                   # print build settings embedded in the binary
go build -gcflags="-m" ./... 2>&1 | head                # escape analysis decisions
```

- الربط الصليب: `GOOS`/`GOARCH` متغيرا بيئة؛ و`CGO_ENABLED=0` يعطي عادة ثنائياً ثابتاً محمولاً (ما لم تلزم مكتبات C).؛ حقن الإصدار: `var version = "dev"` ثم `-ldflags "-X main.version=..."`.
- النشر: انسخ الثنائي؛ أو ضمّنه في صورة حاوية مع `scratch`/`distroless` (لا shell فيهما). لا مدير حزم للنظام؛ الوحدات تكفي.؛ `go mod vendor` يجعل البناء مستقلاً عن الشبكة (`-mod=vendor` الافتراضي عند وجوده).

أرباح أداء شائعة:

- خصّص الشرائح/الخرائط بسعة معروفة: `make([]T, 0, n)` و`make(map[K]V, n)`.؛ تجنّب الواجهات والانعكاس في المسارات الساخنة (تغليف وتخصيص)؛ مرّر أنواعاً عينية داخلياً.
- استخدم `strings.Builder` للتجميع النصي، و`bufio.Writer`/`bufio.Reader` للإدخال/الإخراج الكثيف، وتجنّب `fmt.Sprintf` في الحلقات الساخنة.؛ أعد استخدام المخازن المؤقتة عبر `sync.Pool` بحذر (صفّرها قبل الاستخدام).
- قِس قبل التحسين (§24)؛ وركّز على التخصيصات (`-benchmem`) لأن GC هو المسبّب الغالب للتباطؤ.؛ يُلغي المترجم حلقات كثيرة وتمريرات (inlining) تلقائياً؛ و`-gcflags="-m"` يكشف الهروب.

## 24) تصحيح الأخطاء والتنميط (profiling)

```bash
go vet ./...; go test -race ./...
go build -gcflags="-m" ./...   # escape analysis
go tool trace trace.out        # after: go test -trace trace.out ... or runtime/trace in code
```

التنميط بـ`runtime/pprof`:

```go
import (
    _ "net/http/pprof"      // serves /debug/pprof/ on the default mux
    "runtime/pprof"
    "os"
)
f, err := os.Create("heap.prof")
if err != nil { return err }
defer f.Close()
if err := pprof.WriteHeapProfile(f); err != nil { return err }
```

```bash
curl -o heap.prof 'http://localhost:6060/debug/pprof/heap?debug=1'
go tool pprof -http=:8080 heap.prof    # interactive web UI
go tool pprof -top heap.prof
go tool pprof -list Parse heap.prof
go test -cpuprofile cpu.prof -run '^$' -bench . && go tool pprof -http=:8080 cpu.prof
```

- نقاط الطرف: `/debug/pprof/` (فهرس)، و`/debug/pprof/heap`، و`/debug/pprof/profile?seconds=30`، و`/debug/pprof/goroutine?debug=1` للكدسات.؛ للتنميط في الإنتاج: لا تستورد `net/http/pprof` على منفذ الخدمة العام؛ شغّل منفذ تنميط خاصاً أو احمه بمصادقة.
- التتبع: `runtime/trace.Start(f)` … `runtime/trace.Stop()` ثم `go tool trace trace.out` لفحص الجدولة والحظر.

المصحّح Delve‏ (dlv، أداة خارجية):

```bash
go install github.com/go-delve/delve/cmd/dlv@latest
dlv debug ./cmd/api; dlv test ./...
dlv test ./...
go build -gcflags="all=-N -l" -o app-debug .   # disable optimizations/inlining
```

أوامر جلسة شائعة داخل dlv: `break main.main` و`b file.go:42` للوقف، و`continue` (أو `c`) للمتابعة، و`next` (`n`) لتخطي سطر، و`step` (`s`) للدخول لدالة، و`print x` (`p x`)، و`locals`، و`stacktrace` (`bt`)، و`quit`.

تسجيل موجّه ومفيد: `log/slog` (§17) مع مستويات (`Debug` للتطوير، `Info` للإنتاج) وسياق طلب (`request_id`)؛ وتجنّب طباعة الأسرار والبيانات الشخصية.

## 25) الأمان

- التحقق من المدخلات: حلّل ثم تحقق. استخدم `json.Decoder.DisallowUnknownFields()` لواجهات API الصارمة، وقيّد أحجام الأجسام بـ`http.MaxBytesReader` و`io.LimitReader`.؛ SQL: محجوزات مرتبطة دائماً (`$1`/`?`)، لا إقحام نصي أبداً (§18).
- قوالب HTML: `html/template` يهرب حسب السياق؛ لا تستخدم `text/template` لمحتوى ويب، ولا `template.HTML` إلا لمحتوى موثوق.؛ أوامر النظام: `os/exec` مع وسائط منفصلة لا shell؛ وتجنّب بناء أوامر من مدخلات مستخدم.
- التشفير والتجزئة: `crypto/sha256` و`crypto/sha512` للتجزئة العامة؛ و`golang.org/x/crypto/bcrypt` أو `argon2` لكلمات المرور؛ و`crypto/rand` للعشوائية الأمنية؛ وقارن الأسرار بـ`crypto/subtle.ConstantTimeCompare`. تجنّب MD5/SHA1 لأغراض أمنية.؛ الأسرار: من متغيرات البيئة أو مدير أسرار، لا في المصدر ولا في الصورة؛ ودوّرها دورياً. أذونات ملفات 0o600 للمفاتيح و0o644 للعام.
- المسارات: نظّف بـ`filepath.Clean` وتحقق أن الناتج ضمن الجذر المقصود؛ ومنذ 1.24 يوفر `os.OpenRoot`/`os.Root` وصولاً مقيّداً بالجذر لمقاومة اجتياز المسار (path traversal).؛ TLS: `MinVersion: tls.VersionTLS12` على الأقل (§21)؛ ولا `InsecureSkipVerify` في الإنتاج؛ ودع Go يختار الشفرات.
- الاعتماديات: ثبّت بملفي `go.mod`/`go.sum`، وراجع عند التحديث، واشغّل `govulncheck`:

```bash
go install golang.org/x/vuln/cmd/govulncheck@latest; govulncheck ./...
```

يبلغ `govulncheck` عن ثغرات قابلة للاستغلال فعلياً (تصل إلى كودك) لا كل ثغرات الاعتماديات نظرياً. و`go vet ./...` واختبارات `-race` جزء من خط الأساس. ولا تُفعّل مطلقاً وصولاً تنميطياً (`/debug/pprof/`) على واجهة عامة.

## 26) المزالق الشائعة والاصطلاحات والأسلوب

| المزلق | العرض | الحل |
|---|---|---|
| متغير الحلقة المُلتقَط (قبل 1.22) | كل الـgoroutines/الإغلاقات ترى آخر قيمة | منذ 1.22 لكل تكرار متغير خاص؛ قبلها مرّر كوسيط أو `i := i` |
| الكتابة على خريطة `nil` | هلع `assignment to entry in nil map` | `make(map[K]V)` أو حرفية |
| `nil` مُنمَّط في واجهة | `err != nil` وهو `nil` عملياً | أعد `nil` غير مُنمَّط (§13) |
| تجاهل إعادة `append` | ضياع عناصر أو نموّ خاطئ | `s = append(s, ...)` دائماً |
| استعارة الشريحة الفرعية | `append` يكتب فوق مصفوفة الأصل | `slices.Clone` أو تعبير كامل `s[:n:n]` |
| شريحة فرعية طويلة العمر صغيرة | المصفوفة الداعمة كاملة حيّة | انسخها (`Clone`) |
| `defer` داخل حلقة | ملفات مفتوحة حتى نهاية الدالة | دالة مساعدة لكل تكرار أو إغلاق صريح |
| `time.After` داخل حلقة | مؤقّتات متراكمة | `time.NewTimer` + `Stop` أو `context` |
| نسخ بنية فيها قفل | سباقات/نتائج فاسدة ويُبلّغ `go vet` | مرّر `*T` |
| مقارنة شرائح بـ`==` | لا تُترجم (إلا مع `nil`) | `slices.Equal` |
| تظليل `err` الداخلي | الخطأ الخارجي لا يتغير | لا تعلن `:=` داخل كتلة خطأ |
| `os.Exit` يتخطى `defer` | تنظيف لا يعمل | أعد الخطأ إلى `main` وأخرج هناك |
| `defer` للإغلاق بعد `return` خاطئ | تسرّب واصفات ملفات | `defer f.Close()` فور النجاح مباشرة |
| عدم إغلاق جسم HTTP | استنزاف الاتصالات | `defer resp.Body.Close()` دائماً |
| `http.Get` بلا مهلة | تعليق للأبد | `http.Client{Timeout: ...}` (§21) |
| `len`/`cap` قناة للمزامنة | سباقات خفية | تواصل بالقنوات نفسها لا بلقطاتها |
| عدم استدعاء `cancel` | مؤقّتات وgoroutines متسربة | `defer cancel()` دائماً |
| فهرسة سلسلة بالبايت لليونيكود | حروف مشوّهة (`héllo`) | `range` أو `[]rune(s)` (§7) |
| قسمة صحيحة مقصودة عشرية | نتائج صفرية مفاجئة | حوّل إلى `float64` قبل القسمة |
| تجاهل أخطاء `Close`/`Flush` | فقدان بيانات صامت | افحصها أو مرّرها (§15) |

دلالة متغير الحلقة منذ 1.22 (تفصيلاً): إذا نصّ `go.mod` على `go 1.22` أو أحدث، يحصل كل تكرار في حلقة `for` على متغيرين جديدين (متغير التحكم وعنصر `range`)، فالإغلاقات والـgoroutines تلتقط قيمة كل تكرار. وإن نصّت الوحدة على إصدار أقدم بقيت الدلالة القديمة (متغير واحد مشترك). وفي الكود المختلط قد ترث ملفات بلا `go` directive دلالة الوحدة. لا تعتمد على `i := i` في كود 1.22+ — غير ضار لكنه زائد.

اصطلاحات وأسلوب:

- اتبع `gofmt` (أو `go fmt ./...`) دائماً؛ لا تناقش التنسيق.؛ أسماء قصيرة للمداخل الطرفية (`r`、`w`、`ctx`、`err`)، ولا اختصارات غامضة في الواجهات العامة.؛ أعد الأخطاء آخراً: `(T, error)`؛ وعالج الخطأ فور الحصول عليه، مرة واحدة.؛ فضّل التكوين الصريح على التهيئة السحرية؛ واكتب كوداً مملّاً مقروءاً.
- واجهات صغيرة في جهة المستهلِك؛ وأنواع عينية عند الإرجاع (§13).؛ حزم بأسماء قصيرة بلا عوائق، وملفات بأسماء موضوعية (`server.go` لا `util.go`).

جولة سريعة في المكتبة القياسية (الأكثر استخداماً):

| الحزمة | الاستخدام |
|---|---|
| `fmt` و`errors` | طباعة وتنسيق؛ وإنشاء وتغليف وفحص أخطاء (`Is`، `As`، `Join`) |
| `os` | ملفات وبيئة ووسائط وأذونات |
| `io` / `io/fs` | تدفقات عامة وملفات مضمّنة وواجهات ملفات |
| `bufio` | مخازن مؤقتة وماسحات أسطر |
| `strings`/`bytes` و`strconv` | معالجة نصوص وبايتات؛ وتحويلات رقمية منطقية نصية |
| `sort` / `slices` / `maps` / `cmp` | فرز وبنية خرائط وشرائح وترتيب |
| `crypto/*` و`encoding/*` | تجزئة وTLS؛ وJSON/XML/CSV وbase64/hex |
| `net` / `net/http` / `net/url` | شبكات وخوادم وعملاء HTTP وعناوين URL |
| `context` | إلغاء ومهل وبيانات طلبية |
| `sync` و`time` | أقفال وذرّيات ومجمّعات؛ وتواريخ ومدد ومؤقّتات |
| `math`/`math/big`/`math/rand/v2` و`regexp` | رياضيات وأعداد كبيرة وعشوائية؛ وتعبيرات نمطية RE2 |
| `path/filepath` و`runtime` | مسارات ملفات؛ وإصدار ومعالجات وذاكرة |
| `testing` / `testing/fuzz` عبر `go test` | اختبارات وقياس وfuzz |
| `log/slog` | تسجيل منظّم |

خط زمني مختصر للميزات الحديثة: 1.18 العموميات وfuzz؛ 1.19 الأنواع الذرّية ومهلة الذاكرة الناعمة؛ 1.20 أفعال `%w` متعددة و`errors.Join` و`context.Cause`؛ 1.21 `min`/`max`/`clear` المدمجة و`slices`/`maps` و`slog`؛ 1.22 دلالة متغير الحلقة لكل تكرار ونمط موجّه `ServeMux` بـ`PathValue` و`range` على الأعداد؛ 1.23 التكرار على الدوال (`iter.Seq`) و`maps.Keys` المكرِّرة؛ 1.24 أسماء مستعارة عمومية و`omitzero` في JSON و`os.Root`.

## 27) ملحق الأوامر

```bash
# toolchain and modules
go version && go env; go mod init example.com/app; go env GOROOT GOPATH; go mod tidy && go mod download && go mod verify; go get github.com/x/y@v1.2.3
go mod vendor; go list -m all; go mod why -m github.com/x/y; go clean -cache -testcache -modcache
# build and run
go run .; go run ./cmd/api; go build -o bin/app .; go build ./...
go install ./cmd/api; go install golang.org/x/tools/gopls@latest
# format, vet, docs
gofmt -l -w .; go fmt ./...; go generate ./...; go vet ./...; go doc fmt.Println
go doc -all net/http
# test, bench, fuzz, coverage
go test ./...; go test -v -run TestParse ./internal/parser; go test -count=1 ./...; go test -race ./...
go test -coverprofile=cover.out ./... && go tool cover -html=cover.out; go test -run '^$' -bench . -benchmem ./...; go test -cpuprofile cpu.prof -run '^$' -bench . .; go test -fuzz FuzzParse -fuzztime 30s .
# debug and profile
go build -gcflags="-m" ./...; go tool pprof -http=:8080 heap.prof; go tool pprof -top cpu.prof; go tool trace trace.out
dlv debug ./cmd/api
# security
go vet ./...; govulncheck ./...
# release knobs
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -trimpath -o app .; go build -ldflags "-s -w -X main.version=1.2.3" -o app .; go version -m app
```

## 28) الموارد الرسمية

- [Go documentation](https://go.dev/doc/) — نقطة الدخول الرسمية.؛ [A Tour of Go](https://go.dev/tour/) — جولة تفاعلية رسمية.؛ [Language specification](https://go.dev/ref/spec) — مرجع اللغة الرسمي.؛ [Package documentation](https://pkg.go.dev/std) — وثائق حزم المكتبة القياسية.
- [`go` command reference](https://go.dev/doc/cmd/go) — مرجع أوامر سلسلة الأدوات.؛ [Effective Go](https://go.dev/doc/effective_go) — إرشادات أسلوب رسمية.

