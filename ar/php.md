# PHP — Cheat Sheet

> PHP 8.2+ · CLI وweb.

## 1) التشغيل

```bash
php -v
php -S 127.0.0.1:8000          # خادم تطوير
php script.php
composer init
composer require monolog/monolog
```

```php
<?php
declare(strict_types=1);

echo "hello\n";
```

> ملفات web تبدأ بـ`<?php` ولا تُغلق `?>` في الملفات النقية لتجنب مسافات زائدة.

## 2) الأنواع

```php
$n = 42;                 // int
$f = 3.14;               // float
$s = "night";            // string
$b = true;               // bool
$arr = [1, 2, 3];        // array
$assoc = ["a" => 1];     // array ترابطي
$null = null;

// أنواع صارمة
function add(int $a, int $b): int { return $a + $b; }

$x = match(true) {
    $n > 10 => "big",
    default => "small",
};
```

| النوع | ملاحظة |
|---|---|
| `int` `float` `string` `bool` | أساسية |
| `array` | قائمة/خريطة معاً |
| `null` | |
| `object` | كائن |
| `callable` | دالة |
| `mixed` | أي شيء |

## 3) النصوص

```php
$name = "night";
"hello $name"
"hello {$user['name']}"
'literal $name'              // بلا تفسير
strlen($s)
strtoupper($s)
trim($s)
str_contains($s, "ell")
str_starts_with($s, "ni")
str_replace("a", "b", $s)
explode(",", $csv)
implode("-", $parts)
sprintf("%s-%d", $name, 7)
substr($s, 0, 3)
```

## 4) المصفوفات

```php
$list = [3, 1, 2];
$list[] = 4;
count($list);
sort($list);
array_map(fn($x) => $x * 2, $list);
array_filter($list, fn($x) => $x > 1);
array_reduce($list, fn($sum, $x) => $sum + $x, 0);
in_array(2, $list, true);
array_search(2, $list, true);
array_slice($list, 1, 2);
array_merge($list, [5]);

$map = ["a" => 1, "b" => 2];
$map["c"] = 3;
isset($map["a"]);
array_key_exists("a", $map);
unset($map["a"]);
foreach ($map as $k => $v) { }

// تفريغ
[$x, $y] = [1, 2];
["a" => $a] = $map;
```

## 5) التحكم والحلقات

```php
if ($x > 0) { } elseif ($x === 0) { } else { }

for ($i = 0; $i < 5; $i++) { }
foreach ($list as $item) { }
foreach ($list as $i => $item) { }
while ($cond) { }
do { } while ($cond);

switch ($x) {
    case 1: break;
    default: break;
}

$r = $x > 0 ? "pos" : "neg";
$r = $x <=> 0;              // -1, 0, 1
```

## 6) الدوال

```php
function add(int $a, int $b = 0): int {
    return $a + $b;
}

function collect(...$args): array { return $args; }

// named arguments (8+)
add(b: 2, a: 1);

// closure
$mul = function ($x) use ($factor) { return $x * $factor; };

// arrow function (تلتقط تلقائياً)
$mul = fn($x) => $x * $factor;
```

## 7) الأصناف والواجهات

```php
interface Describable {
    public function describe(): string;
}

class Account implements Describable {
    public function __construct(
        private string $owner,
        private float $balance = 0,
    ) {}

    public function deposit(float $amount): void {
        $this->balance += $amount;
    }

    public function describe(): string {
        return sprintf("%s: %.2f", $this->owner, $this->balance);
    }
}

class Savings extends Account {
    public function deposit(float $amount): void {
        parent::deposit($amount * 1.01);
    }
}

// enum (8.1+)
enum Status: string {
    case Ok = 'ok';
    case Fail = 'fail';
}
```

## 8) الأخطاء

```php
try {
    $x = intdiv(10, 0);
} catch (DivisionByZeroError $e) {
    echo $e->getMessage();
} finally {
    // تنظيف
}

throw new InvalidArgumentException("bad");
```

```php
error_reporting(E_ALL);
ini_set('display_errors', '1');
```

## 9) الملفات والـJSON

```php
$text = file_get_contents("data.txt");
file_put_contents("out.txt", "hello\n", FILE_APPEND);

$lines = file("data.txt", FILE_IGNORE_NEW_LINES | FILE_SKIP_EMPTY_LINES);

$fh = fopen("data.txt", "r");
while (($line = fgets($fh)) !== false) { echo $line; }
fclose($fh);

$data = json_decode($text, true);
$json = json_encode($data, JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE);
```

## 10) web وPDO

```php
// superglobals
$_GET['q'];
$_POST['name'];
$_SERVER['REQUEST_METHOD'];
$_SESSION['user'];

// PDO مع Prepared Statements (مهم ضد SQLi)
$pdo = new PDO('sqlite:app.db', null, null, [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
]);

$stmt = $pdo->prepare('SELECT * FROM users WHERE id = ?');
$stmt->execute([$id]);
$user = $stmt->fetch(PDO::FETCH_ASSOC);
```

```php
// إخراج آمن (ضد XSS)
echo htmlspecialchars($name, ENT_QUOTES, 'UTF-8');
```

> لا تثق بأي مدخل: `$_GET`, `$_POST`, `$_COOKIE`, `$_FILES`.

## 11) Composer

```json
{
  "require": {
    "php": "^8.2"
  },
  "autoload": {
    "psr-4": { "App\\": "src/" }
  }
}
```

```php
require __DIR__ . '/vendor/autoload.php';
use App\Account;
```

## 12) أخطاء شائعة

| الخطأ | الحل |
|---|---|
| `==` بدل `===` | مقارنة صارمة |
| إدخال المستخدم في SQL | PDO Prepared |
| إخراج بلا تعقيم | `htmlspecialchars` |
| `include` بمسار من المستخدم | LFI — ثبّت المسارات |
| تجاهل `declare(strict_types=1)` | أضفه دائماً |
| `empty("0")` = true | استخدم `=== ""` |
| نسيان `break` في switch | او `match` |
| مقارنة عائمة بـ`==` | فرق مطلق صغير |
| كلمات سر في الكود | متغيرات بيئة |

## 13) أدوات

```bash
php -l script.php
composer validate
composer audit
phpstan analyse
phpunit
```
