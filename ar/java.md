# Java — Cheat Sheet

> Java 17/21 LTS · JDK.

## 1) الترجمة والتشغيل

```bash
javac Main.java
java Main
java Main.java              # تشغيل مباشر (11+)
javac -d out src/**/*.java
```

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("hello");
    }
}
```

> اسم الملف العام يجب أن يطابق اسم الصنف العام.

## 2) الأنواع

```java
int n = 42;               // 32-bit
long big = 9_000_000_000L;
double d = 3.14;
float f = 3.14f;
boolean ok = true;
char c = 'A';
byte b = 127;
short s = 32000;

var list = new ArrayList<String>();   // استنتاج (10+)

String name = "night";                 // مرجع لا تعديل فيه
String s = """
    نص متعدد الأسطر
    """;                               // text block (15+)
```

| النوع | ملاحظة |
|---|---|
| `int` `long` | صحيح |
| `double` `float` | عشري |
| `boolean` | منطقي |
| `char` | UTF-16 |
| `String` | نص ثابت |
| `Integer` `Long`… | أغلفة (nullable) |
| `record` | حامل بيانات مختصر |

## 3) النصوص

```java
"abc".length()
"abc".toUpperCase()
"abc".contains("b")
"abc".substring(1, 3)
"abc".split(",")
"abc".strip()
String.format("%s-%d", "id", 7)
"a,b".replace(",", "-")
String.join("-", List.of("a", "b"))
"abc".charAt(0)
"abc".equals("abc")        // استخدم equals لا ==
```

## 4) التحكم

```java
if (x > 0) { } else if (x == 0) { } else { }

for (int i = 0; i < 5; i++) { }
for (int x : array) { }

while (cond) { }
do { } while (cond);

switch (day) {
    case MONDAY, TUESDAY -> System.out.println("early");
    case FRIDAY -> System.out.println("late");
    default -> System.out.println("other");
}
```

### switch expression (14+)

```java
int len = switch (word) {
    case "a" -> 1;
    case "bb" -> 2;
    default -> word.length();
};
```

## 5) المصفوفات والمجموعات

```java
int[] a = {1, 2, 3};
int[] b = new int[5];
a.length
String[][] grid = new String[3][3];

List<String> list = new ArrayList<>();
list.add("a");
list.get(0);
list.size();
list.remove("a");
list.contains("a");

Map<String, Integer> map = new HashMap<>();
map.put("a", 1);
map.get("a");
map.getOrDefault("b", 0);
map.containsKey("a");
for (var e : map.entrySet()) { }

Set<String> set = new HashSet<>(list);
Deque<Integer> stack = new ArrayDeque<>();
stack.push(1);
stack.pop();
```

## 6) Streams (8+)

```java
import java.util.stream.*;

List<Integer> nums = List.of(1, 2, 3, 4);

List<Integer> evens = nums.stream()
    .filter(n -> n % 2 == 0)
    .map(n -> n * 2)
    .toList();                 // Java 16+

int sum = nums.stream().mapToInt(Integer::intValue).sum();

Map<Boolean, List<Integer>> parts = nums.stream()
    .collect(Collectors.partitioningBy(n -> n > 2));
```

## 7) الأصناف والواجهات

```java
public class Account {
    private double balance;

    public Account(double balance) { this.balance = balance; }
    public double getBalance() { return balance; }
    public void deposit(double amount) { balance += amount; }
}

public class Savings extends Account {
    public Savings(double balance) { super(balance); }

    @Override
    public void deposit(double amount) {
        super.deposit(amount * 1.01);
    }
}
```

```java
public interface Describable {
    String describe();

    default String label() { return "[" + describe() + "]"; }
}

record User(String name, int age) {}       // getters/equals/hashCode تلقائياً
```

### enum

```java
enum Status {
    OK, FAIL;

    boolean ok() { return this == OK; }
}
```

## 8) الاستثناءات

```java
try {
    int n = Integer.parseInt("x");
} catch (NumberFormatException e) {
    System.err.println(e.getMessage());
} catch (Exception e) {
    e.printStackTrace();
} finally {
    // دائماً
}

// try-with-resources
try (var br = new BufferedReader(new FileReader("f.txt"))) {
    String line = br.readLine();
}

throw new IllegalArgumentException("bad");
```

| النوع | النوع |
|---|---|
| `IOException` | مُتحقَّق (checked) |
| `NumberFormatException` | غير مُتحقَّق (RuntimeException) |
| `IllegalArgumentException` | خطأ استدعاء |

## 9) الملفات

```java
import java.nio.file.*;

String text = Files.readString(Path.of("data.txt"));
Files.writeString(Path.of("out.txt"), "hello\n");

for (String line : Files.readAllLines(Path.of("data.txt"))) {
    System.out.println(line);
}

Files.list(Path.of(".")).forEach(System.out::println);
```

## 10) الخيوط والتزامن

```java
Thread t = new Thread(() -> System.out.println("worker"));
t.start();
t.join();

// Executor
var pool = java.util.concurrent.Executors.newFixedThreadPool(4);
var future = pool.submit(() -> 42);
int value = future.get();
pool.shutdown();
```

## 11) أخطاء شائعة

| الخطأ | الحل |
|---|---|
| `==` للنصوص | `.equals()` |
| تعديل قائمة أثناء المرور | `Iterator.remove` أو نسخة |
| `int / int` يفقد الكسر | `(double) a / b` |
| `NullPointerException` | فحص null / `Optional` |
| `HashMap` في حلقة | `entrySet()` |
| نسيان `equals`/`hashCode` | استخدم `record` |
| `Array` مقابل `List` | `List.of` / `Arrays.asList` |
| `Stack` القديمة | `ArrayDeque` |

## 12) أدوات

```bash
javac -Xlint:all Main.java
jshell
mvn test
gradle build
java -jar app.jar
```

### Maven (pom.xml) مختصر

```xml
<dependency>
  <groupId>com.google.guava</groupId>
  <artifactId>guava</artifactId>
  <version>33.0.0-jre</version>
</dependency>
```
