# TypeScript — Cheat Sheet

> TypeScript 5.x · JavaScript with static types · compiles to plain JS, runs anywhere JS runs.

## 1) Overview

TypeScript (TS) = JavaScript + a type system checked at compile time.
No runtime overhead, no runtime type information: types are erased on emit.

| Aspect | Detail |
|---|---|
| Paradigm | Multi-paradigm: functional, OOP, procedural (whatever JS supports) |
| Typing | Gradual, structural, inference-heavy; unsound by design (escape hatches) |
| Execution | Compiled ahead-of-time to JS; Node, browsers, Deno, Bun run the JS |
| File extensions | `.ts` types, `.tsx` + JSX, `.d.ts` declarations only, `.mts`/`.cts` ESM/CJS |
| Typical uses | Web apps, Node APIs, libs/SDKs, CLIs, large codebases |

```ts
// inference: name is string, count is number, no annotation needed
const user = { name: "Ada", count: 3 };
function greet(name: string): string {
  return `hello ${name}`;
}
```

Key mental model:

- The compiler proves properties about values; it never adds runtime checks.
- Types are structural: shape matters, names do not (no nominal classes-by-default).
- `any` opts out of checking; prefer `unknown` and narrow.

## 2) Setup & Toolchain

```bash
# init a project (Node 18+ recommended)
mkdir myapp && cd myapp
npm init -y                                # package.json
npm install -D typescript tsx @types/node  # compiler, runner, Node types
npx tsc --init                             # writes tsconfig.json
npx tsc --version                          # e.g. 5.5.x
```

Run TS directly (no emit) or compile:

```bash
npx tsx src/index.ts          # fast runner, handles TS + ESM/CJS
npx ts-node src/index.ts      # older, slower; needs ts-node installed
npx tsc                       # emit per tsconfig (outDir)
npx tsc --noEmit              # type-check only, emit nothing
npx tsc --watch               # rebuild on change
npx tsx watch src/index.ts    # run + restart on change
```

Engines: Node (via tsx/ts-node), Deno (native TS), Bun (native TS). For
libraries, ship compiled JS + `.d.ts` (see §21).

### Project references (multi-project builds)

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

Each referenced project has its own `tsconfig.json` and usually
`"composite": true`. References give fast incremental builds and a
dependency graph the editor uses.

### Monorepo / pnpm workspaces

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

Workspace packages depend on each other by name (`"@my/core": "workspace:*"`).
Keep one root `tsconfig.base.json` with shared compiler options and extend
it per package (§3). Tools like Turborepo/Nx orchestrate build order and
caching on top.

## 3) tsconfig.json Deep Dive

`tsc` reads `tsconfig.json` in the cwd (or `-p path`). Options live under
`compilerOptions`; `include`/`exclude`/`files` pick inputs.

Minimal app config:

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

### `strict` family (enable all)

`strict: true` turns on every strictness flag:

| Flag | Effect |
|---|---|
| `noImplicitAny` | Parameters/vars with no inferable type error instead of `any` |
| `strictNullChecks` | `null`/`undefined` are distinct types, not assignable to everything |
| `strictFunctionTypes` | Function parameters checked contravariantly (method syntax exempt) |
| `strictBindCallApply` | `.bind`/`.call`/`.apply` typed strictly |
| `strictPropertyInitialization` | Class properties must be initialized or marked `!` |
| `noImplicitThis` | `this` context of functions must be declared |
| `alwaysStrict` | Emit `"use strict"` always |

Common extra strictness (opt-in, worth enabling):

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

- `noUncheckedIndexedAccess`: `arr[0]` gets `T | undefined`.
- `exactOptionalPropertyTypes`: `{ a?: string }` ≠ `{ a: string | undefined }`.
- `useUnknownInCatchVariables`: catch vars are `unknown`, not `any` (§13).

### Module resolution

| `moduleResolution` | Use when |
|---|---|
| `"bundler"` | Vite/esbuild/webpack/...; allows extensionless imports, `exports` maps |
| `"node16"` / `"nodenext"` | Real Node ESM/CJS emit; extension rules enforced |
| `"node"` (classic node10) | Legacy; avoid in new projects |

```json
{ "compilerOptions": { "module": "NodeNext", "moduleResolution": "NodeNext" } }
```

With `NodeNext`, relative ESM imports need extensions (`"./foo.js"`), and
`package.json` `"type"` decides ESM vs CJS per file (`.mts`/`.cts` override).

### Paths (baseUrl aliases)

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

> Caveat: `paths` is a TS/editor feature. Node ignores it at runtime;
> bundlers (Vite/webpack) or `tsconfig-paths`/tsx `--conditions` handle it.

### Output & declaration options

| Option | Meaning |
|---|---|
| `target` | JS version to emit (`ES2020`…`ESNext`) |
| `module` | Module system (`ESNext`, `CommonJS`, `NodeNext`, `preserve`) |
| `lib` | Which lib `.d.ts` files to include (DOM, ES2022, WebWorker…) |
| `outDir` / `rootDir` | Emit dir / common source root |
| `declaration` | Emit `.d.ts` next to each `.js` (needed for libraries) |
| `declarationMap` | `.d.ts.map` so "go to definition" jumps to source |
| `sourceMap` | Emit `.js.map` for debugging (§22) |
| `emitDeclarationOnly` | Emit only `.d.ts` (pair with a bundler for JS) |
| `isolatedModules` | Disallow features needing cross-file info (const enums, namespaces with values) — required by esbuild/Babel/SWC |

Library config (typical): `declaration: true`, `declarationMap: true`,
`sourceMap: true`, `outDir: "dist"`, `module: "NodeNext"` or `ESNext`,
`strict: true`. App config: often `noEmit: true` (bundler emits JS).

## 4) Types Fundamentals

### Primitives and special types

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

| Type | Meaning | Assignable |
|---|---|---|
| `any` | Escape hatch: everything assignable to/from it, no checking | Use only at untyped boundaries, then narrow immediately |
| `unknown` | Safe top type: anything assignable *to* it, nothing *from* it without narrowing | Return type of `JSON.parse`, catch vars |
| `never` | Bottom type: no values; returned by functions that never return | `throw`, infinite loop, exhaustive checks |
| `void` | Return type meaning "no useful value"; distinct from `undefined` in callbacks | `let v: void` ≈ `undefined` only |
| `object` | Any non-primitive (arrays, functions, objects) | Rarely useful; prefer specific shapes |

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

### Literal, union, intersection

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

Union = "one of"; intersection = "all of". Intersections of object types
merge properties; intersections of conflicting prop types become `never`.

### Tuples and labels

```ts
let pair: [string, number] = ["id", 42];
let [name, count] = pair;                 // destructure by position

// labeled elements (documentation only, improves editor hints)
type Point = [x: number, y: number];
type Result = [success: boolean, error?: string, data?: unknown];

// variadic + optional in tuples
type Args = [string, ...number[]];        // first required, rest numbers
```

With `noUncheckedIndexedAccess`, `pair[5]` is typed (but still a lie at pos 5).

### Readonly

```ts
const readonlyArr: readonly number[] = [1, 2, 3];
readonlyArr.push(4);                      // Error

interface Config {
  readonly host: string;
  readonly tags: readonly string[];
}
type Frozen<T> = { readonly [K in keyof T]: T[K] };  // deep-ish manual readonly
```

`readonly` is shallow and type-level only; the runtime object stays mutable.
`as const` (§17) makes a whole literal deeply readonly.

### Unique symbol & branded types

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

Branding prevents mixing two string-like IDs at compile time. The cast
inside `userId()` is the only `as` you need.

## 5) Interfaces vs Type Aliases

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

| | `interface` | `type` alias |
|---|---|---|
| Object shapes | Yes | Yes |
| Unions/intersections/maps | Via `extends` only (objects) | Any expression: `T | U`, `T & U`, `typeof x` |
| Declaration merging | Yes (§ below) | No |
| Extending | `interface B extends A` | `type B = A & {...}` |
| Primitives/functions/tuples | No | Yes (`type Fn = (a: string) => void`) |
| Error messages | Often clearer | Can be huge for bigersections |

Rule of thumb: `interface` for object/class shapes you expect consumers to
extend or merge; `type` for unions, computed, and utility compositions.

### Declaration merging

Multiple declarations of the same interface in scope merge into one:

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

Merging is how global augmentation works (§16). Conflicting property
types in merged interfaces are an error. Type aliases cannot merge.

### Extends, implements, index signatures

```ts
interface Animal { name: string; }
interface Dog extends Animal { breed: string; }

type Shape = { kind: string };

class Circle implements Shape {
  kind = "circle";
  radius = 1;
}
```

Call signatures and construct signatures are allowed in interfaces:

```ts
interface Callable {
  (input: string): number;       // call signature
  new (input: string): Callable; // construct signature
  version: number;
}
```

## 6) Narrowing & Type Guards

TS narrows unions by control flow. The main mechanisms:

### `typeof`, `instanceof`, `in`, equality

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

Truthy/falsy checks narrow `null`/`undefined`/`""`/`0` too (since 4.4/5.4
with preserved narrowing for globals and after some calls).

### Discriminated unions (the workhorse)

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

### Exhaustiveness with `never`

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

If you add a union member and forget the case, `assertNever(s)` errors.

### Type predicates & assertion functions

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

Predicates lie if the runtime check is wrong — write them honestly.
Since TS 5.5, predicates can be inferred for simple functions.

## 7) Functions

### Parameters, returns, inference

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

Parameter properties of functions: a parameter with no annotation in a
contextual position is inferred; otherwise it errors under `noImplicitAny`.

### Rest and spread typing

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

Spread of a tuple into a call must match arity/types statically.

### Overloads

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

Overload signatures are the public API; the implementation signature is
not callable directly. Keep overloads ordered specific → general.

### `this` types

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

Annotate `this` when a function expects a specific receiver (DOM handlers,
jQuery-style APIs). `this: void` means "must not be called as a method".

### Function type syntax

```ts
type Handler = (event: string, payload?: unknown) => void;
type NoArgs = () => void;
type Newable = new (id: number) => object;

const h: Handler = (e) => console.log(e);   // payload optional inferred
```

## 8) Generics & Advanced Types

### Basics, constraints, defaults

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

### `infer` and conditional types

```ts
type Elem<T> = T extends readonly (infer U)[] ? U : never;

type FromArr = Elem<string[]>;          // string
type FromNum = Elem<number>;            // never

type Response<T> = T extends { data: infer D } ? D : unknown;
type R = Response<{ data: { id: number } }>;   // { id: number }
```

Conditional types select a branch by testing `T extends X`.

**Distributive conditionals:** when `T` is a naked type parameter in
`T extends ...`, unions distribute:

```ts
type ToArray<T> = T extends unknown ? T[] : never;
type X = ToArray<string | number>;      // string[] | number[]
```

Wrap in `[T] extends [...]` to stop distribution.

### Mapped types & key remapping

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

### Template literal types

```ts
type EventName = `on${"click" | "change"}`;
type Path = `/api/${string}`;
type CssVar = `--${string}`;

declare function emit<E extends EventName>(event: E, data: unknown): void;
emit("onclick", {});                    // valid
// emit("onhover", {});                 // Error
```

Template literal types build string unions from parts; combined with
`infer` they can parse strings at the type level.

### `keyof`, indexed access, `typeof`

```ts
interface User { id: number; name: string }
type Keys = keyof User;                  // "id" | "name"
type IdType = User["id"];                // number

const config = { port: 8080, host: "localhost" };
type Config = typeof config;             // { port: number; host: string }
```

## 9) Utility Types

Built-in mapped/conditional helpers from the standard lib. All are
type-level only.

| Utility | Meaning |
|---|---|
| `Partial<T>` | All properties optional |
| `Required<T>` | All properties required (also removes `?`) |
| `Readonly<T>` | All properties `readonly` |
| `Pick<T, K>` | Only keys `K` of `T` |
| `Omit<T, K>` | All keys of `T` except `K` |
| `Record<K, V>` | Object with keys `K` mapping to `V` |
| `Exclude<T, U>` | Members of `T` not assignable to `U` |
| `Extract<T, U>` | Members of `T` assignable to `U` |
| `NonNullable<T>` | `T` without `null`/`undefined` |
| `Parameters<F>` | Parameter tuple of function `F` |
| `ReturnType<F>` | Return type of `F` |
| `Awaited<T>` | Unwrap `Promise` recursively |
| `InstanceType<C>` | Instance type of constructor `C` |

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

Function-derived utilities:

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

Custom utilities compose the primitives above:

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

## 10) Classes

### Access modifiers & parameter properties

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

`private`/`protected` are compile-time only; `#field` is a true runtime
private. `public` is the default. Parameter properties need an access
modifier to generate a field (otherwise it's a plain parameter).

### Abstract, implements, override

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

Enable `noImplicitOverride` to require `override` on every override.

### Static blocks, definite assignment, readonly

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

Static blocks run once at class definition. `!` shifts the burden to you:
the compiler stops checking initialization.

## 11) Enums vs Literal Unions

```ts
enum Color { Red, Green, Blue }                 // 0, 1, 2 (reverse map too)
enum Status { Active = "ACTIVE", Paused = "PAUSED" }
const enum Size { S = "S", M = "M" }            // inlined; no runtime object

let c: Color = Color.Red;
const status: Status = Status.Active;
```

| | `enum` | Literal union |
|---|---|---|
| Runtime object | Yes (unless `const enum`) | No |
| Ergonomics | `Color.Red` | `"red"` |
| JSON/serialization | Numeric enums are fragile | Strings serialize cleanly |
| Exhaustiveness | Works | Works, usually cleaner |

Gotchas:

- Numeric enums have a reverse mapping (`Color[0] === "Red"`); string
  enums do not. Heterogeneous (mixed) enums are allowed but confusing.
- `const enum` is erased + inlined; it breaks `isolatedModules` builds
  (esbuild/Babel cannot inline cross-file). Avoid in libraries.
- Enums are not structural: a plain `0` is assignable to a numeric enum,
  and enum members of different enums compare equal by value.

Recommended default: literal unions + a `const` object for value lists.

```ts
const Direction = { Up: "up", Down: "down" } as const;
type Direction = (typeof Direction)[keyof typeof Direction];  // "up"|"down"
```

## 12) Modules & Imports

### ESM in modern projects

With `"module": "NodeNext"` (or `"moduleResolution": "bundler"`), write
the compiled extension in relative imports:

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

`import type` / `type` modifiers tell compilers and transpilers to erase
the import entirely — required when `isolatedModules` is on or when the
name is only a type. Re-export types explicitly:

```ts
export { PI } from "./math.js";
export type { Box } from "./math.js";
```

### Dynamic import & JSON

```ts
const mod = await import("./lazy.js");      // type: typeof import math
const data = (await import("./data.json", { with: { type: "json" } })).default;
```

Import attributes (`with`) are typed since TS 5.3. JSON imports also
need `"resolveJsonModule": true`.

### `export =` and namespaces (legacy)

Older CommonJS libraries use `export =`:

```ts
// legacy.d.ts
declare function legacy(x: string): number;
export = legacy;
```

```ts
import legacy = require("./legacy");        // only with esModuleInterop off
```

Namespaces (`namespace Foo { ... }`) are a pre-ESM grouping mechanism.
They still appear in `.d.ts` bundles and some globals, but avoid them in
new code; use modules. Namespace *declarations* also trip
`isolatedModules`. Type-only `import("./x").Box` is still useful (§16).

## 13) Errors & Async

### Catching `unknown`

With `useUnknownInCatchVariables` (part of `strict` since 4.4), catch
variables are `unknown`. Narrow before use:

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

### Custom errors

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

Typed error unions + discriminated results are often cleaner than class
hierarchies for expected failures (§6 Result pattern).

### Async typing notes

```ts
async function fetchUser(id: number): Promise<{ id: number; name: string }> {
  const res = await fetch(`/users/${id}`);
  if (!res.ok) throw new HttpError(res.status, res.statusText);
  const json: unknown = await res.json();
  return json as { id: number; name: string };   // boundary cast — validate in real code
}
```

`Awaited<T>` unwraps nested promises (§9). Remember: `async` always
wraps return values in `Promise`; a synchronous throw becomes a rejection.
Unhandled rejections crash Node by default.

## 14) DOM & Browser Types

The DOM lib ships with TS (`lib.dom.d.ts`). Ensure `"lib"` includes
`"DOM"` (default when `target` is ES6+ without explicit `lib`).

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

Key globals: `window`, `document`, `fetch`, `localStorage`, `navigator`,
`location`, `history`, event types (`MouseEvent`, `KeyboardEvent`,
`SubmitEvent`). For non-browser libs set `"lib": ["ES2022"]` and add only
what you need; for web workers use `"WebWorker"`.

Web APIs are typed by the lib, not by `@types`. `@types/node` (§15)
covers Node. Never include both conflicting lib sets blindly.

## 15) Node.js Types

Install `@types/node` (dev dependency). TS then knows `process`, `Buffer`,
`__dirname`, and the `node:*` modules.

```ts
import { readFile } from "node:fs/promises";
import path from "node:path";

const file = path.join(process.cwd(), "data.json");
const text: string = await readFile(file, "utf8");   // utf8 => string
const raw: Buffer = await readFile(file);            // no encoding => Buffer

console.log(process.argv.slice(2));                  // CLI args: string[]
console.log(process.env.NODE_ENV ?? "development");
```

Notes:

- Prefer `node:fs/promises` over callback `fs` in new code.
- `process.env` values are `string | undefined` — narrow before use.
- `__dirname`/`__filename` exist in CJS; in ESM use
  `fileURLToPath(import.meta.url)` and `path.dirname`.
- Express/Bun/Deno have their own types (`bun-types`, Deno std). Do not
  mix `@types/node` with Deno types in one project.

## 16) Declaration Files & Ambient Types

### `.d.ts` files

`.d.ts` contains types only (no emit). Libraries ship them; you write
them to type untyped JS or global APIs.

```ts
// globals.d.ts
declare const APP_VERSION: string;

declare namespace MyApp {
  interface Config { host: string; port: number }
}

declare function analytics(event: string, data?: Record<string, unknown>): void;
```

Any `.d.ts` included via `include`/`files` or referenced by
`"types"`/`"typeRoots"` contributes globals.

### `declare module` for untyped packages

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

Wildcard module declarations type asset imports.

### Augmenting existing types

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

Augmentation must live in a module (top-level import/export) or a global
`.d.ts` — mixing rules cause "cannot augment" errors. Triple-slash
`/// <reference types="..." />` still works but `tsconfig` `"types"` is
the modern way; avoid `/// <reference path>` in new code.

### Import types

```ts
type Box = import("./math").Box;
type AddFn = import("./math").default;

function use(box: import("./types").User) { /* ... */ }
```

`import("...")` in type position pulls a module's types without a
runtime import — handy in `.d.ts` files (no emit of the dependency).

## 17) Type Assertions & `satisfies`

```ts
const el = document.querySelector("#app") as HTMLDivElement;      // assertion
const el2 = document.querySelector<HTMLDivElement>("#app");       // generic, preferred
const maybe = input as unknown as HTMLInputElement;               // double cast: danger
```

| Syntax | Meaning |
|---|---|
| `x as T` | Assert `x` is `T`; compiler trusts you (limited overlap check) |
| `x as unknown as T` | Force any cast ( bypasses overlap check) — last resort |
| `x!` | Non-null assertion: `T` → `Exclude<T, null\|undefined>` |
| `satisfies T` | Check `x` against `T` without widening its inferred type |
| `<T>x` | Old angle-bracket assertion (not in `.tsx`) |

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

Hazards:

- `as` performs no runtime check. A wrong assertion moves the bug
  downstream where it is harder to see.
- Chained `as unknown as T` silences the compiler completely — validate
  with a type guard instead (§6).
- `!` lies if the value can actually be null/undefined. Prefer `?.`
  and explicit checks; lint rules can ban both (`no-restricted-syntax`).
- Assertions between unrelated types error; that error is information.

Rule: boundary-in (`unknown` → guard), never boundary-out by assertion.

## 18) Literals, Widening & Inference

TypeScript *widens* literal types in mutable positions:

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

Contextual typing stops widening where a literal union is expected:

```ts
type Role = "admin" | "user";
const roles: Role[] = ["admin", "user"];   // elements stay literal
function setRole(r: Role) {}
setRole("admin");                          // ok
const r = "guest";                         // string
setRole(r);                                // Error
```

Evolving `any` (with `noImplicitAny`): a `let x;` assigned later in the
same function gets flow-narrowed types. This is legacy-friendly but hides
bugs; annotate instead.

Inference follows use sites: `useState`/`useRef`-style APIs, `map`
callbacks, and generic defaults all infer from context. When inference
fails, annotate the *declaration*, not every use site.

## 19) Testing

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

Practical setup:

- Vitest: zero-config TS, ESM-native; needs `"moduleResolution": "bundler"`.
- Jest: use `ts-jest` (full type-check, slower) or `@swc/jest` (fast, no
  type-check) + a separate `tsc --noEmit` in CI.
- Test files should be excluded from the production `tsconfig` emit
  (`exclude: ["**/*.test.ts"]`) or use a `tsconfig.test.json` extending base.
- Always run `tsc --noEmit` in CI even if the test runner transpiles only.

## 20) Linting & Formatting

typescript-eslint (flat config, ESLint 9+) + Prettier is the standard pair.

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

- `recommendedTypeChecked` enables type-aware rules (needs parserOptions
  project). `strictTypeChecked` is stricter still.
- Prettier handles formatting; ESLint handles correctness/style of code.
  Run `eslint-config-prettier` last to disable conflicting stylistic rules.
- Biome is a newer single-tool alternative (lint + format); pick one
  toolchain per repo, not both.

Editor: enable "TypeScript: Fix on save" / format-on-save for Prettier,
and `typescript.tsdk` in workspaces to pin the local TS version.

## 21) Build Tooling

Three emit paths; pick by output, not habit:

| Tool | Emits | Types? | Notes |
|---|---|---|---|
| `tsc` | JS + `.d.ts` | Yes, full check | Slow on huge repos; reference for correctness |
| Bundler (Vite/esbuild/Rollup) | Bundled JS | No (transpile only) | Fast; pair with `tsc --noEmit`/`emitDeclarationOnly` |
| `tsx`/`ts-node` | No emit (run in place) | Via editor/tsc | Dev runner only |

```bash
# app: bundler emits JS, tsc only checks
npx tsc --noEmit && npx vite build

# library: tsc emits JS + declarations
npm run build            # "build": "tsc -p tsconfig.build.json"

# library with bundler for JS + tsc for declarations
npx vite build && npx tsc --emitDeclarationOnly --declaration --outDir dist
```

`isolatedModules: true` when transpiling per-file (esbuild, Babel, SWC,
Vite): it forbids `const enum`, value-position namespaces, and re-export
of types without `export type` — all things a single-file transpiler
cannot resolve. Enable it always; it catches real bugs early.

Declaration emit pitfalls:

- `declaration: true` + errors in any included file breaks emit;
  exclude tests (`tsconfig.build.json` with `exclude`).
- Private names in public signatures ("has or is using private name")
  force you to export the referenced type or use `// @ts...` suppression.
- `emitDeclarationOnly` with no `declarationMap` produces `.d.ts` that
  editors cannot map back to source — always pair them.
- Re-exported types from `src/index.ts` must be `export type` under
  `isolatedModules` or transpilers may emit runtime re-exports that fail.

## 22) Debugging

Source maps map emitted JS back to TS. Enable them and let the runtime
consume them:

```json
{ "compilerOptions": { "sourceMap": true, "inlineSourceMap": false } }
```

```bash
npx tsx src/index.ts               # tsx reads maps automatically
node --enable-source-maps dist/index.js
npx tsx watch src/index.ts         # restart on file change
```

VS Code (`launch.json`):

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

With `tsx` you can also debug directly (`--inspect`) — tsx registers a
source-map loader. For browsers, devtools use the maps Vite/esbuild emit;
ensure `sourcemap: true` in the bundler config and do not ship maps to
production unless you want sources public (host them separately/auth).

Logging beats breakpoints for async pipelines: structured logs
(`console.log(JSON.stringify(...))`), `console.trace()` for call stacks,
and `node --trace-uncaught` for unhandled rejections.

## 23) Common Pitfalls

| Pitfall | Fix |
|---|---|
| `any` leaking from APIs/`JSON.parse` | Return `unknown`, narrow at the boundary |
| `as` used instead of a runtime check | Type guard (§6), validation lib (zod/valibot) |
| `x as unknown as T` double casts | Guard + real decoding; ban in lint |
| Forgetting `strict` / `strictNullChecks` | `strict: true` in base tsconfig |
| Trusting array indexing | `noUncheckedIndexedAccess` + check `undefined` |
| Bare `enum` for strings | Literal unions + `const` objects (§11) |
| `const enum` breaking bundlers | Avoid; breaks `isolatedModules` |
| Declaration emit failures in libs | `tsconfig.build.json` exclude tests; export helper types |
| Optional vs `undefined` confusion | `exactOptionalPropertyTypes` (§3) |
| Method bivariance hiding bugs | `strictFunctionTypes` + arrow-fn properties for callbacks |
| Non-null `!` asserted blindly | `?.`/`??` and explicit branch, or guard |
| `erasableSyntaxOnly` surprises (Node strip-types) | Avoid enums/namespaces/parameter properties if targeting erasable TS |
| Catch var assumed `Error` | `catch (e: unknown)` + `instanceof` (§13) |
| `paths` aliases break in Node runtime | Bundler resolves them, or avoid aliases server-side |
| Mixing DOM + Node libs | Set `lib`/`types` explicitly per project |

Bivariance note: method parameters are bivariant even under
`strictFunctionTypes` (legacy soundness hole). If a callback accepts a
base type but a subtype is passed, you can get unsound calls. Arrow
function *properties* are checked strictly; methods are not. Prefer
function-typed properties for safety-critical callbacks.

## 24) Version Timeline (5.x)

| Version | Notable |
|---|---|
| 5.0 (Mar 2023) | `const` type parameters, standardized decorators, `noUncheckedSideEffectImports` groundwork, module detection |
| 5.1 (Jun 2023) | JSX preserve/deprecations fixes, `--noEmit` with declaration combos, faster editor server |
| 5.2 (Aug 2023) | `using` declarations (resource management), named tuple members improvements |
| 5.3 (Nov 2023) | Import attributes (`with`), `--module preserve`, resolution-mode imports |
| 5.4 (Mar 2024) | Preserved narrowing in closures/globals, `--noUncheckedSideEffectImports` |
| 5.5 (Jun 2024) | Inferred type predicates, `import` attributes typing, `--erasableSyntaxOnly` (later) groundwork |
| 5.6 (Sep 2024) | Iterator helper types, `--noUncheckedSideEffectImports` default-on in new init, checking improvements |
| 5.7 (Nov 2024) | Path remapping refinements, unused-alias checking, `--module nodenext` fixes |

Always pin `typescript` in `devDependencies` and commit the lockfile;
compiler minor versions change strictness edge cases.

## 25) Command Appendix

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

## 26) Official Resources

- Handbook: https://www.typescriptlang.org/docs/handbook
- Reference (compiler options): https://www.typescriptlang.org/tsconfig
- Playground: https://www.typescriptlang.org/playground
- Release notes: https://www.typescriptlang.org/docs/handbook/release-notes/overview.html
- `lib.dom` / `lib.es*` sources ship with the `typescript` package
  (`node_modules/typescript/lib/`).
- DefinitelyTyped (`@types/*`): https://github.com/DefinitelyTyped/DefinitelyTyped
- Node types: https://github.com/DefinitelyTyped/DefinitelyTyped/tree/master/types/node
- tsx runner docs: https://tsx.is
- Vitest: https://vitest.dev
- typescript-eslint: https://typescript-eslint.io


