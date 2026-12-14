# TypeScript — Cheat Sheet

> TypeScript 5.x · runs on top of JavaScript and compiles to JS.

## 1) Setup

```bash
npm init -y
npm install -D typescript tsx
npx tsc --init
npx tsx app.ts          # run directly
npx tsc                 # compile per tsconfig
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

## 2) Basic types

```ts
let n: number = 42;
let s: string = "night";
let b: boolean = true;
let arr: number[] = [1, 2];
let tuple: [string, number] = ["a", 1];
let u: unknown = JSON.parse("{}");
let anyValue: any = 1;          // avoid it
let nothing: void = undefined;
let never: never;               // never returns

const literal = "admin" as const;   // literal type
```

## 3) Interfaces and types

```ts
interface User {
  readonly id: number;
  name: string;
  age?: number;               // optional
  tags: string[];
}

type Role = "admin" | "user" | "guest";   // literal union

type Account = {
  id: number;
  role: Role;
};

interface Admin extends User {
  permissions: string[];
}
```

> `interface` can be merged and extended, while `type` is better suited to unions and expressions.

## 4) Unions and narrowing

```ts
type Result = { ok: true; value: string } | { ok: false; error: string };

function handle(r: Result) {
  if (r.ok) return r.value;      // type narrowed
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

## 5) Functions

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

## 7) Utility Types

```ts
interface User { id: number; name: string; email: string }

Partial<User>          // all properties optional
Required<User>         // all required
Readonly<User>         // read-only
Pick<User, "id">       // selected properties
Omit<User, "email">    // exclusion
Record<string, number> // object with string keys
Exclude<"a"|"b"|"c", "a">   // "b" | "c"
Extract<"a"|"b", "b">       // "b"
NonNullable<string | null>  // string
ReturnType<typeof fn>
Parameters<typeof fn>
```

## 8) Classes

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
// parameter properties shorten the declaration
constructor(private readonly name: string) {}
```

## 9) Enum

```ts
enum Color { Red, Green, Blue }          // 0,1,2

const enum Size { S = "S", M = "M" }     // inlined at compile time

// usually better: a literal union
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

> In `catch` use `unknown`, then check the type.

## 11) modules

```ts
// math.ts
export const PI = 3.14;
export default function add(a: number, b: number): number { return a + b; }

// app.ts
import add, { PI } from "./math.js";   // ESM requires the extension with a modern target
```

## 12) Type Assertions and satisfies

```ts
const el = document.querySelector("#app") as HTMLDivElement;
const el2 = document.querySelector<HTMLDivElement>("#app");

const config = {
  host: "localhost",
  port: 8080,
} satisfies { host: string; port: number };
```

> `as` does not check at runtime. `satisfies` checks without widening the type.

## 13) Common mistakes

| Mistake | Correct |
|---|---|
| `any` everywhere | `unknown` + narrowing |
| `as` instead of a check | type guard |
| forgetting `strictNullChecks` | `strict: true` |
| mixing `Array<T>` with `[]` | `T[]` or `Array<T>` consistently |
| `enum` for simple strings | literal union |
| ignoring `noUncheckedIndexedAccess` | check for `undefined` |
| `interface` for a union | `type` |

## 14) Commands

```bash
npx tsc --noEmit        # type-check without output
npx tsc --watch
npx eslint . --ext .ts
```
