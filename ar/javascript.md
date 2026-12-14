# JavaScript — Cheat Sheet

> ES2023+ على Node.js 20+ أو متصفح حديث: اللغة وواجهات المتصفح وNode.js والأدوات.

## 1) نظرة عامة

| الجانب | JavaScript |
|---|---|
| النمط | متعدد الأنماط: إجرائي، كائني التوجه قائم على prototypes، وظيفي |
| الأنماط | ديناميكي، ضعيف، duck-typed؛ أنواع ساكنة اختيارية عبر TypeScript/JSDoc |
| التنفيذ | يُترجم آنيًا JIT (V8، SpiderMonkey، JavaScriptCore)؛ مكدس نداء واحد + حلقة أحداث |
| الذاكرة | جمع قمامة تلقائي (generational mark-and-sweep) |
| بيئات التشغيل | المتصفح، Node.js، Deno، Bun، أنظمة مدمجة (QuickJS، Hermes) |
| المعيار | ECMAScript، TC39، إصدارات سنوية ES2015 … ES2025 |
| الحزم | سجل npm (وأيضًا JSR)؛ `package.json` |
| الملفات | `.js`، `.mjs` (ESM)، `.cjs` (CommonJS)، `.ts` (TypeScript) |

- **أحادي الخيط**: التزامن يأتي من حلقة الأحداث والـ promises وworker threads — وليس من خيوط ذاكرة مشتركة في الكود العادي.
- **قائم على prototypes**: الكائنات ترث من كائنات أخرى؛ و`class` مجرد صياغة فوق prototypes.
- **القيم الأولية (primitives) غير قابلة للتعديل** وليست كائنات؛ دوالها تأتي من prototypes الأغلفة (`String.prototype`، `Number.prototype`).
- **نظاما وحدات** يتعايشان: ESM (`import`/`export`) وCommonJS (`require`) — انظر §19.
- الاستخدامات الشائعة: واجهات الويب، خوادم HTTP وأدوات الطرفية، سطح المكتب (Electron)، الجوال (React Native)، الحوسبة الطرفية/serverless، وأدوات البناء.

## 2) التثبيت والأدوات

```bash
# version managers (pick one)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
nvm install 22 && nvm use 22
fnm install 22                 # alternative
volta install node@22          # alternative
node -v                        # v22.x.x
node                           # REPL, Ctrl+D to exit
node --watch app.js            # restart on file change (Node 18.11+)
node --experimental-strip-types app.ts   # run TS without transpiling (Node 22.6+)
```

```bash
npm init -y                    # create package.json
npm install                    # install dependencies from package.json
npm install zod                # runtime dependency
npm install -D vitest eslint prettier   # dev dependency
npm run dev                    # run a script
npx eslint .                   # run a local/remote binary
```

> البنية الشائعة للمشروع: `src/main.js`، `test/*.test.js`، `package.json`، `eslint.config.js`. ثبّت إصدار التشغيل عبر `.nvmrc` و`"engines"`، والتزم دائمًا بإضافة lockfile إلى المستودع.

## 3) بنية البرنامج والتعليقات والوضع الصارم

```js
#!/usr/bin/env node          // hashbang, first line only (ES2023)
"use strict";                // opt in; ESM and classes are strict already
// line comment
/* block comment */
/** JSDoc: editor hints and `tsc --checkJs` type checking */
import { readFile } from "node:fs/promises";
import { fileURLToPath } from "node:url";
const VERSION = "1.0.0";     // module scope, not globalThis
export function main(argv = process.argv.slice(2)) {
  console.log("args:", argv);
}
// run only when this file is the entry point
if (process.argv[1] === fileURLToPath(import.meta.url)) main();
```

- نقطة الدخول: الملف الذي يُمرَّر إلى `node` (أو `<script type="module">`). لا يوجد غلاف لـ ESM؛ أما CJS فيغلّف كل ملف بـ `(function (exports, require, module, __filename, __dirname) { ... })`.
- الوضع الصارم: الإسناد لمتغير غير معلن يرمي خطأ، و`this` في النداء العادي تكون `undefined`، و`arguments` لا ترتبط بالمعاملات، و`delete` على متغير يرمي خطأ، وتكرار أسماء المعاملات خطأ، و`with` والكتابات الثمانية محظورة.
- المعرّفات: حروف وأرقام و`$` و`_`؛ لا تبدأ برقم؛ حساسة لحالة الأحرف؛ تُسمح الحروف اليونيكودية. `camelCase` للمتغيرات والدوال، و`PascalCase` للأصناف.
- الكلمات المحجوزة: `break case catch class const continue debugger default delete do else export extends finally for function if import in instanceof new return super switch this throw try typeof var void while with yield let static await async enum implements interface package private protected public`.
- `await` محجوزة في الوحدات والدوال غير المتزامنة؛ و`yield` في المولدات؛ ولا يمكن إسناد `arguments`/`eval` في الوضع الصارم.

## 4) الأنواع والتحويل الضمني والمساواة

| النوع | `typeof` | ملاحظات |
|---|---|---|
| `undefined` | `"undefined"` | مُعلن دون إسناد |
| `null` | `"object"` | غياب متعمّد؛ خطأ تاريخي |
| `boolean` | `"boolean"` | `true` / `false` |
| `number` | `"number"` | IEEE-754 double، 64 بت |
| `bigint` | `"bigint"` | عدد صحيح بدقة اعتباطية |
| `string` | `"string"` | UTF-16، غير قابل للتعديل |
| `symbol` | `"symbol"` | مفتاح خاصية فريد |
| object | `"object"` / `"function"` | المصفوفات والدوال والتواريخ وMap والنسخ |

```js
typeof 1; typeof 1n; typeof "x"; typeof true; typeof undefined;
typeof null;           // "object"  (kept for compatibility)
typeof Symbol("id");   // "symbol"
typeof (() => {});     // "function"
typeof [];             // "object"
Array.isArray([]);     // true
Object.prototype.toString.call([]);    // "[object Array]"
[] instanceof Array;                   // true
[] instanceof Object;                  // true (prototype chain)
Object.create(null) instanceof Object; // false (no prototype)
"x" instanceof String;                 // false (primitive, not wrapper)
```

- `instanceof` يمشي على سلسلة الـ prototype ويفشل عبر الـ realms المختلفة (iframe، سياقات `vm`)؛ فضّل `Array.isArray` و`typeof` أو فحوص العلامة الخاصة (`#f in obj`).

```js
"5" + 1;         // "51"   (+ concatenates when either side is a string)
"5" - 1;         // 4
1 + true;        // 2
[] + {};         // "[object Object]"
Number("");      // 0
Number("12px");  // NaN
parseInt("12px", 10);  // 12  (stops at the first invalid character)
Boolean("0");    // true (any non-empty string is truthy)
```

القيم الكاذبة (falsy) ثماني: `false`، `0`، `-0`، `0n`، `""`، `null`، `undefined`، `NaN`. وكل ما عداها صادق — بما فيها `[]` و`{}` و`"0"` و`"false"` و`new Boolean(false)`.

```js
1 == "1"             // true   (coerces)
1 === "1"            // false
null == undefined    // true
null === undefined   // false
NaN === NaN          // false
Object.is(NaN, NaN)  // true
Object.is(0, -0)     // false
[1] == 1             // true  (array → primitive)
```

- استخدم `===` / `!==` دائمًا؛ الحالة المفيدة الوحيدة لـ `==` هي `x == null` لأنها تطابق `null` و`undefined` معًا.
- يختلف `Object.is` عن `===` فقط في `NaN` و`±0`. القيم الأولية تُنسخ بالقيمة، والكائنات تُنسخ بالمرجع.

## 5) المتغيرات والنطاق والرفع (Hoisting)

| | `var` | `let` | `const` |
|---|---|---|---|
| النطاق | الدالة | الكتلة | الكتلة |
| الرفع | نعم، تُهيأ بـ `undefined` | نعم، لكن في TDZ | نعم، لكن في TDZ |
| إعادة الإسناد | نعم | نعم | لا |
| إعادة التصريح في النطاق نفسه | نعم | لا | لا |
| تصبح خاصية على `globalThis` | نعم (في السكربتات) | لا | لا |

```js
console.log(a);   // undefined — `var` is hoisted and initialized
var a = 1;
// console.log(b); // ReferenceError: Cannot access 'b' before initialization (TDZ)
let b = 2;
const c = 3;
// c = 4;          // TypeError: Assignment to constant variable
{
  let b = 20;     // shadowing: inner block only
}
function f() {
  if (true) {
    var v = 1;    // function-scoped
    let l = 2;    // block-scoped
  }
  console.log(v); // 1
  // console.log(l); // ReferenceError
}
```

- **TDZ** (المنطقة الميتة الزمنية): `let`/`const` موجودان من بداية الكتلة لكن لا يمكن قراءتهما قبل تنفيذ التصريح.
- `const` يمنع إعادة الربط لا التعديل: `const o = {}; o.x = 1;` صالح؛ و`Object.freeze(o)` يمنح ثباتًا سطحيًا.
- استخدم `const` افتراضيًا، و`let` فقط عند إعادة الإسناد، ولا تستخدم `var` أبدًا. تصريحات المستوى الأعلى في الوحدات تخص الوحدة لا الكائن العام؛ و`globalThis` هو الكائن العام المحمول (ES2020).
- تصريحات الدوال تُرفع كاملةً؛ أما تعبيرات الدوال والأسهم فلا. كل نداء ينشئ نطاقًا جديدًا تحتفظ به الإغلاقات (§15).

## 6) المعاملات وأولوية التنفيذ

| المستوى | المعاملات |
|---|---|
| 1 | `()` التجميع |
| 2 | `.` `[]` `?.` `new Ctor(args)` القالب الموسوم |
| 3 | `new Ctor` (بدون أقواس) |
| 4 | `++` `--` (لاحقة) |
| 5 | `!` `~` `+` `-` `typeof` `void` `delete` `await` (بادئة) |
| 6 | `**` (يمينية الترابط) |
| 7 | `*` `/` `%` |
| 8 | `+` `-` |
| 9 | `<<` `>>` `>>>` |
| 10 | `<` `<=` `>` `>=` `in` `instanceof` |
| 11 | `==` `!=` `===` `!==` |
| 12 | `&` |
| 13 | `^` |
| 14 | `\|` |
| 15 | `&&` |
| 16 | `\|\|` |
| 17 | `??` |
| 18 | `? :` (الشرطية) |
| 19 | `=` `+=` `-=` `*=` `/=` `%=` `&&=` `\|\|=` `??=` (يمينية الترابط) |
| 20 | `,` الفاصلة |

```js
2 ** 3 ** 2      // 512 (right-associative)
7 % 3            // 1;  -7 % 3 → -1
1 << 3           // 8
5 & 3            // 1
5 | 3            // 7
5 ^ 3            // 6
~5               // -6
8 >>> 1          // 4   (unsigned shift)
-8 >> 1          // -4  (sign-propagating)
```

- معاملات البتات تحوّل القيم إلى أعداد صحيحة موقّعة 32 بت؛ و`x >>> 0` يحوّلها إلى 32 بت غير موقّعة.
- `&&` / `||` تعيدان أحد المعاملين لا قيمة منطقية: `input || "anon"` تفشل مع `"0"`؛ فضّل `??` التي تتدخل فقط مع `null`/`undefined`.
- خلط `??` مع `&&`/`||` دون أقواس يسبب `SyntaxError`. الإسناد المنطقي (ES2021): `a ||= b`، `a &&= b`، `a ??= b`.
- التسلسل الاختياري: `obj?.a?.b`، `fn?.()`، `arr?.[0]` — يقصّر السلسلة كلها ويعيد `undefined`.
- `in` تفحص السلسلة كاملة؛ و`Object.hasOwn(obj, k)` تفحص الخصائص الذاتية. النصوص تُقارن بوحدات UTF-16 — استخدم `localeCompare`/`Intl.Collator` للبشر.
- `void 0` قيمة `undefined` آمنة؛ و`delete obj.k` يحذف خاصية ذاتية قابلة للحذف.

## 7) الأرقام وMath وBigInt

```js
Number.MAX_SAFE_INTEGER   // 9007199254740991  (2^53 - 1)
Number.MIN_SAFE_INTEGER   // -9007199254740991
Number.MAX_VALUE          // 1.7976931348623157e+308
Number.MIN_VALUE          // 5e-324  (smallest positive)
Number.EPSILON            // 2.220446049250313e-16
0.1 + 0.2                 // 0.30000000000000004
0.1 + 0.2 === 0.3         // false
Math.abs(0.1 + 0.2 - 0.3) < Number.EPSILON   // true
Number.isInteger(5)       // true
Number.isFinite(5)        // true
Number.isSafeInteger(2 ** 53)  // false
Number("42")              // 42
Number.parseInt("42px", 10)    // 42
Number.parseFloat("3.14x")     // 3.14
(255).toString(16)        // "ff"
(1234.5678).toFixed(2)    // "1234.57"
(1234.5678).toPrecision(6)// "1234.57"
Number.isNaN(NaN)         // true; global isNaN("x") coerces → avoid
```

```js
Math.abs(-3); Math.sign(-3); Math.trunc(3.9); Math.floor(3.9); Math.ceil(3.1);
Math.round(3.5)           // 4 (half up, not banker's rounding)
Math.max(1, 2); Math.min(1, 2);
Math.sqrt(16); Math.cbrt(27); Math.hypot(3, 4);
Math.log2(8); Math.log10(1000); Math.exp(1); Math.PI;
Math.random()             // [0, 1), not secure
Math.floor(Math.random() * 6) + 1   // 1..6
crypto.getRandomValues(new Uint32Array(1))[0];   // strong randomness
crypto.randomUUID();                             // RFC 4122 v4 UUID
```

```js
const big = 9007199254740993n;   // literal with n suffix
big + 1n; big * 2n; big / 2n;    // division truncates
// big + 1                       // TypeError: cannot mix BigInt and Number
BigInt("9007199254740993"); BigInt(42);
typeof big;                      // "bigint"
// Math.* rejects BigInt; JSON.stringify throws on BigInt
```

- كل قيم `number` هي doubles: الأعداد الصحيحة الدقيقة تصل فقط إلى 2^53 − 1. استخدم `bigint` للمعرّفات الكبيرة، والوحدات الصحيحة الصغرى (السنتات) للأموال.
- `Math.random()` غير آمنة — لا تستخدمها للرموز أو كلمات المرور أو المعرّفات.
- الفواصل الرقمية `1_000_000` والكتابات `0b1010` و`0o755` و`0xff` مدعومة.

## 8) التواريخ والوقت وIntl

```js
Date.now()                     // epoch milliseconds
const d = new Date();          // now
const fixed = new Date(2024, 0, 15);          // 15 Jan 2024, local — months are 0-based!
const iso = new Date("2024-01-15T10:00:00Z"); // parsed as UTC
d.getFullYear(); d.getMonth(); d.getDate(); d.getDay();  // day: 0 = Sunday
d.getHours(); d.getMinutes(); d.getSeconds(); d.getMilliseconds();
d.getUTCHours(); d.getUTCDate();
d.getTime();                   // epoch ms
d.toISOString();               // "2024-01-15T10:00:00.000Z"
d.toLocaleDateString("ar-EG");
new Date(d);                   // copy
```

- `getMonth()` تبدأ من 0 إلى 11؛ و`getDay()` من 0 (الأحد) إلى 6 — أشهر خطأ في التعامل مع التواريخ.
- كائنات `Date` قابلة للتعديل: `d.setDate(1)` تعدّلها في مكانها؛ انسخها بـ `new Date(d)`.
- حساب التواريخ بالمللي ثانية: `new Date(d.getTime() + 86_400_000)`. أيام التوقيت الصيفي ليست دائمًا 24 ساعة — استخدم واجهات التقويم لإضافة يوم.
- التحليل الموثوق يقتصر على نصوص ISO 8601 ذات منطقة زمنية صريحة. `new Date("2024-01-01")` يُحلَّل كـ UTC، بينما `new Date("2024-01-01T00:00")` محلي.
- المدى: ±8.64e15 مللي ثانية (نحو ±100,000,000 يوم) من نقطة الصفر.

```js
new Intl.DateTimeFormat("en-GB", { dateStyle: "medium", timeStyle: "short" }).format(d);
new Intl.DateTimeFormat("ar-EG", { dateStyle: "full" }).format(d);
new Intl.NumberFormat("en-US", { style: "currency", currency: "USD" }).format(1234.5);
new Intl.NumberFormat("de-DE", { maximumFractionDigits: 1 }).format(1234.5); // "1234,5"
new Intl.RelativeTimeFormat("en", { numeric: "auto" }).format(-1, "day");   // "yesterday"
new Intl.ListFormat("en", { type: "conjunction" }).format(["a", "b", "c"]); // "a, b, and c"
```

- إنشاء منسّقات `Intl` مكلف: أنشئها مرة وأعد استخدامها (خزّنها لكل لغة).
- `Temporal` اقتراح في المرحلة الثالثة (ليس شاملًا بعد): `Temporal.PlainDate`، `Temporal.ZonedDateTime`، `Temporal.Now.instant()`. حتى إطلاقه في كل البيئات استخدم `date-fns` أو `dayjs` أو `luxon`.

## 9) النصوص

```js
const s = "hello";
const t = `hi ${name}, ${1 + 1}`;   // template literal, multiline
s.length                 // 5 (UTF-16 code units, not characters)
s[0]; s.at(-1);          // "h", "o"
s.toUpperCase(); s.toLowerCase();
s.trim(); s.trimStart(); s.trimEnd();
s.includes("ell"); s.startsWith("he"); s.endsWith("lo");
s.indexOf("l"); s.lastIndexOf("l");
s.slice(1, 3);           // "el"
s.substring(1, 3);       // "el" (swaps args if start > end, no negatives)
s.padStart(8, "0"); s.padEnd(8, ".");
s.repeat(3);
s.replace("l", "L");     // first match only
s.replaceAll("l", "L");  // ES2021
s.split(""); s.split(/\s+/);
s.localeCompare("hallo", "de");
```

```js
"a1b2".match(/\d/g);                        // ["1", "2"]
[..."a1b2".matchAll(/([a-z])(\d)/g)];       // [{0:"a1",1:"a",2:"1",index:0,...}, ...]
"abc".replace(/b/, (m) => m.toUpperCase()); // callback replacement
"a,b,,".split(",");                         // ["a","b","",""]
```

### القوالب الحرفية والقوالب الموسومة

```js
const html = `<ul>${items.map((i) => `<li>${i}</li>`).join("")}</ul>`;
function tag(strings, ...values) {
  return strings.reduce((out, str, i) => `${out}${str}${values[i] ?? ""}`, "");
}
tag`a${1}b`;                       // "a1b"
String.raw`C:\new\table`;          // "C:\\new\\table" (no escape processing)
```

### اليونيكود

```js
"😀".length;              // 2 — a surrogate pair
[...'😀'].length;         // 1 — code points
"😀".codePointAt(0);      // 128512
String.fromCodePoint(0x1f600);  // "😀"
"\u{1F600}";              // same character
"é".normalize("NFC") === "e\u0301".normalize("NFC");  // true
```

- `.length` تحسب وحدات UTF-16؛ استخدم `for...of` أو النشر للحصول على نقاط الكود.
- العناقيد الرسومية (الإيموجي مع المعدّلات والأعلام وإيموجي العائلات) تحتاج `Intl.Segmenter`.
- طبّع النص قبل المقارنة أو الحفظ (`NFC` هو الخيار المعتاد). ورتّب النصوص بـ `new Intl.Collator(locale).compare(a, b)` لا بـ `<`.
- أساسيات التعبيرات النمطية: `.` أي محرف عدا السطر الجديد؛ `\d \w \s`؛ `^ $`؛ `* + ? {n,m}`؛ `[] [^]`؛ المجموعات `()`؛ `(?:)` غير ملتقطة؛ `(?<name>)` مسماة؛ lookarounds `(?=) (?!)(?<=) (?<!)`؛ الأعلام `g i m s u y d v`.

## 10) المصفوفات ودوالها

```js
const a = [3, 1, 4];
a.length; a[0]; a.at(-1);
a[5] = 9;                 // sparse array, length 6
a.length = 2;             // truncates
Array.from({ length: 3 }, (_, i) => i);  // [0, 1, 2]
Array.of(7);              // [7]
[...a];                   // shallow copy
```

| الدالة | تعدّل الأصل | تعيد | الاستخدام |
|---|---|---|---|
| `push(...x)` | نعم | الطول الجديد | إضافة في النهاية |
| `pop()` | نعم | العنصر المحذوف | حذف الأخير |
| `unshift(...x)` | نعم | الطول الجديد | إضافة في البداية |
| `shift()` | نعم | العنصر المحذوف | حذف الأول |
| `splice(i, n, ...x)` | نعم | العناصر المحذوفة | إدراج/حذف في أي مكان |
| `sort(fn)` | نعم | المصفوفة نفسها | فرز في المكان |
| `reverse()` | نعم | المصفوفة نفسها | عكس في المكان |
| `fill(v, s, e)` | نعم | المصفوفة نفسها | ملء نطاق |
| `copyWithin(t, s, e)` | نعم | المصفوفة نفسها | نسخ كتلة |
| `slice(s, e)` | لا | مصفوفة جديدة | نسخة من نطاق |
| `concat(...x)` | لا | مصفوفة جديدة | دمج مصفوفات |
| `map(fn)` | لا | مصفوفة جديدة | تحويل |
| `filter(fn)` | لا | مصفوفة جديدة | اختيار |
| `reduce(fn, init)` | لا | أي قيمة | طي من اليسار |
| `reduceRight(fn, init)` | لا | أي قيمة | طي من اليمين |
| `find(fn)` / `findIndex(fn)` | لا | عنصر / فهرس | أول تطابق |
| `findLast(fn)` / `findLastIndex(fn)` | لا | عنصر / فهرس | آخر تطابق (ES2023) |
| `some(fn)` / `every(fn)` | لا | منطقي | بعض / الكل |
| `flat(depth)` / `flatMap(fn)` | لا | مصفوفة جديدة | تسطيح |
| `includes(v)` / `indexOf(v)` | لا | منطقي / فهرس | بحث |
| `join(sep)` | لا | نص | تحويل إلى نص |
| `at(i)` | لا | عنصر | فهرسة سالبة |
| `toSorted` / `toReversed` / `toSpliced` / `with` | لا | مصفوفة جديدة | نسخ دون تعديل الأصل (ES2023) |
| `entries()` / `keys()` / `values()` | لا | مكرّر | تكرار |
| `Array.from(it, fn)` / `Array.of(...x)` | لا | مصفوفة جديدة | إنشاء |
| `Array.isArray(x)` | لا | منطقي | فحص النوع |

```js
[3, 1, 4].sort();                  // [1, 3, 4]  — string order
[10, 9, 1].sort();                 // [1, 10, 9] — wrong for numbers
[10, 9, 1].sort((x, y) => x - y);  // [1, 9, 10]
[1, 2, 3].reduce((sum, x) => sum + x, 0);   // 6
[[1], [2, [3]]].flat(2);                    // [1, 2, 3]
[1, 2].flatMap((x) => [x, x * 10]);         // [1, 10, 2, 20]
[1, 2, 3].findLast((x) => x < 3);           // 2
[1, 2, 3].toReversed();                     // [3, 2, 1], original untouched
[1, 2, 3].with(1, 9);                       // [1, 9, 3]
```

- `sort()` تقارن العناصر بعد تحويلها إلى نصوص بوحدات UTF-16؛ و`undefined` والفراغات تأتي في الآخر. مستقرة منذ ES2019.
- `reduce` على مصفوفة فارغة دون قيمة ابتدائية ترمي `TypeError`.
- `forEach` لا تستطيع التوقف مبكرًا؛ استخدم `for...of` أو `some`. و`map`/`forEach`/`filter` تتجاوز الفراغات في المصفوفات المتناثرة.
- `splice` تعدّل الأصل وتعيد العناصر المحذوفة؛ و`slice` لا تعدّل شيئًا.
- `includes` تستخدم SameValueZero (`NaN` تُطابق)؛ و`indexOf` تستخدم `===` (`NaN` لا تُطابق أبدًا).
- النسخ: `[...a]` و`a.slice()` سطحيان؛ و`structuredClone(a)` عميق (§12).

## 11) المصفوفات المُنمّطة والبيانات الثنائية

```js
const bytes = new Uint8Array(4);            // [0,0,0,0]
const fromArr = Uint8Array.from([1, 2, 3]);
const view = new Uint8Array(buffer, 0, 8);  // view over an ArrayBuffer
bytes.buffer; bytes.byteLength; bytes.length;
bytes.subarray(1, 3);                       // view, shares memory
bytes.slice(1, 3);                          // copy
bytes.set([9, 9], 1);
new DataView(buf).getUint32(0, true);       // little-endian read
const enc = new TextEncoder();
const dec = new TextDecoder();
dec.decode(enc.encode("hello"));            // "hello"
```

| النوع | البايتات | المدى |
|---|---|---|
| `Int8Array` / `Uint8Array` | 1 | −128..127 / 0..255 |
| `Uint8ClampedArray` | 1 | 0..255، تحدّ القيم بدل لفّها (canvas) |
| `Int16Array` / `Uint16Array` | 2 | ±32k / 0..65k |
| `Int32Array` / `Uint32Array` | 4 | ±2.1e9 / 0..4.2e9 |
| `Float32Array` / `Float64Array` | 4 / 8 | IEEE-754 |
| `BigInt64Array` / `BigUint64Array` | 8 | أعداد صحيحة 64 بت |

- المصفوفات المُنمّطة ثابتة الطول ورقمية وتشترك في `ArrayBuffer`؛ `subarray` عرض يشترك في الذاكرة، و`slice` تنسخ.
- في Node، `Buffer` صنف فرعي من `Uint8Array` بدوال إضافية (`toString("hex")`، `Buffer.from`).
- `ArrayBuffer.prototype.transfer` و`.resize` من ES2024؛ و`SharedArrayBuffer` لمشاركة الذاكرة بين الـ workers.

## 12) الكائنات وJSON

```js
const key = "role";
const user = {
  name: "night",                       // shorthand property
  age: 30,
  [key]: "admin",                      // computed key
  greet() { return `hi ${this.name}`; },   // method shorthand
  get label() { return this.name.toUpperCase(); },
  set label(v) { this.name = String(v); },
};
const { name, age = 0, ...rest } = user;   // destructuring + rest
const copy = { ...user };                  // shallow copy
Object.assign({}, user, { age: 31 });      // shallow merge, later wins
Object.keys(user); Object.values(user); Object.entries(user);
Object.fromEntries([["a", 1], ["b", 2]]);  // { a: 1, b: 2 }
Object.hasOwn(user, "name");               // ES2022, safer than hasOwnProperty
"name" in user;                            // includes inherited
delete user.age;                           // removes an own configurable property
```

```js
Object.defineProperty(obj, "id", { value: 1, writable: false, enumerable: false, configurable: false });
Object.getOwnPropertyNames(obj);        // includes non-enumerable string keys
Object.getOwnPropertySymbols(obj);      // symbol keys
Object.create(null);                    // no prototype — safe dictionary
Object.getPrototypeOf(obj); Object.setPrototypeOf(obj, proto);  // setter deoptimizes — avoid hot paths
Object.freeze(obj); Object.isFrozen(obj);   // shallow: no add/remove/change
Object.seal(obj); Object.preventExtensions(obj);
Object.groupBy(items, (x) => x.type);   // ES2024 → { a: [...], b: [...] }
Map.groupBy(items, (x) => x.type);      // ES2024 → Map
```

```js
const clone = structuredClone(original);        // deep clone
structuredClone(obj, { transfer: [buffer] });   // move ArrayBuffer, not copy
```

- `structuredClone` يدعم الكائنات العادية والمصفوفات و`Map` و`Set` و`Date` و`RegExp` و`ArrayBuffer` والمصفوفات المُنمّطة و`Error`.
- يرمي خطأ مع الدوال وعناصر DOM؛ وتُحذف الرموز؛ وتفقد نسخ الأصناف prototypeها؛ وتُقيَّم الـ getters.

```js
JSON.stringify({ a: 1, b: undefined, c: () => {}, d: 1n });
// '{"a":1}' — undefined/function/symbol omitted; BigInt throws TypeError
JSON.stringify([undefined, () => {}]);          // '[null,null]'
JSON.stringify(obj, ["a", "b"], 2);             // key allowlist + 2-space indent
JSON.stringify(obj, (k, v) => (k === "secret" ? undefined : v));
JSON.parse(text, (k, v) => (k === "date" ? new Date(v) : v));
```

- JSON لا يدعم التعليقات ولا الفواصل اللاحقة ولا `undefined` ولا `NaN`/`Infinity` (تصبح `null`) ولا المراجع الدائرية.
- `Date` تُسلسَل عبر `toJSON()` إلى نص ISO؛ أعد إحياءها يدويًا. و`toJSON()` تخصّص مخرجات أي كائن.
- يضيف ES2025 الدالة `JSON.rawJSON()` ومعامل `context.source` لدالة الإحياء في `JSON.parse`.

## 13) Map وSet وWeakMap وWeakSet

```js
const m = new Map([["a", 1], ["b", 2]]);
m.set("c", 3); m.get("a"); m.has("b"); m.delete("b"); m.size;
m.keys(); m.values(); m.entries();
for (const [k, v] of m) { }
const obj = Object.fromEntries(m);
const m2 = new Map(Object.entries({ a: 1 }));
const s = new Set([1, 2, 2]);        // Set { 1, 2 }
s.add(3); s.has(1); s.delete(2); s.size; s.clear();
[...s];                              // [1, 3]
// ES2025 set methods
a.union(b); a.intersection(b); a.difference(b); a.symmetricDifference(b);
a.isSubsetOf(b); a.isSupersetOf(b); a.isDisjointFrom(b);
```

```js
const wm = new WeakMap();            // keys must be objects
wm.set(node, { clicks: 0 });
wm.get(node); wm.has(node); wm.delete(node);
const ws = new WeakSet();            // values must be objects
ws.add(node); ws.has(node);
```

| البنية | المفاتيح | الترتيب | قابلة للتكرار | الاستخدام |
|---|---|---|---|---|
| `Object` | نص/symbol | الإدراج غالبًا | لا | السجلات وJSON |
| `Map` | أي قيمة | الإدراج | نعم | البحث والعدّ والمفاتيح غير النصية |
| `Set` | قيم | الإدراج | نعم | التفرد والعضوية |
| `WeakMap` | كائنات فقط | لا | لا | بيانات خاصة وبيانات DOM وذاكرة مؤقتة |
| `WeakSet` | كائنات فقط | لا | لا | علامات "مُشاهد" دون تسريب |

- `Map` تقارن المفاتيح بـ SameValueZero (`NaN` صالحة؛ و`0` و`-0` متماثلتان).
- `Map`/`Set` غير قابلتين للتسلسل في JSON — حوّلهما بـ `Object.fromEntries` / `[...set]`.
- المجموعات الضعيفة لا تمنع جمع القمامة ولا تعرض `size` أو تكرارًا؛ وهذا هو الغرض منها.

## 14) التكرار والمتتاليات والمولدات

```js
for (let i = 0; i < 3; i++) { }
for (const v of [1, 2]) { }                 // values, uses Symbol.iterator
for (const ch of "ab") { }                  // code points, not UTF-16 units
for (const [k, v] of Object.entries(obj)) { }
for (const k in obj) { }                    // enumerable string keys, includes inherited
while (cond) { }
do { } while (cond);
outer: for (const a of xs) {
  for (const b of ys) {
    if (skip) continue outer;
    if (stop) break outer;
  }
}
```

```js
function* idGen() {
  let id = 1;
  while (true) yield id++;
}
const g = idGen();
g.next();                      // { value: 1, done: false }
g.next();                      // { value: 2, done: false }
function* concat(...iters) {
  for (const it of iters) yield* it;   // delegate
}
[...concat([1], [2, 3])];      // [1, 2, 3]
```

```js
async function* pages(url) {
  let next = url;
  while (next) {
    const body = await (await fetch(next)).json();
    yield body.items;
    next = body.next;
  }
}
for await (const items of pages("/api/items")) console.log(items.length);
// ES2025 iterator helpers: lazy map/filter/take/drop/flatMap/reduce/toArray
[1, 2, 3].values().map((x) => x * 2).take(2).toArray();   // [2, 4]
```

- المتتاليات (iterables): `Array`، `String`، `Map`، `Set`، `TypedArray`، `arguments`، `NodeList`، المولدات، وأي شيء يملك `[Symbol.iterator]`.
- `for...in` يمشي على أسماء الخصائص (بما فيها الموروثة القابلة للعدّ) — استخدمه للكائنات فقط، مع `Object.hasOwn` عند الحاجة.
- المولدات آلات حالة كسولة؛ `.return(v)` ينهيها مبكرًا، و`.throw(e)` يرمي داخل المولد.
- المكرّرات غير المتزامنة تنفّذ `[Symbol.asyncIterator]`؛ استهلكها بـ `for await...of`.

## 15) الدوال والإغلاقات

```js
function add(a, b = 0) { return a + b; }        // declaration: fully hoisted
const mul = function (a, b) { return a * b; };  // expression: not hoisted
const sub = (a, b) => a - b;                    // arrow: expression body
const log = (...args) => { console.log(...args); };
function collect(first, ...rest) { return [first, rest]; }   // rest, last only
Math.max(...[1, 2, 3]);                                      // spread into a call
const opts = ({ x = 1, y = 2 } = {}) => x + y;               // destructured defaults
```

- دوال الأسهم لا تملك `this` أو `arguments` أو `super` أو `new.target` خاصة بها، ولا تصلح كـ constructors.
- المعاملات الافتراضية تُقيَّم وقت النداء من اليسار إلى اليمين، ويمكنها الإشارة إلى معاملات سابقة.
- `arguments` موجودة فقط داخل أجسام `function` وهي شبيهة بالمصفوفة؛ فضّل معاملات rest.
- تصريحات الدوال تُرفع مع جسمها؛ أما التعبيرات والأسهم فترفع الربط فقط (`const` → TDZ).

```js
function counter() {
  let count = 0;                 // captured by the closure
  return { inc: () => ++count, get value() { return count; } };
}
const c = counter();
c.inc(); c.value;                // 1
function memoize(fn) {           // memoization (string keys; WeakMap for objects)
  const cache = new Map();
  return (...args) => {
    const key = JSON.stringify(args);
    if (!cache.has(key)) cache.set(key, fn(...args));
    return cache.get(key);
  };
}
```

```js
function debounce(fn, ms = 300) {          // run after calls stop
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), ms);
  };
}
function throttle(fn, ms = 300) {          // at most once per interval
  let last = 0;
  return (...args) => {
    const now = Date.now();
    if (now - last >= ms) { last = now; fn(...args); }
  };
}
```

- الدوال عالية الرتبة تأخذ دوال أو تعيدها: `map`، `filter`، `compose`، middleware. وIIFE بالصيغة `(() => { ... })()` تنشئ نطاقًا خاصًا؛ والـ currying يحوّل `f(a, b)` إلى `f(a)(b)`.
- أبقِ الدوال نقية قدر الإمكان؛ والآثار الجانبية تنتمي إلى الأطراف.
- يمكن فحص `fn.name` و`fn.length` (المعاملات قبل أول افتراضي/rest) و`fn.toString()`.

## 16) `this` وcall/apply/bind

```js
const obj = {
  name: "night",
  greet(greeting = "hi") { return `${greeting} ${this.name}`; },
};
obj.greet();                       // "hi night"  — method call
const detached = obj.greet;
detached();                        // TypeError in strict mode: this is undefined
detached.call({ name: "x" }, "yo");    // "yo x"
detached.apply({ name: "y" }, ["yo"]); // same, args as array
const bound = detached.bind({ name: "z" });
bound("yo");                       // "yo z"; bind cannot be re-bound
```

قواعد ربط `this` من الأعلى إلى الأدنى:

1. `new Fn()` → `this` هو الكائن الجديد.
2. `fn.call(x)` / `fn.apply(x)` / `fn.bind(x)` → `this` صريحة.
3. `obj.fn()` → `this` هي `obj` (المستقبِل قبل النقطة).
4. النداء العادي `fn()` → `undefined` في الوضع الصارم/الوحدات، و`globalThis` في الوضع غير الصارم.
5. دوال الأسهم → `this` معجمية من النطاق المحيط؛ و`bind` لا تؤثر عليها.
6. دوال الأصناف صارمة وغير مرتبطة تلقائيًا؛ مرّر `() => this.method()` أو اربط في الـ constructor.

- `bind` تثبّت أيضًا المعاملات الأولى (تطبيق جزئي): `const inc = add.bind(null, 1)`.
- لا تعتمد على `this` داخل callbacks تُمرَّر إلى `map`/`setTimeout` إلا إذا ربطتها.

## 17) الـ Prototypes والأصناف

```js
const proto = { greet() { return "hi"; } };
const obj = Object.create(proto);
Object.getPrototypeOf(obj) === proto;   // true
proto.isPrototypeOf(obj);               // true
obj.hasOwnProperty("greet");            // false — inherited
Object.hasOwn(obj, "greet");            // false
obj.greet();                            // "hi"
// Pre-ES2015 pattern: `function Point(x, y) { this.x = x; this.y = y; }`
// Point.prototype.dist = function () { return Math.hypot(this.x, this.y); };
// const p = new Point(3, 4); p.dist() → 5; p instanceof Point → true
```

- `new Fn()` ينشئ كائنًا prototypeه هو `Fn.prototype`، ويشغّل `Fn` وهذا الكائن هو `this`، ويعيده ما لم تُعِد `Fn` كائنًا.
- البحث يمشي على السلسلة حتى `Object.prototype` (أو `null`). و`instanceof` تفحص وجود `Ctor.prototype` في السلسلة؛ ويمكن تجاوزها بـ `Symbol.hasInstance`.
- الإسناد إلى خاصية موروثة ينشئ خاصية ذاتية؛ ولا يعدّل الـ prototype.
- `class` صياغة فوق هذا النموذج: الدوال على `prototype`، والحقول على النسخ.

```js
class Shape {
  static #count = 0;
  #name;
  constructor(name) { this.#name = name; Shape.#count++; }
  get name() { return this.#name; }
  set name(value) { this.#name = String(value); }
  area() { return 0; }
  toString() { return `${this.constructor.name}(${this.#name})`; }
  static create(...args) { return new this(...args); }
  static get count() { return Shape.#count; }
  static { Shape.#count ??= 0; }        // static initialization block (ES2022)
}
class Circle extends Shape {
  #radius;
  constructor(radius) {
    super("circle");             // must run before touching this
    this.#radius = radius;
  }
  area() { return Math.PI * this.#radius ** 2; }
  toString() { return `${super.toString()} r=${this.#radius}`; }
}
Circle.create(2).area();         // 12.566…
```

- الحقول الخاصة `#fields` غير قابلة للوصول فعليًا خارج جسم الصنف؛ افحصها بـ `#name in obj` (ES2022).
- الحقول الخاصة غير قابلة للعدّ ولا تظهر في `Object.keys` أو `JSON.stringify` أو الـ proxies.
- أعضاء `static` تخص الصنف؛ و`static #private` مدعوم.
- `extends` تقبل أي تعبير؛ و`super()` تنادي constructor الأب، و`super.m()` تنادي دالة الأب.
- الأصناف لا تُرفع (TDZ)، وهي صارمة دائمًا، ولا تُنادى دون `new`.
- التركيب (composition) أفضل عادة من الوراثة العميقة؛ والمزج عبر `class extends mixin(Base)`.

## 18) الرموز (Symbols)

```js
const id = Symbol("id");           // unique, never equal to another symbol
const other = Symbol("id");
id === other;                      // false
const key = Symbol.for("app.id");  // global registry
Symbol.keyFor(key);                // "app.id"
Symbol.for("app.id") === key;      // true
const obj = { [id]: 1 };
Object.keys(obj);                  // [] — symbol keys are skipped
Object.getOwnPropertySymbols(obj);// [Symbol(id)]
JSON.stringify(obj);               // "{}"
```

- الرموز المعروفة تخصّص سلوك اللغة: `Symbol.iterator`، `Symbol.asyncIterator`، `Symbol.toPrimitive`، `Symbol.toStringTag`، `Symbol.hasInstance`، `Symbol.species`.
- الرموز مخفية عن `for...in` و`Object.keys` وJSON — مناسبة للبيانات الوصفية لا للبيانات المُسلسلة.
- `Symbol("x").description` تعيد `"x"`.

## 19) الوحدات (ESM وCommonJS)

```js
// math.js — ESM
export const PI = 3.14;
export function add(a, b) { return a + b; }
export default class Calculator { }
export { add as plus };
export * from "./other.js";
// app.js
import Calc, { PI as pi, add as plus } from "./math.js";
import * as math from "./math.js";
const mod = await import("./heavy.js");       // dynamic import, returns a promise
if (cond) await import("./optional.js");      // code splitting / lazy load
console.log(import.meta.url);                 // file:// URL of this module
console.log(import.meta.dirname);             // Node 20.11+
// import attributes (ES2025)
import data from "./data.json" with { type: "json" };
```

```js
// legacy.cjs — CommonJS
const fs = require("node:fs");
module.exports = { run };
exports.helper = () => {};
console.log(__dirname, __filename);
```

| | ESM | CommonJS |
|---|---|---|
| الصياغة | `import` / `export` | `require` / `module.exports` |
| التحميل | غير متزامن، ساكن، مرفوع | متزامن، وقت التشغيل |
| الروابط | حيّة، للقراءة فقط | قيم منسوخة |
| `this` في المستوى الأعلى | `undefined` | `module.exports` |
| `await` في المستوى الأعلى | نعم | لا |
| الملف | `.mjs`، أو `.js` مع `"type": "module"` | `.cjs`، أو `.js` دون `type` |
| `__dirname` | `import.meta.dirname` (Node 20.11+) | متاح |

- ESM صارمة دائمًا ومؤجلة ومنقّاة بالتكرار حسب URL المُحلَّل.
- `"exports"` في `package.json` تتحكم بما يمكن للمستهلكين استيراده؛ و`"type": "module"` تقلب الافتراضي لملفات `.js`.
- `import()` الديناميكي يعمل في النظامين وفي المتصفح. وNode 22+ تستطيع `require()` لمخططات ESM المتزامنة.

## 20) التحكم في التدفق

```js
if (x > 0) { } else if (x === 0) { } else { }
const label = x > 0 ? "positive" : x < 0 ? "negative" : "zero";
switch (action) {
  case "add":
  case "plus":           // fallthrough on purpose
    add();
    break;
  default:
    throw new Error(`unknown action: ${action}`);
}
for (let i = 0; i < 10; i++) { if (i === 3) continue; if (i === 8) break; }
for (const item of items) { }
for (const key in object) { if (!Object.hasOwn(object, key)) continue; }
for await (const chunk of stream) { }
while (queue.length) { queue.pop(); }
do { attempt++; } while (attempt < 3 && !ok);
```

- `switch` تستخدم `===`؛ ودون `break` يتساقط التنفيذ إلى الحالة التالية.
- التسميات (labels) تعمل مع `break`/`continue` على الحلقات؛ وفضّل دالة مساعدة على التعشيق العميق.
- `forEach` لا تستطيع `break`؛ استخدم `for...of` أو `some` أو `every`.
- جمل الحماية (`if (!ok) return;`) تُبقي التعشيق سطحيًا.

## 21) الأخطاء ومعالجتها

```js
try {
  risky();
} catch (err) {              // optional binding since ES2019: catch { }
  if (err instanceof RangeError) throw err;    // rethrow what you cannot handle
  console.error(err.name, err.message, err.stack);
} finally {
  cleanup();                 // always runs, even on return/throw
}
```

| النوع | السبب الشائع |
|---|---|
| `Error` | الصنف الأساسي |
| `TypeError` | نوع خاطئ، نداء `undefined`، إسناد لخاصية للقراءة فقط |
| `ReferenceError` | معرّف غير معروف، وصول داخل TDZ |
| `RangeError` | طول غير صالح، `toFixed(200)`، تجاوز المكدس |
| `SyntaxError` | خطأ تحليل، JSON غير صالح في `JSON.parse` |
| `URIError` | مدخل `decodeURIComponent` مشوّه |
| `AggregateError` | عدة أخطاء، مثل رفض `Promise.any` |
| `EvalError` | قديم وغير مستخدم |

```js
class AppError extends Error {
  constructor(message, { cause, code } = {}) {
    super(message, { cause });     // cause is ES2022
    this.name = "AppError";
    this.code = code;
  }
}
try {
  throw new AppError("db down", { cause: new Error("ECONNREFUSED"), code: "DB_DOWN" });
} catch (e) {
  e instanceof AppError;   // true
  e instanceof Error;      // true
  e.cause?.message;        // "ECONNREFUSED"
}
```

- ارمِ دائمًا كائنات `Error` لا نصوصًا؛ فهي تحمل `stack` و`name`. والأخطاء المخصصة يجب أن تضبط `name` وتنادي `super` لتعمل `instanceof`.
- `finally` يعمل مع `return` أيضًا؛ و`return` داخل `finally` يبتلع الاستثناءات — لا تفعل ذلك.
- الأخطاء داخل الدوال غير المتزامنة تصبح promises مرفوضة؛ و`await` داخل `try` يلتقطها.
- الرفض غير المعالَج: `window.addEventListener("unhandledrejection", ...)` في المتصفح، و`process.on("unhandledRejection", ...)` في Node.
- `Error.captureStackTrace` خاصة بـ V8 (Node، Chrome) — تجنّبها في الكود المحمول.

## 22) حلقة الأحداث وPromises وasync/await

```text
call stack → microtasks (promises, queueMicrotask) → one macrotask (timer, I/O, message) → render → repeat
```

```js
console.log("1");
setTimeout(() => console.log("4"), 0);
Promise.resolve().then(() => console.log("3"));
console.log("2");
// 1 2 3 4 — microtasks drain before the timer
```

```js
const p = new Promise((resolve, reject) => {
  // executor runs synchronously
  if (ok) resolve(value); else reject(new Error("bad"));
});
p.then((v) => v + 1).catch((e) => console.error(e)).finally(() => cleanup());
Promise.resolve(1);
Promise.reject(new Error("x"));
Promise.all([p1, p2]);          // all values, rejects on first rejection
Promise.allSettled([p1, p2]);   // [{ status, value|reason }, ...]
Promise.any([p1, p2]);          // first fulfilled, AggregateError if all reject
Promise.race([p1, p2]);         // first settled (fulfilled or rejected)
Promise.withResolvers();        // ES2024 → { promise, resolve, reject }
Promise.try(fn);                // ES2025 → wraps sync throws into a rejection
```

```js
async function load(url) {
  const res = await fetch(url);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();            // returning a promise is fine
}
const a = await load(u1);
const b = await load(u2);       // sequential
const [c, d] = await Promise.all([load(u1), load(u2)]);   // parallel
const ac = new AbortController();
const timer = setTimeout(() => ac.abort(new Error("timeout")), 5000);
try {
  const res = await fetch(url, { signal: ac.signal });
  await res.json();
} finally {
  clearTimeout(timer);
}
fetch(url, { signal: AbortSignal.timeout(5000) });
AbortSignal.any([ac.signal, AbortSignal.timeout(1000)]);
```

- الـ promise إما معلّقة أو منفّذة أو مرفوضة؛ وتستقر مرة واحدة. و`.then` تعيد promise جديدة؛ وإعادة promise تُسطَّح.
- الدوال `async` تعيد promise دائمًا؛ و`await` توقف تلك الدالة فقط لا الخيط.
- `await` داخل حلقة تسلسلي؛ استخدم `Promise.all` للأعمال المستقلة.
- `forEach(async ...)` لا تنتظر — استخدم `for...of` أو `Promise.all(items.map(...))`.
- `setTimeout` تعيد كائن `Timeout` في Node (`unref()` تسمح للعملية بالخروج) ورقمًا في المتصفح.
- `queueMicrotask(fn)` تجدول microtask؛ و`setImmediate(fn)` خاصة بـ Node (طور الـ check).

## 23) المتصفح: DOM والأحداث والنماذج

```js
const el = document.querySelector("#app");
const items = document.querySelectorAll(".item");   // static NodeList
el.closest("section");          // nearest ancestor matching
el.matches(".active");
el.parentElement; el.children; el.childNodes;
el.firstElementChild; el.lastElementChild;
el.nextElementSibling; el.previousElementSibling;
el.querySelector("a");
const div = document.createElement("div");
div.className = "box";
div.classList.add("a", "b"); div.classList.toggle("active");
div.dataset.userId = "7";            // <div data-user-id="7">
div.textContent = "hi";              // safe: text only
div.append("text", node); div.prepend(node);
div.setAttribute("aria-label", "x");
div.style.setProperty("--gap", "8px");
el.before(node); el.after(node); el.replaceWith(node); el.remove();
const frag = document.createDocumentFragment();
frag.append(a, b);
container.append(frag);              // one reflow
```

```js
el.addEventListener("click", handler, { capture: false, once: true, passive: true });
el.removeEventListener("click", handler);          // same function reference
document.addEventListener("click", (e) => {        // event delegation
  const btn = e.target.closest("[data-action]");
  if (!btn) return;
  e.preventDefault();
  handle(btn.dataset.action);
});
```

- طور الالتقاط (capturing): window → الهدف؛ ثم الفقاعات (bubbling): الهدف → window. و`{ capture: true }` يستمع في النزول.
- `e.target` هو العنصر الأصل؛ و`e.currentTarget` هو العنصر المثبَّت عليه المستمع.
- `stopPropagation()` توقف الرحلة؛ و`stopImmediatePropagation()` تتجاوز أيضًا بقية المستمعين على العنصر نفسه.
- `preventDefault()` تلغي السلوك الافتراضي (التنقل، إرسال النموذج، تبديل checkbox).
- `{ signal }` تسمح لـ `AbortController` بإزالة المستمع. والأحداث المخصصة: `el.dispatchEvent(new CustomEvent("app:ready", { detail, bubbles: true }))`.

```js
form.addEventListener("submit", (e) => {
  e.preventDefault();
  const data = Object.fromEntries(new FormData(form));
  if (!form.checkValidity()) { form.reportValidity(); return; }
  save(data);
});
input.value; input.checked; input.files;
input.setCustomValidity("bad");
```

- استخدم `textContent` لبيانات المستخدم؛ و`innerHTML` تحلّل HTML وتفتح باب XSS (§30).
- جمّع قراءات DOM وكتاباته لتجنّب إهدار التخطيط؛ وفضّل `DocumentFragment` و`replaceChildren`.
- عناصر `template`: `const node = tpl.content.cloneNode(true)`. وShadow DOM: `el.attachShadow({ mode: "open" })`.

## 24) المتصفح: التخزين والشبكة والروابط وWorkers

```js
localStorage.setItem("token", "abc");    // strings only, ~5 MB, synchronous
localStorage.getItem("token");
localStorage.removeItem("token");
localStorage.clear();
sessionStorage.setItem("tab", "1");      // cleared when the tab closes
const user = JSON.parse(localStorage.getItem("user") ?? "null");
localStorage.setItem("user", JSON.stringify(user));
```

- حدث `storage` يُطلق في تبويبات *أخرى* لنفس الأصل. وتجنّب الأسرار في `localStorage` عند احتمال XSS؛ وفضّل كوكيز `HttpOnly`.
- IndexedDB تخزّن البيانات المهيكلة الكبيرة بشكل غير متزامن:

```js
const req = indexedDB.open("app", 1);
req.onupgradeneeded = () => req.result.createObjectStore("kv");
const db = await new Promise((ok, err) => { req.onsuccess = () => ok(req.result); req.onerror = () => err(req.error); });
db.transaction("kv", "readwrite").objectStore("kv").put({ id: 1 }, "user");
```

```js
const res = await fetch("/api/items", {
  method: "POST",
  headers: { "content-type": "application/json", authorization: `Bearer ${token}` },
  body: JSON.stringify({ name }),
  credentials: "same-origin",           // "include" sends cross-origin cookies
  signal: AbortSignal.timeout(5000),
});
if (!res.ok) throw new Error(`HTTP ${res.status}`);
const data = await res.json();          // .text() .blob() .arrayBuffer() .body
```

- `fetch` ترفض فقط عند أخطاء الشبكة؛ و4xx/5xx تُحلّ بنجاح — افحص `res.ok`.
- كوكيز النطاقات المتقاطعة تحتاج `credentials: "include"` مع CORS `Access-Control-Allow-Credentials`.
- `res.body` هو `ReadableStream`؛ و`for await (const chunk of res.body)` يعمل في المحركات الحديثة.

```js
const u = new URL("https://example.com/a/b?x=1#top");
u.protocol; u.host; u.hostname; u.port; u.pathname; u.search; u.hash;
u.searchParams.get("x"); u.searchParams.set("y", "2");
u.searchParams.append("y", "3"); u.searchParams.getAll("y");   // ["2","3"]
u.toString(); new URL("/api", location.origin);
new URLSearchParams({ a: "1", b: "2" }).toString();             // "a=1&b=2"
history.pushState({ page: 2 }, "", "/page/2");
history.replaceState({}, "", "/page/3");
addEventListener("popstate", (e) => render(e.state));
```

```js
const worker = new Worker(new URL("./worker.js", import.meta.url), { type: "module" });
worker.postMessage({ n: 40 }, [buffer]);   // second arg transfers ownership
worker.onmessage = (e) => console.log(e.data);
worker.terminate();
// worker.js
self.onmessage = (e) => self.postMessage(fib(e.data.n));
```

- لا تملك الـ workers DOM؛ تواصل معها بـ `postMessage` (نسخ مهيكل) وانقل `ArrayBuffer` لتجنّب النسخ.
- Canvas: `const ctx = canvas.getContext("2d"); ctx.fillRect(0, 0, 10, 10);` و`requestAnimationFrame(loop)`.

## 25) Node.js: بيئة التشغيل والوحدات الأساسية

```js
import { readFile, writeFile, appendFile, mkdir, readdir, rm, stat } from "node:fs/promises";
const text = await readFile("data.txt", "utf8");   // omit "utf8" for a Buffer
await writeFile("out.json", JSON.stringify(data, null, 2));
await appendFile("log.txt", "line\n");
await mkdir("tmp/a", { recursive: true });
const entries = await readdir(".", { withFileTypes: true });
const info = await stat("out.json");               // .size .mtimeMs .isFile()
await rm("tmp", { recursive: true, force: true });
```

```js
import path from "node:path";
path.join("a", "b", "..", "c");      // "a/c"
path.resolve("a", "b");              // absolute path from cwd
path.basename("/x/y.txt");           // "y.txt"
path.dirname("/x/y.txt");            // "/x"
path.extname("y.txt");               // ".txt"
path.parse("/x/y.txt");              // { root, dir, base, ext, name }
path.relative("/a", "/a/b/c");       // "b/c"
import os from "node:os";
os.platform(); os.arch(); os.homedir(); os.tmpdir();
os.cpus().length; os.totalmem(); os.freemem(); os.EOL; os.hostname();
process.argv.slice(2);        // user args
process.env.NODE_ENV;         // environment variables (strings)
process.cwd();                // current working directory
process.platform; process.version; process.pid;
process.exitCode = 1;         // prefer over process.exit()
process.on("SIGINT", () => { cleanup(); process.exit(130); });
```

```js
import { createServer } from "node:http";
const server = createServer((req, res) => {
  const url = new URL(req.url, `http://${req.headers.host}`);
  if (req.method === "GET" && url.pathname === "/health") {
    res.writeHead(200, { "content-type": "application/json" });
    res.end(JSON.stringify({ ok: true }));
    return;
  }
  res.writeHead(404).end();
});
server.listen(3000, () => console.log("http://localhost:3000"));
```

- استخدم البادئة `node:` للوحدات المدمجة (`node:fs`)، ولا تستخدم اسمًا نسبيًا مجردًا.
- `fs/promises` غير متزامنة؛ أما نداءات `fs` المتزامنة (`readFileSync`) فتوقف حلقة الأحداث.
- معاملات سطر الأوامر دون اعتماديات:

```js
import { parseArgs } from "node:util";
const { values, positionals } = parseArgs({
  args: process.argv.slice(2),
  options: { out: { type: "string", short: "o" }, watch: { type: "boolean" } },
  allowPositionals: true,
});
```

- ملفات البيئة: `node --env-file=.env app.js` (Node 20.6+)؛ وقيم `process.env` نصوص دائمًا.
- أكواد الخروج: `0` نجاح، `1` فشل عام، `2` استخدام خاطئ، `130` لـ SIGINT، `143` لـ SIGTERM. اضبط `process.exitCode` ودع الحلقة تنتهي.

## 26) Node.js: الجداول والأحداث وWorkers والعمليات الفرعية

```js
import { EventEmitter } from "node:events";
class Job extends EventEmitter {
  run() {
    this.emit("start", { id: 1 });
    try { this.emit("done", { id: 1 }); }
    catch (err) { this.emit("error", err); }   // unhandled "error" throws
  }
}
const job = new Job();
job.once("done", (p) => console.log("done", p.id));
job.on("error", (e) => console.error(e.message));
job.run();
```

```js
import { createReadStream, createWriteStream } from "node:fs";
import { pipeline } from "node:stream/promises";
import { createGzip } from "node:zlib";
await pipeline(createReadStream("in.txt"), createGzip(), createWriteStream("out.txt.gz"));
for await (const chunk of createReadStream("in.txt")) { }
```

- الجداول (streams) أنواعها `Readable` و`Writable` و`Duplex` و`Transform`؛ تُطلق `data` و`end` و`error`، وتدعم الضغط الخلفي (backpressure).
- فضّل `pipeline()` على `.pipe()` — فهي تنشر الأخطاء وتدمّر الجداول.

```js
import { Worker, isMainThread, parentPort, workerData } from "node:worker_threads";
if (isMainThread) {
  const w = new Worker(new URL(import.meta.url), { workerData: { n: 35 } });
  w.on("message", (v) => console.log("fib", v));
  w.on("error", console.error);
} else {
  const fib = (n) => (n < 2 ? n : fib(n - 1) + fib(n - 2));
  parentPort.postMessage(fib(workerData.n));
}
```

```js
import { execFile, spawn } from "node:child_process";
import { promisify } from "node:util";
const run = promisify(execFile);
const { stdout } = await run("git", ["rev-parse", "HEAD"]);   // no shell
const child = spawn("ls", ["-la"], { stdio: "inherit" });       // streaming
child.on("exit", (code, signal) => console.log({ code, signal }));
```

- `exec` تشغّل shell (خطر حقن مع مدخلات المستخدم)؛ أما `execFile`/`spawn` فلا.
- `fork("./worker.js")` تبدأ عملية Node أخرى بقناة IPC.
- `worker_threads` تتشارك الذاكرة فقط عبر `SharedArrayBuffer`؛ والرسائل تُنسخ نسخًا مهيكلًا.

## 27) التنقيح وقياس الأداء والتحسين

```bash
node --inspect app.js              # attach DevTools / chrome://inspect
node --inspect-brk app.js          # break on first line
node --cpu-prof app.js             # writes a CPU profile to disk
node --heap-prof app.js            # heap allocation profile
node --enable-source-maps app.js   # map stack traces through bundlers
node --trace-warnings app.js
```

- `debugger;` توقف التنفيذ عند اتصال المنقّح؛ و`console.table` و`console.dir` و`console.trace` و`console.time/timeEnd` تساعد محليًا.
- DevTools: Sources (نقاط التوقف)، Performance (مخطط اللهب والمهام الطويلة)، Memory (لقطات الكومة)، Network (المخطط الزمني وأحجام البيانات).
- `performance.now()` تعطي مللي ثانية عالية الدقة.

قواعد الأداء:

- **لا توقف حلقة الأحداث**: تجنّب الإدخال/الإخراج المتزامن والحلقات الضخمة و`JSON.parse` العملاق داخل معالجات الطلبات. انقل العمل إلى `worker_threads` أو عملية فرعية.
- **Debounce/throttle** للأحداث المتكررة (input، scroll، resize) — §15.
- **خزّن منسّقات `Intl`** والتعبيرات النمطية المترجمة؛ فإنشاؤها مكلف.
- **جمّع عمل DOM**: اقرأ التخطيط مرة واكتب مرة؛ فالتناوب بين القراءة والكتابة يسبب إهدار التخطيط.
- **فضّل `Map`/`Set`** للبحث المتكرر؛ فـ `arr.includes` داخل حلقة تعقيدها O(n²).
- **تسريبات الذاكرة**: `setInterval` منسي، ومستمعون لا يُزالون، وإغلاقات تحتفظ بكائنات كبيرة، وذاكرات مؤقتة بلا حدود، وعناصر DOM منفصلة. استخدم إشارات `AbortController` و`WeakMap`/`WeakSet` للذاكرات المرتبطة بالكائنات.
- يستخدم V8 جامع قمامة أجيال؛ لا يمكنك التحرير يدويًا لكن يمكنك إسقاط المراجع. و`global.gc()` فقط مع `--expose-gc`.
- قِس قبل التحسين؛ استخدم `--cpu-prof` أو DevTools لا الحدس.

## 28) الاختبار

```js
// math.test.js — built-in runner, no dependencies
import { test, describe } from "node:test";
import assert from "node:assert/strict";
import { add } from "../src/math.js";
describe("add", () => {
  test("adds numbers", () => {
    assert.equal(add(1, 2), 3);
    assert.deepEqual({ a: 1 }, { a: 1 });
    assert.throws(() => add("x"), /not a number/);
    assert.rejects(async () => { throw new Error("bad"); }, /bad/);
  });
});
```

```bash
node --test                     # discovers *.test.js and test/**
node --test --experimental-test-coverage
node --test --test-name-pattern="adds"
```

```js
import { mock } from "node:test";
const fn = mock.fn((x) => x * 2);
fn(2); fn.mock.calls.length;              // 1
mock.method(console, "log", () => {});    // replace and restore
mock.timers.enable({ apis: ["setTimeout"] });
```

| المشغّل | واجهة الاختبار | المحاكاة | التغطية |
|---|---|---|---|
| `node:test` | `test`، `describe`، `it` | `mock.fn`، `mock.method` | `--experimental-test-coverage` |
| Vitest | `test`، `describe`، `expect` | `vi.fn()`، `vi.spyOn` | `vitest run --coverage` |
| Jest | `test`، `describe`، `expect` | `jest.fn()`، `jest.spyOn` | `jest --coverage` |

```js
// Vitest / Jest style
import { it, expect, vi } from "vitest";
it("calls the API", async () => {
  const fetchMock = vi.fn().mockResolvedValue({ ok: true, json: async () => ({}) });
  globalThis.fetch = fetchMock;
  await load();
  expect(fetchMock).toHaveBeenCalledTimes(1);
});
```

- اختبر السلوك لا التنفيذ؛ واحتفظ بفكرة تأكيد واحدة لكل اختبار.
- الاختبارات الجدولية: `test.each` في Vitest/Jest، وحلقة مع `test` في `node:test`.
- حاكِ عند الحدود (الشبكة، الساعة، العشوائية) لا الوحدة قيد الاختبار.
- التغطية إشارة لا هدف؛ وتغطية الفروع أهم من تغطية الأسطر.

## 29) الأدوات والحزم والبناء

```json
{
  "name": "app",
  "version": "1.0.0",
  "type": "module",
  "main": "./src/index.js",
  "exports": { ".": "./src/index.js", "./utils": "./src/utils.js" },
  "engines": { "node": ">=20" },
  "scripts": {
    "dev": "node --watch src/main.js",
    "test": "node --test",
    "lint": "eslint .",
    "format": "prettier --write .",
    "build": "esbuild src/main.js --bundle --minify --outfile=dist/app.js"
  },
  "dependencies": {},
  "devDependencies": {}
}
```

```bash
npm install                 # from package.json
npm ci                      # clean install from the lockfile (CI)
npm install -D vitest       # dev dependency
npm update; npm outdated
npm audit; npm audit fix
npx cowsay hi               # run a package binary without installing globally
pnpm add zod; yarn add zod  # alternative package managers
```

- Semver: `MAJOR.MINOR.PATCH`. النطاقات: `^1.2.3` → `>=1.2.3 <2.0.0`، `~1.2.3` → `>=1.2.3 <1.3.0`، `1.2.x`، `*`، `>=1.2.3 <2`.
- ملفات القفل (`package-lock.json`، `pnpm-lock.yaml`، `yarn.lock`) تثبّت الشجرة كاملة — أضفها إلى المستودع.
- `npm ci` قابلة للتكرار وأسرع في CI؛ و`npm install` قد تعيد كتابة ملف القفل.
- `dependencies` تذهب إلى الإنتاج؛ و`devDependencies` للبناء والاختبار فقط؛ و`peerDependencies` يوفّرها المستهلك.
- المجمّعات (bundlers): Vite (خادم تطوير + بناء Rollup)، esbuild (تجميع/تصغير سريع)، Rollup (المكتبات)، webpack (قديم ومرن). `npm create vite@latest`، `vite build`، `vite preview`.
- إعداد ESLint المسطّح (`eslint.config.js`):

```js
export default [
  { files: ["**/*.js"], rules: { "no-unused-vars": "error", eqeqeq: "error" } },
];
```

```bash
npx prettier --check .
npx tsc --allowJs --checkJs --noEmit src/main.js   # type-check JS via JSDoc
```

- إعداد Prettier: `.prettierrc` (`{ "semi": true, "singleQuote": false, "printWidth": 100 }`).
- يستطيع TypeScript فحص JavaScript: أضف `// @ts-check` في أعلى الملف، أو `"checkJs": true` في `jsconfig.json`.
- مساحات العمل (workspaces): `"workspaces": ["packages/*"]` (npm/yarn) أو `pnpm-workspace.yaml` للمستودعات المتعددة.

## 30) الأمان

```js
el.textContent = userInput;                 // safe
el.innerHTML = userInput;                   // XSS if not sanitized
el.insertAdjacentHTML("beforeend", html);   // same risk
```

- **XSS**: لا تُدخل بيانات غير موثوقة في `innerHTML` أو `outerHTML` أو `document.write` أو قوالب تُعرض كـ HTML. استخدم `textContent` أو واجهات الخصائص أو منظّفًا (DOMPurify). وأضف ترويسة CSP (`default-src 'self'`) كدفاع في العمق.
- **تلويث الـ prototype**: الدمج المتكرر لـ JSON غير موثوق قد يضبط `__proto__`/`constructor.prototype`. ارفض هذه المفاتيح، أو استخدم `Object.create(null)` أو `Map` أو حرّاس `Object.hasOwn`.
- **`eval` / `new Function` / `setTimeout("code")`**: تنفّذ نصوصًا ككود — تجنّبها؛ فهي تكسر CSP وتفتح باب RCE.
- **CSRF**: الطلبات المغيّرة للحالة تحتاج كوكيز `SameSite=Lax/Strict` مع رمز CSRF أو فحص `Origin`.
- **CORS**: لا يمكن الجمع بين `Access-Control-Allow-Origin: *` والبيانات الاعتمادية؛ اعكس الأصول المسموح بها فقط.
- **مخاطر الاعتماديات**: `npm audit`، `npm outdated`، ملفات القفل، أقل عدد من الاعتماديات، ومراجعة سكربتات postinstall.
- **الأسرار**: لا ترفع `.env` أبدًا؛ حمّلها عبر متغيرات البيئة؛ أضف `.env` إلى `.gitignore`؛ وأدر المفاتيح المسرّبة.
- **التشفير**: `crypto.randomUUID()`، `crypto.getRandomValues()`، `createHash("sha256")` من `node:crypto`، و`scrypt`/`argon2` لكلمات المرور، و`timingSafeEqual` للمقارنات. لا تخترع تشفيرًا ولا تستخدم `Math.random()` للرموز.
- **الحقن**: استعلامات SQL بمعاملات، و`execFile` بمصفوفات معاملات، والهروب عند نقطة الإخراج.
- ترويسات الأمان: `Content-Security-Policy`، `Strict-Transport-Security`، `X-Content-Type-Options: nosniff`، `Referrer-Policy`.

## 31) الأنماط والأسلوب

- `const` افتراضيًا؛ و`let` عند إعادة الإسناد؛ ولا `var`.
- `===` دائمًا؛ و`x == null` فقط كفحص صريح للعدم.
- عودة مبكرة بدل `if` المتشعبة؛ ودوال صغيرة نقية.
- `camelCase` للمتغيرات والدوال، و`PascalCase` للأصناف والأنواع، و`UPPER_SNAKE` لثوابت الوحدة، و`#private` للداخليات.
- `map`/`filter`/`reduce` للتحويلات، و`for...of` للآثار الجانبية والخروج المبكر.
- فكّك البنية عند الحدود: `const { data, error } = await res.json()`.
- سمِّ القيم المنطقية `is/has/can/should`؛ وسمِّ الدوال غير المتزامنة بفعل (`loadUser`).
- تجنّب `delete` على الكائنات الساخنة (تسبب إضعاف التحسين)؛ استخدم `undefined` أو rest.
- أبقِ الوحدات صغيرة؛ وفضّل التصدير المسمّى للمكتبات.
- التعليقات تشرح *لماذا* لا *ماذا*؛ وJSDoc للواجهات العامة.
- نسّق بـ Prettier وافحص بـ ESLint؛ ولا جدال في الأسلوب داخل المراجعة.

## 32) الأخطاء الشائعة

| الخطأ | السبب | الحل |
|---|---|---|
| `0.1 + 0.2 !== 0.3` | الفاصلة العائمة الثنائية | قارن بـ `Math.abs(a - b) < Number.EPSILON`؛ واستخدم أعدادًا صحيحة للأموال |
| `[10, 9, 1].sort()` | الفرز الافتراضي معجمي | `sort((a, b) => a - b)` |
| `for (var i...)` مع callbacks | ربط `var` واحد مشترك | `let` لكل تكرار |
| `this` داخل callback | ضياع المستقبِل | دالة سهم أو `bind` |
| `ReferenceError` بسبب TDZ | قراءة `let`/`const` قبل التهيئة | صرّح قبل الاستخدام |
| `NaN !== NaN` | IEEE-754 | `Number.isNaN(x)` |
| المصفوفات المتناثرة | الفراغات تتصرف بتفاوت | `Array.from({ length: n }, ...)` |
| `JSON.stringify(bigint)` | لا دعم لـ BigInt | حوّل إلى نص أولًا |
| `JSON.parse(undefined)` | مدخل غير صالح | احمه بـ `try/catch` |
| `forEach(async ...)` | الـ callbacks لا تُنتظر | `for...of` أو `Promise.all` |
| `await` داخل `map` | يعيد مصفوفة promises | `Promise.all(arr.map(...))` |
| `typeof null === "object"` | خطأ تاريخي | `x === null` |
| `"5" + 1 === "51"` | دمج النصوص يتغلب | `Number(x) + 1` |
| تعديل كائن `const` | الربط مقابل القيمة | `Object.freeze` لثبات سطحي |
| `new Date("2024-01-01")` | يُحلَّل كـ UTC | مرّر الأجزاء أو نص ISO كاملًا |
| `getMonth()` بإزاحة شهر | الأشهر تبدأ من 0 | `getMonth() + 1` |
| `innerHTML` بمدخلات | XSS | `textContent` / منظّف |
| `setInterval` في المكونات | تسريب بعد الإزالة | `clearInterval`، `AbortController` |
| `Array(n).map(...)` | الفراغات تُتجاوز | `Array.from({ length: n }, fn)` |

## 33) الخط الزمني للإصدارات

| الإصدار | السنة | أبرز الميزات |
|---|---|---|
| ES5 | 2009 | الوضع الصارم، JSON، دوال `Array`، getters/setters |
| ES2015 (ES6) | 2015 | `let`/`const`، الأسهم، الأصناف، الوحدات، promises، `Map`/`Set`، `Symbol`، المولدات، القوالب الحرفية |
| ES2016 | 2016 | `includes`، `**` |
| ES2017 | 2017 | `async`/`await`، `Object.entries/values`، `padStart` |
| ES2018 | 2018 | rest/spread للكائنات، التكرار غير المتزامن، `Promise.finally` |
| ES2019 | 2019 | `flat`/`flatMap`، `Object.fromEntries`، catch اختياري |
| ES2020 | 2020 | التسلسل الاختياري، `??`، `BigInt`، `Promise.allSettled`، `globalThis`، `matchAll`، `import()` الديناميكي |
| ES2021 | 2021 | `replaceAll`، `Promise.any`، الإسناد المنطقي، `WeakRef` |
| ES2022 | 2022 | `await` في المستوى الأعلى، حقول الأصناف/الخاصة/الكتل الساكنة، `.at()`، `Object.hasOwn`، `Error.cause` |
| ES2023 | 2023 | `findLast`، `toSorted`/`toReversed`/`toSpliced`/`with`، hashbang |
| ES2024 | 2024 | `Object.groupBy`، `Promise.withResolvers`، `isWellFormed`، علم RegExp `v` |
| ES2025 | 2025 | مساعدات التكرار، دوال `Set`، `Promise.try`، سمات الاستيراد، `RegExp.escape`، `Float16Array` |

## 34) ملحق الأوامر

```bash
# runtime
node app.js
node --watch app.js
node --inspect-brk app.js
node --env-file=.env app.js
node -e "console.log(process.version)"
node --test
# packages
npm init -y
npm install
npm ci
npm install -D vitest
npm run build
npm outdated
npm audit fix
npx prettier --write .
pnpm add zod
yarn add zod
# quality
npx eslint .
npx prettier --check .
npx tsc --allowJs --checkJs --noEmit
npx vitest run --coverage
# build
npx vite
npx vite build
npx esbuild src/main.js --bundle --minify --outfile=dist/app.js
# debug / profile
node --cpu-prof app.js
node --heap-prof app.js
node --enable-source-maps app.js
```

## 35) المصادر الرسمية

- مواصفة لغة ECMAScript: <https://tc39.es/ecma262/>
- مقترحات TC39 (مرحلة الاعتماد): <https://github.com/tc39/proposals>
- مرجع JavaScript من MDN: <https://developer.mozilla.org/docs/Web/JavaScript>
- واجهات الويب من MDN: <https://developer.mozilla.org/docs/Web/API>
- توثيق Node.js: <https://nodejs.org/docs/latest/api/>
- مشغّل اختبارات Node.js: <https://nodejs.org/api/test.html>
- توثيق npm: <https://docs.npmjs.com/>
- Vite: <https://vite.dev/guide/>
- esbuild: <https://esbuild.github.io/>
- ESLint: <https://eslint.org/docs/latest/>
- Prettier: <https://prettier.io/docs/>
- مرجع JSDoc في TypeScript: <https://www.typescriptlang.org/docs/handbook/jsdoc-supported-types.html>
