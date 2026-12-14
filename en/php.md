# PHP — Cheat Sheet

> PHP 8.2+ · CLI, web, Composer ecosystem.

## 1) Overview

- General-purpose scripting language, primarily server-side web; also CLI, workers, and scripts.
- Dynamically typed with optional declarations; `declare(strict_types=1)` enables strict calls per file.
- Execution model: source → parse → compile to opcodes → Zend VM. OPcache caches opcodes; JIT (8.0+) compiles hot paths.
- Shared-nothing request model: each request gets isolated memory; no state survives between requests unless stored externally (Redis, DB, files).
- Versions: 8.0 (2020), 8.1 (2021), 8.2 (2022), 8.3 (2023), 8.4 (Nov 2024), 8.5 (Nov 2025). 8.2/8.3 are common production targets.
- Typical uses: web apps and APIs (Laravel, Symfony, WordPress), CLI tools, queue workers, scheduled jobs, small services.
- Ecosystem: Composer + Packagist, PSR standards, PHPUnit/Pest, PHPStan/Psalm, Xdebug.

| Aspect | Reality |
|---|---|
| Typing | dynamic, gradual via type declarations |
| Memory | refcounted zvals + cycle GC, no manual free |
| Concurrency | no core threads; processes, fibers, event loops |
| Deploy | source + `vendor/`, OPcache, PHP-FPM |

## 2) Install & Toolchain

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
php -w script.php          # strip comments/whitespace
```

`php.ini` essentials:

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
opcache.enable = 1
```

- Templates: `php.ini-development`, `php.ini-production`; `php --ini` shows the active file.
- `ini_set()` changes runtime settings; `PHP_INI_SYSTEM` values require ini/CLI `-d`.
- Extensions: bundled (`json`, `pdo`, `mbstring`, `curl`, `openssl`, `sodium`, `fileinfo`, `session`, `dom`, `xml`) vs PECL (`redis`, `imagick`).
- Enable with `extension=mbstring` (or `.so`); install PECL with `pecl install redis`; Docker: `docker-php-ext-install pdo_mysql`.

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
composer dump-autoload -o
composer validate
composer audit
composer outdated
composer show --direct
composer why symfony/console
composer check-platform-reqs
composer run-script --list
```

- `composer.json` declares constraints; `composer.lock` pins exact versions. Commit the lock for applications.
- `composer install` honors the lock; `composer update` resolves new versions and rewrites it.
- `--no-dev` skips dev packages; `--optimize-autoloader` (`-o`) builds a classmap; `--classmap-authoritative` skips filesystem checks.
- In Docker as root: `COMPOSER_ALLOW_SUPERUSER=1`.
- `"config": {"platform": {"php": "8.2.0"}}` pins resolution to a target PHP version.
- Constraints: `^1.2` = `>=1.2 <2.0`; `~1.2.3` = `>=1.2.3 <1.3.0`; `1.2.*`; `>=1.0 <2.0`; `dev-main`; stability flag `@beta`.

PSR standards (PHP-FIG): PSR-1 basic coding, PSR-3 logging, PSR-4 autoloading, PSR-6/16 caching, PSR-7/17 HTTP messages, PSR-11 container, PSR-12 coding style (successor: PER Coding Style), PSR-15 middleware, PSR-18 HTTP client, PSR-20 clock.

Autoloading:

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

Typical layout:

```text
project/
├── composer.json
├── composer.lock
├── phpunit.xml
├── public/index.php      # web root / front controller
├── src/                  # App\ => src/
├── tests/                # Tests\ => tests/
├── bin/console           # CLI entry point
└── vendor/               # dependencies (not edited)
```

## 3) Program Structure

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

- Opening tag `<?php`; omit the closing `?>` in pure PHP files to avoid accidental output.
- `<?=` is the short echo tag, always available.
- Comments: `//`, `#`, `/* ... */`, `/** docblock */`.
- Variables are case-sensitive (`$name` ≠ `$Name`); function, class, and keyword names are case-insensitive.
- Statements end with `;`. Blocks use `{ }`; alternative syntax exists for templates (`if (...): ... endif;`).
- Reserved keywords include: `class`, `function`, `fn`, `return`, `if`, `else`, `elseif`, `switch`, `match`, `for`, `foreach`, `while`, `do`, `break`, `continue`, `try`, `catch`, `finally`, `throw`, `new`, `clone`, `yield`, `static`, `self`, `parent`, `public`, `private`, `protected`, `readonly`, `enum`, `trait`, `interface`, `extends`, `implements`, `namespace`, `use`, `as`, `const`, `global`, `isset`, `unset`, `empty`, `echo`, `print`, `require`, `include`.

## 4) Types & Literals

Scalars: `bool`, `int` (platform-sized, usually 64-bit), `float` (IEEE-754 double), `string` (byte sequence). Compound: `array`, `object`, `callable`, `iterable`. Special: `null`, `resource`, `mixed`, `void`, `never` (8.1); standalone `true`, `false`, `null` types (8.2).

```php
$i = 42;            // decimal
$i = 0x2A;          // hex
$i = 0b101010;      // binary
$i = 0o52;          // octal (8.1+)
$i = 1_000_000;     // digit separators (7.4+)
$f = 3.14; $f = 1.2e3;
$b = true;
$s = 'single'; $s = "double";
$n = null;

var_dump($i, $f, $s);      // types + values
get_debug_type($i);        // "int" (8.0+)
is_int($i); is_string($s); // type predicates
(int) '42abc';             // 42
```

Type declarations:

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

Return types include `void`, `never`, `static`, `self`, `parent`, `mixed`, `iterable`, `callable`, `array`, `object`.

Strict types:

```php
declare(strict_types=1);
```

- Must be the first statement in the file.
- Affects calls **made from** that file; coercion mode is chosen by the caller.
- Without it, `"5"` is coerced to `int` for an `int` parameter; with it, a `TypeError` is thrown.

Type juggling (loose `==`):

```php
"1" == "01"     // true  (numeric strings)
"10" == "1e1"   // true
100 == "1e2"    // true
0 == "foo"      // false (PHP 8; was true in PHP 7)
null == false   // true
"abc" == 0      // false (PHP 8)
```

Always prefer `===` / `!==`. Cast explicitly with `(int)`, `(float)`, `(string)`, `(bool)`, `(array)`, `(object)`, or `intval()`/`floatval()`/`strval()`.

Constants:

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
constant('Config::DB');
final const X = 1;               // 8.1+ (class constant)
```

Enums (8.1+):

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

- Pure enums have no backing values; backed enums use `int` or `string`.
- Enums can implement interfaces, use traits, and define methods/constants; they cannot be extended or instantiated.
- Cases are singleton objects and can be used as array keys only via `->value`/`->name`.

Readonly:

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

- A readonly property is typed, has no default, and can be initialized once from the declaring class scope.
- `clone` of a readonly object can reinitialize properties inside `__clone()` (8.3+).

`match` (8.0+):

```php
$label = match (true) {
    $n < 0 => 'neg',
    $n === 0 => 'zero',
    default => 'pos',
};

$code = match ($status) {
    'a', 'b' => 200,
    'c' => 409,
    default => 500,
};
```

Strict `===` comparison, no fallthrough, must be exhaustive or `UnhandledMatchError` is thrown. Arms are expressions.

Nullsafe operator (8.0+):

```php
$city = $user?->getAddress()?->city;
```

Short-circuits the whole chain when any link is `null`.

Named arguments (8.0+):

```php
htmlspecialchars($string, double_encode: false);
add(b: 2, a: 1);
```

First-class callable syntax (8.1+):

```php
$len = strlen(...);
$len('abc');
$m = $obj->method(...);
$s = MyClass::staticMethod(...);
```

Attributes (8.0+):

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

Built-in attributes: `#[\Override]` (8.3), `#[\SensitiveParameter]` (8.2), `#[\AllowDynamicProperties]`, `#[\ReturnTypeWillChange]`, `#[\Deprecated]` (8.4).

Fibers (8.1+):

```php
$fiber = new Fiber(function (int $x): int {
    $y = Fiber::suspend($x + 1);
    return $y * 2;
});

$fiber->start(1);      // suspend() yields 2
$fiber->resume(10);    // resumes with $y = 10
$fiber->getReturn();   // 20
```

Cooperative concurrency; the scheduler is userland (event loop or framework), not preemptive.

## 5) Variables, Constants, Scope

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

- Functions have their own scope; there is **no block scope** — variables declared in `if`/`for` leak into the surrounding function.
- `static` locals persist for the lifetime of the process/request, not across requests.
- Superglobals: `$GLOBALS`, `$_SERVER`, `$_GET`, `$_POST`, `$_FILES`, `$_COOKIE`, `$_SESSION`, `$_REQUEST`, `$_ENV`.
- `isset($x)` is false for `null`; `empty($x)` is true for `null`, `false`, `0`, `0.0`, `""`, `"0"`, `[]`.
- Variable variables (`$$name`) exist but are hard to read and unsafe with user input — avoid.
- Constants are immutable; `const` is preferred, `define()` is for runtime/global definitions.
- No block shadowing; closures and arrow functions capture explicitly or automatically (see Functions).

## 6) Operators

```php
$a + $b; $a - $b; $a * $b; $a / $b; $a % $b; $a ** $b;
intdiv(7, 2); fmod(7.5, 2);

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

Precedence, high to low:

| Level | Operators |
|---|---|
| 1 | `clone`, `new` |
| 2 | `**` |
| 3 | `++`, `--`, `~`, casts, `@` |
| 4 | `instanceof` |
| 5 | `!` |
| 6 | `*`, `/`, `%` |
| 7 | `+`, `-`, `.` |
| 8 | `<<`, `>>` |
| 9 | `<`, `<=`, `>`, `>=` |
| 10 | `==`, `!=`, `===`, `!==`, `<>`, `<=>` |
| 11 | `&` |
| 12 | `^` |
| 13 | `|` |
| 14 | `&&` |
| 15 | `||` |
| 16 | `??` |
| 17 | `? :` |
| 18 | `=`, `+=`, `-=`, `*=`, `/=`, `.=`, `??=`, ... |
| 19 | `and` |
| 20 | `xor` |
| 21 | `or` |

- `.` has lower precedence than `+`/`-` since PHP 8.0: `"sum: " . $a + $b` is `"sum: " . ($a + $b)`.
- `and`/`or` bind looser than `=`: `$x = true and false` assigns `true`.
- `@` suppresses diagnostics; use it only around an expected failure and check the return value.

## 7) Strings & Text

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

- Double-quoted/heredoc escapes: `\n \r \t \v \e \f \\ \$ \" \0..\777 \xNN \u{1F600}`.
- Single-quoted strings only escape `\\` and `\'`.
- Closing heredoc/nowdoc identifiers may be indented since 7.3; the indentation is stripped.
- `"${name}"` is deprecated in 8.2 — use `"{$name}"`.

Formatting:

```php
printf("%s has %d items (%.2f)\n", $name, $count, $price);
$out = sprintf("%05d|%-10s", 42, 'left');
$msg = vsprintf('%s-%s', ['a', 'b']);
number_format(1234.5, 2, '.', ',');   // "1,234.50"
```

Specifiers: `%s` string, `%d` int, `%f` float, `%x`/`%X` hex, `%o` octal, `%b` binary, `%e` scientific, `%c` char, `%%` literal percent. Flags: `-` left, `+` sign, `0` pad, space, `'x` pad char; then width and `.precision`.

Core string functions:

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
strrev($s);                               // byte-wise, not grapheme-safe
str_word_count($s); similar_text($a, $b); levenshtein($a, $b);
nl2br($s); wordwrap($s, 72); strip_tags($s);
```

- `strpos()` returns `0` for a match at the start — test `!== false`, never truthiness.
- Byte functions (`strlen`, `substr`, `strrev`) are wrong for multibyte text; use `mb_*`.
- `mbstring`: set `mb_internal_encoding('UTF-8')`; use `mb_convert_encoding`, `mb_detect_encoding`, `mb_scrub`, `mb_str_split`.
- `htmlspecialchars($s, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8')` for HTML output; `html_entity_decode()` to reverse. `strip_tags()` is not an XSS defense.
- `addslashes()` is not SQL escaping; use prepared statements.
- `parse_str($query, $out)` parses query strings; `parse_url($url)` splits URLs.

Regular expressions:

```php
preg_match('/^[a-z]+$/i', $s);              // 1, 0, or false
preg_match_all('/(\d+)/', $s, $m);          // $m[0], $m[1]
preg_replace('/\s+/', ' ', $s);
preg_replace_callback('/\d+/', fn($m) => $m[0] * 2, $s);
preg_split('/[,;]/', $s);
preg_quote($s, '/');
preg_last_error_msg();                      // 8.0+
```

- Delimiters: `/ # ~`; modifiers: `i` case-insensitive, `m` multiline, `s` dot matches newline, `x` extended, `u` UTF-8, `D` dollar matches end only.
- Anchors `^ $ \A \z`, classes `\d \w \s`, quantifiers `* + ? {n,m}` with lazy `?`, groups `(...)`, named `(?P<name>...)`, lookaround `(?=...) (?!...) (?<=...) (?<!...)`.
- Add `u` for Unicode; check `preg_match() === false` for pattern errors.
- PCRE has backtracking limits (`pcre.backtrack_limit`); avoid catastrophic patterns like `/(a+)+$/`.

## 8) Arrays

A PHP array is an ordered hash map: keys are `int` or `string`, insertion order is preserved. It serves as list, map, stack, queue, and set.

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

Add/remove/slice:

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

Sorting (in place, returns `bool`, stable since 8.0):

```php
sort($a); rsort($a);                // by value, reindex
asort($a); arsort($a);              // by value, keep keys
ksort($a); krsort($a);              // by key
usort($a, fn($x, $y) => $x <=> $y);
uasort($a, fn($x, $y) => $x['n'] <=> $y['n']);
uksort($a, 'strcmp');
natsort($a); natcasesort($a);
array_multisort($volumes, SORT_DESC, $editions, SORT_ASC);
```

- `usort`/`uasort` comparators return a negative/zero/positive int; the spaceship operator is ideal.
- For objects: `usort($users, fn($a, $b) => $a->age <=> $b->age);`
- `sort()` destroys keys; use `asort()` or `ksort()` to keep them.

Functional and utility functions:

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
array_intersect($a, $b); array_diff($a, $b);
array_intersect_key($a, $b); array_diff_key($a, $b);

array_sum($a); array_product($a); array_count_values($a);
array_keys($a); array_values($a);
array_key_exists('a', $a); isset($a['a']);
array_key_first($a); array_key_last($a);
array_chunk($a, 2, true); array_pad($a, 5, 0);
array_fill(0, 3, 'x'); range(1, 10, 2);
in_array($x, $a, true); array_search($x, $a, true);
compact('a', 'b'); extract($data, EXTR_SKIP);
```

- `in_array`/`array_search` are O(n); for repeated membership checks build `$set = array_flip($values)` and use `isset($set[$x])`.
- `array_filter` keeps keys; call `array_values()` if you need a list.
- `array_unique` compares as strings by default; pass `SORT_REGULAR` for loose value comparison.
- `isset()` is faster but false for `null` values; `array_key_exists()` distinguishes `null` from missing.

Spread and destructuring:

```php
function sum(int ...$nums): int { return array_sum($nums); }
sum(...[1, 2, 3]);

[$first, , $third] = $list;
['a' => $a, 'b' => $b] = $map;
foreach ($rows as ['id' => $id, 'name' => $name]) {}
```

References in arrays:

```php
foreach ($items as &$item) {
    $item *= 2;
}
unset($item);                    // critical: break the last reference

function addOne(array &$a): void { $a[] = 1; }
```

- Assignment copies arrays lazily (copy-on-write); objects inside are handles and remain shared.
- `$b = $a` on an array creates a copy on first write; on an object it aliases the same instance.

## 9) Control Flow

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

`switch` compares loosely (`==`); use `match` for strict comparison and expression results.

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

- `break;` exits the nearest loop/switch; `break 2;` exits two levels; same for `continue 2;`.
- `goto` exists but is discouraged.
- Template syntax: `if (...): ... endif;`, `foreach (...): ... endforeach;`, `while (...): ... endwhile;`.
- No loop `else` clause and no labeled loops; restructure with functions or flags.
- `declare(ticks=1)` is niche (signal handling); avoid in application code.

## 10) Functions

```php
function add(int $a, int $b = 0): int
{
    return $a + $b;
}

add(1);                 // 1
add(1, 2);              // 3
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

- Default values must be constant expressions; `new` is allowed in initializers since 8.1.
- Nullable parameter: `?int $x` or `int|null $x`.
- No function overloading: use union types, optional parameters, or variadics.
- `void` returns nothing; `never` must not return or fall through.
- By-reference parameters and returns:

```php
function addOne(array &$a): void { $a[] = 1; }
function &first(array &$a): mixed { return $a[0]; }
```

Closures and arrow functions:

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

- `use` captures by value at definition time; `use (&$x)` captures by reference.
- Arrow functions capture by value automatically, contain one expression, and cannot modify outer variables.
- `$this` is bound to the enclosing object unless the closure is `static`.

Callables:

```php
$f = 'strlen';                 $f('abc');
$f = [new Foo(), 'bar'];       $f = ['Foo', 'staticBar'];
$f = fn() => 1;
$f = strlen(...);              // first-class callable, 8.1+
is_callable($f);
call_user_func($f, 'a');
call_user_func_array($f, ['a']);
array_map('trim', $list);
Closure::fromCallable('strlen');
```

Generators:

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

- `yield` pauses the function and resumes on iteration; memory stays O(1) for streams.
- `yield from $other;` delegates to another generator/iterable.
- Generators are `Iterator` instances; they cannot be rewound after starting.

Recursion works normally; PHP has no tail-call optimization, so deep recursion risks stack/memory exhaustion. Prefer iteration or generators for large depths.

## 11) Namespaces, Autoloading, Composer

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

- One namespace per file; braces syntax allows multiple but is rare.
- Fully qualified names start with `\` (`\strlen`, `\App\Model\User`); `namespace\Foo` is relative to the current namespace.
- `use ... as Alias;` aliases classes, functions, and constants.
- Namespaces are logical; PSR-4 maps namespace prefixes to directories.

PSR-4 in `composer.json`:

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

- Class `App\Service\Mailer` lives in `src/Service/Mailer.php`; filename must match the class name.
- Run `composer dump-autoload` after changing autoload rules; `-o` builds a classmap.
- `files` autoloads functions/constants eagerly; `classmap` scans directories for any PHP classes.

Composer workflow:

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

Scripts:

```json
"scripts": {
  "test": "phpunit",
  "stan": "phpstan analyse",
  "cs": "php-cs-fixer fix --dry-run --diff"
}
```

`composer run test` (or `composer test`) executes the script. Composer also supports `create-project`, private repositories, path repositories, and `COMPOSER_AUTH` for tokens.

## 12) OOP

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

- Visibility: `public`, `protected`, `private` on properties, methods, and constants.
- Constructor promotion (8.0+) declares and assigns properties in one place; combine with `readonly`.
- `parent::` calls the parent implementation; `self::` is the declaring class; `static::` is the runtime class (late static binding).
- `final` prevents extension/overriding; `final const` since 8.1.
- Abstract classes can hold state and concrete methods; interfaces define contracts and constants, and a class may implement many.
- Traits provide horizontal reuse; resolve conflicts explicitly:

```php
use A, B {
    A::hello insteadof B;
    B::hello as helloB;
}
```

- Traits may declare abstract methods, properties, and (8.2+) constants.
- Interfaces may declare constants and static methods; they cannot contain state.

Static members and late static binding:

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

Magic methods:

| Method | Purpose |
|---|---|
| `__construct(...)` | initialization |
| `__destruct()` | cleanup when object is collected |
| `__get($name)` | read inaccessible/undefined property |
| `__set($name, $value)` | write inaccessible/undefined property |
| `__isset($name)` / `__unset($name)` | `isset()`/`unset()` on inaccessible properties |
| `__call($name, $args)` | call inaccessible/undefined instance method |
| `__callStatic($name, $args)` | same for static methods |
| `__invoke(...$args)` | object used as a function |
| `__toString(): string` | string conversion (implements `Stringable`) |
| `__clone()` | customize cloning |
| `__serialize()` / `__unserialize(array $data)` | `serialize()`/`unserialize()` hooks |
| `__debugInfo(): ?array` | `var_dump()` output |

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

Anonymous classes:

```php
$logger = new class('app') implements LoggerInterface {
    public function __construct(private string $channel) {}
    public function log(string $message): void {}
};
```

- Objects are compared by identity with `===`; `==` compares class and properties recursively.
- `clone` is shallow; implement `__clone()` for deep copies.
- `instanceof`, `get_class()`, `::class`, `get_parent_class()`, `is_a()`, `is_subclass_of()`.
- Return types are covariant and parameter types contravariant (7.4+); `static` return type since 8.0.
- Prefer composition and constructor injection over deep inheritance.
- `readonly class` (8.2) makes every property readonly.
- Property hooks and asymmetric visibility (8.4):

```php
class Product
{
    public string $label {
        get => strtoupper($this->name);
        set (string $value) {
            $this->name = $value;
        }
    }

    public function __construct(public string $name) {}
}
```

## 13) Generics

PHP has no native generics. The closest tools are PHPDoc annotations understood by PHPStan/Psalm and runtime interfaces:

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

- `@template`, `@extends`, `@implements`, `@use`, `@param-out`, `@phpstan-type`, `@psalm-type` are analysis-only.
- At runtime there is no reification, no `instanceof T`, and no specialization.
- Type-safe collections rely on docblocks plus static analysis and runtime checks (`instanceof`).

## 14) Errors & Exceptions

```text
Throwable
├── Error
│   ├── TypeError
│   ├── ValueError
│   ├── ArithmeticError → DivisionByZeroError
│   ├── ParseError / CompileError
│   ├── AssertionError
│   └── UnhandledMatchError
└── Exception
    ├── RuntimeException
    │   ├── PDOException
    │   ├── JsonException
    │   └── UnexpectedValueException
    ├── LogicException
    │   ├── InvalidArgumentException
    │   ├── DomainException
    │   ├── LengthException
    │   └── OutOfRangeException
    └── ErrorException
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

- `throw` is an expression since 8.0: `$x = $ok ?: throw new RuntimeException('bad');`
- Catch the most specific class first; `Throwable` catches both `Error` and `Exception`.
- `Exception` members: `getMessage()`, `getCode()`, `getFile()`, `getLine()`, `getTrace()`, `getPrevious()`.
- Never swallow exceptions silently; log with context and rethrow or convert at boundaries.

Custom exception:

```php
class PaymentFailed extends RuntimeException
{
    public function __construct(public readonly string $reason)
    {
        parent::__construct("Payment failed: $reason");
    }
}
```

Global handlers:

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
    if ($err && in_array($err['type'], [E_ERROR, E_PARSE], true)) {
        error_log($err['message']);
    }
});
```

- `error_reporting(E_ALL)` in development; production: `display_errors=Off`, `log_errors=On`.
- `trigger_error('message', E_USER_WARNING)` raises a user-level diagnostic.
- `@$expr` suppresses diagnostics; avoid it, handle the condition instead.
- `assert($cond, 'message')` is controlled by `zend.assertions` (`1` dev, `-1` production).
- `error_clear_last()`, `error_get_last()`, `error_log()` are the low-level error API.
- Fatal errors (`E_ERROR`, `E_PARSE`) bypass `set_error_handler`; use shutdown functions and logs.

## 15) Memory Model

- Values are stored in `zval` containers: type tag, value, refcount.
- Strings, arrays, and objects are heap-allocated and refcounted; scalars live inline in the zval.
- Arrays use copy-on-write: `$b = $a` shares storage until either side is modified.
- Objects use handle semantics: `$b = $a` aliases the same instance; `clone` copies it.
- References (`&`) create aliases, disable some copy optimizations, and can leak through `foreach`; always `unset()` the loop variable.
- Cycles (object ↔ object, array ↔ array) are collected by the cycle GC; tune with `gc_enable()`, `gc_collect_cycles()`, `gc_status()`, `gc_mem_caches()`.
- Inspect with `memory_get_usage(true)`, `memory_get_peak_usage(true)`, and `memory_limit`.
- `unset()` drops a reference; memory returns to PHP's allocator, not necessarily to the OS.
- Use generators, `SplFixedArray`, and `WeakMap` (8.0+) to keep large or long-lived structures small.
- There is no manual `free()`; native extensions can still leak and need valgrind.

## 16) I/O & Files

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
fseek($fh, 0, SEEK_END);
$size = ftell($fh);
flock($fh, LOCK_EX);
fclose($fh);
```

Modes: `r` read, `r+` read/write, `w` truncate/write, `w+`, `a` append, `a+`, `x` exclusive create, `x+`, `c` create without truncate, `c+`. Add `b` for binary (no-op on Unix).

- `file()`, `readfile()`, `fpassthru()`, `stream_get_contents()`, `fgetc()`, `fgets()`, `fread()`.
- `fgetcsv()` / `fputcsv()`:

```php
$fh = fopen('data.csv', 'r');
while (($row = fgetcsv($fh, null, ',', '"', '\\')) !== false) {
    [$id, $name] = $row;
}
fclose($fh);

$out = fopen('out.csv', 'w');
fputcsv($out, ['id', 'name']);
fclose($out);
```

JSON:

```php
$json = json_encode(
    $data,
    JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES
);
$data = json_decode($json, true, 512, JSON_THROW_ON_ERROR);
json_validate($json);          // 8.3+
json_last_error_msg();         // when not using JSON_THROW_ON_ERROR
```

- `JSON_PRETTY_PRINT`, `JSON_PRESERVE_ZERO_FRACTION`, `JSON_INVALID_UTF8_SUBSTITUTE` are useful flags.
- `json_decode(..., true)` returns arrays; without it, objects (`stdClass`).
- INI: `parse_ini_file('app.ini', true, INI_SCANNER_TYPED)`; `parse_ini_string()`.
- Serialization: `serialize()`/`unserialize()`, `var_export()`, `igbinary` extension for speed.

Paths and directories:

```php
__DIR__; __FILE__; dirname(__DIR__); DIRECTORY_SEPARATOR;
pathinfo('/a/b.txt', PATHINFO_EXTENSION);
basename('/a/b.txt'); dirname('/a/b.txt');
realpath('./data');                    // false if missing
sys_get_temp_dir(); tempnam(sys_get_temp_dir(), 'app');

mkdir('/app/storage/cache', 0775, true);
scandir('/app/storage');
glob('/app/src/*.php');
rmdir($dir); unlink($file); rename($a, $b); copy($a, $b);
file_exists($p); is_file($p); is_dir($p);
filesize($p); filemtime($p); chmod($p, 0644); touch($p);
```

- Iterators: `FilesystemIterator`, `RecursiveDirectoryIterator`, `RecursiveIteratorIterator`.

Include/require:

```php
require __DIR__ . '/config.php';   // fatal if missing
include 'optional.php';            // warning if missing
require_once __DIR__ . '/bootstrap.php';
$value = include 'return.php';     // include returns a value
```

- `include`/`require` execute the file in the current scope; `*_once` prevents repeats.
- Relative paths resolve against the working directory and `include_path`; always anchor with `__DIR__`.
- Never build include paths from user input (LFI/RFI).

Uploads:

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

- Never trust `$_FILES['name']`; generate a random name and keep the real one in the DB.
- Validate by content (`finfo`), not extension; enforce size in `php.ini` (`upload_max_filesize`, `post_max_size`).
- Store outside the web root and never execute uploaded files; set restrictive permissions.
- CLI streams: `STDIN`, `STDOUT`, `STDERR`, `fgets(STDIN)`, `readline()`, `php://stdin`, `php://stdout`, `php://stderr`, `php://memory`, `php://temp`.

## 17) Web Development

Front controller (`public/index.php`):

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

Superglobals:

| Variable | Contents |
|---|---|
| `$_GET` | query-string parameters |
| `$_POST` | form body (`application/x-www-form-urlencoded`, `multipart/form-data`) |
| `$_FILES` | uploaded-file metadata |
| `$_COOKIE` | cookies |
| `$_SESSION` | server-side session data |
| `$_SERVER` | headers, method, URI, script path, IP |
| `$_ENV` | environment variables (depending on `variables_order`) |
| `$_REQUEST` | merged GET/POST/COOKIE — avoid |

- Validate with `filter_input(INPUT_GET, 'id', FILTER_VALIDATE_INT)` or `filter_var($email, FILTER_VALIDATE_EMAIL)`.
- `$_SERVER['REMOTE_ADDR']` is the peer; behind a proxy, trust only configured `X-Forwarded-For` handling.

Headers, status, redirects:

```php
header('Content-Type: text/html; charset=utf-8');
header('X-Content-Type-Options: nosniff');
http_response_code(404);
header('Location: /login', true, 302);
exit;

headers_sent();     // true after output started
headers_list();
header_remove('X-Powered-By');
```

- `header()` must run before any output; use output buffering when unavoidable.
- Always `exit` after a redirect.
- `http_response_code()` sets the status; `header('HTTP/1.1 404 Not Found')` also works.

Cookies:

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

Sessions:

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

- Session settings in `php.ini`: `session.save_path`, `session.gc_maxlifetime`, `session.use_strict_mode=1`, `session.cookie_httponly=1`, `session.cookie_secure=1`, `session.cookie_samesite=Lax`.
- Multi-server deployments need shared session storage (Redis, database) or signed stateless tokens.
- Session fixation defense: regenerate the ID on login; delete the old session data.

Output buffering:

```php
ob_start();
echo 'captured';
$content = ob_get_clean();

ob_end_flush();
ob_get_level();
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

- Use one token per session or per form; compare with `hash_equals()` to avoid timing leaks.
- `SameSite=Lax` mitigates many CSRF cases but is not a complete substitute for tokens.
- Require POST for mutations and reject cross-origin state changes.

XSS escaping:

```php
function e(string $value): string
{
    return htmlspecialchars($value, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8');
}
```

- Escape at output, in the correct context (HTML text, attribute, URL, JavaScript, CSS).
- Do not use `strip_tags()` as a security boundary; use a sanitizer library for rich HTML.
- Add `Content-Security-Policy` to reduce impact; avoid inline scripts.

Passwords:

```php
$hash = password_hash($password, PASSWORD_DEFAULT);
$ok   = password_verify($password, $hash);

if (password_needs_rehash($hash, PASSWORD_DEFAULT)) {
    $hash = password_hash($password, PASSWORD_DEFAULT);
    // persist new hash
}
```

- `PASSWORD_DEFAULT` is bcrypt today; `PASSWORD_ARGON2ID` if PHP was built with Argon2 support.
- Never use `md5()`/`sha1()` for passwords; add rate limiting and MFA for sensitive accounts.
- Compare tokens/secrets with `hash_equals()`, not `===`.

PDO with prepared statements:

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
$user  = $stmt->fetch();
$rows  = $stmt->fetchAll();
$count = $stmt->rowCount();
$id    = $pdo->lastInsertId();
```

Transactions:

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
$stmt->bind_result($id);
$stmt->fetch();
```

- Prepared statements bind **values** only; table/column names and `ORDER BY` directions need a whitelist.
- Never concatenate input into SQL; this includes `LIKE`, `LIMIT`, and second-order data read from the DB.
- Use a least-privilege DB account; disable `multi_query` unless required.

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

- Never combine `Access-Control-Allow-Origin: *` with credentials.
- Whitelist origins exactly; validate `Origin` server-side, not by regex on the host.
- `Vary: Origin` prevents cache poisoning of CORS responses.

Built-in server router:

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

The built-in server is development-only: single-threaded, no `.htaccess`, no production hardening.

## 18) Concurrency & Async

- Core PHP has no userland threads. Each FPM request runs in its own process; state is not shared.
- `pcntl_fork()` (CLI only) creates processes; `posix_*` provides process APIs.
- The `parallel` extension (ext-parallel) offers threads with isolated runtimes; not enabled by default.
- Long-running runtimes: Swoole, RoadRunner, FrankenPHP, ReactPHP, AMPHP; they keep workers alive and need careful memory management.

Fibers (8.1+):

```php
$fiber = new Fiber(function (): void {
    $value = Fiber::suspend('pause');
    echo "resumed with $value\n";
});

$fiber->start();          // suspend('pause')
$fiber->resume('go');     // prints "resumed with go"
$fiber->isTerminated();
```

- Fibers are cooperative; an event loop or framework scheduler must drive them.
- `Fiber::suspend()` yields control; `resume()` passes a value back.
- Async HTTP at scale: `curl_multi_*`; async libraries wrap it.

Queues and workers:

```bash
php bin/worker.php
# systemd/supervisor keeps N workers alive
```

- Use Redis/RabbitMQ/DB queues plus idempotent job handlers.
- Guard shared state with `flock()`, DB transactions, unique constraints, or atomic cache operations.
- `proc_open()` runs subprocesses; escape arguments with `escapeshellarg()` and never pass raw input to a shell.

## 19) Networking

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

POST JSON:

```php
curl_setopt_array($ch, [
    CURLOPT_POST           => true,
    CURLOPT_POSTFIELDS     => json_encode($payload, JSON_THROW_ON_ERROR),
    CURLOPT_HTTPHEADER     => ['Content-Type: application/json'],
]);
```

- TLS verification is on by default (`CURLOPT_SSL_VERIFYPEER`, `CURLOPT_SSL_VERIFYHOST`); never disable it in production.
- Custom CA: `CURLOPT_CAINFO`; client certs: `CURLOPT_SSLCERT`, `CURLOPT_SSLKEY`.
- Auth: `CURLOPT_USERPWD`, or an `Authorization` header; avoid credentials in URLs.
- `curl_multi_init()` / `curl_multi_exec()` for parallel requests; Guzzle/Symfony HttpClient (PSR-18) for higher-level clients.

Streams:

```php
$context = stream_context_create([
    'http' => [
        'method'        => 'POST',
        'header'        => "Content-Type: application/json\r\n",
        'content'       => json_encode($data),
        'timeout'       => 5,
        'ignore_errors' => true,
    ],
]);

$response = file_get_contents('https://api.example.com', false, $context);
```

Requires `allow_url_fopen=On`; fine for simple GET/POST, weaker than cURL for pooling and TLS control.

Sockets:

```php
$sock = stream_socket_client('tcp://127.0.0.1:9000', $errno, $errstr, 5);
if ($sock === false) {
    throw new RuntimeException("connect failed: $errstr ($errno)");
}
fwrite($sock, "PING\r\n");
$line = fgets($sock);
fclose($sock);
```

- `stream_socket_server()` for TCP/UDP servers; `socket_create(AF_INET, SOCK_STREAM, SOL_TCP)` for the low-level sockets extension.
- Set timeouts (`stream_set_timeout`), handle partial reads, and close sockets in `finally`.

URLs and mail:

```php
parse_url('https://example.com/a?b=1');   // scheme, host, path, query
http_build_query(['a' => 1, 'b' => 'x']); // a=1&b=x
urlencode('a b'); rawurlencode('a b');    // form vs RFC 3986
```

```php
mail('to@example.com', 'Subject', "Body\n", ['From' => 'app@example.com']);
```

`mail()` needs a configured MTA/sendmail and gives weak deliverability; prefer an SMTP library (Symfony Mailer, PHPMailer) with authentication and TLS.

<!-- PART6 -->
