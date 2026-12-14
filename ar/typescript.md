# TypeScript — Cheat Sheet

> TypeScript 5.x · يعمل فوق JavaScript ويُترجم إلى JS.

## 1) الإعداد

```bash
npm init -y
npm install -D typescript tsx
npx tsc --init
npx tsx app.ts          # تشغيل مباشر
npx tsc                 # ترجمة حسب tsconfig
```

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "outDir": "dist"
  }
}
```

## 2) الأنواع الأساسية

```ts
let n: number = 42;
let s: string = "night";
let b: boolean = true;
let arr: number[] = [1, 2];
let tuple: [string, number] = ["a", 1];
let u: unknown = JSON.parse("{}");
let anyValue: any = 1;          // تجنّبه
let nothing: void = undefined;
let never: never;               // لا يعود أبداً

const literal = "admin" as const;   // نوع حرفي
```

## 3) الواجهات والأنواع

```ts
interface User {
  readonly id: number;
  name: string;
  age?: number;               // اختياري
  tags: string[];
}

type Role = "admin" | "user" | "guest";   // اتحاد حرفي

type Account = {
  id: number;
  role: Role;
};

interface Admin extends User {
  permissions: string[];
}
```

> `interface` قابلة للدمج والتوسيع، و`type` أنسب للاتحادات والتعبيرات.

## 4) الاتحادات والتضييق

```ts
type Result = { ok: true; value: string } | { ok: false; error: string };

function handle(r: Result) {
  if (r.ok) return r.value;      // ضُيّق النوع
  return r.error;
}

function pad(x: string | number) {
  if (typeof x === "number") return " ".repeat(x);
  return x.padStart(3);
}

function isUser(v: unknown): v is User {
  return typeof v === "object" && v !== null && "id" in v;
}
```

## 5) الدوال

```ts
function add(a: number, b: number = 0): number {
  return a + b;
}

const mul = (a: number, b: number): number => a * b;

function collect(...args: string[]): string[] {
  return args;
}

function overload(a: string): string;
function overload(a: number): number;
function overload(a: any) { return a; }
```

## 6) Generics

```ts
function first<T>(items: T[]): T | undefined {
  return items[0];
}

type Box<T> = { value: T };

function pick<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const map = new Map<string, number>();
```

## 7) الأنواع المساعدة (Utility Types)

```ts
interface User { id: number; name: string; email: string }

Partial<User>          // كل الخصائص اختيارية
Required<User>         // كلها إلزامية
Readonly<User>         // للقراءة فقط
Pick<User, "id">       // خصائص مختارة
Omit<User, "email">    // استبعاد
Record<string, number> // كائن مفاتيحه نص
Exclude<"a"|"b"|"c", "a">   // "b" | "c"
Extract<"a"|"b", "b">       // "b"
NonNullable<string | null>  // string
ReturnType<typeof fn>
Parameters<typeof fn>
```

## 8) الأصناف

```ts
class Account {
  private balance = 0;

  constructor(public readonly id: number, protected bank: string) {}

  get amount(): number { return this.balance; }

  deposit(value: number): void { this.balance += value; }
}

class Savings extends Account {
  override deposit(value: number): void {
    super.deposit(value * 1.01);
  }
}

abstract class Shape {
  abstract area(): number;
}
```

```ts
// parameter properties تختصر التعريف
constructor(private readonly name: string) {}
```

## 9) Enum

```ts
enum Color { Red, Green, Blue }          // 0,1,2

const enum Size { S = "S", M = "M" }     // يُدمج وقت الترجمة

// الأفضل غالباً: اتحاد حرفي
type Direction = "up" | "down";
```

## 10) async / await

```ts
async function load(url: string): Promise<unknown> {
  const res = await fetch(url);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}

try {
  const data = await load("/api");
} catch (e: unknown) {
  if (e instanceof Error) console.error(e.message);
}
```

> في `catch` استخدم `unknown` ثم تحقّق من النوع.

## 11) modules

```ts
// math.ts
export const PI = 3.14;
export default function add(a: number, b: number): number { return a + b; }

// app.ts
import add, { PI } from "./math.js";   // ESM يطلب الامتداد عند target حديث
```

## 12) Type Assertions وsatisfies

```ts
const el = document.querySelector("#app") as HTMLDivElement;
const el2 = document.querySelector<HTMLDivElement>("#app");

const config = {
  host: "localhost",
  port: 8080,
} satisfies { host: string; port: number };
```

> `as` لا يتحقق وقت التشغيل. `satisfies` يتحقق دون توسيع النوع.

## 13) أخطاء شائعة

| الخطأ | الصحيح |
|---|---|
| `any` في كل مكان | `unknown` + تضييق |
| `as` بدل تحقق | type guard |
| نسيان `strictNullChecks` | `strict: true` |
| `Array<T>` مع `[]` | `T[]` أو `Array<T>` بانتظام |
| `enum` لنصوص بسيطة | اتحاد حرفي |
| تجاهل `noUncheckedIndexedAccess` | تحقق من `undefined` |
| `interface` لاتحاد | `type` |

## 14) أوامر

```bash
npx tsc --noEmit        # فحص بلا إخراج
npx tsc --watch
npx eslint . --ext .ts
```
