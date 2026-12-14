# Java — Cheat Sheet

> JDK 17/21 LTS · language, standard library, concurrency, build, testing, and production operations in one file.

## 1) Overview

- **Paradigm:** class-based object-oriented, with functional features (lambdas, streams) since Java 8.
- **Typing:** static, strong, nominal; generics are erased at runtime.
- **Execution:** source → bytecode (`.class`) → JVM. HotSpot interprets first, then JIT-compiles hot paths (C1/C2).
- **Memory:** objects live on the heap and are reclaimed by a tracing GC; primitives and references live in stack frames, fields, or arrays.
- **Portability:** one bytecode runs on any JVM; `--release` pins the API level.
- **Error model:** checked exceptions are part of the method signature; unchecked exceptions signal programming errors.
- **Versions:** 8, 11, 17, 21 and 25 are LTS. This sheet targets **17** and **21**; features are marked with the version that introduced them.
- **Typical uses:** backend services, APIs, big-data pipelines (Hadoop/Spark), Android (ART, not the JVM), tooling, financial systems.

## 2) Install and Toolchain

```bash
# install (pick one)
sdk install java 21.0.5-tem       # SDKMAN
sudo apt install openjdk-21-jdk   # Debian/Ubuntu
brew install openjdk@21           # macOS
winget install EclipseAdoptium.Temurin.21.JDK

java -version                     # runtime
javac -version                    # compiler
echo "$JAVA_HOME"
```

A **JDK** contains the compiler and tools; a **JRE** only runs programs. Set `JAVA_HOME` and put `$JAVA_HOME/bin` on `PATH`.

### Compile, run, package

```bash
javac Main.java
java Main

java Main.java                          # single-file source launcher (11+)
javac --release 21 -d out $(find src -name '*.java')
java -cp out com.example.Main

javac -Xlint:all -Werror Main.java      # all warnings, fail on warning
javadoc -d docs -sourcepath src com.example
jshell                                   # REPL
```

```bash
# executable JAR
jar --create --file app.jar --main-class com.example.Main -C out .
java -jar app.jar
jar --list --file app.jar
jar --describe-module --file app.jar

# custom runtime and native installer
jlink --add-modules java.base,java.net.http --output runtime
jpackage --type app-image --input out --main-jar app.jar --name App
```

### Classpath vs module path

| Concept | Flag | Notes |
|---|---|---|
| Classpath | `-cp` / `-classpath` | Flat search path of directories and JARs; no boundaries. |
| Module path | `--module-path` / `-p` | JPMS modules (Java 9+); explicit `requires`/`exports`. |
| Run module | `--module` / `-m` | `-m com.example.app/com.example.Main`. |
| Unnamed module | classpath | Everything on the classpath is one unnamed module. |

```java
// src/com.example.app/module-info.java
module com.example.app {
    requires java.net.http;
    requires transitive com.example.core;   // re-export to dependents
    exports com.example.api;
    opens com.example.model to com.fasterxml.jackson.databind;
    uses com.example.spi.Plugin;
    provides com.example.spi.Plugin with com.example.impl.HelloPlugin;
}
```

```bash
javac -d mods --module-source-path src $(find src -name '*.java')
java --module-path mods -m com.example.app/com.example.Main
jdeps --module-path mods --print-module-deps app.jar
```

### Maven and Gradle commands

```bash
mvn clean verify                 # lifecycle through integration checks
mvn test
mvn -Dtest=UserServiceTest test
mvn -DskipTests package
mvn dependency:tree
mvn -pl service -am package      # one module plus its dependencies
mvn versions:display-dependency-updates

./gradlew build
./gradlew test --tests '*UserServiceTest'
./gradlew dependencies
./gradlew dependencyInsight --dependency guava
./gradlew installDist
./gradlew clean test
```

### JUnit 5 on the command line

```bash
# JUnit Platform Console Launcher
java -jar junit-platform-console-standalone.jar \
  --class-path out --scan-class-path
```

## 3) Program Structure, Entry Point, Comments, Keywords

```java
package com.example.app;                 // first statement

import java.util.List;                   // explicit import
import java.util.concurrent.*;           // wildcard (avoid in large codebases)

/** Javadoc for the type. */
public final class Main {
    static final String APP = "demo";    // constant

    static {                             // static initializer, runs once
        System.out.println("loading");
    }

    public static void main(String[] args) {
        System.out.println("hello " + APP);
    }
}
```

- One `public` top-level type per file; the file name must match it (`Main.java`).
- `main` signature: `public static void main(String[] args)`; since 21, instance `void main()` is preview (final in 25) — use the classic form for production.
- Initialization order: static fields/blocks (superclass first) → instance fields/blocks → constructor body.
- Comments: `// line`, `/* block */`, `/** Javadoc */` with `@param`, `@return`, `@throws`, `@since`, `@see`, `{@code ...}`.
- Identifiers: Unicode letters, digits, `_`, `$`; cannot start with a digit; case-sensitive; `$` is legal but reserved by convention for generated code.
- Naming: `UpperCamelCase` types, `lowerCamelCase` methods/fields, `UPPER_SNAKE_CASE` constants, packages all lowercase, no hyphens.

### Reserved keywords

`abstract assert boolean break byte case catch char class const continue default do double else enum extends final finally float for goto if implements import instanceof int interface long native new package private protected public return short static strictfp super switch synchronized this throw throws transient try void volatile while _`

Contextual keywords (not reserved): `var`, `record`, `sealed`, `permits`, `non-sealed`, `yield`, `when`, `module`, `open`, `requires`, `exports`, `opens`, `uses`, `provides`, `with`, `transitive`, `to`.

## 4) Types and Literals

| Primitive | Size | Range / value | Default | Wrapper |
|---|---|---|---|---|
| `byte` | 8-bit | −128 … 127 | `0` | `Byte` |
| `short` | 16-bit | −32,768 … 32,767 | `0` | `Short` |
| `int` | 32-bit | −2³¹ … 2³¹−1 | `0` | `Integer` |
| `long` | 64-bit | −2⁶³ … 2⁶³−1 | `0L` | `Long` |
| `float` | 32-bit | IEEE 754 single | `0.0f` | `Float` |
| `double` | 64-bit | IEEE 754 double | `0.0d` | `Double` |
| `char` | 16-bit | `\u0000` … `\uffff` (UTF-16 unit) | `'\u0000'` | `Character` |
| `boolean` | JVM-dependent | `true` / `false` | `false` | `Boolean` |

```java
int dec = 1_000_000;
int hex = 0xFF_EC_DE_5E;
int bin = 0b1010_1010;
int oct = 0755;                 // octal, avoid
long big = 9_000_000_000L;
float f = 3.14f;
double d = 3.14e-2;
char c = 'A';
char esc = '\n';
boolean ok = true;

String s = "text";              // string literal, interned
String block = """
        line one
        line two
        """;                    // text block (15+), incidental indent stripped
```

```java
var list = new ArrayList<String>();   // local inference (10+); type fixed at compile time
final var name = "night";             // final var is allowed

Object o = "hello";
if (o instanceof String str && !str.isBlank()) {   // pattern matching (16+)
    System.out.println(str.length());
}
```

### Wrappers, boxing, conversion

```java
Integer boxed = 42;             // autoboxing via Integer.valueOf
int unboxed = boxed;            // unboxing, NPE if null
Integer a = 127, b = 127;
System.out.println(a == b);     // true  — cached -128..127
Integer x = 128, y = 128;
System.out.println(x == y);     // false — different objects; use equals

int n = Integer.parseInt("42");
String t = Integer.toString(42);
double p = Double.parseDouble("3.5");
int truncated = (int) 399.9;    // 399, narrowing truncates
long widened = n;               // widening is implicit
int overflow = Integer.MAX_VALUE + 1;          // wraps to MIN_VALUE
int safe = Math.addExact(Integer.MAX_VALUE, 1); // ArithmeticException
```

| Goal | Idiom |
|---|---|
| String → int | `Integer.parseInt(s)` |
| String → Integer | `Integer.valueOf(s)` |
| int → String | `Integer.toString(n)` / `String.valueOf(n)` |
| double → int | `(int) d` (truncates) / `Math.round(d)` |
| Number → primitive | `n.intValue()`, `n.doubleValue()` |
| Check overflow | `Math.addExact`, `multiplyExact`, `toIntExact` |

Arrays are objects: `int[] a = new int[3]`, `a.length` is a field, indexing is bounds-checked (`ArrayIndexOutOfBoundsException`). Arrays are covariant (`Object[] oa = new String[1]`), which can throw `ArrayStoreException` at runtime.

### Records (16+)

```java
public record User(String name, int age) {
    public User {                                  // compact constructor
        if (age < 0) throw new IllegalArgumentException("age < 0");
        name = name.strip();
    }

    public boolean adult() { return age >= 18; }   // extra method
}
```

Records are implicitly `final`, extend `java.lang.Record`, and generate a canonical constructor, accessors (`name()`, `age()`), `equals`, `hashCode`, and `toString`. No additional instance fields; static members and interfaces are allowed.

### Sealed types (17+)

```java
public sealed interface Shape permits Circle, Square, Triangle {}
public record Circle(double radius) implements Shape {}
public record Square(double side) implements Shape {}
public final class Triangle implements Shape {
    public double base, height;
    public Triangle(double base, double height) {
        this.base = base;
        this.height = height;
    }
}

static double area(Shape s) {
    return switch (s) {                    // exhaustive without default (21)
        case Circle c -> Math.PI * c.radius() * c.radius();
        case Square q -> q.side() * q.side();
        case Triangle t -> 0.5 * t.base * t.height;
    };
}
```

Every permitted subtype must be `final`, `sealed`, or `non-sealed`, and must be in the same package/module.

### Enums with state and behavior

```java
public enum Planet {
    MERCURY(3.303e+23, 2.4397e6),
    EARTH(5.976e+24, 6.37814e6);

    private final double mass;
    private final double radius;

    Planet(double mass, double radius) {       // enum constructors are private
        this.mass = mass;
        this.radius = radius;
    }

    double surfaceGravity() {
        return 6.67430e-11 * mass / (radius * radius);
    }
}

enum Op {
    ADD { public int apply(int a, int b) { return a + b; } },
    MUL { public int apply(int a, int b) { return a * b; } };
    public abstract int apply(int a, int b);
}
```

`values()`, `valueOf(String)`, `name()`, `ordinal()`; use `EnumSet`/`EnumMap` for performance; `switch` over an enum is exhaustive-checked.

## 5) Variables, Constants, Scope, Lifetime

```java
int local = 1;                       // local variable, must be initialized
final int ANSWER = 42;               // final local, assign once
static final double PI = 3.14159;    // class constant
private int instanceField;           // default 0, lives with the object
private static int counter;          // shared by all instances

{
    int scoped = 2;                  // block scope ends here
}
// scoped is not visible
```

- `final` means the reference cannot change, not that the object is immutable.
- Fields get default values; locals do not (compile error if read before assignment).
- `static` members belong to the class, not an instance; access via `ClassName.member`.
- Shadowing: a local can shadow a field; use `this.field` to reach the field.
- Lifetime: locals live until the block exits; objects live until unreachable (GC); `static` lives for the class loader.
- `var` cannot be used for fields, parameters, or return types, and needs an initializer.

## 6) Operators and Precedence

```java
int a = 7, b = 2;
a + b; a - b; a * b; a / b;    // 3 — integer division truncates toward zero
a % b;                          // 1
-a;                             // unary minus
a++; ++a; a--; --a;             // postfix vs prefix

boolean t = a > b && b != 0;    // short-circuit
boolean u = a > b & b != 0;     // evaluates both sides
boolean v = !t;

int bits = 0b1010;
bits & 0b0110;                  // 0b0010
bits | 0b0110;                  // 0b1110
bits ^ 0b0110;                  // 0b1100
~bits;                          // complement
bits << 1; bits >> 1; bits >>> 1;   // >>> is unsigned shift

int max = a > b ? a : b;        // ternary
a += 3; a -= 1; a *= 2; a /= 2; a %= 2;
a &= 1; a |= 2; a ^= 3; a <<= 1; a >>= 1; a >>>= 1;
```

- Shift distance is masked: `x << 32` equals `x` for `int`; use `long` for wide shifts.
- Compound assignments perform an implicit narrowing cast: `byte b = 1; b += 1;` compiles.
- `==` compares primitives by value and references by identity; use `equals` for object value equality.
- `Objects.equals(a, b)` is null-safe; `Objects.hash(...)`, `Objects.requireNonNull(x, "msg")`.
- `instanceof` returns `false` for `null`.
- `%` keeps the sign of the dividend: `-7 % 3 == -1`; use `Math.floorMod` for non-negative results.

| Precedence (high → low) | Operators |
|---|---|
| Postfix | `expr++` `expr--` `()` `[]` `.` |
| Unary | `++` `--` `+` `-` `!` `~` `(type)` |
| Multiplicative | `*` `/` `%` |
| Additive | `+` `-` |
| Shift | `<<` `>>` `>>>` |
| Relational | `<` `>` `<=` `>=` `instanceof` |
| Equality | `==` `!=` |
| Bitwise AND / XOR / OR | `&` `^` `|` |
| Logical AND / OR | `&&` `||` |
| Ternary | `? :` |
| Assignment | `=` `+=` `-=` `*=` `/=` `%=` `&=` `|=` `^=` `<<=` `>>=` `>>>=` |

## 7) Strings and Text

```java
String s = "night";
int len = s.length();
char first = s.charAt(0);
String sub = s.substring(1, 3);          // end exclusive
boolean has = s.contains("ig");
int idx = s.indexOf('g');
String up = s.toUpperCase(Locale.ROOT);
String trimmed = "  x  ".strip();        // Unicode-aware (11+)
boolean blank = "   ".isBlank();         // true (11+)
String repeated = "ab".repeat(3);        // "ababab" (11+)
String joined = String.join("-", List.of("a", "b"));
String[] parts = "a,b,,c".split(",", -1); // keep trailing empties
String replaced = "a1b2".replaceAll("\\d", "#");
String formatted = "%s=%d".formatted("n", 7);   // 15+
String msg = String.format(Locale.ROOT, "%s=%d", "n", 7);
```

| Format | Meaning |
|---|---|
| `%s` | string / `toString` |
| `%d` | integer |
| `%f` | decimal, `%.2f` for 2 places |
| `%x` / `%o` | hex / octal |
| `%b` | boolean |
| `%c` | char |
| `%n` | platform line separator |
| `%10s` / `%-10s` | width / left align |

### Text blocks (15+)

```java
String json = """
        {
          "name": "night",
          "active": true
        }
        """;
```

The closing `"""` controls the common indent. Use `\s` to keep a trailing space and a trailing `\` to join lines without a newline.

### StringBuilder

```java
StringBuilder sb = new StringBuilder(64);
sb.append("id=").append(7).append('\n');
sb.insert(0, "> ");
sb.deleteCharAt(sb.length() - 1);
sb.reverse();
String out = sb.toString();
```

`String` is immutable — concatenation in a loop is O(n²). Use `StringBuilder` (not thread-safe) or `StringBuffer` (synchronized, rarely needed).

### Unicode

- `String` is UTF-16; `length()` counts code units, not code points. An emoji outside the BMP has length 2.
- `codePointAt`, `codePointCount`, `offsetByCodePoints` handle code points; `Character.charCount(cp)` gives the width.
- Encode/decode explicitly: `s.getBytes(StandardCharsets.UTF_8)` and `new String(bytes, StandardCharsets.UTF_8)`.
- Normalize with `java.text.Normalizer` (`NFKC`) before comparing user input.

### Regex basics

```java
Pattern p = Pattern.compile("(?<user>[a-z]+)@(?<domain>[a-z.]+)");
Matcher m = p.matcher("night@example.com");
if (m.matches()) {
    System.out.println(m.group("user") + " at " + m.group("domain"));
}
boolean found = Pattern.compile("\\d+").matcher("a12").find();
String onlyDigits = "a1b2".replaceAll("[^0-9]", "");
```

| Token | Meaning |
|---|---|
| `.` | any char except newline |
| `\d` `\w` `\s` | digit, word, whitespace |
| `+` `*` `?` `{n,m}` | quantifiers |
| `[]` `[^]` | class / negated class |
| `()` `(?<name>...)` | group / named group |
| `^` `$` | anchors |
| `|` | alternation |
| `\b` | word boundary |
| `Pattern.quote(s)` | literal escape |

Regex is powerful but costly; precompile `Pattern` when used in loops. `String.split` takes a regex, not a literal — escape `.` as `\\.`.

## 8) Arrays and Collections

```java
int[] a = {1, 2, 3};
int[] b = new int[5];
int n = a.length;
int[] copy = Arrays.copyOf(a, 5);
int[] slice = Arrays.copyOfRange(a, 1, 3);
Arrays.sort(a);
int pos = Arrays.binarySearch(a, 2);      // array must be sorted
Arrays.fill(b, 7);
String grid = Arrays.deepToString(new int[][]{{1}, {2}});

List<String> list = new ArrayList<>();
list.add("a");
String first = list.get(0);
list.set(0, "b");
list.remove("b");                         // by value
list.remove(0);                           // by index
boolean contains = list.contains("a");
int size = list.size();

Map<String, Integer> map = new HashMap<>();
map.put("a", 1);
map.putIfAbsent("b", 2);
map.computeIfAbsent("c", k -> 0);
map.merge("a", 10, Integer::sum);
int v = map.getOrDefault("z", 0);
for (Map.Entry<String, Integer> e : map.entrySet()) {
    System.out.println(e.getKey() + "=" + e.getValue());
}
```

### Implementations

| Interface | Implementations | Ordering | Notes |
|---|---|---|---|
| `List` | `ArrayList` | insertion | O(1) index, amortized O(1) append |
| | `LinkedList` | insertion | O(1) ends, O(n) index; also `Deque` |
| | `CopyOnWriteArrayList` | insertion | thread-safe, expensive writes |
| `Set` | `HashSet` | none | O(1) average |
| | `LinkedHashSet` | insertion | predictable iteration |
| | `TreeSet` | sorted | O(log n), `NavigableSet` |
| | `EnumSet` | enum order | bit-vector, very fast |
| `Map` | `HashMap` | none | O(1) average, one `null` key |
| | `LinkedHashMap` | insertion/access | LRU with `removeEldestEntry` |
| | `TreeMap` | sorted by key | O(log n), `NavigableMap` |
| | `EnumMap` | enum order | array-backed |
| | `ConcurrentHashMap` | none | thread-safe, no `null` keys/values |
| `Queue`/`Deque` | `ArrayDeque` | FIFO/LIFO | no `null`, preferred stack/queue |
| | `PriorityQueue` | heap order | O(log n) add/poll, O(1) peek |
| | `LinkedBlockingQueue` | FIFO | optional capacity, blocking |

**Complexity:** `ArrayList` get O(1), add-at-end amortized O(1), insert/remove middle O(n). `HashMap`/`HashSet` O(1) average, O(n) worst case (collisions). `TreeMap`/`TreeSet` O(log n). `ArrayDeque` O(1) at both ends.

### Immutable factories (9+)

```java
List<String> l = List.of("a", "b");           // immutable, null-hostile
Set<Integer> s = Set.of(1, 2, 3);             // iteration order unspecified
Map<String, Integer> m = Map.of("a", 1, "b", 2);
Map<String, Integer> m2 = Map.ofEntries(
    Map.entry("a", 1),
    Map.entry("b", 2));
List<String> copy = List.copyOf(mutableList); // defensive copy (10+)
```

### Views and utilities

```java
List<Integer> nums = new ArrayList<>(List.of(3, 1, 2));
Collections.sort(nums);
Collections.reverse(nums);
Collections.shuffle(nums);
Collections.swap(nums, 0, 1);
int freq = Collections.frequency(nums, 1);
int max = Collections.max(nums);
List<Integer> ro = Collections.unmodifiableList(nums);   // view, still backed
List<Integer> fixed = Arrays.asList(1, 2, 3);            // fixed size, backed
List<Integer> growable = new ArrayList<>(fixed);
```

`Arrays.asList` and `List.of` differ: the first is fixed-size but allows `set`, the second is fully immutable and rejects `null`.

### Iteration and mutation

```java
for (String s : list) { }                 // ConcurrentModificationException if structurally modified
for (Iterator<String> it = list.iterator(); it.hasNext(); ) {
    if (it.next().isBlank()) it.remove(); // safe removal
}
list.removeIf(String::isBlank);           // preferred (8+)
map.forEach((k, v) -> System.out.println(k + "=" + v));
```

### Comparable and Comparator

```java
record Person(String name, int age) implements Comparable<Person> {
    @Override
    public int compareTo(Person other) {
        return Integer.compare(age, other.age);
    }
}

Comparator<Person> byName = Comparator
    .comparing(Person::name)
    .thenComparingInt(Person::age)
    .reversed();

people.sort(byName);
people.sort(Comparator.nullsFirst(Comparator.naturalOrder()));
```

`compareTo`/`compare` return negative, zero, or positive; consistency with `equals` is strongly recommended for sorted collections.

## 9) Control Flow and Pattern Matching

```java
if (x > 0) {
    // ...
} else if (x == 0) {
    // ...
} else {
    // ...
}

for (int i = 0; i < 10; i++) { }
for (String s : list) { }

while (condition) { }
do { } while (condition);

outer:
for (int i = 0; i < 3; i++) {
    for (int j = 0; j < 3; j++) {
        if (j == 1) continue outer;
        if (i == 2) break outer;
    }
}
```

```java
switch (day) {                       // statement, colon form falls through
    case MONDAY:
    case TUESDAY:
        System.out.println("early");
        break;
    default:
        System.out.println("other");
}

switch (day) {                       // arrow form, no fallthrough (14+)
    case MONDAY, TUESDAY -> System.out.println("early");
    case FRIDAY -> System.out.println("late");
    default -> System.out.println("other");
}

int len = switch (word) {            // switch expression, must be exhaustive
    case "a" -> 1;
    case "bb" -> 2;
    default -> {
        int n = word.length();
        yield n;                     // yield returns from a block
    }
};
```

### Pattern matching

```java
sealed interface Event permits Login, Logout, Purchase {}
record Login(String user) implements Event {}
record Logout(String user) implements Event {}
record Purchase(String user, long cents) implements Event {}

static String describe(Event e) {
    return switch (e) {
        case Login(String u) -> "login " + u;                  // record pattern (21)
        case Logout(String u) when u.isBlank() -> "logout ?";  // guard (21)
        case Logout(String u) -> "logout " + u;
        case Purchase(String u, long c) -> u + " paid " + c;
    };
}
```

```java
static String kind(Object o) {
    return switch (o) {
        case null -> "null";                    // null case (21)
        case Integer i when i < 0 -> "negative";
        case Integer i -> "int " + i;
        case String s -> "string " + s.length();
        default -> "other";
    };
}
```

- Type patterns: `if (o instanceof String s)` (16+).
- Switch patterns and `when` guards are final in 21; without them, use `if` chains or a visitor.
- `default` is still required unless the selector type is an enum or sealed hierarchy.
- `assert cond : "message";` is disabled unless `-ea`; never use it for validation.

## 10) Functions, Lambdas, Method References, Optional

```java
static int add(int a, int b) { return a + b; }        // static
int instanceMethod() { return 1; }                     // instance
static int sum(int... xs) {                            // varargs
    int total = 0;
    for (int x : xs) total += x;
    return total;
}
```

Java is **pass-by-value**: primitives are copied; object references are copied, so the callee can mutate the object but cannot reassign the caller's variable.

```java
@FunctionalInterface
interface Transformer {
    String apply(String input);
}

Transformer upper = s -> s.toUpperCase(Locale.ROOT);
Transformer trim = String::strip;          // unbound instance method ref
Transformer exclaim = s -> s + "!";

Function<String, Integer> len = String::length;       // arbitrary object
Supplier<List<String>> factory = ArrayList::new;      // constructor ref
BiFunction<Integer, Integer, Integer> plus = Integer::sum;
Predicate<String> empty = String::isEmpty;
Consumer<String> print = System.out::println;
```

| Interface | Signature | Use |
|---|---|---|
| `Function<T,R>` | `R apply(T)` | transform |
| `BiFunction<T,U,R>` | `R apply(T,U)` | two-arg transform |
| `UnaryOperator<T>` | `T apply(T)` | same-type transform |
| `BinaryOperator<T>` | `T apply(T,T)` | reduce/merge |
| `Supplier<T>` | `T get()` | lazy factory |
| `Consumer<T>` | `void accept(T)` | side effect |
| `Predicate<T>` | `boolean test(T)` | filter |
| `Runnable` | `void run()` | task without result |
| `Callable<V>` | `V call() throws Exception` | task with result |

Lambdas capture **effectively final** locals; mutating a local inside a lambda is a compile error. Use a field, array, or `AtomicInteger` when mutation is required.

### Optional

```java
Optional<User> user = repository.findById(7L);

String name = user.map(User::name).orElse("anonymous");
String upper = user.map(User::name).map(String::toUpperCase).orElseThrow();
user.ifPresent(u -> System.out.println(u.name()));
user.ifPresentOrElse(this::show, () -> System.out.println("missing"));
Optional<String> city = user.flatMap(User::city);   // avoid Optional<Optional<T>>
List<User> present = users.stream().flatMap(Optional::stream).toList();
```

| Method | Behavior |
|---|---|
| `Optional.of(x)` | non-null, throws on null |
| `Optional.ofNullable(x)` | empty on null |
| `Optional.empty()` | empty |
| `map` / `flatMap` / `filter` | transform |
| `orElse(x)` / `orElseGet(s)` | fallback, eager vs lazy |
| `orElseThrow()` | throws `NoSuchElementException` |
| `ifPresent` / `ifPresentOrElse` | side effect |
| `stream()` | 0 or 1 element (9+) |

Use `Optional` for return types that may have no value. Do not use it for fields, parameters, or collections; do not call `get()` without checking; prefer `orElseThrow` at boundaries.

## 11) Packages, Modules, Imports, Visibility

```java
package com.example.service;

import java.util.List;
import java.util.Map;
import static java.util.Objects.requireNonNull;
```

- Package names are lowercase reverse-DNS: `com.example.service`.
- Directory layout mirrors the package: `src/main/java/com/example/service/UserService.java`.
- `import java.util.*;` imports types, not subpackages; `java.lang` is implicit.
- Static import brings members: `import static java.lang.Math.PI;`.
- A type in another package needs `public` (or package-private access within the same package).
- JAR: `jar --create --file lib.jar -C out .`; inspect with `jar --list`.
- JPMS directives: `requires`, `requires transitive`, `exports`, `exports ... to`, `opens`, `opens ... to`, `uses`, `provides ... with`.
- Split packages are forbidden in the module path; the classpath has no such restriction.
- Use `jdeps` to find dependencies and JDK-internal usage.

### Access modifiers

| Modifier | Same class | Same package | Subclass (other package) | World |
|---|---|---|---|---|
| `private` | yes | no | no | no |
| package-private (none) | yes | yes | no | no |
| `protected` | yes | yes | yes (via inheritance) | no |
| `public` | yes | yes | yes | yes |

Top-level classes can only be `public` or package-private. `protected` also grants package access.

## 12) OOP: Classes, Interfaces, Records

```java
public class Account {
    private double balance;                        // encapsulate state

    public Account() { this(0); }                  // constructor chaining
    public Account(double balance) { this.balance = balance; }

    public double getBalance() { return balance; }
    public void deposit(double amount) { balance += amount; }
    protected void onDeposit(double amount) { }
    public Account copy() { return new Account(balance); }
}

public class Savings extends Account {
    private final double rate;

    public Savings(double balance, double rate) {
        super(balance);                            // super(...) must run first
        this.rate = rate;
    }

    @Override
    public void deposit(double amount) {
        super.deposit(amount * (1 + rate));
        onDeposit(amount);
    }

    @Override
    public Savings copy() { return new Savings(getBalance(), rate); } // covariant return
}
```

### Overloading vs overriding

| | Overloading | Overriding |
|---|---|---|
| Where | Same class (or visible inherited) | Subclass redefines superclass method |
| Signature | Same name, different parameter list | Same name and parameter types |
| Return type | May differ arbitrarily | Same or a covariant subtype |
| Dispatch | Compile-time (static) | Runtime (dynamic, virtual dispatch) |
| Access | Any | Cannot be more restrictive |
| Exceptions | Any | Only same/narrower checked exceptions |
| Applies to | Methods, constructors | Instance methods only; not `static`, `private`, `final` |

Always annotate overrides with `@Override`; the compiler then rejects typos. Constructors are not inherited, but the first statement of every constructor is `this(...)` or `super(...)` (implicit `super()` when absent). Static methods are hidden, not overridden; fields are hidden, not polymorphic.

### equals, hashCode, toString contracts

```java
public final class Money {
    private final long cents;
    private final String currency;

    public Money(long cents, String currency) {
        this.cents = cents;
        this.currency = Objects.requireNonNull(currency);
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Money m)) return false;
        return cents == m.cents && currency.equals(m.currency);
    }

    @Override
    public int hashCode() { return Objects.hash(cents, currency); }

    @Override
    public String toString() { return cents + " " + currency; }
}
```

- `equals`: reflexive, symmetric, transitive, consistent, and `x.equals(null) == false`.
- `hashCode`: equal objects must have equal hash codes; keep it consistent with the fields used in `equals` (or return a constant — correct but slow).
- Use `getClass()` instead of `instanceof` in `equals` when subclasses may add state; `instanceof` supports subclass equality and is standard for final/value classes.
- `toString` should be human-readable and never throw; avoid logging secrets.
- Records and enums already implement all three correctly; `record` compares all components.

### Immutability and composition

```java
public final class Period {                       // final class: no subclassing
    private final LocalDate start;
    private final LocalDate end;
    private final List<String> tags;

    public Period(LocalDate start, LocalDate end, List<String> tags) {
        this.start = start;
        this.end = end;
        this.tags = List.copyOf(tags);            // defensive, unmodifiable copy
    }

    public List<String> tags() { return tags; }   // no mutable field escapes
    public Period withEnd(LocalDate newEnd) { return new Period(start, newEnd, tags); }
}
```

Make classes `final`, fields `private final`, defensively copy mutable inputs/outputs, and return new instances from "mutators". Favor **composition** ("has-a": a service holds a repository) over deep inheritance ("is-a"); inheritance couples you to superclass internals.

**Polymorphism:** a supertype reference calls the subclass override at runtime. Design to interfaces (`List`, `Map`, `Shape`), program against contracts, and use `sealed` hierarchies with exhaustive `switch` for closed sets of types (see section 4).

### Interfaces vs abstract classes

```java
public interface Describable {
    String describe();                                             // public abstract

    default String label() { return "[" + helper() + "]"; }        // default (8+)
    static Describable of(String text) { return () -> text; }      // static (8+)
    private String helper() { return describe().strip(); }         // private (9+)
}

public abstract class Repository<T> {
    public abstract Optional<T> find(long id);                     // subclass must implement
    public void saveAll(List<T> items) { items.forEach(this::save); } // shared code
    protected abstract void save(T item);
}
```

| Aspect | Interface | Abstract class |
|---|---|---|
| State | Constants only (`public static final`) | Instance fields allowed |
| Constructors | None | Yes |
| Multiple inheritance | A class can implement many | Single superclass |
| Method bodies | Abstract, default, static, private | Abstract or concrete |
| Access | Members are public (private helpers allowed) | Any access level |
| When | Capability / contract | Shared state and partial implementation |

Annotate single-abstract-method interfaces with `@FunctionalInterface` so lambdas can implement them.

### Nested, inner, local, and anonymous classes

```java
public class Outer {
    private int x = 1;

    static class Nested { }                          // no enclosing instance

    class Inner {
        int read() { return x; }                     // captures Outer.this
    }

    Runnable local() {
        class Local implements Runnable {            // local class
            @Override public void run() { System.out.println(Outer.this.x); }
        }
        return new Local();
    }

    Runnable anonymous() {
        return new Runnable() {                      // anonymous class
            @Override public void run() { System.out.println(x); }
        };
    }
}
```

- **Static nested** classes behave like top-level classes namespaced under `Outer`; prefer them.
- **Inner** classes hold a hidden reference to the enclosing instance (`Outer.this`), which can keep the outer object alive.
- **Local** classes are declared inside a method; **anonymous** classes are one-shot subclasses. Both capture effectively final locals.
- From Java 16 a lambda is the idiomatic replacement for a single-method anonymous class.

## 13) Generics

```java
public final class Box<T> {
    private final T value;
    public Box(T value) { this.value = value; }
    public T get() { return value; }
    public <R> Box<R> map(Function<? super T, ? extends R> f) {
        return new Box<>(f.apply(value));
    }
}

record Pair<A, B>(A first, B second) {}          // generic record

static <T extends Comparable<? super T>> T max(List<? extends T> xs) {
    T best = xs.get(0);
    for (T x : xs) if (x.compareTo(best) > 0) best = x;
    return best;
}

static double sum(List<? extends Number> xs) {   // producer: read Numbers
    double total = 0;
    for (Number n : xs) total += n.doubleValue();
    return total;
}

static void addInts(List<? super Integer> sink) { // consumer: write Integers
    sink.add(1);
}

static <T extends Number & Comparable<T>> T clamp(T value, T lo, T hi) { // multiple bounds
    if (value.compareTo(lo) < 0) return lo;
    if (value.compareTo(hi) > 0) return hi;
    return value;
}
```

- **Type parameters:** `<T>` on classes, interfaces, records, and methods; the diamond `new ArrayList<>()` infers arguments.
- **Bounded:** `<T extends Number>`; multiple bounds use `&` with at most one class first.
- **Wildcards:** `? extends T` is a read-only *producer*, `? super T` is a write-only *consumer*. **PECS**: Producer Extends, Consumer Super.
- **Invariance:** `List<Integer>` is not a `List<Number>`; use `List<? extends Number>` to accept both.
- **Erasure:** `List<String>` and `List<Integer>` are the same class at runtime. Consequences: no `new T()`, no `new T[]`, no `T.class`, no `instanceof List<String>` (use `List<?>`), no overloads that differ only in type arguments, no primitives (`Box<int>` is invalid — use `Integer`), and raw types disable checks.
- **Heap pollution:** mixing raw types and generics; `@SafeVarargs` on generic varargs methods that do not store into the array (`static`/`final`/`private` only).
- Prefer `List<T>` parameters over wildcards for simple APIs; use wildcards for flexible library signatures.

## 14) Exceptions

```text
Throwable
├── Error — JVM failures (OutOfMemoryError, StackOverflowError); do not catch
└── Exception
    ├── RuntimeException — unchecked (NullPointerException, IllegalArgumentException,
    │   IllegalStateException, ClassCastException, IndexOutOfBoundsException,
    │   ArithmeticException, UnsupportedOperationException, DateTimeException)
    └── checked — IOException, SQLException, InterruptedException, ParseException
```

| | Checked | Unchecked (`RuntimeException`) |
|---|---|---|
| Enforced by compiler | Yes (`throws` or catch) | No |
| Represents | Recoverable external failure | Programming / contract error |
| Examples | `IOException`, `SQLException` | `NullPointerException`, `IllegalArgumentException` |
| Typical handling | Retry, fallback, wrap and propagate | Fix the bug; validate inputs |

```java
try {
    int n = Integer.parseInt("x");
} catch (NumberFormatException | NullPointerException e) {   // multi-catch (7+)
    System.err.println("bad input: " + e.getMessage());
} catch (Exception e) {
    throw new IllegalStateException("parse failed", e);       // always keep the cause
} finally {
    // runs on normal exit, return, break, and exception
}
```

```java
// try-with-resources (7+): resources close in reverse order; use effectively final
try (var in = Files.newInputStream(path);
     var out = new BufferedOutputStream(Files.newOutputStream(target))) {
    in.transferTo(out);
} catch (IOException e) {
    for (Throwable suppressed : e.getSuppressed()) {
        System.err.println("also failed: " + suppressed);
    }
    throw e;
}
```

```java
public class InsufficientFundsException extends Exception {   // checked custom exception
    private static final long serialVersionUID = 1L;
    private final long requested;

    public InsufficientFundsException(long requested, Throwable cause) {
        super("insufficient funds: " + requested, cause);
        this.requested = requested;
    }
    public long requested() { return requested; }
}

static String read(Path p) throws IOException { return Files.readString(p); }
```

- Catch the most specific exception first; catching `Exception` or `Throwable` hides bugs.
- Never swallow: at minimum log with context or rethrow wrapped with the original cause.
- Do not use exceptions for normal control flow; return `Optional`/result objects instead.
- A `return` or `throw` inside `finally` discards the pending exception or return value.
- `try-with-resources` attaches close failures as suppressed exceptions on the primary one.
- An overriding method may narrow (or omit) the `throws` clause; it cannot add checked exceptions.
- Restore interruption: `catch (InterruptedException e) { Thread.currentThread().interrupt(); ... }`.
- `printStackTrace()` is for demos; use `java.util.logging` or SLF4J in real code.
- `assert` checks invariants and is disabled by default (`-ea` to enable); validate user input explicitly.

## 15) Memory and the Garbage Collector

- **Stack:** one frame per thread; holds locals, references, and partial results. Overflow is `StackOverflowError`.
- **Heap:** all objects and arrays; shared across threads; reclaimed by the GC. Tuning: `-Xms`, `-Xmx` (e.g. `-Xms512m -Xmx2g`).
- **Metaspace:** class metadata (native memory, `-XX:MaxMetaspaceSize=256m`); thread stacks use `-Xss`.
- **GC roots:** stack references, static fields, JNI references, live threads, monitors. Objects reachable from roots stay alive.
- **Collectors:** G1 is the default; ZGC (`-XX:+UseZGC`, generational `-XX:+ZGenerational` in 21) targets sub-millisecond pauses; Shenandoah is another low-pause option. Parallel GC maximizes throughput.
- **Reference types:** `StrongReference` (normal), `SoftReference` (collected under memory pressure), `WeakReference` (collected at the next GC; keys in `WeakHashMap`), `PhantomReference` (notified after finalization via `ReferenceQueue`).
- **Leaks:** long-lived static collections, listeners never removed, `ThreadLocal` entries not removed, unclosed streams/sockets, caches without eviction, inner classes holding outer instances, class-loader leaks in containers.
- `System.gc()` is only a hint; rely on tuning and measurement. `finalize()` is deprecated for removal — use `java.lang.ref.Cleaner` or `AutoCloseable`.
- Direct buffers (`ByteBuffer.allocateDirect`) live off-heap; close memory-mapped/`FileChannel` resources to release them.

## 16) I/O, NIO, Serialization

| Direction | Bytes | Characters |
|---|---|---|
| Input | `InputStream` | `Reader` |
| Output | `OutputStream` | `Writer` |
| Buffered | `BufferedInputStream` / `BufferedOutputStream` | `BufferedReader` / `BufferedWriter` |
| Conversion | `InputStreamReader`, `OutputStreamWriter` (always pass a charset) |
| Files | `Files.newInputStream`, `Files.newOutputStream` | `Files.newBufferedReader`, `Files.newBufferedWriter` |

```java
// Console
Scanner sc = new Scanner(System.in);
int n = sc.nextInt();
System.out.println("out");                   // stdout
System.err.println("error");                 // stderr
Console console = System.console();          // null when not attached to a terminal
char[] pwd = console != null ? console.readPassword("password: ") : null;

// Character input with explicit UTF-8
try (var br = Files.newBufferedReader(Path.of("data.txt"), StandardCharsets.UTF_8)) {
    String line;
    while ((line = br.readLine()) != null) {
        System.out.println(line);
    }
}

// Bytes
byte[] all = Files.readAllBytes(Path.of("data.bin"));
try (var out = new BufferedOutputStream(Files.newOutputStream(Path.of("out.bin")))) {
    out.write(all);
}
```

### NIO.2 files and paths

| Task | Call |
|---|---|
| Path | `Path.of("dir", "file.txt")`, `Path.of(URI)` |
| Join / parent / name | `dir.resolve("a.txt")`, `p.getParent()`, `p.getFileName()` |
| Normalize / absolute | `p.normalize()`, `p.toAbsolutePath()`, `p.toRealPath()` |
| Read/write text (11+) | `Files.readString(p)`, `Files.writeString(p, text)` |
| Read all lines / stream | `Files.readAllLines(p)`, `Files.lines(p)` |
| Create dirs | `Files.createDirectories(p)` |
| List / walk / find | `Files.list(dir)`, `Files.walk(dir)`, `Files.find(dir, depth, matcher)` |
| Copy / move | `Files.copy(src, dst, StandardCopyOption.REPLACE_EXISTING)`, `Files.move(...)` |
| Delete | `Files.delete(p)`, `Files.deleteIfExists(p)` |
| Temp files | `Files.createTempFile("app", ".tmp")`, `Files.createTempDirectory("app")` |
| Metadata | `Files.size(p)`, `Files.exists(p)`, `Files.isDirectory(p)` |
| Attributes | `Files.readAttributes(p, BasicFileAttributes.class)` |
| Permissions | `Files.setPosixFilePermissions(p, PosixFilePermissions.fromString("rw-r-----"))` |

```java
try (Stream<Path> paths = Files.walk(Path.of("src"))) {     // remember to close
    List<Path> javaFiles = paths
        .filter(Files::isRegularFile)
        .filter(p -> p.toString().endsWith(".java"))
        .toList();
}

Files.walkFileTree(Path.of("src"), new SimpleFileVisitor<>() {
    @Override
    public FileVisitResult visitFile(Path file, BasicFileAttributes attrs) {
        System.out.println(file);
        return FileVisitResult.CONTINUE;
    }
});

try (WatchService ws = FileSystems.getDefault().newWatchService()) {
    Path dir = Path.of("data");
    dir.register(ws, StandardWatchEventKinds.ENTRY_CREATE,
                     StandardWatchEventKinds.ENTRY_MODIFY);
    WatchKey key = ws.take();                            // blocks; poll() is non-blocking
    for (WatchEvent<?> event : key.pollEvents()) {
        System.out.println(event.kind() + " " + event.context());
    }
    key.reset();
}
```

### Serialization (and why to avoid trusting it)

```java
public class UserDto implements Serializable {
    private static final long serialVersionUID = 1L;
    private final String name;
    private transient String sessionToken;               // not serialized

    public UserDto(String name) { this.name = name; }
}

var bytes = new ByteArrayOutputStream();
try (var out = new ObjectOutputStream(bytes)) {
    out.writeObject(new UserDto("night"));
}
```

Serialization is a classic attack surface: `readObject` runs attacker-controlled code chains, and serialized data bypasses constructors. Never deserialize untrusted input; use JSON (e.g. Jackson) for wire formats and a JEP 290 filter when legacy serialization is unavoidable:

```java
try (var in = new ObjectInputStream(Files.newInputStream(path))) {
    in.setObjectInputFilter(ObjectInputFilter.Config.createFilter(
        "com.example.dto.*;java.lang.*;!*"));            // allow-list, reject the rest
    Object obj = in.readObject();
}
```

## 17) Concurrency and Virtual Threads

```java
Thread t = new Thread(() -> System.out.println("worker"));
t.start();                                   // never call run() directly
t.join();                                    // wait for termination

Runnable task = () -> { };
Callable<Integer> calc = () -> 21 * 2;       // returns a value, may throw checked
```

| Concept | Purpose |
|---|---|
| `Runnable` | Task with no result (`run`) |
| `Callable<V>` | Task with result and checked exceptions (`call`) |
| `Thread` | Platform thread (OS thread) or, since 21, virtual thread |
| `synchronized` | Mutual exclusion + visibility using an object's monitor |
| `volatile` | Visibility and ordering; no atomicity for `x++` |
| `wait` / `notify` / `notifyAll` | Coordinate on a monitor (must hold it; prefer `Condition`) |
| `Thread.interrupt()` | Cooperative cancellation signal; check/clear or rethrow interrupt |

```java
final class Counter {
    private int count;
    synchronized void increment() { count++; }   // mutual exclusion
    synchronized int get() { return count; }
}

private volatile boolean running = true;          // visible across threads

// wait/notify pattern
synchronized (lock) {
    while (!ready) lock.wait();                   // always re-check in a loop
    // work
    lock.notifyAll();
}
```

### Executors, pools, futures

```java
ExecutorService pool = Executors.newFixedThreadPool(4);
try {
    Future<Integer> f = pool.submit(() -> 42);            // Callable
    int value = f.get();                                  // blocks; f.get(2, TimeUnit.SECONDS)
    List<Future<Integer>> all = pool.invokeAll(List.of(() -> 1, () -> 2));
} finally {
    pool.shutdown();                                      // graceful; shutdownNow() interrupts
    pool.awaitTermination(5, TimeUnit.SECONDS);
}
```

Common pools: `newFixedThreadPool(n)`, `newCachedThreadPool()`, `newSingleThreadExecutor()`, `newScheduledThreadPool(n)` (returns `ScheduledExecutorService`), and `newVirtualThreadPerTaskExecutor()` (21). Since 19 `ExecutorService` is `AutoCloseable` and works in try-with-resources. Never create unbounded threads per request; bound queues and pool sizes, and name threads for debugging.

### CompletableFuture

```java
CompletableFuture<String> result = CompletableFuture
    .supplyAsync(() -> loadUser(7))                  // runs on ForkJoinPool.commonPool()
    .thenApply(String::toUpperCase)                  // map result
    .thenCompose(name -> CompletableFuture.supplyAsync(() -> lookup(name))) // flatMap
    .exceptionally(ex -> "fallback")                 // recover
    .orTimeout(2, TimeUnit.SECONDS);                 // 9+

String value = result.join();                        // unchecked; get() throws checked
CompletableFuture<Void> both = CompletableFuture.allOf(f1, f2);
```

Use `thenCombine` for two independent futures, `handle` for result-or-error, and an explicit `Executor` argument for blocking work.

### Locks, atomics, concurrent collections, queues

```java
Lock lock = new ReentrantLock();
lock.lock();
try {
    // critical section
} finally {
    lock.unlock();                                   // always unlock in finally
}

AtomicInteger counter = new AtomicInteger();
counter.incrementAndGet();                           // lock-free CAS
LongAdder adder = new LongAdder();                   // low-contention counter
adder.increment();

Map<String, Integer> counts = new ConcurrentHashMap<>();
counts.merge("a", 1, Integer::sum);                  // atomic per key
counts.computeIfAbsent("b", k -> 0);

BlockingQueue<String> queue = new LinkedBlockingQueue<>(100);
queue.put("job");                                    // blocks when full
String job = queue.take();                           // blocks when empty
```

- `ConcurrentHashMap`: lock-striped/CAS map; no `null` keys or values; iterators are weakly consistent.
- `CopyOnWriteArrayList`: cheap reads, copies the array on every write; for rare writes.
- `BlockingQueue` implementations: `ArrayBlockingQueue` (bounded array), `LinkedBlockingQueue` (optional bound), `PriorityBlockingQueue` (heap), `SynchronousQueue` (rendezvous), `DelayQueue`.
- Locks: `ReentrantLock` (tryLock, fairness, interruptible), `ReentrantReadWriteLock`, `StampedLock` (optimistic reads); `Condition` replaces `wait`/`notify`.
- Atomics: `AtomicInteger`, `AtomicLong`, `AtomicReference`, `AtomicStampedReference`; `LongAdder`/`DoubleAdder` for high-contention sums.
- `ThreadLocal` gives per-thread values; always `remove()` in a `finally` when using pools. `ScopedValue` (preview in 21, final in 25) is the structured alternative.

### Virtual threads (21)

```java
Thread vt = Thread.ofVirtual().name("request-", 0).start(() -> handle());
vt.join();

try (ExecutorService exec = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 10_000; i++) {
        exec.submit(() -> blockingCall());           // cheap, do not pool virtual threads
    }
}                                                    // close() waits for tasks
```

Virtual threads are for **I/O-bound** concurrency: millions of cheap threads, blocking code stays readable. Do not pool them; limit scarce resources with a `Semaphore`. On 21, blocking inside `synchronized` can pin the carrier thread (fixed in 24) — prefer `ReentrantLock` in hot paths. Avoid `ThreadLocal` caches and heavy CPU-bound work per virtual thread.

### Deadlocks and safety

- **Deadlock** needs at least two locks acquired in different orders; fix by a global lock ordering, `tryLock(timeout)`, or a single lock.
- Detect with `jstack <pid>` / `jcmd <pid> Thread.print` (look for "Found one Java-level deadlock") or JFR.
- Prefer **immutability**, **confinement** (thread-local state), and **message passing** (`BlockingQueue`) over shared mutable state.
- A `HashMap` mutated concurrently can corrupt state or spin; use `ConcurrentHashMap`.
- Double-checked locking requires `volatile`; simpler: initialization-on-demand holder or `enum` singleton.

## 18) Networking

```java
HttpClient client = HttpClient.newBuilder()
    .connectTimeout(Duration.ofSeconds(5))
    .followRedirects(HttpClient.Redirect.NORMAL)
    .version(HttpClient.Version.HTTP_2)
    .build();

HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com/items?limit=10"))
    .timeout(Duration.ofSeconds(10))
    .header("Accept", "application/json")
    .GET()
    .build();

HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
System.out.println(response.statusCode() + " " + response.body());

client.sendAsync(request, HttpResponse.BodyHandlers.ofString())
    .thenApply(HttpResponse::body)
    .thenAccept(System.out::println)
    .join();
```

- `java.net.http.HttpClient` (11+) is immutable and thread-safe; reuse one instance. It implements `AutoCloseable` in 21+.
- Bodies: `ofString()`, `ofByteArray()`, `ofFile(Path)`, `ofLines()`, `ofInputStream()`; `BodyPublishers.ofString(json)`, `noBody()`.
- POST: `.header("Content-Type", "application/json").POST(HttpRequest.BodyPublishers.ofString(json))`.
- Timeouts: `connectTimeout` on the client, `timeout` per request; handle `HttpTimeoutException`, `IOException`, `InterruptedException`.
- In 21+ prefer explicit executors for async calls; `sendAsync` uses the common pool by default.
- `URI` for parsing/building (use `URI.create` or `new URI(...)`; `URLEncoder`/`URLDecoder` for form encoding, `URL` for legacy connections).

```java
// TCP echo server (blocking)
try (ServerSocket server = new ServerSocket(8080)) {
    server.setSoTimeout(30_000);                     // accept timeout
    try (Socket socket = server.accept();
         BufferedReader in = new BufferedReader(
             new InputStreamReader(socket.getInputStream(), StandardCharsets.UTF_8));
         PrintWriter out = new PrintWriter(
             new OutputStreamWriter(socket.getOutputStream(), StandardCharsets.UTF_8), true)) {
        String line = in.readLine();
        out.println("echo: " + line);
    }
}

// TCP client
try (Socket socket = new Socket()) {
    socket.connect(new InetSocketAddress("example.com", 80), 5_000);
    socket.setSoTimeout(5_000);                      // read timeout
    // write/read via streams as above
}

// UDP
try (DatagramSocket udp = new DatagramSocket()) {
    byte[] data = "ping".getBytes(StandardCharsets.UTF_8);
    udp.send(new DatagramPacket(data, data.length, InetAddress.getByName("localhost"), 9999));
}
```

- **TLS:** `HttpClient` and `HttpsURLConnection` use the JVM truststore (`cacerts`) and hostname verification by default. Custom trust: `SSLContext` loaded from a `KeyStore` (`keytool -importcert`), passed via `HttpClient.newBuilder().sslContext(ctx)`. Never disable certificate or hostname checks in production.
- `HttpsURLConnection` (legacy): `setConnectTimeout`, `setReadTimeout`, check `getResponseCode()`, read `getErrorStream()` on failure.
- Close sockets and responses with try-with-resources; always set connect and read timeouts.

## 19) Date/Time, Math, Random, Encoding, Environment

```java
LocalDate date = LocalDate.of(2026, 12, 14);                 // date without zone
LocalDate nextWeek = date.plusWeeks(1);
boolean leap = date.isLeapYear();
LocalTime time = LocalTime.of(9, 30);
LocalDateTime ts = LocalDateTime.of(date, time);             // no zone / DST
Instant now = Instant.now();                                 // UTC point on the timeline
Duration d = Duration.between(now, now.plusSeconds(90));     // 90s
Period p = Period.between(LocalDate.of(2020, 1, 1), date);   // years/months/days
ZonedDateTime tokyo = now.atZone(ZoneId.of("Asia/Tokyo"));
ZonedDateTime ny = tokyo.withZoneSameInstant(ZoneId.of("America/New_York"));

DateTimeFormatter fmt = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm"); // thread-safe
String text = ts.format(fmt);
LocalDateTime parsed = LocalDateTime.parse("2026-12-14 09:30", fmt);
String iso = DateTimeFormatter.ISO_INSTANT.format(now);
```

| Type | Meaning |
|---|---|
| `LocalDate` / `LocalTime` / `LocalDateTime` | Wall-clock date/time, no zone |
| `Instant` | UTC timestamp (machine time, for storage/logs) |
| `ZonedDateTime` / `OffsetDateTime` | Zoned / fixed-offset instant |
| `Duration` | Time-based amount (seconds, nanos) |
| `Period` | Date-based amount (years, months, days) |
| `ZoneId` / `ZoneOffset` | Region (`Asia/Tokyo`) / fixed offset (`+02:00`) |
| `Year`, `Month`, `DayOfWeek`, `YearMonth` | Supporting types; `Month` is an enum |

- All `java.time` types are immutable and thread-safe. Never use `Date`, `Calendar`, or `SimpleDateFormat` in new code (`SimpleDateFormat` is not thread-safe; use `DateTimeFormatter`).
- `Instant` + `ZoneId` is the correct way to store and display; `LocalDateTime` has no zone, so it cannot handle DST or represent a universal instant.
- Chronology units: `ChronoUnit.DAYS.between(a, b)`; `plusDays`, `minusHours`, `withDayOfMonth`.
- Parse/validate with `DateTimeFormatter.ofPattern(...)`; use `ResolverStyle.STRICT` for strict dates; use `Locale.ROOT` for machine formats.

```java
int abs = Math.abs(-5);                   // overflow on Integer.MIN_VALUE stays negative
int max = Math.max(3, 7);
double root = Math.sqrt(2);
double power = Math.pow(2, 10);
long rounded = Math.round(3.6);           // 4
int floorMod = Math.floorMod(-7, 3);      // 2, always non-negative
int safe = Math.addExact(1, 2);           // throws ArithmeticException on overflow
double rnd = Math.random();               // [0.0, 1.0)

Random random = new Random();                        // predictable/reproducible if seeded
int dice = ThreadLocalRandom.current().nextInt(1, 7); // 1..6, no contention
SecureRandom secure = new SecureRandom();            // tokens, keys, salts
byte[] token = new byte[32];
secure.nextBytes(token);

UUID id = UUID.randomUUID();                         // v4, random
String hex = HexFormat.of().formatHex(token);        // 17+
byte[] back = HexFormat.of().parseHex(hex);

String b64 = Base64.getEncoder().encodeToString(token);
byte[] raw = Base64.getDecoder().decode(b64);
String url = Base64.getUrlEncoder().withoutPadding().encodeToString(token);

MessageDigest md = MessageDigest.getInstance("SHA-256");
byte[] digest = md.digest("data".getBytes(StandardCharsets.UTF_8));
String fingerprint = HexFormat.of().formatHex(digest);
```

- `Random` is thread-safe but contended; `ThreadLocalRandom` is faster in concurrent code; `SecureRandom` is cryptographically strong. Never use `Math.random()`/`Random` for secrets.
- `MessageDigest` is one-shot and not thread-safe; call `getInstance` per use or synchronize. For passwords use Argon2id/bcrypt/PBKDF2 with a salt — never a bare SHA-256.
- `MessageDigest.isEqual(a, b)` compares digests in constant time.
- Environment and process:

```java
String home = System.getenv("HOME");                 // read-only environment
String tmp = System.getProperty("java.io.tmpdir");   // -Dkey=value
int exit = 2;
System.exit(exit);                                   // avoid in libraries; let main return
long t0 = System.nanoTime();                         // monotonic elapsed time
// long ms = System.currentTimeMillis();             // wall clock, not for measuring
```

In `main`, `args` holds CLI arguments (no automatic flag parsing; use picocli or parse manually); exit code 0 means success, non-zero an error.

## 20) JDBC

```java
String url = "jdbc:postgresql://localhost:5432/app";
try (Connection conn = DriverManager.getConnection(url, "app", System.getenv("DB_PASS"));
     PreparedStatement ps = conn.prepareStatement(
         "SELECT id, email FROM users WHERE active = ? AND created_at >= ?")) {
    ps.setBoolean(1, true);
    ps.setObject(2, LocalDate.of(2026, 1, 1));
    try (ResultSet rs = ps.executeQuery()) {
        while (rs.next()) {
            long id = rs.getLong("id");
            String email = rs.getString("email");
            System.out.println(id + " " + email);
        }
    }
}
```

- JDBC 4.2+ drivers on the classpath auto-register with `DriverManager`; prefer a `DataSource` from a pool (HikariCP, Agroal, server-provided) in applications — it bounds connections and validates them.
- Always use `PreparedStatement` with `?` placeholders; never concatenate user input into SQL (injection).
- Result access: `getString`, `getInt`, `getLong`, `getBigDecimal`, `getBoolean`, `getObject(col, LocalDateTime.class)`, `wasNull()` after primitive getters; column names/indices are 1-based.
- DML uses `executeUpdate()` (returns row count); queries use `executeQuery()`; unknown statements use `execute()`.

```java
// Transaction with rollback and savepoint
try (Connection conn = dataSource.getConnection()) {
    conn.setAutoCommit(false);                       // default is true (auto-commit)
    try (PreparedStatement debit = conn.prepareStatement(
             "UPDATE accounts SET balance = balance - ? WHERE id = ?");
         PreparedStatement credit = conn.prepareStatement(
             "UPDATE accounts SET balance = balance + ? WHERE id = ?")) {
        debit.setLong(1, 100); debit.setLong(2, 1); debit.executeUpdate();
        Savepoint sp = conn.setSavepoint();
        credit.setLong(1, 100); credit.setLong(2, 2);
        try {
            credit.executeUpdate();
            conn.commit();
        } catch (SQLException e) {
            conn.rollback(sp);                       // or rollback() for the whole tx
            throw e;
        }
    } catch (SQLException e) {
        conn.rollback();
        throw e;
    }
}
```

```java
// Batch insert
try (PreparedStatement ps = conn.prepareStatement("INSERT INTO events (id, name) VALUES (?, ?)")) {
    for (int i = 0; i < 1000; i++) {
        ps.setInt(1, i);
        ps.setString(2, "event-" + i);
        ps.addBatch();
        if (i % 500 == 499) ps.executeBatch();
    }
    ps.executeBatch();
}

// Generated keys
try (PreparedStatement ps = conn.prepareStatement(
         "INSERT INTO users (email) VALUES (?)", Statement.RETURN_GENERATED_KEYS)) {
    ps.setString(1, "night@example.com");
    ps.executeUpdate();
    try (ResultSet keys = ps.getGeneratedKeys()) {
        if (keys.next()) System.out.println(keys.getLong(1));
    }
}
```

- Isolation levels: `Connection.TRANSACTION_READ_COMMITTED` (common default), `REPEATABLE_READ`, `SERIALIZABLE`; check what the database actually supports. Short transactions avoid lock contention.
- Pool sizing: connections are expensive; size pools to database limits (`HikariConfig#setMaximumPoolSize`), not to thread count. Virtual threads make blocking JDBC cheap, but the pool still bounds concurrency.
- Always close `ResultSet`, `Statement`, and `Connection` (try-with-resources). SQLState/error codes are driver-specific; log the SQL, not credentials.
- Stored procedures: `CallableStatement cs = conn.prepareCall("{call transfer(?, ?)}")` with `registerOutParameter`.

<!-- PART3 -->

