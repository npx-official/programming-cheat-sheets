# Go — Cheat Sheet

> Go 1.24 / 1.25 · language, standard library, concurrency, tooling and security in one file.

## 1) Overview

| Aspect | Detail |
|---|---|
| Paradigm | Imperative, concurrent, composition-oriented; no classes, no inheritance, no exceptions |
| Typing | Static and strong; explicit conversions; interfaces satisfied implicitly (structural) |
| Execution | Compiled ahead of time to a native static binary; very fast builds |
| Memory | Garbage-collected (concurrent mark-sweep); escape analysis chooses stack vs heap |
| Concurrency | Goroutines and channels (CSP), plus `sync`, `sync/atomic` and `context` |
| Versions | 1.22 (Feb 2024), 1.23 (Aug 2024), 1.24 (Feb 2025), 1.25 (Aug 2025); Go 1 compatibility promise |
| Typical uses | CLIs, APIs and network services, infrastructure/DevOps tools, cloud backends |

```go
import "runtime"

runtime.Version()   // "go1.25.0"
runtime.GOOS        // "linux"
runtime.GOARCH      // "amd64"
runtime.NumCPU()    // logical CPUs
```

> Go optimizes for readable, explicit code: `gofmt` ends formatting debates, errors are values, and "don't communicate by sharing memory; share memory by communicating."

## 2) Install and toolchain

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

| Tool | Role |
|---|---|
| `go build` | compile packages and dependencies |
| `go run` | compile to a temp dir and execute |
| `go install` | compile and install to `GOBIN` (or `GOPATH/bin`) |
| `go test` | tests, benchmarks, fuzzing, coverage |
| `gofmt` | canonical formatting (tabs, alignment) |
| `go vet` | built-in static checks |
| `go doc` | terminal documentation |
| `go tool` | pprof, trace, cover, nm, objdump, ... |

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
go test ./...
go test -run TestParse -v ./internal/parser
go vet ./...
gofmt -l -w .            # list, then rewrite, unformatted files
go fmt ./...             # gofmt wrapper
go generate ./...        # run //go:generate directives
go doc fmt.Println
go clean -cache -testcache -modcache
```

> `go install pkg@version` works outside any module and is how CLI tools are installed: `go install golang.org/x/tools/gopls@latest`.

### GOPATH vs modules

```text
GOPATH mode (pre-1.11, off by default since 1.16)     modules
code lived in $GOPATH/src/<import path>               any directory with go.mod
dependencies in $GOPATH/src, no versions              go.mod + go.sum, module cache
GO111MODULE=off/on/auto                               modules always on (1.16+)
```

GOPATH still provides `GOPATH/bin` (installed binaries) and `GOPATH/pkg/mod` (`GOMODCACHE`, the downloaded module cache).

## 3) Program structure, comments, identifiers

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
    if len(os.Args) > 1 && os.Args[1] == "--version" {
        fmt.Println(version)
        return
    }
    fmt.Println("hello")
}
```

- Every file starts with `package name`; executables use `package main` plus `func main()`.
- `main` takes no arguments and returns nothing; exit codes come from `os.Exit`.
- Comments: `// line`, `/* block */`. Doc comments start with the declared name: `// Parse reads ...`.
- Directives: `//go:build linux`, `//go:generate stringer -type=Kind`, `//go:embed`.
- Semicolons are inserted at line ends after certain tokens; the opening brace must stay on the same line as `if`/`for`/`func`/`switch`.

Identifiers: Unicode letters, digits and `_`; must not start with a digit; case-sensitive. Exported means the first letter is uppercase (visible outside the package); unexported means lowercase.

Keywords (25): `break case chan const continue default defer else fallthrough for func go goto if import interface map package range return select struct switch type var`.

Predeclared identifiers: `any bool byte comparable complex64 complex128 error float32 float64 int int8 int16 int32 int64 rune string uint uint8 uint16 uint32 uint64 uintptr`, plus `true false iota nil`, plus `append cap clear close complex copy delete imag len make max min new panic print println real recover`.

Conventional file order: package clause, imports, constants, variables, types, functions.

## 4) Types and literals

| Type | Size | Range / notes |
|---|---|---|
| `int8` | 1 byte | −128 … 127 |
| `int16` | 2 bytes | −32,768 … 32,767 |
| `int32` | 4 bytes | −2³¹ … 2³¹−1 |
| `int64` | 8 bytes | −2⁶³ … 2⁶³−1 |
| `int` | 4 or 8 bytes | platform word size (64-bit on most targets) |
| `uint8` | 1 byte | 0 … 255 (alias `byte`) |
| `uint16` | 2 bytes | 0 … 65,535 |
| `uint32` | 4 bytes | 0 … 2³²−1 (alias `rune` is `int32`) |
| `uint64` | 8 bytes | 0 … 2⁶⁴−1 |
| `uintptr` | word | unsigned integer for pointer bits, for `unsafe` only |
| `float32` | 4 bytes | ~7 decimal digits |
| `float64` | 8 bytes | ~15–17 decimal digits, IEEE-754 double |
| `complex64` / `complex128` | 8 / 16 bytes | `complex(float32, float32)` / `complex(float64, float64)` |
| `bool` | 1 byte | `true`, `false` |
| `string` | 16-byte header | immutable UTF-8 byte sequence |

```go
// integer literals
42, 0b1010, 0o755, 0x1F, 1_000_000
// floating point
3.14, 1e-9, .5, 0x1p-2
// runes and strings
'A', '\n', '\u00e9', '\x41'
"text", "quote: \"", `raw\nstring`
// composite literals
[3]int{1, 2, 3}
[]string{"a", "b"}
map[string]int{"a": 1}
struct{ X int }{1}
```

Zero values:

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

Conversions are always explicit:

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

No implicit numeric conversion: `int64(myInt32)` is required. Untyped constants convert automatically when representable.

Defined types vs aliases:

```go
type Celsius float64          // new defined type; distinct from float64
type ID = int64               // alias: identical to int64
type Handler func(*Request)   // function type
type Grid [][]int             // slice type

func (c Celsius) String() string { return fmt.Sprintf("%.1f°C", float64(c)) }
```

`Celsius` has underlying type `float64` but does not inherit `float64` operations: `float64(c) + 1.0` is required.

Type assertion and type switch:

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

`iota`:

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

Comparable types: booleans, numbers, strings, pointers, channels, interfaces, and arrays/structs whose elements/fields are comparable. Slices, maps and functions compare only to `nil`.

## 5) Variables, constants, scope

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

- `:=` needs at least one new variable and is illegal at package level.
- Assignment is a statement; `a, b = b, a` swaps.
- Unused local variables and imports are compile errors; unused package-level declarations are fine.
- Scope: package block, function block, `if`/`for`/`switch`/`select` blocks, explicit `{}`.
- Shadowing creates a new variable in the inner block:

```go
err := do()
if err != nil {
    err := wrap(err)   // new err; the outer one is untouched (often a bug)
    _ = err
}
```

- Package-level variables initialize in dependency order, then source order; `init()` runs after variables and before `main`, in import order.
- `const` requires a compile-time constant; use `var` for runtime values.
- Lifetime: a local value escapes to the heap when its address outlives the function.

## 6) Operators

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

Precedence, highest to lowest:

| Level | Operators |
|---|---|
| 5 | `* / % << >> & &^` |
| 4 | `+ - | ^` |
| 3 | `== != < <= > >=` |
| 2 | `&&` |
| 1 | `||` |

Unary `+ - ! ^ * & <-` binds tighter than any binary operator. Use parentheses when mixing `&` with `==` or shifts with arithmetic.

- No ternary operator: use `if` or a helper function.
- No operator overloading; `+` concatenates strings and adds numbers.
- Integer division truncates toward zero; `%` takes the sign of the dividend.
- `==` compares structs/arrays field by field; slices, maps and funcs are not comparable except to `nil`.
- Pointer equality compares addresses, not pointed-to values.

## 7) Strings and text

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

Strings are immutable. Concatenating in a loop is O(n²) — use `strings.Builder`:

```go
var b strings.Builder
b.Grow(64)
for i := 0; i < 3; i++ {
    fmt.Fprintf(&b, "item-%d,", i)
}
out := b.String()
b.Reset()
```

| Function | Purpose |
|---|---|
| `Contains`, `HasPrefix`, `HasSuffix` | substring tests |
| `Index`, `LastIndex`, `Count` | positions and occurrences |
| `Split`, `SplitN`, `Fields` | split on separator / whitespace |
| `Join`, `Repeat` | assemble |
| `Replace`, `ReplaceAll`, `NewReplacer` | substitutions |
| `ToLower`, `ToUpper`, `EqualFold` | case handling |
| `TrimSpace`, `Trim`, `TrimPrefix`, `TrimSuffix` | trimming |
| `Cut`, `CutPrefix`, `CutSuffix` | split around a separator (1.18/1.20) |
| `Map` | rune-by-rune transform |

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

`fmt` verbs:

| Verb | Meaning |
|---|---|
| `%v` | default format |
| `%+v` | struct with field names |
| `%#v` | Go-syntax representation |
| `%T` | dynamic type |
| `%d` `%b` `%o` `%x` `%X` | integer bases |
| `%c` | rune as character |
| `%q` | quoted string/rune |
| `%s` | string or `[]byte` |
| `%t` | bool |
| `%f` `%.2f` `%e` `%g` | floats |
| `%p` | pointer address |
| `%w` | wrap an error (`fmt.Errorf` only) |
| `%08d`, `%-10s`, `%6.3f` | width, alignment, precision |
| `%%` | literal percent |

```go
re := regexp.MustCompile(`(?P<year>\d{4})-(\d{2})`)
m := re.FindStringSubmatch("2026-12")
m[1]                                  // "2026"
re.MatchString("x")                   // bool
re.ReplaceAllString("a1b2", "#")      // "a#b#"
```

Compile regular expressions once at package level; `MustCompile` panics on an invalid pattern.

```go
unicode.IsLetter(r), unicode.IsDigit(r), unicode.IsSpace(r)
unicode.ToUpper(r)
utf8.DecodeRuneInString(s)
```

Use `unicode/utf8` for validation and rune counts; `golang.org/x/text` adds case folding and normalization.

## 8) Collections

Arrays have a fixed length and value semantics:

```go
var a [3]int              // [0 0 0]
b := [3]int{1, 2, 3}
c := [...]int{1, 2, 3}    // length inferred
a == b                    // element-wise comparison
```

Assignment and function calls copy the whole array. Use slices in APIs.

Slices are a 24-byte header (pointer, len, cap) over a backing array:

```go
s := []int{1, 2, 3}
s = append(s, 4, 5)
s[1:3]                     // shares the backing array
s[:2], s[2:], s[:0]
s[1:3:4]                   // full slice expression: cap limited to 3
len(s), cap(s)
copy(dst, src)             // copies min(len(dst), len(src))

s = slices.Clone(s)
s = slices.Delete(s, 1, 3) // remove [1,3)
slices.Contains(s, 4)
slices.Index(s, 4)
slices.Sort(s)
slices.SortFunc(people, func(a, b Person) int { return cmp.Compare(a.Age, b.Age) })
slices.BinarySearch(s, 4)  // (index, found)
slices.Equal(a, b)
slices.Max(s), slices.Min(s)
```

`append` doubles small slices and grows large ones by about 25%; capacity is an implementation detail. `make([]T, 0, n)` avoids repeated copies.

Aliasing gotcha:

```go
a := []int{1, 2, 3, 4}
b := a[1:3]        // len 2, cap 3, same memory
b = append(b, 99)  // writes a[3]
// a is now [1 2 3 99]
```

Copy when independence is needed: `b := slices.Clone(a[1:3])`. A sub-slice keeps the whole backing array alive; copy it if it is long-lived and small.

Maps:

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

- Keys must be comparable; values can be any type.
- Reading a nil map is fine; writing panics — always `make` or use a literal.
- `m[k]++` works (read-modify-write).
- Map elements are not addressable: `m["a"].Field = 1` does not compile; store a pointer or reassign the whole struct.
- Sets: `set := map[string]struct{}{}`; test with `_, ok := set[k]`; remove with `delete(set, k)`.

`slices` and `maps` packages (1.21+):

```go
slices.Sort, slices.Contains, slices.Index, slices.Compact, slices.Reverse
maps.Clone, maps.Copy, maps.Equal, maps.DeleteFunc
keys := slices.Collect(maps.Keys(m))   // 1.23: Keys returns iter.Seq
maps.Insert(dst, src)                  // 1.23
```

| Operation | Array | Slice | Map |
|---|---|---|---|
| index / lookup | O(1) | O(1) | average O(1) |
| append | — | amortized O(1) | — |
| insert/delete middle | O(n) | O(n) | — |
| ordered iteration | O(n) | O(n) | O(n log n) after sorting keys |
| memory | inline | header + backing array | buckets, roughly 2× overhead |

Containers:

```go
// container/heap: min-heap driven by Less
type IntHeap []int

func (h IntHeap) Len() int           { return len(h) }
func (h IntHeap) Less(i, j int) bool { return h[i] < h[j] }
func (h IntHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }
func (h *IntHeap) Push(x any)        { *h = append(*h, x.(int)) }
func (h *IntHeap) Pop() any {
    old := *h
    n := len(old)
    x := old[n-1]
    *h = old[:n-1]
    return x
}

h := &IntHeap{3, 1, 2}
heap.Init(h)
heap.Push(h, 0)
min := heap.Pop(h).(int)

l := list.New()          // doubly linked list
l.PushBack(1)
l.PushFront(0)
for e := l.Front(); e != nil; e = e.Next() {
    fmt.Println(e.Value)
}

r := ring.New(3)         // fixed-size circular buffer
```

`container/heap` builds priority queues; `container/list` is rarely needed (slices are faster); `container/ring` suits fixed circular buffers.

Sorting:

```go
sort.Ints(nums)
sort.Strings(names)
sort.Slice(people, func(i, j int) bool { return people[i].Age < people[j].Age })
sort.SliceStable(people, less)
sort.Search(n, func(i int) bool { return nums[i] >= target })
```

Prefer `slices.Sort` / `slices.SortFunc` (1.21+) for typed slices; `sort.Slice` uses reflection and is slower.

Iterators (1.23):

```go
func Backward[E any](s []E) iter.Seq[E] {
    return func(yield func(E) bool) {
        for i := len(s) - 1; i >= 0; i-- {
            if !yield(s[i]) {
                return
            }
        }
    }
}

for v := range Backward([]int{1, 2, 3}) {
    fmt.Println(v)
}
```

## 9) Control flow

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

for i, v := range slice { _, _ = i, v }
for k, v := range m { _, _ = k, v }
for i, r := range str { _, _ = i, r }
for v := range ch { _ = v }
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
    // no implicit fallthrough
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

- `switch` evaluates cases top to bottom; the first match wins.
- `fallthrough` is not allowed in a type switch or in the final case.
- In a type switch, `v` has the matched type inside each single-type case; in a multi-type case it keeps the interface type.
- `break` inside `select`/`switch` breaks that statement; labels break the enclosing loop.
- `goto` cannot jump over variable declarations or into another block.

## 10) Functions, defer, panic

```go
func add(a, b int) int { return a + b }

func divmod(a, b int) (q, r int) {
    q = a / b
    r = a % b
    return               // bare return uses the named results
}

func sum(nums ...int) int {
    total := 0
    for _, n := range nums {
        total += n
    }
    return total
}

sum(1, 2, 3)
xs := []int{1, 2, 3}
sum(xs...)               // spread a slice into a variadic parameter

func apply(f func(int) int, x int) int { return f(x) }

func counter() func() int {
    n := 0
    return func() int { n++; return n }
}
```

Named results plus `defer` can adjust the returned error:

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

`defer` rules:

- Arguments are evaluated when `defer` runs, not when the deferred call runs.
- Deferred calls run LIFO when the function returns, including during a panic.
- Deferred closures can modify named results.
- `defer` inside a loop defers until the function returns — extract a function or close explicitly:

```go
for _, name := range names {
    func() {
        f, err := os.Open(name)
        if err != nil {
            return
        }
        defer f.Close()
        // use f
    }()
}
```

Panic and recover:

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

- `panic` unwinds the stack running deferred calls; an unrecovered panic crashes the program.
- `recover` works only when called directly by a deferred function; elsewhere it returns `nil`.
- Panic for programmer errors and broken invariants, not for expected failures.
- Library code returns errors; `main` and goroutine boundaries may recover to log and exit cleanly.
- `panic(nil)` since 1.21 becomes `*runtime.PanicNilError`, so `recover() != nil`.

Function values and method expressions:

```go
f := strings.ToUpper   // function value
g := p.Move            // method value: receiver bound now
h := (*Point).Move     // method expression: receiver is the first argument
h(&p, 1, 2)
```

## 11) Packages, modules, visibility

- One package per directory; every file in the directory shares the package name.
- Package names are short, lowercase, no underscores: `http`, `json`, `strconv`.
- Exported identifiers start uppercase; everything else is package-private.
- `internal/` packages are importable only by code rooted at the parent of `internal`.
- Import path = module path + subdirectory.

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

- `go.sum` pins module hashes; commit both files.
- Major version 2+ goes in the path: `example.com/lib/v2`.
- `go mod tidy` is the source of truth for requirements.
- `vendor/` is used automatically when present and `go >= 1.14`.

Typical layout:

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

`cmd/` holds binaries, `internal/` holds private code, `testdata/` is ignored by the toolchain, and `pkg/` is an optional convention for public libraries (not required).

Visibility is per identifier, not per type member: unexported fields are inaccessible outside the package, but exported methods can expose behavior safely.

## 12) Structs, methods, embedding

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

Methods:

```go
func (p Point) Dist() float64 { return math.Hypot(p.X, p.Y) }  // value receiver
func (p *Point) Move(dx, dy float64) { p.X += dx; p.Y += dy }  // pointer receiver
```

| Receiver | In method set of `T` | In method set of `*T` | Use for |
|---|---|---|---|
| `func (t T)` | yes | yes | small immutable values |
| `func (t *T)` | no | yes | mutation, large structs, mutexes |

- `p.Move(...)` works on an addressable variable (automatic `&p`); `Point{1, 2}.Move(...)` does not compile.
- A value stored in an interface satisfies only the interfaces in `T`'s method set; pointer-receiver methods require `*T`.
- Never copy a struct containing `sync.Mutex`, `sync.WaitGroup` or `sync.Pool`; pass `*T`. `go vet` reports this.
- Constructors are a convention: `func NewUser(name string) *User`.
- No destructors: use `defer` for cleanup. `runtime.SetFinalizer` exists but is unreliable.

Embedding is composition, not inheritance:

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

- The outer type wins when names collide; access the inner one as `m.Base.ID`.
- Embedding an interface in a struct provides its method set; embedding `*T` promotes the pointer method set.
- Prefer named fields unless promotion is intentional.

Functional options:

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
    for _, opt := range opts {
        opt(s)
    }
    return s
}

srv := NewServer(":8080", WithTimeout(5*time.Second))
```

Anonymous structs and comparison:

```go
point := struct{ X, Y int }{1, 2}
type A struct {
    N int
    S string
}
fmt.Println(A{1, "a"} == A{1, "a"})   // true: all fields comparable
```

## 13) Interfaces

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

- Satisfaction is implicit: no `implements` keyword. A type satisfies an interface when its method set contains the methods.
- An interface value holds a (dynamic type, value) pair; its zero value is `nil`.
- `any` is `interface{}`: it accepts everything and exposes nothing.
- Accept interfaces, return concrete types (usually).
- Keep interfaces small (1–3 methods) and define them where they are consumed.
- Type assertion and type switch are covered in §4.
- `errors.Is` / `errors.As` rely on the `Is`, `As` and `Unwrap` interfaces.

Common standard interfaces:

| Interface | Method | Used by |
|---|---|---|
| `io.Reader` | `Read([]byte) (int, error)` | files, network, compression |
| `io.Writer` | `Write([]byte) (int, error)` | files, buffers, HTTP |
| `io.Closer` | `Close() error` | files, connections |
| `fmt.Stringer` | `String() string` | printing |
| `error` | `Error() string` | errors |
| `http.Handler` | `ServeHTTP(ResponseWriter, *Request)` | HTTP servers |
| `sort.Interface` | `Len`, `Less`, `Swap` | legacy sorting |
| `encoding.TextMarshaler` | `MarshalText() ([]byte, error)` | map keys, JSON |

Nil interface pitfall:

```go
type MyErr struct{}

func (e *MyErr) Error() string { return "boom" }

func bad() error {
    var e *MyErr = nil
    return e            // non-nil interface holding a nil pointer
}

fmt.Println(bad() == nil)   // false
```

Return an untyped `nil` when there is no error.

Type sets and constraints (1.18):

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

- An interface containing type terms can only be used as a constraint, not as a value type.
- `~T` means "underlying type is T", so `type MyInt int` matches.
- `comparable` permits `==`, `!=` and map keys.
- `cmp.Ordered` (1.21) covers all ordered built-in types.

## 14) Generics

```go
func Map[T, U any](xs []T, f func(T) U) []U {
    out := make([]U, 0, len(xs))
    for _, x := range xs {
        out = append(out, f(x))
    }
    return out
}

func Filter[T any](xs []T, keep func(T) bool) []T {
    out := make([]T, 0, len(xs))
    for _, x := range xs {
        if keep(x) {
            out = append(out, x)
        }
    }
    return out
}

type Stack[T any] struct {
    items []T
}

func (s *Stack[T]) Push(v T) { s.items = append(s.items, v) }

func (s *Stack[T]) Pop() (T, bool) {
    var zero T
    if len(s.items) == 0 {
        return zero, false
    }
    v := s.items[len(s.items)-1]
    s.items = s.items[:len(s.items)-1]
    return v, true
}

nums := Map([]int{1, 2}, strconv.Itoa)
st := &Stack[int]{}
st.Push(1)
```

Constraints:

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

- Type inference works from arguments; explicit instantiation is `Map[int, string](xs, f)`.
- Generic types: `type Set[T comparable] map[T]struct{}`.
- Methods cannot declare their own type parameters, only use the receiver's.
- No specialization or overloading; one implementation is compiled (GC-shape stenciling).
- Use `var zero T` for the zero value; `T` cannot be compared with `nil` unless the constraint allows it.
- Type switches on `T` require conversion: `switch v := any(x).(type)`.
- Generic type aliases require 1.24+ (`type A[T any] = B[T]`).
- Generics suit containers and algorithms; interfaces suit behavior. Do not over-generalize.

## 15) Errors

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
    if errors.As(err, &qerr) {
        log.Println(qerr.Code)
    }
    return err
}
```

- `error` is an interface with one method: `Error() string`.
- Wrap with `%w` to keep the chain; `%v` flattens deliberately.
- Multiple `%w` verbs (1.20+) produce `Unwrap() []error`; `errors.Is` / `errors.As` walk every branch.
- `errors.Join(err1, err2)` (1.20) combines errors, skipping nils.
- `errors.Is` compares by identity or the `Is` method; `errors.As` matches a type and assigns the target.
- Never match on error strings; define sentinels or types.
- Sentinels are package-level `var ErrX = errors.New(...)` values; document them.
- Handle an error once: either log it or return it, not both.

Custom error type:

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

- Add context at each layer: `fmt.Errorf("load config: %w", err)`.
- Capture close/flush errors when writing:

```go
if _, err := w.Write(data); err != nil {
    return err
}
return w.Close()
```

- Panic policy: panic only for unrecoverable programmer errors; recover at goroutine and HTTP middleware boundaries; never swallow a recovered panic silently.

## 16) Memory, pointers, GC

```go
x := 42
p := &x          // *int
*p = 43          // x is now 43
q := new(int)    // *int pointing at the zero value
fmt.Println(*q)  // 0
```

- Every argument is passed by value; pointers let a function mutate the caller's variable.
- Returning a pointer to a local is safe: escape analysis moves the value to the heap.
- `&T{}` and `new(T)` both allocate; `&T{...}` allows initialization.
- No pointer arithmetic. `unsafe.Pointer` and `uintptr` are for low-level code only.
- GC: concurrent tri-color mark-sweep, non-generational, sub-millisecond pauses typical.
- `GOGC` (percent, default 100), `GOMEMLIMIT` (soft heap limit, 1.19+), `debug.SetGCPercent`.
- `runtime.GC()` forces a cycle (rarely useful); `runtime.ReadMemStats` for numbers.
- Finalizers (`runtime.SetFinalizer`) are unpredictable; prefer explicit `Close`.
- `sync.Pool` reuses temporary objects; contents may be dropped at any GC.
- Field order affects padding; `unsafe.Sizeof` and `unsafe.Offsetof` measure it.
- Interface boxing and `reflect` allocate; avoid them in hot paths.
- `go build -gcflags="-m"` prints escape decisions (`-m -m` for detail).

## 17) I/O, files, environment, logging

Console:

```go
fmt.Print("no newline")
fmt.Println("line")
fmt.Printf("%s=%d\n", "n", 7)
fmt.Fprintf(os.Stderr, "error: %v\n", err)
s := fmt.Sprintf("%.2f", 3.14159)
```

`fmt.Fprint`, `fmt.Fprintf` and `fmt.Fprintln` accept any `io.Writer`.

Files:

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

os.Mkdir("dir", 0o755)
os.MkdirAll("a/b/c", 0o755)
os.Remove("file")
os.RemoveAll("dir")
os.Rename("a", "b")
info, err := os.Stat("file")   // info.Size(), info.Mode(), info.IsDir()
os.Chmod("file", 0o600)
```

Paths and directories:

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
for sc.Scan() {
    line := sc.Text()
    _ = line
}
if err := sc.Err(); err != nil {
    return err
}

r := bufio.NewReader(f)
line, err := r.ReadString('\n')
_ = line

w := bufio.NewWriter(f)
defer w.Flush()
```

`io`:

```go
io.Copy(dst, src)          // uses ReadFrom/WriteTo fast paths
io.CopyN(dst, src, 1024)
io.ReadAll(r)              // whole stream; only for bounded input
io.LimitReader(r, 1<<20)
io.MultiWriter(w1, w2)
io.TeeReader(r, logWriter)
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

Patterns are relative to the source file; the `all:` prefix includes dotfiles.

Arguments, flags, environment:

```go
os.Args        // [prog, arg1, ...]
os.Exit(1)     // deferred functions do NOT run

port := flag.Int("port", 8080, "listen port")
debug := flag.Bool("debug", false, "debug mode")
timeout := flag.Duration("timeout", 5*time.Second, "request timeout")
flag.Parse()
flag.Args()    // positional arguments

v := os.Getenv("APP_ENV")
v, ok := os.LookupEnv("APP_ENV")
os.Setenv("APP_ENV", "prod")
```

Logging:

```go
log.Printf("started on %s", addr)
log.SetFlags(log.LstdFlags | log.Lshortfile)
log.Fatal(err)   // logs then os.Exit(1)

logger := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
    Level: slog.LevelInfo,
}))
slog.SetDefault(logger)
logger.Info("request", "method", "GET", "path", "/health", "ms", 12)
logger.Error("db failed", "err", err)
logger = logger.With("request_id", id)
```

`slog` (1.21+) is structured and leveled: `slog.String`, `slog.Int`, `slog.Bool`, `slog.Duration`, `slog.Any`, `slog.Group`, `slog.Default()`.

## 18) Serialization and templates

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

b, err := json.Marshal(u)
b, err = json.MarshalIndent(u, "", "  ")
err = json.Unmarshal(b, &u)

dec := json.NewDecoder(r.Body)
dec.DisallowUnknownFields()
dec.UseNumber()
if err := dec.Decode(&u); err != nil {
    return err
}

enc := json.NewEncoder(w)
enc.SetEscapeHTML(false)
enc.SetIndent("", "  ")
enc.Encode(u)
```

- Tags: `-` skips a field, `omitempty` skips zero values (not empty structs), `,string` quotes numbers and bools.
- `omitzero` (1.24) also skips zero structs and other zero values.
- Custom behavior: implement `MarshalJSON() ([]byte, error)` and `UnmarshalJSON([]byte) error`.
- `json.RawMessage` defers decoding; `json.Number` preserves numeric text.
- Map keys must be strings or implement `encoding.TextMarshaler`.
- `time.Time` encodes as RFC 3339; `[]byte` encodes as base64.
- Unknown fields are ignored unless `DisallowUnknownFields` is set.
- Decoding into `any` yields `float64` for numbers unless `UseNumber` is used.

XML:

```go
type Note struct {
    XMLName xml.Name `xml:"note"`
    To      string   `xml:"to"`
    Body    string   `xml:"body"`
    ID      string   `xml:"id,attr"`
    Inner   string   `xml:",innerxml"`
}

b, err := xml.MarshalIndent(n, "", "  ")
err = xml.Unmarshal(b, &n)
```

Tags support `,attr`, `,chardata`, `,innerxml`, `,comment`, and nested paths such as `xml:"parent>child"`.

CSV:

```go
r := csv.NewReader(f)
r.Comma = ';'
r.FieldsPerRecord = -1          // allow variable field counts
records, err := r.ReadAll()
_ = records

for {
    rec, err := r.Read()
    if errors.Is(err, io.EOF) {
        break
    }
    if err != nil {
        return err
    }
    _ = rec
}

w := csv.NewWriter(f)
w.Write([]string{"id", "name"})
w.Flush()
if err := w.Error(); err != nil {
    return err
}
```

CSV has no types: parse fields with `strconv`. Use `encoding/csv` for RFC 4180 instead of hand-rolled splitting.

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

db.SetMaxOpenConns(25)
db.SetMaxIdleConns(25)
db.SetConnMaxLifetime(5 * time.Minute)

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
    var id int64
    var name string
    if err := rows.Scan(&id, &name); err != nil {
        return err
    }
}
if err := rows.Err(); err != nil {
    return err
}

res, err := db.ExecContext(ctx, "UPDATE users SET name = $1 WHERE id = $2", name, id)
n, _ := res.RowsAffected()
```

- `sql.Open` does not connect; `db.PingContext` verifies connectivity.
- Placeholders are driver-specific: `?` for MySQL/SQLite, `$1` for PostgreSQL.
- Always pass arguments; never interpolate values into SQL text.
- `NULL` needs `sql.NullString`, `sql.NullInt64`, or a pointer.
- `rows.Close()` is mandatory (defer) and `rows.Err()` must be checked.

Templates:

```go
tmpl := template.Must(template.ParseFiles("page.html"))
err := tmpl.ExecuteTemplate(w, "page.html", data)

// page.html
// <h1>{{.Title}}</h1>
// {{range .Items}}<li>{{.}}</li>{{end}}
// {{if .Admin}}<a href="/admin">admin</a>{{end}}
// {{with .User}}<p>{{.Name}}</p>{{end}}
```

- `html/template` escapes by context (HTML, attributes, JS, URLs); `text/template` does not escape.
- `template.HTML`, `template.URL` and `template.JS` bypass escaping — trusted content only.
- `{{-` and `-}}` trim surrounding whitespace.
- `{{define "name"}}...{{end}}` declares a template; `{{template "name" .}}` invokes it.
- `{{with .User}}` rebinds dot; `{{range}}` iterates slices, maps and channels.
- Parse templates once at startup and execute per request.

## 19) Concurrency

Goroutines:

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

With `go 1.22+` in `go.mod`, each iteration has its own loop variable, so closures capture distinct values. Before 1.22, pass `i` as an argument or shadow it (`i := i`).

Channels:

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

- Send on a closed channel panics; receive from a closed channel returns the zero value and `false`.
- A nil channel blocks forever, which is useful for disabling a `select` case.
- `len(ch)` and `cap(ch)` are snapshots; never use them for synchronization.
- Directional types: `chan<- int` (send only), `<-chan int` (receive only).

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

- `select` picks randomly among ready cases.
- `time.After` allocates a timer per call; in loops use `time.NewTimer` with `Stop`, or a context.

`sync`:

```go
var mu sync.Mutex
mu.Lock()
counter++
mu.Unlock()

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
b := pool.Get().([]byte)
pool.Put(b)

var m sync.Map          // Load/Store/LoadOrStore/Delete/Range
m.Store("k", 1)
v, ok := m.Load("k")
```

- `sync.Mutex` is not reentrant and must not be copied.
- `sync.Map` suits read-mostly or disjoint-key workloads; a plain map plus `RWMutex` is often faster.
- `sync.Pool` items may be collected at any GC; reset state before reuse.

Atomics:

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

Atomic types (1.19+) replace `atomic.AddInt64(&x, 1)`. Atomics give ordering but not mutual exclusion.

Patterns:

```go
// worker pool
jobs := make(chan Job)
var wg sync.WaitGroup
for i := 0; i < runtime.NumCPU(); i++ {
    wg.Add(1)
    go func() {
        defer wg.Done()
        for j := range jobs {
            process(j)
        }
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
        for _, n := range nums {
            out <- n
        }
    }()
    return out
}

func square(in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for n := range in {
            out <- n * n
        }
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

`g.SetLimit(8)` caps concurrency.

Race detector:

```bash
go test -race ./...
go run -race .
go build -race -o app-race .
```

It reports happens-before violations at runtime, so it only finds races that actually execute. Typical overhead is 5–10×.

Deadlocks: all goroutines blocked. Common causes are unbuffered channels with no receiver, inconsistent lock ordering, and a `WaitGroup` that never reaches zero.

## 20) Context

```go
ctx := context.Background()          // root; never nil
ctx, cancel := context.WithCancel(ctx)
defer cancel()

ctx, cancel = context.WithTimeout(ctx, 5*time.Second)
defer cancel()

ctx, cancel = context.WithDeadline(ctx, time.Now().Add(time.Minute))
defer cancel()

ctx = context.WithValue(ctx, userKey{}, userID)   // key: unexported type
id, ok := ctx.Value(userKey{}).(int64)

select {
case <-ctx.Done():
    return ctx.Err()                 // Canceled or DeadlineExceeded
case res := <-work:
    return res
}
```

- Pass `ctx` as the first parameter: `func Do(ctx context.Context, ...)`.
- Never store a context in a struct and never pass `nil`; use `context.TODO()` while undecided.
- Always call `cancel` (defer) to release the timer and child goroutine.
- `WithValue` is for request-scoped metadata (trace IDs, auth), not optional parameters.
- `context.Cause` and `WithCancelCause` (1.20) propagate a root cause.
- `context.AfterFunc` and `context.WithoutCancel` (1.21).
- `r.Context()` is canceled when the HTTP client disconnects.
- Do not use a context for long-lived background work unless it has an explicit lifetime.

## 21) Networking

HTTP server:

```go
mux := http.NewServeMux()
mux.HandleFunc("GET /health", func(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "text/plain")
    w.WriteHeader(http.StatusOK)
    io.WriteString(w, "ok")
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

- 1.22 patterns: `METHOD /path/{param}`, `{rest...}`, and `{$}` for an exact path; conflicting patterns panic at registration.
- `http.HandlerFunc` adapts a function; `http.Handler` requires `ServeHTTP`.
- Set headers before `WriteHeader`; the first `Write` implies 200.
- `http.Error(w, msg, code)` writes a plain-text error.
- Limit bodies: `r.Body = http.MaxBytesReader(w, r.Body, 1<<20)`.
- Decode JSON with `json.NewDecoder(r.Body)` and check the error.

Middleware:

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
        if r.Header.Get("Authorization") == "" {
            http.Error(w, "unauthorized", http.StatusUnauthorized)
            return
        }
        next.ServeHTTP(w, r)
    })
}

handler := logging(auth(mux))
```

Graceful shutdown:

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

HTTP client:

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

- `http.Get` and `http.Post` use `http.DefaultClient` with no timeout — avoid them in production.
- Always close the body; drain it if the connection should be reused.
- Reuse one `http.Client` (it owns the connection pool).

`net` (TCP/UDP):

```go
ln, err := net.Listen("tcp", ":9000")
if err != nil {
    return err
}
defer ln.Close()
for {
    conn, err := ln.Accept()
    if err != nil {
        return err
    }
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

client := &http.Client{Transport: &http.Transport{
    TLSClientConfig: &tls.Config{MinVersion: tls.VersionTLS12},
}}
```

- `InsecureSkipVerify: true` disables certificate verification — never in production.
- Set `MinVersion` to TLS 1.2+ and let Go choose cipher suites.

## 22) Testing, benchmarking, fuzzing, coverage

```go
// math_test.go — table-driven tests with subtests
package main

import "testing"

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
            t.Parallel()
            if got := add(tt.a, tt.b); got != tt.want {
                t.Fatalf("add(%d,%d) = %d, want %d", tt.a, tt.b, got, tt.want)
            }
        })
    }
}

func helperRand(t *testing.T) int {
    t.Helper() // reported line = caller, not helper
    return 42
}
```

```go
// benchmarks: go test -bench=. -benchmem
func BenchmarkAdd(b *testing.B) {
    for i := 0; i < b.N; i++ {
        add(1, 2)
    }
}

func BenchmarkParse(b *testing.B) {
    b.ReportAllocs()
    for i := 0; i < b.N; i++ {
        b.ResetTimer()
        parse("42")
    }
}

// fuzzing: go test -fuzz=FuzzParse -fuzztime=30s
func FuzzParse(f *testing.F) {
    f.Add("42")
    f.Add("-7")
    f.Fuzz(func(t *testing.T, s string) {
        _, err := parse(s)
        if err == nil {
            if _, err2 := parse(s); err2 != nil {
                t.Fatal("second parse failed")
            }
        }
    })
}

// examples double as docs and tests (// Output: must match)
func ExampleAdd() {
    println(add(1, 2))
    // Output: 3
}
```

```bash
go test ./...                          # all packages
go test -run TestAdd -v ./pkg          # one test, verbose
go test -race ./...                    # data race detector
go test -count=3 ./pkg                 # run 3 times (cache-busting/smoke)
go test -cover ./...
go test -coverprofile=cover.out ./...
go tool cover -func=cover.out          # per-function coverage
go tool cover -html=cover.out          # browser report
go vet ./...
```

- Golden files: store expected output under `testdata/` and compare with `-update` custom flags.
- `testing/fstest.MapFS` and `net/http/httptest` cover filesystem/HTTP code without real I/O.
- External assertion libraries exist, but stdlib `t.Fatal*`/`t.Error*` suffice for most suites.

## 23) Build, deployment, performance

```bash
go build -o app .                                   # binary
go build -ldflags="-s -w" -trimpath -o app .        # smaller, reproducible
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -o app-arm64 .
go install example.com/cmd/app@latest
```

```go
// build tags (top of file, blank line after)
//
//go:build linux && amd64

//go:generate stringer -type=Status

import "runtime/debug"

info, _ := debug.ReadBuildInfo()
println(info.Main.Version) // module version when built as module
```

Performance checklist:

- Escape analysis: `go build -gcflags='-m -m'` shows heap escapes; reduce boxing large values into interfaces when hot.
- Preallocate: `make([]T, 0, n)`, `make(map[K]V, n)` in known-size loops; `strings.Builder` with `Grow`.
- Prefer value receivers for small structs; pointer receivers only when mutating or large.
- `sync.Pool` for reusable buffers — objects may be dropped anytime; never store correctness state in pools.
- Profile before optimizing (Section 24); micro-optimizations without data usually hurt readability for nothing.

## 24) Debugging and profiling

```bash
dlv debug ./...                       # Delve debugger
dlv attach <pid>
go install github.com/go-delve/delve/cmd/dlv@latest
```

```text
(dlv) break main.main
(dlv) continue
(dlv) next          # step over
(dlv) step          # step into
(dlv) print x
(dlv) stack         # goroutine stacks
(dlv) goroutines
```

```go
import _ "net/http/pprof"  // exposes /debug/pprof/* on the default mux (dev only!)

import "runtime/pprof"
f, _ := os.Create("cpu.prof")
pprof.StartCPUProfile(f)
defer pprof.StopCPUProfile()
```

```bash
go test -cpuprofile=cpu.prof -memprofile=mem.prof -bench=.
go tool pprof cpu.prof            # top, list, web commands inside
go tool pprof -http=:8080 cpu.prof
curl localhost:6060/debug/pprof/goroutine?debug=2   # all goroutine stacks
go tool trace trace.out           # execution trace viewer
GODEBUG=gctrace=1 ./app           # GC diagnostics on stderr
```

- `go build -race` instrumentation is slow — profiling/debugging aid, not production default.
- Keep `net/http/pprof` off public servers: it leaks stacks/heap and can be abused for DoS.

## 25) Security

| Risk | Defense |
|---|---|
| SQL injection | parameterized queries; never concatenate SQL strings |
| XSS | `html/template` (auto-escaping); `text/template` only for non-HTML output |
| Weak randomness for tokens | `crypto/rand`; reserve `math/rand` for non-security simulation |
| Timing attacks on secrets | `crypto/subtle.ConstantTimeCompare`, HMAC-SHA256 for MACs |
| Broken TLS | `MinVersion: tls.VersionTLS12`, verify certificates (no `InsecureSkipVerify`) |
| SSRF | allowlist hosts/schemes, timeouts, block private ranges when fetching URLs |
| Path traversal (archives/uploads) | clean paths, reject `..`, write under a fixed root with `0600` files |
| Secret leakage | env vars / secret managers; never commit credentials; `govulncheck` in CI |

```bash
go install golang.org/x/vuln/cmd/govulncheck@latest
govulncheck ./...        # scan module + stdlib for known vulnerabilities
staticcheck ./...        # extra vet-class checks (third-party)
golangci-lint run        # aggregated linters (third-party)
```

```go
import (
    "crypto/aes"
    "crypto/cipher"
    "crypto/rand"
    "crypto/sha256"
)

sum := sha256.Sum256(data)          // integrity/fingerprints, not password storage
key := make([]byte, 32)
rand.Read(key)                       // crypto/rand
block, _ := aes.NewCipher(key)
gcm, _ := cipher.NewGCM(block)     // authenticated encryption (AEAD)
```

## 26) Common pitfalls, idioms, standard library tour, timeline

### Pitfalls

| Pitfall | Fix |
|---|---|
| Loop variable capture (pre-1.22 semantics) | Go 1.22+ gives per-iteration variables; older code: pass `i` as parameter or copy inside |
| Writing to a `nil` map | `make(map[K]V)` before first write (reads are fine) |
| Slice aliasing through `append` | shared backing arrays surprise; copy when independence matters |
| `defer` in long loops | defers run at function exit — extract a helper or close explicitly |
| Goroutine leaks | every goroutine needs a stop path: `ctx.Done()`, closed channel, waitgroup |
| Typed-`nil` interface ≠ `nil` | `var e *MyError; var err error = e` — `err != nil` is true |
| Ignored errors | check immediately; wrap with context (`%w`) |
| `time.After` in hot loop | reuse `time.Timer` with `Reset` |
| Huge range copies | `for _, v := range` copies values; use index/pointer for large structs |
| Forgetting response body close | `defer resp.Body.Close()` after every request |

### Idioms

- Accept interfaces, return structs; keep interfaces small and defined by the consumer.
- Make the zero value useful (e.g. `sync.Pool`, `bytes.Buffer`).
- Errors are values: return them, wrap with context, compare with `errors.Is/As`.
- `gofmt` is law — run it, commit the result.

### Standard library tour (beyond earlier sections)

| Package | Highlights |
|---|---|
| `slices`, `maps`, `cmp` (1.21+) | generic `Contains`, `Sort`, `Clone`, `Keys/Values` |
| `min`, `max`, `clear` builtins (1.21+) | scalar helpers without imports |
| `log/slog` (1.21+) | structured logging, levels, handlers |
| `io/fs`, `testing/fstest` | filesystem abstraction, in-memory FS for tests |
| `embed` | embed files/directories into the binary |
| `container/heap`, `container/list` | priority queues, lists |
| `crypto/*` | sha256/sha512, hmac, aes, tls, x509 |
| `net/http` | client/server, routing (1.22 enhanced `ServeMux` patterns), middleware |
| `flag`, `os/exec`, `os/signal` | CLI flags, subprocesses, signal handling |
| `encoding/json` | marshal/unmarshal, `Decoder` streaming |
| `math/big` | arbitrary-precision integers/decimals |
| `runtime`, `runtime/debug`, `runtime/trace` | GC control, build info, traces |

### Version timeline (selected)

| Release | Highlights |
|---|---|
| 1.18 | generics (type parameters) |
| 1.20 | `errors.Join`, comparable chip/optimization improvements |
| 1.21 | `slices`/`maps`/`cmp`, `log/slog`, builtins `min`/`max`/`clear`, PGO profile-guided optimization (experimental toolchain support) |
| 1.22 | per-iteration loop variables, `range` over integers, enhanced `ServeMux` routing patterns |
| 1.23 | `range`-over-function iterators (`iter.Seq`), unique package |
| 1.24 | generic type aliases, `os.Root` secure file access, Swiss-table maps |

## 27) Command appendix

```bash
# toolchain & modules
go version
go env
go mod init example.com/app
go mod tidy
go mod why example.com/dep
go get example.com/dep@v1.2.3
go install example.com/cmd/tool@latest
go work init ./mod-a ./mod-b

# build & run
go run .
go build -o app .
go build -race -o app-race .
CGO_ENABLED=0 GOOS=windows GOARCH=amd64 go build -o app.exe .

# quality
gofmt -w .
go vet ./...
go test ./... -race -cover
staticcheck ./...
golangci-lint run
govulncheck ./...

# docs & inspection
go doc fmt.Println
go doc -all ./pkg
go list -m all
go list -f '{{.Dir}}' example.com/dep
```

## 28) Official resources

- Documentation home: https://go.dev/doc/
- Language specification: https://go.dev/ref/spec
- Package documentation: https://pkg.go.dev/
- Effective Go: https://go.dev/doc/effective_go
- Go blog: https://go.dev/blog/
- Standard library reference: https://go.dev/pkg/
- Command documentation: `go help`, `go help build`, `go help test`



