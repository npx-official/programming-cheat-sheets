# Java — Cheat Sheet

> JDK 17/21 LTS · اللغة والمكتبة القياسية والتزامن والبناء والاختبار وتشغيل JVM في ملف واحد.

## 1) نظرة عامة

- **النموذج:** كائني التوجه قائم على الأصناف، مع ميزات وظيفية (lambda وstreams) منذ Java 8.
- **نظام الأنواع:** ثابت وقوي واسمي (nominal)؛ تُمحى العموميات (generics) في وقت التشغيل.
- **التنفيذ:** المصدر ← البايت كود (`.class`) ← JVM. يفسّر HotSpot أولاً ثم يترجم المسارات الساخنة بـ JIT (C1/C2).
- **الذاكرة:** تعيش الكائنات على الكومة (heap) ويستعيدها جامع قمامة تتبعي؛ البدائيات والمراجع تعيش في إطارات المكدس أو الحقول أو المصفوفات.
- **القابلية للنقل:** بايت كود واحد يعمل على أي JVM؛ يثبّت `--release` مستوى واجهة البرمجة.
- **نموذج الأخطاء:** الاستثناءات المُفحَصة جزء من توقيع الدالة؛ غير المُفحَصة تشير إلى أخطاء برمجية.
- **الإصدارات:** 8 و11 و17 و21 و25 هي LTS. تستهدف هذه الورقة **17** و**21**؛ تُوسم الميزات بالإصدار الذي قدّمها.
- **الاستخدامات النموذجية:** خدمات الواجهة الخلفية وواجهات API وخطوط البيانات الضخمة (Hadoop/Spark) وAndroid (ART لا JVM) والأدوات والأنظمة المالية.

## 2) التثبيت وسلسلة الأدوات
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
تحتوي **JDK** على المترجم والأدوات؛ أما **JRE** فتشغّل البرامج فقط. اضبط `JAVA_HOME` وضع `$JAVA_HOME/bin` في `PATH`.

### الترجمة والتشغيل والتغليف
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
### مسار الصنف مقابل مسار الوحدة

| المفهوم | العلم | ملاحظات |
|---|---|---|
| مسار الصنف Classpath | `-cp` / `-classpath` | مسار بحث مسطّح من المجلدات وملفات JAR؛ بلا حدود. |
| مسار الوحدة Module path | `--module-path` / `-p` | وحدات JPMS (Java 9+)؛ `requires`/`exports` صريحة. |
| تشغيل وحدة | `--module` / `-m` | `-m com.example.app/com.example.Main`. |
| الوحدة غير المسماة | classpath | كل ما على مسار الصنف وحدة غير مسماة واحدة. |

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
### أوامر Maven وGradle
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
هيكل مشروع Maven النموذجي: `pom.xml` في الجذر، والمصادر في `src/main/java`، والموارد في `src/main/resources`، والاختبارات في `src/test/java`. في Gradle: `build.gradle` أو `build.gradle.kts` و`settings.gradle`. ثبّت إصدارات التبعيات بمضيف إصدارات (version catalog في Gradle، و`dependencyManagement` في Maven) ولا تستخدم نطاقات مفتوحة في الإنتاج.

### JUnit 5 وMockito على سطر الأوامر
```bash
java -jar junit-platform-console-standalone.jar --class-path out --scan-class-path
mvn test -Dtest=UserServiceTest#findsUser
./gradlew test --tests 'com.example.UserServiceTest'
mvn verify -Dgroups=it            # tagged integration tests
```

```java
import org.junit.jupiter.api.*;
import static org.junit.jupiter.api.Assertions.*;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;
import static org.mockito.Mockito.*;

class PriceTest {
    @Test void rejectsNegative() {
        assertThrows(IllegalArgumentException.class, () -> new Price(-1));
    }
    @ParameterizedTest
    @CsvSource({"10, 10", "0, 0"})
    void acceptsNonNegative(long input, long expected) {
        assertEquals(expected, new Price(input).cents());
    }
    @Test void totalUsesTaxService() {
        TaxService tax = mock(TaxService.class);
        when(tax.rate()).thenReturn(0.2);
        assertEquals(120, new Order(tax).totalCents());
        verify(tax).rate();
    }
}
```
- `@ParameterizedTest` مع `@CsvSource`/`@MethodSource` للاختبارات الجدولية؛ Mockito: `mock` للإعداد و`when(...).thenReturn(...)` و`verify` للتفاعل — تجنّب تكديس المحاكاة.
- التغطية JaCoCo: `mvn jacoco:report` أو `./gradlew jacocoTestReport`. قياس الأداء بـ JMH (القسم 15) لا باختبارات JUnit.

## 3) بنية البرنامج ونقطة الدخول والتعليقات والكلمات المفتاحية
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
- نوع علوي `public` واحد لكل ملف؛ يجب أن يطابق اسم الملف (`Main.java`).
- توقيع `main`: `public static void main(String[] args)`؛ منذ 21 تعدّ `void main()` غير الساكنة معاينة (نهائية في 25) — استخدم الشكل الكلاسيكي في الإنتاج.
- ترتيب التهيئة: حقول/كتل `static` (الصنف الأب أولاً) ← حقول/كتل المثيل ← جسم المنشئ.
- التعليقات: `// line` و`/* block */` و`/** Javadoc */` مع `@param` و`@return` و`@throws` و`@since` و`@see` و`{@code ...}`.
- المعرّفات: أحرف Unicode وأرقام و`_` و`$`؛ لا تبدأ برقم؛ حساسة لحالة الأحرف؛ `$` قانونية لكن محجوزة اصطلاحاً للكود المُولَّد.
- التسمية: الأنواع `UpperCamelCase`، والدوال/الحقول `lowerCamelCase`، والثوابت `UPPER_SNAKE_CASE`، والحزم كلها صغيرة بلا شرطات.

### الكلمات المحجوزة

`abstract assert boolean break byte case catch char class const continue default do double else enum extends final finally float for goto if implements import instanceof int interface long native new package private protected public return short static strictfp super switch synchronized this throw throws transient try void volatile while _`

كلمات سياقية (ليست محجوزة): `var`, `record`, `sealed`, `permits`, `non-sealed`, `yield`, `when`, `module`, `open`, `requires`, `exports`, `opens`, `uses`, `provides`, `with`, `transitive`, `to`.

## 4) الأنواع والحرفيات

| بدائية | الحجم | النطاق / القيمة | الافتراضي | الغلاف |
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
### الأغلفة والتحويل الصندوقي والتحويل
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

| الهدف | الطريقة |
|---|---|
| String → int | `Integer.parseInt(s)` |
| String → Integer | `Integer.valueOf(s)` |
| int → String | `Integer.toString(n)` / `String.valueOf(n)` |
| double → int | `(int) d` (truncates) / `Math.round(d)` |
| Number → primitive | `n.intValue()`, `n.doubleValue()` |
| فحص الفيض | `Math.addExact`, `multiplyExact`, `toIntExact` |

المصفوفات كائنات: `int[] a = new int[3]`، و`a.length` حقل، والفهرسة مُفحَصة حدودياً (`ArrayIndexOutOfBoundsException`). المصفوفات متغايرة التباين (`Object[] oa = new String[1]`) وهي قد ترمي `ArrayStoreException` في وقت التشغيل.

### السجلات (16+)
```java
public record User(String name, int age) {
    public User {                                  // compact constructor
        if (age < 0) throw new IllegalArgumentException("age < 0");
        name = name.strip();
    }

    public boolean adult() { return age >= 18; }   // extra method
}
```
السجلات ضمنياً `final` وتمتد `java.lang.Record` وتُولّد منشئاً قياسياً وملحقات (`name()` و`age()`) و`equals` و`hashCode` و`toString`. لا حقول مثيل إضافية؛ مسموح بالأعضاء الساكنة والواجهات.

### الأنواع المختومة (17+)
```java
public sealed interface Shape permits Circle, Square, Triangle {}
public record Circle(double radius) implements Shape {}
public record Square(double side) implements Shape {}
public final class Triangle implements Shape {
    public double base, height;
    public Triangle(double base, double height) { this.base = base; this.height = height; }
}

static double area(Shape s) {
    return switch (s) {                    // exhaustive without default (21)
        case Circle c -> Math.PI * c.radius() * c.radius();
        case Square q -> q.side() * q.side();
        case Triangle t -> 0.5 * t.base * t.height;
    };
}
```
كل نوع فرعي مسموح يجب أن يكون `final` أو `sealed` أو `non-sealed`، وأن يكون في الحزمة/الوحدة نفسها.

### التعدادات ذات الحالة والسلوك
```java
public enum Planet {
    MERCURY(3.303e+23, 2.4397e6),
    EARTH(5.976e+24, 6.37814e6);

    private final double mass;
    private final double radius;
    Planet(double mass, double radius) { this.mass = mass; this.radius = radius; } // enum constructors are private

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
`values()` و`valueOf(String)` و`name()` و`ordinal()`؛ استخدم `EnumSet`/`EnumMap` للأداء؛ و`switch` على تعداد يُفحص اكتماله.

## 5) المتغيرات والثوابت والنطاق والعمر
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
- `final` تعني أن المرجع لا يتغير، لا أن الكائن غير قابل للتغيير.
- الحقول تحصل على قيم افتراضية؛ المحليات لا (خطأ ترجمة عند القراءة قبل التعيين).
- أعضاء `static` تخص الصنف لا المثيل؛ الوصول عبر `ClassName.member`.
- التظليل (shadowing): يمكن لمحلي أن يظلل حقلاً؛ استخدم `this.field` للوصول إلى الحقل.
- العمر: المحليات تعيش حتى خروج الكتلة؛ الكائنات حتى تصبح غير قابلة للوصول (GC)؛ `static` يعيش لعمر محمّل الصنف.
- لا يُستخدم `var` للحقول أو المعاملات أو أنواع الإرجاع، ويحتاج إلى مُهيئ.

## 6) العوامل والأولوية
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
- مسافة الإزاحة مقنّعة: `x << 32` يساوي `x` عند `int`؛ استخدم `long` للإزاحات الواسعة.
- التعيينات المركبة تجري تضييقاً ضمنياً: `byte b = 1; b += 1;` يُترجم.
- `==` تقارن البدائيات بالقيمة والمراجع بالهوية؛ استخدم `equals` لمساواة قيمة الكائنات.
- `Objects.equals(a, b)` آمن مع null؛ و`Objects.hash(...)` و`Objects.requireNonNull(x, "msg")`.
- `instanceof` يرجع `false` عند `null`.
- `%` يحتفظ بإشارة المقسوم: `-7 % 3 == -1`؛ استخدم `Math.floorMod` لنتائج غير سالبة.

| الأولوية (من الأعلى) | العوامل |
|---|---|
| لاحق | `expr++` `expr--` `()` `[]` `.` |
| أحادي | `++` `--` `+` `-` `!` `~` `(type)` |
| ضربي | `*` `/` `%` |
| جمعي | `+` `-` |
| إزاحة | `<<` `>>` `>>>` |
| علائقي | `<` `>` `<=` `>=` `instanceof` |
| مساواة | `==` `!=` |
| بتّي AND / XOR / OR | `&` `^` `|` |
| منطقي AND / OR | `&&` `||` |
| ثلاثي | `? :` |
| تعيين | `=` `+=` `-=` `*=` `/=` `%=` `&=` `|=` `^=` `<<=` `>>=` `>>>=` |

## 7) النصوص والنص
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

| الصيغة | المعنى |
|---|---|
| `%s` | string / `toString` |
| `%d` | integer |
| `%f` | decimal, `%.2f` for 2 places |
| `%x` / `%o` | hex / octal |
| `%b` | boolean |
| `%c` | char |
| `%n` | platform line separator |
| `%10s` / `%-10s` | width / left align |

### كتل النص (15+)
```java
String json = """
        {
          "name": "night",
          "active": true
        }
        """;
```
يتحكم `"""` الختامي في المسافة المشتركة. استخدم `\s` للحفاظ على مسافة لاحقة، و`\` لاحقة لضم الأسطر بلا سطر جديد.

### StringBuilder
```java
StringBuilder sb = new StringBuilder(64);
sb.append("id=").append(7).append('\n');
sb.insert(0, "> ");
sb.deleteCharAt(sb.length() - 1);
sb.reverse();
String out = sb.toString();
```
`String` غير قابل للتغيير — الإلصاق في حلقة O(n²). استخدم `StringBuilder` (غير آمن للخيوط) أو `StringBuffer` (مُزامَن، نادراً ما يلزم).

### Unicode

- `String` بصيغة UTF-16؛ `length()` يعدّ وحدات الكود لا نقاط الكود. رمز خارج BMP له طول 2.
- `codePointAt` و`codePointCount` و`offsetByCodePoints` تتعامل مع نقاط الكود؛ و`Character.charCount(cp)` يعطي العرض.
- الترميز/فك الترميز صراحة: `s.getBytes(StandardCharsets.UTF_8)` و`new String(bytes, StandardCharsets.UTF_8)`.
- طبّع بـ `java.text.Normalizer` (`NFKC`) قبل مقارنة إدخال المستخدم.

### أساسيات التعبيرات النمطية Regex
```java
Pattern p = Pattern.compile("(?<user>[a-z]+)@(?<domain>[a-z.]+)");
Matcher m = p.matcher("night@example.com");
if (m.matches()) {
    System.out.println(m.group("user") + " at " + m.group("domain"));
}
boolean found = Pattern.compile("\\d+").matcher("a12").find();
String onlyDigits = "a1b2".replaceAll("[^0-9]", "");
```

| الرمز | المعنى |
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

التعبيرات النمطية قوية لكن مكلفة؛ اجمع `Pattern` مسبقاً عند الاستخدام في حلقات. `String.split` يأخذ تعبيراً نمطياً لا حرفياً — اهرب من `.` بصيغة `\\.`.

## 8) المصفوفات والمجموعات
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
### التنفيذات

| الواجهة | التنفيذات | الترتيب | ملاحظات |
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

**التعقيد:** `ArrayList` get O(1)، والإضافة في النهاية O(1) amortized، والإدراج/الحذف في المنتصف O(n). `HashMap`/`HashSet` متوسط O(1) وأسوأ حالة O(n) (تصادمات). `TreeMap`/`TreeSet` بقيمة O(log n). `ArrayDeque` بقيمة O(1) عند الطرفين.

### المصانع غير القابلة للتغيير (9+)
```java
List<String> l = List.of("a", "b");           // immutable, null-hostile
Set<Integer> s = Set.of(1, 2, 3);             // iteration order unspecified
Map<String, Integer> m = Map.of("a", 1, "b", 2);
Map<String, Integer> m2 = Map.ofEntries(
    Map.entry("a", 1),
    Map.entry("b", 2));
List<String> copy = List.copyOf(mutableList); // defensive copy (10+)
```
### العروض والأدوات المساعدة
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
يختلف `Arrays.asList` عن `List.of`: الأول ثابت الحجم لكنه يسمح بـ `set`، والثاني غير قابل للتغيير تماماً ويرفض `null`.

### التكرار والتعديل
```java
for (String s : list) { }                 // ConcurrentModificationException if structurally modified
for (Iterator<String> it = list.iterator(); it.hasNext(); ) {
    if (it.next().isBlank()) it.remove(); // safe removal
}
list.removeIf(String::isBlank);           // preferred (8+)
map.forEach((k, v) -> System.out.println(k + "=" + v));
```
### Comparable وComparator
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
`compareTo`/`compare` يرجعان سالباً أو صفراً أو موجباً؛ يُنصح بشدة باتساقهما مع `equals` للمجموعات المرتبة.

### Streams
```java
List<String> names = users.stream().filter(u -> u.age() >= 18).map(User::name).sorted().toList(); // 16+
long total = orders.stream().mapToLong(o -> o.cents()).sum();
Map<String, Long> byCity = users.stream().collect(Collectors.groupingBy(User::city, Collectors.counting()));
Map<Long, User> byId = users.stream().collect(Collectors.toMap(User::id, u -> u, (a, b) -> a)); // merge fn
String joined = items.stream().map(String::valueOf).collect(Collectors.joining(", ", "[", "]"));
boolean anyBad = items.stream().anyMatch(s -> s.isBlank());
Optional<User> first = users.stream().filter(User::active).findFirst();
```
- وسيطة كسولة (`filter`/`map`/`flatMap`/`sorted`/`limit`) ونهائية (`toList`/`collect`/`sum`/`reduce`/`findFirst`). `Stream` يُستهلك مرة واحدة وإلا `IllegalStateException`.
- `parallelStream()` يستخدم `ForkJoinPool.commonPool`؛ مفيد فقط لحساب كثيف على بيانات كبيرة ويضرّ بالإدخال/الإخراج. للتجميع: `groupingBy` و`partitioningBy` و`summingInt` و`toMap`.

## 9) التحكم في التدفق ومطابقة الأنماط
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
### مطابقة الأنماط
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
- أنماط الأنواع: `if (o instanceof String s)` (16+).
- أنماط `switch` وحراس `when` نهائية في 21؛ بدونها استخدم سلاسل `if` أو نمط الزائر.
- `default` ما زال مطلوباً إلا إذا كان نوع المُنتقي تعداداً أو تسلسلاً مختوماً.
- `assert cond : "message";` معطّل إلا بـ `-ea`؛ لا تستخدمه أبداً للتحقق من الإدخال.

## 10) الدوال وLambda ومراجع الدوال وOptional
```java
static int add(int a, int b) { return a + b; }        // static
int instanceMethod() { return 1; }                     // instance
static int sum(int... xs) {                            // varargs
    int total = 0;
    for (int x : xs) total += x;
    return total;
}
```
Java **تمرير بالقيمة**: البدائيات تُنسخ؛ ومراجع الكائنات تُنسخ، فيستطيع المستدعًى تعديل الكائن لكنه لا يستطيع إعادة تعيين متغير المستدعي.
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

| الواجهة | التوقيع | الاستخدام |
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

تلتقط Lambda المحليات **فعلياً النهائية**؛ تعديل محلي داخل lambda خطأ ترجمة. استخدم حقلاً أو مصفوفة أو `AtomicInteger` عند الحاجة إلى تعديل.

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

| الطريقة | السلوك |
|---|---|
| `Optional.of(x)` | non-null, throws on null |
| `Optional.ofNullable(x)` | empty on null |
| `Optional.empty()` | empty |
| `map` / `flatMap` / `filter` | transform |
| `orElse(x)` / `orElseGet(s)` | fallback, eager vs lazy |
| `orElseThrow()` | throws `NoSuchElementException` |
| `ifPresent` / `ifPresentOrElse` | side effect |
| `stream()` | 0 or 1 element (9+) |

استخدم `Optional` لأنواع الإرجاع التي قد لا تحمل قيمة. لا تستخدمه للحقول أو المعاملات أو المجموعات؛ لا تستدعِ `get()` دون فحص؛ فضّل `orElseThrow` عند الحدود.

## 11) الحزم والوحدات والاستيراد والرؤية
```java
package com.example.service;

import java.util.List;
import java.util.Map;
import static java.util.Objects.requireNonNull;
```
- أسماء الحزم DNS معكوسة وصغيرة: `com.example.service`.
- تخطيط المجلدات يعكس الحزمة: `src/main/java/com/example/service/UserService.java`.
- `import java.util.*;` يستورد الأنواع لا الحزم الفرعية؛ و`java.lang` ضمني.
- الاستيراد الساكن يجلب الأعضاء: `import static java.lang.Math.PI;`.
- نوع في حزمة أخرى يحتاج `public` (أو وصولاً داخل الحزمة ضمن الحزمة نفسها).
- JAR: `jar --create --file lib.jar -C out .`؛ افحص بـ `jar --list`.
- توجيهات JPMS: `requires` و`requires transitive` و`exports` و`exports ... to` و`opens` و`opens ... to` و`uses` و`provides ... with`.
- الحزم المنقسمة ممنوعة في مسار الوحدة؛ مسار الصنف بلا هذا القيد.
- استخدم `jdeps` لإيجاد التبعيات واستخدام داخليات JDK.

### معدِّلات الوصول

| المعدِّل | الصنف نفسه | الحزمة نفسها | صنف فرعي (حزمة أخرى) | العالم |
|---|---|---|---|---|
| `private` | yes | no | no | no |
| package-private (none) | yes | yes | no | no |
| `protected` | yes | yes | yes (via inheritance) | no |
| `public` | yes | yes | yes | yes |

الأصناف العلوية يمكن أن تكون `public` فقط أو داخل الحزمة. `protected` يمنح أيضاً وصول الحزمة.

## 12) البرمجة كائنية التوجه: الأصناف والواجهات والسجلات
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
        super(balance); this.rate = rate;          // super(...) must run first
    }
    @Override public void deposit(double amount) { super.deposit(amount * (1 + rate)); onDeposit(amount); }

    @Override
    public Savings copy() { return new Savings(getBalance(), rate); } // covariant return
}
```
### التحميل الزائد مقابل التجاوز

| | Overloading | Overriding |
|---|---|---|
| أين | Same class (or visible inherited) | Subclass redefines superclass method |
| التوقيع | Same name, different parameter list | Same name and parameter types |
| نوع الإرجاع | May differ arbitrarily | Same or a covariant subtype |
| الإرسال | Compile-time (static) | Runtime (dynamic, virtual dispatch) |
| الوصول | Any | Cannot be more restrictive |
| الاستثناءات | Any | Only same/narrower checked exceptions |
| ينطبق على | Methods, constructors | Instance methods only; not `static`, `private`, `final` |

علّم دائماً التجاوزات بـ `@Override`؛ عندها يرفض المترجم الأخطاء المطبعية. المنشئات لا تُورَّث، لكن أول جملة في كل منشئ هي `this(...)` أو `super(...)` (ضمني `super()` عند الغياب). الدوال الساكنة تُخفى لا تُتجاوَز؛ والحقول تُخفى لا تكون متعددة الأشكال.

### عقود equals وhashCode وtoString
```java
public final class Money {
    private final long cents;
    private final String currency;
    public Money(long cents, String currency) {
        this.cents = cents; this.currency = Objects.requireNonNull(currency);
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
- `equals`: انعكاسي ومتماثل ومتعدٍّ ومتسق، و`x.equals(null) == false`.
- `hashCode`: الكائنات المتساوية يجب أن تساوي أكواد التجزئة؛ ابقه متسقاً مع حقول `equals` (أو أعد ثابتاً — صحيح لكن بطيء).
- استخدم `getClass()` بدل `instanceof` في `equals` عندما قد تضيف الأصناف الفرعية حالة؛ `instanceof` يدعم مساواة الصنف الفرعي وهو المعيار للأصناف النهائية/القيمية.
- `toString` يجب أن يكون قارئاً للبشر ولا يرمي أبداً؛ تجنّب تسجيل الأسرار.
- السجلات والتعدادات تنفّذ الثلاثة كلها صحيحة أصلاً؛ `record` يقارن كل المكونات.

### الثباتية والتركيب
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
اجعل الأصناف `final` والحقول `private final`، انسخ المدخلات/المخرجات القابلة للتغيير دفاعياً، وأعد مثيلات جديدة من «المعدِّلات». فضّل **التركيب** («يحتوي»: خدمة تحمل مستودعاً) على الوراثة العميقة («هو»: )؛ الوراثة تربطك بداخليات الصنف الأب.

**تعدد الأشكال:** مرجع من نوع أب يستدعي تجاوز الصنف الفرعي في وقت التشغيل. صمّم لواجهات (`List` و`Map` و`Shape`)، وبرمج مقابل العقود، واستخدم التسلسلات المختومة مع `switch` شامل لأنواع مغلقة (انظر القسم 4).

### الواجهات مقابل الأصناف المجردة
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

| الجانب | Interface | Abstract class |
|---|---|---|
| State | Constants only (`public static final`) | Instance fields allowed |
| Constructors | None | Yes |
| Multiple inheritance | A class can implement many | Single superclass |
| Method bodies | Abstract, default, static, private | Abstract or concrete |
| Access | Members are public (private helpers allowed) | Any access level |
| متى | Capability / contract | Shared state and partial implementation |

علّم الواجهات أحادية الطريقة المجردة بـ `@FunctionalInterface` حتى تنفّذها lambda.

### الأصناف المتداخلة والداخلية والمحلية والمجهولة
```java
public class Outer {
    private int x = 1;
    static class Nested { }                          // no enclosing instance
    class Inner { int read() { return x; } }         // captures Outer.this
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
- الأصناف **المتداخلة الساكنة** تتصرف كأصناف علوية بمساحة أسماء تحت `Outer`؛ فضّلها.
- الأصناف **الداخلية** تحمل مرجعاً خفياً إلى المثيل المُحيط (`Outer.this`) قد يُبقي الكائن الخارجي حياً.
- الأصناف **المحلية** تُعلن داخل دالة؛ و**المجهولة** أصناف فرعية لمرة واحدة. كلاهما يلتقط محليات فعلياً نهائية.
- منذ Java 16 lambda بديل طبيعي لصنف مجهول أحادي الطريقة.

## 13) العموميات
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
- **معاملات النوع:** `<T>` على الأصناف والواجهات والسجلات والدوال؛ والمعيّن `new ArrayList<>()` يستنتج الوسائط.
- **المحدودية:** `<T extends Number>`؛ الحدود المتعددة بـ `&` بحدّ صنف واحد كحد أقصى في الأول.
- **البطاقات البرية:** `? extends T` منتج قراءة فقط، و`? super T` مستهلِك كتابة فقط. **PECS**: Producer Extends, Consumer Super.
- **الثبات:** `List<Integer>` ليس `List<Number>`؛ استخدم `List<? extends Number>` لقبول كليهما.
- **المحو:** `List<String>` و`List<Integer>` الصنف نفسه في وقت التشغيل. النتائج: لا `new T()`، لا `new T[]`، لا `T.class`، لا `instanceof List<String>` (استخدم `List<?>`)، لا تحميل زائد يختلف فقط بوسائط النوع، لا بدائيات (`Box<int>` غير صالح — استخدم `Integer`)، والأنواع الخام تعطل الفحوص.
- **تلوث الكومة:** خلط الأنواع الخام مع العموميات؛ `@SafeVarargs` على دوال varargs العامة التي لا تخزّن في المصفوفة (`static`/`final`/`private` فقط).
- فضّل معاملات `List<T>` على البطاقات البرية في واجهات بسيطة؛ استخدم البطاقات البرية لتوقيعات مكتبات مرنة.

## 14) الاستثناءات
```text
Throwable
├── Error — JVM failures (OutOfMemoryError, StackOverflowError); do not catch
└── Exception
    ├── RuntimeException — unchecked (NullPointerException, IllegalArgumentException,
    │   IllegalStateException, ClassCastException, IndexOutOfBoundsException,
    │   ArithmeticException, UnsupportedOperationException, DateTimeException)
    └── checked — IOException, SQLException, InterruptedException, ParseException
```

| | مُفحَصة | غير مُفحَصة (`RuntimeException`) |
|---|---|---|
| يفرضها المترجم | Yes (`throws` or catch) | No |
| تمثل | Recoverable external failure | Programming / contract error |
| أمثلة | `IOException`, `SQLException` | `NullPointerException`, `IllegalArgumentException` |
| المعالجة النموذجية | Retry, fallback, wrap and propagate | Fix the bug; validate inputs |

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
        super("insufficient funds: " + requested, cause); this.requested = requested;
    }
    public long requested() { return requested; }
}

static String read(Path p) throws IOException { return Files.readString(p); }
```
- التقط الأكثر تحديداً أولاً؛ التقاط `Exception` أو `Throwable` يخفي الأخطاء.
- لا تبتلع أبداً: سجّل على الأقل مع السياق أو أعد الرمي مغلفاً مع السبب الأصلي.
- لا تستخدم الاستثناءات للتحكم الطبيعي في التدفق؛ أعد `Optional`/كائنات نتائج بدلاً من ذلك.
- `return` أو `throw` داخل `finally` يلغي الاستثناء المعلق أو قيمة الإرجاع.
- `try-with-resources` يرفق فشل الإغلاق كاستثناءات مكبوتة على الأساسي.
- الدالة المتجاوِزة قد تضيّق (أو تحذف) بند `throws`؛ لا تستطيع إضافة مُفحَصات.
- استعد المقاطعة: `catch (InterruptedException e) { Thread.currentThread().interrupt(); ... }`.
- `printStackTrace()` للعروض؛ استخدم `java.util.logging` أو SLF4J في كود حقيقي.
- `assert` يفحص الثوابت وهو معطّل افتراضياً (`-ea` للتفعيل)؛ تحقق من إدخال المستخدم صراحة.

## 15) الذاكرة وجامع القمامة

- **المكدس:** إطار لكل خيط؛ يحمل المحليات والمراجع والنتائج الجزئية. فيضه `StackOverflowError`.
- **الكومة:** كل الكائنات والمصفوفات؛ مشتركة بين الخيوط؛ يستعيدها GC. الضبط: `-Xms` و`-Xmx` (مثل `-Xms512m -Xmx2g`).
- **Metaspace:** بيانات الصنف الوصفية (ذاكرة أصلية، `-XX:MaxMetaspaceSize=256m`)؛ مكدسات الخيوط بـ `-Xss`.
- **جذور GC:** مراجع المكدس والحقول الساكنة ومراجع JNI والخيوط الحية والشاشات. الكائنات القابلة للوصول من الجذور تبقى حية.
- **المجمِّعات:** G1 هو الافتراضي؛ ZGC (`-XX:+UseZGC`، توليدي `-XX:+ZGenerational` في 21) يستهدف توقفات دون مللي ثانية؛ Shenandoah خيار آخر منخفض التوقف. Parallel GC يعظّم الإنتاجية.
- **أنواع المراجع:** عادية قوية، و`SoftReference` (تُجمع تحت ضغط الذاكرة)، و`WeakReference` (تُجمع عند GC التالي؛ مفاتيح في `WeakHashMap`)، و`PhantomReference` (يُبلَّغ بعد الانتهاء عبر `ReferenceQueue`).
- **تسربات:** مجموعات ساكنة طويلة العمر، ومستمعون لم يُزالوا، وإدخالات `ThreadLocal` لم تُزل، وتيارات/مآخذ غير مغلقة، وذواكر بلا إخلاء، وأصناف داخلية تحمل مثيلات خارجية، وتسربات محمّل أصناف في الحاويات.
- `System.gc()` تلميح فقط؛ اعتمد على الضبط والقياس. `finalize()` مهجورة للإزالة — استخدم `java.lang.ref.Cleaner` أو `AutoCloseable`.
- المخازن المباشرة (`ByteBuffer.allocateDirect`) تعيش خارج الكومة؛ أغلق موارد `FileChannel` المُخَرّطة لتحريرها.

### تصحيح JVM وJFR وJMH والأداء
```bash
java -Xms512m -Xmx2g -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/tmp/heap.hprof App
jps -l; jstack <pid> > threads.txt; jcmd <pid> Thread.print; jcmd <pid> GC.heap_info
jmap -histo:live <pid> | head
# JFR: built-in, low overhead (JDK 11+)
java -XX:StartFlightRecording=duration=60s,filename=app.jfr,settings=profile App
jfr view hot-methods app.jfr
jcmd <pid> JFR.start duration=60s filename=app2.jfr settings=profile
java -jar benchmarks.jar -f SumBenchmark -wi 5 -i 10 -r 1s -w 1s   # JMH, separate jar
```

```java
// JMH sketch (org.openjdk.jmh:jmh-core): @State(Scope.Benchmark) + @Setup, return results to avoid DCE
@BenchmarkMode(Mode.AverageTime) @OutputTimeUnit(TimeUnit.MILLISECONDS) @State(Scope.Benchmark)
public class SumBenchmark {
    private List<Integer> data;
    @Setup public void setup() { data = java.util.stream.IntStream.range(0, 10_000).boxed().toList(); }
    @Benchmark public long loop() { long s = 0; for (int x : data) s += x; return s; }
    @Benchmark public long stream() { return data.stream().mapToLong(Integer::longValue).sum(); }
}
```
- اختر المجمِّع بقياس حقيقي: G1 عام، ZGC لتوقفات فائقة الانخفاض، Parallel GC لإنتاجية دفعية؛ لا تضبط `-Xmx` فوق ذاكرة الحاوية. للتسرب قارن `jmap -histo`/heap dumps قبل/بعد.
- JFR يلتقط JVM/GC/الخيوط/التخصيصات بكلفة منخفضة (`settings=profile`)؛ JMH منفصل عن `main` ولا يُستنتج من تشغيل واحد. الإنتاج: SLF4J+Logback/Log4j2 بلا تسجيل أسرار.

## 16) الإدخال/الإخراج وNIO والتسلسل

| الاتجاه | بايتات | أحرف |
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
### ملفات ومسارات NIO.2

| المهمة | الاستدعاء |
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
    Path.of("data").register(ws, StandardWatchEventKinds.ENTRY_CREATE, StandardWatchEventKinds.ENTRY_MODIFY);
    WatchKey key = ws.take();                            // blocks; poll() is non-blocking
    for (WatchEvent<?> event : key.pollEvents()) System.out.println(event.kind() + " " + event.context());
    key.reset();
}
```
### التسلسل (ولماذا تتجنب الثقة به)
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
التسلسل سطح هجوم كلاسيكي: `readObject` يشغّل سلاسل كود يتحكم بها المهاجم، والبيانات المسلسلة تتجاوز المنشئات. لا تفك أبداً تسلسل إدخال غير موثوق؛ استخدم JSON (مثل Jackson) لصيغ الأسلاك ومرشح JEP 290 عند حتمية التسلسل القديم:
```java
try (var in = new ObjectInputStream(Files.newInputStream(path))) {
    in.setObjectInputFilter(ObjectInputFilter.Config.createFilter(
        "com.example.dto.*;java.lang.*;!*"));            // allow-list, reject the rest
    Object obj = in.readObject();
}
```
## 17) التزامن والخيوط الافتراضية
```java
Thread t = new Thread(() -> System.out.println("worker"));
t.start();                                   // never call run() directly
t.join();                                    // wait for termination

Runnable task = () -> { };
Callable<Integer> calc = () -> 21 * 2;       // returns a value, may throw checked
```

| المفهوم | الغرض |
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
### المنفذون والتجميعات والمستقبلات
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
التجميعات الشائعة: `newFixedThreadPool(n)` و`newCachedThreadPool()` و`newSingleThreadExecutor()` و`newScheduledThreadPool(n)` (يرجع `ScheduledExecutorService`) و`newVirtualThreadPerTaskExecutor()` (21). منذ 19 `ExecutorService` هو `AutoCloseable` ويعمل في try-with-resources. لا تنشئ خيوطاً غير محدودة لكل طلب؛ حدّد الطوابير وأحجام التجميع، وسمِّ الخيوط للتصحيح.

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
استخدم `thenCombine` لمستقبلين مستقلين، و`handle` للنتيجة-أو-الخطأ، ووسيط `Executor` صريحاً للعمل الحاجب.

### الأقفال والذرّيات والمجموعات المتزامنة والطوابير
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
- `ConcurrentHashMap`: خريطة CAS/مخططة الأقفال؛ بلا مفاتيح/قيم null؛ المكررات ضعيفة الاتساق.
- `CopyOnWriteArrayList`: قراءات رخيصة، ينسخ المصفوفة عند كل كتابة؛ للكتابات النادرة.
- تنفيذات `BlockingQueue`: `ArrayBlockingQueue` (مصفوفة محدودة)، `LinkedBlockingQueue` (حد اختياري)، `PriorityBlockingQueue` (كومة)، `SynchronousQueue` (لقاء)، `DelayQueue`.
- الأقفال: `ReentrantLock` (tryLock والعدالة وقابلية المقاطعة)، `ReentrantReadWriteLock`، `StampedLock` (قراءات متفائلة)؛ `Condition` يحل محل `wait`/`notify`.
- الذرّيات: `AtomicInteger` و`AtomicLong` و`AtomicReference` و`AtomicStampedReference`؛ `LongAdder`/`DoubleAdder` لمجاميع عالية التنافس.
- `ThreadLocal` يعطي قيماً لكل خيط؛ أزل دائماً بـ `remove()` في `finally` عند استخدام التجميعات. `ScopedValue` (معاينة في 21، نهائية في 25) بديل مهيكل.

### الخيوط الافتراضية (21)
```java
Thread vt = Thread.ofVirtual().name("request-", 0).start(() -> handle());
vt.join();

try (ExecutorService exec = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 10_000; i++) {
        exec.submit(() -> blockingCall());           // cheap, do not pool virtual threads
    }
}                                                    // close() waits for tasks
```
الخيوط الافتراضية لـ**التزامن المرتبط بالإدخال/الإخراج**: ملايين الخيوط الرخيصة، والكود الحاجب يبقى مقروءاً. لا تجمّعها؛ حدّد الموارد النادرة بـ `Semaphore`. في 21 قد تثبّت الحجب داخل `synchronized` خيط الناقل (أُصلح في 24) — فضّل `ReentrantLock` في المسارات الساخنة. تجنّب ذواكر `ThreadLocal` والعمل الثقيل كثيف الحوسبة لكل خيط افتراضي.

### الجمود والسلامة

- **الجمود** يحتاج قفلين على الأقل يُكتسبان بترتيبين مختلفين؛ أصلِحه بترتيب قفل عام، أو `tryLock(timeout)`، أو قفل واحد.
- اكتشف بـ `jstack <pid>` / `jcmd <pid> Thread.print` (ابحث عن "Found one Java-level deadlock") أو JFR.
- فضّل **الثباتية** و**الحصر** (حالة محلية للخيط) و**تمرير الرسائل** (`BlockingQueue`) على الحالة المشتركة القابلة للتغيير.
- `HashMap` معدَّلة بالتزامن قد تفسد الحالة أو تدور؛ استخدم `ConcurrentHashMap`.
- القفل المزدوج الفحص يحتاج `volatile`؛ أبسط: حامل تهيئة عند الطلب أو مفرد تعداد.

## 18) الشبكات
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
- `java.net.http.HttpClient` (11+) غير قابل للتغيير وآمن للخيوط؛ أعد استخدام مثيل واحد. ينفّذ `AutoCloseable` في 21+.
- الأجسام: `ofString()` و`ofByteArray()` و`ofFile(Path)` و`ofLines()` و`ofInputStream()`؛ و`BodyPublishers.ofString(json)` و`noBody()`.
- POST: `.header("Content-Type", "application/json").POST(HttpRequest.BodyPublishers.ofString(json))`.
- المهلات: `connectTimeout` على العميل، و`timeout` لكل طلب؛ تعامل مع `HttpTimeoutException` و`IOException` و`InterruptedException`.
- في 21+ فضّل منفذين صريحين للنداءات غير المتزامنة؛ `sendAsync` يستخدم التجميع المشترك افتراضياً.
- `URI` للتحليل/البناء (استخدم `URI.create` أو `new URI(...)`؛ و`URLEncoder`/`URLDecoder` لترميز النماذج، و`URL` للاتصالات القديمة).

```java
// TCP echo server (blocking)
try (ServerSocket server = new ServerSocket(8080)) {
    server.setSoTimeout(30_000);                     // accept timeout
    try (Socket socket = server.accept();
         BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream(), StandardCharsets.UTF_8));
         PrintWriter out = new PrintWriter(new OutputStreamWriter(socket.getOutputStream(), StandardCharsets.UTF_8), true)) {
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
- **TLS:** `HttpClient` و`HttpsURLConnection` يستخدمان مخزن ثقة JVM (`cacerts`) والتحقق من اسم المضيف افتراضياً. ثقة مخصصة: `SSLContext` محمّل من `KeyStore` (`keytool -importcert`)، يُمرَّر عبر `HttpClient.newBuilder().sslContext(ctx)`. لا تعطل أبداً فحوص الشهادة/اسم المضيف في الإنتاج.
- `HttpsURLConnection` (قديم): `setConnectTimeout` و`setReadTimeout`، افحص `getResponseCode()`، اقرأ `getErrorStream()` عند الفشل.
- أغلق المآخذ والردود بـ try-with-resources؛ اضبط دائماً مهلات الاتصال والقراءة.

## 19) التاريخ/الوقت والرياضيات والعشوائية والترميز والبيئة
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

| النوع | المعنى |
|---|---|
| `LocalDate` / `LocalTime` / `LocalDateTime` | Wall-clock date/time, no zone |
| `Instant` | UTC timestamp (machine time, for storage/logs) |
| `ZonedDateTime` / `OffsetDateTime` | Zoned / fixed-offset instant |
| `Duration` | Time-based amount (seconds, nanos) |
| `Period` | Date-based amount (years, months, days) |
| `ZoneId` / `ZoneOffset` | Region (`Asia/Tokyo`) / fixed offset (`+02:00`) |
| `Year`, `Month`, `DayOfWeek`, `YearMonth` | Supporting types; `Month` is an enum |

- كل أنواع `java.time` غير قابلة للتغيير وآمنة للخيوط. لا تستخدم أبداً `Date` أو `Calendar` أو `SimpleDateFormat` في كود جديد (`SimpleDateFormat` غير آمن للخيوط؛ استخدم `DateTimeFormatter`).
- `Instant` + `ZoneId` هي الطريقة الصحيحة للتخزين والعرض؛ `LocalDateTime` بلا منطقة فلا يتعامل مع DST ولا يمثّل لحظة عالمية.
- وحدات الزمن: `ChronoUnit.DAYS.between(a, b)`؛ و`plusDays` و`minusHours` و`withDayOfMonth`.
- حلّل/تحقق بـ `DateTimeFormatter.ofPattern(...)`؛ استخدم `ResolverStyle.STRICT` للتواريخ الصارمة؛ استخدم `Locale.ROOT` لصيغ الآلة.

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
- `Random` آمن للخيوط لكن متنازَع؛ `ThreadLocalRandom` أسرع في الكود المتزامن؛ `SecureRandom` قوي تشفيرياً. لا تستخدم أبداً `Math.random()`/`Random` للأسرار.
- `MessageDigest` أحادي الاستخدام وغير آمن للخيوط؛ استدعِ `getInstance` لكل استخدام أو زامِن. لكلمات المرور استخدم Argon2id/bcrypt/PBKDF2 مع ملح — لا SHA-256 مجرد أبداً.
- `MessageDigest.isEqual(a, b)` يقارن الملخصات في زمن ثابت.
- البيئة والعملية:

```java
String home = System.getenv("HOME");                 // read-only environment
String tmp = System.getProperty("java.io.tmpdir");   // -Dkey=value
int exit = 2;
System.exit(exit);                                   // avoid in libraries; let main return
long t0 = System.nanoTime();                         // monotonic elapsed time
// long ms = System.currentTimeMillis();             // wall clock, not for measuring
```
في `main`، يحمل `args` وسائط CLI (لا تحليل أعلام تلقائي؛ استخدم picocli أو حلّل يدوياً)؛ كود الخروج 0 يعني نجاحاً، وغير الصفري خطأ.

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
- مشغلات JDBC 4.2+ على مسار الصنف تسجّل تلقائياً مع `DriverManager`؛ فضّل `DataSource` من تجميع (HikariCP أو Agroal أو من الخادم) في التطبيقات — يحدّ الاتصالات ويتحقق منها.
- استخدم دائماً `PreparedStatement` مع عناصر `?`؛ لا تلصق أبداً إدخال المستخدم في SQL (حقن).
- الوصول للنتائج: `getString` و`getInt` و`getLong` و`getBigDecimal` و`getBoolean` و`getObject(col, LocalDateTime.class)` و`wasNull()` بعد دوال البدائيات؛ أسماء/فهارس الأعمدة تبدأ من 1.
- DML يستخدم `executeUpdate()` (يرجع عدد الصفوف)؛ الاستعلامات `executeQuery()`؛ العبارات غير المعروفة `execute()`.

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
- مستويات العزل: `Connection.TRANSACTION_READ_COMMITTED` (افتراضي شائع)، و`REPEATABLE_READ`، و`SERIALIZABLE`؛ تحقق مما يدعمه قاعدة البيانات فعلياً. المعاملات القصيرة تتجنب تنافس الأقفال.
- تحجيم التجميع: الاتصالات مكلفة؛ حجّم التجميعات لحدود قاعدة البيانات (`HikariConfig#setMaximumPoolSize`) لا لعدد الخيوط. الخيوط الافتراضية تجعل JDBC الحاجب رخيصاً، لكن التجميع ما زال يحدّ التزامن.
- أغلق دائماً `ResultSet` و`Statement` و`Connection` (try-with-resources). SQLState/رموز الأخطاء خاصة بالمشغل؛ سجّل SQL لا بيانات الاعتماد.
- الإجراءات المخزنة: `CallableStatement cs = conn.prepareCall("{call transfer(?, ?)}")` مع `registerOutParameter`.

### الأمان واعتبارات الإنتاج

- تحقق عند الحدود ولا تثق بالمستخدم/الشبكة/الملفات/JSON: `PreparedStatement` ضد حقن SQL، و`Pattern.quote`، ومرشحات JEP 290 ضد التسلسل. الأسرار من `System.getenv`/مدير أسرار لا الكود، ولا تسجّلها؛ دقّق التبعيات (`dependency:tree`/`dependencies` وSCA في CI).
- التشفير: `SecureRandom` للرموز، `MessageDigest` للبصمات، Argon2id/bcrypt/PBKDF2 لكلمات المرور، `MessageDigest.isEqual` ثابت زمنياً. ملفات حساسة بأذونات POSIX ضيقة؛ مهلات وحدود موارد و`try-with-resources` لكل مورد.

### المزالق الشائعة

| المزلق | العرض | الإصلاح |
|---|---|---|
| `==` على الأغلفة/النصوص | مقارنة هوية لا قيمة | `equals` أو `Objects.equals` |
| فك صندوق null | `NullPointerException` | فحص null أو `Optional` |
| `HashMap` بمفتاح قابل للتغيير / تعديل أثناء التكرار | اختفاء إدخال / `ConcurrentModificationException` | مفاتيح ثابتة؛ `Iterator.remove`/`removeIf` |
| `String` في حلقة / `length()` لرمز BMP+ | O(n²) / عدّ وحدات | `StringBuilder`؛ `codePointCount` |
| القسمة الصحيحة / إرجاع في `finally` | اقتطاع / ابتلاع استثناء | `floorDiv`/`floorMod`؛ لا ترجع من `finally` |
| ابتلاع المقاطعة / `HashMap` متزامنة | خيط لا يتوقف / فساد | أعد ضبط `interrupt()`؛ `ConcurrentHashMap` |
| تجميع خيوط افتراضية / لصق SQL | هدر / حقن | بلا تجميع + `Semaphore`؛ `PreparedStatement` |
| `SimpleDateFormat` مشترك / `Optional` كحقل | فساد خيوط / هشاشة | `DateTimeFormatter`؛ نوع موثق بدلاً منه |
| `get()` على Optional / تسلسل غير موثوق | `NoSuchElementException` / RCE | `orElseThrow`؛ JSON + مرشح JEP 290 |

الخط الزمني الموجز: 8 (lambda وstreams)، 9 (وحدات)، 10 (`var`)، 11 (LTS، `HttpClient`، `strip`/`isBlank`)، 14 (`switch` سهمي)، 15+ (كتل نص)، 16 (سجلات، مطابقة أنماط)، 17 (أنواع مختومة، مطابقة سجلات متقدمة لاحقاً)، 19 (`ExecutorService` قابل للإغلاق)، 21 (LTS، خيوط افتراضية، مطابقة أنماط نهائية)، 25 (LTS، `ScopedValue` نهائية).

### ملحق الأوامر
```bash
javac --release 21 -d out $(find src -name '*.java'); java -cp out com.example.Main; java -jar app.jar
jar --create --file app.jar --main-class com.example.Main -C out .; jar --list --file app.jar
jdeps --print-module-deps app.jar; jshell; javadoc -d docs -sourcepath src com.example
mvn clean verify; mvn test -Dtest=UserServiceTest; ./gradlew build test; ./gradlew dependencies
java -jar junit-platform-console-standalone.jar --class-path out --scan-class-path
jps -l; jstack <pid>; jcmd <pid> Thread.print; jcmd <pid> GC.heap_info; jmap -histo:live <pid>
java -XX:StartFlightRecording=duration=60s,filename=app.jfr,settings=profile App; jfr view hot-methods app.jfr
keytool -list -keystore $JAVA_HOME/lib/security/cacerts -storepass changeit
```
### الموارد الرسمية

- مستندات Java SE 21: https://docs.oracle.com/en/java/javase/21/
- جافادوك المكتبة القياسية 21: https://docs.oracle.com/en/java/javase/21/docs/api/
- مواصفات لغة Java: https://docs.oracle.com/javase/specs/jls/se21/html/
- دروس Oracle Java: https://docs.oracle.com/javase/tutorial/
- دليل أدوات JDK: https://docs.oracle.com/en/java/javase/21/tools/
- JMH (OpenJDK): https://openjdk.org/projects/code-tools/jmh/
- JUnit 5: https://junit.org/junit5/docs/current/user-guide/
- Maven: https://maven.apache.org/guides/
- Gradle: https://docs.gradle.org/current/userguide/userguide.html
- HikariCP: https://github.com/brettwooldridge/HikariCP


