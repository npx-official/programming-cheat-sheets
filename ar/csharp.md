# C# — Cheat Sheet

> .NET 8 / C# 12 · `dotnet` CLI.

## 1) المشروع

```bash
dotnet new console -n app
cd app
dotnet run
dotnet build -c Release
dotnet test
```

```csharp
// Program.cs (top-level statements)
Console.WriteLine("hello");
```

## 2) المتغيرات والأنواع

```csharp
int n = 42;
long big = 9_000_000_000L;
double d = 3.14;
decimal money = 19.99m;        // للعملات
bool ok = true;
char c = 'A';
string s = "night";
var inferred = 10;             // int

int? maybe = null;             // nullable
string? name = null;           // nullable reference
```

| النوع | ملاحظة |
|---|---|
| `int` `long` | صحيح |
| `double` `float` `decimal` | عشري |
| `bool` `char` `string` | |
| `object` | أي نوع |
| `var` | استنتاج وقت الترجمة |
| `record` | حامل بيانات |
| `T?` | قيمة nullable |
| `T[]` `List<T>` | مصفوفة/قائمة |

## 3) النصوص

```csharp
string s = "hello";
$"hello {name}"                    // interpolation
$@"C:\temp\{file}"                // verbatim + interpolation
s.Length
s.ToUpper()
s.Contains("ell")
s.Replace("a", "b")
s.Split(',')
s.Trim()
string.Join("-", list)
s[0..3]                            // Range
string.IsNullOrWhiteSpace(s)
```

## 4) التحكم

```csharp
if (x > 0) { } else if (x == 0) { } else { }

for (int i = 0; i < 5; i++) { }
foreach (var item in list) { }
while (cond) { }
do { } while (cond);

switch (x) {
    case 1:
        break;
    case 2 when flag:
        break;
    default:
        break;
}

var label = x switch {
    1 => "one",
    > 10 => "big",
    _ => "other",
};
```

## 5) الدوال واللامبدا

```csharp
static int Add(int a, int b = 0) => a + b;

int Mul(int a, int b) { return a * b; }

void Greet(string name = "guest") { }

Func<int, int> square = x => x * x;
Action<string> log = msg => Console.WriteLine(msg);

// tuples
(string, int) Get() => ("night", 30);
var (name, age) = Get();
```

## 6) الأصناف والخصائص

```csharp
public class Account {
    public string Owner { get; }
    public decimal Balance { get; private set; }

    public Account(string owner, decimal balance = 0) {
        Owner = owner;
        Balance = balance;
    }

    public virtual void Deposit(decimal amount) => Balance += amount;
}

public class Savings : Account {
    public Savings(string owner, decimal balance = 0) : base(owner, balance) { }

    public override void Deposit(decimal amount) =>
        base.Deposit(amount * 1.01m);
}

public record User(string Name, int Age);
```

## 7) الواجهات وGenerics

```csharp
public interface IDescribable {
    string Describe();
}

public class Point : IDescribable {
    public string Describe() => "point";
}

static void PrintAll<T>(IEnumerable<T> items) where T : IDescribable {
    foreach (var i in items) Console.WriteLine(i.Describe());
}
```

## 8) المجموعات وLINQ

```csharp
using System.Linq;
using System.Collections.Generic;

var list = new List<int> { 3, 1, 2 };
list.Add(4);
list.Sort();
list.Remove(1);

var map = new Dictionary<string, int> { ["a"] = 1 };
map["b"] = 2;
map.TryGetValue("a", out var val);

var evens = list.Where(x => x % 2 == 0).Select(x => x * 2).ToList();
var total = list.Sum();
var sorted = list.OrderBy(x => x).ToList();
var lookup = list.ToLookup(x => x % 2);
var anyBig = list.Any(x => x > 3);
var first = list.FirstOrDefault(x => x > 2);
```

## 9) الأخطاء

```csharp
try {
    int.Parse("x");
} catch (FormatException e) {
    Console.Error.WriteLine(e.Message);
} finally {
    // تنظيف
}

throw new InvalidOperationException("bad");
```

### using / IDisposable

```csharp
using var reader = new StreamReader("data.txt");
string line = reader.ReadLine();

// أو
using (var conn = new SqlConnection(cs)) {
    // ...
}
```

## 10) async / await

```csharp
async Task<string> LoadAsync(string url) {
    using var http = new HttpClient();
    var res = await http.GetAsync(url);
    res.EnsureSuccessStatusCode();
    return await res.Content.ReadAsStringAsync();
}

try {
    var text = await LoadAsync("https://example.com");
} catch (HttpRequestException e) {
    Console.WriteLine(e.Message);
}
```

> لا تستخدم `async void` إلا في معالجات الأحداث.

## 11) الملفات وJSON

```csharp
using System.IO;
using System.Text.Json;

string text = File.ReadAllText("data.txt");
File.WriteAllText("out.txt", "hello\n");
foreach (var line in File.ReadLines("data.txt")) { }

var user = new User("night", 30);
string json = JsonSerializer.Serialize(user);
var back = JsonSerializer.Deserialize<User>(json);
```

## 12) أخطاء شائعة

| الخطأ | الحل |
|---|---|
| `==` للمراجع | `Equals` / `record` |
| `async` بلا `await` | تحذير/فقدان استثناءات |
| `.Result` / `.Wait()` | `await` |
| `decimal` مقابل `double` | `decimal` للمال |
| قائمة للقراءة فقط | `IReadOnlyList<T>` |
| نسيان `using` | `IDisposable` |
| LINQ داخل حلقة ثقيلة | `ToList()` مرة واحدة |
| `null` بلا فحص | `?.` و`??` |

## 13) أوامر

```bash
dotnet new console -n app
dotnet add package Newtonsoft.Json
dotnet run
dotnet build -c Release
dotnet publish -c Release -r linux-x64 --self-contained
dotnet format
```
