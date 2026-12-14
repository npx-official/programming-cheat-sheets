# C# — Cheat Sheet

> .NET 8 (LTS) / C# 12 · `dotnet` CLI · managed, statically typed, async-first.

## 1) Overview

C# is a general-purpose, multi-paradigm language: object-oriented at its core, with functional features (LINQ, lambdas, pattern matching), generics, and first-class async. It compiles to IL and runs on the .NET runtime.

| Aspect | C# / .NET 8 |
|---|---|
| Paradigm | OOP + functional + generic + async-first |
| Typing | static, strong, nominal; `var` is compile-time inference only |
| Memory | managed heap + generational GC; value types inline; `ref struct` is stack-only |
| Execution | compiled to IL, JIT-compiled; ReadyToRun and Native AOT available |
| Runtime | .NET 8 LTS (Nov 2023 – Nov 2026); .NET 9 STS; .NET 10 LTS (Nov 2025) |
| Platforms | Linux, Windows, macOS, Android/iOS (MAUI), WASM, Unity |
| Packages | NuGet |
| Errors | exceptions; no checked exceptions |
| Concurrency | `Task`/`async`, threads, channels, PLINQ, `Parallel` |
| Null | nullable value types `T?`; nullable reference types (opt-in, on in new templates) |

- **Design goals**: productivity, type safety, performance (Span, AOT), cross-platform.
- **Typical uses**: web APIs and sites (ASP.NET Core), services and workers, desktop (WPF/WinForms/MAUI), games (Unity), CLI tools, cloud functions, libraries.
- **Compilation model**: C# → IL + metadata → JIT per method at runtime; `dotnet publish` can precompile (R2R) or emit native code (AOT).
- **Ecosystem**: one BCL (`System.*`) plus NuGet; ASP.NET Core, EF Core, and `Microsoft.Extensions.*` share the same runtime.

## 2) Install and Toolchain

```bash
# Ubuntu/Debian (Microsoft package feed)
sudo apt-get update && sudo apt-get install -y dotnet-sdk-8.0

# Any Linux/macOS, no root, installs to ~/.dotnet
curl -sSL https://dot.net/v1/dotnet-install.sh | bash -s -- --channel 8.0

# macOS
brew install --cask dotnet-sdk

# Windows
winget install Microsoft.DotNet.SDK.8
```

```bash
dotnet --info                  # SDK, runtime, RID, base path
dotnet --list-sdks
dotnet --list-runtimes
dotnet new list                # installed templates
dotnet new console -n app -f net8.0
cd app
dotnet run                     # build + run
dotnet build -c Release
dotnet test
dotnet publish -c Release
```

| Tool | Role |
|---|---|
| `dotnet` CLI | create, restore, build, run, test, publish, pack |
| MSBuild | underlying build engine (`dotnet build` = MSBuild) |
| Roslyn | C# compiler + analyzers + source generators |
| NuGet | package manager and feed client |
| `dotnet format` | formatter + analyzer fixes |
| `dotnet-ef` | EF Core migrations/scaffolding (global tool) |
| `dotnet-counters`, `dotnet-trace`, `dotnet-dump` | runtime diagnostics (global tools) |
| `dotnet watch` | rebuild/restart on file change |

Pin the SDK per repository with `global.json`:

```json
{
  "sdk": {
    "version": "8.0.100",
    "rollForward": "latestFeature"
  }
}
```

```bash
dotnet new globaljson --sdk-version 8.0.100 --roll-forward latestFeature
dotnet new sln -n App
dotnet sln add src/App/App.csproj tests/App.Tests/App.Tests.csproj
dotnet new gitignore
```

Global tools:

```bash
dotnet tool install -g dotnet-ef
dotnet tool install -g dotnet-counters
dotnet tool list -g
dotnet tool update -g dotnet-ef
```

There is no official C# REPL in the SDK. Use a scratch console project with `dotnet run`, or the C# Interactive window (`csi`) that ships with Visual Studio. `dotnet fsi` is F#, not C#.

## 3) Project Structure, Entry Point, Comments, Keywords

```text
App/
├── App.sln
├── global.json
├── Directory.Build.props        # shared MSBuild properties
├── .editorconfig                # style + analyzer severities
├── nuget.config                 # feeds
├── src/
│   └── App/
│       ├── App.csproj
│       └── Program.cs
└── tests/
    └── App.Tests/
        ├── App.Tests.csproj
        └── UnitTest1.cs
```

```csharp
// Program.cs — top-level statements (C# 9+); one file per project
Console.WriteLine("hello");
return 0;                                  // optional process exit code

// classic alternatives (pick one per project)
static int Main(string[] args) => 0;
static async Task<int> Main(string[] args) { await Task.Yield(); return 0; }
```

```csharp
// line comment
/* block comment */
/// <summary>XML doc comment — feeds IntelliSense and doc generation.</summary>
#region Helpers
#endregion
#nullable enable
#if DEBUG
Console.WriteLine("debug build");
#endif
```

Identifiers: letters, digits, `_`; Unicode allowed; `@` escapes a keyword (`@class`). Convention is PascalCase for types/members, camelCase for locals/parameters, `_camelCase` for private fields, `I` prefix for interfaces, `T` prefix for type parameters.

| Keyword group | Keywords |
|---|---|
| Types | `class` `struct` `interface` `enum` `record` `delegate` `object` `string` `bool` `byte` `sbyte` `short` `ushort` `int` `uint` `long` `ulong` `float` `double` `decimal` `char` `void` `dynamic` |
| Modifiers | `public` `private` `protected` `internal` `static` `readonly` `const` `sealed` `abstract` `virtual` `override` `partial` `extern` `unsafe` `volatile` `required` `file` |
| Statements | `if` `else` `switch` `case` `default` `for` `foreach` `while` `do` `break` `continue` `goto` `return` `throw` `try` `catch` `finally` `lock` `using` `yield` `checked` `unchecked` `fixed` |
| Expressions | `new` `this` `base` `is` `as` `typeof` `sizeof` `nameof` `default` `await` `in` `out` `ref` `params` `stackalloc` |
| Contextual | `async` `var` `get` `set` `init` `add` `remove` `value` `where` `when` `with` `record` `required` `global` `nint` `nuint` `notnull` `unmanaged` `scoped` |

## 4) Types and Literals

| Type | Size | Range / note |
|---|---|---|
| `sbyte` / `byte` | 8 bit | -128..127 / 0..255 |
| `short` / `ushort` | 16 bit | ±32K / 0..65,535 |
| `int` / `uint` | 32 bit | ±2.1B / 0..4.29B |
| `long` / `ulong` | 64 bit | ±9.2e18 / 0..1.8e19 |
| `nint` / `nuint` | native | pointer-sized integer (C# 9) |
| `float` | 32 bit | ~7 significant digits |
| `double` | 64 bit | ~15–17 significant digits |
| `decimal` | 128 bit | 28–29 digits, base-10, for money |
| `char` | 16 bit | one UTF-16 code unit |
| `bool` | 1 byte | `true` / `false` |
| `string` | reference | immutable UTF-16 sequence |
| `object` | reference | root of all types |

```csharp
int dec = 1_000_000;
int hex = 0xFF;
int bin = 0b1010_0101;
long big = 9_000_000_000L;
uint u = 42U;
double d = 1.5e-3;
float f = 1.5f;
decimal m = 19.99m;
char c = 'A';
char nl = '\n';
string s = "a\tb";
string path = @"C:\temp";              // verbatim, no escapes
string raw = """
    "quoted" text
    """;                               // raw string literal (C# 11)
bool flag = true;
object boxed = 42;                     // boxing
nint native = 0;
```

`default` values: `0` for numeric types, `false` for `bool`, `'\0'` for `char`, `null` for reference types and `Nullable<T>`, all-zero for structs.

**Value vs reference types**

| | Value type | Reference type |
|---|---|---|
| Examples | `int`, `double`, `bool`, `char`, `struct`, `enum`, tuple, `record struct` | `class`, `interface`, `string`, array, `record`, delegate |
| Storage | inline (stack, field, array slot) | object on heap, variable holds a reference |
| Assignment | copies the value | copies the reference |
| Equality | field-by-field by default | reference identity unless `Equals` is overridden |
| Inheritance | structs cannot inherit (interfaces only) | single base class + interfaces |
| Null | only `T?` | `null` allowed (NRT annotations) |

```csharp
enum Status { Active = 1, Paused = 2 }

[Flags]
enum Access { None = 0, Read = 1, Write = 2, Execute = 4, All = Read | Write | Execute }

var a = Access.Read | Access.Write;
bool canWrite = a.HasFlag(Access.Write);
```

**Conversions and casts**

```csharp
int i = 42;
long l = i;                    // implicit widening
int back = (int)l;             // explicit narrowing
double dd = 3.9;
int t = (int)dd;               // 3 — truncation toward zero
string s1 = 42.ToString();
int p = int.Parse("42");       // throws FormatException
bool ok = int.TryParse("x", out int n);   // false, n == 0
int cv = Convert.ToInt32("42");           // rounds, null -> 0
object obj = "text";
string? str = obj as string;   // null instead of exception
if (obj is string st) { }      // pattern + declaration
checked { int max = int.MaxValue; }       // OverflowException on overflow
```

```csharp
int? maybe = null;             // Nullable<int>
int value = maybe ?? 0;        // coalesce
maybe ??= 1;                   // assign if null
if (maybe.HasValue) Console.WriteLine(maybe.Value);
```

`dynamic` defers type checking to runtime (DLR); avoid it outside interop. `var` and target-typed `new` reduce noise without changing the static type.

## 5) Variables, Constants, Scope, Nullability

```csharp
int count = 0;                          // mutable local
const int Max = 100;                    // compile-time constant, inlined
readonly DateTime _start = DateTime.UtcNow;   // field: assignable in ctor only
static readonly string[] Names = ["a"];       // collection expression (C# 12)

var list = new List<int>();             // List<int>
List<int> other = new();                // target-typed new (C# 9)

string? nick = null;                    // nullable reference (NRT)
string name = null!;                    // null-forgiving: you assert non-null
```

- **`var`**: local variables, `for`/`foreach`/`using` declarations only; the type is fixed at compile time. Not allowed for fields, parameters, or return types.
- **`const`**: primitives, `string`, `null`, and enums; value baked into callers — change requires recompiling them.
- **`static readonly`**: runtime-initialized, one per type; safe for shared immutable data.
- **`readonly` field**: assignable in the declaration or any constructor, nowhere else.
- **Scope**: block, method, type, namespace. Locals cannot be redeclared in the same scope; a local may shadow a field (`this.x` disambiguates).
- **Lifetime**: locals live to end of block; captured locals are hoisted to a compiler-generated class and live as long as the delegate.
- **`ref` locals** alias storage: `ref int r = ref arr[0]; r = 5;` writes `arr[0]`.

**Nullable reference types (C# 8+, enabled in templates)**

```xml
<PropertyGroup>
  <Nullable>enable</Nullable>
  <WarningsAsErrors>nullable</WarningsAsErrors>
</PropertyGroup>
```

```csharp
string? Find(string key) => key == "x" ? "hit" : null;
string? v = Find("y");
Console.WriteLine(v?.Length ?? 0);      // null-safe access
if (v is not null) Console.WriteLine(v.Length);   // flow analysis narrows
ArgumentNullException.ThrowIfNull(v);   // .NET 6+
```

`?` on a reference type is an annotation, not a runtime check. Use `#nullable enable/disable` per file, or `<Nullable>annotations</Nullable>` to warn only in new code.

## 6) Operators and Precedence

```csharp
int a = 7, b = 2;
a + b; a - b; a * b; a / b;      // 3 — integer division
a % b;                            // 1
a++; --b;
a += 3; a -= 1; a *= 2; a /= 2; a %= 3;
a <<= 1; a >>= 1; a &= 0xFF; a |= 0x10; a ^= 0x0F;

bool ok = a > 0 && b != 0 || false;   // short-circuit
bool bit = (a & 0b1100) == 0b0100;
int shift = 1 << 4;                   // 16
int unsignedShift = -8 >>> 1;         // C# 11, logical right shift

string? maybe = null;
string label = maybe ?? "none";
int? len = maybe?.Length;
int first = arr[0];
int last = arr[^1];                   // from end (C# 8)
int[] head = arr[0..2];               // range
Type t = typeof(string);
int size = sizeof(int);
string who = nameof(Parameter);
```

| Precedence (high → low) | Operators |
|---|---|
| Primary | `x.y` `f(x)` `a[i]` `x++` `x--` `new` `typeof` `checked` `default` |
| Unary | `+x` `-x` `!x` `~x` `++x` `--x` `(T)x` `await` |
| Range | `..` |
| Multiplicative | `*` `/` `%` |
| Additive | `+` `-` |
| Shift | `<<` `>>` `>>>` |
| Relational / type | `<` `>` `<=` `>=` `is` `as` |
| Equality | `==` `!=` |
| Logical AND | `&` |
| Logical XOR | `^` |
| Logical OR | `|` |
| Conditional AND | `&&` |
| Conditional OR | `||` |
| Null-coalescing | `??` |
| Conditional | `?:` |
| Assignment / lambda | `=` `+=` `??=` `=>` |

**Equality**

- `string ==` compares content ordinally; `string.Equals(a, b, StringComparison.OrdinalIgnoreCase)` for case-insensitive.
- `record` and `record struct` get value equality, `GetHashCode`, `ToString`, and `Deconstruct`.
- Classes use reference equality unless you override `Equals`/`GetHashCode` (and implement `IEquatable<T>`).
- `ReferenceEquals(a, b)` is always identity. `object.Equals(a, b)` is null-safe virtual equality.
- `==` on `double`/`float` is exact; compare with a tolerance. `decimal` is exact for base-10 money.

## 7) Strings and Text

```csharp
string s = "Hello, world";
s.Length;                     // 12
s[0];                         // 'H'
s[0..5];                      // "Hello"
s[^6..];                      // "world"
s.ToUpperInvariant();
s.ToLowerInvariant();
s.Trim(); s.TrimStart(); s.TrimEnd();
s.Contains("world", StringComparison.OrdinalIgnoreCase);
s.StartsWith("Hello"); s.EndsWith("!");
s.IndexOf("o"); s.LastIndexOf("o");
s.Replace("world", "night");
s.Split(", ", StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries);
string.Join("-", new[] { "a", "b" });        // "a-b"
s.Substring(7, 5);                           // "world" (prefer ranges)
s.Insert(0, "> "); s.Remove(0, 2);
string.IsNullOrEmpty(s);
string.IsNullOrWhiteSpace(s);
string.Concat("a", "b"); string.Format("{0}-{1}", 1, 2);
```

**Interpolation and formatting**

```csharp
decimal price = 19.9m;
Console.WriteLine($"{price:C}");              // culture-aware currency
Console.WriteLine($"{price,10:F2}");          // width 10, 2 decimals
Console.WriteLine($"{DateTime.UtcNow:yyyy-MM-dd HH:mm:ss}");
Console.WriteLine($"{42:X4}");                // 002A
Console.WriteLine($"{0.256:P1}");             // 25.6%
```

`$@""` combines verbatim and interpolation. Raw string literals `"""..."""` (C# 11) need no escaping for quotes or backslashes; interpolation with raw strings uses `$"""...{expr}..."""`.

**Comparison and culture**

```csharp
string.Equals(a, b, StringComparison.Ordinal);            // identifiers, keys
string.Equals(a, b, StringComparison.OrdinalIgnoreCase);  // case-insensitive keys
string.Compare(a, b, StringComparison.CurrentCulture);    // display sorting
a.ToUpper(CultureInfo.InvariantCulture);                  // never ToUpper() for logic
```

Use `StringComparison.Ordinal` for protocol strings, file keys, and identifiers. `ToLower()`/`ToUpper()` without a culture are a Turkish-I bug.

**Builder and allocation**

```csharp
var sb = new StringBuilder();
sb.Append("total: ").Append(total).AppendLine();
sb.AppendJoin(", ", items);
string result = sb.ToString();

string joined = string.Join(",", items);
ReadOnlySpan<char> span = "2026-12-14".AsSpan(0, 4);   // no allocation
```

**Regex**

```csharp
using System.Text.RegularExpressions;

bool isEmail = Regex.IsMatch(input, @"^[^@\s]+@[^@\s]+\.[^@\s]+$");
Match m = Regex.Match(input, @"(?<year>\d{4})-(?<month>\d{2})");
if (m.Success) Console.WriteLine(m.Groups["year"].Value);

// source-generated, compiled at build time (.NET 7+)
public static partial class Patterns {
    [GeneratedRegex(@"\d+", RegexOptions.NonBacktracking)]
    public static partial Regex Digits();
}
```

Always pass a timeout for untrusted patterns (`Regex.IsMatch(input, pattern, RegexOptions.None, TimeSpan.FromSeconds(1))`) or use `RegexOptions.NonBacktracking` to avoid catastrophic backtracking.

**Encoding**

.NET strings are UTF-16; `char` is one code unit, so emoji need surrogate pairs (`Rune` handles scalar values). `Encoding.UTF8.GetBytes(s)` / `Encoding.UTF8.GetString(bytes)` for conversion; `"abc"u8` (C# 11) gives a UTF-8 `ReadOnlySpan<byte>` literal.

## 8) Collections and Data Structures

```csharp
int[] arr = new int[3];               // 0,0,0
int[] nums = [3, 1, 2];               // collection expression (C# 12)
int[,] grid = new int[2, 3];          // rectangular
int[][] jagged = [[1, 2], [3]];       // array of arrays
Array.Sort(nums);
Array.Reverse(nums);
int idx = Array.IndexOf(nums, 3);
Array.Resize(ref nums, 5);            // allocates a new array

var list = new List<int> { 3, 1, 2 };
list.Add(4);
list.AddRange([5, 6]);
list.Insert(0, 0);
list.Remove(1);                       // first match, bool result
list.RemoveAt(0);
list.RemoveAll(x => x > 4);
list.Contains(3);
list.IndexOf(2);
list.Sort();
list.Sort((x, y) => y.CompareTo(x));  // descending
list.Capacity; list.Count;
int[] snapshot = list.ToArray();
```

```csharp
var map = new Dictionary<string, int> { ["a"] = 1 };
map["b"] = 2;                         // add or overwrite
if (map.TryGetValue("a", out int val)) Console.WriteLine(val);
map.TryAdd("c", 3);
map.ContainsKey("a");
map.GetValueOrDefault("z", -1);
map.Remove("b");
foreach (var (key, value) in map) Console.WriteLine($"{key}={value}");

var set = new HashSet<int> { 1, 2, 3 };
set.Add(4);                           // false if already present
set.Contains(2);
set.UnionWith([5, 6]);
set.IntersectWith([2, 3, 9]);
set.ExceptWith([1]);

var q = new Queue<int>();
q.Enqueue(1); q.Dequeue(); q.Peek(); q.Count;

var st = new Stack<int>();
st.Push(1); st.Pop(); st.Peek();
```

| Collection | Ordering | Lookup | Insert/remove | Use when |
|---|---|---|---|---|
| `T[]` | index | O(1) | fixed size | hot paths, interop, spans |
| `List<T>` | index | O(1) index, O(n) search | O(1) amortized add, O(n) insert | default sequence |
| `Dictionary<K,V>` | hash | O(1) avg | O(1) avg | key → value |
| `HashSet<T>` | hash | O(1) avg | O(1) avg | uniqueness, set ops |
| `SortedDictionary<K,V>` | sorted | O(log n) | O(log n) | ordered map |
| `SortedSet<T>` | sorted | O(log n) | O(log n) | ordered unique set |
| `Queue<T>` / `Stack<T>` | FIFO / LIFO | O(1) ends | O(1) | buffers, DFS |
| `LinkedList<T>` | node order | O(n) | O(1) at node | frequent middle edits |
| `ConcurrentDictionary<K,V>` | hash | lock-free reads | locks per bucket | multi-threaded map |
| `ImmutableArray<T>` | index | O(1) | copies on change | shared snapshots |

`SortedList<K,V>` uses less memory than `SortedDictionary` but O(n) inserts. `ReadOnlyCollection<T>`/`IReadOnlyList<T>` expose a read-only view (the underlying list can still change). `System.Collections.Immutable` gives persistent collections.

**IEnumerable vs IQueryable**

| | `IEnumerable<T>` | `IQueryable<T>` |
|---|---|---|
| Runs | in memory (LINQ to Objects) | translated by a provider (EF Core → SQL) |
| Delegates | `Func<T,bool>` | `Expression<Func<T,bool>>` |
| Deferred | yes | yes, until enumeration |
| Use | local data | database/remote queries |

```csharp
IEnumerable<int> q = list.Where(x => x > 1);   // not executed yet
list.Add(10);                                  // q now sees 10
var materialized = q.ToList();                 // executes here

IEnumerable<Order> orders = db.Orders
    .Where(o => o.Total > 100)
    .OrderByDescending(o => o.CreatedAt)
    .Take(20);                                 // still a query
```

**LINQ operators**

```csharp
using System.Linq;

var nums2 = new[] { 1, 2, 3, 4, 5, 6 };

var evens = nums2.Where(x => x % 2 == 0);
var squares = nums2.Select(x => x * x);
var pairs = nums2.SelectMany(x => new[] { x, -x });
var byParity = nums2.GroupBy(x => x % 2);
var lookup = nums2.ToLookup(x => x % 2);
var total = nums2.Sum();
var product = nums2.Aggregate((a, b) => a * b);
var seed = nums2.Aggregate(100, (acc, x) => acc + x);
var ordered = nums2.OrderBy(x => x % 3).ThenByDescending(x => x);
var anyBig = nums2.Any(x => x > 5);
var allPositive = nums2.All(x => x > 0);
var firstEven = nums2.First(x => x % 2 == 0);
var maybeFirst = nums2.FirstOrDefault(x => x > 100);   // 0
var only = nums2.Single(x => x == 3);                  // throws if 0 or >1
var dict = nums2.ToDictionary(x => x, x => x * x);
var distinct = nums2.Distinct();
var chunks = nums2.Chunk(2);                           // .NET 6+
var minBy = nums2.MinBy(x => Math.Abs(x - 4));         // .NET 6+
var zipped = nums2.Zip(new[] { "a", "b" });

var join = orders.Join(customers,
    o => o.CustomerId, c => c.Id,
    (o, c) => new { c.Name, o.Total });
```

`Count()` enumerates; use `Count`/`Length` when the type exposes it. `Any()` is cheaper than `Count() > 0`.

**Deferred execution and iterators**

```csharp
static IEnumerable<int> Naturals(int start = 0) {
    int i = start;
    while (true) yield return i++;
}

var firstFive = Naturals().Take(5).ToList();   // lazy, infinite is fine
```

Each enumeration re-runs the query (and re-queries the database). Materialize once with `ToList()`/`ToArray()` when reusing.

**PLINQ**

```csharp
var parallel = nums2.AsParallel()
    .Where(x => x % 2 == 0)
    .Select(x => x * x)
    .ToList();
```

Only for CPU-bound work over large in-memory data. Ordering is not preserved unless `.AsOrdered()`; shared mutable state needs synchronization; overhead often exceeds the gain for small inputs.

**Spans**

`Span<T>`/`ReadOnlySpan<T>` are stack-only views over arrays, strings, or unmanaged memory — zero-copy slicing without allocation. They cannot be used as fields (except in `ref struct`) or across `await`.

## 9) Control Flow and Pattern Matching

```csharp
if (x > 0) { } else if (x == 0) { } else { }

for (int i = 0; i < 5; i++) { }
foreach (var item in list) { }
while (condition) { }
do { } while (condition);

foreach (var (key, value) in map) { }
foreach (ref int cell in span) { cell++; }   // ref foreach over Span
```

```csharp
switch (value) {
    case 1:
        break;
    case int n when n > 10:
        Console.WriteLine($"big {n}");
        break;
    case string { Length: 0 }:
        Console.WriteLine("empty");
        break;
    default:
        break;
}
```

```csharp
string Describe(object o) => o switch {
    null => "null",
    int n when n < 0 => "negative",
    int n => $"int {n}",
    string s => $"string of {s.Length}",
    int[] { Length: 0 } => "empty array",
    int[] [var first, .., var last] => $"{first}..{last}",   // list pattern (C# 11)
    Point(var x, var y) => $"({x},{y})",                    // positional pattern
    _ => "other",
};

if (input is { Length: > 0 } and not " " and var text) { }
```

| Pattern | Example | Meaning |
|---|---|---|
| Constant | `case 42:` | equality |
| Type | `case string s:` | type test + declare |
| Relational | `case > 0:` | comparison |
| Logical | `case > 0 and < 10:` | `and` `or` `not` |
| Property | `case { Count: 0 }:` | match members |
| Positional | `case Point(var x, var y):` | calls `Deconstruct` |
| List | `case [1, .. var rest]:` | sequence shape (C# 11) |
| `var` | `case var x:` | always matches, declares |
| Discard | `case _:` | always matches |

`break` exits the nearest loop/switch; `continue` skips to the next iteration; `goto` jumps to a label (`goto case 2;` inside a switch). `yield break` ends an iterator.

`checked`/`unchecked` control overflow checking for integral arithmetic:

```csharp
int overflow = unchecked(int.MaxValue + 1);   // wraps
try { checked { int bad = int.MaxValue + 1; } }
catch (OverflowException) { }
```

## 10) Functions, Delegates, Events

```csharp
static int Add(int a, int b = 0) => a + b;
static int Sum(params int[] xs) => xs.Sum();
static void Log(string message, string level = "info") { }

Add(1, 2);
Add(b: 2, a: 1);                 // named arguments, any order
Sum(1, 2, 3);
Log("disk full", level: "warn");

static (string Name, int Age) Get() => ("night", 30);
var (name, age) = Get();

// local function — can capture, can be static
static int Fib(int n) => n < 2 ? n : Fib(n - 1) + Fib(n - 2);

// ref/out/in parameters
static void Increment(ref int x) => x++;
static bool TryHalf(int x, out int half) { half = x / 2; return x % 2 == 0; }
static double Half(in double x) => x / 2;
```

Overloads differ by parameter types/count, not by return type. `params` must be last. Optional parameters must follow required ones. `in` passes by readonly reference (good for large structs).

**Delegates**

```csharp
delegate int BinOp(int a, int b);

BinOp add = (a, b) => a + b;
BinOp combined = add;
combined += (a, b) => a * b;     // multicast: both run
int r = combined(2, 3);          // 6 — only the last result is returned
combined -= add;

Func<int, int> square = x => x * x;
Action<string> log = Console.WriteLine;
Predicate<int> isEven = n => n % 2 == 0;
Comparison<int> cmp = (a, b) => a.CompareTo(b);

Func<int, int, int> multiply = static (a, b) => a * b;   // no capture
```

`Func<...>` returns a value, `Action<...>` returns `void`, `Predicate<T>` is `Func<T,bool>`. Multicast delegates run in subscription order; exceptions from one stop the chain.

**Events**

```csharp
public class Button {
    public event EventHandler? Clicked;          // only this class can raise

    protected virtual void OnClicked() => Clicked?.Invoke(this, EventArgs.Empty);
}

public sealed class ProgressEventArgs(double percent) : EventArgs {
    public double Percent { get; } = percent;
}

var button = new Button();
button.Clicked += (_, _) => Console.WriteLine("clicked");
button.Clicked -= Handler;                        // unsubscribe

static void Handler(object? sender, EventArgs e) { }
```

Use `event EventHandler<TEventArgs>`; raise with `?.Invoke`. An event is a delegate field plus `add`/`remove` accessors — external code can only subscribe. Implement `add`/`remove` manually for custom storage.

**Lambdas, anonymous methods, closures**

```csharp
Func<int, int> twice = delegate (int x) { return x * 2; };   // anonymous method
Func<int, int> inc = x => x + 1;
Func<int, int, int> addd = (a, b) => a + b;
Func<int, int> withDefault = (x = 1) => x;                   // C# 12

static Func<int> Counter() {
    int n = 0;
    return () => ++n;        // captured variable lives on the heap
}
var next = Counter();
next(); next();              // 1, 2 — state persists per closure
```

**Expression trees**

```csharp
using System.Linq.Expressions;

Expression<Func<int, bool>> expr = x => x > 10;
Func<int, bool> compiled = expr.Compile();
bool hit = compiled(42);
```

Expression trees represent code as data; `IQueryable` providers (EF Core) translate them to SQL. Lambdas with statement bodies cannot be converted to expression trees.

## 11) Namespaces, Modules, Visibility

```csharp
// File-scoped namespace (C# 10) — one per file, no braces
namespace MyApp.Core;

using System.Text;
using static System.Math;                                  // Sqrt(...) unqualified
using Dict = System.Collections.Generic.Dictionary<string, int>;   // alias

public sealed class Calc {
    public double Hypotenuse(double a, double b) => Sqrt(a * a + b * b);
}
```

```csharp
// GlobalUsings.cs — applies to the whole project
global using System.Linq;
global using System.Collections.Generic;
global using static System.Console;
```

`<ImplicitUsings>enable</ImplicitUsings>` (SDK default for new projects) auto-adds `System`, `System.Collections.Generic`, `System.IO`, `System.Linq`, `System.Net.Http`, `System.Threading`, `System.Threading.Tasks` for console/library projects.

| Modifier | Visible to |
|---|---|
| `public` | everyone |
| `internal` | same assembly (default for top-level types) |
| `protected` | derived classes |
| `private` | containing type (default for members) |
| `protected internal` | same assembly **or** derived |
| `private protected` | same assembly **and** derived |
| `file` (C# 11) | current file only |

`namespace` is a naming scope, not a deployment unit; assemblies (`.dll`) are the deployment unit, and `InternalsVisibleTo` exposes internals to a friend assembly:

```xml
<ItemGroup>
  <InternalsVisibleTo Include="MyApp.Tests" />
</ItemGroup>
```

Project layout: one project per deployable unit or layer; `Directory.Build.props` for shared properties; `Directory.Packages.props` for central package versions; tests in a sibling `tests/` tree referencing `src/` projects.

## 12) OOP: Classes, Structs, Records, Interfaces

```csharp
public abstract class Shape {
    protected Shape(string name) => Name = name;
    public string Name { get; }
    public abstract double Area { get; }
    public virtual string Describe() => $"{Name}: {Area:F2}";
}

public sealed class Circle : Shape {
    public Circle(double radius) : base("circle") => Radius = radius;
    public double Radius { get; }
    public override double Area => Math.PI * Radius * Radius;
    public override string Describe() => base.Describe() + " (round)";
}

Shape s = new Circle(2);
Console.WriteLine(s.Describe());          // polymorphic dispatch
```

| | `class` | `struct` | `record` | `record struct` |
|---|---|---|---|---|
| Kind | reference | value | reference | value |
| Equality | reference by default | field-wise | value | value |
| Inheritance | single base | interfaces only | single base | none |
| `with` | no (unless custom) | no | yes | yes |
| Mutability | any | any | init-only by default | any |
| Typical use | behavior, identity | small data, perf | DTOs, messages | small DTOs |

**Constructors and object creation**

```csharp
public class Account {
    public Account(string owner) : this(owner, 0m) { }   // chaining
    public Account(string owner, decimal balance) {
        Owner = owner;
        Balance = balance;
    }
    public string Owner { get; }
    public decimal Balance { get; private set; }

    static Account() { /* static ctor: once per type, before first use */ }
}

var a = new Account("night") { Balance = 10m };   // object initializer
```

**Primary constructors (C# 12)** work on classes and structs; the parameters are captured, not turned into properties:

```csharp
public class Logger(string prefix) {
    public void Log(string message) => Console.WriteLine($"{prefix}: {message}");
}

public readonly struct Vector(double x, double y) {
    public double Length => Math.Sqrt(x * x + y * y);
}
```

**Properties**

```csharp
public class Temperature {
    private double _celsius;

    public double Celsius {
        get => _celsius;
        set => _celsius = value;
    }

    public double Fahrenheit => Celsius * 9 / 5 + 32;   // expression-bodied
    public bool IsFreezing { get; private set; } = false;
    public string Unit { get; init; } = "C";            // settable in initializer
    public string? Note { get; set; }

    public string this[int index] => $"{index}:{Celsius}";   // indexer
}
```

| | Field | Property |
|---|---|---|
| Syntax | `private int _x;` | `public int X { get; set; }` |
| Accessors | none | get/set/init, validation, lazy load |
| Interface | cannot appear | can appear |
| Binary compat | fragile | versionable |
| Data binding | no | yes |

Fields are private implementation details; properties are the public contract. `init` allows setting only during construction/initialization. `required` (C# 11) forces callers to set a member:

```csharp
public class Config {
    public required string Host { get; init; }
    public int Port { get; init; } = 8080;
}

var cfg = new Config { Host = "localhost" };
```

**Inheritance and polymorphism**

```csharp
public class Base {
    public virtual void Run() => Console.WriteLine("base");
    public void Fixed() { }
}

public class Derived : Base {
    public override void Run() => Console.WriteLine("derived");   // runtime dispatch
    public new void Fixed() { }                                   // hides, no dispatch
}

public sealed class Final : Derived {
    public sealed override void Run() => Console.WriteLine("final");
}
```

- `virtual` — overridable; `override` — replaces; `sealed override` — stops further overriding.
- `abstract` member/class — no implementation, must be overridden (or the class stays abstract).
- `new` hides a base member (warning CS0108 if omitted); it does **not** participate in polymorphism.
- Only one base class; use interfaces for additional contracts.
- `base.Member` calls the base implementation.

**Interfaces**

```csharp
public interface IRepo<T> {
    T? Get(int id);
    void Save(T item);
    string Describe() => "repo";                 // default implementation (C# 8)
    static abstract IRepo<T> Create();           // C# 11
}

public sealed class MemoryRepo : IRepo<string> {
    public string? Get(int id) => null;
    public void Save(string item) { }
    public static IRepo<string> Create() => new MemoryRepo();
}
```

Explicit implementation is reachable only through the interface:

```csharp
public interface IDescribable { string Describe(); }

public sealed class Named : IDescribable, IFormattable {
    string IDescribable.Describe() => "named";                 // explicit
    public string ToString(string? format, IFormatProvider? provider) => "named";
}

IDescribable d = new Named();
d.Describe();                                                   // "named"
```

**Static, extension, partial, nested**

```csharp
public static class StringExtensions {
    public static bool IsBlank(this string value) => string.IsNullOrWhiteSpace(value);
}

"  ".IsBlank();                        // extension method call

public partial class Order { public int Id { get; set; } }
public partial class Order { public decimal Total { get; set; } }   // same type

public class Outer {
    private int _secret = 42;
    public class Inner {
        public int Peek(Outer o) => o._secret;    // nested sees outer privates
    }
}
```

Extension methods must live in a non-nested, non-generic static class; they cannot access private members. Partial types are merged at compile time (source generators rely on this). Partial methods: `partial void OnSaved();` — implementation optional.

**Records**

```csharp
public record Person(string Name, int Age);

var a = new Person("night", 30);
var b = a with { Age = 31 };                 // non-destructive copy
Console.WriteLine(a == new Person("night", 30));   // True — value equality
Console.WriteLine(a);                              // Person { Name = night, Age = 30 }
var (name, age) = a;                               // Deconstruct

public record Employee(string Name, int Age, string Role) : Person(Name, Age);

public readonly record struct Point(double X, double Y);
```

Records generate `Equals`, `GetHashCode`, `ToString`, `Deconstruct`, `with`, and `IEquatable<T>`. Positional properties are init-only. Use `record` for messages/DTOs and `record struct` for small value objects.

**Operator overloading and equality**

```csharp
public readonly struct Money(decimal amount) : IEquatable<Money> {
    public decimal Amount { get; } = amount;

    public static Money operator +(Money a, Money b) => new(a.Amount + b.Amount);
    public static Money operator *(Money a, decimal k) => new(a.Amount * k);
    public static bool operator ==(Money a, Money b) => a.Amount == b.Amount;
    public static bool operator !=(Money a, Money b) => !(a == b);
    public static implicit operator decimal(Money m) => m.Amount;

    public bool Equals(Money other) => Amount == other.Amount;
    public override bool Equals(object? obj) => obj is Money m && Equals(m);
    public override int GetHashCode() => Amount.GetHashCode();
    public override string ToString() => Amount.ToString("0.00");
}
```

Overload `==` and `!=` as a pair, override `Equals`/`GetHashCode`, and implement `IEquatable<T>` to avoid boxing. Conversion operators (`implicit`/`explicit`) should be unsurprising; prefer named methods otherwise.

## 13) Generics

```csharp
public class Box<T> where T : notnull {
    public T Value { get; }
    public Box(T value) => Value = value;
}

static T Max<T>(T a, T b) where T : IComparable<T> =>
    a.CompareTo(b) >= 0 ? a : b;

static T Create<T>() where T : new() => new T();

static void Use<T>(T item) where T : class, IDisposable => item.Dispose();

static TResult Map<T, TResult>(T value, Func<T, TResult> f) => f(value);
```

| Constraint | Meaning |
|---|---|
| `where T : struct` | non-nullable value type |
| `where T : class` | reference type |
| `where T : class?` | nullable reference type (C# 8) |
| `where T : notnull` | non-nullable (C# 8) |
| `where T : unmanaged` | unmanaged value type (C# 7.3) |
| `where T : new()` | public parameterless ctor; must be last |
| `where T : Base` | that class or a subclass |
| `where T : IComparable<T>` | implements the interface |
| `where T : U` | derived from another type parameter |
| `where T : default` | override/generic disambiguation (C# 9) |
| `where T : allows ref struct` | anti-constraint (C# 13) |

**Variance** applies to generic interfaces and delegates over reference types:

```csharp
IEnumerable<object> objects = new List<string>();          // out T — covariant
IComparer<object> objectComparer = Comparer<object>.Default;
IComparer<string> stringComparer = objectComparer;         // in T — contravariant

// declared as: interface IEnumerable<out T> / interface IComparer<in T>
```

`List<string>` is **not** assignable to `List<object>` — classes are invariant.

**Type inference** works from arguments, so explicit type arguments are rarely needed:

```csharp
var box = new Box<int>(42);
var biggest = Max(3, 7);              // T inferred as int
var made = Create<List<int>>();       // explicit when no argument carries T
Type t = typeof(Box<>);               // open generic
```

Generic math (.NET 7+) unifies numeric algorithms:

```csharp
static T Sum<T>(IEnumerable<T> values) where T : INumber<T> {
    T total = T.Zero;
    foreach (var v in values) total += v;
    return total;
}
```

## 14) Error Handling and Disposal

```csharp
try {
    int n = int.Parse(input);
} catch (FormatException e) when (input.Length > 0) {   // exception filter
    Console.Error.WriteLine($"bad number: {e.Message}");
} catch (OverflowException e) {
    throw new ArgumentOutOfRangeException(nameof(input), e);   // inner exception
} finally {
    // runs on success, failure, and return
}
```

```csharp
try {
    Risky();
} catch (Exception e) {
    Log(e);
    throw;                 // rethrow, preserves stack trace
    // throw e;            // WRONG: resets the stack trace
}
```

`when` filters run before unwinding and can inspect state; a filter returning false continues searching for a handler. Catch the most specific exception first. `finally` always runs except on `Environment.FailFast`/stack overflow.

**Custom exceptions**

```csharp
public sealed class PaymentFailedException : Exception {
    public PaymentFailedException() { }
    public PaymentFailedException(string message) : base(message) { }
    public PaymentFailedException(string message, Exception inner) : base(message, inner) { }
}
```

End with `Exception`, keep it `sealed` unless designed for inheritance, provide the three standard constructors, and do not use `[Serializable]` (obsolete for exceptions in .NET 8).

**Preserving a stack trace across a boundary**

```csharp
using System.Runtime.ExceptionServices;

try { Risky(); }
catch (Exception ex) {
    ExceptionDispatchInfo.Capture(ex).Throw();   // rethrows with original trace
}
```

**Aggregate exceptions** from `Task.Wait`, `Task.WaitAll`, and `Parallel`:

```csharp
try {
    Task.WaitAll(t1, t2);
} catch (AggregateException ae) {
    foreach (var inner in ae.Flatten().InnerExceptions) Log(inner);
}
```

`await` unwraps and throws the first inner exception directly; `Task.WhenAll` exposes all via its `Exception` property.

**using / IDisposable / IAsyncDisposable**

```csharp
using var reader = new StreamReader("data.txt");   // disposed at end of scope
string first = reader.ReadLine()!;

using (var conn = new SqlConnection(cs)) {         // classic block form
    conn.Open();
}

await using var session = await OpenSessionAsync(); // IAsyncDisposable
```

```csharp
public sealed class Connection : IAsyncDisposable {
    public ValueTask DisposeAsync() {
        // release asynchronously
        return ValueTask.CompletedTask;
    }
}
```

**Dispose pattern with a finalizer**

```csharp
public sealed class NativeBuffer : IDisposable {
    private IntPtr _ptr = Marshal.AllocHGlobal(1024);
    private bool _disposed;

    ~NativeBuffer() => Dispose(false);              // finalizer: last resort

    public void Dispose() {
        Dispose(true);
        GC.SuppressFinalize(this);                  // skip the finalizer
    }

    private void Dispose(bool disposing) {
        if (_disposed) return;
        if (disposing) { /* managed resources */ }
        Marshal.FreeHGlobal(_ptr);
        _ptr = IntPtr.Zero;
        _disposed = true;
    }
}
```

Only types owning unmanaged handles need a finalizer; prefer `SafeHandle`. A finalizer delays collection (it needs a second GC pass).

**Argument guards (.NET 6/8)**

```csharp
ArgumentNullException.ThrowIfNull(input);
ArgumentException.ThrowIfNullOrWhiteSpace(name);
ArgumentOutOfRangeException.ThrowIfNegative(count);
ArgumentOutOfRangeException.ThrowIfZero(count);
```

**Global handlers**

```csharp
AppDomain.CurrentDomain.UnhandledException += (_, e) => Log((Exception)e.ExceptionObject);
TaskScheduler.UnobservedTaskException += (_, e) => { Log(e.Exception); e.SetObserved(); };
```

ASP.NET Core uses middleware (`UseExceptionHandler`) instead. A `Result<T>` type is not in the BCL; libraries such as `ErrorOr`/`OneOf` provide one, or define a small readonly struct.

## 15) Memory: Stack, Heap, Span

| | Stack | Heap |
|---|---|---|
| Holds | value-type locals, references, return addresses | objects (class instances, arrays, boxed values, closures) |
| Lifetime | scope of the method | until GC proves unreachable |
| Cost | pointer bump, no GC | allocation + GC tracking |
| Size | ~1 MB per thread (default) | limited by process memory |
| Fragmentation | none | possible, handled by GC compaction |

```csharp
int x = 42;                 // value on the stack
object boxed = x;           // boxing: heap object + copy
int unboxed = (int)boxed;   // unboxing: copy back
```

**Garbage collector**

| Generation | Contents | Collection |
|---|---|---|
| Gen 0 | short-lived objects | frequent, fast |
| Gen 1 | survivors of Gen 0 | medium |
| Gen 2 | long-lived objects | expensive, often full GC |
| LOH | objects ≥ 85,000 bytes | collected with Gen 2, not compacted by default |
| POH | pinned objects | avoids pinning fragmentation |

- Workstation GC (client) vs Server GC (`<ServerGarbageCollection>true</ServerGarbageCollection>` for throughput).
- `GC.GetTotalMemory(false)`, `GC.CollectionCount(0)`, `GCSettings.IsServerGC` for observation.
- `GC.Collect()` is almost always wrong in application code; let the GC decide.
- `IDisposable` releases resources; it does not free managed memory.

**Span and Memory**

```csharp
Span<int> stack = stackalloc int[3] { 1, 2, 3 };
ReadOnlySpan<char> year = "2026-12-14".AsSpan(0, 4);

int[] array = [1, 2, 3];
Span<int> slice = array.AsSpan(1);
slice[0] = 20;                       // array[1] is now 20

Memory<byte> memory = new byte[1024];   // heap-backed, can cross await
```

`Span<T>` is a `ref struct`: stack-only, cannot be boxed, stored in a field of a class, or used across `await`. `Memory<T>` is the heap-safe counterpart. Slicing is O(1) and allocation-free.

**ArrayPool**

```csharp
var pool = ArrayPool<byte>.Shared;
byte[] buffer = pool.Rent(4096);      // may be larger than requested
try {
    int n = await stream.ReadAsync(buffer);
} finally {
    pool.Return(buffer);              // optionally clearArray: true
}
```

**ref / out / in**

```csharp
static void Increment(ref int value) => value++;
static bool TryParse(string text, out int value) => int.TryParse(text, out value);
static double Half(in double value) => value / 2;      // readonly reference
static ref int First(int[] a) => ref a[0];             // ref return

ref int slot = ref array[0];
slot = 99;
```

`out` must be assigned before return; `ref` must be initialized; `in` avoids copying large structs but forbids mutation.

**Unsafe and fixed**

```csharp
unsafe {
    int value = 42;
    int* p = &value;
    Console.WriteLine(*p);
}

unsafe void Fill(int[] data) {
    fixed (int* p = data) {                 // pins the array during the block
        for (int i = 0; i < data.Length; i++) p[i] = i;
    }
}
```

Requires `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>`. `GCHandle.Alloc(obj, GCHandleType.Pinned)` pins manually; `WeakReference<T>` observes without keeping alive. Prefer `Span<T>`, `Marshal`, and `SafeHandle` over raw pointers.

## 16) I/O, Files, Serialization

```csharp
Console.WriteLine("out");
Console.Error.WriteLine("err");
string? line = Console.ReadLine();
int code = Environment.ExitCode;
```

```csharp
using System.IO;

string text = File.ReadAllText("data.txt");
string[] lines = File.ReadAllLines("data.txt");
foreach (string l in File.ReadLines("data.txt")) { }    // lazy, low memory
File.WriteAllText("out.txt", "hello\n");
File.AppendAllText("log.txt", "line\n");
File.Exists("data.txt");
File.Copy("a.txt", "b.txt", overwrite: true);
File.Move("a.txt", "b.txt", overwrite: true);
File.Delete("b.txt");

var info = new FileInfo("data.txt");
info.Length; info.LastWriteTimeUtc; info.Extension;

Directory.CreateDirectory("out/nested");
Directory.Exists("out");
foreach (string f in Directory.EnumerateFiles("out", "*.txt", SearchOption.AllDirectories)) { }
Directory.Delete("out", recursive: true);

string full = Path.Combine("out", "data.txt");
Path.GetFileName(full); Path.GetFileNameWithoutExtension(full);
Path.GetExtension(full); Path.GetDirectoryName(full);
Path.GetFullPath("relative.txt");
Path.GetTempPath(); Path.GetTempFileName();
Path.GetRelativePath("/a", "/a/b/c.txt");
```

**Streams**

```csharp
using var fs = new FileStream("data.bin", FileMode.OpenOrCreate,
    FileAccess.ReadWrite, FileShare.None, bufferSize: 4096, useAsync: true);
await fs.WriteAsync(bytes);
fs.Position = 0;
int read = await fs.ReadAsync(buffer);

using var reader = new StreamReader(fs, Encoding.UTF8, leaveOpen: true);
string? l = await reader.ReadLineAsync();

using var writer = new StreamWriter("out.txt", append: false, Encoding.UTF8);
await writer.WriteLineAsync("hello");
await writer.FlushAsync();
```

`FileMode`: `CreateNew`, `Create`, `Open`, `OpenOrCreate`, `Append`, `Truncate`. `FileShare` controls concurrent access. Always `using` streams; `leaveOpen: true` keeps the inner stream alive when the wrapper is disposed.

**System.Text.Json**

```csharp
using System.Text.Json;
using System.Text.Json.Serialization;

var options = new JsonSerializerOptions {
    PropertyNamingPolicy = JsonNamingPolicy.CamelCase,
    PropertyNameCaseInsensitive = true,
    WriteIndented = true,
    DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull,
    NumberHandling = JsonNumberHandling.AllowReadingFromString,
    Converters = { new JsonStringEnumConverter() },
};

string json = JsonSerializer.Serialize(user, options);
User? back = JsonSerializer.Deserialize<User>(json, options);

public sealed class User {
    [JsonPropertyName("id")] public int Id { get; set; }
    [JsonIgnore] public string Internal { get; set; } = "";
    public string Name { get; set; } = "";
    public string? Nick { get; set; }
}
```

Source generation (trim/AOT friendly, no reflection):

```csharp
[JsonSerializable(typeof(User))]
[JsonSourceGenerationOptions(PropertyNamingPolicy = JsonKnownNamingPolicy.CamelCase)]
internal partial class AppJson : JsonSerializerContext { }

string json = JsonSerializer.Serialize(user, AppJson.Default.User);
```

DOM APIs: `JsonDocument.Parse(json)` for read-only inspection (`RootElement.GetProperty("id").GetInt32()`), `JsonNode.Parse(json)` (.NET 6) for a mutable tree. Dispose `JsonDocument`.

**XML**

```csharp
using System.Xml.Linq;

var doc = XDocument.Load("data.xml");
var names = doc.Root!.Elements("item")
    .Select(e => (string?)e.Attribute("name"))
    .Where(n => n is not null)
    .ToList();

var output = new XDocument(
    new XElement("root",
        new XElement("item", new XAttribute("name", "a"))));
output.Save("out.xml");
```

For untrusted XML, disable DTDs to prevent XXE:

```csharp
var settings = new XmlReaderSettings { DtdProcessing = DtdProcessing.Prohibit };
using var reader = XmlReader.Create(stream, settings);
```

**CSV** has no BCL parser. Quote fields containing separators/quotes/newlines and use a library for reading:

```csharp
static string CsvField(string value) =>
    value.Contains(',') || value.Contains('"') || value.Contains('\n')
        ? $"\"{value.Replace("\"", "\"\"")}\""
        : value;
```

**System.IO.Pipelines** (ASP.NET Core shared framework; NuGet package for console apps) provides pooled, backpressure-aware byte processing:

```csharp
var pipe = new Pipe();
await pipe.Writer.WriteAsync(bytes);
pipe.Writer.Complete();
ReadResult result = await pipe.Reader.ReadAsync();
ReadOnlySequence<byte> buffer = result.Buffer;
pipe.Reader.AdvanceTo(buffer.End);
```

## 17) Async and Concurrency

```csharp
async Task<string> LoadAsync(string url, CancellationToken ct = default) {
    using HttpResponseMessage res = await http.GetAsync(url, ct);
    res.EnsureSuccessStatusCode();
    return await res.Content.ReadAsStringAsync(ct);
}
```

`async` methods return `Task`, `Task<T>`, `ValueTask`, `ValueTask<T>`, or `IAsyncEnumerable<T>`. The compiler builds a state machine; `await` yields the thread instead of blocking it.

```csharp
Task<int> a = F1Async();
Task<int> b = F2Async();
int[] both = await Task.WhenAll(a, b);          // waits for all, throws first
Task<int> first = await Task.WhenAny(a, b);     // first to complete
int value = await first;

await Task.Delay(500, ct);                      // non-blocking sleep
```

| | `Task` | `ValueTask` |
|---|---|---|
| Allocation | heap object | struct, no allocation when synchronous |
| Await count | any | exactly once |
| Use | default | hot paths that usually complete synchronously |

`ValueTask` must not be awaited twice, stored, or used with `WhenAll` directly (convert with `.AsTask()`).

**Cancellation**

```csharp
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5));
CancellationToken ct = cts.Token;
try {
    await WorkAsync(ct);
} catch (OperationCanceledException) when (ct.IsCancellationRequested) {
    // expected cancellation
}
```

Pass the token through every layer; call `ct.ThrowIfCancellationRequested()` in CPU loops. Link tokens with `CancellationTokenSource.CreateLinkedTokenSource(a, b)`.

**ConfigureAwait and synchronization context**

```csharp
await http.GetAsync(url).ConfigureAwait(false);   // library code: no context capture
```

UI apps and legacy ASP.NET have a `SynchronizationContext`; blocking on `.Result`/`.Wait()` can deadlock because the continuation needs the blocked thread. ASP.NET Core has no sync context, but blocking still wastes threads.

```csharp
// deadlock pattern — never do this on a UI thread
string text = LoadAsync(url).Result;
```

**Parallel CPU work**

```csharp
Parallel.For(0, 100, i => Work(i));
Parallel.ForEach(items, item => Work(item));
await Parallel.ForEachAsync(urls, async (url, ct) => await FetchAsync(url, ct));
```

`Parallel` uses the thread pool and is for CPU-bound work. For I/O use `Task.WhenAll`, not `Parallel`.

**IAsyncEnumerable (C# 8)**

```csharp
using System.Runtime.CompilerServices;

static async IAsyncEnumerable<int> RangeAsync(
    int count, [EnumeratorCancellation] CancellationToken ct = default) {
    for (int i = 0; i < count; i++) {
        await Task.Delay(10, ct);
        yield return i;
    }
}

await foreach (int n in RangeAsync(3).WithCancellation(ct)) Console.WriteLine(n);
```

**Channels** — producer/consumer with backpressure:

```csharp
using System.Threading.Channels;

var channel = Channel.CreateBounded<int>(100);
await channel.Writer.WriteAsync(1);
channel.Writer.Complete();

await foreach (int item in channel.Reader.ReadAllAsync(ct)) { }
```

**Synchronization primitives**

```csharp
private readonly object _gate = new();
private int _count;

lock (_gate) { _count++; }                 // Monitor, reentrant, same thread only
Interlocked.Increment(ref _count);         // atomic, no lock
Volatile.Read(ref _flag);

private static readonly SemaphoreSlim Gate = new(1, 1);
await Gate.WaitAsync(ct);
try { /* async critical section */ } finally { Gate.Release(); }
```

`lock` cannot contain `await`. `SemaphoreSlim.WaitAsync` is the async equivalent. `ReaderWriterLockSlim` for read-heavy state; `ConcurrentDictionary`/`ConcurrentQueue`/`ConcurrentBag` for lock-free collections; `BlockingCollection<T>` for classic producer/consumer.

**TaskCompletionSource** bridges callback APIs to `Task`:

```csharp
var tcs = new TaskCompletionSource<int>(TaskCreationOptions.RunContinuationsAsynchronously);
tcs.SetResult(42);
int result = await tcs.Task;
```

**Timers and time**

```csharp
using var timer = new PeriodicTimer(TimeSpan.FromSeconds(1));
while (await timer.WaitForNextTickAsync(ct)) { }

public sealed class Service(TimeProvider clock) {
    public DateTimeOffset Now => clock.GetUtcNow();   // .NET 8, testable
}
```

**async void** is only for event handlers: exceptions cannot be awaited and crash the process via the sync context. Use `async Task` everywhere else.

## 18) Networking

**HttpClient** — one long-lived instance (or `IHttpClientFactory`), not one per request:

```csharp
using System.Net;
using System.Net.Http.Json;

private static readonly HttpClient Http = new(new SocketsHttpHandler {
    PooledConnectionLifetime = TimeSpan.FromMinutes(5),   // picks up DNS changes
    AutomaticDecompression = DecompressionMethods.All,
    MaxConnectionsPerServer = 16,
}) {
    Timeout = TimeSpan.FromSeconds(10),
};

var user = await Http.GetFromJsonAsync<User>("https://api.example.com/users/1");
using HttpResponseMessage res = await Http.PostAsJsonAsync("/users", newUser);
res.EnsureSuccessStatusCode();
string body = await res.Content.ReadAsStringAsync();

using var req = new HttpRequestMessage(HttpMethod.Get, url);
req.Headers.Add("Accept", "application/json");
using HttpResponseMessage streamed = await Http.SendAsync(
    req, HttpCompletionOption.ResponseHeadersRead);
await using Stream s = await streamed.Content.ReadAsStreamAsync();
```

`new HttpClient()` per request exhausts sockets (TIME_WAIT). Set `Timeout` or pass a `CancellationToken`; `HttpClient.Timeout` covers the whole operation including body read. `ResponseHeadersRead` streams large bodies without buffering.

With DI:

```csharp
builder.Services.AddHttpClient("api", c => {
    c.BaseAddress = new Uri("https://api.example.com/");
    c.Timeout = TimeSpan.FromSeconds(10);
});
```

**TCP sockets**

```csharp
using System.Net;
using System.Net.Sockets;
using System.Text;

var listener = new TcpListener(IPAddress.Loopback, 5000);
listener.Start();
using TcpClient client = await listener.AcceptTcpClientAsync();
NetworkStream stream = client.GetStream();

using var reader = new StreamReader(stream, Encoding.UTF8);
using var writer = new StreamWriter(stream, Encoding.UTF8) { AutoFlush = true };
string? line = await reader.ReadLineAsync();
await writer.WriteLineAsync("pong");
```

```csharp
using var tcp = new TcpClient();
await tcp.ConnectAsync("127.0.0.1", 5000);

using var udp = new UdpClient(5001);
UdpReceiveResult packet = await udp.ReceiveAsync();
await udp.SendAsync(bytes, bytes.Length, "127.0.0.1", 5001);
```

TCP is stream-oriented: message framing is your job (length prefix or newline delimiter). UDP is datagram-oriented, unordered, and unreliable.

**SignalR** (`Microsoft.AspNetCore.SignalR.Client`):

```csharp
var hub = new HubConnectionBuilder()
    .WithUrl("https://example.com/hubs/chat")
    .WithAutomaticReconnect()
    .Build();

hub.On<string>("Receive", message => Console.WriteLine(message));
await hub.StartAsync();
await hub.InvokeAsync("Send", "hello");    // waits for completion
await hub.SendAsync("Send", "hello");      // fire and forget
```

```csharp
public sealed class ChatHub : Hub {
    public Task Send(string message) => Clients.All.SendAsync("Receive", message);
}
```

**URLs and escaping**

```csharp
var uri = new Uri("https://example.com:8443/api/items?q=c%23&page=2");
uri.Scheme; uri.Host; uri.Port; uri.AbsolutePath; uri.Query;

string encoded = Uri.EscapeDataString("a b&c");    // a%20b%26c
string decoded = Uri.UnescapeDataString(encoded);
```

**TLS**: .NET negotiates TLS 1.2/1.3 by default and validates certificates. Never disable validation in production; add a custom CA via `SslCertificateTrust` only for private PKI. Pin only when you control rotation.

## 19) Date/Time, Math, Random, Environment

```csharp
using System.Globalization;

DateTime utc = DateTime.UtcNow;                  // Kind = Utc
DateTimeOffset now = DateTimeOffset.UtcNow;      // instant + offset — preferred
DateOnly date = DateOnly.FromDateTime(utc);
TimeOnly time = TimeOnly.FromDateTime(utc);
TimeSpan span = TimeSpan.FromMinutes(90);

DateTime local = utc.ToLocalTime();
var tz = TimeZoneInfo.FindSystemTimeZoneById("Asia/Riyadh");
DateTime riyadh = TimeZoneInfo.ConvertTimeFromUtc(utc, tz);

utc.ToString("O");                               // round-trip ISO 8601
utc.ToString("yyyy-MM-dd HH:mm", CultureInfo.InvariantCulture);
DateTime parsed = DateTime.ParseExact(
    "2026-12-14", "yyyy-MM-dd", CultureInfo.InvariantCulture);
```

`DateTime` has a `Kind` (`Utc`, `Local`, `Unspecified`) and no offset; `DateTimeOffset` stores the offset and is the safer choice for instants. Store UTC in databases, convert at the edges. `DateOnly`/`TimeOnly` (.NET 6) model calendar dates and clock times without a time zone.

```csharp
Math.Abs(-3); Math.Round(2.5, MidpointRounding.AwayFromZero);   // 3
Math.Floor(2.9); Math.Ceiling(2.1); Math.Clamp(15, 0, 10);      // 10
Math.Pow(2, 10); Math.Sqrt(16); Math.Max(1, 2); Math.Min(1, 2);
```

```csharp
int dice = Random.Shared.Next(1, 7);          // thread-safe (.NET 6+)
double r = Random.Shared.NextDouble();
var seeded = new Random(42);                  // deterministic, not for secrets
byte[] key = RandomNumberGenerator.GetBytes(32);   // cryptographic
```

```csharp
Guid id = Guid.NewGuid();
bool ok = Guid.TryParse(text, out Guid g);

byte[] hash = SHA256.HashData(data);          // .NET 5+
string hex = Convert.ToHexString(hash);
string b64 = Convert.ToBase64String(hash);
byte[] raw = Convert.FromBase64String(b64);
```

```csharp
string? home = Environment.GetEnvironmentVariable("HOME");
Environment.CurrentDirectory;
Environment.ProcessorCount;
Environment.NewLine;                          // "\n" on Linux, "\r\n" on Windows
Environment.Exit(1);
Environment.ExitCode = 2;

// top-level statements expose args; classic Main receives string[] args
if (args.Length > 0) Console.WriteLine(args[0]);
```

```csharp
using System.Diagnostics;

using var p = Process.Start(new ProcessStartInfo("ls", "-la") {
    RedirectStandardOutput = true,
    UseShellExecute = false,
});
string output = await p!.StandardOutput.ReadToEndAsync();
await p.WaitForExitAsync();
int exitCode = p.ExitCode;
```

**Culture**: `CultureInfo.CurrentCulture` affects formatting/parsing; `InvariantCulture` is for machine-readable data. Set `CultureInfo.DefaultThreadCurrentCulture` at startup for services. Never parse user data with the current culture unless that is the intent.

## 20) Standard Library Tour

| Namespace / type | What it gives you |
|---|---|
| `System` | primitives, `Math`, `Convert`, `DateTime`, `Guid`, `Environment` |
| `System.Collections.Generic` | `List<T>`, `Dictionary<K,V>`, `HashSet<T>`, `Queue<T>`, `Stack<T>` |
| `System.Collections.Concurrent` | `ConcurrentDictionary`, `ConcurrentQueue`, `BlockingCollection` |
| `System.Linq` | query operators over `IEnumerable<T>` |
| `System.Text` | `StringBuilder`, `Encoding`, `Rune` |
| `System.Text.Json` | serializer, DOM, source generation |
| `System.Text.RegularExpressions` | `Regex`, `[GeneratedRegex]` |
| `System.IO` | files, directories, streams, `Path` |
| `System.IO.Pipelines` | pooled byte pipelines |
| `System.Net.Http` | `HttpClient`, `HttpRequestMessage` |
| `System.Net.Sockets` | `TcpClient`, `TcpListener`, `UdpClient` |
| `System.Threading` | `CancellationToken`, `SemaphoreSlim`, `Interlocked`, `Lock` |
| `System.Threading.Tasks` | `Task`, `Parallel`, `TaskCompletionSource` |
| `System.Threading.Channels` | `Channel<T>` producer/consumer |
| `System.Buffers` | `ArrayPool<T>`, `MemoryPool<T>`, `ReadOnlySequence<T>` |
| `System.Runtime.InteropServices` | `Marshal`, `GCHandle`, `CollectionsMarshal` |
| `System.Runtime.CompilerServices` | `[EnumeratorCancellation]`, `[ModuleInitializer]`, `Unsafe` |
| `System.Diagnostics` | `Stopwatch`, `Activity`, `Process`, `Debug` |
| `System.Security.Cryptography` | hashing, AES, HMAC, random, key derivation |
| `System.Globalization` | `CultureInfo`, `NumberFormatInfo`, `TextInfo` |
| `System.Numerics` | `BigInteger`, `Complex`, `Vector<T>` |
| `System.Reflection` | metadata inspection, attributes, `Activator` |
| `System.Xml.Linq` | LINQ to XML (`XDocument`, `XElement`) |
| `System.ComponentModel.DataAnnotations` | validation attributes |
| `Microsoft.Extensions.*` | DI, configuration, logging, hosted services, `HttpClientFactory` |

## 21) Testing and Benchmarks

```csharp
using Xunit;

public class CalculatorTests {
    [Fact]
    public void Add_ReturnsSum() {
        var calc = new Calculator();
        Assert.Equal(5, calc.Add(2, 3));
    }

    [Theory]
    [InlineData(1, 2, 3)]
    [InlineData(-1, 1, 0)]
    public void Add_ReturnsExpected(int a, int b, int expected) {
        Assert.Equal(expected, new Calculator().Add(a, b));
    }

    [Fact]
    public async Task Get_Throws_OnServerError() {
        await Assert.ThrowsAsync<HttpRequestException>(
            () => client.GetAsync("https://example.com/boom"));
    }
}
```

```csharp
// shared fixture: created once per test class
public sealed class DatabaseFixture : IDisposable {
    public DatabaseFixture() { /* setup */ }
    public void Dispose() { /* teardown */ }
}

public class RepoTests : IClassFixture<DatabaseFixture> {
    private readonly DatabaseFixture _db;
    public RepoTests(DatabaseFixture db) => _db = db;
}
```

Common xUnit assertions: `Equal`, `NotEqual`, `True`, `False`, `Null`, `NotNull`, `Same`, `Contains`, `Empty`, `Single`, `IsType<T>`, `IsAssignableFrom<T>`, `InRange`, `Matches`, `Throws<T>`, `ThrowsAsync<T>`.

| Framework | Test | Data | Setup | Assert |
|---|---|---|---|---|
| xUnit | `[Fact]` | `[Theory]` + `[InlineData]`/`[MemberData]` | constructor / `IClassFixture<T>` | `Assert.Equal` |
| NUnit | `[Test]` | `[TestCase]` | `[SetUp]` / `[TearDown]` | `Assert.That(x, Is.EqualTo(y))` |
| MSTest | `[TestMethod]` | `[DataRow]` | `[TestInitialize]` | `Assert.AreEqual` |

```csharp
// NUnit
[TestFixture]
public class NUnitTests {
    [SetUp] public void Setup() { }
    [Test] public void Adds() => Assert.That(2 + 2, Is.EqualTo(4));
    [TestCase(1, 2, 3)] public void Adds(int a, int b, int sum)
        => Assert.That(a + b, Is.EqualTo(sum));
}

// MSTest
[TestClass]
public class MsTestTests {
    [TestMethod]
    [DataRow(1, 2, 3)]
    public void Adds(int a, int b, int sum) => Assert.AreEqual(sum, a + b);
}
```

**Mocking with Moq**

```csharp
using Moq;

var repo = new Mock<IUserRepo>();
repo.Setup(r => r.Get(1)).Returns(new User { Id = 1 });
repo.Setup(r => r.Save(It.IsAny<User>()));

var service = new UserService(repo.Object);
service.Rename(1, "night");

repo.Verify(r => r.Save(It.Is<User>(u => u.Name == "night")), Times.Once);
repo.Verify(r => r.Get(It.IsAny<int>()), Times.Exactly(2));
```

`Times.Never`, `Times.Once`, `Times.Exactly(n)`, `Times.AtLeastOnce`. NSubstitute is an alternative (`Substitute.For<IRepo>()`, `.Returns(...)`, `.Received()`). Mock only boundaries you own; prefer fakes for complex collaborators.

**Integration tests with `WebApplicationFactory`** (`Microsoft.AspNetCore.Mvc.Testing`):

```csharp
public class ApiTests : IClassFixture<WebApplicationFactory<Program>> {
    private readonly HttpClient _client;
    public ApiTests(WebApplicationFactory<Program> factory) =>
        _client = factory.CreateClient();

    [Fact]
    public async Task Health_ReturnsOk() {
        using var res = await _client.GetAsync("/health");
        res.EnsureSuccessStatusCode();
    }
}
```

Top-level statements make `Program` internal; add `public partial class Program { }` at the end of `Program.cs`. Override services with `factory.WithWebHostBuilder(b => b.ConfigureTestServices(...))`.

**Coverage**

```bash
dotnet add package coverlet.collector
dotnet test --collect:"XPlat Code Coverage"
# report: TestResults/<guid>/coverage.cobertura.xml
dotnet tool install -g dotnet-reportgenerator-globaltool
reportgenerator -reports:coverage.cobertura.xml -targetdir:coveragereport
```

**BenchmarkDotNet**

```csharp
using BenchmarkDotNet.Attributes;
using BenchmarkDotNet.Running;

[MemoryDiagnoser]
public class StringBenchmarks {
    [Benchmark(Baseline = true)]
    public string Concat() => "a" + "b";

    [Benchmark]
    public string Builder() => new StringBuilder().Append("a").Append("b").ToString();
}

BenchmarkRunner.Run<StringBenchmarks>();   // run in Release, never under a debugger
```

Test commands:

```bash
dotnet test
dotnet test --filter "FullyQualifiedName~Calculator"
dotnet test --filter "Category=Slow"
dotnet test --logger "console;verbosity=detailed"
dotnet test --blame
dotnet test --no-build -c Release
```

## 22) Build, NuGet, Publishing

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <LangVersion>12</LangVersion>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Serilog" Version="4.0.0" />
    <ProjectReference Include="../Lib/Lib.csproj" />
  </ItemGroup>
</Project>
```

| Target framework | Use |
|---|---|
| `net8.0` | apps and libraries on .NET 8 |
| `net8.0-browser` | Blazor WebAssembly |
| `net8.0-android` / `net8.0-ios` | MAUI / mobile |
| `netstandard2.0` | libraries shared with .NET Framework |
| `<TargetFrameworks>net8.0;netstandard2.0</TargetFrameworks>` | multi-target build |

```bash
dotnet new classlib -n Lib
dotnet new xunit -n Lib.Tests
dotnet new webapi -n Api
dotnet add package Serilog
dotnet add package xunit --version 2.9.0
dotnet add reference ../Lib/Lib.csproj
dotnet remove package Serilog
dotnet restore
dotnet restore --locked-mode
dotnet list package
dotnet list package --outdated
dotnet list package --vulnerable --include-transitive
dotnet list package --deprecated
dotnet nuget why Api.csproj Serilog
```

Reproducible restore: `<RestorePackagesWithLockFile>true</RestorePackagesWithLockFile>` writes `packages.lock.json`; commit it and restore with `--locked-mode` in CI.

**Central package management** — versions in one file:

```xml
<!-- Directory.Packages.props -->
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
  </PropertyGroup>
  <ItemGroup>
    <PackageVersion Include="Serilog" Version="4.0.0" />
  </ItemGroup>
</Project>
```

```xml
<!-- project file: no Version attribute -->
<PackageReference Include="Serilog" />
```

**Feeds** — `nuget.config`:

```xml
<configuration>
  <packageSources>
    <clear />
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
  </packageSources>
</configuration>
```

**Publishing modes**

| Mode | Command | Trade-off |
|---|---|---|
| Framework-dependent | `dotnet publish -c Release` | smallest, requires runtime |
| Self-contained | `-r linux-x64 --self-contained true` | bundles runtime, ~70 MB |
| Single file | `-p:PublishSingleFile=true` | one executable, extracts natives |
| Trimmed | `-p:PublishTrimmed=true` | smaller, reflection may break |
| ReadyToRun | `-p:PublishReadyToRun=true` | faster startup, larger |
| Native AOT | `-p:PublishAot=true` | no JIT, fast start, reflection limits |
| Invariant globalization | `-p:InvariantGlobalization=true` | no ICU dependency |

```bash
dotnet publish -c Release -r linux-x64 --self-contained true \
  -p:PublishSingleFile=true -p:PublishTrimmed=true
dotnet publish -c Release -p:PublishAot=true
dotnet pack -c Release -o artifacts
dotnet nuget push artifacts/App.1.0.0.nupkg \
  --source https://api.nuget.org/v3/index.json --api-key "$NUGET_API_KEY"
```

Native AOT requires source-generated JSON (`JsonSerializerContext`), source-generated regex (`[GeneratedRegex]`), and no runtime `Assembly.Load`/`Reflection.Emit`. Trimming has similar constraints; test the published artifact, not just `dotnet run`.

**Analyzers and style**

```xml
<PropertyGroup>
  <EnableNETAnalyzers>true</EnableNETAnalyzers>
  <AnalysisLevel>latest-recommended</AnalysisLevel>
  <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
</PropertyGroup>
```

```ini
# .editorconfig
root = true

[*.cs]
indent_style = space
indent_size = 4
csharp_style_namespace_declarations = file_scoped:warning
dotnet_diagnostic.CA2007.severity = none
dotnet_diagnostic.CA1848.severity = suggestion
```

```bash
dotnet format
dotnet format --verify-no-changes
dotnet format analyzers --severity warn
dotnet build -warnaserror
```

**Source generators** run at compile time and emit C#: `System.Text.Json` contexts, `[GeneratedRegex]`, `[LoggerMessage]`, `IIncrementalGenerator` implementations, and `Microsoft.Extensions.Logging` helpers. Set `<EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>` to inspect output under `obj/generated`.

## 23) Debugging, Diagnostics, Logging

```bash
dotnet watch run                 # rebuild + restart on change
dotnet watch test
dotnet run --launch-profile https
dotnet run -- --verbose         # args after -- go to the app
```

`Properties/launchSettings.json` defines profiles (environment variables, URLs, `commandName`). In VS Code, `launch.json` with `"type": "coreclr"`, `"request": "launch"`, `"program": "${workspaceFolder}/bin/Debug/net8.0/App.dll"`.

```csharp
using System.Diagnostics;

Debug.Assert(count >= 0, "count must be non-negative");
Debug.WriteLine($"count={count}");
Debugger.Break();                        // break when attached

[DebuggerDisplay("Order {Id}, total {Total}")]
public class Order { public int Id { get; set; } public decimal Total { get; set; } }
```

Conditional breakpoints (expression or hit count), `$exception` in the watch window, and `Debug > Windows > Parallel Stacks` for async hangs.

**Runtime diagnostics (global tools)**

```bash
dotnet-counters monitor -p <PID> --counters System.Runtime
dotnet-trace collect -p <PID> --duration 00:00:10
dotnet-dump collect -p <PID>
dotnet-dump analyze core_20261214.dmp     # then: clrstack, dumpheap -stat, gcroot
dotnet-gcdump collect -p <PID>
dotnet-stack report -p <PID>
```

`dotnet-counters` for live CPU/GC/thread-pool metrics, `dotnet-trace` for sampled CPU traces, `dotnet-dump` for post-mortem managed heap/stack, `dotnet-gcdump` for heap graphs, `dotnet-stack` for managed stacks.

**Logging with `ILogger<T>`**

```csharp
public sealed class Worker(ILogger<Worker> logger) {
    public void Run(int count) {
        logger.LogInformation("Processing {Count} items at {Time}", count, DateTimeOffset.UtcNow);
        using (logger.BeginScope("job {JobId}", Guid.NewGuid())) {
            logger.LogDebug("scope active");
        }
        logger.LogError(ex, "job {JobId} failed", jobId);
    }
}
```

```csharp
public partial class Worker {
    [LoggerMessage(Level = LogLevel.Information, Message = "Processed {Count} items in {Elapsed} ms")]
    private partial void LogProcessed(int count, long elapsed);
}
```

Structured logging keeps `{Placeholders}` as fields, not string concatenation. Levels: `Trace`, `Debug`, `Information`, `Warning`, `Error`, `Critical`. Configure providers (`Console`, `Debug`, `EventSource`, OpenTelemetry) in `appsettings.json` or code. Use `ActivitySource`/`Activity` for distributed tracing and `Stopwatch` for local timing.

## 24) Performance

Measure before optimizing: BenchmarkDotNet for micro-benchmarks, `dotnet-counters`/`dotnet-trace` for production behavior, `Stopwatch` for coarse timing.

```csharp
[MemoryDiagnoser]
public class AllocBenchmarks {
    [Benchmark(Baseline = true)]
    public int SumLinq() => Enumerable.Range(1, 1000).Where(x => x % 2 == 0).Sum();

    [Benchmark]
    public int SumLoop() {
        int total = 0;
        for (int i = 2; i <= 1000; i += 2) total += i;
        return total;
    }
}
```

Common wins:

- **Allocation**: prefer `struct` for small immutable values, `Span<T>` for slicing, `ArrayPool<T>` for buffers, `StringBuilder` for loops, `ValueTask` on hot sync paths.
- **Collections**: presize (`new List<T>(capacity)`, `new Dictionary<K,V>(capacity)`), use `TryGetValue` instead of `ContainsKey` + indexer, `HashSet<T>` for membership, `CollectionsMarshal.AsSpan(list)` to iterate a `List<T>` without bounds checks.
- **Strings**: `StringComparison.Ordinal` for logic, `string.Create`/interpolation over concatenation, avoid `ToLower()` in comparisons, cache repeated substrings.
- **LINQ**: fine for clarity; in hot loops replace with `for`/`foreach`, avoid closures that capture, avoid multiple enumeration, use `Any()` instead of `Count() > 0`.
- **Async**: don't wrap synchronous work in `Task.Run` on a server; avoid `async` state machines for methods that return a cached `Task`; use `ConfigureAwait(false)` in libraries.
- **JIT/AOT**: `[MethodImpl(MethodImplOptions.AggressiveInlining)]` on tiny hot methods, `sealed` classes to enable devirtualization, ReadyToRun for startup, Native AOT for CLI tools.
- **GC**: Server GC for throughput-oriented services, avoid LOH churn (large arrays), pool buffers, do not call `GC.Collect()`.
- **Startup**: trim, R2R, reduce DI graph, lazy-load heavy modules.

Complexity still dominates: an O(n²) loop with perfect micro-optimizations loses to an O(n log n) algorithm. Profile first, then change one thing at a time.

## 25) Security

**SQL injection** — always parameterize:

```csharp
using var cmd = new SqlCommand("SELECT Id, Name FROM Users WHERE Id = @id", conn);
cmd.Parameters.Add("@id", SqlDbType.Int).Value = id;

// EF Core: expression trees are parameterized
var user = await db.Users.FirstOrDefaultAsync(u => u.Email == email);
var rows = db.Users.FromSqlInterpolated($"SELECT * FROM Users WHERE Email = {email}");
```

Never build SQL with `+`/interpolation into `FromSqlRaw`/`CommandText`. Validate sort/column names against an allow-list (they cannot be parameters).

**XSS** — Razor encodes `@value` by default:

```cshtml
<p>@Model.Comment</p>                  @* HTML-encoded *@
<p>@Html.Raw(Model.Comment)</p>        @* dangerous — only for trusted HTML *@
```

Encode for the right context: HTML body, attribute, JavaScript (`JavaScriptEncoder.Default.Encode`), URL. Add a CSP header (`default-src 'self'`) as defense in depth. Never concatenate user input into inline scripts.

**CSRF** — MVC/Razor forms emit antiforgery tokens; validate with `[ValidateAntiForgeryToken]` or `AutoValidateAntiforgeryToken`. APIs should use SameSite cookies plus a token header, or bearer tokens (not ambient cookies).

**Secrets** — never commit them:

```bash
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:Db" "Server=...;Password=..."
dotnet user-secrets list
dotnet user-secrets remove "ConnectionStrings:Db"
dotnet user-secrets clear
```

User secrets live outside the repo (per-user profile) and load automatically in Development. In production use environment variables, a vault (Azure Key Vault, AWS Secrets Manager, HashiCorp Vault), or the platform secret store. `appsettings.json` is for non-secret defaults.

**Data Protection** (ASP.NET Core) for tokens, cookies, and encrypted payloads:

```csharp
public sealed class TokenService(IDataProtectionProvider provider) {
    private readonly IDataProtector _protector = provider.CreateProtector("tokens.v1");

    public string Protect(string value) => _protector.Protect(value);
    public string Unprotect(string value) => _protector.Unprotect(value);
}
```

Persist the key ring (`PersistKeysToFileSystem`, `ProtectKeysWithCertificate`) and share it across instances; otherwise tokens fail after restart or on another node.

**Cryptography**

```csharp
using System.Security.Cryptography;

byte[] hash = SHA256.HashData(data);
byte[] mac = HMACSHA256.HashData(key, data);

byte[] aesKey = RandomNumberGenerator.GetBytes(32);
byte[] nonce = RandomNumberGenerator.GetBytes(12);      // never reuse
byte[] tag = new byte[16];
byte[] cipher = new byte[plaintext.Length];
using var aes = new AesGcm(aesKey, tag.Length);
aes.Encrypt(nonce, plaintext, cipher, tag);
aes.Decrypt(nonce, cipher, tag, plaintext);

byte[] salt = RandomNumberGenerator.GetBytes(16);
byte[] derived = Rfc2898DeriveBytes.Pbkdf2(
    password, salt, 210_000, HashAlgorithmName.SHA256, 32);

bool same = CryptographicOperations.FixedTimeEquals(a, b);
```

Use AES-GCM (authenticated), never ECB, never a static IV/nonce, never MD5/SHA-1/DES for security. Use `RandomNumberGenerator`, not `Random`, for keys/tokens. For password storage use ASP.NET Core Identity's `PasswordHasher<T>` or PBKDF2/Argon2 with a per-user salt.

**Deserialization**

- `BinaryFormatter` is disabled in .NET 8 (throws) and removed in .NET 9 — do not use it.
- `Newtonsoft.Json` with `TypeNameHandling.All/Objects` enables gadget-chain RCE; leave it `None`.
- `System.Text.Json` does not instantiate arbitrary types; polymorphic deserialization requires explicit `[JsonDerivedType]` registrations.
- XML: prohibit DTDs (`DtdProcessing.Prohibit`) and never resolve external entities.

**Path traversal and file permissions**

```csharp
string root = Path.GetFullPath("uploads");
string full = Path.GetFullPath(Path.Combine(root, userPath));
if (!full.StartsWith(root + Path.DirectorySeparatorChar, StringComparison.Ordinal))
    throw new InvalidOperationException("path escapes upload root");

File.SetUnixFileMode(path, UnixFileMode.UserRead | UnixFileMode.UserWrite);   // .NET 7+
```

**Dependency audit**

```bash
dotnet list package --vulnerable --include-transitive
dotnet list package --deprecated
dotnet list package --outdated
```

Enable NuGet audit (on by default in .NET 8 SDK), keep lock files, run `dotnet restore --locked-mode` in CI, and update transitive packages explicitly when an advisory lands.

**Logging hygiene**: never log passwords, tokens, full card numbers, or PII; redact at the logging boundary. Return generic errors to clients and keep details in server logs. Validate all input at the boundary (`DataAnnotations`, manual checks) and treat authorization as per-endpoint, not per-UI.

## 26) Idioms and Style

| Item | Convention |
|---|---|
| Types, methods, properties, events | `PascalCase` |
| Locals, parameters | `camelCase` |
| Private fields | `_camelCase` |
| Interfaces | `I` prefix (`IRepo`) |
| Type parameters | `T`, `TKey`, `TValue` |
| Async methods | `Async` suffix, return `Task`/`ValueTask` |
| Constants | `PascalCase` (`MaxRetries`) |
| Files | one public type per file, named after it |

- Enable `<Nullable>enable</Nullable>` and fix warnings instead of suppressing them.
- Prefer `var` when the right-hand side makes the type obvious; spell it out when it does not.
- Use file-scoped namespaces, `using` directives outside the namespace, sorted.
- Mark classes `sealed` unless designed for inheritance; make structs `readonly` when possible.
- Use `record` for DTOs/messages, `class` for behavior, `struct` for small values.
- Return `IReadOnlyList<T>`/`IEnumerable<T>` from public APIs; accept the least specific type you need.
- Use `required` + `init` for immutable configuration objects.
- Prefer expression-bodied members for one-liners; use braces for anything longer.
- Use `nameof(x)` instead of string literals; `ArgumentNullException.ThrowIfNull(x)` for guards.
- Prefer `TryGetValue`, `TryParse`, and `FirstOrDefault` over exception-driven flow.
- Use `using` declarations for disposal; `await using` for async resources.
- Keep methods short and single-purpose; avoid `#region` as structure.
- Format with `dotnet format` and enforce `.editorconfig` in CI (`--verify-no-changes`).
- Document public APIs with XML comments; document *why*, not *what*.

## 27) Common Pitfalls and Version Timeline

| Pitfall | Why it hurts | Fix |
|---|---|---|
| `async void` | exceptions crash the process, caller cannot await | `async Task`; `async void` only for event handlers |
| `.Result` / `.Wait()` | blocks a thread, deadlocks with a sync context | `await` all the way |
| `throw ex;` | resets the stack trace | `throw;` |
| `catch (Exception) { }` | swallows bugs and cancellation | catch specific, filter, log, rethrow |
| `==` on classes | reference identity, not value | override `Equals`/`GetHashCode` or use `record` |
| `==` on `double` | binary rounding | tolerance compare; `decimal` for money |
| LINQ enumerated twice | double query/allocation, inconsistent data | materialize with `ToList()` once |
| `Count() > 0` | enumerates the whole sequence | `Any()` |
| `new HttpClient()` per call | socket exhaustion, TIME_WAIT | static instance or `IHttpClientFactory` |
| String `+` in a loop | O(n²) allocations | `StringBuilder` |
| `ToLower()` for comparison | culture bugs (Turkish I) | `StringComparison.OrdinalIgnoreCase` |
| `DateTime.Now` stored | ambiguous across zones/DST | `UtcNow` / `DateTimeOffset` |
| Mutable `List<T>` property | callers mutate internal state | expose `IReadOnlyList<T>` |
| `struct` without `Equals` | reflection-based default equality | implement `IEquatable<T>` |
| `lock` + `await` | does not compile / blocks | `SemaphoreSlim.WaitAsync` |
| `Task.Run` for I/O on a server | wastes pool threads | native async I/O |
| Disposing a context early | `ObjectDisposedException` | `using` scope covers all use |
| `Guid` as clustered key | index fragmentation | sequential key or `NEWSEQUENTIALID` |

| Version | Year | Highlights |
|---|---|---|
| C# 1.0 | 2002 | classes, structs, interfaces, delegates, events |
| C# 2.0 | 2005 | generics, nullable value types, iterators, partial types |
| C# 3.0 | 2007 | LINQ, lambdas, `var`, extension methods, anonymous types |
| C# 4.0 | 2010 | `dynamic`, named/optional arguments, variance |
| C# 5.0 | 2012 | `async`/`await`, caller info attributes |
| C# 6.0 | 2015 | interpolation, `?.`, `nameof`, expression-bodied members |
| C# 7.x | 2017–18 | tuples, pattern matching, local functions, `out var`, `ref` returns |
| C# 8.0 | 2019 | nullable reference types, switch expressions, async streams, ranges, using declarations, default interface members |
| C# 9.0 | 2020 | records, `init`, top-level statements, target-typed `new`, pattern combinators |
| C# 10.0 | 2021 | file-scoped namespaces, global usings, record structs, lambda natural types |
| C# 11.0 | 2022 | raw strings, `required`, list patterns, static abstract members, UTF-8 literals, generic math |
| C# 12.0 | 2023 | primary constructors, collection expressions, alias any type, default lambda parameters, inline arrays |
| C# 13.0 | 2024 | params collections, `System.Threading.Lock`, `\e`, ref struct interfaces, partial properties (.NET 9) |
| C# 14.0 | 2025 | extension members, `field` keyword, null-conditional assignment, file-based apps (.NET 10) |

## 28) Command Appendix

```bash
# SDK and templates
dotnet --info
dotnet --list-sdks
dotnet new list
dotnet new console -n App -f net8.0
dotnet new classlib -n Lib
dotnet new xunit -n Tests
dotnet new webapi -n Api
dotnet new sln -n App
dotnet new globaljson --sdk-version 8.0.100 --roll-forward latestFeature
dotnet new gitignore

# Solution and project wiring
dotnet sln add src/App/App.csproj tests/Tests/Tests.csproj
dotnet add reference ../Lib/Lib.csproj
dotnet remove reference ../Lib/Lib.csproj

# Packages
dotnet add package Serilog
dotnet add package xunit --version 2.9.0
dotnet remove package Serilog
dotnet restore
dotnet restore --locked-mode
dotnet list package
dotnet list package --outdated
dotnet list package --vulnerable --include-transitive
dotnet nuget why App.csproj Serilog
dotnet nuget locals all --clear

# Build, run, test
dotnet build
dotnet build -c Release
dotnet build --no-restore
dotnet build -warnaserror
dotnet run
dotnet run --project src/App
dotnet run -- --verbose
dotnet test
dotnet test --filter "FullyQualifiedName~Calculator"
dotnet test --collect:"XPlat Code Coverage"
dotnet test --blame
dotnet watch run
dotnet watch test

# Format and analyze
dotnet format
dotnet format --verify-no-changes
dotnet format analyzers --severity warn

# Publish and pack
dotnet publish -c Release
dotnet publish -c Release -r linux-x64 --self-contained true
dotnet publish -c Release -p:PublishSingleFile=true -p:PublishTrimmed=true
dotnet publish -c Release -p:PublishAot=true
dotnet pack -c Release -o artifacts
dotnet nuget push artifacts/App.1.0.0.nupkg \
  --source https://api.nuget.org/v3/index.json --api-key "$NUGET_API_KEY"

# Tools
dotnet tool install -g dotnet-ef
dotnet tool install -g dotnet-counters
dotnet tool list -g
dotnet tool update -g dotnet-ef

# Diagnostics
dotnet-counters monitor -p <PID>
dotnet-trace collect -p <PID> --duration 00:00:10
dotnet-dump collect -p <PID>
dotnet-dump analyze core.dmp
dotnet-gcdump collect -p <PID>
dotnet-stack report -p <PID>

# Secrets (development only)
dotnet user-secrets init
dotnet user-secrets set "Key" "value"
dotnet user-secrets list
dotnet user-secrets clear
```

## 29) Official Resources

- C# documentation: https://learn.microsoft.com/dotnet/csharp/
- C# language reference: https://learn.microsoft.com/dotnet/csharp/language-reference/
- C# language specification: https://learn.microsoft.com/dotnet/csharp/language-reference/language-specification/
- What's new in C#: https://learn.microsoft.com/dotnet/csharp/whats-new/
- .NET documentation: https://learn.microsoft.com/dotnet/
- .NET API browser: https://learn.microsoft.com/dotnet/api/
- .NET CLI reference: https://learn.microsoft.com/dotnet/core/tools/
- NuGet documentation: https://learn.microsoft.com/nuget/
- ASP.NET Core documentation: https://learn.microsoft.com/aspnet/core/
- EF Core documentation: https://learn.microsoft.com/ef/core/
- .NET runtime repository: https://github.com/dotnet/runtime
- Roslyn compiler repository: https://github.com/dotnet/roslyn


