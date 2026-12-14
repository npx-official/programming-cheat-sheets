# TypeScript — Cheat Sheet

> TypeScript 5.x · جافاسكريبت بأنواع ثابتة · يُترجم إلى JS عادي يعمل في أي مكان يعمل فيه JS.

## 1) نظرة عامة

TypeScript ‏(TS) = جافاسكريبت + نظام أنواع يُفحص وقت الترجمة.
لا تكلفة وقت تشغيل، ولا معلومات أنواع وقت التشغيل: تُمحى الأنواع عند التصدير.

| الجانب | التفاصيل |
|---|---|
| النموذج | متعدد الأنماط: وظيفي، كائني التوجه، إجرائي (كل ما تدعمه JS) |
| التنميط | تدريجي، بنيوي، قائم على الاستنتاج؛ غير سليم بالتصميم (ثغرات هروب) |
| التنفيذ | يُترجم قبلياً إلى JS؛ Node والمتصفحات وDeno وBun تشغّل JS |
| امتدادات الملفات | `.ts` أنواع، `.tsx` + ‏JSX، `.d.ts` تصريحات فقط، `.mts`/`.cts` ‏ESM/CJS |
| الاستخدامات الشائعة | تطبيقات ويب، واجهات Node، مكتبات/SDK، أدوات سطر أوامر، قواعد كود كبيرة |

```ts
// inference: name is string, count is number, no annotation needed
const user = { name: "Ada", count: 3 };
function greet(name: string): string {
  return `hello ${name}`;
}
```

النموذج الذهني الأساسي:

- يُثبت المترجم خصائص القيم؛ لا يضيف فحوص وقت تشغيل أبداً.
- الأنواع بنيوية: الشكل هو المهم، لا الأسماء.
- `any` يخرج من الفحص؛ فضّل `unknown` ثم ضيّق.

## 2) الإعداد وسلسلة الأدوات

```bash
# init a project (Node 18+ recommended)
mkdir myapp && cd myapp
npm init -y                                # package.json
npm install -D typescript tsx @types/node  # compiler, runner, Node types
npx tsc --init                             # writes tsconfig.json
npx tsc --version                          # e.g. 5.5.x
```

شغّل ‏TS مباشرة (بلا إخراج) أو ترجم:

```bash
npx tsx src/index.ts          # fast runner, handles TS + ESM/CJS
npx ts-node src/index.ts      # older, slower; needs ts-node installed
npx tsc                       # emit per tsconfig (outDir)
npx tsc --noEmit              # type-check only, emit nothing
npx tsc --watch               # rebuild on change
npx tsx watch src/index.ts    # run + restart on change
```

المحركات: Node (عبر tsx/ts-node)، Deno (‏TS أصلي)، Bun (‏TS أصلي). للمكتبات،
اشحن JS مترجماً + ‏`.d.ts` (انظر §21).

### مراجع المشاريع (بنى متعددة المشاريع)

```json
// tsconfig.json (solution file: noEmit, only references)
{
  "files": [],
  "references": [{ "path": "./packages/core" }, { "path": "./packages/cli" }]
}
```

```bash
npx tsc -b                 # build referenced projects in dependency order
npx tsc -b --watch         # incremental + watch
```

لكل مشروع مرجعي ‏`tsconfig.json` خاص، وعادة `"composite": true`. المراجع
تمنح بنىً تزايدية سريعة ورسم تبعيات يستخدمه المحرر.

### المستودع الأحادي / مساحات عمل pnpm

```yaml
# pnpm-workspace.yaml
packages:
  - "packages/*"
  - "apps/*"
```

```bash
pnpm install                                  # link workspace packages
pnpm --filter @my/core exec tsc --noEmit      # one package only
pnpm -r run build                             # run in every package
```

تعتمد حزم مساحة العمل على بعضها بالاسم (`"@my/core": "workspace:*"`).
احتفظ بـ ‏`tsconfig.base.json` جذري بخيارات مشتركة ومدّده لكل حزمة (§3).
أدوات مثل Turborepo/Nx تنسّق ترتيب البناء والتخزين المؤقت فوق ذلك.

## 3) شرح ‏tsconfig.json بعمق

يقرأ `tsc` ملف `tsconfig.json` في المجلد الحالي (أو `-p path`). الخيارات
داخل `compilerOptions`؛ و`include`/`exclude`/`files` تحدد المدخلات.

إعداد تطبيق بسيط:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "lib": ["ES2022"],
    "moduleResolution": "bundler",
    "strict": true,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "outDir": "dist",
    "rootDir": "src",
    "sourceMap": true,
    "declaration": true,
    "declarationMap": true
  },
  "include": ["src"],
  "exclude": ["node_modules", "dist"]
}
```

### عائلة `strict` (فعّل الكل)

`strict: true` يفعّل كل أعلام الصرامة:

| العلم | التأثير |
|---|---|
| `noImplicitAny` | المعاملات/المتغيرات بلا نوع قابل للاستنتاج تخطئ بدل `any` |
| `strictNullChecks` | `null`/`undefined` نوعان مميزان، غير قابلين للإسناد لكل شيء |
| `strictFunctionTypes` | معاملات الدوال تُفحص بعكس التباين (صيغة الأسلوب مستثناة) |
| `strictBindCallApply` | ‏`.bind`/`.call`/`.apply` تُنمّط بصرامة |
| `strictPropertyInitialization` | خصائص الأصناف يجب تهيئتها أو وُسمت بـ `!` |
| `noImplicitThis` | سياق `this` للدوال يجب تصريحه |
| `alwaysStrict` | يُصدر `"use strict"` دائماً |

صرامة إضافية شائعة (اختيارية، تستحق التفعيل):

```json
{
  "noUncheckedIndexedAccess": true,
  "exactOptionalPropertyTypes": true,
  "noImplicitOverride": true,
  "noFallthroughCasesInSwitch": true,
  "noPropertyAccessFromIndexSignature": true,
  "useUnknownInCatchVariables": true
}
```

- `noUncheckedIndexedAccess`: ‏`arr[0]` يصبح `T | undefined`.
- `exactOptionalPropertyTypes`: ‏`{ a?: string }` ≠ `{ a: string | undefined }`.
- `useUnknownInCatchVariables`: متغيرات الالتقاط `unknown` لا `any` (§13).

### حل الوحدات

| `moduleResolution` | متى تُستخدم |
|---|---|
| `"bundler"` | Vite/esbuild/webpack/...؛ تسمح باستيراد بلا امتداد وخرائط `exports` |
| `"node16"` / `"nodenext"` | إخراج Node ESM/CJS حقيقي؛ قواعد الامتداد مطبقة |
| `"node"` (node10 الكلاسيكي) | قديم؛ تجنبه في المشاريع الجديدة |

```json
{ "compilerOptions": { "module": "NodeNext", "moduleResolution": "NodeNext" } }
```

مع `NodeNext` تحتاج الاستيرادات النسبية في ESM امتدادات (`"./foo.js"`)، و
`"type"` في `package.json` تحدد ESM مقابل CJS لكل ملف (`.mts`/`.cts` تتجاوز).

### المسارات (أسماء مستعارة baseUrl)

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": { "@/*": ["src/*"], "@lib/*": ["libs/*"] }
  }
}
```

```ts
import { config } from "@/config";   // resolved by TS + your bundler/dev server
```

> تنبيه: `paths` ميزة ‏TS/محرر. يتجاهلها Node وقت التشغيل؛ المجمعات
> (Vite/webpack) أو `tsconfig-paths`/tsx `--conditions` تعالجها.

### خيارات الإخراج والتصريح

| الخيار | المعنى |
|---|---|
| `target` | نسخة JS المراد إخراجها (`ES2020`…`ESNext`) |
| `module` | نظام الوحدات (`ESNext`، `CommonJS`، `NodeNext`، `preserve`) |
| `lib` | أي ملفات lib ‏`.d.ts` تُضمّن (DOM، ES2022، WebWorker…) |
| `outDir` / `rootDir` | مجلد الإخراج / جذر المصدر المشترك |
| `declaration` | يُصدر `.d.ts` بجانب كل `.js` (لازم للمكتبات) |
| `declarationMap` | ‏`.d.ts.map` ليقفز "الانتقال إلى التعريف" إلى المصدر |
| `sourceMap` | يُصدر ‏`.js.map` للتصحيح (§22) |
| `emitDeclarationOnly` | يُصدر `.d.ts` فقط (مع مجمّع لـ JS) |
| `isolatedModules` | يمنع ميزات تحتاج معلومات عبر ملفات (const enums، فضاءات أسماء بقيم) — لازم لـ esbuild/Babel/SWC |

إعداد مكتبة (نموذجي): `declaration: true`، `declarationMap: true`،
`sourceMap: true`، `outDir: "dist"`، `module: "NodeNext"` أو `ESNext`،
`strict: true`. إعداد تطبيق: غالباً `noEmit: true` (المجمّع يُصدر JS).

## 4) أساسيات الأنواع

### البدائيات والأنواع الخاصة

```ts
let n: number = 42;              // integer/float, IEEE-754 double
let big: bigint = 9007199254740993n;
let s: string = "hello";
let b: boolean = true;
let sym: symbol = Symbol("id");
let u: undefined = undefined;
let nul: null = null;
let anything: object = {};       // any non-primitive
```

| النوع | المعنى | قابل للإسناد |
|---|---|---|
| `any` | مهرب: كل شيء قابل للإسناد إليه/منه، بلا فحص | فقط عند حدود غير منمطة، ثم ضيّق فوراً |
| `unknown` | النوع الأعلى الآمن: كل شيء يُسند *إليه*، لا شيء *منه* بلا تضييق | نوع إرجاع `JSON.parse`، متغيرات الالتقاط |
| `never` | النوع الأسفل: بلا قيم؛ تُرجعه دوال لا تعود أبداً | `throw`، حلقة لانهائية، فحوص شاملة |
| `void` | نوع إرجاع يعني "لا قيمة مفيدة"؛ مميز عن `undefined` في النداءات الراجعة | `let v: void` ≈ `undefined` فقط |
| `object` | أي قيمة غير بدائية (مصفوفات، دوال، كائنات) | نادراً مفيد؛ فضّل أشكالاً محددة |

```ts
function fail(msg: string): never {
  throw new Error(msg);
}
const x: unknown = JSON.parse('{"a":1}');
// x.a // Error: Object is of type 'unknown' — narrow first
if (typeof x === "object" && x !== null && "a" in x) {
  // x narrows to object with an "a" key; still unknown value
}
```

### الحرفي والاتحاد والتقاطع

```ts
type Role = "admin" | "user" | "guest";          // union of literals
type ID = string | number;                        // union
type Named = { name: string };
type Aged = { age: number };
type Person = Named & Aged;                       // intersection: both
let p: Person = { name: "Ada", age: 36 };

const direction: "up" | "down" = "up";            // only those values
const code: 200 | 404 = 404;
```

الاتحاد = "واحد من"؛ التقاطع = "كل منها". تقاطعات الأنواع الكائنية تدمج
الخصائص؛ تقاطعات أنواع خصائص متعارضة تصبح `never`.

### الصفوف المسماة والعناصر المسماة

```ts
let pair: [string, number] = ["id", 42];
let [name, count] = pair;                 // destructure by position

// labeled elements (documentation only, improves editor hints)
type Point = [x: number, y: number];
type Result = [success: boolean, error?: string, data?: unknown];

// variadic + optional in tuples
type Args = [string, ...number[]];        // first required, rest numbers
```

مع `noUncheckedIndexedAccess`، ‏`pair[5]` يُنمّط (لكن يبقى كذباً عند الموضع 5).

### ‏`readonly`

```ts
const readonlyArr: readonly number[] = [1, 2, 3];
readonlyArr.push(4);                      // Error

interface Config {
  readonly host: string;
  readonly tags: readonly string[];
}
type Frozen<T> = { readonly [K in keyof T]: T[K] };  // deep-ish manual readonly
```

`readonly` سطحي ومستوى نوع فقط؛ الكائن وقت التشغيل يبقى قابلاً للتعديل.
`as const` (§17) تجعل الحرفي كاملاً للقراءة فقط بعمق.

### ‏`unique symbol` والأنواع الموسومة

```ts
const ID = Symbol("id");
type WithId = { [ID]: number };           // unique symbol as key

// branded (nominal) types: pretend a string is a distinct type
type UserId = string & { readonly __brand: "UserId" };
type OrderId = string & { readonly __brand: "OrderId" };

declare function userId(raw: string): UserId;
const id: UserId = userId("u-1");
const plain: string = id;                 // UserId assignable to string
// const bad: UserId = "u-2";             // Error: not branded
```

الوسم يمنع خلط معرفين نصيين وقت الترجمة. الإسقاط داخل `userId()` هو
الـ `as` الوحيد الذي تحتاجه.

## 5) الواجهات مقابل أسماء الأنواع

```ts
interface User {
  id: number;
  name: string;
  email?: string;              // optional property
  [key: string]: unknown;      // index signature: any other string key
}

type Account = {
  id: number;
  balance: number;
};
```

| | `interface` | اسم `type` |
|---|---|---|
| الأشكال الكائنية | نعم | نعم |
| الاتحادات/التقاطعات/الخرائط | عبر `extends` فقط (كائنات) | أي تعبير: `T \| U`، `T & U`، `typeof x` |
| دمج التصريحات | نعم (§ أدناه) | لا |
| التوسيع | `interface B extends A` | `type B = A & {...}` |
| البدائيات/الدوال/الصفوف | لا | نعم (`type Fn = (a: string) => void`) |
| رسائل الأخطاء | غالباً أوضح | قد تكبر جداً للتقاطعات الكبيرة |

قاعدة: `interface` للأشكال الكائنية/الأصنافية المتوقع أن يوسعها المستهلكون
أو يدمجوها؛ و`type` للاتحادات والتركيبات المحسوبة والمساعدة.

### دمج التصريحات

تصريحات متعددة لنفس الواجهة في النطاق تندمج في واحدة:

```ts
interface Window {
  analyticsId?: string;
}
// elsewhere (or same file) — merges, does not conflict
interface Window {
  featureFlag: boolean;
}
// Window now has both analyticsId? and featureFlag
```

الدمج هو كيف تعمل تعزيزات العالمية (§16). أنواع خصائص متضاربة في واجهات
مدمجة خطأ. أسماء الأنواع لا تندمج.

### ‏`extends` و`implements` وتوقيعات الفهرس

```ts
interface Animal { name: string; }
interface Dog extends Animal { breed: string; }

type Shape = { kind: string };

class Circle implements Shape {
  kind = "circle";
  radius = 1;
}
```

توقيعات النداء والبناء مسموحة في الواجهات:

```ts
interface Callable {
  (input: string): number;       // call signature
  new (input: string): Callable; // construct signature
  version: number;
}
```

## 6) التضييق وحراس الأنواع

يضيّق TS الاتحادات بتدفق التحكم. الآليات الرئيسية:

### ‏`typeof` و`instanceof` و`in` والمساواة

```ts
function describe(v: string | number | string[]) {
  if (typeof v === "string") return v.length;          // string
  if (Array.isArray(v)) return v.length;               // string[]
  return v.toFixed(2);                                 // number
}

function handleErr(e: unknown) {
  if (e instanceof Error) return e.message;            // Error
  if (typeof e === "string") return e;
  return "unknown";
}

type A = { kind: "a"; a: number };
type B = { kind: "b"; b: string };
function pick(x: A | B) {
  if ("a" in x) return x.a;        // 'in' narrows by presence
  return x.b;
}

function eq(x: string | null, y: string) {
  if (x === null) return "none";
  return x === y ? "match" : "differ";   // x is string here
}
```

فحوص الحقيقة/الكذب تضيّق `null`/`undefined`/`""`/`0` أيضاً (منذ 4.4/5.4
مع التضييق المحفوظ للعالميات وبعد بعض النداءات).

### الاتحادات المميزة (الأداة الأساسية)

```ts
type Result =
  | { status: "ok"; value: number }
  | { status: "error"; message: string };

function unwrap(r: Result): number {
  switch (r.status) {
    case "ok": return r.value;
    case "error": throw new Error(r.message);
    // no default: compiler proves exhaustiveness below
  }
}
```

### الشمولية بـ `never`

```ts
function assertNever(x: never): never {
  throw new Error(`unexpected: ${JSON.stringify(x)}`);
}

function area(s: { kind: "circle"; r: number } | { kind: "square"; s: number }) {
  switch (s.kind) {
    case "circle": return Math.PI * s.r ** 2;
    case "square": return s.s ** 2;
    default: return assertNever(s);   // error if a variant is unhandled
  }
}
```

إن أضفت عضو اتحاد ونسيت الحالة، يخطئ `assertNever(s)`.

### مسندات الأنواع ودوال التأكيد

```ts
interface User { id: number; name: string }

// predicate: narrows unknown -> User when true
function isUser(v: unknown): v is User {
  return typeof v === "object" && v !== null
    && "id" in v && "name" in v;
}

const data: unknown = JSON.parse("{}");
if (isUser(data)) console.log(data.name);   // data: User

// assertion function: throws if false, narrows after the call
function assertUser(v: unknown): asserts v is User {
  if (!isUser(v)) throw new Error("not a user");
}
assertUser(data);
console.log(data.name);
```

المسندات تكذب إن كان الفحص وقت التشغيل خاطئاً — اكتبها بصدق.
منذ TS 5.5 يمكن استنتاج المسندات لدوال بسيطة.

## 7) الدوال

### المعاملات والإرجاع والاستنتاج

```ts
function add(a: number, b: number = 0): number {   // default param
  return a + b;
}
function greet(name: string, title?: string): string {  // optional param
  return title ? `${title} ${name}` : name;
}
const mul = (a: number, b: number): number => a * b;     // arrow fn
const doubled = [1, 2, 3].map((n) => n * 2);   // n inferred number

// contextual typing: callback param types come from the signature
declare function onEvent(cb: (err: Error | null, data: string) => void): void;
onEvent((err, data) => { /* err/data inferred */ });
```

معامل بلا تنميط في موضع سياقي يُستنتج؛ وإلا يخطئ تحت `noImplicitAny`.

### تنميط ‏rest/spread

```ts
function sum(...nums: number[]): number {
  return nums.reduce((a, b) => a + b, 0);
}
sum(1, 2, 3);

type Point = [number, number];
const p: Point = [1, 2];
const origin = [...p, 3];              // number[]

function log(first: string, ...rest: number[]): void {
  console.log(first, rest);
}
```

نشر صف في نداء يجب أن يطابق العدد/الأنواع ساكناً.

### التحميل الزائد (overloads)

```ts
function parse(input: string): string[];
function parse(input: number): number;
function parse(input: unknown): unknown {
  if (typeof input === "string") return input.split(",");
  if (typeof input === "number") return input * 2;
  throw new Error("bad input");
}

const a: string[] = parse("a,b");
const b: number = parse(21);
// const c: boolean = parse(21);      // Error: no overload returns boolean
```

توقيعات التحميل هي الواجهة العامة؛ توقيع التنفيذ غير قابل للنداء مباشرة.
رتّب التحميلات من الخاص إلى العام.

### أنواع ‏`this`

```ts
interface Counter {
  count: number;
  inc(this: Counter): void;            // explicit this-context
}
const counter: Counter = {
  count: 0,
  inc() { this.count++; },
};

// polymorphic this: return type follows the actual subclass/object
class Builder {
  scale(factor: number): this { return this; }
}
class Sub extends Builder {}
const s: Sub = new Sub().scale(2);     // scale returns this = Sub
```

نّمط `this` حين تتوقع دالة مستقبلاً محدداً (معالجات DOM، واجهات jQuery).
`this: void` يعني "لا تُنادى كأسلوب".

### صيغة أنواع الدوال

```ts
type Handler = (event: string, payload?: unknown) => void;
type NoArgs = () => void;
type Newable = new (id: number) => object;

const h: Handler = (e) => console.log(e);   // payload optional inferred
```

## 8) العموميات والأنواع المتقدمة

### الأساسيات والقيود والافتراضي

```ts
function first<T>(items: readonly T[]): T | undefined {
  return items[0];
}
const a: number | undefined = first([1, 2, 3]);

// constraint: T must have a length property
function ident<T extends { length: number }>(x: T): T {
  return x;
}

// constraint against a key of another param
function get<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

// default type argument
interface Box<T = string> { value: T }
const b1: Box = { value: "hi" };        // Box<string>
const b2: Box<number> = { value: 3 };
```

### ‏`infer` والأنواع الشرطية

```ts
type Elem<T> = T extends readonly (infer U)[] ? U : never;

type FromArr = Elem<string[]>;          // string
type FromNum = Elem<number>;            // never

type Response<T> = T extends { data: infer D } ? D : unknown;
type R = Response<{ data: { id: number } }>;   // { id: number }
```

الأنواع الشرطية تختار فرعاً باختبار `T extends X`.

**الشروط الموزعة:** حين يكون `T` معاملاً عارياً في `T extends ...`،
تتوزع الاتحادات:

```ts
type ToArray<T> = T extends unknown ? T[] : never;
type X = ToArray<string | number>;      // string[] | number[]
```

غلّف في `[T] extends [...]` لإيقاف التوزع.

### الأنواع المعينة (mapped) وإعادة تعيين المفاتيح

```ts
type ReadonlyAll<T> = { readonly [K in keyof T]: T[K] };
type OptionalAll<T> = { [K in keyof T]?: T[K] };

// remap keys: prefix every key
type PrefixKeys<T, P extends string> = {
  [K in keyof T as `${P}${K & string}`]: T[K];
};
type Prefixed = PrefixKeys<{ id: number }, "user_">;
// { user_id: number }

// remap keys: drop keys matching a pattern
type DropAdmin<T> = {
  [K in keyof T as K extends "admin" ? never : K]: T[K];
};
```

### أنواع قوالب الحروف

```ts
type EventName = `on${"click" | "change"}`;
type Path = `/api/${string}`;
type CssVar = `--${string}`;

declare function emit<E extends EventName>(event: E, data: unknown): void;
emit("onclick", {});                    // valid
// emit("onhover", {});                 // Error
```

أنواع قوالب الحروف تبني اتحادات نصية من أجزاء؛ ومع `infer` تحلل
النصوص مستوى النوع.

### ‏`keyof` والوصول المفهرس و`typeof`

```ts
interface User { id: number; name: string }
type Keys = keyof User;                  // "id" | "name"
type IdType = User["id"];                // number

const config = { port: 8080, host: "localhost" };
type Config = typeof config;             // { port: number; host: string }
```

## 9) الأنواع المساعدة

مساعدات معينة/شرطية مدمجة من المكتبة القياسية. كلها مستوى نوع فقط.

| المساعدة | المعنى |
|---|---|
| `Partial<T>` | كل الخصائص اختيارية |
| `Required<T>` | كل الخصائص إلزامية (تزيل `?` أيضاً) |
| `Readonly<T>` | كل الخصائص `readonly` |
| `Pick<T, K>` | مفاتيح `K` فقط من `T` |
| `Omit<T, K>` | كل مفاتيح `T` عدا `K` |
| `Record<K, V>` | كائن مفاتيحه `K` قيمه `V` |
| `Exclude<T, U>` | أعضاء `T` غير القابلة للإسناد إلى `U` |
| `Extract<T, U>` | أعضاء `T` القابلة للإسناد إلى `U` |
| `NonNullable<T>` | `T` بلا `null`/`undefined` |
| `Parameters<F>` | صف معاملات الدالة `F` |
| `ReturnType<F>` | نوع إرجاع `F` |
| `Awaited<T>` | فك ‏`Promise` تكرارياً |
| `InstanceType<C>` | نوع مثيل المنشئ `C` |

```ts
interface User { id: number; name: string; email: string; age?: number }

type UserUpdate = Partial<User>;            // patch payloads
type FullUser = Required<User>;             // age now required
type FrozenUser = Readonly<User>;
type IdAndName = Pick<User, "id" | "name">;
type NoEmail = Omit<User, "email">;
type ScoreMap = Record<string, number>;
type RoleNames = Record<"admin" | "user", string>;

type NonAdmin = Exclude<"admin" | "user" | "guest", "admin">;  // "user"|"guest"
type OnlyAdmin = Extract<"admin" | "user", "admin">;           // "admin"
type Clean = NonNullable<string | null | undefined>;           // string
```

مساعدات مشتقة من الدوال:

```ts
declare function createUser(name: string, age?: number): User;

type Params = Parameters<typeof createUser>;   // [name: string, age?: number]
type Ret = ReturnType<typeof createUser>;      // User
type AwaitedRet = Awaited<ReturnType<typeof createUser>>; // User (already)

declare function load(): Promise<User[]>;
type Loaded = Awaited<ReturnType<typeof load>>;  // User[]

class Repo { constructor(private db: string) {} }
type RepoInstance = InstanceType<typeof Repo>;   // Repo
```

المساعدات المخصصة تركّب البدائيات أعلاه:

```ts
// deep partial (recursive) — hand-rolled, not built in
type DeepPartial<T> = {
  [K in keyof T]?: T[K] extends object ? DeepPartial<T[K]> : T[K];
};

// pick by value type: keep only string-valued keys
type StringKeys<T> = {
  [K in keyof T]: T[K] extends string ? K : never;
}[keyof T];
type SK = StringKeys<User>;               // "name" | "email"
```

## 10) الأصناف

### معدّلات الوصول وخصائص المعاملات

```ts
class Account {
  private balance = 0;                 // TS-only private (erasable)
  protected bank = "main";
  public owner = "ada";
  #secret = 42;                        // real JS private field (#)
  static instances = 0;

  // parameter properties: declare + assign in one step
  constructor(
    public readonly id: number,
    private readonly currency: string,
  ) {
    Account.instances++;
  }

  get amount(): number { return this.balance; }
  set amount(v: number) { this.balance = Math.max(0, v); }

  deposit(value: number): this {
    this.balance += value;
    return this;
  }
}
```

`private`/`protected` وقت ترجمة فقط؛ `#field` خاص حقيقي وقت تشغيل.
`public` هو الافتراضي. خصائص المعاملات تحتاج معدل وصول لتولّد حقلاً
(وإلا فهو معامل عادي).

### ‏`abstract` و`implements` و`override`

```ts
abstract class Shape {
  abstract area(): number;             // must implement in subclasses
  describe(): string { return `area ${this.area()}`; }  // concrete ok
}

interface Drawable { draw(): void; }

class Circle extends Shape implements Drawable {
  constructor(private radius: number) { super(); }
  override area(): number { return Math.PI * this.radius ** 2; }
  draw(): void { console.log("circle"); }
}
const c = new Circle(3);
c.area();      // 28.27...
c.describe();  // concrete method from abstract base
```

فعّل `noImplicitOverride` لطلب `override` على كل تجاوز.

### كتل ساكنة والتعيين المؤكد و`readonly`

```ts
class Registry {
  static config: { name: string };
  static {
    Registry.config = { name: "app" };   // static initialization block
  }
}

class Loaded {
  ready!: boolean;                       // definite assignment (!)
  constructor() { this.ready = true; }
}
```

الكتل الساكنة تعمل مرة عند تعريف الصنف. `!` تنقل العبء إليك:
يكف المترجم عن فحص التهيئة.

## 11) التعدادات مقابل اتحادات الحروف

```ts
enum Color { Red, Green, Blue }                 // 0, 1, 2 (reverse map too)
enum Status { Active = "ACTIVE", Paused = "PAUSED" }
const enum Size { S = "S", M = "M" }            // inlined; no runtime object

let c: Color = Color.Red;
const status: Status = Status.Active;
```

| | `enum` | اتحاد حرفي |
|---|---|---|
| كائن وقت تشغيل | نعم (إلا `const enum`) | لا |
| سهولة الاستخدام | `Color.Red` | `"red"` |
| التسلسل JSON | التعدادات الرقمية هشة | النصوص تُسلسل نظيفاً |
| الشمولية | تعمل | تعمل، غالباً أنظف |

مزالق:

- التعدادات الرقمية لها خريطة عكسية (`Color[0] === "Red"`)؛ النصية لا.
  التعدادات غير المتجانسة (مختلطة) مسموحة لكن مربكة.
- `const enum` يُمحى ويُدمج؛ يكسر بنى `isolatedModules` (esbuild/Babel
  لا تستطيع الدمج عبر ملفات). تجنبه في المكتبات.
- التعدادات ليست بنيوية: `0` عادي قابل للإسناد لتعداد رقمي، وأعضاء
  تعدادات مختلفة تتساوى بالقيمة.

الافتراضي الموصى به: اتحادات حرفية + كائن `const` لقوائم القيم.

```ts
const Direction = { Up: "up", Down: "down" } as const;
type Direction = (typeof Direction)[keyof typeof Direction];  // "up"|"down"
```

## 12) الوحدات والاستيرادات

### ESM في المشاريع الحديثة

مع `"module": "NodeNext"` (أو `"moduleResolution": "bundler"`)، اكتب
امتداد المُخرج في الاستيرادات النسبية:

```ts
// math.ts
export const PI = 3.14159;
export default function add(a: number, b: number): number { return a + b; }
export type Box = { value: number };

// app.ts
import add, { PI } from "./math.js";        // .js extension, file is math.ts
import type { Box } from "./math.js";       // type-only import
import { type Box as B } from "./math.js";  // inline type modifier
```

`import type` / معدّلات `type` تخبر المترجمات والمحولات بمحو الاستيراد
كلياً — لازم عند تشغيل `isolatedModules` أو حين الاسم نوع فقط.
أعد تصدير الأنواع صراحة:

```ts
export { PI } from "./math.js";
export type { Box } from "./math.js";
```

### الاستيراد الديناميكي وJSON

```ts
const mod = await import("./lazy.js");      // type: typeof import math
const data = (await import("./data.json", { with: { type: "json" } })).default;
```

سمات الاستيراد (`with`) منمطة منذ TS 5.3. استيرادات JSON تحتاج أيضاً
`"resolveJsonModule": true`.

### ‏`export =` وفضاءات الأسماء (قديم)

مكتبات CommonJS القديمة تستخدم `export =`:

```ts
// legacy.d.ts
declare function legacy(x: string): number;
export = legacy;
```

```ts
import legacy = require("./legacy");        // only with esModuleInterop off
```

فضاءات الأسماء (`namespace Foo { ... }`) آلية تجميع سابقة لـ ESM.
ما تزال تظهر في حزم `.d.ts` وبعض العالميات، لكن تجنبها في كود جديد؛
استخدم الوحدات. تصريحات الفضاءات أيضاً تعثر `isolatedModules`.
استيراد النوع فقط `import("./x").Box` ما يزال مفيداً (§16).

## 13) الأخطاء وعدم التزامن

### التقاط ‏`unknown`

مع `useUnknownInCatchVariables` (جزء من `strict` منذ 4.4) متغيرات
الالتقاط `unknown`. ضيّق قبل الاستخدام:

```ts
async function load(url: string): Promise<unknown> {
  const res = await fetch(url);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}

try {
  const data = await load("/api/users");
} catch (e: unknown) {
  if (e instanceof Error) {
    console.error(e.name, e.message);
  } else {
    console.error("non-Error thrown:", e);
  }
}
```

### أخطاء مخصصة

```ts
class HttpError extends Error {
  readonly status: number;
  constructor(status: number, message: string) {
    super(message);
    this.name = "HttpError";
    this.status = status;
    // fix prototype chain when targeting ES5 (esbuild/bundlers target high)
    Object.setPrototypeOf(this, new.target.prototype);
  }
}

throw new HttpError(404, "not found");
```

اتحادات أخطاء منمطة + نتائج مميزة غالباً أنظف من تسلسلات أصناف
للأعطاب المتوقعة (§6 نمط ‏Result).

### ملاحظات تنميط async

```ts
async function fetchUser(id: number): Promise<{ id: number; name: string }> {
  const res = await fetch(`/users/${id}`);
  if (!res.ok) throw new HttpError(res.status, res.statusText);
  const json: unknown = await res.json();
  return json as { id: number; name: string };   // boundary cast — validate in real code
}
```

`Awaited<T>` يفك الوعود المتداخلة (§9). تذكر: `async` يغلّف القيم
الإرجاعية دائماً في `Promise`؛ الرمي المتزامن يصبح رفضاً.
الرفضات غير المعالجة تحطّم Node افتراضياً.

## 14) أنواع DOM والمتصفح

مكتبة DOM تأتي مع TS (`lib.dom.d.ts`). تأكد أن `"lib"` تتضمن `"DOM"`
(افتراضي حين `target` هي ES6+ بلا lib صريحة).

```ts
const el = document.querySelector<HTMLDivElement>("#app");
if (el) el.textContent = "hello";

const btn = document.querySelector("button");
btn?.addEventListener("click", (e: MouseEvent) => {
  console.log(e.clientX, e.clientY);
});

const input = document.getElementById("name") as HTMLInputElement | null;
const value = input?.value ?? "";
```

عالميات أساسية: `window`، `document`، `fetch`، `localStorage`،
`navigator`، `location`، `history`، أنواع الأحداث (`MouseEvent`،
`KeyboardEvent`، `SubmitEvent`). لمكتبات غير متصفح اضبط
`"lib": ["ES2022"]` وأضف فقط ما تحتاجه؛ لعمال الويب استخدم `"WebWorker"`.

واجهات الويب تُنمّط بالمكتبة لا بـ `@types`. ‏`@types/node` (§15) يغطي
Node. لا تضمّن مجموعتي lib متعارضتين بلا تفكير.

## 15) أنواع Node.js

ثبّت `@types/node` (تبعية تطوير). عندها يعرف TS ‏`process` و`Buffer`
و`__dirname` ووحدات `node:*`.

```ts
import { readFile } from "node:fs/promises";
import path from "node:path";

const file = path.join(process.cwd(), "data.json");
const text: string = await readFile(file, "utf8");   // utf8 => string
const raw: Buffer = await readFile(file);            // no encoding => Buffer

console.log(process.argv.slice(2));                  // CLI args: string[]
console.log(process.env.NODE_ENV ?? "development");
```

ملاحظات:

- فضّل `node:fs/promises` على `fs` ذي النداءات الراجعة في كود جديد.
- قيم `process.env` هي `string | undefined` — ضيّق قبل الاستخدام.
- `__dirname`/`__filename` موجودان في CJS؛ في ESM استخدم
  `fileURLToPath(import.meta.url)` و`path.dirname`.
- Express/Bun/Deno لها أنواعها الخاصة (`bun-types`، أنواع Deno). لا
  تخلط `@types/node` مع أنواع Deno في مشروع واحد.

## 16) ملفات التصريح والأنواع المحيطة

### ملفات `.d.ts`

`.d.ts` يحتوي أنواعاً فقط (بلا إخراج). المكتبات تشحنه؛ وتكتبه لتنميط
JS غير منمط أو واجهات عالمية.

```ts
// globals.d.ts
declare const APP_VERSION: string;

declare namespace MyApp {
  interface Config { host: string; port: number }
}

declare function analytics(event: string, data?: Record<string, unknown>): void;
```

أي `.d.ts` مضمّن عبر `include`/`files` أو مشار إليه بـ
`"types"`/`"typeRoots"` يساهم بالعالميات.

### ‏`declare module` للحزم غير المنمطة

```ts
// shims.d.ts
declare module "untyped-lib" {
  export function doThing(input: string): { ok: boolean };
  export const VERSION: string;
}

declare module "*.css" {
  const classes: Record<string, string>;
  export default classes;
}

declare module "*.png" {
  const src: string;
  export default src;
}
```

تصريحات الوحدات ذات البدل تُنمّط استيرادات الأصول.

### تعزيز الأنواع الموجودة

```ts
interface User { id: number; name: string }   // from your types

// augment a global interface (declaration merging, §5)
interface Window {
  analyticsId?: string;
}

// augment a module's exported types
declare module "./api" {
  interface ApiResponse<T> { status: number; body: T }
}
```

التعزيز يجب أن يعيش في وحدة (استيراد/تصدير علوي) أو ‏`.d.ts` عالمي —
خلط القواعد يسبب أخطاء "لا يمكن التعزيز". ‏`/// <reference types="..." />`
ما يزال يعمل لكن `"types"` في `tsconfig` هي الطريق الحديث؛ تجنب
`/// <reference path>` في كود جديد.

### استيرادات الأنواع

```ts
type Box = import("./math").Box;
type AddFn = import("./math").default;

function use(box: import("./types").User) { /* ... */ }
```

`import("...")` في موضع نوع يجلب أنواع وحدة بلا استيراد وقت تشغيل —
مفيد في ملفات `.d.ts` (بلا إخراج للتبعية).

## 17) تأكيدات الأنواع و`satisfies`

```ts
const el = document.querySelector("#app") as HTMLDivElement;      // assertion
const el2 = document.querySelector<HTMLDivElement>("#app");       // generic, preferred
const maybe = input as unknown as HTMLInputElement;               // double cast: danger
```

| الصيغة | المعنى |
|---|---|
| `x as T` | أكّد أن `x` هو `T`؛ المترجم يثق بك (فحص تداخل محدود) |
| `x as unknown as T` | فرض أي إسقاط (يتجاوز فحص التداخل) — الملاذ الأخير |
| `x!` | تأكيد غير خالٍ: `T` ← `Exclude<T, null\|undefined>` |
| `satisfies T` | افحص `x` ضد `T` بلا توسيع نوعه المستنتج |
| `<T>x` | تأكيد زاوي قديم (ليس في `.tsx`) |

```ts
interface Config { host: string; port: number }

const config = {
  host: "localhost",
  port: 8080,
  debug: true,                        // extra prop kept in type
} satisfies Config;                   // checked, still has debug: boolean

// as const: freeze literal types + readonly deeply
const routes = ["/home", "/about"] as const;      // readonly ["/home", "/about"]
type Route = (typeof routes)[number];             // "/home" | "/about"

const user = { name: "Ada", role: "admin" } as const;
// user.role: "admin" (literal), not string
```

المخاطر:

- `as` لا يفحص وقت التشغيل. التأكيد الخاطئ ينقل الخلل لمصبّات أبعد
  حيث يصعب رؤيته.
- ‏`as unknown as T` المتسلسل يُسكِت المترجم كلياً — تحقق بحارس نوع
  بدلاً من ذلك (§6).
- `!` يكذب إن أمكن أن تكون القيمة null/undefined فعلاً. فضّل `?.`
  وفحوصاً صريحة؛ قواعد اللنتر تمنع كليهما (`no-restricted-syntax`).
- التأكيدات بين أنواع غير ذات صلة تخطئ؛ ذلك الخطأ معلومة.

قاعدة: داخل عند الحد (`unknown` ← حارس)، لا خارج عند الحد بتأكيد أبداً.

## 18) الحروف والتوسيع والاستنتاج

يوسّع TS أنواع الحروف في المواضع القابلة للتعديل:

```ts
const a = "admin";          // type: "admin"      (const: literal kept)
let b = "admin";            // type: string       (let: widened)
let c: "admin" = "admin";   // type: "admin"      (annotated: kept)

const nums = [1, 2, 3];                 // number[]
const frozen = [1, 2, 3] as const;      // readonly [1, 2, 3]
type First = (typeof frozen)[0];        // 1

const obj = { role: "admin" };          // { role: string }
const locked = { role: "admin" } as const;  // { readonly role: "admin" }
```

التنميط السياقي يوقف التوسيع حيث يُتوقع اتحاد حرفي:

```ts
type Role = "admin" | "user";
const roles: Role[] = ["admin", "user"];   // elements stay literal
function setRole(r: Role) {}
setRole("admin");                          // ok
const r = "guest";                         // string
setRole(r);                                // Error
```

`any` المتطور (مع `noImplicitAny`): ‏`let x;` يُسند لاحقاً في نفس
الدالة يأخذ أنواعاً مضيقة بالتدفق. هذا صديق للإرث لكنه يخفي أخطاء؛
نمّط بدلاً من ذلك.

الاستنتاج يتبع مواضع الاستخدام: واجهات `useState`/`useRef`، نداءات
`map` الراجعة، وافتراضيات العموميات كلها تستنتج من السياق. حين يفشل
الاستنتاج، نمّط *التصريح* لا كل موضع استخدام.

## 19) الاختبار

```bash
npm install -D vitest            # or jest + ts-jest / @swc/jest
# vitest.config.ts picks up tsconfig automatically
npx vitest run                   # once
npx vitest                       # watch mode
npx vitest run --coverage        # v8 coverage
```

```ts
// src/math.ts
export function add(a: number, b: number): number { return a + b; }
export interface User { id: number; name: string }
export async function fetchUser(id: number): Promise<User> {
  const res = await fetch(`/users/${id}`);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return (await res.json()) as User;   // boundary: cast in tests is fine
}
```

```ts
// src/math.test.ts (vitest; jest is nearly identical)
import { describe, it, expect, vi } from "vitest";
import { add, fetchUser } from "./math.js";

describe("add", () => {
  it("adds numbers", () => {
    expect(add(1, 2)).toBe(3);
  });
  it.each([[1, 2, 3], [0, 0, 0], [-1, 1, 0]])("adds %i+%i=%i", (a, b, want) => {
    expect(add(a, b)).toBe(want);
  });
});

it("mocks fetch", async () => {
  vi.stubGlobal("fetch", vi.fn(async () => ({
    ok: true,
    json: async () => ({ id: 1, name: "Ada" }),
  })));
  await expect(fetchUser(1)).resolves.toEqual({ id: 1, name: "Ada" });
});
```

إعداد عملي:

- Vitest: ‏TS بلا إعداد، ESM أصلي؛ يحتاج `"moduleResolution": "bundler"`.
- Jest: استخدم `ts-jest` (فحص نوع كامل، أبطأ) أو `@swc/jest` (سريع،
  بلا فحص نوع) + ‏`tsc --noEmit` منفصل في CI.
- ملفات الاختبار تُستبعد من إخراج `tsconfig` الإنتاجي
  (`exclude: ["**/*.test.ts"]`) أو استخدم `tsconfig.test.json` يمد الأساسي.
- شغّل `tsc --noEmit` في CI دائماً حتى لو حول المشغّل فقط.

## 20) اللنتر والتنسيق

typescript-eslint (إعداد مسطح، ESLint 9+) + Prettier هو الثنائي القياسي.

```bash
npm install -D eslint typescript-eslint prettier eslint-config-prettier
npx eslint .               # lint
npx eslint . --fix         # lint + fix
npx prettier --write .     # format everything
npx prettier --check .     # CI check
```

```ts
// eslint.config.ts (flat config)
import tseslint from "typescript-eslint";

export default tseslint.config(
  ...tseslint.configs.recommendedTypeChecked,
  {
    languageOptions: {
      parserOptions: {
        projectService: true,        // typed linting (needs tsconfig)
        tsconfigRootDir: import.meta.dirname,
      },
    },
    rules: {
      "@typescript-eslint/no-explicit-any": "error",
      "@typescript-eslint/no-floating-promises": "error",
      "@typescript-eslint/no-unsafe-argument": "warn",
      "@typescript-eslint/consistent-type-assertions": [
        "warn", { assertionStyle: "as", objectLiteralTypeAssertions: "never" },
      ],
    },
  },
);
```

- `recommendedTypeChecked` يفعّل قواعد مدركة للنوع (تحتاج parserOptions
  للمشروع). ‏`strictTypeChecked` أشد.
- Prettier يعالج التنسيق؛ ESLint يعالج الصحة/أسلوب الكود. شغّل
  `eslint-config-prettier` أخيراً لتعطيل قواعد أسلوبية متعارضة.
- Biome بديل أحدث بأداة واحدة (لنتر + تنسيق)؛ اختر سلسلة أدوات واحدة
  للمستودع، لا كليهما.

المحرر: فعّل "TypeScript: Fix on save" / تنسيق عند الحفظ لـ Prettier،
و`typescript.tsdk` في مساحات العمل لتثبيت نسخة TS المحلية.

## 21) أدوات البناء

ثلاثة مسارات إخراج؛ اختر بالمخرجات لا بالعادة:

| الأداة | تُصدر | أنواع؟ | ملاحظات |
|---|---|---|---|
| `tsc` | JS + ‏`.d.ts` | نعم، فحص كامل | بطيء على مستودعات ضخمة؛ مرجع الصحة |
| مجمّع (Vite/esbuild/Rollup) | JS مجمّع | لا (تحويل فقط) | سريع؛ قرنه بـ `tsc --noEmit`/`emitDeclarationOnly` |
| `tsx`/`ts-node` | بلا إخراج (تشغيل موضعي) | عبر المحرر/tsc | مشغّل تطوير فقط |

```bash
# app: bundler emits JS, tsc only checks
npx tsc --noEmit && npx vite build

# library: tsc emits JS + declarations
npm run build            # "build": "tsc -p tsconfig.build.json"

# library with bundler for JS + tsc for declarations
npx vite build && npx tsc --emitDeclarationOnly --declaration --outDir dist
```

`isolatedModules: true` عند التحويل لكل ملف (esbuild، Babel، SWC،
Vite): يمنع `const enum`، فضاءات الأسماء ذات القيم، وإعادة تصدير
الأنواع بلا `export type` — كلها ما لا يستطيع محول ملف واحد حلّه.
فعّله دائماً؛ يصيد أخطاء حقيقية مبكراً.

مزالق إخراج التصريحات:

- `declaration: true` + أخطاء في أي ملف مضمّن تكسر الإخراج؛
  استبعد الاختبارات (`tsconfig.build.json` مع `exclude`).
- أسماء خاصة في توقيعات عامة ("has or is using private name") تجبرك
  على تصدير النوع المشار إليه أو استخدام كبت `// @ts...`.
- `emitDeclarationOnly` بلا `declarationMap` تنتج `.d.ts` لا يستطيع
  المحررون ربطها بالمصدر — قرنهما دائماً.
- الأنواع المعاد تصديرها من `src/index.ts` يجب `export type` تحت
  `isolatedModules` وإلا قد تصدر المحولات إعادة تصدير وقت تشغيل تفشل.

## 22) التصحيح

خرائط المصدر تربط JS المُخرج رجوعاً إلى TS. فعّلها ودع وقت التشغيل
يستهلكها:

```json
{ "compilerOptions": { "sourceMap": true, "inlineSourceMap": false } }
```

```bash
npx tsx src/index.ts               # tsx reads maps automatically
node --enable-source-maps dist/index.js
npx tsx watch src/index.ts         # restart on file change
```

‏VS Code (`launch.json`):

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "tsx",
      "program": "${workspaceFolder}/src/index.ts",
      "preLaunchTask": "tsc: build - tsconfig.json",
      "outFiles": ["${workspaceFolder}/dist/**/*.js"],
      "skipFiles": ["<node_internals>/**"]
    }
  ]
}
```

مع `tsx` يمكنك التصحيح مباشرة (`--inspect`) — tsx يسجل محمّل خريطة
مصدر. للمتصفحات، أدوات المطور تستخدم خرائط Vite/esbuild؛ تأكد من
`sourcemap: true` في إعداد المجمّع ولا تشحن الخرائط للإنتاج إلا إن
أردت المصادر علنية (استضفها منفصلاً/بمصادقة).

التسجيل يهزم نقاط التوقف لخطوط async: سجلات مهيكلة
(`console.log(JSON.stringify(...))`)، و`console.trace()` لمكدسات
النداء، و`node --trace-uncaught` للرفضات غير المعالجة.

## 23) مزالق شائعة

| المزلق | الإصلاح |
|---|---|
| تسرب `any` من واجهات/`JSON.parse` | أرجع `unknown`، ضيّق عند الحد |
| استخدام `as` بدل فحص وقت تشغيل | حارس نوع (§6)، مكتبة تحقق (zod/valibot) |
| إسقاطات `x as unknown as T` المزدوجة | حارس + فك حقيقي؛ امنعها باللنتر |
| نسيان `strict` / `strictNullChecks` | `strict: true` في tsconfig الأساسي |
| الثقة بفهرسة المصفوفات | `noUncheckedIndexedAccess` + افحص `undefined` |
| `enum` عارٍ للنصوص | اتحادات حرفية + كائنات `const` (§11) |
| ‏`const enum` يكسر المجمعات | تجنبه؛ يكسر `isolatedModules` |
| فشل إخراج التصريحات في المكتبات | `tsconfig.build.json` استبعد الاختبارات؛ صدّر أنواعاً مساعدة |
| التباس الاختياري و`undefined` | `exactOptionalPropertyTypes` (§3) |
| ثنائية التباين للأسلوب تخفي أخطاء | `strictFunctionTypes` + خصائص دوال سهمية للنداءات الراجعة |
| تأكيد `!` غير الخالي أعمى | `?.`/`??` وفرع صريح، أو حارس |
| مفاجآت `erasableSyntaxOnly` (تجريد أنواع Node) | تجنب التعدادات/الفضاءات/خصائص المعاملات إن استهدفت TS قابلاً للمحو |
| افتراض متغير الالتقاط `Error` | `catch (e: unknown)` + `instanceof` (§13) |
| أسماء `paths` المستعارة تنكسر في Node | المجمّع يحلها، أو تجنب الأسماء المستعارة خادمياً |
| خلط مكتبتي DOM + Node | اضبط `lib`/`types` صراحة لكل مشروع |

ملاحظة التباين الثنائي: معاملات الأسلوب ثنائية التباين حتى تحت
`strictFunctionTypes` (ثغرة سلامة قديمة). إن قبلت نداءة راجعة نوعاً
أساسياً ومُرر نوع فرعي، قد تحصل نداءات غير سليمة. خصائص *دوال*
سهمية تُفحص بصرامة؛ الأساليب لا. فضّل خصائص من نوع دالة للنداءات
الراجعة الحرجة.

## 24) الخط الزمني للنسخ (5.x)

| النسخة | البارز |
|---|---|
| 5.0 (مارس 2023) | معاملات نوع `const`، زخارف قياسية، أساس `noUncheckedSideEffectImports`، كشف الوحدات |
| 5.1 (يونيو 2023) | إصلاحات حفظ JSX/إهمال، تركيبات `--noEmit` مع التصريح، خادم محرر أسرع |
| 5.2 (أغسطس 2023) | تصريحات `using` (إدارة موارد)، تحسينات أعضاء الصفوف المسماة |
| 5.3 (نوفمبر 2023) | سمات استيراد (`with`)، ‏`--module preserve`، استيرادات وضع الحل |
| 5.4 (مارس 2024) | تضييق محفوظ في الإغلاقات/العالميات، ‏`--noUncheckedSideEffectImports` |
| 5.5 (يونيو 2024) | مسندات أنواع مستنتجة، تنميط سمات `import`، أساس `--erasableSyntaxOnly` (لاحقاً) |
| 5.6 (سبتمبر 2024) | أنواع مساعدات المكررات، ‏`--noUncheckedSideEffectImports` افتراضي في init جديد، تحسينات فحص |
| 5.7 (نوفمبر 2024) | تنقيحات إعادة تعيين المسارات، فحص أسماء مستعارة غير مستخدمة، إصلاحات `--module nodenext` |

ثبّت `typescript` دائماً في `devDependencies` والتزم ملف القفل؛
نسخ المترجم الفرعية تغير حالات حافة الصرامة.

## 25) ملحق الأوامر

```bash
# setup
npm init -y
npm install -D typescript tsx @types/node
npx tsc --init
npx tsc --version

# check / build
npx tsc --noEmit                  # type-check only
npx tsc                           # emit per tsconfig
npx tsc -p tsconfig.build.json    # specific config
npx tsc -b                        # project references build
npx tsc -b --watch
npx tsc --watch

# run
npx tsx src/index.ts
npx tsx watch src/index.ts
npx ts-node src/index.ts          # legacy

# test
npx vitest run
npx vitest run --coverage
npx jest                          # if jest set up

# lint / format
npx eslint .
npx eslint . --fix
npx prettier --write .
npx prettier --check .

# packages
npm audit                         # dependency audit
npm outdated                      # outdated deps
npm ls                            # tree
```

## 26) مصادر رسمية

- الدليل: https://www.typescriptlang.org/docs/handbook
- المرجع (خيارات المترجم): https://www.typescriptlang.org/tsconfig
- الملعب: https://www.typescriptlang.org/playground
- ملاحظات الإصدار: https://www.typescriptlang.org/docs/handbook/release-notes/overview.html
- مصادر `lib.dom` / `lib.es*` تُشحن مع حزمة `typescript`
  (`node_modules/typescript/lib/`).
- DefinitelyTyped (‏`@types/*`): https://github.com/DefinitelyTyped/DefinitelyTyped
- أنواع Node: https://github.com/DefinitelyTyped/DefinitelyTyped/tree/master/types/node
- وثائق مشغّل tsx: https://tsx.is
- Vitest: https://vitest.dev
- typescript-eslint: https://typescript-eslint.io


