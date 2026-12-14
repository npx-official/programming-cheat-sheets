# Programming Cheat Sheets

In-depth, bilingual reference sheets for programming languages and everyday symbols. Every sheet is self-contained, example-driven, and covers the whole language surface: syntax, types, memory, standard library, tooling, testing, security, pitfalls, and a command appendix.

**English (main)** · **[العربية](README.ar.md)**

[License: MIT](LICENSE)

---

## Contents

### Systems & Performance

| Sheet | English | العربية |
|---|---|---|
| **C** — types, pointers, memory, preprocessor, POSIX, tooling, debugging | [en/c.md](en/c.md) | [ar/c.md](ar/c.md) |
| **C++** — RAII, move semantics, templates/concepts, STL, ranges, concurrency, CMake | [en/cpp.md](en/cpp.md) | [ar/cpp.md](ar/cpp.md) |
| **Rust** — ownership, lifetimes, traits, smart pointers, async, unsafe, Cargo | [en/rust.md](en/rust.md) | [ar/rust.md](ar/rust.md) |
| **Go** — slices, interfaces, errors, goroutines, channels, testing, modules | [en/go.md](en/go.md) | [ar/go.md](ar/go.md) |
| **Assembly x86-64** — registers, instructions, SysV ABI, syscalls, ELF, analysis | [en/assembly-x86-64.md](en/assembly-x86-64.md) | [ar/assembly-x86-64.md](ar/assembly-x86-64.md) |

### Web & Databases

| Sheet | English | العربية |
|---|---|---|
| **JavaScript** — ES2023+, prototypes, async/event loop, DOM, Node.js, tooling | [en/javascript.md](en/javascript.md) | [ar/javascript.md](ar/javascript.md) |
| **TypeScript** — types, generics, utility types, narrowing, modules, tsconfig | [en/typescript.md](en/typescript.md) | [ar/typescript.md](ar/typescript.md) |
| **PHP** — types, OOP, errors, PDO, security, Composer, PHP 8 features | [en/php.md](en/php.md) | [ar/php.md](ar/php.md) |
| **SQL** — joins, CTEs, window functions, transactions, DDL/DML, indexing, security | [en/sql.md](en/sql.md) | [ar/sql.md](ar/sql.md) |

### Scripting & Automation

| Sheet | English | العربية |
|---|---|---|
| **Python** — data model, typing, generators, decorators, dataclasses, asyncio, packaging | [en/python.md](en/python.md) | [ar/python.md](ar/python.md) |
| **Ruby** — blocks, classes, modules, exceptions, gems, standard library | [en/ruby.md](en/ruby.md) | [ar/ruby.md](ar/ruby.md) |
| **Bash** — variables, arrays, quoting, conditionals, pipes, getopts, traps, scripting patterns | [en/bash.md](en/bash.md) | [ar/bash.md](ar/bash.md) |

### Enterprise

| Sheet | English | العربية |
|---|---|---|
| **Java** — collections, streams, records, exceptions, concurrency, Maven/Gradle | [en/java.md](en/java.md) | [ar/java.md](ar/java.md) |
| **C#** — properties, LINQ, async/await, collections, JSON, NuGet, .NET CLI | [en/csharp.md](en/csharp.md) | [ar/csharp.md](ar/csharp.md) |

### Reference

| Sheet | English | العربية |
|---|---|---|
| **Symbols** — operators, precedence, pointers, printf/f-strings, escapes, regex, math | [en/symbols.md](en/symbols.md) | [ar/symbols.md](ar/symbols.md) |

---

## What each sheet covers

1. Overview, install and toolchain
2. Program structure, comments, keywords
3. Types, literals, conversions, variables and scope
4. Operators and precedence
5. Strings, formatting, Unicode and regex
6. Collections and data structures
7. Control flow and pattern matching
8. Functions, closures and higher-order functions
9. Modules, packages and project layout
10. OOP (or the language's equivalent)
11. Generics, templates and constraints
12. Error handling
13. Memory model
14. Files, JSON/CSV and serialization
15. Concurrency and async
16. Networking
17. Date/time, math, random, hashing, env vars
18. Standard library tour
19. Testing, coverage and benchmarks
20. Build systems and package managers
21. Debugging, profiling and static analysis
22. Performance
23. Security
24. Idioms and style
25. Common pitfalls table
26. Version timeline and modern features
27. Command appendix
28. Official resources

## Conventions

- Code comments and identifiers are in English in both languages; prose is translated in full.
- Target versions: C17, C++20, Python 3.12+, JavaScript ES2023+, TypeScript 5, Rust 2021/2024, Go 1.22+, Java 17/21, C# 12, PHP 8.2+, Ruby 3.2+, Bash 5+.
- Examples use no external libraries unless clearly marked as third-party.
- No secrets, credentials, or sensitive data in any sheet.
- Recent features are marked with the version that introduced them.

## Repository layout

```
programming-cheat-sheets/
├── README.md        # English main index (this file)
├── README.ar.md     # Arabic index
├── LICENSE          # MIT License
├── en/              # English sheets + folder index
└── ar/              # Arabic sheets + folder index
```

## Adding a language

1. Create `en/name.md` and its Arabic counterpart `ar/name.md` with the same filename.
2. Follow the coverage list above and keep code comments in English.
3. Add rows to `README.md`, `README.ar.md`, `en/README.md` and `ar/README.md`.

## License

Released under the [MIT License](LICENSE).
