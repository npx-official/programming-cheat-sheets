# Go — Cheat Sheet

> Go 1.22+ · `go` toolchain.

## 1) البدء

```bash
go mod init example.com/app
go run .
go build -o app .
go test ./...
go vet ./...
gofmt -w .
```

```go
package main

import "fmt"

func main() {
    fmt.Println("hello")
}
```

## 2) المتغيرات والأنواع

```go
var x int = 42
y := 10                   // استنتاج داخل الدالة
const Max = 100

var (
    name string = "night"
    ok   bool   = true
)

// الأنواع الأساسية
int int8 int16 int32 int64
uint uint8 uint16 uint32 uint64 uintptr
float32 float64
complex64 complex128
bool string byte rune
```

| النوع | ملاحظة |
|---|---|
| `string` | UTF-8، غير قابل للتعديل |
| `[]T` | شريحة (slice) |
| `[N]T` | مصفوفة ثابتة |
| `map[K]V` | خريطة |
| `struct` | تركيب |
| `interface` | عقد سلوك |
| `chan T` | قناة |
| `func(...)` | دالة |
| `any` | مرادف `interface{}` |

## 3) النصوص

```go
s := "hello"
len(s)
s + " world"
strings.Contains(s, "ell")
strings.Split("a,b", ",")
strings.Join([]string{"a", "b"}, "-")
strings.ToUpper(s)
strings.TrimSpace(s)
strings.ReplaceAll(s, "l", "L")

fmt.Sprintf("%s-%d", "id", 7)
strconv.Itoa(42)
strconv.Atoi("42")
```

> `len(s)` بالبايتات. للأحرف: `for i, r := range s` أو `[]rune(s)`.

## 4) الشرائح (Slices)

```go
v := []int{3, 1, 2}
v = append(v, 4)
v[0]
v[1:3]
len(v)
cap(v)

make([]int, 0, 10)         // len=0 cap=10
copy(dst, src)

for i, x := range v { }
```

> `append` قد يعيد تخصيص المصفوفة؛ خذ القيمة المرجعة دائماً.

## 5) الخرائط (Maps)

```go
m := map[string]int{"a": 1}
m["b"] = 2
v, ok := m["b"]         // ok=false إن لم يوجد
delete(m, "a")
len(m)

for k, v := range m { }

m2 := make(map[string]int)   // جاهزة للكتابة
```

## 6) التحكم

```go
if x > 0 { } else if x == 0 { } else { }

for i := 0; i < 5; i++ { }
for cond { }
for { break }

for i, x := range v { _, _ = i, x }

switch x {
case 1, 2:
    fmt.Println("small")
case 3:
    fallthrough
default:
}

switch {
case x > 10:
case x > 5:
}
```

## 7) الدوال

```go
func add(a, b int) int { return a + b }

func divmod(a, b int) (int, int) {
    return a / b, a % b
}

q, r := divmod(7, 2)

func sum(nums ...int) int {
    total := 0
    for _, n := range nums { total += n }
    return total
}

// دوال متعددة الإرجاع + أسماء
func fail() (n int, err error) {
    return 0, fmt.Errorf("boom")
}

// closure
func counter() func() int {
    n := 0
    return func() int { n++; return n }
}

// defer
func read() {
    f, err := os.Open("data.txt")
    if err != nil { return }
    defer f.Close()
}
```

## 8) Structs وMethods

```go
type Point struct {
    X, Y float64
}

func (p Point) Dist() float64 {
    return math.Hypot(p.X, p.Y)
}

func (p *Point) Move(dx, dy float64) {
    p.X += dx
    p.Y += dy
}

p := Point{X: 1, Y: 2}       // أو Point{1, 2}
p.Move(1, 1)

// embedding
type Named struct {
    Name string
    Point
}
```

| المستقبل | التعديل |
|---|---|
| `func (p Point)` | ينسخ |
| `func (p *Point)` | يعدّل الأصل |

## 9) Interfaces

```go
type Stringer interface {
    String() string
}

type User struct{ Name string }

func (u User) String() string { return "user:" + u.Name }

func printIt(s Stringer) { fmt.Println(s.String()) }

var _ Stringer = User{}     // تحقق وقت الترجمة
```

> التنفيذ ضمني: أي نوع يحقق الدوال يحقق الواجهة.

## 10) الأخطاء

```go
func parse(s string) (int, error) {
    n, err := strconv.Atoi(s)
    if err != nil {
        return 0, fmt.Errorf("parse %q: %w", s, err)
    }
    return n, nil
}

n, err := parse("42")
if err != nil {
    log.Println(err)
}

// unwrap
if errors.Is(err, os.ErrNotExist) { }
var pe *os.PathError
if errors.As(err, &pe) { }
```

```go
// panic/recover — للظروف الاستثنائية فقط
defer func() {
    if r := recover(); r != nil { }
}()
```

## 11) التزامن

```go
var wg sync.WaitGroup
var mu sync.Mutex
counter := 0

for i := 0; i < 5; i++ {
    wg.Add(1)
    go func(n int) {
        defer wg.Done()
        mu.Lock()
        counter++
        mu.Unlock()
    }(i)
}
wg.Wait()

// channels
ch := make(chan int, 2)
go func() { ch <- 42; close(ch) }()
for v := range ch { fmt.Println(v) }

select {
case v := <-ch:
    _ = v
case <-time.After(time.Second):
}
```

## 12) الملفات وJSON

```go
data, err := os.ReadFile("in.txt")
if err != nil { log.Fatal(err) }
err = os.WriteFile("out.txt", data, 0o644)

type User struct {
    Name string `json:"name"`
    Age  int    `json:"age,omitempty"`
}

b, _ := json.Marshal(User{Name: "night"})
var u User
json.Unmarshal(b, &u)
```

## 13) الاختبارات

```go
// math_test.go
func TestAdd(t *testing.T) {
    if add(1, 2) != 3 {
        t.Fatal("want 3")
    }
}

func BenchmarkAdd(b *testing.B) {
    for i := 0; i < b.N; i++ { add(1, 2) }
}
```

```bash
go test -v -race -cover ./...
```

## 14) أخطاء شائعة

| الخطأ | الحل |
|---|---|
| تجاهل `err` | `if err != nil` فوراً |
| `append` بلا إسناد | `v = append(v, x)` |
| كتابة على map غير مهيأة | `make(map[K]V)` |
| حلقة `range` تأخذ عنوان المتغير | انسخ `v := v` أو مرّر كوسيط |
| `nil` interface ليس `nil` | انتبه للـtyped nil |
| goroutine بلا انتظار | `WaitGroup` أو channel |
| `defer` داخل حلقة | يؤجّل حتى نهاية الدالة |
| `time.After` في حلقة | مؤقّت لكل دورة |
