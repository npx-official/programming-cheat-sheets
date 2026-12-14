# PHP — Cheat Sheet

> PHP 8.2+ · CLI والويب وComposer

## 1) نظرة عامة

- لغة برمجة نصية عامة الأغراض، خادمية (server-side) في الأساس؛ تُستخدم أيضًا للويب وCLI والعمال (workers) والمهام المجدولة.
- ديناميكية النوع مع إعلانات نوع اختيارية؛ `declare(strict_types=1)` يفرض أنواعًا صارمة عند الاستدعاءات الصادرة من الملف نفسه.
- نموذج التنفيذ: المصدر ← التحليل ← التجميع إلى opcodes ← Zend VM. يخزّن OPcache الـopcodes، ويترجم JIT (منذ 8.0) المسارات الساخنة.
- نموذج عدم مشاركة الحالة (shared-nothing): كل طلب له ذاكرة معزولة، ولا تعيش أي حالة بين الطلبات إلا إذا خُزّنت خارجيًا (Redis، قاعدة بيانات، ملفات).
- الإصدارات: 8.0 (2020)، 8.1 (2021)، 8.2 (2022)، 8.3 (2023)، 8.4 (نوفمبر 2024)، 8.5 (نوفمبر 2025). هدفي إنتاج شائعان: 8.2 و8.3.
- الاستخدامات النموذجية: تطبيقات الويب والواجهات البرمجية (Laravel، Symfony، WordPress)، أدوات CLI، عمال قوائم الانتظار، المهام المجدولة، الخدمات الصغيرة.
- البيئة المحيطة: Composer + Packagist، معايير PSR، PHPUnit/Pest للاختبار، PHPStan/Psalm للتحليل الساكن، Xdebug للتصحيح.

| الجانب | الواقع |
|---|---|
| الكتابة | ديناميكية، تدريجية عبر إعلانات الأنواع |
| الذاكرة | zvals بعدّ المراجع + جامع دورات GC، بلا تحرير يدوي |
| التزامن | بلا خيوط في النواة؛ عمليات وFibers وحلقات أحداث |
| النشر | المصدر + `vendor/`، مع OPcache وPHP-FPM |

## 2) التثبيت والأدوات

```bash
# Debian/Ubuntu (Sury repo or distro packages)
sudo apt install php8.3-cli php8.3-fpm php8.3-mbstring \
  php8.3-curl php8.3-xml php8.3-sqlite3 php8.3-mysql
# macOS (Homebrew)
brew install php@8.3
# Windows: winget install PHP.PHP.8.3 (or php.net Windows builds)
# Version managers
asdf plugin add php && asdf install php 8.3.14
mise use php@8.3
# Docker
docker run --rm -v "$PWD":/app -w /app php:8.3-cli php script.php
```

```bash
php -v                     # version + build
php -m                     # loaded extensions
php --ini                  # loaded php.ini and scan dir
php -i | grep -i opcache   # config dump
php -S 127.0.0.1:8000 -t public   # built-in dev server
php -r 'echo PHP_VERSION;' # run code without a file
php -a                     # interactive REPL
php -l script.php          # syntax check
php -d memory_limit=512M script.php
```

أساسيات `php.ini`:

```ini
memory_limit = 256M
display_errors = Off
log_errors = On
error_log = /var/log/php/error.log
date.timezone = UTC
upload_max_filesize = 10M
post_max_size = 12M
max_execution_time = 30
max_input_vars = 1000
```

- القوالب الجاهزة: `php.ini-development` و`php.ini-production`؛ يعرض `php --ini` الملف الفعال، وتغيّر `ini_set()` إعدادات وقت التشغيل بينما تحتاج قيم `PHP_INI_SYSTEM` ملف ini أو `-d`.
- الإضافات مدمجة (`json`، `pdo`، `mbstring`، `curl`، `openssl`، `sodium`، `fileinfo`، `session`، `dom`، `xml`) مقابل PECL (`redis`، `imagick`)؛ فعّلها بسطر `extension=mbstring`، وثبّت PECL بـ`pecl install redis`، وفي Docker بـ`docker-php-ext-install pdo_mysql`.

Composer:

```bash
curl -sS https://getcomposer.org/installer | php
mv composer.phar /usr/local/bin/composer
composer init --name=acme/app --type=project
composer require monolog/monolog:^3.0
composer require --dev phpunit/phpunit:^11 phpstan/phpstan
composer install
composer update
composer remove monolog/monolog
composer validate
composer audit
```

- يعلن `composer.json` القيود، بينما يثبّت `composer.lock` الإصدارات الدقيقة. ثبّت ملف القفل والتزِمه في Git للتطبيقات.
- يحترم `composer install` ملف القفل؛ أما `composer update` فيحسم إصدارات جديدة ويعيد كتابته.
- يتخطى `--no-dev` حزم التطوير؛ ويبني `--optimize-autoloader` (`-o`) خريطة أصناف؛ ويتخطى `--classmap-authoritative` فحوص نظام الملفات.
- عند التشغيل كجذر داخل Docker: `COMPOSER_ALLOW_SUPERUSER=1`.
- يثبّت `"config": {"platform": {"php": "8.2.0"}}` الحسم على إصدار PHP هدف.
- القيود: `^1.2` يعني `>=1.2 <2.0`؛ و`~1.2.3` يعني `>=1.2.3 <1.3.0`؛ و`1.2.*`؛ و`>=1.0 <2.0`؛ و`dev-main`؛ وعلم الاستقرار `@beta` مثل `^1.0@beta`.

معايير PSR (من PHP-FIG): PSR-1 أساسيات الترميز، PSR-3 التسجيل، PSR-4 التحميل التلقائي، PSR-6/16 التخزين المؤقت، PSR-7/17 رسائل HTTP، PSR-11 الحاوية، PSR-12 أسلوب الترميز (الخليفة: PER Coding Style)، PSR-15 الوسائط (middleware)، PSR-18 عميل HTTP، PSR-20 الساعة.

التحميل التلقائي:

```php
// composer.json: "autoload": {"psr-4": {"App\\": "src/"}}
require __DIR__ . '/vendor/autoload.php';
// manual PSR-4-style loader
spl_autoload_register(function (string $class): void {
    $file = __DIR__ . '/src/' . str_replace('\\', '/', $class) . '.php';
    if (is_file($file)) {
        require $file;
    }
});
```

التخطيط النموذجي للمشروع:

```text
project/
├── composer.json / composer.lock / phpunit.xml
├── public/index.php
├── src/ (App\)  ├── tests/ (Tests\)  ├── bin/console
└── vendor/
```

### الاختبار والتحليل الساكن والتنسيق

```bash
composer require --dev phpunit/phpunit:^11 phpstan/phpstan
vendor/bin/phpunit --testsuite=Unit
vendor/bin/phpunit --filter=testPayment
vendor/bin/phpstan analyse src
vendor/bin/phpstan analyse --level=8 src
vendor/bin/php-cs-fixer fix --dry-run --diff src
```

```php
<?php
declare(strict_types=1);
use PHPUnit\Framework\TestCase;
final class MoneyTest extends TestCase
{
    public function testZero(): void { self::assertSame('0.00', (string) new Money(0)); }
    /** @dataProvider amounts */
    public function testMultiply(int $cents, int $qty, int $expected): void
    {
        self::assertSame($expected, (new Money($cents))($qty));
    }
    /** @return array<string, array{int, int, int}> */
    public static function amounts(): array { return ['a' => [100, 2, 200]]; }
}
```

- PHPUnit هو إطار الاختبار الأساسي: تأكيدات صارمة مثل `assertSame`، ومحاكاة عبر `createMock()`، واختبارات مدفوعة بالبيانات عبر Data Providers؛ وPest واجهة فوقه بأسلوب أكثر إيجازًا.
- PHPStan يشغّل تحليلًا ساكنًا بمستويات 0–10؛ Psalm منافس مشابه مع فحوص إضافية للأنواع الدقيقة.
- للتنسيق التلقائي وفق PSR-12 / PER Coding Style: استخدم PHPCS أو PHP-CS-Fixer كخيار تطوير، وثبّت قاعدته في المستودع (`php-cs-fixer.php` أو `phpcs.xml`).
- شغّل الثلاثة في CI: الفحص الساكن، فحص الأسلوب (dry-run)، والاختبارات؛ وأصلح الكود لا التحليل عندما يتعارض.

### الأداء: OPcache وJIT والتصحيح والتوصيف

```ini
opcache.enable = 1
opcache.enable_cli = 1
opcache.jit_buffer_size = 100M
opcache.jit = tracing
opcache.validate_timestamps = 0
```

```bash
php -d opcache.jit_buffer_size=100M -d opcache.jit=tracing script.php
php -d xdebug.mode=debug script.php
php vendor/bin/phpunit --coverage-html build/coverage
```

- OPcache يخزّن الـopcodes المترجمة فلا يعاد تحليل المصدر عند كل طلب؛ في الإنتاج عطّل `opcache.validate_timestamps` واستخدم إعادة نشر كاملة لإبطال المخزن.
- JIT (8.0+) بخاصيتي `tracing` و`function`؛ مكاسبه في تطبيقات الويب النموذجية محدودة وأكبر في الأعمال الحسابية الطويلة؛ قِس قبل تفعيله.
- للتصحيح التفاعلي: ثبّت Xdebug وفعّل `xdebug.mode=debug` مع نقطة توقف (breakpoint) في IDE؛ وللتوصيف (profiling) استخدم `xdebug.mode=profile` بملفات trace.
- عدّل `memory_limit` و`max_execution_time` بحذر؛ فرفعهما بلا سبب يخفي التسريبات بدل إصلاحها.
- مع PHP-FPM اضبط `pm.max_children` وحجم العملية وفق الذاكرة المتاحة؛ الخادم المدمج `php -S` للتطوير فقط.

## 3) بنية البرنامج

```php
<?php
declare(strict_types=1);
namespace App;
use RuntimeException;
const VERSION = '1.0';
function main(array $argv): int
{
    echo "app " . VERSION . PHP_EOL;
    return 0;
}
if (PHP_SAPI === 'cli') {
    exit(main($argv));
}
```

- وسم الفتح `<?php`؛ احذف وسم الإغلاق `?>` من ملفات PHP النقية حتى لا تتسرب مسافات عرضية إلى المخرجات.
- `<?=` وسم إصدار مختصر متاح دائمًا.
- التعليقات: `//` و`#` و`/* ... */` وdocblock من نوع `/** ... */`.
- المتغيرات حساسة لحالة الأحرف (`$name` لا يساوي `$Name`)؛ أما أسماء الدوال والأصناف والكلمات المفتاحية فغير حساسة لحالة الأحرف.
- تنتهي العبارات بـ`;`. تستخدم الكتل `{ }`؛ وتوجد صياغة بديلة للقوالب مثل `if (...): ... endif;`.
- الكلمات المحجوزة تشمل: `class`، `function`، `fn`، `return`، `if`، `else`، `elseif`، `switch`، `match`، `for`، `foreach`، `while`، `do`، `break`، `continue`، `try`، `catch`، `finally`، `throw`، `new`، `clone`، `yield`، `static`، `self`، `parent`، `public`، `private`، `protected`، `readonly`، `enum`، `trait`، `interface`، `extends`، `implements`، `namespace`، `use`، `as`، `const`، `global`، `isset`، `unset`، `empty`، `echo`، `print`، `require`، `include`.

## 4) الأنواع والقيم الحرفية

القياسية: `bool`، و`int` (حسب المنصة، غالبًا 64-بت)، و`float` (مضاعفة IEEE-754)، و`string` (تسلسل بايتات). المركّبة: `array`، `object`، `callable`، `iterable`. الخاصة: `null`، `resource`، `mixed`، `void`، `never` (8.1)؛ والأنواع المستقلة `true` و`false` و`null` (8.2). وتشمل أنواع الإرجاع `void` و`never` و`static` و`self` و`parent` و`mixed` و`iterable` و`callable` و`array` و`object`.

```php
$i = 42;            // decimal
$i = 0x2A;          // hex
$i = 0b101010;      // binary
$i = 0o52;          // octal (8.1+)
$i = 1_000_000;     // digit separators (7.4+)
$f = 3.14; $f = 1.2e3; $b = true;
$s = 'single'; $s = "double"; $n = null;
var_dump($i, $f, $s);      // types + values
get_debug_type($i);        // "int" (8.0+)
is_int($i); is_string($s); // type predicates
(int) '42abc';             // 42
```

إعلانات الأنواع:

```php
function f(int $a, ?string $b = null): void {}
function g(int|string $x): int|float {}
function h(Countable&ArrayAccess $x): void {}    // intersection, 8.1+
function j((A&B)|C $x): void {}                  // DNF, 8.2+
class C
{
    public readonly int $id;                     // 8.1+
    public const int LIMIT = 10;                 // typed constant, 8.3+
}
```


الأنواع الصارمة:

```php
declare(strict_types=1);
```

- يجب أن تكون العبارة الأولى في الملف.
- تؤثر في الاستدعاءات **الصادرة من** ذلك الملف؛ ووضع التحويل يختاره المتصل.
- دونها يُحوّل `"5"` إلى `int` لمعامل `int`؛ ومعها يُرمى `TypeError`.

التحويل الضمني (مقارنة مرنة `==`):

```php
"1" == "01";     // true  (numeric strings)
"10" == "1e1";   // true
100 == "1e2";    // true
0 == "foo";      // false (PHP 8; was true in PHP 7)
null == false;   // true
"abc" == 0;      // false (PHP 8)
```

فضّل دائمًا `===` و`!==`. حوّل صراحة بـ`(int)` و`(float)` و`(string)` و`(bool)` و`(array)` و`(object)`، أو بـ`intval()` و`floatval()` و`strval()`.

الثوابت:

```php
const MAX = 100;                 // compile-time, namespaced
define('APP_ENV', 'dev');        // runtime, global
defined('APP_ENV');
class Config
{
    public const DB = 'app';
    public const int LIMIT = 10; // 8.3+
}
Config::DB;
```

التعدادات (Enums) منذ 8.1:

```php
enum Suit
{
    case Hearts;
    case Spades;
}
enum Status: string
{
    case Active = 'active';
    case Banned = 'banned';
    public function label(): string
    {
        return match ($this) {
            self::Active => 'Active',
            self::Banned => 'Banned',
        };
    }
}
Status::from('active');      // Status::Active, throws ValueError
Status::tryFrom('nope');     // null
Status::cases();             // array of cases
Status::Active->value;       // 'active'
Status::Active->name;        // 'Active'
```

- التعدادات النقية بلا قيم داعمة؛ والمدعومة تستخدم `int` أو `string` فقط.
- يمكن للتعدادات تنفيذ واجهات واستخدام traits وتعريف دوال وثوابت؛ ولا يمكن توريثها أو إنشاؤها بـ`new`.
- الحالات كائنات مفردة (singletons)؛ وتُستخدم كمفاتيح مصفوفة فقط عبر `->value` أو `->name`.

للقراءة فقط (readonly):

```php
class Point
{
    public function __construct(
        public readonly float $x,
        public readonly float $y,
    ) {}
}
readonly class Vec            // 8.2+: every property is readonly
{
    public function __construct(public float $x) {}
}
```

- الخاصية readonly مكتوبة النوع، بلا قيمة افتراضية، ويمكن تهيئتها مرة واحدة من نطاق الصنف المعلن.
- يمكن لـ`clone` لكائن readonly إعادة تهيئة الخصائص داخل `__clone()` (منذ 8.3).

`match` (منذ 8.0):

```php
$label = match (true) {
    $n < 0 => 'neg',
    $n === 0 => 'zero',
    default => 'pos',
};
```

مقارنة صارمة بـ`===`، بلا تساقط (fallthrough)، ويجب أن تكون شاملة وإلا رُمي `UnhandledMatchError`. الأذرع تعبيرات.

عامل الأمان من null (منذ 8.0):

```php
$city = $user?->getAddress()?->city;
```

يختصر السلسلة كاملة عند أي رابط `null`.

المعاملات المسماة (منذ 8.0):

```php
htmlspecialchars($string, double_encode: false);
add(b: 2, a: 1);
```

بناء الدوال القابلة للاستدعاء من الدرجة الأولى (منذ 8.1):

```php
$len = strlen(...);
$len('abc');
$m = $obj->method(...);
$s = MyClass::staticMethod(...);
```

السمات (Attributes) منذ 8.0:

```php
#[Attribute(Attribute::TARGET_CLASS | Attribute::TARGET_METHOD)]
class Route
{
    public function __construct(public string $path) {}
}
#[Route('/users')]
class UserController {}
$ref = new ReflectionClass(UserController::class);
$route = $ref->getAttributes(Route::class)[0]->newInstance();
echo $route->path;
```

سمات مدمجة: `#[\Override]` (8.3)، و`#[\SensitiveParameter]` (8.2)، و`#[\AllowDynamicProperties]`، و`#[\ReturnTypeWillChange]`، و`#[\Deprecated]` (8.4).

الألياف (Fibers) منذ 8.1:

```php
$fiber = new Fiber(function (int $x): int {
    $y = Fiber::suspend($x + 1);
    return $y * 2;
});
$fiber->start(1); $fiber->resume(10); $fiber->getReturn(); // 2, then 20
```

تزامن تعاوني؛ المجدول (scheduler) من فضاء المستخدم (حلقة أحداث أو إطار عمل)، غير استباقي.

## 5) المتغيرات والثوابت والنطاق

```php
$a = 1;
$b = &$a;        // reference: both names share one value
$b = 2;          // $a === 2
unset($b);       // $a stays 2
$GLOBALS['x'] = 1;
function f(): void
{
    global $x;        // import from global scope
    $GLOBALS['x']++;
    static $calls = 0; // persists across calls in this process
    $calls++;
}
```

- للدوال نطاقها الخاص؛ ولا يوجد **نطاق كتلة (block scope)** — المتغيرات المعلنة داخل `if`/`for` تتسرب إلى الدالة المحيطة.
- المحليات `static` تعيش طوال العملية/الطلب، لا عبر الطلبات.
- المتغيرات الشاملة (superglobals): `$GLOBALS`، `$_SERVER`، `$_GET`، `$_POST`، `$_FILES`، `$_COOKIE`، `$_SESSION`، `$_REQUEST`، `$_ENV`.
- `isset($x)` خاطئة عند `null`؛ و`empty($x)` صادقة عند `null` و`false` و`0` و`0.0` و`""` و`"0"` و`[]`.
- متغيرات المتغيرات (`$$name`) صعبة القراءة وغير آمنة مع مدخلات المستخدم — تجنبها؛ والثوابت غير قابلة للتغيير، فضّل `const` واستخدم `define()` للتعريفات العامة/وقت التشغيل.
- بلا حجب كتلي (shadowing)؛ تلتقط closures ودوال الأسهم (arrow functions) صراحة أو تلقائيًا (انظر الدوال).

## 6) العوامل

```php
$a + $b; $a - $b; $a * $b; $a / $b; $a % $b; $a ** $b; intdiv(7, 2); fmod(7.5, 2);
$a = 1;
$a += 2; $a -= 1; $a *= 3; $a /= 2; $a %= 2; $a **= 2;
$s = 'a'; $s .= 'b';
$eq  = $a == $b;    // value, with juggling
$id  = $a === $b;   // type + value
$neq = $a != $b; $a <> $b; $a !== $b;
$cmp = $a <=> $b;   // -1, 0, 1
$and = $a && $b; $or = $a || $b; $not = !$a;
$and = $a and $b; $or = $a or $b; $xor = $a xor $b;
$bits = $a & $b; $bits = $a | $b; $bits = $a ^ $b; $bits = ~$a;
$bits = $a << 2; $bits = $a >> 2;
$r = $cond ? 'yes' : 'no';
$r = $a ?: 'fallback';       // falsy fallback
$r = $a ?? 'default';        // null coalescing
$a ??= 'default';
$ok = $obj instanceof Foo;
```

الأولوية من الأعلى إلى الأدنى:

| المستوى | العوامل |
|---|---|
| 1 | `clone`، `new` |
| 2 | `**` |
| 3 | `++`، `--`، `~`، التحويلات، `@` |
| 4 | `instanceof` |
| 5 | `!` |
| 6 | `*`، `/`، `%` |
| 7 | `+`، `-`، `.` |
| 8 | `<<`، `>>` |
| 9 | `<`، `<=`، `>`، `>=` |
| 10 | `==`، `!=`، `===`، `!==`، `<>`، `<=>` |
| 11 | `&` |
| 12 | `^` |
| 13 | `\|` |
| 14 | `&&` |
| 15 | `||` |
| 16 | `??` |
| 17 | `? :` |
| 18 | `=`، `+=`، `-=`، `*=`، `/=`، `.=`، `??=`، إلخ |
| 19 | `and` |
| 20 | `xor` |
| 21 | `or` |

- أولوية `.` أدنى من `+`/`-` منذ PHP 8.0: `"sum: " . $a + $b` تُقرأ `"sum: " . ($a + $b)`.
- يرتبط `and`/`or` أضعف من `=`: `$x = true and false` تُسند `true`.
- يكتم `@` التشخيصات؛ استخدمه فقط حول فشل متوقع وافحص القيمة المرجعة.

## 7) النصوص والتعامل مع النص

```php
$name = 'night';
$s1 = 'literal $name\n';        // no interpolation, literal backslash-n
$s2 = "hello $name\n";          // interpolates
$s3 = "hello {$user['name']}";  // complex syntax
$s4 = "escaped \$name";         // literal dollar
// heredoc (interpolates) and nowdoc (raw)
$text = <<<TXT
Hello $name
Line two
TXT;
$raw = <<<'TXT'
No $interpolation and no \n escape
TXT;
```

- هروب المزدوجة/heredoc: `\n \r \t \v \e \f \\ \$ \" \0..\777 \xNN \u{1F600}`.
- السلاسل المفردة تهرب فقط `\\` و`\'`.
- معرفات إغلاق heredoc/nowdoc قد تُزاح (indented) منذ 7.3؛ تُحذف الإزاحة.
- `"${name}"` مهجورة في 8.2 — استخدم `"{$name}"`.

التنسيق:

```php
printf("%s has %d items (%.2f)\n", $name, $count, $price);
$out = sprintf("%05d|%-10s", 42, 'left');
$msg = vsprintf('%s-%s', ['a', 'b']);
number_format(1234.5, 2, '.', ',');   // "1,234.50"
```

المحددات: `%s` نص، `%d` عدد صحيح، `%f` عشري، `%x`/`%X` سداسي عشري، `%o` ثماني، `%b` ثنائي، `%e` علمي، `%c` حرف، `%%` علامة مئوية حرفية. الأعلام: `-` يسار، `+` إشارة، `0` حشو أصفار، مسافة، و`'x` حرف حشو؛ ثم العرض و`.precision`.

دوال النص الأساسية:

```php
strlen($s); mb_strlen($s, 'UTF-8');
strtoupper($s); strtolower($s); ucfirst($s); ucwords($s); lcfirst($s);
mb_strtoupper($s, 'UTF-8'); mb_strtolower($s, 'UTF-8');
trim($s); ltrim($s); rtrim($s);           // default " \t\n\r\0\x0B"
trim($s, "/ \t");
str_contains($s, 'ell');                  // 8.0+
str_starts_with($s, 'ni');                // 8.0+
str_ends_with($s, 'ht');                  // 8.0+
strpos($s, 'ell'); stripos($s, 'ELL'); strrpos($s, 'l');
str_replace(['a', 'b'], ['x', 'y'], $s, $count);
str_ireplace('A', 'x', $s);
substr($s, 1, 3); mb_substr($s, 1, 3, 'UTF-8');
substr_replace($s, 'X', 1, 2); strtr($s, 'ab', 'xy');
str_repeat('-', 10); str_pad($s, 10, '.', STR_PAD_LEFT);
str_split($s, 2); explode(',', $csv, 3); implode(', ', $parts);
strrev($s); str_word_count($s); similar_text($a, $b); levenshtein($a, $b); // byte-wise, not grapheme-safe
nl2br($s); wordwrap($s, 72); strip_tags($s);
```

- تعيد `strpos()` القيمة `0` عند مطابقة في البداية — اختبر `!== false` أبدًا لا الصدق/الكذب.
- دوال البايتات (`strlen`، `substr`، `strrev`) خاطئة للنص متعدد البايتات؛ استخدم `mb_*`.
- `mbstring`: اضبط `mb_internal_encoding('UTF-8')`؛ واستخدم `mb_convert_encoding` و`mb_detect_encoding` و`mb_scrub` و`mb_str_split`.
- `htmlspecialchars($s, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8')` لمخرجات HTML؛ و`html_entity_decode()` لعكسها. `strip_tags()` ليست دفاعًا ضد XSS.
- `addslashes()` ليست هروب SQL؛ استخدم عبارات مهيأة (prepared statements).
- `parse_str($query, $out)` يحلل سلاسل الاستعلام؛ و`parse_url($url)` يفكك الروابط.

التعبيرات النمطية:

```php
preg_match('/^[a-z]+$/i', $s);              // 1, 0, or false
preg_match_all('/(\d+)/', $s, $m);          // $m[0], $m[1]
preg_replace('/\s+/', ' ', $s);
preg_replace_callback('/\d+/', fn($m) => $m[0] * 2, $s);
preg_split('/[,;]/', $s);
preg_quote($s, '/');
preg_last_error_msg();                      // 8.0+
```

- المحددات: `/ # ~`؛ المعدّلات: `i` غير حساس لحالة الأحرف، `m` متعدد الأسطر، `s` النقطة تطابق سطرًا جديدًا، `x` ممتد، `u` UTF-8، `D` دولار يطابق النهاية فقط.
- المراسي `^ $ \A \z`، والأصناف `\d \w \s`، والمكمّمات `* + ? {n,m}` مع كسل `?`، والمجموعات `(...)`، والمسماة `(?P<name>...)`، والتطلع حول `(?=...) (?!...) (?<=...) (?<!...)`.
- أضف `u` لليونيكود؛ وافحص `preg_match() === false` بحثًا عن أخطاء النمط.
- لـPCRE حدود تراجع (backtracking) مثل `pcre.backtrack_limit`؛ تجنب أنماطًا كارثية مثل `/(a+)+$/`.

## 8) المصفوفات

المصفوفة في PHP خريطة تجزئة مرتبة: مفاتيحها `int` أو `string`، ويُحفظ ترتيب الإدخال. تؤدي دور القائمة والخريطة والمكدس والطابور والمجموعة معًا.

```php
$list = [1, 2, 3];
$map  = ['a' => 1, 'b' => 2];
$list[] = 4;              // append
$list[0]; $map['a'];
count($list);             // O(1)
array_is_list($list);     // true for 0..n-1 keys, 8.1+
// key casting
$arr = [
    "8"  => 'a',   // int 8
    "08" => 'b',   // string "08"
    8.7  => 'c',   // int 8 (overwrites)
    true => 'd',   // int 1
    null => 'e',   // ""
];
```

الإضافة والحذف والشريحة:

```php
array_push($a, 4, 5); array_pop($a);
array_shift($a); array_unshift($a, 0);
array_slice($a, 1, 2, true);        // preserve_keys = true
array_splice($a, 1, 1, ['x']);      // remove + insert
unset($a[1]);                       // leaves a gap
$a = array_values($a);              // reindex
$merged = [...$a, ...$b];           // spread; string keys allowed 8.1+
$union  = $a + $b;                  // left operand wins, no reindex
```

الفرز (في المكان، يعيد `bool`، مستقر منذ 8.0):

```php
sort($a); rsort($a);                // by value, reindex
asort($a); arsort($a);              // by value, keep keys
ksort($a); krsort($a);              // by key
usort($a, fn($x, $y) => $x <=> $y);
uasort($a, fn($x, $y) => $x['n'] <=> $y['n']);
uksort($a, 'strcmp'); natsort($a); natcasesort($a);
array_multisort($volumes, SORT_DESC, $editions, SORT_ASC);
```

- تعيد مقارنات `usort`/`uasort` عددًا سالبًا/صفريًا/موجبًا؛ عامل السفينة `<=>` مثالي لها.
- للكائنات: `usort($users, fn($a, $b) => $a->age <=> $b->age);`
- `sort()` يدمر المفاتيح؛ استخدم `asort()` أو `ksort()` للإبقاء عليها.

الدوال الوظيفية والمساعدة:

```php
array_map(fn($x) => $x * 2, $list);
array_map(null, $a, $b);                 // zip into pairs
array_filter($list, fn($x) => $x > 1);   // preserves keys
array_filter($list);                     // drops falsy values
array_reduce($list, fn($carry, $x) => $carry + $x, 0);
array_walk($a, function (&$v, $k) { $v = "$k=$v"; });
array_walk_recursive($a, fn(&$v) => $v = trim($v));
array_column($rows, 'name', 'id');
array_combine($keys, $values);
array_flip($a);
array_unique($a);
array_intersect($a, $b); array_diff($a, $b); array_intersect_key($a, $b); array_diff_key($a, $b);
array_sum($a); array_product($a); array_count_values($a); array_keys($a); array_values($a); array_key_exists('a', $a); isset($a['a']);
array_key_first($a); array_key_last($a);
array_chunk($a, 2, true); array_pad($a, 5, 0);
array_fill(0, 3, 'x'); range(1, 10, 2);
in_array($x, $a, true); array_search($x, $a, true);
compact('a', 'b'); extract($data, EXTR_SKIP);
```

- `in_array`/`array_search` تعقيدها O(n)؛ لفحوص عضوية متكررة ابنِ `$set = array_flip($values)` واستخدم `isset($set[$x])` بتعقيد O(1) تقريبًا.
- `array_filter` تُبقي المفاتيح؛ اتصل بـ`array_values()` إن احتجت قائمة متراصة.
- `array_unique` تقارن كسلاسل افتراضيًا؛ مرر `SORT_REGULAR` لمقارنة قيم مرنة.
- `isset()` أسرع لكنها خاطئة لقيم `null`؛ و`array_key_exists()` تميز `null` من الغياب.

النشر والتفكيك:

```php
function sum(int ...$nums): int { return array_sum($nums); }
sum(...[1, 2, 3]);
[$first, , $third] = $list;
['a' => $a, 'b' => $b] = $map;
foreach ($rows as ['id' => $id, 'name' => $name]) {}
```

المراجع داخل المصفوفات:

```php
foreach ($items as &$item) {
    $item *= 2;
}
unset($item);                    // critical: break the last reference
function addOne(array &$a): void { $a[] = 1; }
```

- إسناد المصفوفات ينسخ كسولًا (copy-on-write)؛ والكائنات داخلها مقابض (handles) وتبقى مشتركة.
- `$b = $a` على مصفوفة ينشئ نسخة عند أول كتابة؛ وعلى كائن يشير إلى النسخة نفسها (alias).

## 9) التحكم في التدفق

```php
if ($x > 0) {
    // ...
} elseif ($x === 0) {
    // ...
} else {
    // ...
}
$r = $cond ? 'yes' : 'no';
$r = $x ?? 'default';
switch ($x) {
    case 1:
    case 2:
        echo 'small';
        break;
    default:
        echo 'other';
}
```

يقارن `switch` مقارنة مرنة (`==`)؛ استخدم `match` للمقارنة الصارمة ونتائج التعبيرات.

```php
$label = match ($status) {
    'a', 'b' => 'ok',
    'c' => 'warn',
    default => 'unknown',
};
for ($i = 0; $i < 10; $i++) {}
foreach ($arr as $value) {}
foreach ($arr as $key => $value) {}
while ($cond) {}
do {} while ($cond);
```

- `break;` يخرج من أقرب حلقة/`<switch>`؛ و`break 2;` يخرج مستويين؛ والأمر نفسه مع `continue 2;`.
- `goto` موجود لكنه منفّر.
- صياغة القوالب: `if (...): ... endif;`، و`foreach (...): ... endforeach;`، و`while (...): ... endwhile;`؛ وبلا بند `else` للحلقات وبلا حلقات مسماة، أعِد الهيكلة بدوال أو أعلام.
- `declare(ticks=1)` متخصص (معالجة إشارات)؛ تجنبه في كود التطبيق.

## 10) الدوال

```php
function add(int $a, int $b = 0): int
{
    return $a + $b;
}
add(1); add(1, 2);      // 1, 3
add(b: 2, a: 1);        // named arguments, 8.0+
function sum(int ...$nums): int
{
    return array_sum($nums);
}
sum(1, 2, 3);
function fail(string $msg): never      // 8.1+
{
    throw new RuntimeException($msg);
}
```

- يجب أن تكون القيم الافتراضية تعبيرات ثوابت (`new` مسموح في المهيئات منذ 8.1)؛ والمعامل القابل للـnull: `?int $x` أو `int|null $x`.
- بلا تحميل زائد (overloading) للدوال: استخدم أنواع اتحاد أو معاملات اختيارية أو variadics؛ و`void` لا تعيد شيئًا بينما `never` يجب ألا تعود أو تتسرب.
- المعاملات والقيم المرجعة بالمرجع:

```php
function addOne(array &$a): void { $a[] = 1; }
function &first(array &$a): mixed { return $a[0]; }
```

الـclosures ودوال الأسهم:

```php
$factor = 3;
$mul = function (int $x) use ($factor): int {
    return $x * $factor;
};
$bump = function () use (&$factor): void {
    $factor++;
};
$arrow = fn(int $x): int => $x * $factor;   // captures by value automatically
$pure  = static fn(int $x): int => $x + 1;  // no $this binding
```

- تلتقط `use` بالقيمة وقت التعريف؛ و`use (&$x)` تلتقط بالمرجع.
- تلتقط دوال الأسهم بالقيمة تلقائيًا، وتحتوي تعبيرًا واحدًا، ولا تستطيع تعديل المتغيرات الخارجية.
- يُربط `$this` بالكائن المحيط إلا إذا كانت الـclosure `static`.

القابلات للاستدعاء (Callables):

```php
$f = 'strlen';                 $f('abc');
$f = [new Foo(), 'bar'];       $f = ['Foo', 'staticBar'];
$f = fn() => 1;
$f = strlen(...);              // first-class callable, 8.1+
is_callable($f);
call_user_func($f, 'a');
array_map('trim', $list);
Closure::fromCallable('strlen');
```

المولدات (Generators):

```php
function gen(int $n): Generator
{
    for ($i = 0; $i < $n; $i++) {
        $sent = yield $i => $i * 2;   // key => value
    }
    return 'done';
}
foreach (gen(3) as $k => $v) {
    // 0 => 0, 1 => 2, 2 => 4
}
$g = gen(3);
$g->current(); $g->next(); $g->send('x'); $g->getReturn();
```

- `yield` يوقف الدالة ويستأنفها عند التكرار؛ وتبقى الذاكرة O(1) للتيارات.
- `yield from $other;` يفوّض إلى مولد/قابل للتكرار آخر.
- المولدات مثيلات `Iterator`؛ لا يمكن إعادة لفّها بعد البدء.
- العودية (recursion) تعمل اعتياديًا؛ PHP بلا تحسين استدعاء ذيلي (tail-call)، فالعودية العميقة تخاطر بنفاد المكدس/الذاكرة. فضّل التكرار أو المولدات للأعماق الكبيرة.

## 11) مساحات الأسماء والتحميل التلقائي وComposer

```php
namespace App\Service;
use App\Model\User;
use App\Model\{Order, Invoice};
use function App\Util\slug;
use const App\Config\DEBUG;
class Mailer
{
    public function send(User $user): void {}
}
```

- مساحة أسماء واحدة لكل ملف؛ صياغة الأقواس تسمح بعدة لكنها نادرة.
- الأسماء المؤهلة بالكامل تبدأ بـ`\` (`\strlen`، `\App\Model\User`)؛ و`namespace\Foo` نسبي للمساحة الحالية.
- `use ... as Alias;` يسمّي الأصناف والدوال والثوابت بأسماء مستعارة.
- مساحات الأسماء منطقية؛ PSR-4 يربط بوادئ المساحات بالأدلة.

PSR-4 في `composer.json`:

```json
{
  "autoload": {
    "psr-4": { "App\\": "src/" },
    "files": ["src/helpers.php"],
    "classmap": ["legacy/"]
  },
  "autoload-dev": {
    "psr-4": { "Tests\\": "tests/" }
  }
}
```

- الصنف `App\Service\Mailer` يعيش في `src/Service/Mailer.php` ويجب أن يطابق اسم الملف اسم الصنف؛ وشغّل `composer dump-autoload` بعد تغيير القواعد (`-o` يبني خريطة أصناف).
- يحمّل `files` الدوال/الثوابت مبكرًا؛ ويمسح `classmap` الأدلة بحثًا عن أي أصناف PHP.

سير عمل Composer:

```bash
composer init --name=acme/app --type=project
composer require psr/log:^3.0
composer require --dev phpunit/phpunit:^11
composer install --no-dev --optimize-autoloader
composer update --with-dependencies
composer dump-autoload -o --classmap-authoritative
composer validate
composer audit
composer why-not php 8.2
```

السكربتات:

```json
"scripts": {
  "test": "phpunit",
  "stan": "phpstan analyse",
  "cs": "php-cs-fixer fix --dry-run --diff"
}
```

ينفّذ `composer run test` (أو `composer test`) السكربت. يدعم Composer أيضًا `create-project` والمستودعات الخاصة ومستودعات المسارات و`COMPOSER_AUTH` للرموز.

## 12) البرمجة كائنية التوجه (OOP)

```php
abstract class Shape
{
    abstract public function area(): float;
    public function describe(): string
    {
        return static::class . ': ' . $this->area();
    }
}
interface HasPerimeter
{
    public function perimeter(): float;
}
trait Loggable
{
    public function log(string $message): void
    {
        echo $message;
    }
}
final class Circle extends Shape implements HasPerimeter
{
    use Loggable;
    public function __construct(private float $radius) {}
    public function area(): float
    {
        return M_PI * $this->radius ** 2;
    }
    public function perimeter(): float
    {
        return 2 * M_PI * $this->radius;
    }
}
```

- الرؤية: `public` و`protected` و`private` على الخصائص والدوال والثوابت؛ وترقية معامل الباني (constructor promotion، منذ 8.0) تعلن الخصائص وتسندها في مكان واحد — اجمعها مع `readonly`.
- `parent::` تستدعي تنفيذ الأب؛ و`self::` الصنف المعلن؛ و`static::` الصنف وقت التشغيل (ربط ساكن متأخر).
- `final` يمنع التوريث/التجاوز (`final const` منذ 8.1)؛ والأصناف المجردة تستطيع حمل الحالة ودوال ملموسة، والواجهات تعرّف العقود والثوابت والصنف قد ينفذ عدة.
- الـtraits توفر إعادة استخدام أفقية؛ حسم التعارضات صراحة:

```php
class C {
    use A, B {
        A::hello insteadof B;
        B::hello as helloB;
    }
}
```

- قد تعلن الـtraits دوال مجردة وخصائص وثوابت (منذ 8.2).
- قد تعلن الواجهات ثوابت ودوال ساكنة؛ ولا تستطيع حمل حالة.

الأعضاء الساكنة والربط الساكن المتأخر:

```php
class Model
{
    protected static string $table = 'models';
    public static function table(): string
    {
        return static::$table;      // late static binding
    }
}
class User extends Model
{
    protected static string $table = 'users';
}
User::table();   // "users"
```

الدوال السحرية:

| الدالة | الغرض |
|---|---|
| `__construct(...)` | التهيئة |
| `__destruct()` | التنظيف عند جمع الكائن |
| `__get($name)` | قراءة خاصية غير ميسّرة/غير معرفة |
| `__set($name, $value)` | كتابة خاصية غير ميسّرة/غير معرفة |
| `__isset($name)` / `__unset($name)` | `isset()`/`unset()` على خصائص غير ميسّرة |
| `__call($name, $args)` | استدعاء دالة مثيل غير ميسّرة/غير معرفة |
| `__callStatic($name, $args)` | مثلها للدوال الساكنة |
| `__invoke(...$args)` | استخدام الكائن كدالة |
| `__toString(): string` | التحويل إلى نص (ينفذ `Stringable`) |
| `__clone()` | تخصيص الاستنساخ |
| `__serialize()` / `__unserialize(array $data)` | خطافات `serialize()`/`unserialize()` |
| `__debugInfo(): ?array` | مخرجات `var_dump()` |

```php
class Money
{
    public function __construct(private int $cents) {}
    public function __toString(): string
    {
        return number_format($this->cents / 100, 2);
    }
    public function __invoke(int $qty): int
    {
        return $this->cents * $qty;
    }
}
$m = new Money(1250);
echo $m;          // 12.50
$m(3);            // 3750
```

الأصناف المجهولة:

```php
$logger = new class('app') implements LoggerInterface {
    public function __construct(private string $channel) {}
    public function log(string $message): void {}
};
```

- تُقارن الكائنات بالهوية بـ`===`؛ وتقارن `==` الصنف والخصائص عوديًا.
- `clone` سطحي؛ نفّذ `__clone()` للنسخ العميق.
- `instanceof`، `get_class()`، `::class`، `get_parent_class()`، `is_a()`، `is_subclass_of()`.
- أنواع الإرجاع متغايرة (covariant) وأنواع المعاملات مخالفة (contravariant) منذ 7.4؛ ونوع إرجاع `static` منذ 8.0.
- فضّل التركيب (composition) وحقن الباني على التوريث العميق.
- `readonly class` (8.2) يجعل كل خاصية readonly.
- خطافات الخصائص والرؤية غير المتناظرة (8.4):

```php
class Product
{
    public string $label {
        get => strtoupper($this->name);
        set (string $value) { $this->name = $value; }
    }
    public function __construct(public string $name) {}
}
```

في 8.4 أيضًا: رؤية غير متناظرة مثل `public private(set) int $count` — قراءة عامة وكتابة خاصة. ملاحظة إصدار: خطافات الخصائص تتوفر منذ 8.4 فقط؛ لا تستخدمها مع هدف 8.2/8.3.

## 13) الأنواع العامة (Generics)

PHP بلا أنواع عامة أصلية. أقرب الأدوات تعليقات PHPDoc يفهمها PHPStan/Psalm وواجهات وقت تشغيل:

```php
/**
 * @template T
 * @param T $value
 * @return T
 */
function identity(mixed $value): mixed
{
    return $value;
}
/** @param array<int, User> $users */
function countUsers(array $users): int
{
    return count($users);
}
/**
 * @extends Collection<User>
 */
final class UserCollection extends Collection {}
```

- `@template` و`@extends` و`@implements` و`@use` و`@param-out` و`@phpstan-type` و`@psalm-type` للتحليل فقط.
- وقت التشغيل بلا إعادة تجسيد (reification) وبلا `instanceof T` وبلا تخصص (specialization)؛ والمجموعات الآمنة نوعيًا تعتمد docblocks + تحليل ساكن + فحوص `instanceof`.

## 14) الأخطاء والاستثناءات

```text
Throwable
├── Error: TypeError, ValueError, ArithmeticError→DivisionByZeroError, ParseError/CompileError, AssertionError, UnhandledMatchError
└── Exception: RuntimeException (PDOException, JsonException, UnexpectedValueException), LogicException (InvalidArgumentException, DomainException, LengthException, OutOfRangeException), ErrorException
```

```php
try {
    $x = intdiv(10, 0);
} catch (DivisionByZeroError | ValueError $e) {
    error_log($e->getMessage());
} catch (Throwable $e) {
    throw new RuntimeException('wrapped', previous: $e);
} finally {
    // always runs, even on return/throw
}
```

- `throw` تعبير منذ 8.0: `$x = $ok ?: throw new RuntimeException('bad');`
- التقط الصنف الأكثر خصوصية أولًا؛ `Throwable` يلتقط `Error` و`Exception` معًا.
- أعضاء `Exception`: `getMessage()`، `getCode()`، `getFile()`، `getLine()`، `getTrace()`، `getPrevious()`.
- لا تبتلع الاستثناءات صامتًا أبدًا؛ سجّل بسياق وأعِد الرمي أو حوّل عند الحدود.

استثناء مخصص:

```php
class PaymentFailed extends RuntimeException
{
    public function __construct(public readonly string $reason)
    {
        parent::__construct("Payment failed: $reason");
    }
}
```

معالجات عامة:

```php
set_error_handler(function (int $no, string $str, string $file, int $line): bool {
    throw new ErrorException($str, 0, $no, $file, $line);
});
set_exception_handler(function (Throwable $e): void {
    error_log((string) $e);
    http_response_code(500);
});
register_shutdown_function(function (): void {
    $err = error_get_last();
    if ($err && in_array($err['type'], [E_ERROR, E_PARSE], true)) { error_log($err['message']); }
});
```

- `error_reporting(E_ALL)` في التطوير؛ في الإنتاج: `display_errors=Off` و`log_errors=On`.
- `trigger_error('message', E_USER_WARNING)` يرفع تشخيصًا على مستوى المستخدم؛ و`@$expr` يكتم التشخيصات فتجنبه وعالج الشرط.
- `assert($cond, 'message')` يخضع لـ`zend.assertions` (`1` في التطوير، `-1` في الإنتاج).
- `error_clear_last()`، `error_get_last()`، `error_log()` هي واجهة الأخطاء منخفضة المستوى.
- الأخطاء القاتلة (`E_ERROR`، `E_PARSE`) تتجاوز `set_error_handler`؛ استخدم دوال الإغلاق والسجلات.

## 15) نموذج الذاكرة

- تُخزّن القيم في حاويات `zval`: وسم نوع وقيمة وعدّ مراجع.
- السلاسل والمصفوفات والكائنات على الكومة ومعدودة المراجع؛ والقياسيات تعيش داخل الـzval.
- المصفوفات نسخ عند الكتابة (copy-on-write): `$b = $a` تشارك التخزين حتى يعدّل أحدهما.
- الكائنات بمعنويات المقبض: `$b = $a` اسم مستعار للمثيل نفسه؛ و`clone` ينسخه.
- المراجع (`&`) تنشئ أسماء مستعارة، وتعطل بعض تحسينات النسخ، وقد تسرب عبر `foreach`؛ دائمًا نفّذ `unset()` لمتغير الحلقة.
- الدورات (كائن ↔ كائن) يجمعها GC الدورات؛ اضبط بـ`gc_enable()` و`gc_collect_cycles()` و`gc_status()` و`gc_mem_caches()`.
- افحص بـ`memory_get_usage(true)` و`memory_get_peak_usage(true)` و`memory_limit`.
- `unset()` يسقط مرجعًا وتعود الذاكرة لمخصص PHP لا بالضرورة إلى نظام التشغيل؛ واستخدم المولدات و`SplFixedArray` و`WeakMap` (منذ 8.0) لإبقاء البنى الكبيرة صغيرة.
- بلا `free()` يدوي؛ إضافات أصلية قد تسرب رغم ذلك وتحتاج valgrind.

## 16) الإدخال والإخراج والملفات

```php
$text = file_get_contents('data.txt');
file_put_contents('out.txt', "hello\n", FILE_APPEND | LOCK_EX);
$lines = file('data.txt', FILE_IGNORE_NEW_LINES | FILE_SKIP_EMPTY_LINES);
$fh = fopen('data.txt', 'rb');
if ($fh === false) {
    throw new RuntimeException('cannot open file');
}
while (($line = fgets($fh)) !== false) {
    echo $line;
}
fwrite($fh, 'x');
rewind($fh);
fseek($fh, 0, SEEK_END); $size = ftell($fh);
flock($fh, LOCK_EX);
fclose($fh);
```

الأوضاع: `r` قراءة، `r+` قراءة/كتابة، `w` قطع/كتابة، `w+`، `a` إلحاق، `a+`، `x` إنشاء حصري، `x+`، `c` إنشاء بلا قطع، `c+`. أضف `b` للثنائي (لا أثر له في Unix). دوال أخرى: `file()`، `readfile()`، `fpassthru()`، `stream_get_contents()`، `fgetc()`، `fgets()`، `fread()`.

CSV:

```php
$fh = fopen('data.csv', 'r');
while (($row = fgetcsv($fh, null, ',', '"', '\\')) !== false) {
    [$id, $name] = $row;
}
fclose($fh);
$out = fopen('out.csv', 'w'); fputcsv($out, ['id', 'name']); fclose($out);
```

JSON وINI والتسلسل:

```php
$json = json_encode(
    $data,
    JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES
);
$data = json_decode($json, true, 512, JSON_THROW_ON_ERROR);
json_validate($json);          // 8.3+
json_last_error_msg();         // when not using JSON_THROW_ON_ERROR
```

- أعلام مفيدة: `JSON_PRETTY_PRINT`، `JSON_PRESERVE_ZERO_FRACTION`، `JSON_INVALID_UTF8_SUBSTITUTE`؛ و`json_decode(..., true)` يعيد مصفوفات وبدونه كائنات (`stdClass`).
- INI: `parse_ini_file('app.ini', true, INI_SCANNER_TYPED)`؛ و`parse_ini_string()`.
- التسلسل: `serialize()`/`unserialize()`، و`var_export()`، وإضافة `igbinary` للسرعة. لا تُمرر `unserialize()` على بيانات غير موثوقة أبدًا (حقن كائنات)؛ فضّل JSON.

المسارات والأدلة:

```php
__DIR__; __FILE__; dirname(__DIR__); DIRECTORY_SEPARATOR;
pathinfo('/a/b.txt', PATHINFO_EXTENSION);
basename('/a/b.txt'); dirname('/a/b.txt');
realpath('./data');                    // false if missing
sys_get_temp_dir(); tempnam(sys_get_temp_dir(), 'app');
mkdir('/app/storage/cache', 0775, true); glob('/app/src/*.php');
rmdir($dir); unlink($file); rename($a, $b); copy($a, $b);
file_exists($p); is_file($p); is_dir($p);
filesize($p); filemtime($p); chmod($p, 0644); touch($p);
```

- المكررات: `FilesystemIterator`، `RecursiveDirectoryIterator`، `RecursiveIteratorIterator`.

التضمين/الطلب:

```php
require __DIR__ . '/config.php';   // fatal if missing
include 'optional.php';            // warning if missing
require_once __DIR__ . '/bootstrap.php';
$value = include 'return.php';     // include returns a value
```

- ينفّذ `include`/`require` الملف في النطاق الحالي؛ و`*_once` يمنع التكرار.
- المسارات النسبية تحل مقابل دليل العمل و`include_path`؛ ثبّتها دائمًا بـ`__DIR__`.
- لا تبنِ مسارات تضمين من مدخل مستخدم أبدًا (LFI/RFI).

الرفع:

```php
if (($_FILES['avatar']['error'] ?? UPLOAD_ERR_NO_FILE) !== UPLOAD_ERR_OK) {
    throw new RuntimeException('upload failed');
}
$tmp  = $_FILES['avatar']['tmp_name'];
$size = $_FILES['avatar']['size'];
if (!is_uploaded_file($tmp) || $size > 2_000_000) {
    throw new RuntimeException('invalid upload');
}
$finfo = new finfo(FILEINFO_MIME_TYPE);
$mime  = $finfo->file($tmp);
if (!in_array($mime, ['image/jpeg', 'image/png'], true)) {
    throw new RuntimeException('bad type');
}
$name = bin2hex(random_bytes(16)) . '.jpg';
move_uploaded_file($tmp, __DIR__ . '/../storage/' . $name);
```

- لا تثق بـ`$_FILES['name']` أبدًا؛ ولّد اسمًا عشوائيًا واحفظ الأصلي في DB.
- تحقق بالمحتوى (`finfo`) لا بالامتداد وافرض الحجم في `php.ini` (`upload_max_filesize`، `post_max_size`)؛ وخزّن خارج جذر الويب ولا تنفّذ الملفات المرفوعة أبدًا بأذونات مقيدة.
- تيارات CLI: `STDIN`، `STDOUT`، `STDERR`، و`fgets(STDIN)`، و`readline()`، و`php://stdin`، و`php://stdout`، و`php://stderr`، و`php://memory`، و`php://temp`.

### التاريخ والوقت والرياضيات والعشوائية والبيئة

```php
$now = new DateTimeImmutable('now', new DateTimeZone('UTC'));
$later = $now->modify('+1 day');
$diff = $now->diff($later);
echo $later->format(DATE_ATOM);
$ts = time(); $micro = microtime(true);
$formatted = date('Y-m-d H:i:s', $ts);
$int = random_int(1, 100);          // CSPRNG
$bytes = random_bytes(32);
$hex = bin2hex($bytes);
$b64 = base64_encode('hello');
$hash = hash('sha256', $data);
$hmac = hash_hmac('sha256', $data, $key);
$rounded = round(1.5); $ceil = ceil(1.2); $floor = floor(1.8);
$max = max(1, 5, 3); $min = min(1, 5, 3);
$pow = 2 ** 10; $abs = abs(-7);
$value = getenv('APP_ENV') ?: ($_ENV['APP_ENV'] ?? 'production');
$args = $GLOBALS['argv'];
exit(0);
```

- فضّل `DateTimeImmutable` للعمليات بلا آثار جانبية؛ و`modify` تعيد مثيلًا جديدًا. اضبط `date.timezone` في ini ولا تعتمد الافتراضي.
- للعشوائية الآمنة تشفيريًا استخدم `random_int` و`random_bytes`؛ `mt_rand` و`rand`/`shuffle` غير مناسبة للأسرار والرموز.
- لا توجد UUID في النواة؛ اصنع UUIDv4 من `random_bytes(16)` بتنسيق يدوي، أو استخدم مكتبة مثل Symfony UID.
- اقرأ أسرار/إعدادات البيئة عبر `getenv()` أو `$_ENV` (حسب `variables_order`)؛ ولا تضع الأسرار في الكود أو Git. في CLI: `$argv`/`$argc` (مع `isset($GLOBALS['argv'])` خارج CLI).
- رموز الخروج: `exit(0)` نجاح، و`exit(1)` فشل عام؛ وثّق رموز أداتك في `--help`.

جولة سريعة في المكتبة القياسية (الأكثر فائدة يوميًا): `count` و`in_array` و`array_map`/`array_filter` للمصفوفات؛ `preg_match` و`mb_strlen` و`trim` للنصوص؛ `json_encode`/`json_decode` و`hash_hmac` و`random_bytes` للبيانات والأمن؛ `file_get_contents` و`fopen`/`fgets` للملفات؛ `filter_var` للتحقق؛ `DateTimeImmutable` للوقت؛ `password_hash`/`password_verify` لكلمات السر؛ `curl_init`/`curl_exec` للشبكة؛ `mb_convert_encoding` للترميزات؛ `parse_url` و`http_build_query` للروابط؛ `iterator_to_array` و`SplFixedArray`/`WeakMap` للبنى الكبيرة.

## 17) تطوير الويب

وحدة التحكم الأمامية (`public/index.php`):

```php
<?php
declare(strict_types=1);
$method = $_SERVER['REQUEST_METHOD'];
$path   = parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH);
$body   = file_get_contents('php://input');
header('Content-Type: application/json; charset=utf-8');
http_response_code(200);
echo json_encode(['method' => $method, 'path' => $path], JSON_THROW_ON_ERROR);
```

المتغيرات الشاملة:

| المتغير | المحتوى |
|---|---|
| `$_GET` | معاملات سلسلة الاستعلام |
| `$_POST` | جسم النموذج (`application/x-www-form-urlencoded`، `multipart/form-data`) |
| `$_FILES` | بيانات وصفية للملفات المرفوعة |
| `$_COOKIE` | الكوكيز |
| `$_SESSION` | بيانات الجلسة الخادمية |
| `$_SERVER` | الترويسات والطريقة والـURI ومسار السكربت والـIP |
| `$_ENV` | متغيرات البيئة (حسب `variables_order`) |
| `$_REQUEST` | GET/POST/COOKIE مدمجة — تجنبها |

- تحقق بـ`filter_input(INPUT_GET, 'id', FILTER_VALIDATE_INT)` أو `filter_var($email, FILTER_VALIDATE_EMAIL)`.
- `$_SERVER['REMOTE_ADDR']` هو النظير؛ خلف بروكسي ثق فقط بمعالجة `X-Forwarded-For` مضبوطة.

الترويسات والحالة وإعادة التوجيه:

```php
header('Content-Type: text/html; charset=utf-8');
header('X-Content-Type-Options: nosniff');
http_response_code(404);
header('Location: /login', true, 302);
exit; // headers_sent() is true after output started
```

- يجب أن يعمل `header()` قبل أي مخرجات (استخدم تخزينًا مؤقتًا عند اللزوم) ونفّذ `exit` دائمًا بعد إعادة التوجيه.
- تضبط `http_response_code()` الحالة؛ ويعمل أيضًا `header('HTTP/1.1 404 Not Found')`.

الكوكيز:

```php
setcookie('theme', 'dark', [
    'expires'  => time() + 3600,
    'path'     => '/',
    'domain'   => 'example.com',
    'secure'   => true,
    'httponly' => true,
    'samesite' => 'Lax',
]);
$_COOKIE['theme'] ?? 'light';
```

الجلسات:

```php
session_start([
    'cookie_httponly' => true,
    'cookie_secure'   => true,
    'cookie_samesite' => 'Lax',
    'use_strict_mode' => true,
]);
$_SESSION['user_id'] = $userId;
session_regenerate_id(true);   // on login and privilege change
session_destroy();             // on logout
```

- إعدادات الجلسة في `php.ini`: `session.save_path`، `session.gc_maxlifetime`، `session.use_strict_mode=1`، `session.cookie_httponly=1`، `session.cookie_secure=1`، `session.cookie_samesite=Lax`.
- النشر متعدد الخوادم يحتاج تخزين جلسات مشتركًا (Redis، قاعدة بيانات) أو رموزًا موقعة بلا حالة.
- دفاع تثبيت الجلسة (session fixation): جدّد المعرف عند تسجيل الدخول واحذف البيانات القديمة.

التخزين المؤقت للمخرجات:

```php
ob_start();
echo 'captured';
$content = ob_get_clean();
ob_end_flush();
```

CSRF:

```php
// issue (once per session)
$_SESSION['csrf'] ??= bin2hex(random_bytes(32));
$token = htmlspecialchars($_SESSION['csrf'], ENT_QUOTES, 'UTF-8');
echo '<input type="hidden" name="csrf" value="' . $token . '">';
// verify on state-changing requests
if (!hash_equals($_SESSION['csrf'] ?? '', $_POST['csrf'] ?? '')) {
    http_response_code(419);
    exit('CSRF token mismatch');
}
```

- استخدم رمزًا واحدًا لكل جلسة أو نموذج؛ وقارن بـ`hash_equals()` لتجنب تسرب التوقيت.
- `SameSite=Lax` يخفف كثيرًا من CSRF لكنه ليس بديلًا كاملًا عن الرموز؛ واشترط POST للتعديلات وارفض تغييرات الحالة عابرة الأصل.

تهريب XSS:

```php
function e(string $value): string
{
    return htmlspecialchars($value, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8');
}
```

- اهرب عند الإخراج، في السياق الصحيح (نص HTML، سمة، رابط، JavaScript، CSS).
- لا تستخدم `strip_tags()` كحد أمني؛ استخدم مكتبة تعقيم للـHTML الغني، وأضف `Content-Security-Policy` لتقليل الأثر وتجنب السكربتات المضمنة (inline).

كلمات السر:

```php
$hash = password_hash($password, PASSWORD_DEFAULT);
$ok   = password_verify($password, $hash);
if (password_needs_rehash($hash, PASSWORD_DEFAULT)) {
    $hash = password_hash($password, PASSWORD_DEFAULT);
    // persist new hash
}
```

- `PASSWORD_DEFAULT` هي bcrypt اليوم (`PASSWORD_ARGON2ID` إن بُنيت PHP بدعم Argon2)؛ ولا تستخدم `md5()`/`sha1()` لكلمات السر أبدًا، وأضف تحديد معدل وMFA للحسابات الحساسة.
- قارن الرموز/الأسرار بـ`hash_equals()` لا بـ`===`.

PDO مع العبارات المهيأة:

```php
$pdo = new PDO(
    'mysql:host=127.0.0.1;dbname=app;charset=utf8mb4',
    $user,
    $pass,
    [
        PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
        PDO::ATTR_EMULATE_PREPARES   => false,
    ]
);
$stmt = $pdo->prepare('SELECT * FROM users WHERE email = :email AND active = 1');
$stmt->execute(['email' => $email]);
$user  = $stmt->fetch(); $rows  = $stmt->fetchAll();
$count = $stmt->rowCount(); $id = $pdo->lastInsertId();
```

المعاملات:

```php
$pdo->beginTransaction();
try {
    // multiple statements
    $pdo->commit();
} catch (Throwable $e) {
    $pdo->rollBack();
    throw $e;
}
```

mysqli:

```php
mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT);
$mysqli = new mysqli('127.0.0.1', $user, $pass, 'app');
$stmt = $mysqli->prepare('SELECT id FROM users WHERE email = ?');
$stmt->bind_param('s', $email);
$stmt->execute();
```

- العبارات المهيأة تربط **القيم** فقط؛ أسماء الجداول/الأعمدة واتجاهات `ORDER BY` تحتاج قائمة سماح (whitelist).
- لا تدمج المدخلات في SQL أبدًا؛ ويشمل ذلك `LIKE` و`LIMIT` والبيانات من الدرجة الثانية المقروءة من DB.
- استخدم حساب DB بأدنى امتياز؛ وعطّل `multi_query` ما لم يلزم.

CORS:

```php
$origin = $_SERVER['HTTP_ORIGIN'] ?? '';
$allowed = ['https://app.example.com', 'https://admin.example.com'];
if (in_array($origin, $allowed, true)) {
    header("Access-Control-Allow-Origin: $origin");
    header('Vary: Origin');
    header('Access-Control-Allow-Credentials: true');
    header('Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS');
    header('Access-Control-Allow-Headers: Content-Type, Authorization');
}
if ($_SERVER['REQUEST_METHOD'] === 'OPTIONS') {
    http_response_code(204);
    exit;
}
```

- لا تجمع `Access-Control-Allow-Origin: *` مع بيانات اعتماد أبدًا.
- اسمح بالأصول حرفيًا؛ وتحقق من `Origin` خادميًا لا بتعبير نمطي على المضيف.
- `Vary: Origin` يمنع تسميم ذاكرة ردود CORS.

موجه الخادم المدمج:

```php
// router.php
if (php_sapi_name() === 'cli-server') {
    $file = __DIR__ . parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH);
    if (is_file($file)) {
        return false;   // let the dev server serve static files
    }
}
require __DIR__ . '/index.php';
```

```bash
php -S 127.0.0.1:8000 router.php
```

الخادم المدمج للتطوير فقط: خيط واحد، بلا `.htaccess`، بلا تصليب إنتاجي.

## 18) التزامن وasync

- PHP الأساسي بلا خيوط للمستخدم. كل طلب FPM يعمل في عملية خاصة؛ ولا تُشارك الحالة.
- `pcntl_fork()` (CLI فقط) تنشئ عمليات؛ وتوفر `posix_*` واجهات عمليات.
- إضافة `parallel` (ext-parallel) تقدم خيوطًا بأزمنة تشغيل معزولة؛ غير مفعّلة افتراضيًا.
- أزمنة تشغيل طويلة العمر: Swoole، RoadRunner، FrankenPHP، ReactPHP، AMPHP؛ تبقي عمالًا أحياء وتحتاج إدارة ذاكرة دقيقة.

الألياف (Fibers، منذ 8.1):

```php
$fiber = new Fiber(function (): void {
    $value = Fiber::suspend('pause');
    echo "resumed with $value\n";
});
$fiber->start();          // suspend('pause')
$fiber->resume('go');     // prints "resumed with go"
$fiber->isTerminated();
```

- الألياف تعاونية؛ حلقة أحداث أو مجدول إطار يجب أن يقودها.
- `Fiber::suspend()` تسلّم التحكم و`resume()` تمرر قيمة عودة؛ وللـHTTP غير المتزامن على نطاق واسع استخدم `curl_multi_*`.

قوائم الانتظار والعمال:

```bash
php bin/worker.php
# systemd/supervisor keeps N workers alive
```

- استخدم قوائم Redis/RabbitMQ/DB مع معالجات مهام متكررة آمنة (idempotent).
- احمِ الحالة المشتركة بـ`flock()` أو معاملات DB أو قيود فريدة أو عمليات ذاكرة مؤقتة ذرية.
- `proc_open()` تشغّل عمليات فرعية؛ اهرب الوسائط بـ`escapeshellarg()` ولا تمرر مدخلًا خامًا إلى shell أبدًا.

## 19) الشبكات

cURL:

```php
$ch = curl_init('https://api.example.com/users');
curl_setopt_array($ch, [
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_TIMEOUT        => 10,
    CURLOPT_CONNECTTIMEOUT => 3,
    CURLOPT_FOLLOWLOCATION => true,
    CURLOPT_HTTPHEADER     => ['Accept: application/json'],
    CURLOPT_USERAGENT      => 'app/1.0',
]);
$body = curl_exec($ch);
if ($body === false) {
    throw new RuntimeException(curl_error($ch), curl_errno($ch));
}
$status = curl_getinfo($ch, CURLINFO_RESPONSE_CODE);
curl_close($ch);
```

نشر JSON:

```php
curl_setopt_array($ch, [
    CURLOPT_POST           => true,
    CURLOPT_POSTFIELDS     => json_encode($payload, JSON_THROW_ON_ERROR),
    CURLOPT_HTTPHEADER     => ['Content-Type: application/json'],
]);
```

- التحقق من TLS مفعّل افتراضيًا (`CURLOPT_SSL_VERIFYPEER`، `CURLOPT_SSL_VERIFYHOST`) فلا تعطلّه في الإنتاج أبدًا؛ شهادة CA مخصصة: `CURLOPT_CAINFO`، وشهادات العميل: `CURLOPT_SSLCERT` و`CURLOPT_SSLKEY`.
- المصادقة: `CURLOPT_USERPWD` أو ترويسة `Authorization`؛ تجنب بيانات الاعتماد في الروابط.
- `curl_multi_init()` / `curl_multi_exec()` للطلبات المتوازية؛ وGuzzle/Symfony HttpClient (PSR-18) لعملاء أعلى مستوى.

التيارات (Streams):

```php
$context = stream_context_create([
    'http' => [
        'method'        => 'POST',
        'header'        => "Content-Type: application/json\r\n",
        'content'       => json_encode($data),
        'timeout'       => 5,
    ],
]);
$response = file_get_contents('https://api.example.com', false, $context);
```

يحتاج `allow_url_fopen=On`؛ مناسب لـGET/POST البسيط، أضعف من cURL في التجميع والتحكم بـTLS.

المقابس (Sockets):

```php
$sock = stream_socket_client('tcp://127.0.0.1:9000', $errno, $errstr, 5);
if ($sock === false) {
    throw new RuntimeException("connect failed: $errstr ($errno)");
}
fwrite($sock, "PING\r\n");
$line = fgets($sock);
fclose($sock);
```

- `stream_socket_server()` لخوادم TCP/UDP؛ و`socket_create(AF_INET, SOCK_STREAM, SOL_TCP)` لإضافة المقابس المنخفضة المستوى.
- اضبط المهلات (`stream_set_timeout`) وتعامل مع القراءة الجزئية وأغلق المقابس في `finally`.

الروابط والبريد:

```php
parse_url('https://example.com/a?b=1');   // scheme, host, path, query
http_build_query(['a' => 1, 'b' => 'x']); // a=1&b=x
urlencode('a b'); rawurlencode('a b');    // form vs RFC 3986
mail('to@example.com', 'Subject', "Body\n", ['From' => 'app@example.com']);
```

يحتاج `mail()` إلى MTA/sendmail مضبوط ويعطي قابلية توصيل ضعيفة؛ فضّل مكتبة SMTP (Symfony Mailer، PHPMailer) بمصادقة وTLS.

### جدول الأخطاء الشائعة

| الخطأ | الإصلاح |
|---|---|
| `==` بدل `===` | مقارنة صارمة؛ `0 == "foo"` خاطئة في PHP 8 لكن التحويل يخفي أخطاء |
| نسيان `declare(strict_types=1);` | أضفه أول سطر في كل ملف |
| إدخال المستخدم في SQL | عبارات PDO مهيأة؛ `ATTR_EMULATE_PREPARES => false` |
| مخرجات بلا تهريب | `htmlspecialchars(..., ENT_QUOTES \| ENT_SUBSTITUTE, 'UTF-8')` |
| `strip_tags()` أمانًا | ليست دفاع XSS؛ اهرب حسب السياق أو عقّم بمكتبة |
| `addslashes()` هروب SQL | لا؛ استخدم عبارات مهيأة |
| ثقة بـ`$_FILES['name']` و الامتداد | تحقق بـ`finfo`، اسم عشوائي، خزّن خارج جذر الويب |
| تضمين بمسار من المستخدم | ثبّت المسارات بـ`__DIR__` وقائمة سماح (LFI/RFI) |
| `strpos(...)` كقيمة منطقية | اختبر `!== false`؛ المطابقة في البداية تعيد `0` |
| دوال بايتات على نص عربي/Unicode | استخدم `mb_*` مع `'UTF-8'` |
| `empty("0")` مفاجئ | `empty("0")` صادقة؛ قارن `=== ""` أو `=== null` صراحة |
| نسيان `break` في `switch` | أضف `break;` أو استخدم `match` |
| مقارنة عوائم بـ`==` | قارن بفرق مطلق: `abs($a - $b) < 1e-9` |
| نسيان `unset($item)` بعد `foreach (&$item)` | احذف المرجع وإلا عدّلت آخر عنصر |
| `array_filter` تُبقي مفاتيح غير متراصة | أعد الفهرسة بـ`array_values()` |
| `header()` بعد مخرجات (`headers_sent`) | لا تطبع قبل الترويسات؛ أو استخدم `ob_start()` |
| كلمات سر/أسرار في الكود | متغيرات بيئة؛ `password_hash` لكلمات السر |
| `unserialize()` على مدخل غير موثوق | استخدم JSON؛ `unserialize` على بيانات غريبة = حقن كائنات |
| تعطيل تحقق TLS في cURL | أبقِ `VERIFYPEER`/`VERIFYHOST` مفعّلين |
| CORS بـ`*` مع بيانات اعتماد | قائمة سماح أصول حرفية + `Vary: Origin` |

### ملحق الأوامر

```bash
# Runtime and inspection
php -v
php --ini
php -l script.php
php -r 'echo PHP_VERSION;'
php -S 127.0.0.1:8000 -t public
php -S 127.0.0.1:8000 router.php
php -d memory_limit=512M script.php
# Composer
composer init --name=acme/app --type=project
composer require vendor/package:^1.0
composer require --dev phpunit/phpunit:^11 phpstan/phpstan
composer install --no-dev --optimize-autoloader
composer update --with-dependencies
composer remove vendor/package
composer dump-autoload -o --classmap-authoritative
composer validate
composer audit
composer outdated
composer show --direct
composer why vendor/package
composer check-platform-reqs
composer run test
# Tests, static analysis, style
vendor/bin/phpunit --filter=testName
vendor/bin/phpunit --coverage-text
vendor/bin/phpstan analyse src --level=8
vendor/bin/php-cs-fixer fix --dry-run --diff
vendor/bin/phpcs --standard=PSR12 src
# Extensions and containers
pecl install redis
docker-php-ext-install pdo_mysql
docker run --rm -v "$PWD":/app -w /app php:8.3-cli php script.php
```

### نظافة يومية وأسلوب (PSR-12 / PER)

- ملف واحد لكل صنف، PSR-4، أسماء أصناف PascalCase ودوال وخصائص camelCase وثوابت UPPER_SNAKE_CASE.
- 4 مسافات، أسطر قصيرة نسبيًا، فتح الأقواس على سطر جديد للدوال والأصناف في PSR-12/PER.
- أضف `declare(strict_types=1);`، وأنواعًا صريحة، وتجنب الخصائص الديناميكية ومتغيرات المتغيرات.
- اسمح لمُنسّق (PHPCS/PHP-CS-Fixer) أن يفرض الأسلوب؛ لا تناقشه يدويًا في مراجعات الكود.

### الموارد الرسمية

- دليل PHP الرسمي: https://www.php.net/manual/en/
- إصدارات PHP: https://www.php.net/releases/
- معايير PSR وأسلوب PER: https://www.php-fig.org/psr/
- وثائق Composer: https://getcomposer.org/doc/
- موقع PHPUnit: https://phpunit.de/
- موقع PHPStan: https://phpstan.org/
- وثائق Xdebug: https://xdebug.org/docs/


