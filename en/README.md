# English Cheat Sheets

Quick reference sheets for programming languages and everyday symbols.

[→ العربية](../README.ar.md) · [Arabic folder index](../ar/README.md) · [Main index](../README.md)

## Systems & Performance

| File | Contents |
|---|---|
| [c.md](c.md) | C17: types, pointers, memory (`malloc/free`), strings, structs, files, gcc/ASan/gdb |
| [cpp.md](cpp.md) | C++20: RAII, smart pointers, containers, algorithms, lambdas, templates/concepts, ranges, threads |
| [rust.md](rust.md) | Rust: ownership & borrowing, lifetimes, `Option`/`Result`, traits, Cargo, concurrency |
| [go.md](go.md) | Go: slices and maps, interfaces, errors, concurrency (goroutines/channels), tests |
| [assembly-x86-64.md](assembly-x86-64.md) | Assembly x86-64: registers, instructions, SysV ABI, syscalls, Intel vs AT&T, analysis tools |

## Web & Databases

| File | Contents |
|---|---|
| [javascript.md](javascript.md) | JavaScript ES2023+: types, arrays, objects, classes, promises/async, DOM |
| [typescript.md](typescript.md) | TypeScript 5: types, interfaces, generics, utility types, narrowing, tsconfig |
| [php.md](php.md) | PHP 8.2+: types, arrays, classes, errors, PDO/prepared statements, Composer |
| [sql.md](sql.md) | SQL (PostgreSQL/MySQL): SELECT, joins, CTEs, window functions, DML/DDL, indexes, security |

## Scripting & Automation

| File | Contents |
|---|---|
| [python.md](python.md) | Python 3.11+: venv, types, f-strings, slicing, comprehensions, decorators, dataclasses, pathlib |
| [ruby.md](ruby.md) | Ruby 3.2+: types, blocks, classes and modules, exceptions, Gemfile |
| [bash.md](bash.md) | Bash 5+: variables and arrays, quoting, conditionals, loops, pipes, getopts, traps |

## Enterprise

| File | Contents |
|---|---|
| [java.md](java.md) | Java 17/21: types, collections, streams, classes/records, exceptions, threads, Maven |
| [csharp.md](csharp.md) | C# 12 / .NET 8: types, properties, LINQ, async/await, files and JSON, dotnet CLI |

## Reference

| File | Contents |
|---|---|
| [symbols.md](symbols.md) | Symbols: operators across languages, precedence, pointers, printf/f-strings, escapes, math notation |

## Adding a language

1. Create `name.md` in this folder (and its Arabic translation in `../ar/name.md`).
2. Start with a types table, then basic syntax, then common mistakes.
3. Add a row to `../README.md` and to this index.
