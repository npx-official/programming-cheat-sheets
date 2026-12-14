# C# — Cheat Sheet

> .NET 8 (LTS) / C# 12 · `dotnet` CLI · مدعومة مُدارة ومكتوبة ساكناتياً وذات أولوية غير متزامنة.

## 1) نظرة عامة

C# لغة عامة الهدف متعددة النماذج: كائنية التوجه في القلب، مع ميزات وظيفية (LINQ وlambdas ومطابقة الأنماط)، وعموميات، ودعم غير متزامن من الدرجة الأولى. تُترجم إلى IL وتعمل على .NET runtime.

| الجانب | C# / .NET 8 |
|---|---|
| النموذج | OOP + وظيفية + عموميات + أولوية async |
| الكتابة | ساكنة وقوية واسميّة؛ `var` استنتاج وقت الترجمة فقط |
| الذاكرة | managed heap + GC أجيال؛ value types مضمّنة؛ `ref struct` للمكدس فقط |
| التنفيذ | مترجمة إلى IL ثم JIT؛ متاح ReadyToRun وNative AOT |
| وقت التشغيل | .NET 8 LTS ‏(Nov 2023 – Nov 2026)؛ .NET 9 ‏STS؛ .NET 10 LTS ‏(Nov 2025) |
| المنصات | Linux وWindows وmacOS وAndroid/iOS ‏(MAUI) وWASM وUnity |
| الحزم | NuGet |
| الأخطاء | استثناءات؛ لا استثناءات مفحوصة |
| التزامن | `Task`/`async` وخيوط وقنوات وPLINQ و`Parallel` |
| الفراغ | قيم قابلة للفراغ `T?`؛ ومراجع قابلة للفراغ (اختيارية، مفعّلة افتراضياً في القوالب الجديدة) |

- **أهداف التصميم**: الإنتاجية وسلامة الأنواع والأداء (Span وAOT) والتعدد المنصات.
- **الاستخدامات النموذجية**: واجهات ويب ومواقع (ASP.NET Core)، وخدمات وعمال، وسطح مكتب (WPF/WinForms/MAUI)، وألعاب (Unity)، وأدوات CLI، ودوال سحابية، ومكتبات.
- **نموذج الترجمة**: C# ← IL + بيانات وصفية ← JIT لكل دالة وقت التشغيل؛ يستطيع `dotnet publish` الترجمة المسبقة (R2R) أو إنتاج كود أصلي (AOT).
- **منظومة .NET**: مكتبة BCL واحدة (`System.*`) إضافة إلى NuGet؛ وتتشارك ASP.NET Core وEF Core و`Microsoft.Extensions.*` وقت التشغيل نفسه.

## 2) التثبيت وسلسلة الأدوات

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

| الأداة | دورها |
|---|---|
| `dotnet` CLI | إنشاء واستعادة وبناء وتشغيل واختبار ونشر وتغليف |
| MSBuild | محرك البناء الأساسي (`dotnet build` = MSBuild) |
| Roslyn | مترجم C# والمحللات ومولدات المصدر |
| NuGet | مدير الحزم وعميل الخلاصات |
| `dotnet format` | منسّق + إصلاحات المحللات |
| `dotnet-ef` | ترحيلات EF Core وتوليدها (أداة عامة) |
| `dotnet-counters` و`dotnet-trace` و`dotnet-dump` | تشخيصات وقت التشغيل (أدوات عامة) |
| `dotnet watch` | إعادة بناء/إعادة تشغيل عند تغيّر ملف |

ثبّت إصدار SDK لكل مستودع بواسطة `global.json`:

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

أدوات عامة:

```bash
dotnet tool install -g dotnet-ef
dotnet tool install -g dotnet-counters
dotnet tool list -g
dotnet tool update -g dotnet-ef
```

لا يوجد REPL رسمي لـ C# في SDK. استخدم مشروع console مؤقتاً مع `dotnet run`، أو نافذة C# Interactive ‏(`csi`) المرافقة لـ Visual Studio. ‏`dotnet fsi` مخصص لـ F# وليس C#.

## 3) بنية المشروع ونقطة الدخول والتعليقات والكلمات المفتاحية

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
Console.WriteLine("hello"); return 0;                                  // optional process exit code
// classic alternatives (pick one per project)
static int Main(string[] args) => 0; static async Task<int> Main(string[] args) { await Task.Yield(); return 0; }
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

المعرّفات: أحرف وأرقام و`_`؛ يُسمح بـ Unicode؛ و`@` يهرب الكلمة المفتاحية (`@class`). الاتفاق: PascalCase للأنواع والأعضاء، وcamelCase للمحليّات والمعلمات، و`_camelCase` للحقول الخاصة، وبادئة `I` للواجهات، وبادئة `T` لمعلمات الأنواع.

| مجموعة الكلمات | الكلمات |
|---|---|
| الأنواع | `class` `struct` `interface` `enum` `record` `delegate` `object` `string` `bool` `byte` `sbyte` `short` `ushort` `int` `uint` `long` `ulong` `float` `double` `decimal` `char` `void` `dynamic` |
| المعدِّلات | `public` `private` `protected` `internal` `static` `readonly` `const` `sealed` `abstract` `virtual` `override` `partial` `extern` `unsafe` `volatile` `required` `file` |
| عبارات التحكم | `if` `else` `switch` `case` `default` `for` `foreach` `while` `do` `break` `continue` `goto` `return` `throw` `try` `catch` `finally` `lock` `using` `yield` `checked` `unchecked` `fixed` |
| تعبيرات | `new` `this` `base` `is` `as` `typeof` `sizeof` `nameof` `default` `await` `in` `out` `ref` `params` `stackalloc` |
| سياقية | `async` `var` `get` `set` `init` `add` `remove` `value` `where` `when` `with` `record` `required` `global` `nint` `nuint` `notnull` `unmanaged` `scoped` |

## 4) الأنواع والقيم الحرفية

| النوع | الحجم | المجال / ملاحظة |
|---|---|---|
| `sbyte` / `byte` | 8 بت | -128..127 / 0..255 |
| `short` / `ushort` | 16 بت | ±32K / 0..65,535 |
| `int` / `uint` | 32 بت | ±2.1B / 0..4.29B |
| `long` / `ulong` | 64 بت | ±9.2e18 / 0..1.8e19 |
| `nint` / `nuint` | أصلي | عدد صحيح بحجم المؤشر (C# 9) |
| `float` | 32 بت | ~7 أرقام معنوية |
| `double` | 64 بت | ~15–17 رقماً معنوياً |
| `decimal` | 128 بت | 28–29 رقماً، أساس 10، للمال |
| `char` | 16 بت | وحدة كود UTF-16 واحدة |
| `bool` | 1 بايت | `true` / `false` |
| `string` | مرجع | تسلسل UTF-16 غير قابل للتغيير |
| `object` | مرجع | جذر كل الأنواع |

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

القيم الافتراضية: `0` للأنواع الرقمية، و`false` لـ `bool`، و`'\0'` لـ `char`، و`null` للأنواع المرجعية و`Nullable<T>`، وأصفار بالكامل للبنى.

**أنواع القيمة مقابل المرجع**

| | نوع قيمة | نوع مرجع |
|---|---|---|
| أمثلة | `int` و`double` و`bool` و`char` و`struct` و`enum` وtuples و`record struct` | `class` و`interface` و`string` والمصفوفات و`record` والمندوبات |
| التخزين | مضمّن (مكدس/حقل/خانة مصفوفة) | كائن على الكومة والمتغير يحمل مرجعاً |
| الإسناد | ينسخ القيمة | ينسخ المرجع |
| المساواة | حقلاً بحقل افتراضياً | هوية المرجع ما لم يُتجاوز `Equals` |
| الوراثة | البنى لا ترث (واجهات فقط) | صنف أساسي واحد + واجهات |
| الفراغ | فقط `T?` | يُسمح بـ `null` (تعليقات NRT) |

```csharp
enum Status { Active = 1, Paused = 2 } [Flags]
enum Access { None = 0, Read = 1, Write = 2, Execute = 4, All = Read | Write | Execute } var a = Access.Read | Access.Write;
bool canWrite = a.HasFlag(Access.Write);
```

**التحويلات والإلقاءات التصييرية (casts)**

```csharp
int i = 42; long l = i;                    // implicit widening
int back = (int)l;             // explicit narrowing
double dd = 3.9; int t = (int)dd;               // 3 — truncation toward zero
string s1 = 42.ToString(); int p = int.Parse("42");       // throws FormatException
bool ok = int.TryParse("x", out int n);   // false, n == 0
int cv = Convert.ToInt32("42");           // rounds, null -> 0
object obj = "text"; string? str = obj as string;   // null instead of exception
if (obj is string st) { }      // pattern + declaration
checked { int max = int.MaxValue; }       // OverflowException on overflow
```

```csharp
int? maybe = null;             // Nullable<int>
int value = maybe ?? 0;        // coalesce
maybe ??= 1;                   // assign if null
if (maybe.HasValue) Console.WriteLine(maybe.Value);
```

يؤجل `dynamic` فحص الأنواع إلى وقت التشغيل (DLR)؛ تجنّبه خارج التشغيل البيني. يقلل `var` وtarget-typed `new` الضجيج دون تغيير النوع الساكن.

## 5) المتغيرات والثوابت والنطاق وقابلية الفراغ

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

- **`var`**: للمحليّات وتصريحات `for`/`foreach`/`using` فقط؛ والنوع ثابت وقت الترجمة. غير مسموح للحقول والمعلمات وأنواع الإرجاع.
- **`const`**: بدائيات و`string` و`null` وenums؛ تُخبز القيمة في المستدعين — والتغيير يتطلب إعادة ترجمتهم.
- **`static readonly`**: يُهيّأ وقت التشغيل، مرة واحدة لكل نوع؛ آمن للبيانات الثابتة المشتركة.
- **حقل `readonly`**: قابل للإسناد في التصريح أو أي باني فقط، ولا مكان آخر.
- **النطاق**: كتلة ودالة ونوع وفضاء أسماء. لا يمكن إعادة تصريح محلي في النطاق نفسه؛ وقد يحجب محليّ حقلاً (`this.x` يزيل اللبس).
- **العمر**: المحليّات تعيش حتى نهاية الكتلة؛ والمحليّات الملتقطة تُرفع إلى صنف مولّد من المترجم وتعيش ما دام المندوب حياً.
- **محليّات `ref`** تستعير التخزين: `ref int r = ref arr[0]; r = 5;` يكتب في `arr[0]`.

**الأنواع المرجعية القابلة للفراغ (C# 8+، مفعّلة في القوالب)**

```xml
<PropertyGroup>
  <Nullable>enable</Nullable>
  <WarningsAsErrors>nullable</WarningsAsErrors>
</PropertyGroup>
```

```csharp
string? Find(string key) => key == "x" ? "hit" : null; string? v = Find("y");
Console.WriteLine(v?.Length ?? 0);      // null-safe access
if (v is not null) Console.WriteLine(v.Length);   // flow analysis narrows
ArgumentNullException.ThrowIfNull(v);   // .NET 6+
```

`?` على نوع مرجعي تعليق توثيقي وليس فحصاً وقت التشغيل. استخدم `#nullable enable/disable` لكل ملف، أو `<Nullable>annotations</Nullable>` للتحذير في الكود الجديد فقط.

## 6) المشغلات والأسبقية

```csharp
int a = 7, b = 2; a + b; a - b; a * b; a / b;      // 3 — integer division
a % b;                            // 1
a++; --b; a += 3; a -= 1; a *= 2; a /= 2; a %= 3;
a <<= 1; a >>= 1; a &= 0xFF; a |= 0x10; a ^= 0x0F; bool ok = a > 0 && b != 0 || false;   // short-circuit
bool bit = (a & 0b1100) == 0b0100; int shift = 1 << 4;                   // 16
int unsignedShift = -8 >>> 1;         // C# 11, logical right shift
string? maybe = null; string label = maybe ?? "none";
int? len = maybe?.Length; int first = arr[0];
int last = arr[^1];                   // from end (C# 8)
int[] head = arr[0..2];               // range
Type t = typeof(string); int size = sizeof(int);
string who = nameof(Parameter);
```

| الأسبقية (أعلى ← أدنى) | المشغلات |
|---|---|
| الأساسي | `x.y` `f(x)` `a[i]` `x++` `x--` `new` `typeof` `checked` `default` |
| الأحادي | `+x` `-x` `!x` `~x` `++x` `--x` `(T)x` `await` |
| النطاق | `..` |
| الضربي | `*` `/` `%` |
| الجمعي | `+` `-` |
| الإزاحة | `<<` `>>` `>>>` |
| علائقي / نوعي | `<` `>` `<=` `>=` `is` `as` |
| المساواة | `==` `!=` |
| AND المنطقي | `&` |
| XOR المنطقي | `^` |
| OR المنطقي | `\|` |
| AND الشرطي | `&&` |
| OR الشرطي | `\|\|` |
| دمج الفراغ | `??` |
| الشرطي | `?:` |
| الإسناد / لامبدا | `=` `+=` `??=` `=>` |

**المساواة**

- ‏`string ==` تقارن المحتوى ترتيبياً؛ و`string.Equals(a, b, StringComparison.OrdinalIgnoreCase)` لعدم حساسية الحالة.
- يحصل `record` و`record struct` على مساواة بالقيمة و`GetHashCode` و`ToString` و`Deconstruct`.
- تستخدم الفئات مساواة المرجع ما لم تتجاوز `Equals`/`GetHashCode` (وتنفذ `IEquatable<T>`).
- ‏`ReferenceEquals(a, b)` هوية دائماً. و`object.Equals(a, b)` مساواة افتراضية آمنة مع الفراغ.
- ‏`==` على `double`/`float` دقيقة؛ قارن بحد سماحية. و`decimal` دقيق لمال الأساس 10.

## 7) النصوص والتعامل مع النص

```csharp
string s = "Hello, world"; s.Length;                     // 12
s[0];                         // 'H'
s[0..5];                      // "Hello"
s[^6..];                      // "world"
s.ToUpperInvariant(); s.ToLowerInvariant();
s.Trim(); s.TrimStart(); s.TrimEnd(); s.Contains("world", StringComparison.OrdinalIgnoreCase);
s.StartsWith("Hello"); s.EndsWith("!"); s.IndexOf("o"); s.LastIndexOf("o");
s.Replace("world", "night"); s.Split(", ", StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries);
string.Join("-", new[] { "a", "b" });        // "a-b"
s.Substring(7, 5);                           // "world" (prefer ranges)
s.Insert(0, "> "); s.Remove(0, 2); string.IsNullOrEmpty(s);
string.IsNullOrWhiteSpace(s); string.Concat("a", "b"); string.Format("{0}-{1}", 1, 2);
```

**الاستيفاء والتنسيق**

```csharp
decimal price = 19.9m; Console.WriteLine($"{price:C}");              // culture-aware currency
Console.WriteLine($"{price,10:F2}");          // width 10, 2 decimals
Console.WriteLine($"{DateTime.UtcNow:yyyy-MM-dd HH:mm:ss}"); Console.WriteLine($"{42:X4}");                // 002A
Console.WriteLine($"{0.256:P1}");             // 25.6%
```

يجمع `$@""` بين النص الحرفي والاستيفاء. ولا تحتاج النصوص الخام `"""..."""` ‏(C# 11) إلى هروب علامات الاقتباس أو الشرطة المائلة؛ ويستخدم الاستيفاء معها `$"""...{expr}..."""`.

**المقارنة والثقافة**

```csharp
string.Equals(a, b, StringComparison.Ordinal);            // identifiers, keys
string.Equals(a, b, StringComparison.OrdinalIgnoreCase);  // case-insensitive keys
string.Compare(a, b, StringComparison.CurrentCulture);    // display sorting
a.ToUpper(CultureInfo.InvariantCulture);                  // never ToUpper() for logic
```

استخدم `StringComparison.Ordinal` لنصوص البروتوكول ومفاتيح الملفات والمعرّفات. ‏`ToLower()`/`ToUpper()` دون ثقافة هما خطأ التركي I.

**البنّاء والتوزيع**

```csharp
var sb = new StringBuilder(); sb.Append("total: ").Append(total).AppendLine();
sb.AppendJoin(", ", items); string result = sb.ToString();
string joined = string.Join(",", items); ReadOnlySpan<char> span = "2026-12-14".AsSpan(0, 4);   // no allocation
```

**التعبيرات النمطية Regex**

```csharp
using System.Text.RegularExpressions; bool isEmail = Regex.IsMatch(input, @"^[^@\s]+@[^@\s]+\.[^@\s]+$");
Match m = Regex.Match(input, @"(?<year>\d{4})-(?<month>\d{2})"); if (m.Success) Console.WriteLine(m.Groups["year"].Value);
// source-generated, compiled at build time (.NET 7+)
public static partial class Patterns { [GeneratedRegex(@"\d+", RegexOptions.NonBacktracking)]
    public static partial Regex Digits(); }
```

مرّر دائماً مهلة زمنية للأنماط غير الموثوقة (`Regex.IsMatch(input, pattern, RegexOptions.None, TimeSpan.FromSeconds(1))`) أو استخدم `RegexOptions.NonBacktracking` لتجنب التراجع الكارثي.

**الترميز**

نصوص .NET من نوع UTF-16؛ و`char` وحدة كود واحدة، لذا تحتاج الـemoji أزواجاً بديلة (`Rune` يعالج القيم العددية). ‏`Encoding.UTF8.GetBytes(s)` / `Encoding.UTF8.GetString(bytes)` للتحويل؛ و`"abc"u8` ‏(C# 11) يعطي حرفياً `ReadOnlySpan<byte>` بصيغة UTF-8.

## 8) المجموعات وبنى البيانات

```csharp
int[] arr = new int[3];               // 0,0,0
int[] nums = [3, 1, 2];               // collection expression (C# 12)
int[,] grid = new int[2, 3];          // rectangular
int[][] jagged = [[1, 2], [3]];       // array of arrays
Array.Sort(nums); Array.Reverse(nums);
int idx = Array.IndexOf(nums, 3); Array.Resize(ref nums, 5);            // allocates a new array
var list = new List<int> { 3, 1, 2 }; list.Add(4);
list.AddRange([5, 6]); list.Insert(0, 0);
list.Remove(1);                       // first match, bool result
list.RemoveAt(0); list.RemoveAll(x => x > 4);
list.Contains(3); list.IndexOf(2);
list.Sort(); list.Sort((x, y) => y.CompareTo(x));  // descending
list.Capacity; list.Count; int[] snapshot = list.ToArray();
```

```csharp
var map = new Dictionary<string, int> { ["a"] = 1 }; map["b"] = 2;                         // add or overwrite
if (map.TryGetValue("a", out int val)) Console.WriteLine(val); map.TryAdd("c", 3);
map.ContainsKey("a"); map.GetValueOrDefault("z", -1);
map.Remove("b"); foreach (var (key, value) in map) Console.WriteLine($"{key}={value}");
var set = new HashSet<int> { 1, 2, 3 }; set.Add(4);                           // false if already present
set.Contains(2); set.UnionWith([5, 6]);
set.IntersectWith([2, 3, 9]); set.ExceptWith([1]);
var q = new Queue<int>(); q.Enqueue(1); q.Dequeue(); q.Peek(); q.Count;
var st = new Stack<int>(); st.Push(1); st.Pop(); st.Peek();
```

| المجموعة | الترتيب | البحث | الإدخال/الإزالة | متى تستخدم |
|---|---|---|---|---|
| `T[]` | فهرس | O(1) | حجم ثابت | مسارات ساخنة وتشغيل بيني وspans |
| `List<T>` | فهرس | O(1) فهرس، O(n) بحث | O(1) متوسط إضافة، O(n) إدخال | التسلسل الافتراضي |
| `Dictionary<K,V>` | تجزئة | O(1) متوسط | O(1) متوسط | مفتاح ← قيمة |
| `HashSet<T>` | تجزئة | O(1) متوسط | O(1) متوسط | التفرد وعمليات المجموعات |
| `SortedDictionary<K,V>` | مرتب | O(log n) | O(log n) | خريطة مرتبة |
| `SortedSet<T>` | مرتب | O(log n) | O(log n) | مجموعة فريدة مرتبة |
| `Queue<T>` / `Stack<T>` | FIFO / LIFO | O(1) أطراف | O(1) | مخازن مؤقتة وDFS |
| `LinkedList<T>` | ترتيب العقد | O(n) | O(1) عند العقدة | تعديلات وسط متكررة |
| `ConcurrentDictionary<K,V>` | تجزئة | قراءة بلا قفل | أقفال لكل دلو | خريطة متعددة الخيوط |
| `ImmutableArray<T>` | فهرس | O(1) | نسخ عند التغيير | لقطات مشتركة |

تستخدم `SortedList<K,V>` ذاكرة أقل من `SortedDictionary` لكن إدخالها O(n). وتعرض `ReadOnlyCollection<T>`/`IReadOnlyList<T>` عرضاً للقراءة فقط (وقد تتغير القائمة الأساسية). وتوفر `System.Collections.Immutable` مجموعات مستمرة.

**IEnumerable مقابل IQueryable**

| | `IEnumerable<T>` | `IQueryable<T>` |
|---|---|---|
| التنفيذ | في الذاكرة (LINQ to Objects) | يترجمه موفر (EF Core ← SQL) |
| المندوبات | `Func<T,bool>` | `Expression<Func<T,bool>>` |
| التأجيل | نعم | نعم حتى التعداد |
| الاستخدام | بيانات محلية | استعلامات قواعد بيانات/بعيدة |

```csharp
IEnumerable<int> q = list.Where(x => x > 1);   // not executed yet
list.Add(10);                                  // q now sees 10
var materialized = q.ToList();                 // executes here
IEnumerable<Order> orders = db.Orders .Where(o => o.Total > 100)
    .OrderByDescending(o => o.CreatedAt) .Take(20);                                 // still a query
```

**مشغلات LINQ**

```csharp
using System.Linq; var nums2 = new[] { 1, 2, 3, 4, 5, 6 };
var evens = nums2.Where(x => x % 2 == 0); var squares = nums2.Select(x => x * x);
var pairs = nums2.SelectMany(x => new[] { x, -x }); var byParity = nums2.GroupBy(x => x % 2);
var lookup = nums2.ToLookup(x => x % 2); var total = nums2.Sum();
var product = nums2.Aggregate((a, b) => a * b); var seed = nums2.Aggregate(100, (acc, x) => acc + x);
var ordered = nums2.OrderBy(x => x % 3).ThenByDescending(x => x); var anyBig = nums2.Any(x => x > 5);
var allPositive = nums2.All(x => x > 0); var firstEven = nums2.First(x => x % 2 == 0);
var maybeFirst = nums2.FirstOrDefault(x => x > 100);   // 0
var only = nums2.Single(x => x == 3);                  // throws if 0 or >1
var dict = nums2.ToDictionary(x => x, x => x * x); var distinct = nums2.Distinct();
var chunks = nums2.Chunk(2);                           // .NET 6+
var minBy = nums2.MinBy(x => Math.Abs(x - 4));         // .NET 6+
var zipped = nums2.Zip(new[] { "a", "b" }); var join = orders.Join(customers,
    o => o.CustomerId, c => c.Id, (o, c) => new { c.Name, o.Total });
```

يُعدّد `Count()`؛ استخدم `Count`/`Length` عندما يوفّرهما النوع. و`Any()` أرخص من `Count() > 0`.

**التنفيذ المؤجل والمكرّرات**

```csharp
static IEnumerable<int> Naturals(int start = 0) { int i = start;
    while (true) yield return i++; }
var firstFive = Naturals().Take(5).ToList();   // lazy, infinite is fine
```

يعيد كل تعداد تشغيل الاستعلام (وإعادة الاستعلام في قاعدة البيانات). اجعل المادة مرة واحدة بـ `ToList()`/`ToArray()` عند إعادة الاستخدام.

**PLINQ**

```csharp
var parallel = nums2.AsParallel() .Where(x => x % 2 == 0)
    .Select(x => x * x) .ToList();
```

للعمل المتصل بحساب المعالج على بيانات كبيرة في الذاكرة فقط. لا يُحفظ الترتيب ما لم يُستخدم `.AsOrdered()`؛ وتحتاج الحالة المُتغيّرة المشتركة إلى مزامنة؛ وغالباً ما تتجاوز الكلفة المكسب للمدخلات الصغيرة.

**الامتدادات Spans**

‏`Span<T>`/`ReadOnlySpan<T>` عروض للمكدس فقط على مصفوفات أو نصوص أو ذاكرة غير مُدارة — تقطيع بلا نسخ وبلا توزيع. لا يمكن استخدامها حقولاً (إلا في `ref struct`) ولا عبر `await`.

## 9) التحكم في التدفق ومطابقة الأنماط

```csharp
if (x > 0) { } else if (x == 0) { } else { } for (int i = 0; i < 5; i++) { }
foreach (var item in list) { } while (condition) { }
do { } while (condition); foreach (var (key, value) in map) { }
foreach (ref int cell in span) { cell++; }   // ref foreach over Span
```

```csharp
switch (value) { case 1:
        break; case int n when n > 10:
        Console.WriteLine($"big {n}"); break;
    case string { Length: 0 }: Console.WriteLine("empty");
        break; default:
        break; }
```

```csharp
string Describe(object o) => o switch { null => "null",
    int n when n < 0 => "negative", int n => $"int {n}",
    string s => $"string of {s.Length}", int[] { Length: 0 } => "empty array",
    int[] [var first, .., var last] => $"{first}..{last}",   // list pattern (C# 11)
    Point(var x, var y) => $"({x},{y})",                    // positional pattern
    _ => "other", };
if (input is { Length: > 0 } and not " " and var text) { }
```

| النمط | مثال | المعنى |
|---|---|---|
| ثابت | `case 42:` | مساواة |
| نوع | `case string s:` | اختبار نوع + تصريح |
| علائقي | `case > 0:` | مقارنة |
| منطقي | `case > 0 and < 10:` | `and` و`or` و`not` |
| خاصية | `case { Count: 0 }:` | مطابقة الأعضاء |
| موضعي | `case Point(var x, var y):` | يستدعي `Deconstruct` |
| قائمة | `case [1, .. var rest]:` | شكل التسلسل (C# 11) |
| `var` | `case var x:` | يطابق دائماً ويصرّح |
| تجاهل | `case _:` | يطابق دائماً |

يخرج `break` من أقرب حلقة/مبدّل؛ ويتخطى `continue` إلى التكرار التالي؛ ويقفز `goto` إلى وسمة (`goto case 2;` داخل switch). وينهي `yield break` المكرّر.

يتحكم `checked`/`unchecked` في فحص الفيض للحساب الصحيح:

```csharp
int overflow = unchecked(int.MaxValue + 1);   // wraps
try { checked { int bad = int.MaxValue + 1; } } catch (OverflowException) { }
```

## 10) الدوال والمندوبات والأحداث

```csharp
static int Add(int a, int b = 0) => a + b; static int Sum(params int[] xs) => xs.Sum();
static void Log(string message, string level = "info") { } Add(1, 2);
Add(b: 2, a: 1);                 // named arguments, any order
Sum(1, 2, 3); Log("disk full", level: "warn");
static (string Name, int Age) Get() => ("night", 30); var (name, age) = Get();
// local function — can capture, can be static
static int Fib(int n) => n < 2 ? n : Fib(n - 1) + Fib(n - 2); // ref/out/in parameters
static void Increment(ref int x) => x++; static bool TryHalf(int x, out int half) { half = x / 2; return x % 2 == 0; }
static double Half(in double x) => x / 2;
```

تختلف التحميلات الزائدة بمعلمات الأنواع/العدد لا بنوع الإرجاع. يجب أن يكون `params` أخيراً. وتلحق المعلمات الاختيارية المطلوبة. ويمرّر `in` بمرجع للقراءة فقط (جيد للبنى الكبيرة).

**المندوبات Delegates**

```csharp
delegate int BinOp(int a, int b); BinOp add = (a, b) => a + b;
BinOp combined = add; combined += (a, b) => a * b;     // multicast: both run
int r = combined(2, 3);          // 6 — only the last result is returned
combined -= add; Func<int, int> square = x => x * x;
Action<string> log = Console.WriteLine; Predicate<int> isEven = n => n % 2 == 0;
Comparison<int> cmp = (a, b) => a.CompareTo(b); Func<int, int, int> multiply = static (a, b) => a * b;   // no capture
```

يُرجع `Func<...>` قيمة، ويُرجع `Action<...>` ‏`void`، و`Predicate<T>` هو `Func<T,bool>`. وتعمل المندوبات المتعددة بترتيب الاشتراك؛ واستثناء من واحد يوقف السلسلة.

**الأحداث Events**

```csharp
public class Button { public event EventHandler? Clicked;          // only this class can raise
    protected virtual void OnClicked() => Clicked?.Invoke(this, EventArgs.Empty); }
public sealed class ProgressEventArgs(double percent) : EventArgs { public double Percent { get; } = percent;
} var button = new Button();
button.Clicked += (_, _) => Console.WriteLine("clicked"); button.Clicked -= Handler;                        // unsubscribe
static void Handler(object? sender, EventArgs e) { }
```

استخدم `event EventHandler<TEventArgs>`؛ وارفع بـ `?.Invoke`. الحدث حقل مندوب إضافة إلى ملحقات `add`/`remove` — الخارج لا يستطيع إلا الاشتراك. نفّذ `add`/`remove` يدوياً للتخزين المخصص.

**اللامبدا والدوال المجهولة والإغلاقات**

```csharp
Func<int, int> twice = delegate (int x) { return x * 2; };   // anonymous method
Func<int, int> inc = x => x + 1; Func<int, int, int> addd = (a, b) => a + b;
Func<int, int> withDefault = (x = 1) => x;                   // C# 12
static Func<int> Counter() { int n = 0;
    return () => ++n;        // captured variable lives on the heap
} var next = Counter();
next(); next();              // 1, 2 — state persists per closure
```

**أشجار التعبير Expression trees**

```csharp
using System.Linq.Expressions; Expression<Func<int, bool>> expr = x => x > 10;
Func<int, bool> compiled = expr.Compile(); bool hit = compiled(42);
```

تمثل أشجار التعبير الكود كبيانات؛ وتترجمها موفرات `IQueryable` ‏(EF Core) إلى SQL. ولا يمكن تحويل اللامبدا ذات جسم العبارة إلى أشجار تعبير.

## 11) فضاءات الأسماء والوحدات والرؤية

```csharp
// File-scoped namespace (C# 10) — one per file, no braces
namespace MyApp.Core; using System.Text;
using static System.Math;                                  // Sqrt(...) unqualified
using Dict = System.Collections.Generic.Dictionary<string, int>;   // alias
public sealed class Calc { public double Hypotenuse(double a, double b) => Sqrt(a * a + b * b);
}
```

```csharp
// GlobalUsings.cs — applies to the whole project
global using System.Linq; global using System.Collections.Generic;
global using static System.Console;
```

يضيف `<ImplicitUsings>enable</ImplicitUsings>` ‏(افتراضي SDK في المشاريع الجديدة) تلقائياً `System` و`System.Collections.Generic` و`System.IO` و`System.Linq` و`System.Net.Http` و`System.Threading` و`System.Threading.Tasks` لمشاريع console/library.

| المعدِّل | مرئي لـ |
|---|---|
| `public` | الجميع |
| `internal` | التجميعة نفسها (افتراضي للأنواع العليا) |
| `protected` | الفئات المشتقة |
| `private` | النوع الحاوي (افتراضي للأعضاء) |
| `protected internal` | التجميعة نفسها **أو** مشتقة |
| `private protected` | التجميعة نفسها **و** مشتقة |
| `file` ‏(C# 11) | الملف الحالي فقط |

فضاء الأسماء نطاق تسمية لا وحدة نشر؛ والتجميعات (`.dll`) وحدة النشر، ويكشف `InternalsVisibleTo` الداخليّات لتجميعة صديقة:

```xml
<ItemGroup>
  <InternalsVisibleTo Include="MyApp.Tests" />
</ItemGroup>
```

تخطيط المشروع: مشروع واحد لكل وحدة نشر أو طبقة؛ و`Directory.Build.props` للخصائص المشتركة؛ و`Directory.Packages.props` لإصدارات الحزم المركزية؛ واختبارات في شجرة `tests/` شقيقة مرجعية لمشاريع `src/`.

## 12) البرمجة كائنية التوجه: الفئات والبنى والسجلات والواجهات

```csharp
public abstract class Shape { protected Shape(string name) => Name = name;
    public string Name { get; } public abstract double Area { get; }
    public virtual string Describe() => $"{Name}: {Area:F2}"; }
public sealed class Circle : Shape { public Circle(double radius) : base("circle") => Radius = radius;
    public double Radius { get; } public override double Area => Math.PI * Radius * Radius;
    public override string Describe() => base.Describe() + " (round)"; }
Shape s = new Circle(2); Console.WriteLine(s.Describe());          // polymorphic dispatch
```

| | `class` | `struct` | `record` | `record struct` |
|---|---|---|---|---|
| النوع | مرجع | قيمة | مرجع | قيمة |
| المساواة | مرجع افتراضياً | حقلاً بحقل | قيمة | قيمة |
| الوراثة | قاعدة واحدة | واجهات فقط | قاعدة واحدة | لا شيء |
| `with` | لا (ما لم مخصص) | لا | نعم | نعم |
| التعديل | أي | أي | init فقط افتراضياً | أي |
| الاستخدام النموذجي | سلوك وهوية | بيانات صغيرة وأداء | DTOs ورسائل | DTOs صغيرة |

**البنّاءات وإنشاء الكائنات**

```csharp
public class Account { public Account(string owner) : this(owner, 0m) { }   // chaining
    public Account(string owner, decimal balance) { Owner = owner;
        Balance = balance; }
    public string Owner { get; } public decimal Balance { get; private set; }
    static Account() { /* static ctor: once per type, before first use */ } }
var a = new Account("night") { Balance = 10m };   // object initializer
```

تُستخدم **البنّاءات الأساسية Primary constructors (C# 12)** على الفئات والبنى؛ وتُلتقط المعلمات ولا تتحول إلى خصائص:

```csharp
public class Logger(string prefix) { public void Log(string message) => Console.WriteLine($"{prefix}: {message}");
} public readonly struct Vector(double x, double y) {
    public double Length => Math.Sqrt(x * x + y * y); }
```

**الخصائص Properties**

```csharp
public class Temperature { private double _celsius;
    public double Celsius { get => _celsius;
        set => _celsius = value; }
    public double Fahrenheit => Celsius * 9 / 5 + 32;   // expression-bodied
    public bool IsFreezing { get; private set; } = false; public string Unit { get; init; } = "C";            // settable in initializer
    public string? Note { get; set; } public string this[int index] => $"{index}:{Celsius}";   // indexer
}
```

| | حقل | خاصية |
|---|---|---|
| الصياغة | `private int _x;` | `public int X { get; set; }` |
| الملحقات | لا شيء | get/set/init وتحقق وتحميل كسول |
| الواجهة | لا يمكن | يمكن |
| التوافق الثنائي | هش | قابل للإصدار |
| ربط البيانات | لا | نعم |

الحقول تفاصيل تنفيذ خاصة؛ والخصائص العقد العام. ويسمح `init` بالإعداد أثناء البناء/التهيئة فقط. ويجبر `required` ‏(C# 11) المستدعين على إعداد عضو:

```csharp
public class Config { public required string Host { get; init; }
    public int Port { get; init; } = 8080; }
var cfg = new Config { Host = "localhost" };
```

**الوراثة وتعدد الأشكال**

```csharp
public class Base { public virtual void Run() => Console.WriteLine("base");
    public void Fixed() { } }
public class Derived : Base { public override void Run() => Console.WriteLine("derived");   // runtime dispatch
    public new void Fixed() { }                                   // hides, no dispatch
} public sealed class Final : Derived {
    public sealed override void Run() => Console.WriteLine("final"); }
```

- `virtual` — قابل للتجاوز؛ `override` — يستبدل؛ `sealed override` — يوقف مزيداً من التجاوز.
- عضو/صنف `abstract` — بلا تنفيذ ويجب تجاوزه (أو يبقى الصنف تجريدياً).
- يخفي `new` عضواً أساسياً (تحذير CS0108 إن حُذف)؛ ولا يشارك في تعدد الأشكال.
- قاعدة واحدة فقط؛ استخدم واجهات لعقود إضافية.
- يستدعي `base.Member` تنفيذ القاعدة.

**الواجهات Interfaces**

```csharp
public interface IRepo<T> { T? Get(int id);
    void Save(T item); string Describe() => "repo";                 // default implementation (C# 8)
    static abstract IRepo<T> Create();           // C# 11
} public sealed class MemoryRepo : IRepo<string> {
    public string? Get(int id) => null; public void Save(string item) { }
    public static IRepo<string> Create() => new MemoryRepo(); }
```

لا يمكن الوصول إلى التنفيذ الصريح إلا عبر الواجهة:

```csharp
public interface IDescribable { string Describe(); } public sealed class Named : IDescribable, IFormattable {
    string IDescribable.Describe() => "named";                 // explicit
    public string ToString(string? format, IFormatProvider? provider) => "named"; }
IDescribable d = new Named(); d.Describe();                                                   // "named"
```

**الثابتة وطرق الامتداد والجزئية والمتداخلة**

```csharp
public static class StringExtensions { public static bool IsBlank(this string value) => string.IsNullOrWhiteSpace(value);
} "  ".IsBlank();                        // extension method call
public partial class Order { public int Id { get; set; } } public partial class Order { public decimal Total { get; set; } }   // same type
public class Outer { private int _secret = 42;
    public class Inner { public int Peek(Outer o) => o._secret;    // nested sees outer privates
    } }
```

يجب أن تعيش طرق الامتداد في صنف ثابت غير متداخل وغير عمومي؛ ولا تستطيع الوصول للأعضاء الخاصة. وتُدمج الأنواع الجزئية وقت الترجمة (تعتمد مولدات المصدر على ذلك). الدوال الجزئية: `partial void OnSaved();` — التنفيذ اختياري.

**السجلات Records**

```csharp
public record Person(string Name, int Age); var a = new Person("night", 30);
var b = a with { Age = 31 };                 // non-destructive copy
Console.WriteLine(a == new Person("night", 30));   // True — value equality
Console.WriteLine(a);                              // Person { Name = night, Age = 30 }
var (name, age) = a;                               // Deconstruct
public record Employee(string Name, int Age, string Role) : Person(Name, Age); public readonly record struct Point(double X, double Y);
```

تولّد السجلات `Equals` و`GetHashCode` و`ToString` و`Deconstruct` و`with` و`IEquatable<T>`. والخصائص الموضعية init فقط. استخدم `record` للرسائل/DTOs و`record struct` للكائنات القيمية الصغيرة.

**تجاوز المشغلات والمساواة**

```csharp
public readonly struct Money(decimal amount) : IEquatable<Money> { public decimal Amount { get; } = amount;
    public static Money operator +(Money a, Money b) => new(a.Amount + b.Amount); public static Money operator *(Money a, decimal k) => new(a.Amount * k);
    public static bool operator ==(Money a, Money b) => a.Amount == b.Amount; public static bool operator !=(Money a, Money b) => !(a == b);
    public static implicit operator decimal(Money m) => m.Amount; public bool Equals(Money other) => Amount == other.Amount;
    public override bool Equals(object? obj) => obj is Money m && Equals(m); public override int GetHashCode() => Amount.GetHashCode();
    public override string ToString() => Amount.ToString("0.00"); }
```

تجاوز `==` و`!=` كزوج، وتجاوز `Equals`/`GetHashCode`، ونفّذ `IEquatable<T>` لتجنب الـboxing. ويجب أن تكون مشغلات التحويل (`implicit`/`explicit`) غير مفاجئة؛ وفضّل طرقاً مسماة خلاف ذلك.

## 13) العموميات Generics

```csharp
public class Box<T> where T : notnull { public T Value { get; }
    public Box(T value) => Value = value; }
static T Max<T>(T a, T b) where T : IComparable<T> => a.CompareTo(b) >= 0 ? a : b;
static T Create<T>() where T : new() => new T(); static void Use<T>(T item) where T : class, IDisposable => item.Dispose();
static TResult Map<T, TResult>(T value, Func<T, TResult> f) => f(value);
```

| القيد | المعنى |
|---|---|
| `where T : struct` | نوع قيمة غير قابل للفراغ |
| `where T : class` | نوع مرجعي |
| `where T : class?` | مرجع قابل للفراغ (C# 8) |
| `where T : notnull` | غير قابل للفراغ (C# 8) |
| `where T : unmanaged` | قيمة غير مُدارة (C# 7.3) |
| `where T : new()` | باني بلا معلمات عام؛ يجب أن يكون أخيراً |
| `where T : Base` | ذلك الصنف أو فرع منه |
| `where T : IComparable<T>` | ينفذ الواجهة |
| `where T : U` | مشتق من معلمة نوع أخرى |
| `where T : default` | تمييز تجاوز/عمومي (C# 9) |
| `where T : allows ref struct` | قيد مضاد (C# 13) |

تنطبق **التباينية Variance** على الواجهات العمومية والمندوبات على الأنواع المرجعية:

```csharp
IEnumerable<object> objects = new List<string>();          // out T — covariant
IComparer<object> objectComparer = Comparer<object>.Default; IComparer<string> stringComparer = objectComparer;         // in T — contravariant
// declared as: interface IEnumerable<out T> / interface IComparer<in T>
```

‏`List<string>` **ليس** قابلاً للإسناد إلى `List<object>` — الفئات ثابتة التباين (invariant).

**استنتاج النوع** يعمل من الحجج، لذا نادراً ما تحتاج وسائط نوع صريحة:

```csharp
var box = new Box<int>(42); var biggest = Max(3, 7);              // T inferred as int
var made = Create<List<int>>();       // explicit when no argument carries T
Type t = typeof(Box<>);               // open generic
```

يوحّد الرياضيات العمومية Generic math ‏(.NET 7+) الخوارزميات الرقمية:

```csharp
static T Sum<T>(IEnumerable<T> values) where T : INumber<T> { T total = T.Zero;
    foreach (var v in values) total += v; return total;
}
```

## 14) معالجة الأخطاء والتخلص من الموارد

```csharp
try { int n = int.Parse(input);
} catch (FormatException e) when (input.Length > 0) {   // exception filter
    Console.Error.WriteLine($"bad number: {e.Message}"); } catch (OverflowException e) {
    throw new ArgumentOutOfRangeException(nameof(input), e);   // inner exception
} finally { // runs on success, failure, and return
}
```

```csharp
try { Risky();
} catch (Exception e) { Log(e);
    throw;                 // rethrow, preserves stack trace
    // throw e;            // WRONG: resets the stack trace
}
```

تعمل مرشحات `when` قبل التفكيك وتستطيع فحص الحالة؛ والمرشح الذي يُرجع false يواصل البحث عن معالج. التقط الاستثناء الأكثر تحديداً أولاً. ويعمل `finally` دائماً إلا على `Environment.FailFast`/فيض المكدس.

**استثناءات مخصصة**

```csharp
public sealed class PaymentFailedException : Exception { public PaymentFailedException() { }
    public PaymentFailedException(string message) : base(message) { } public PaymentFailedException(string message, Exception inner) : base(message, inner) { }
}
```

اختم بـ `Exception` واجعله `sealed` ما لم يُصمّم للوراثة، وقدّم البنّاءات الثلاثة القياسية، ولا تستخدم `[Serializable]` (مهجورة للاستثناءات في .NET 8).

**الحفاظ على أثر المكدس عبر حد**

```csharp
using System.Runtime.ExceptionServices; try { Risky(); }
catch (Exception ex) { ExceptionDispatchInfo.Capture(ex).Throw();   // rethrows with original trace
}
```

**الاستثناءات المجمّعة Aggregate** من `Task.Wait` و`Task.WaitAll` و`Parallel`:

```csharp
try { Task.WaitAll(t1, t2);
} catch (AggregateException ae) { foreach (var inner in ae.Flatten().InnerExceptions) Log(inner);
}
```

يفكّ `await` ويُرجع الاستثناء الداخلي الأول مباشرة؛ ويكشف `Task.WhenAll` الكل عبر خاصية `Exception`.

**using / IDisposable / IAsyncDisposable**

```csharp
using var reader = new StreamReader("data.txt");   // disposed at end of scope
string first = reader.ReadLine()!; using (var conn = new SqlConnection(cs)) {         // classic block form
    conn.Open(); }
await using var session = await OpenSessionAsync(); // IAsyncDisposable
```

```csharp
public sealed class Connection : IAsyncDisposable { public ValueTask DisposeAsync() {
        // release asynchronously
        return ValueTask.CompletedTask; }
}
```

**نمط التخلص مع المُنهي Finalizer**

```csharp
public sealed class NativeBuffer : IDisposable { private IntPtr _ptr = Marshal.AllocHGlobal(1024);
    private bool _disposed; ~NativeBuffer() => Dispose(false);              // finalizer: last resort
    public void Dispose() { Dispose(true);
        GC.SuppressFinalize(this);                  // skip the finalizer
    } private void Dispose(bool disposing) {
        if (_disposed) return; if (disposing) { /* managed resources */ }
        Marshal.FreeHGlobal(_ptr); _ptr = IntPtr.Zero;
        _disposed = true; }
}
```

تحتاج فقط الأنواع المالكة لمقابض غير مُدارة إلى مُنهٍ؛ فضّل `SafeHandle`. ويؤخر المُنهي الجمع (يحتاج مرور GC ثانياً).

**حرّاس الحجج (.NET 6/8)**

```csharp
ArgumentNullException.ThrowIfNull(input); ArgumentException.ThrowIfNullOrWhiteSpace(name);
ArgumentOutOfRangeException.ThrowIfNegative(count); ArgumentOutOfRangeException.ThrowIfZero(count);
```

**معالجات عالمية**

```csharp
AppDomain.CurrentDomain.UnhandledException += (_, e) => Log((Exception)e.ExceptionObject); TaskScheduler.UnobservedTaskException += (_, e) => { Log(e.Exception); e.SetObserved(); };
```

يستخدم ASP.NET Core وسيط وسيط (`UseExceptionHandler`) بدلاً من ذلك. نوع `Result<T>` ليس في BCL؛ توفره مكتبات مثل `ErrorOr`/`OneOf`، أو عرّف بنية صغيرة للقراءة فقط.

## 15) الذاكرة: المكدس والكومة وSpan

| | المكدس Stack | الكومة Heap |
|---|---|---|
| يحتوي | محليّات قيمية ومراجع وعناوين إرجاع | كائنات (مثيلات فئات ومصفوفات وقيم مُغلَّفة وإغلاقات) |
| العمر | نطاق الدالة | حتى يثبت GC عدم الوصول |
| الكلفة | bump مؤشر بلا GC | توزيع + تتبع GC |
| الحجم | ~1 MB لكل خيط (افتراضي) | محدود بذاكرة العملية |
| التجزئة | لا شيء | ممكنة ويعالجها ضغط GC |

```csharp
int x = 42;                 // value on the stack
object boxed = x;           // boxing: heap object + copy
int unboxed = (int)boxed;   // unboxing: copy back
```

**جامع القمامة Garbage collector**

| الجيل | المحتوى | الجمع |
|---|---|---|
| Gen 0 | كائنات قصيرة العمر | متكرر وسريع |
| Gen 1 | الناجون من Gen 0 | متوسط |
| Gen 2 | كائنات طويلة العمر | مكلف وغالباً GC كامل |
| LOH | كائنات ≥ 85,000 بايت | تُجمع مع Gen 2 ولا تُضغط افتراضياً |
| POH | كائنات مثبتة pinned | تتجنب تجزئة التثبيت |

- ‏Workstation GC (عميل) مقابل Server GC ‏(`<ServerGarbageCollection>true</ServerGarbageCollection>` للإنتاجية).
- ‏`GC.GetTotalMemory(false)` و`GC.CollectionCount(0)` و`GCSettings.IsServerGC` للملاحظة.
- ‏`GC.Collect()` خاطئ تقريباً دائماً في كود التطبيق؛ دع GC يقرر.
- يحرر `IDisposable` الموارد؛ ولا يحرر الذاكرة المُدارة.

**Span وMemory**

```csharp
Span<int> stack = stackalloc int[3] { 1, 2, 3 }; ReadOnlySpan<char> year = "2026-12-14".AsSpan(0, 4);
int[] array = [1, 2, 3]; Span<int> slice = array.AsSpan(1);
slice[0] = 20;                       // array[1] is now 20
Memory<byte> memory = new byte[1024];   // heap-backed, can cross await
```

‏`Span<T>` هو `ref struct`: للمكدس فقط، لا يمكن تغليفه أو تخزينه حقلاً في صنف أو استخدامه عبر `await`. و`Memory<T>` نظيره الآمن للكومة. والتقطيع O(1) وبلا توزيع.

**ArrayPool**

```csharp
var pool = ArrayPool<byte>.Shared; byte[] buffer = pool.Rent(4096);      // may be larger than requested
try { int n = await stream.ReadAsync(buffer);
} finally { pool.Return(buffer);              // optionally clearArray: true
}
```

**ref / out / in**

```csharp
static void Increment(ref int value) => value++; static bool TryParse(string text, out int value) => int.TryParse(text, out value);
static double Half(in double value) => value / 2;      // readonly reference
static ref int First(int[] a) => ref a[0];             // ref return
ref int slot = ref array[0]; slot = 99;
```

يجب إسناد `out` قبل الإرجاع؛ ويجب تهيئة `ref`؛ ويتجنب `in` نسخ البنى الكبيرة لكنه يمنع التعديل.

**Unsafe وfixed**

```csharp
unsafe { int value = 42;
    int* p = &value; Console.WriteLine(*p);
} unsafe void Fill(int[] data) {
    fixed (int* p = data) {                 // pins the array during the block
        for (int i = 0; i < data.Length; i++) p[i] = i; }
}
```

يتطلب `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>`. يثبت `GCHandle.Alloc(obj, GCHandleType.Pinned)` يدوياً؛ ويلاحظ `WeakReference<T>` دون إبقاء حيّاً. فضّل `Span<T>` و`Marshal` و`SafeHandle` على المؤشرات الخام.

## 16) الإدخال والإخراج والملفات والتسلسل

```csharp
Console.WriteLine("out"); Console.Error.WriteLine("err");
string? line = Console.ReadLine(); int code = Environment.ExitCode;
```

```csharp
using System.IO; string text = File.ReadAllText("data.txt");
string[] lines = File.ReadAllLines("data.txt"); foreach (string l in File.ReadLines("data.txt")) { }    // lazy, low memory
File.WriteAllText("out.txt", "hello\n"); File.AppendAllText("log.txt", "line\n");
File.Exists("data.txt"); File.Copy("a.txt", "b.txt", overwrite: true);
File.Move("a.txt", "b.txt", overwrite: true); File.Delete("b.txt");
var info = new FileInfo("data.txt"); info.Length; info.LastWriteTimeUtc; info.Extension;
Directory.CreateDirectory("out/nested"); Directory.Exists("out");
foreach (string f in Directory.EnumerateFiles("out", "*.txt", SearchOption.AllDirectories)) { } Directory.Delete("out", recursive: true);
string full = Path.Combine("out", "data.txt"); Path.GetFileName(full); Path.GetFileNameWithoutExtension(full);
Path.GetExtension(full); Path.GetDirectoryName(full); Path.GetFullPath("relative.txt");
Path.GetTempPath(); Path.GetTempFileName(); Path.GetRelativePath("/a", "/a/b/c.txt");
```

**التيارات Streams**

```csharp
using var fs = new FileStream("data.bin", FileMode.OpenOrCreate, FileAccess.ReadWrite, FileShare.None, bufferSize: 4096, useAsync: true);
await fs.WriteAsync(bytes); fs.Position = 0;
int read = await fs.ReadAsync(buffer); using var reader = new StreamReader(fs, Encoding.UTF8, leaveOpen: true);
string? l = await reader.ReadLineAsync(); using var writer = new StreamWriter("out.txt", append: false, Encoding.UTF8);
await writer.WriteLineAsync("hello"); await writer.FlushAsync();
```

أوضاع `FileMode`: ‏`CreateNew` و`Create` و`Open` و`OpenOrCreate` و`Append` و`Truncate`. ويتحكم `FileShare` في الوصول المتزامن. استخدم دائماً `using` للتيارات؛ و`leaveOpen: true` يُبقي التيار الداخلي حياً عند التخلص من المغلّف.

**System.Text.Json**

```csharp
using System.Text.Json; using System.Text.Json.Serialization;
var options = new JsonSerializerOptions { PropertyNamingPolicy = JsonNamingPolicy.CamelCase,
    PropertyNameCaseInsensitive = true, WriteIndented = true,
    DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull, NumberHandling = JsonNumberHandling.AllowReadingFromString,
    Converters = { new JsonStringEnumConverter() }, };
string json = JsonSerializer.Serialize(user, options); User? back = JsonSerializer.Deserialize<User>(json, options);
public sealed class User { [JsonPropertyName("id")] public int Id { get; set; }
    [JsonIgnore] public string Internal { get; set; } = ""; public string Name { get; set; } = "";
    public string? Nick { get; set; } }
```

توليد المصدر (ودود للتقليم/AOT بلا انعكاس):

```csharp
[JsonSerializable(typeof(User))] [JsonSourceGenerationOptions(PropertyNamingPolicy = JsonKnownNamingPolicy.CamelCase)]
internal partial class AppJson : JsonSerializerContext { } string json = JsonSerializer.Serialize(user, AppJson.Default.User);
```

واجهات DOM: ‏`JsonDocument.Parse(json)` للفحص للقراءة فقط (`RootElement.GetProperty("id").GetInt32()`)، و`JsonNode.Parse(json)` ‏(.NET 6) لشجرة قابلة للتعديل. تخلّص من `JsonDocument`.

**XML**

```csharp
using System.Xml.Linq; var doc = XDocument.Load("data.xml");
var names = doc.Root!.Elements("item") .Select(e => (string?)e.Attribute("name"))
    .Where(n => n is not null) .ToList();
var output = new XDocument( new XElement("root",
        new XElement("item", new XAttribute("name", "a")))); output.Save("out.xml");
```

لـ XML غير الموثوق، عطّل DTDs لمنع XXE:

```csharp
var settings = new XmlReaderSettings { DtdProcessing = DtdProcessing.Prohibit }; using var reader = XmlReader.Create(stream, settings);
```

**CSV** لا محلل له في BCL. اقتبس الحقول الحاوية فواصل/اقتباسات/أسطر جديدة واستخدم مكتبة للقراءة:

```csharp
static string CsvField(string value) => value.Contains(',') || value.Contains('"') || value.Contains('\n')
        ? $"\"{value.Replace("\"", "\"\"")}\"" : value;
```

يوفر **System.IO.Pipelines** ‏(إطار ASP.NET Core المشترك؛ حزمة NuGet لتطبيقات console) معالجة بايتات مجمّعة وواعية بالضغط العكسي:

```csharp
var pipe = new Pipe(); await pipe.Writer.WriteAsync(bytes);
pipe.Writer.Complete(); ReadResult result = await pipe.Reader.ReadAsync();
ReadOnlySequence<byte> buffer = result.Buffer; pipe.Reader.AdvanceTo(buffer.End);
```

## 17) البرمجة غير المتزامنة والتزامن

```csharp
async Task<string> LoadAsync(string url, CancellationToken ct = default) { using HttpResponseMessage res = await http.GetAsync(url, ct);
    res.EnsureSuccessStatusCode(); return await res.Content.ReadAsStringAsync(ct);
}
```

تُرجع الدوال `async` ‏`Task` أو `Task<T>` أو `ValueTask` أو `ValueTask<T>` أو `IAsyncEnumerable<T>`. يبني المترجم آلة حالة؛ ويُسلّم `await` الخيط بدل حظره.

```csharp
Task<int> a = F1Async(); Task<int> b = F2Async();
int[] both = await Task.WhenAll(a, b);          // waits for all, throws first
Task<int> first = await Task.WhenAny(a, b);     // first to complete
int value = await first; await Task.Delay(500, ct);                      // non-blocking sleep
```

| | `Task` | `ValueTask` |
|---|---|---|
| التوزيع | كائن كومة | بنية بلا توزيع عند التزامن |
| عدد الانتظار | أي | مرة واحدة بالضبط |
| الاستخدام | افتراضي | مسارات ساخنة تُكمل غالباً تزامنياً |

يجب ألا يُنتظر `ValueTask` مرتين ولا يُخزّن ولا يُستخدم مع `WhenAll` مباشرة (حوّل بـ `.AsTask()`).

**الإلغاء Cancellation**

```csharp
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5)); CancellationToken ct = cts.Token;
try { await WorkAsync(ct);
} catch (OperationCanceledException) when (ct.IsCancellationRequested) { // expected cancellation
}
```

مرّر الرمز عبر كل طبقة؛ واستدعِ `ct.ThrowIfCancellationRequested()` في حلقات المعالج. اربط الرموز بـ `CancellationTokenSource.CreateLinkedTokenSource(a, b)`.

**ConfigureAwait وسياق المزامنة**

```csharp
await http.GetAsync(url).ConfigureAwait(false);   // library code: no context capture
```

لدى تطبيقات الواجهة وASP.NET القديمة `SynchronizationContext`؛ والحظر بـ `.Result`/`.Wait()` قد يسبّب جموداً لأن الاستمرار يحتاج الخيط المحظور. ولا يملك ASP.NET Core سياق مزامنة، لكن الحظر ما يزال يهدر الخيوط.

```csharp
// deadlock pattern — never do this on a UI thread
string text = LoadAsync(url).Result;
```

**عمل المعالج المتوازي**

```csharp
Parallel.For(0, 100, i => Work(i)); Parallel.ForEach(items, item => Work(item));
await Parallel.ForEachAsync(urls, async (url, ct) => await FetchAsync(url, ct));
```

يستخدم `Parallel` تجمع الخيوط وهو لعمل المعالج. وللإدخال/الإخراج استخدم `Task.WhenAll` لا `Parallel`.

**IAsyncEnumerable ‏(C# 8)**

```csharp
using System.Runtime.CompilerServices; static async IAsyncEnumerable<int> RangeAsync(
    int count, [EnumeratorCancellation] CancellationToken ct = default) { for (int i = 0; i < count; i++) {
        await Task.Delay(10, ct); yield return i;
    } }
await foreach (int n in RangeAsync(3).WithCancellation(ct)) Console.WriteLine(n);
```

**القنوات Channels** — منتج/مستهلك مع ضغط عكسي:

```csharp
using System.Threading.Channels; var channel = Channel.CreateBounded<int>(100);
await channel.Writer.WriteAsync(1); channel.Writer.Complete();
await foreach (int item in channel.Reader.ReadAllAsync(ct)) { }
```

**بدائيات المزامنة**

```csharp
private readonly object _gate = new(); private int _count;
lock (_gate) { _count++; }                 // Monitor, reentrant, same thread only
Interlocked.Increment(ref _count);         // atomic, no lock
Volatile.Read(ref _flag); private static readonly SemaphoreSlim Gate = new(1, 1);
await Gate.WaitAsync(ct); try { /* async critical section */ } finally { Gate.Release(); }
```

لا يمكن أن يحتوي `lock` على `await`. و`SemaphoreSlim.WaitAsync` نظيره غير المتزامن. استخدم `ReaderWriterLockSlim` لحالة كثيرة القراءة؛ و`ConcurrentDictionary`/`ConcurrentQueue`/`ConcurrentBag` لمجموعات بلا قفل؛ و`BlockingCollection<T>` لمنتج/مستهلك كلاسيكي.

**TaskCompletionSource** يجسر واجهات callback إلى `Task`:

```csharp
var tcs = new TaskCompletionSource<int>(TaskCreationOptions.RunContinuationsAsynchronously); tcs.SetResult(42);
int result = await tcs.Task;
```

**المؤقتات والوقت**

```csharp
using var timer = new PeriodicTimer(TimeSpan.FromSeconds(1)); while (await timer.WaitForNextTickAsync(ct)) { }
public sealed class Service(TimeProvider clock) { public DateTimeOffset Now => clock.GetUtcNow();   // .NET 8, testable
}
```

‏**async void** لمعالجات الأحداث فقط: الاستثناءات لا يمكن انتظارها وتُسقط العملية عبر سياق المزامنة. استخدم `async Task` في كل مكان آخر.

## 18) الشبكات

**HttpClient** — مثيل واحد طويل العمر (أو `IHttpClientFactory`) لا واحد لكل طلب:

```csharp
using System.Net; using System.Net.Http.Json;
private static readonly HttpClient Http = new(new SocketsHttpHandler { PooledConnectionLifetime = TimeSpan.FromMinutes(5),   // picks up DNS changes
    AutomaticDecompression = DecompressionMethods.All, MaxConnectionsPerServer = 16,
}) { Timeout = TimeSpan.FromSeconds(10),
}; var user = await Http.GetFromJsonAsync<User>("https://api.example.com/users/1");
using HttpResponseMessage res = await Http.PostAsJsonAsync("/users", newUser); res.EnsureSuccessStatusCode();
string body = await res.Content.ReadAsStringAsync(); using var req = new HttpRequestMessage(HttpMethod.Get, url);
req.Headers.Add("Accept", "application/json"); using HttpResponseMessage streamed = await Http.SendAsync(
    req, HttpCompletionOption.ResponseHeadersRead); await using Stream s = await streamed.Content.ReadAsStreamAsync();
```

يستنفد `new HttpClient()` لكل طلب المقابس (TIME_WAIT). اضبط `Timeout` أو مرّر `CancellationToken`؛ ويغطي `HttpClient.Timeout` العملية كلها بما فيها قراءة الجسم. ويبثّث `ResponseHeadersRead` الأجسام الكبيرة بلا تخزين مؤقت.

مع DI:

```csharp
builder.Services.AddHttpClient("api", c => { c.BaseAddress = new Uri("https://api.example.com/");
    c.Timeout = TimeSpan.FromSeconds(10); });
```

**مقابس TCP**

```csharp
using System.Net; using System.Net.Sockets;
using System.Text; var listener = new TcpListener(IPAddress.Loopback, 5000);
listener.Start(); using TcpClient client = await listener.AcceptTcpClientAsync();
NetworkStream stream = client.GetStream(); using var reader = new StreamReader(stream, Encoding.UTF8);
using var writer = new StreamWriter(stream, Encoding.UTF8) { AutoFlush = true }; string? line = await reader.ReadLineAsync();
await writer.WriteLineAsync("pong");
```

```csharp
using var tcp = new TcpClient(); await tcp.ConnectAsync("127.0.0.1", 5000);
using var udp = new UdpClient(5001); UdpReceiveResult packet = await udp.ReceiveAsync();
await udp.SendAsync(bytes, bytes.Length, "127.0.0.1", 5001);
```

TCP موجه تياراً: تأطير الرسائل مهمتك (بادئة طول أو محدد سطر جديد). وUDP موجه حزم البيانات، غير مرتب وغير موثوق.

**SignalR** ‏(`Microsoft.AspNetCore.SignalR.Client`):

```csharp
var hub = new HubConnectionBuilder() .WithUrl("https://example.com/hubs/chat")
    .WithAutomaticReconnect() .Build();
hub.On<string>("Receive", message => Console.WriteLine(message)); await hub.StartAsync();
await hub.InvokeAsync("Send", "hello");    // waits for completion
await hub.SendAsync("Send", "hello");      // fire and forget
```

```csharp
public sealed class ChatHub : Hub { public Task Send(string message) => Clients.All.SendAsync("Receive", message);
}
```

**عناوين URL والتهريب**

```csharp
var uri = new Uri("https://example.com:8443/api/items?q=c%23&page=2");
uri.Scheme; uri.Host; uri.Port; uri.AbsolutePath; uri.Query; string encoded = Uri.EscapeDataString("a b&c");    // a%20b%26c
string decoded = Uri.UnescapeDataString(encoded);
```

**TLS**: تفاوض .NET على TLS 1.2/1.3 افتراضياً وتتحقق من الشهادات. لا تعطّل التحقق أبداً في الإنتاج؛ وأضف CA مخصصاً عبر `SslCertificateTrust` فقط لـ PKI خاص. ثبّت فقط إذا تحكمت بالتدوير.

## 19) التاريخ والوقت والرياضيات والعشوائية والبيئة

```csharp
using System.Globalization; DateTime utc = DateTime.UtcNow;                  // Kind = Utc
DateTimeOffset now = DateTimeOffset.UtcNow;      // instant + offset — preferred
DateOnly date = DateOnly.FromDateTime(utc); TimeOnly time = TimeOnly.FromDateTime(utc);
TimeSpan span = TimeSpan.FromMinutes(90); DateTime local = utc.ToLocalTime();
var tz = TimeZoneInfo.FindSystemTimeZoneById("Asia/Riyadh"); DateTime riyadh = TimeZoneInfo.ConvertTimeFromUtc(utc, tz);
utc.ToString("O");                               // round-trip ISO 8601
utc.ToString("yyyy-MM-dd HH:mm", CultureInfo.InvariantCulture); DateTime parsed = DateTime.ParseExact(
    "2026-12-14", "yyyy-MM-dd", CultureInfo.InvariantCulture);
```

يمتلك `DateTime` ‏`Kind` ‏(`Utc` و`Local` و`Unspecified`) وبلا إزاحة؛ ويخزّن `DateTimeOffset` الإزاحة وهو الاختيار الأسلم للحظات. خزّن UTC في قواعد البيانات وحوّل عند الحواف. ونمذج `DateOnly`/`TimeOnly` ‏(.NET 6) تواريخ تقويمية وأوقات ساعة بلا منطقة زمنية.

```csharp
Math.Abs(-3); Math.Round(2.5, MidpointRounding.AwayFromZero);   // 3
Math.Floor(2.9); Math.Ceiling(2.1); Math.Clamp(15, 0, 10);      // 10
Math.Pow(2, 10); Math.Sqrt(16); Math.Max(1, 2); Math.Min(1, 2);
```

```csharp
int dice = Random.Shared.Next(1, 7);          // thread-safe (.NET 6+)
double r = Random.Shared.NextDouble(); var seeded = new Random(42);                  // deterministic, not for secrets
byte[] key = RandomNumberGenerator.GetBytes(32);   // cryptographic
```

```csharp
Guid id = Guid.NewGuid(); bool ok = Guid.TryParse(text, out Guid g);
byte[] hash = SHA256.HashData(data);          // .NET 5+
string hex = Convert.ToHexString(hash); string b64 = Convert.ToBase64String(hash);
byte[] raw = Convert.FromBase64String(b64);
```

```csharp
string? home = Environment.GetEnvironmentVariable("HOME"); Environment.CurrentDirectory;
Environment.ProcessorCount; Environment.NewLine;                          // "\n" on Linux, "\r\n" on Windows
Environment.Exit(1); Environment.ExitCode = 2;
// top-level statements expose args; classic Main receives string[] args
if (args.Length > 0) Console.WriteLine(args[0]);
```

```csharp
using System.Diagnostics; using var p = Process.Start(new ProcessStartInfo("ls", "-la") {
    RedirectStandardOutput = true, UseShellExecute = false,
}); string output = await p!.StandardOutput.ReadToEndAsync();
await p.WaitForExitAsync(); int exitCode = p.ExitCode;
```

**الثقافة**: تؤثر `CultureInfo.CurrentCulture` في التنسيق/التحليل؛ و`InvariantCulture` للبيانات المقروءة آلياً. اضبط `CultureInfo.DefaultThreadCurrentCulture` عند بدء الخدمات. ولا تحلّل بيانات المستخدم بالثقافة الحالية ما لم يكن ذلك المقصود.

## 20) جولة في المكتبة القياسية

| فضاء الأسماء / النوع | ما يقدمه لك |
|---|---|
| `System` | بدائيات و`Math` و`Convert` و`DateTime` و`Guid` و`Environment` |
| `System.Collections.Generic` | `List<T>` و`Dictionary<K,V>` و`HashSet<T>` و`Queue<T>` و`Stack<T>` |
| `System.Collections.Concurrent` | `ConcurrentDictionary` و`ConcurrentQueue` و`BlockingCollection` |
| `System.Linq` | مشغلات استعلام على `IEnumerable<T>` |
| `System.Text` | `StringBuilder` و`Encoding` و`Rune` |
| `System.Text.Json` | مسلسل وDOM وتوليد مصدر |
| `System.Text.RegularExpressions` | `Regex` و`[GeneratedRegex]` |
| `System.IO` | ملفات ومجلدات وتيارات و`Path` |
| `System.IO.Pipelines` | خطوط بايتات مجمّعة |
| `System.Net.Http` | `HttpClient` و`HttpRequestMessage` |
| `System.Net.Sockets` | `TcpClient` و`TcpListener` و`UdpClient` |
| `System.Threading` | `CancellationToken` و`SemaphoreSlim` و`Interlocked` و`Lock` |
| `System.Threading.Tasks` | `Task` و`Parallel` و`TaskCompletionSource` |
| `System.Threading.Channels` | منتج/مستهلك `Channel<T>` |
| `System.Buffers` | `ArrayPool<T>` و`MemoryPool<T>` و`ReadOnlySequence<T>` |
| `System.Runtime.InteropServices` | `Marshal` و`GCHandle` و`CollectionsMarshal` |
| `System.Runtime.CompilerServices` | `[EnumeratorCancellation]` و`[ModuleInitializer]` و`Unsafe` |
| `System.Diagnostics` | `Stopwatch` و`Activity` و`Process` و`Debug` |
| `System.Security.Cryptography` | تجزئة وAES وHMAC وعشوائية واشتقاق مفاتيح |
| `System.Globalization` | `CultureInfo` و`NumberFormatInfo` و`TextInfo` |
| `System.Numerics` | `BigInteger` و`Complex` و`Vector<T>` |
| `System.Reflection` | فحص بيانات وصفية وسمات و`Activator` |
| `System.Xml.Linq` | LINQ إلى XML ‏(`XDocument` و`XElement`) |
| `System.ComponentModel.DataAnnotations` | سمات التحقق |
| `Microsoft.Extensions.*` | DI وتهيئة وتسجيل وخدمات مضيفة و`HttpClientFactory` |

## 21) الاختبار والقياس المرجعي

```csharp
using Xunit; public class CalculatorTests {
    [Fact] public void Add_ReturnsSum() {
        var calc = new Calculator(); Assert.Equal(5, calc.Add(2, 3));
    } [Theory]
    [InlineData(1, 2, 3)] [InlineData(-1, 1, 0)]
    public void Add_ReturnsExpected(int a, int b, int expected) { Assert.Equal(expected, new Calculator().Add(a, b));
    } [Fact]
    public async Task Get_Throws_OnServerError() { await Assert.ThrowsAsync<HttpRequestException>(
            () => client.GetAsync("https://example.com/boom"));
    } }
```

```csharp
// shared fixture: created once per test class
public sealed class DatabaseFixture : IDisposable { public DatabaseFixture() { /* setup */ }
    public void Dispose() { /* teardown */ } }
public class RepoTests : IClassFixture<DatabaseFixture> { private readonly DatabaseFixture _db;
    public RepoTests(DatabaseFixture db) => _db = db; }
```

تأكيدات xUnit الشائعة: `Equal` و`NotEqual` و`True` و`False` و`Null` و`NotNull` و`Same` و`Contains` و`Empty` و`Single` و`IsType<T>` و`IsAssignableFrom<T>` و`InRange` و`Matches` و`Throws<T>` و`ThrowsAsync<T>`.

| الإطار | الاختبار | البيانات | الإعداد | التأكيد |
|---|---|---|---|---|
| xUnit | `[Fact]` | `[Theory]` + `[InlineData]`/`[MemberData]` | باني / `IClassFixture<T>` | `Assert.Equal` |
| NUnit | `[Test]` | `[TestCase]` | `[SetUp]` / `[TearDown]` | `Assert.That(x, Is.EqualTo(y))` |
| MSTest | `[TestMethod]` | `[DataRow]` | `[TestInitialize]` | `Assert.AreEqual` |

```csharp
// NUnit
[TestFixture] public class NUnitTests {
    [SetUp] public void Setup() { } [Test] public void Adds() => Assert.That(2 + 2, Is.EqualTo(4));
    [TestCase(1, 2, 3)] public void Adds(int a, int b, int sum) => Assert.That(a + b, Is.EqualTo(sum));
} // MSTest
[TestClass] public class MsTestTests {
    [TestMethod] [DataRow(1, 2, 3)]
    public void Adds(int a, int b, int sum) => Assert.AreEqual(sum, a + b); }
```

**المحاكاة Mocking بـ Moq**

```csharp
using Moq; var repo = new Mock<IUserRepo>();
repo.Setup(r => r.Get(1)).Returns(new User { Id = 1 }); repo.Setup(r => r.Save(It.IsAny<User>()));
var service = new UserService(repo.Object); service.Rename(1, "night");
repo.Verify(r => r.Save(It.Is<User>(u => u.Name == "night")), Times.Once); repo.Verify(r => r.Get(It.IsAny<int>()), Times.Exactly(2));
```

‏`Times.Never` و`Times.Once` و`Times.Exactly(n)` و`Times.AtLeastOnce`. ‏NSubstitute بديل (`Substitute.For<IRepo>()` و`.Returns(...)` و`.Received()`). حاكِ الحدود التي تملكها فقط؛ وفضّل الـfakes للمتعاونين المعقدين.

**اختبارات التكامل بـ `WebApplicationFactory`** ‏(`Microsoft.AspNetCore.Mvc.Testing`):

```csharp
public class ApiTests : IClassFixture<WebApplicationFactory<Program>> { private readonly HttpClient _client;
    public ApiTests(WebApplicationFactory<Program> factory) => _client = factory.CreateClient();
    [Fact] public async Task Health_ReturnsOk() {
        using var res = await _client.GetAsync("/health"); res.EnsureSuccessStatusCode();
    } }
```

تجعل العبارات العليا ‏`Program` داخلياً؛ أضف `public partial class Program { }` في نهاية `Program.cs`. وتجاوز الخدمات بـ `factory.WithWebHostBuilder(b => b.ConfigureTestServices(...))`.

**التغطية Coverage**

```bash
dotnet add package coverlet.collector
dotnet test --collect:"XPlat Code Coverage"
# report: TestResults/<guid>/coverage.cobertura.xml
dotnet tool install -g dotnet-reportgenerator-globaltool
reportgenerator -reports:coverage.cobertura.xml -targetdir:coveragereport
```

**BenchmarkDotNet**

```csharp
using BenchmarkDotNet.Attributes; using BenchmarkDotNet.Running;
[MemoryDiagnoser] public class StringBenchmarks {
    [Benchmark(Baseline = true)] public string Concat() => "a" + "b";
    [Benchmark] public string Builder() => new StringBuilder().Append("a").Append("b").ToString();
} BenchmarkRunner.Run<StringBenchmarks>();   // run in Release, never under a debugger
```

أوامر الاختبار:

```bash
dotnet test
dotnet test --filter "FullyQualifiedName~Calculator"
dotnet test --filter "Category=Slow"
dotnet test --logger "console;verbosity=detailed"
dotnet test --blame
dotnet test --no-build -c Release
```

## 22) البناء وNuGet والنشر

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

| إطار الهدف | الاستخدام |
|---|---|
| `net8.0` | تطبيقات ومكتبات على .NET 8 |
| `net8.0-browser` | Blazor WebAssembly |
| `net8.0-android` / `net8.0-ios` | MAUI / جوال |
| `netstandard2.0` | مكتبات مشتركة مع .NET Framework |
| `<TargetFrameworks>net8.0;netstandard2.0</TargetFrameworks>` | بناء متعدد الأهداف |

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

الاستعادة القابلة لإعادة الإنتاج: يكتب `<RestorePackagesWithLockFile>true</RestorePackagesWithLockFile>` ملف `packages.lock.json`؛ التزم به واستعد بـ `--locked-mode` في CI.

**إدارة الحزم المركزية Central package management** — الإصدارات في ملف واحد:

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

**الخلاصات Feeds** — ‏`nuget.config`:

```xml
<configuration>
  <packageSources>
    <clear />
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
  </packageSources>
</configuration>
```

**أوضاع النشر**

| الوضع | الأمر | المقايضة |
|---|---|---|
| معتمد على الإطار | `dotnet publish -c Release` | أصغر ويتطلب وقت تشغيل |
| مكتفٍ ذاتياً | `-r linux-x64 --self-contained true` | يضمّن وقت التشغيل، ~70 MB |
| ملف واحد | `-p:PublishSingleFile=true` | تنفيذي واحد يستخرج الأصليّات |
| مقلّم Trimmed | `-p:PublishTrimmed=true` | أصغر وقد ينكسر الانعكاس |
| ReadyToRun | `-p:PublishReadyToRun=true` | بدء أسرع وحجم أكبر |
| Native AOT | `-p:PublishAot=true` | بلا JIT وبدء سريع وحدود انعكاس |
| عولمة ثابتة | `-p:InvariantGlobalization=true` | بلا تبعية ICU |

```bash
dotnet publish -c Release -r linux-x64 --self-contained true \
  -p:PublishSingleFile=true -p:PublishTrimmed=true
dotnet publish -c Release -p:PublishAot=true
dotnet pack -c Release -o artifacts
dotnet nuget push artifacts/App.1.0.0.nupkg \
  --source https://api.nuget.org/v3/index.json --api-key "$NUGET_API_KEY"
```

يتطلب Native AOT ‏JSON مولّداً من المصدر (`JsonSerializerContext`) وregex مولّداً من المصدر (`[GeneratedRegex]`) وبلا `Assembly.Load`/`Reflection.Emit` وقت تشغيل. والتقليم قيود مماثلة؛ اختبر القطعة المنشورة لا `dotnet run` فقط.

**المحللات والأسلوب**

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

تعمل **مولدات المصدر Source generators** وقت الترجمة وتصدر C#: سياقات `System.Text.Json` و`[GeneratedRegex]` و`[LoggerMessage]` وتنفيذات `IIncrementalGenerator` ومساعدات `Microsoft.Extensions.Logging`. اضبط `<EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>` لفحص المخرجات تحت `obj/generated`.

## 23) تصحيح الأخطاء والتشخيص والتسجيل

```bash
dotnet watch run                 # rebuild + restart on change
dotnet watch test
dotnet run --launch-profile https
dotnet run -- --verbose         # args after -- go to the app
```

يعرّف `Properties/launchSettings.json` ملفات التعريف (متغيرات بيئة وعناوين URL و`commandName`). وفي VS Code، ‏`launch.json` بقيم `"type": "coreclr"` و`"request": "launch"` و`"program": "${workspaceFolder}/bin/Debug/net8.0/App.dll"`.

```csharp
using System.Diagnostics; Debug.Assert(count >= 0, "count must be non-negative");
Debug.WriteLine($"count={count}"); Debugger.Break();                        // break when attached
[DebuggerDisplay("Order {Id}, total {Total}")] public class Order { public int Id { get; set; } public decimal Total { get; set; } }
```

نقاط توقف شرطية (تعبير أو عدد مرات إصابة)، و`$exception` في نافذة المراقبة، و`Debug > Windows > Parallel Stacks` لجمود async.

**تشخيصات وقت التشغيل (أدوات عامة)**

```bash
dotnet-counters monitor -p <PID> --counters System.Runtime
dotnet-trace collect -p <PID> --duration 00:00:10
dotnet-dump collect -p <PID>
dotnet-dump analyze core_20261214.dmp     # then: clrstack, dumpheap -stat, gcroot
dotnet-gcdump collect -p <PID>
dotnet-stack report -p <PID>
```

‏`dotnet-counters` لمقاييس CPU/GC/thread-pool الحيّة، و`dotnet-trace` لتتبعات CPU المأخوذة بالعينات، و`dotnet-dump` لكومة/مكدس مُدارين بعد الحادث، و`dotnet-gcdump` لرسوم الكومة، و`dotnet-stack` لمكدسات مُدارة.

**التسجيل بـ `ILogger<T>`**

```csharp
public sealed class Worker(ILogger<Worker> logger) { public void Run(int count) {
        logger.LogInformation("Processing {Count} items at {Time}", count, DateTimeOffset.UtcNow); using (logger.BeginScope("job {JobId}", Guid.NewGuid())) {
            logger.LogDebug("scope active"); }
        logger.LogError(ex, "job {JobId} failed", jobId); }
}
```

```csharp
public partial class Worker { [LoggerMessage(Level = LogLevel.Information, Message = "Processed {Count} items in {Elapsed} ms")]
    private partial void LogProcessed(int count, long elapsed); }
```

يُبقي التسجيل المهيكل `{Placeholders}` حقولاً لا سلسلة مُلصقة. المستويات: `Trace` و`Debug` و`Information` و`Warning` و`Error` و`Critical`. هيّئ الموفرات (`Console` و`Debug` و`EventSource` وOpenTelemetry) في `appsettings.json` أو بالكود. استخدم `ActivitySource`/`Activity` للتتبع الموزع و`Stopwatch` للتوقيت المحلي.

## 24) الأداء

قِس قبل التحسين: BenchmarkDotNet للقياسات الدقيقة، و`dotnet-counters`/`dotnet-trace` لسلوك الإنتاج، و`Stopwatch` للتوقيت الخشن.

```csharp
[MemoryDiagnoser] public class AllocBenchmarks {
    [Benchmark(Baseline = true)] public int SumLinq() => Enumerable.Range(1, 1000).Where(x => x % 2 == 0).Sum();
    [Benchmark] public int SumLoop() {
        int total = 0; for (int i = 2; i <= 1000; i += 2) total += i;
        return total; }
}
```

مكاسب شائعة:

- **التوزيع**: فضّل `struct` للقيم الصغيرة الثابتة، و`Span<T>` للتقطيع، و`ArrayPool<T>` للمخازن، و`StringBuilder` للحلقات، و`ValueTask` على مسارات تزامن ساخنة.
- **المجموعات**: حدّد الحجم مسبقاً (`new List<T>(capacity)` و`new Dictionary<K,V>(capacity)`)، واستخدم `TryGetValue` بدل `ContainsKey` + المُفهرس، و`HashSet<T>` للعضوية، و`CollectionsMarshal.AsSpan(list)` لتكرار `List<T>` بلا فحوص حدود.
- **النصوص**: ‏`StringComparison.Ordinal` للمنطق، و`string.Create`/الاستيفاء بدل الإلصاق، وتجنّب `ToLower()` في المقارنات، وخزّن السلاسل الفرعية المتكررة.
- **LINQ**: جيد للوضوح؛ وفي الحلقات الساخنة استبدله بـ `for`/`foreach`، وتجنّب الإغلاقات الملتقطة وتجنّب تعدد التعداد، واستخدم `Any()` بدل `Count() > 0`.
- **غير المتزامن**: لا تغلّف عملاً تزامنياً بـ `Task.Run` على خادم؛ وتجنّب آلات حالة async لدوال تُرجع `Task` مخزّناً؛ واستخدم `ConfigureAwait(false)` في المكتبات.
- **JIT/AOT**: ‏`[MethodImpl(MethodImplOptions.AggressiveInlining)]` للدوال الساخنة الصغيرة، وفئات `sealed` لتمكين إزالة الافتراضية، وReadyToRun للبدء، وNative AOT لأدوات CLI.
- **GC**: ‏Server GC للخدمات موجهة الإنتاجية، وتجنّب تقلب LOH (مصفوفات كبيرة)، وجمّع المخازن، ولا تستدعِ `GC.Collect()`.
- **البدء**: قلّم، وR2R، وقلّل رسم DI، وحمّل الوحدات الثقيلة كسولاً.

ما تزال التعقيدية تهيمن: حلقة O(n²) مع تحسينات دقيقة كاملة تخسر أمام خوارزمية O(n log n). ابنِ ملفاً تعريفياً أولاً ثم غيّر شيئاً واحداً في المرة.

## 25) الأمان

**حقن SQL** — ضعّف المعلمات دائماً:

```csharp
using var cmd = new SqlCommand("SELECT Id, Name FROM Users WHERE Id = @id", conn); cmd.Parameters.Add("@id", SqlDbType.Int).Value = id;
// EF Core: expression trees are parameterized
var user = await db.Users.FirstOrDefaultAsync(u => u.Email == email); var rows = db.Users.FromSqlInterpolated($"SELECT * FROM Users WHERE Email = {email}");
```

لا تبنِ SQL أبداً بـ `+`/استيفاء إلى `FromSqlRaw`/`CommandText`. تحقق من أسماء الفرز/الأعمدة بقائمة سماح (لا يمكن أن تكون معلمات).

**XSS** — يُشفّر Razor ‏`@value` افتراضياً:

```cshtml
<p>@Model.Comment</p>                  @* HTML-encoded *@
<p>@Html.Raw(Model.Comment)</p>        @* dangerous — only for trusted HTML *@
```

شفّر للسياق الصحيح: جسم HTML وخاصية وJavaScript ‏(`JavaScriptEncoder.Default.Encode`) وURL. أضف ترويسة CSP ‏(`default-src 'self'`) كدفاع عميق. ولا تُلصق مدخلات المستخدم أبداً في سكربتات مضمّنة.

**CSRF** — تصدر نماذج MVC/Razor رموز antiforgery؛ تحقق بـ `[ValidateAntiForgeryToken]` أو `AutoValidateAntiforgeryToken`. وتستخدم واجهات API ملفات SameSite إضافة إلى ترويسة رمز، أو رموز bearer (لا ملفات محيطية).

**الأسرار Secrets** — لا تلتزمها أبداً:

```bash
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:Db" "Server=...;Password=..."
dotnet user-secrets list
dotnet user-secrets remove "ConnectionStrings:Db"
dotnet user-secrets clear
```

تعيش أسرار المستخدم خارج المستودع (ملف تعريف المستخدم) وتُحمّل تلقائياً في Development. وفي الإنتاج استخدم متغيرات بيئة أو خزنة (Azure Key Vault أو AWS Secrets Manager أو HashiCorp Vault) أو مخزن أسرار المنصة. و`appsettings.json` للافتراضات غير السرية.

**حماية البيانات Data Protection** ‏(ASP.NET Core) للرموز وملفات تعريف الارتباط والحمولات المشفرة:

```csharp
public sealed class TokenService(IDataProtectionProvider provider) { private readonly IDataProtector _protector = provider.CreateProtector("tokens.v1");
    public string Protect(string value) => _protector.Protect(value); public string Unprotect(string value) => _protector.Unprotect(value);
}
```

استمرر حلقة المفاتيح (`PersistKeysToFileSystem` و`ProtectKeysWithCertificate`) وشاركها عبر المثيلات؛ وإلا تفشل الرموز بعد إعادة التشغيل أو على عقدة أخرى.

**التشفير Cryptography**

```csharp
using System.Security.Cryptography; byte[] hash = SHA256.HashData(data);
byte[] mac = HMACSHA256.HashData(key, data); byte[] aesKey = RandomNumberGenerator.GetBytes(32);
byte[] nonce = RandomNumberGenerator.GetBytes(12);      // never reuse
byte[] tag = new byte[16]; byte[] cipher = new byte[plaintext.Length];
using var aes = new AesGcm(aesKey, tag.Length); aes.Encrypt(nonce, plaintext, cipher, tag);
aes.Decrypt(nonce, cipher, tag, plaintext); byte[] salt = RandomNumberGenerator.GetBytes(16);
byte[] derived = Rfc2898DeriveBytes.Pbkdf2( password, salt, 210_000, HashAlgorithmName.SHA256, 32);
bool same = CryptographicOperations.FixedTimeEquals(a, b);
```

استخدم AES-GCM (مصادق)، أبداً ECB، أبداً nonce/IV ثابت، أبداً MD5/SHA-1/DES للأمان. واستخدم `RandomNumberGenerator` لا `Random` للمفاتيح/الرموز. ولتخزين كلمات المرور استخدم `PasswordHasher<T>` من ASP.NET Core Identity أو PBKDF2/Argon2 بملح لكل مستخدم.

**إلغاء التسلسل Deserialization**

- ‏`BinaryFormatter` معطّل في .NET 8 (يرمي) ومُزال في .NET 9 — لا تستخدمه.
- يمكّن `Newtonsoft.Json` مع `TypeNameHandling.All/Objects` ‏RCE عبر سلسلة أدوات؛ اتركه `None`.
- لا يُنشئ `System.Text.Json` أنواعاً عشوائية؛ ويتطلب إلغاء التسلسل متعدد الأشكال تسجيلات `[JsonDerivedType]` صريحة.
- XML: احظر DTDs ‏(`DtdProcessing.Prohibit`) ولا تحلّ كيانات خارجية أبداً.

**اجتياز المسار وأذونات الملفات**

```csharp
string root = Path.GetFullPath("uploads"); string full = Path.GetFullPath(Path.Combine(root, userPath));
if (!full.StartsWith(root + Path.DirectorySeparatorChar, StringComparison.Ordinal)) throw new InvalidOperationException("path escapes upload root");
File.SetUnixFileMode(path, UnixFileMode.UserRead | UnixFileMode.UserWrite);   // .NET 7+
```

**تدقيق التبعيات**

```bash
dotnet list package --vulnerable --include-transitive
dotnet list package --deprecated
dotnet list package --outdated
```

فعّل تدقيق NuGet (مفعّل افتراضياً في .NET 8 SDK)، واحتفظ بملفات القفل، وشغّل `dotnet restore --locked-mode` في CI، وحدّث الحزم التبعية صراحة عند ظهور تنبيه.

**نظافة التسجيل**: لا تسجّل أبداً كلمات مرور أو رموزاً أو أرقام بطاقات كاملة أو PII؛ احجب عند حد التسجيل. أعد أخطاء عامة للعملاء واحتفظ بالتفاصيل في سجلات الخادم. تحقق من كل مدخلات عند الحد (`DataAnnotations` وفحوص يدوية) وعالج التفويض على مستوى نقطة النهاية لا لكل واجهة.

## 26) الاصطلاحات والأسلوب

| العنصر | الاتفاق |
|---|---|
| الأنواع والدوال والخصائص والأحداث | `PascalCase` |
| المحليّات والمعلمات | `camelCase` |
| الحقول الخاصة | `_camelCase` |
| الواجهات | بادئة `I` ‏(`IRepo`) |
| معلمات الأنواع | `T` و`TKey` و`TValue` |
| الدوال غير المتزامنة | لاحقة `Async` وإرجاع `Task`/`ValueTask` |
| الثوابت | `PascalCase` ‏(`MaxRetries`) |
| الملفات | نوع عام واحد لكل ملف مسمى به |

- فعّل `<Nullable>enable</Nullable>` وأصلح التحذيرات بدل كبتها.
- فضّل `var` عندما يجعل الطرف الأيمن النوع واضحاً؛ واكتبه صراحة عندما لا يفعل.
- استخدم فضاءات أسماء ملفات النطاق، وتوجيهات `using` خارج فضاء الأسماء مرتبة.
- اعلم الفئات `sealed` ما لم تُصمّم للوراثة؛ واجعل البنى `readonly` متى أمكن.
- استخدم `record` لـ DTOs/الرسائل، و`class` للسلوك، و`struct` للقيم الصغيرة.
- أعد `IReadOnlyList<T>`/`IEnumerable<T>` من الواجهات العامة؛ واقبل النوع الأقل تحديداً الذي تحتاجه.
- استخدم `required` + `init` لكائنات التهيئة الثابتة.
- فضّل الأعضاء بجسم تعبيري للسطور الواحدة؛ واستخدم أقواساً معقوفة لما هو أطول.
- استخدم `nameof(x)` بدل الحرفيات النصية؛ و`ArgumentNullException.ThrowIfNull(x)` للحرّاس.
- فضّل `TryGetValue` و`TryParse` و`FirstOrDefault` على تدفق مدفوع بالاستثناءات.
- استخدم تصريحات `using` للتخلص؛ و`await using` للموارد غير المتزامنة.
- أبقِ الدوال قصيرة أحادية الغرض؛ وتجنّب `#region` كبنية.
- نسّق بـ `dotnet format` وفرض `.editorconfig` في CI ‏(`--verify-no-changes`).
- وثّق الواجهات العامة بتعليقات XML؛ وثّق *لماذا* لا *ماذا*.

## 27) الأخطاء الشائعة والجدول الزمني للإصدارات

| الخطأ الشائع | لماذا يؤذي | الإصلاح |
|---|---|---|
| `async void` | الاستثناءات تُسقط العملية ولا يستطيع المستدعي الانتظار | `async Task`؛ و`async void` لمعالجات الأحداث فقط |
| `.Result` / `.Wait()` | يحظر خيطاً ويجمّد مع سياق مزامنة | ‏`await` حتى النهاية |
| `throw ex;` | يعيد ضبط أثر المكدس | `throw;` |
| `catch (Exception) { }` | يبتلع الأخطاء والإلغاء | التقط المحدد وصفِّ وسجّل وأعد رمي |
| `==` على الفئات | هوية مرجع لا قيمة | تجاوز `Equals`/`GetHashCode` أو استخدم `record` |
| `==` على `double` | تقريب ثنائي | قارن بالسماحية؛ و`decimal` للمال |
| LINQ يُعدّد مرتين | استعلام/توزيع مزدوج وبيانات غير متسقة | اجعل المادة بـ `ToList()` مرة واحدة |
| `Count() > 0` | يعدّد التسلسل كله | `Any()` |
| `new HttpClient()` لكل استدعاء | استنفاد المقابس وTIME_WAIT | مثيل ثابت أو `IHttpClientFactory` |
| ‏`+` النصي في حلقة | توزيعات O(n²) | `StringBuilder` |
| `ToLower()` للمقارنة | أخطاء ثقافة (التركي I) | `StringComparison.OrdinalIgnoreCase` |
| تخزين `DateTime.Now` | غامض عبر المناطق والتوقيت الصيفي | ‏`UtcNow` / `DateTimeOffset` |
| خاصية `List<T>` قابلة للتعديل | المستدعون يعدّلون الحالة الداخلية | اكشف `IReadOnlyList<T>` |
| ‏`struct` بلا `Equals` | مساواة افتراضية بانعكاس | نفّذ `IEquatable<T>` |
| ‏`lock` + `await` | لا يُترجم / يحظر | `SemaphoreSlim.WaitAsync` |
| `Task.Run` للإدخال/الإخراج على خادم | يهدر خيوط التجمع | إدخال/إخراج غير متزامن أصلي |
| التخلص من سياق مبكراً | `ObjectDisposedException` | نطاق `using` يغطي كل الاستخدام |
| ‏`Guid` كمفتاح مجمّع | تجزئة فهرس | مفتاح متسلسل أو `NEWSEQUENTIALID` |

| الإصدار | السنة | أبرز الميزات |
|---|---|---|
| C# 1.0 | 2002 | فئات وبنى وواجهات ومندوبات وأحداث |
| C# 2.0 | 2005 | عموميات وقيم قابلة للفراغ ومكررات وأنواع جزئية |
| C# 3.0 | 2007 | LINQ ولامبدا و`var` وطرق امتداد وأنواع مجهولة |
| C# 4.0 | 2010 | `dynamic` ووسائط مسماة/اختيارية وتباينية |
| C# 5.0 | 2012 | ‏`async`/`await` وسمات معلومات المستدعي |
| C# 6.0 | 2015 | استيفاء و`?.` و`nameof` وأعضاء بجسم تعبيري |
| C# 7.x | 2017–18 | tuples ومطابقة أنماط ودوال محلية و`out var` وإرجاع `ref` |
| C# 8.0 | 2019 | مراجع قابلة للفراغ وتعبيرات switch وتيارات غير متزامنة ونطاقات وتصريحات using وأعضاء واجهة افتراضية |
| C# 9.0 | 2020 | سجلات و`init` وعبارات عليا و`new` موجهة النوع ومركّبات أنماط |
| C# 10.0 | 2021 | فضاءات أسماء بنطاق ملف وusings عالمية وبنى سجلات وأنواع لامبدا الطبيعية |
| C# 11.0 | 2022 | نصوص خام و`required` وأنماط قوائم وأعضاء تجريدية ثابتة وحرفيات UTF-8 ورياضيات عمومية |
| C# 12.0 | 2023 | بنّاءات أساسية وتعبيرات مجموعات واستعارة أي نوع ومعلمات لامبدا افتراضية ومصفوفات مضمّنة |
| C# 13.0 | 2024 | مجموعات params و`System.Threading.Lock` و`\e` وواجهات ref struct وخصائص جزئية ‏(.NET 9) |
| C# 14.0 | 2025 | أعضاء امتداد وكلمة `field` وإسناد شرطي للفراغ وتطبيقات قائمة على ملف ‏(.NET 10) |

## 28) ملحق الأوامر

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

## 29) الموارد الرسمية

- وثائق C#: https://learn.microsoft.com/dotnet/csharp/
- مرجع لغة C#: https://learn.microsoft.com/dotnet/csharp/language-reference/
- مواصفة لغة C#: https://learn.microsoft.com/dotnet/csharp/language-reference/language-specification/
- ما الجديد في C#: https://learn.microsoft.com/dotnet/csharp/whats-new/
- وثائق .NET: https://learn.microsoft.com/dotnet/
- متصفح واجهات .NET: https://learn.microsoft.com/dotnet/api/
- مرجع .NET CLI: https://learn.microsoft.com/dotnet/core/tools/
- وثائق NuGet: https://learn.microsoft.com/nuget/
- وثائق ASP.NET Core: https://learn.microsoft.com/aspnet/core/
- وثائق EF Core: https://learn.microsoft.com/ef/core/
- مستودع وقت تشغيل .NET: https://github.com/dotnet/runtime
- مستودع مترجم Roslyn: https://github.com/dotnet/roslyn


