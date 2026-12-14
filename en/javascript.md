# JavaScript — Cheat Sheet

> ES2023+ on Node.js 20+ or a modern browser: language, browser APIs, Node.js, tooling.

## 1) Overview

| Aspect | JavaScript |
|---|---|
| Paradigm | multi-paradigm: imperative, prototype-based OOP, functional |
| Typing | dynamic, weak, duck-typed; optional static types via TypeScript/JSDoc |
| Execution | JIT-compiled (V8, SpiderMonkey, JavaScriptCore); one call stack + event loop |
| Memory | automatic garbage collection (generational mark-and-sweep) |
| Runtime | browser, Node.js, Deno, Bun, embedded (QuickJS, Hermes) |
| Standard | ECMAScript, TC39, yearly editions ES2015 … ES2025 |
| Packages | npm registry (also JSR); `package.json` |
| Files | `.js`, `.mjs` (ESM), `.cjs` (CommonJS), `.ts` (TypeScript) |

- **Single-threaded**: concurrency comes from the event loop, promises, and worker threads — not from shared-memory threads in ordinary code.
- **Prototype-based**: objects inherit from other objects; `class` is syntax sugar over prototypes.
- **Primitives are immutable values**, not objects; their methods come from wrapper prototypes (`String.prototype`, `Number.prototype`).
- **Two module systems** coexist: ESM (`import`/`export`) and CommonJS (`require`) — see §19.
- Typical uses: web front ends, HTTP servers and CLIs, desktop (Electron), mobile (React Native), edge/serverless, build tooling.

## 2) Install & Toolchain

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

> Typical layout: `src/main.js`, `test/*.test.js`, `package.json`, `eslint.config.js`. Pin the runtime with `.nvmrc` and `"engines"`, and always commit the lockfile.

## 3) Program Structure, Comments, Strict Mode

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

- Entry point: the file passed to `node` (or `<script type="module">`). ESM has no wrapper; CJS wraps each file in `(function (exports, require, module, __filename, __dirname) { ... })`.
- Strict mode: undeclared assignment throws, plain-call `this` is `undefined`, `arguments` is not linked to parameters, `delete` of variables throws, duplicate parameters are errors, `with` and octal literals are banned.
- Identifiers: letters, digits, `$`, `_`; cannot start with a digit; case-sensitive; Unicode allowed. `camelCase` for variables/functions, `PascalCase` for classes.
- Reserved: `break case catch class const continue debugger default delete do else export extends finally for function if import in instanceof new return super switch this throw try typeof var void while with yield let static await async enum implements interface package private protected public`.
- `await` is reserved in modules and async functions; `yield` in generators; `arguments`/`eval` cannot be assigned in strict mode.

## 4) Types, Coercion, Equality

| Type | `typeof` | Notes |
|---|---|---|
| `undefined` | `"undefined"` | declared but never assigned |
| `null` | `"object"` | intentional absence; historical bug |
| `boolean` | `"boolean"` | `true` / `false` |
| `number` | `"number"` | IEEE-754 double, 64-bit |
| `bigint` | `"bigint"` | arbitrary-precision integer |
| `string` | `"string"` | UTF-16, immutable |
| `symbol` | `"symbol"` | unique property key |
| object | `"object"` / `"function"` | arrays, functions, dates, maps, instances |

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

- `instanceof` walks the prototype chain and fails across realms (iframes, `vm` contexts); prefer `Array.isArray`, `typeof`, or private-brand checks (`#f in obj`).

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

Falsy values (8): `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`. Everything else is truthy — including `[]`, `{}`, `"0"`, `"false"`, `new Boolean(false)`.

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

- Use `===` / `!==`; the one useful `==` is `x == null`, which matches both `null` and `undefined`.
- `Object.is` differs from `===` only for `NaN` and `±0`. Primitives copy by value; objects copy by reference.

## 5) Variables, Scope, Hoisting

| | `var` | `let` | `const` |
|---|---|---|---|
| Scope | function | block | block |
| Hoisted | yes, initialized to `undefined` | yes, but in TDZ | yes, but in TDZ |
| Reassign | yes | yes | no |
| Redeclare in same scope | yes | no | no |
| Becomes a `globalThis` property | yes (in scripts) | no | no |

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

- **TDZ** (temporal dead zone): `let`/`const` exist from the start of the block but cannot be read before the declaration runs.
- `const` prevents rebinding, not mutation: `const o = {}; o.x = 1;` works; `Object.freeze(o)` gives shallow immutability.
- Default to `const`, use `let` only when reassigning, never `var`. Module top-level declarations are module-scoped, not global; `globalThis` is the portable global object (ES2020).
- Function declarations hoist fully; function expressions and arrows do not. Each call creates a new scope; closures keep it alive (§15).

## 6) Operators & Precedence

| Level | Operators |
|---|---|
| 1 | `()` grouping |
| 2 | `.` `[]` `?.` `new Ctor(args)` tagged template |
| 3 | `new Ctor` (no args) |
| 4 | `++` `--` (postfix) |
| 5 | `!` `~` `+` `-` `typeof` `void` `delete` `await` (prefix) |
| 6 | `**` (right-associative) |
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
| 18 | `? :` (ternary) |
| 19 | `=` `+=` `-=` `*=` `/=` `%=` `&&=` `\|\|=` `??=` (right-associative) |
| 20 | `,` comma |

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

- Bitwise operators coerce to signed 32-bit integers; `x >>> 0` converts to unsigned 32-bit.
- `&&` / `||` return an operand, not a boolean: `input || "anon"` breaks for `"0"`; prefer `??`, which falls through only for `null`/`undefined`.
- Mixing `??` with `&&`/`||` without parentheses is a `SyntaxError`. Logical assignment (ES2021): `a ||= b`, `a &&= b`, `a ??= b`.
- Optional chaining: `obj?.a?.b`, `fn?.()`, `arr?.[0]` — short-circuits the chain and returns `undefined`.
- `in` checks the whole chain; `Object.hasOwn(obj, k)` checks own properties. Strings compare by UTF-16 code units — use `localeCompare`/`Intl.Collator` for humans.
- `void 0` is a safe `undefined`; `delete obj.k` removes an own configurable property.

## 7) Numbers, Math, BigInt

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

- All `number` values are doubles: exact integers only up to 2^53 − 1. Use `bigint` for large ids and integer minor units (cents) for money.
- `Math.random()` is not secure — never use it for tokens, passwords, or ids.
- Numeric separators `1_000_000` and literals `0b1010`, `0o755`, `0xff` are supported.

## 8) Dates, Time, Intl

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

- `getMonth()` is 0–11; `getDay()` is 0–6 starting Sunday — the #1 date bug.
- `Date` objects are mutable: `d.setDate(1)` mutates in place; clone with `new Date(d)`.
- Date math is in milliseconds: `new Date(d.getTime() + 86_400_000)`. DST days are not always 24 h — use calendar APIs for "add one day".
- Parsing is reliable only for ISO 8601 strings with an explicit timezone. `new Date("2024-01-01")` is UTC; `new Date("2024-01-01T00:00")` is local.
- Range: ±8.64e15 ms (about ±100,000,000 days) from the epoch.

```js
new Intl.DateTimeFormat("en-GB", { dateStyle: "medium", timeStyle: "short" }).format(d);
new Intl.DateTimeFormat("ar-EG", { dateStyle: "full" }).format(d);
new Intl.NumberFormat("en-US", { style: "currency", currency: "USD" }).format(1234.5);
new Intl.NumberFormat("de-DE", { maximumFractionDigits: 1 }).format(1234.5); // "1234,5"
new Intl.RelativeTimeFormat("en", { numeric: "auto" }).format(-1, "day");   // "yesterday"
new Intl.ListFormat("en", { type: "conjunction" }).format(["a", "b", "c"]); // "a, b, and c"
```

- Constructing `Intl` formatters is expensive: create once, reuse (cache per locale).
- `Temporal` is a Stage 3 proposal (not yet universal): `Temporal.PlainDate`, `Temporal.ZonedDateTime`, `Temporal.Now.instant()`. Until it ships everywhere, use `date-fns`, `dayjs`, or `luxon`.

## 9) Strings & Text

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

### Template literals and tagged templates

```js
const html = `<ul>${items.map((i) => `<li>${i}</li>`).join("")}</ul>`;
function tag(strings, ...values) {
  return strings.reduce((out, str, i) => `${out}${str}${values[i] ?? ""}`, "");
}
tag`a${1}b`;                       // "a1b"
String.raw`C:\new\table`;          // "C:\\new\\table" (no escape processing)
```

### Unicode

```js
"😀".length;              // 2 — a surrogate pair
[...'😀'].length;         // 1 — code points
"😀".codePointAt(0);      // 128512
String.fromCodePoint(0x1f600);  // "😀"
"\u{1F600}";              // same character
"é".normalize("NFC") === "e\u0301".normalize("NFC");  // true
```

- `.length` counts UTF-16 code units; iterate with `for...of` or spread to get code points.
- Grapheme clusters (emoji with modifiers, flags, family emoji) need `Intl.Segmenter`.
- Normalize before comparing or storing user text (`NFC` is the usual choice). Sort with `new Intl.Collator(locale).compare(a, b)`, not `<`.
- Regex basics: `.` any char but newline; `\d \w \s`; `^ $`; `* + ? {n,m}`; `[] [^]`; groups `()`; `(?:)` non-capturing; `(?<name>)` named; lookarounds `(?=) (?!)(?<=) (?<!)`; flags `g i m s u y d v`.

## 10) Arrays & Array Methods

```js
const a = [3, 1, 4];
a.length; a[0]; a.at(-1);
a[5] = 9;                 // sparse array, length 6
a.length = 2;             // truncates
Array.from({ length: 3 }, (_, i) => i);  // [0, 1, 2]
Array.of(7);              // [7]
[...a];                   // shallow copy
```

| Method | Mutates | Returns | Use |
|---|---|---|---|
| `push(...x)` | yes | new length | append |
| `pop()` | yes | removed item | remove last |
| `unshift(...x)` | yes | new length | prepend |
| `shift()` | yes | removed item | remove first |
| `splice(i, n, ...x)` | yes | removed items | insert/remove anywhere |
| `sort(fn)` | yes | same array | in-place sort |
| `reverse()` | yes | same array | in-place reverse |
| `fill(v, s, e)` | yes | same array | fill a range |
| `copyWithin(t, s, e)` | yes | same array | copy a block |
| `slice(s, e)` | no | new array | subarray copy |
| `concat(...x)` | no | new array | join arrays |
| `map(fn)` | no | new array | transform |
| `filter(fn)` | no | new array | select |
| `reduce(fn, init)` | no | any | fold left |
| `reduceRight(fn, init)` | no | any | fold right |
| `find(fn)` / `findIndex(fn)` | no | item / index | first match |
| `findLast(fn)` / `findLastIndex(fn)` | no | item / index | last match (ES2023) |
| `some(fn)` / `every(fn)` | no | boolean | any / all |
| `flat(depth)` / `flatMap(fn)` | no | new array | flatten |
| `includes(v)` / `indexOf(v)` | no | boolean / index | search |
| `join(sep)` | no | string | to string |
| `at(i)` | no | item | negative indexing |
| `toSorted` / `toReversed` / `toSpliced` / `with` | no | new array | copy-on-write (ES2023) |
| `entries()` / `keys()` / `values()` | no | iterator | iteration |
| `Array.from(it, fn)` / `Array.of(...x)` | no | new array | construct |
| `Array.isArray(x)` | no | boolean | type check |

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

- `sort()` compares stringified elements by UTF-16 code units; `undefined` and holes go last. Stable since ES2019.
- `reduce` on an empty array without an initial value throws `TypeError`.
- `forEach` cannot break; use `for...of` or `some` for early exit. `map`/`forEach`/`filter` skip holes in sparse arrays.
- `splice` mutates and returns the removed elements; `slice` never mutates.
- `includes` uses SameValueZero (`NaN` matches); `indexOf` uses `===` (`NaN` never matches).
- Copying: `[...a]` and `a.slice()` are shallow; `structuredClone(a)` is deep (§12).

## 11) Typed Arrays & Binary Data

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

| Type | Bytes | Range |
|---|---|---|
| `Int8Array` / `Uint8Array` | 1 | −128..127 / 0..255 |
| `Uint8ClampedArray` | 1 | 0..255, clamps instead of wrapping (canvas) |
| `Int16Array` / `Uint16Array` | 2 | ±32k / 0..65k |
| `Int32Array` / `Uint32Array` | 4 | ±2.1e9 / 0..4.2e9 |
| `Float32Array` / `Float64Array` | 4 / 8 | IEEE-754 |
| `BigInt64Array` / `BigUint64Array` | 8 | 64-bit integers |

- Typed arrays are fixed-length, numeric, and share an `ArrayBuffer`; `subarray` is a view, `slice` copies.
- In Node, `Buffer` is a `Uint8Array` subclass with extra methods (`toString("hex")`, `Buffer.from`).
- `ArrayBuffer.prototype.transfer` and `.resize` are ES2024; `SharedArrayBuffer` is for worker sharing.

## 12) Objects & JSON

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

- `structuredClone` handles plain objects, arrays, `Map`, `Set`, `Date`, `RegExp`, `ArrayBuffer`, typed arrays, `Error`.
- It throws on functions and DOM nodes; symbols are dropped; class instances lose their prototype; getters are evaluated.

```js
JSON.stringify({ a: 1, b: undefined, c: () => {}, d: 1n });
// '{"a":1}' — undefined/function/symbol omitted; BigInt throws TypeError
JSON.stringify([undefined, () => {}]);          // '[null,null]'
JSON.stringify(obj, ["a", "b"], 2);             // key allowlist + 2-space indent
JSON.stringify(obj, (k, v) => (k === "secret" ? undefined : v));
JSON.parse(text, (k, v) => (k === "date" ? new Date(v) : v));
```

- JSON has no comments, trailing commas, `undefined`, `NaN`/`Infinity` (become `null`), or circular references.
- `Date` serializes through `toJSON()` to an ISO string; revive it yourself. `toJSON()` customizes any object's output.
- ES2025 adds `JSON.rawJSON()` and a `context.source` argument to the `JSON.parse` reviver.

## 13) Map, Set, WeakMap, WeakSet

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

| Structure | Keys | Order | Iterable | Use |
|---|---|---|---|---|
| `Object` | string/symbol | insertion (mostly) | no | records, JSON |
| `Map` | any value | insertion | yes | lookups, counters, non-string keys |
| `Set` | values | insertion | yes | uniqueness, membership |
| `WeakMap` | objects only | no | no | private data, DOM metadata, caches |
| `WeakSet` | objects only | no | no | "seen" markers without leaks |

- `Map` compares keys with SameValueZero (`NaN` works; `0` and `-0` are the same).
- `Map`/`Set` are not JSON-serializable — convert with `Object.fromEntries` / `[...set]`.
- Weak collections do not prevent GC and expose no `size` or iteration; that is the point.

## 14) Iteration, Iterables, Generators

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

- Iterables: `Array`, `String`, `Map`, `Set`, `TypedArray`, `arguments`, `NodeList`, generators, anything with `[Symbol.iterator]`.
- `for...in` walks property names (including inherited enumerable ones) — use it for objects only, with `Object.hasOwn` if needed.
- Generators are lazy state machines; `.return(v)` finishes early, `.throw(e)` raises inside the generator.
- Async iterators implement `[Symbol.asyncIterator]`; consume with `for await...of`.

## 15) Functions & Closures

```js
function add(a, b = 0) { return a + b; }        // declaration: fully hoisted
const mul = function (a, b) { return a * b; };  // expression: not hoisted
const sub = (a, b) => a - b;                    // arrow: expression body
const log = (...args) => { console.log(...args); };
function collect(first, ...rest) { return [first, rest]; }   // rest, last only
Math.max(...[1, 2, 3]);                                      // spread into a call
const opts = ({ x = 1, y = 2 } = {}) => x + y;               // destructured defaults
```

- Arrow functions have no own `this`, `arguments`, `super`, or `new.target`, and cannot be constructors.
- Default parameters are evaluated at call time, left to right, and may reference earlier parameters.
- `arguments` exists only in `function` bodies and is array-like; prefer rest parameters.
- Function declarations hoist with their body; expressions and arrows hoist only the binding (`const` → TDZ).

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

- Higher-order functions take or return functions: `map`, `filter`, `compose`, middleware. An IIFE `(() => { ... })()` creates a private scope; currying turns `f(a, b)` into `f(a)(b)`.
- Keep functions pure where possible; side effects belong at the edges.
- `fn.name`, `fn.length` (params before the first default/rest), and `fn.toString()` are introspectable.

## 16) `this`, call/apply/bind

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

Binding rules, highest first:

1. `new Fn()` → `this` is the new object.
2. `fn.call(x)` / `fn.apply(x)` / `fn.bind(x)` → explicit `this`.
3. `obj.fn()` → `this` is `obj` (the receiver before the dot).
4. Plain `fn()` → `undefined` in strict mode/modules, `globalThis` in sloppy mode.
5. Arrow functions → lexical `this` from the enclosing scope; `bind` has no effect.
6. Class methods are strict and not auto-bound; pass `() => this.method()` or bind in the constructor.

- `bind` also fixes leading arguments (partial application): `const inc = add.bind(null, 1)`.
- Do not rely on `this` in callbacks passed to `map`/`setTimeout` unless you bound them.

## 17) Prototypes & Classes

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

- `new Fn()` creates an object whose prototype is `Fn.prototype`, runs `Fn` with that object as `this`, and returns it unless `Fn` returns an object.
- Lookup walks the chain to `Object.prototype` (or `null`). `instanceof` checks whether `Ctor.prototype` appears in the chain; `Symbol.hasInstance` can override it.
- Assigning to an inherited property creates an own property; it does not modify the prototype.
- `class` is syntax over this model: methods live on `prototype`, fields live on instances.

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

- Private `#fields` are truly inaccessible outside the class body; check with `#name in obj` (ES2022).
- Private fields are not enumerable and are invisible to `Object.keys`, `JSON.stringify`, and proxies.
- `static` members belong to the class; `static #private` is supported.
- `extends` accepts any expression; `super()` calls the parent constructor, `super.m()` the parent method.
- Classes are not hoisted (TDZ), always strict, and cannot be called without `new`.
- Composition is usually better than deep inheritance; mixins via `class extends mixin(Base)`.

## 18) Symbols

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

- Well-known symbols customize the language: `Symbol.iterator`, `Symbol.asyncIterator`, `Symbol.toPrimitive`, `Symbol.toStringTag`, `Symbol.hasInstance`, `Symbol.species`.
- Symbols are hidden from `for...in`, `Object.keys`, and JSON — good for metadata, not for serialized data.
- `Symbol("x").description` returns `"x"`.

## 19) Modules (ESM and CommonJS)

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
| Syntax | `import` / `export` | `require` / `module.exports` |
| Loading | async, static, hoisted | sync, runtime |
| Bindings | live, read-only views | copied values |
| Top-level `this` | `undefined` | `module.exports` |
| Top-level `await` | yes | no |
| File | `.mjs`, or `.js` with `"type": "module"` | `.cjs`, or `.js` without `type` |
| `__dirname` | `import.meta.dirname` (Node 20.11+) | available |

- ESM is always strict, deferred, and deduplicated by resolved URL.
- `package.json` `"exports"` controls what consumers may import; `"type": "module"` flips the default for `.js`.
- Dynamic `import()` works in both systems and in browsers. Node 22+ can `require()` synchronous ESM graphs.

## 20) Control Flow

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

- `switch` uses `===`; without `break` execution falls through.
- Labels work with `break`/`continue` on loops; prefer a helper function over deep nesting.
- `forEach` cannot `break`; use `for...of`, `some`, or `every`.
- Guard clauses (`if (!ok) return;`) keep nesting shallow.

## 21) Errors & Exception Handling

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

| Type | Typical cause |
|---|---|
| `Error` | base class |
| `TypeError` | wrong type, calling `undefined`, assigning to read-only |
| `ReferenceError` | unknown identifier, TDZ access |
| `RangeError` | invalid length, `toFixed(200)`, stack overflow |
| `SyntaxError` | parse error, invalid JSON in `JSON.parse` |
| `URIError` | malformed `decodeURIComponent` input |
| `AggregateError` | several errors, e.g. `Promise.any` rejection |
| `EvalError` | legacy, unused |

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

- Always throw `Error` objects, not strings; they carry `stack` and `name`. Custom errors must set `name` and call `super` so `instanceof` works.
- `finally` runs on `return` too; a `return` inside `finally` swallows exceptions — don't.
- Errors inside `async` functions become rejected promises; `await` inside `try` catches them.
- Unhandled rejections: `window.addEventListener("unhandledrejection", ...)` in browsers, `process.on("unhandledRejection", ...)` in Node.
- `Error.captureStackTrace` is V8-only (Node, Chrome) — avoid in portable code.

## 22) Event Loop, Promises, async/await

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

- A promise is pending, fulfilled, or rejected; it settles once. `.then` returns a new promise; returning a promise flattens it.
- `async` functions always return a promise; `await` pauses only that function, not the thread.
- `await` in a loop is sequential; use `Promise.all` for independent work.
- `forEach(async ...)` does not await — use `for...of` or `Promise.all(items.map(...))`.
- `setTimeout` returns a `Timeout` object in Node (`unref()` lets the process exit) and a number in browsers.
- `queueMicrotask(fn)` schedules a microtask; `setImmediate(fn)` is Node-only (check phase).

## 23) Browser: DOM, Events, Forms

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

- Capturing phase: window → target; then bubbling: target → window. `{ capture: true }` listens on the way down.
- `e.target` is the origin element; `e.currentTarget` is where the listener is attached.
- `stopPropagation()` stops the trip; `stopImmediatePropagation()` also skips other listeners on the same element.
- `preventDefault()` cancels the browser default (navigation, submit, checkbox toggle).
- `{ signal }` lets an `AbortController` remove the listener. Custom events: `el.dispatchEvent(new CustomEvent("app:ready", { detail, bubbles: true }))`.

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

- Use `textContent` for user data; `innerHTML` parses HTML and enables XSS (§30).
- Batch DOM reads and writes to avoid layout thrashing; prefer `DocumentFragment` and `replaceChildren`.
- `template` elements: `const node = tpl.content.cloneNode(true)`. Shadow DOM: `el.attachShadow({ mode: "open" })`.

## 24) Browser: Storage, Network, URLs, Workers

```js
localStorage.setItem("token", "abc");    // strings only, ~5 MB, synchronous
localStorage.getItem("token");
localStorage.removeItem("token");
localStorage.clear();
sessionStorage.setItem("tab", "1");      // cleared when the tab closes
const user = JSON.parse(localStorage.getItem("user") ?? "null");
localStorage.setItem("user", JSON.stringify(user));
```

- The `storage` event fires in *other* tabs of the same origin. Avoid secrets in `localStorage` when XSS is possible; prefer `HttpOnly` cookies.
- IndexedDB stores large structured data asynchronously:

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

- `fetch` rejects only on network errors; 4xx/5xx resolve — check `res.ok`.
- Cross-origin cookies need `credentials: "include"` plus CORS `Access-Control-Allow-Credentials`.
- `res.body` is a `ReadableStream`; `for await (const chunk of res.body)` works in modern engines.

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

- Workers have no DOM; communicate with `postMessage` (structured clone) and transfer `ArrayBuffer`s to avoid copies.
- Canvas: `const ctx = canvas.getContext("2d"); ctx.fillRect(0, 0, 10, 10);` and `requestAnimationFrame(loop)`.

## 25) Node.js: Runtime & Core Modules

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

- Use the `node:` prefix for built-ins (`node:fs`), never a bare relative name.
- `fs/promises` is async; `fs` sync calls (`readFileSync`) block the event loop.
- CLI args without dependencies:

```js
import { parseArgs } from "node:util";
const { values, positionals } = parseArgs({
  args: process.argv.slice(2),
  options: { out: { type: "string", short: "o" }, watch: { type: "boolean" } },
  allowPositionals: true,
});
```

- Environment files: `node --env-file=.env app.js` (Node 20.6+); `process.env` values are always strings.
- Exit codes: `0` success, `1` generic failure, `2` misuse, `130` SIGINT, `143` SIGTERM. Set `process.exitCode` and let the loop drain.

## 26) Node.js: Streams, Events, Workers, Child Processes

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

- Streams are `Readable`, `Writable`, `Duplex`, `Transform`; they emit `data`, `end`, `error`, and support backpressure.
- Prefer `pipeline()` over `.pipe()` — it propagates errors and destroys streams.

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

- `exec` runs a shell (injection risk with user input); `execFile`/`spawn` do not.
- `fork("./worker.js")` starts another Node process with an IPC channel.
- `worker_threads` share memory only via `SharedArrayBuffer`; messages are structured-cloned.

## 27) Debugging, Profiling, Performance

```bash
node --inspect app.js              # attach DevTools / chrome://inspect
node --inspect-brk app.js          # break on first line
node --cpu-prof app.js             # writes a CPU profile to disk
node --heap-prof app.js            # heap allocation profile
node --enable-source-maps app.js   # map stack traces through bundlers
node --trace-warnings app.js
```

- `debugger;` pauses when a debugger is attached; `console.table`, `console.dir`, `console.trace`, `console.time/timeEnd` help locally.
- DevTools: Sources (breakpoints), Performance (flame chart, long tasks), Memory (heap snapshots), Network (waterfall, payload sizes).
- `performance.now()` gives high-resolution milliseconds.

Performance rules:

- **Do not block the event loop**: avoid sync I/O, huge synchronous loops, and giant `JSON.parse` in request handlers. Offload to `worker_threads` or a child process.
- **Debounce/throttle** high-frequency events (input, scroll, resize) — §15.
- **Cache `Intl` formatters** and compiled regexes; construction is expensive.
- **Batch DOM work**: read layout once, write once; interleaved reads/writes cause layout thrashing.
- **Prefer `Map`/`Set`** for frequent lookups; `arr.includes` inside a loop is O(n²).
- **Memory leaks**: forgotten `setInterval`, listeners never removed, closures holding large objects, unbounded caches, detached DOM nodes. Use `AbortController` signals and `WeakMap`/`WeakSet` for object-keyed caches.
- V8 uses a generational GC; you cannot free manually, but you can drop references. `global.gc()` only with `--expose-gc`.
- Measure before optimizing; use `--cpu-prof` or DevTools, not intuition.

## 28) Testing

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

| Runner | Test API | Mock | Coverage |
|---|---|---|---|
| `node:test` | `test`, `describe`, `it` | `mock.fn`, `mock.method` | `--experimental-test-coverage` |
| Vitest | `test`, `describe`, `expect` | `vi.fn()`, `vi.spyOn` | `vitest run --coverage` |
| Jest | `test`, `describe`, `expect` | `jest.fn()`, `jest.spyOn` | `jest --coverage` |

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

- Test behavior, not implementation; keep one assertion concept per test.
- Table-driven tests: `test.each` in Vitest/Jest, a loop with `test` in `node:test`.
- Mock at the boundary (network, clock, randomness), not the unit under test.
- Coverage is a signal, not a goal; branch coverage matters more than line coverage.

## 29) Tooling, Packages, Build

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

- Semver: `MAJOR.MINOR.PATCH`. Ranges: `^1.2.3` → `>=1.2.3 <2.0.0`, `~1.2.3` → `>=1.2.3 <1.3.0`, `1.2.x`, `*`, `>=1.2.3 <2`.
- Lockfiles (`package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`) pin the full tree — commit them.
- `npm ci` is reproducible and faster in CI; `npm install` may rewrite the lockfile.
- `dependencies` ship to production; `devDependencies` are build/test only; `peerDependencies` are provided by the consumer.
- Bundlers: Vite (dev server + Rollup build), esbuild (fast bundling/minify), Rollup (libraries), webpack (legacy, flexible). `npm create vite@latest`, `vite build`, `vite preview`.
- ESLint flat config (`eslint.config.js`):

```js
export default [
  { files: ["**/*.js"], rules: { "no-unused-vars": "error", eqeqeq: "error" } },
];
```

```bash
npx prettier --check .
npx tsc --allowJs --checkJs --noEmit src/main.js   # type-check JS via JSDoc
```

- Prettier config: `.prettierrc` (`{ "semi": true, "singleQuote": false, "printWidth": 100 }`).
- TypeScript can check JavaScript: add `// @ts-check` at the top of a file, or `"checkJs": true` in `jsconfig.json`.
- Workspaces: `"workspaces": ["packages/*"]` (npm/yarn) or `pnpm-workspace.yaml` for monorepos.

## 30) Security

```js
el.textContent = userInput;                 // safe
el.innerHTML = userInput;                   // XSS if not sanitized
el.insertAdjacentHTML("beforeend", html);   // same risk
```

- **XSS**: never interpolate untrusted data into `innerHTML`, `outerHTML`, `document.write`, or template strings rendered as HTML. Use `textContent`, attribute APIs, or a sanitizer (DOMPurify). Add a CSP header (`default-src 'self'`) as defense in depth.
- **Prototype pollution**: recursive merges of untrusted JSON can set `__proto__`/`constructor.prototype`. Reject those keys, use `Object.create(null)`, `Map`, or `Object.hasOwn` guards.
- **`eval` / `new Function` / `setTimeout("code")`**: execute strings as code — avoid; they break CSP and enable RCE.
- **CSRF**: state-changing requests need `SameSite=Lax/Strict` cookies plus a CSRF token or `Origin` check.
- **CORS**: `Access-Control-Allow-Origin: *` cannot be combined with credentials; reflect only allowlisted origins.
- **Dependency risk**: `npm audit`, `npm outdated`, lockfiles, minimal dependencies, review postinstall scripts.
- **Secrets**: never commit `.env`; load via environment variables; add `.env` to `.gitignore`; rotate leaked keys.
- **Crypto**: `crypto.randomUUID()`, `crypto.getRandomValues()`, `node:crypto` `createHash("sha256")`, `scrypt`/`argon2` for passwords, `timingSafeEqual` for comparisons. Never invent crypto or use `Math.random()` for tokens.
- **Injection**: parameterized SQL, `execFile` with argument arrays, and escaping at the sink.
- Security headers: `Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`.

## 31) Idioms & Style

- `const` by default; `let` when reassigned; no `var`.
- `===` always; `x == null` only as an explicit null check.
- Early returns over nested `if`; small pure functions.
- `camelCase` variables/functions, `PascalCase` classes/types, `UPPER_SNAKE` module constants, `#private` internals.
- `map`/`filter`/`reduce` for transformations, `for...of` for side effects and early exit.
- Destructure at the boundary: `const { data, error } = await res.json()`.
- Name booleans `is/has/can/should`; name async functions with a verb (`loadUser`).
- Avoid `delete` on hot objects (deoptimizes); use `undefined` or rest destructuring.
- Keep modules small; prefer named exports for libraries.
- Comments explain *why*, not *what*; JSDoc for public APIs.
- Format with Prettier, lint with ESLint; no style debates in review.

## 32) Common Pitfalls

| Pitfall | Why | Fix |
|---|---|---|
| `0.1 + 0.2 !== 0.3` | binary floating point | compare with `Math.abs(a - b) < Number.EPSILON`; integers for money |
| `[10, 9, 1].sort()` | default sort is lexicographic | `sort((a, b) => a - b)` |
| `for (var i...)` + callbacks | one shared `var` binding | `let` per iteration |
| `this` in a callback | receiver lost | arrow function or `bind` |
| TDZ `ReferenceError` | `let`/`const` read before init | declare before use |
| `NaN !== NaN` | IEEE-754 | `Number.isNaN(x)` |
| sparse arrays | holes behave inconsistently | `Array.from({ length: n }, ...)` |
| `JSON.stringify(bigint)` | no BigInt support | convert to string first |
| `JSON.parse(undefined)` | invalid input | guard with `try/catch` |
| `forEach(async ...)` | callbacks are not awaited | `for...of` or `Promise.all` |
| `await` inside `map` | returns an array of promises | `Promise.all(arr.map(...))` |
| `typeof null === "object"` | historical bug | `x === null` |
| `"5" + 1 === "51"` | string concatenation wins | `Number(x) + 1` |
| `const` object mutation | binding vs value | `Object.freeze` for shallow immutability |
| `new Date("2024-01-01")` | parsed as UTC | pass parts or a full ISO string |
| `getMonth()` off by one | 0-based months | `getMonth() + 1` |
| `innerHTML` with input | XSS | `textContent` / sanitizer |
| `setInterval` in components | leaks after unmount | `clearInterval`, `AbortController` |
| `Array(n).map(...)` | holes are skipped | `Array.from({ length: n }, fn)` |

## 33) Version Timeline

| Edition | Year | Highlights |
|---|---|---|
| ES5 | 2009 | strict mode, JSON, `Array` methods, getters/setters |
| ES2015 (ES6) | 2015 | `let`/`const`, arrows, classes, modules, promises, `Map`/`Set`, `Symbol`, generators, template literals |
| ES2016 | 2016 | `includes`, `**` |
| ES2017 | 2017 | `async`/`await`, `Object.entries/values`, `padStart` |
| ES2018 | 2018 | object rest/spread, async iteration, `Promise.finally` |
| ES2019 | 2019 | `flat`/`flatMap`, `Object.fromEntries`, optional catch binding |
| ES2020 | 2020 | optional chaining, `??`, `BigInt`, `Promise.allSettled`, `globalThis`, `matchAll`, dynamic `import()` |
| ES2021 | 2021 | `replaceAll`, `Promise.any`, logical assignment, `WeakRef` |
| ES2022 | 2022 | top-level `await`, class fields/private/static blocks, `.at()`, `Object.hasOwn`, `Error.cause` |
| ES2023 | 2023 | `findLast`, `toSorted`/`toReversed`/`toSpliced`/`with`, hashbang |
| ES2024 | 2024 | `Object.groupBy`, `Promise.withResolvers`, `isWellFormed`, RegExp `v` flag |
| ES2025 | 2025 | iterator helpers, `Set` methods, `Promise.try`, import attributes, `RegExp.escape`, `Float16Array` |

## 34) Command Appendix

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

## 35) Official Resources

- ECMAScript language specification: <https://tc39.es/ecma262/>
- TC39 proposals (stage status): <https://github.com/tc39/proposals>
- MDN JavaScript reference: <https://developer.mozilla.org/docs/Web/JavaScript>
- MDN Web APIs: <https://developer.mozilla.org/docs/Web/API>
- Node.js documentation: <https://nodejs.org/docs/latest/api/>
- Node.js test runner: <https://nodejs.org/api/test.html>
- npm documentation: <https://docs.npmjs.com/>
- Vite: <https://vite.dev/guide/>
- esbuild: <https://esbuild.github.io/>
- ESLint: <https://eslint.org/docs/latest/>
- Prettier: <https://prettier.io/docs/>
- TypeScript JSDoc reference: <https://www.typescriptlang.org/docs/handbook/jsdoc-supported-types.html>
