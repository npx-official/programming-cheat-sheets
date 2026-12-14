# Python — Cheat Sheet

> Python 3.12 / 3.13 · language, standard library, testing, packaging and security in one file.

## 1) Overview

| Aspect | Detail |
|---|---|
| Paradigm | Multi-paradigm: imperative, object-oriented, functional |
| Typing | Dynamic and strong; annotations are optional and not enforced at runtime |
| Execution | CPython compiles source to bytecode, then runs it on a stack VM |
| Memory | Reference counting plus a cycle-collecting GC; no manual `free` |
| Versions | 3.12 (Oct 2023), 3.13 (Oct 2024); Python 2 reached EOL in 2020 |
| Typical uses | Scripting, web/API backends, data and ML, automation, tooling |

```python
import sys
sys.version_info      # sys.version_info(major=3, minor=13, ...)
sys.platform          # 'linux', 'darwin', 'win32'
sys.executable        # absolute path of the running interpreter
```

> CPython is the reference implementation; PyPy (JIT), MicroPython and GraalPy are alternatives with the same core semantics.

## 2) Install and toolchain

```bash
pyenv install 3.13.1 && pyenv global 3.13.1   # or: uv python install 3.13
python3 --version
python3                    # REPL; exit with Ctrl-D
python3 -c "print('hi')"   # one-liner
python3 script.py          # run a file
python3 -m module          # run a module as __main__
```

```bash
python3 -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
python -m pip install -U pip
pip install requests                 # runtime dependency
pip install -e ".[dev]"              # editable install with extras
pip freeze > requirements.txt
pip install -r requirements.txt
pip list --outdated && pip check
deactivate
```

| Tool | Role | Command |
|---|---|---|
| `venv` | stdlib virtual environment | `python -m venv .venv` |
| `pip` | installer from PyPI | `pip install pkg` |
| `pipx` | isolated CLI apps | `pipx install ruff` |
| `uv` | fast resolver, env and Python manager | `uv add requests`, `uv run pytest` |
| `poetry` | dependency and packaging workflow | `poetry add requests` |

```bash
uv init demo && cd demo && uv add requests && uv run python main.py
poetry new demo && cd demo && poetry add requests && poetry run python main.py
ruff check . --fix && ruff format .   # lint + format
black . && isort .                    # alternative formatter + import order
mypy src && pyright                   # static type checking
pytest -q                             # tests
```

## 3) Program structure, comments, identifiers

```python
#!/usr/bin/env python3
"""Module docstring."""

from __future__ import annotations   # postpone annotation evaluation (3.7+)

import sys

DEBUG = False


def main(argv: list[str]) -> int:
    print(f"args={argv}")
    return 0


if __name__ == "__main__":
    raise SystemExit(main(sys.argv[1:]))
```

```python
# Single-line comment.
x = 1  # trailing comment

def f() -> None:
    """Docstring, available as f.__doc__."""
    ...
```

| Item | Rule |
|---|---|
| Identifiers | Letters, digits, `_`; no leading digit; Unicode letters allowed |
| Case | `snake_case` functions/vars, `PascalCase` classes, `UPPER_CASE` constants |
| Private | `_x` is a convention; `__x` inside a class is name-mangled |
| Statements | Newline-terminated; `\` continues; 4-space indentation defines blocks |

Keywords: `False None True and as assert async await break class continue def del elif else except finally for from global if import in is lambda nonlocal not or pass raise return try while with yield`. Soft keywords: `match case type _`.

## 4) Types and literals

| Type | Literal / constructor | Notes |
|---|---|---|
| `int` | `42`, `0b1010`, `0o17`, `0xFF`, `1_000_000` | Arbitrary precision, no overflow |
| `float` | `3.14`, `1e-9`, `float("inf")` | IEEE-754 double, ~15–17 significant digits |
| `bool` | `True`, `False` | Subclass of `int`; `True + True == 2` |
| `complex` | `3 + 4j` | `.real`, `.imag`, `abs()` |
| `Decimal` | `Decimal("0.1")` | Exact decimal arithmetic, configurable context |
| `Fraction` | `Fraction(1, 3)` | Exact rational arithmetic |
| `str` | `"text"`, `"""block"""` | Immutable sequence of Unicode code points |
| `bytes` / `bytearray` | `b"raw"`, `bytearray(b"abc")` | Immutable / mutable byte sequences |
| `memoryview` | `memoryview(b"abc")` | Zero-copy view over a buffer |
| `NoneType` / `ellipsis` | `None`, `...` | Singletons; test with `is` |

```python
n = 10 ** 100                 # arbitrary precision
0b1010, 0o17, 0xFF            # (10, 15, 255)
3.14, 1e-9, float("inf"), float("nan")
True + True                   # 2
bool(0), bool(""), bool([])   # (False, False, False)

z = 3 + 4j
z.real, z.imag, abs(z)        # (3.0, 4.0, 5.0)

from decimal import Decimal, getcontext
getcontext().prec = 28
Decimal("0.1") + Decimal("0.2")   # Decimal('0.3')

from fractions import Fraction
Fraction(1, 3) + Fraction(1, 6)   # Fraction(1, 2)

b = b"raw\x00bytes"           # bytes, immutable
ba = bytearray(b"abc"); ba[0] = 65    # bytearray(b'Abc')
mv = memoryview(b)            # zero-copy view
b.decode("utf-8"); "h\u00e9".encode("utf-8")   # b'h\xc3\xa9'
None is None                  # True
... is Ellipsis               # True
```

> `Decimal("0.1")` is exact; `Decimal(0.1)` captures the binary float error. Build decimals from strings when exactness matters.

```python
int("42"), float("3.5"), str(42), bool("x")
int("ff", 16)                 # 255
int(3.99), round(3.99)        # 3, 4  (int truncates toward zero)
chr(65), ord("A")             # ('A', 65)
list("abc")                   # ['a', 'b', 'c']
dict([("a", 1)])              # {'a': 1}
type(x) is int                # exact type
isinstance(x, (int, float))   # includes subclasses (bool counts as int)
callable(len), hasattr(s, "upper")
```

## 5) Variables, scope, lifetime, mutability

```python
a = b = 0                     # both names bound to the same int object
x, y = 1, 2                   # unpacking
first, *rest = [1, 2, 3]      # first=1, rest=[2, 3]
name = "night"; name = "day"  # rebinding, not mutation
```

| Scope | Created by | LEGB order |
|---|---|---|
| Local | Assignment inside a function | 1 |
| Enclosing | Enclosing `def` | 2 |
| Global | Module level | 3 |
| Built-in | `builtins` module | 4 |

```python
count = 0

def bump() -> None:
    global count            # rebind module-level name
    count += 1

def outer() -> None:
    total = 0
    def inner() -> None:
        nonlocal total      # rebind enclosing-function name
        total += 1
    inner()

x = [1, 2]; y = x       # alias: same list object
y.append(3)
print(x)                # [1, 2, 3]
del x                   # removes the name; object survives while referenced
```

- Assignment binds a name to an object; it never copies implicitly.
- Constants are a convention (`UPPER_CASE`); the language does not enforce them.
- Small ints (`-5..256`) and some strings are interned; identity is an implementation detail.

## 6) Operators and precedence

```python
7 / 2        # 3.5   true division
7 // 2       # 3     floor division
-7 // 2      # -4    floors toward negative infinity
-7 % 3       # 2     result has the divisor's sign
divmod(7, 3) # (2, 1)
2 ** 10      # 1024  right-associative: 2 ** 3 ** 2 == 512

1 < x <= 10          # chained comparison
"a" in "cat"         # membership
x is None            # identity, not equality
not flag and (a or b)

n = 10
n += 1; n -= 2; n *= 3; n //= 2; n **= 2; n %= 7
flags |= 0b0100      # in-place bitwise or
a & b, a | b, a ^ b, ~a, a << 2, a >> 1

label = "even" if n % 2 == 0 else "odd"    # conditional expression
if (size := len(items)) > 10:              # walrus, 3.8+
    print(size)
```

| Level | Operators (highest first) |
|---|---|
| 1 | `(expr)`, `[expr]`, `{k: v}`, `f(...)`, `obj.attr`, `obj[i]` |
| 2 | `await`, `**` |
| 3 | `+x`, `-x`, `~x` (unary) |
| 4 | `*`, `@`, `/`, `//`, `%` |
| 5 | `+`, `-` |
| 6 | `<<`, `>>` |
| 7 | `&` |
| 8 | `^` |
| 9 | `\|` |
| 10 | `in`, `not in`, `is`, `is not`, `<`, `<=`, `>`, `>=`, `!=`, `==` |
| 11 | `not x` |
| 12 | `and` |
| 13 | `or` |
| 14 | `:=` |
| 15 | `lambda` |
| 16 | `x if c else y` |

> Comparisons chain and short-circuit: `a < b < c` evaluates `b` once. `and`/`or` return an operand, not a bool: `0 or "x"` is `"x"`.

## 7) Strings and text

```python
s = "Night Pulse"
s2 = 'single quotes'
s3 = """multi
line"""
s4 = r"C:\new\table"          # raw: backslashes literal
s5 = b"bytes"                 # bytes, not str

len(s)            # 11
s[0], s[-1]       # ('N', 'e')
s[0:5], s[6:]     # ('Night', 'Pulse')
s[::-1]           # reversed
s[::2]            # every second character
```

| Method | Example | Result |
|---|---|---|
| `upper` / `lower` | `"aB".upper()` | `'AB'` |
| `strip` / `lstrip` / `rstrip` | `" x ".strip()` | `'x'` |
| `split` / `rsplit` | `"a,b".split(",")` | `['a', 'b']` |
| `join` | `"-".join(["a", "b"])` | `'a-b'` |
| `replace` | `"aa".replace("a", "b", 1)` | `'ba'` |
| `find` / `index` | `"abc".find("z")` | `-1` / raises |
| `startswith` / `endswith` | `"file.py".endswith(".py")` | `True` |
| `count` | `"banana".count("a")` | `3` |
| `center` / `ljust` / `rjust` / `zfill` | `"42".zfill(5)` | `'00042'` |
| `isdigit` / `isalpha` / `isalnum` / `isspace` | `"123".isdigit()` | `True` |
| `removeprefix` / `removesuffix` | `"pre-x".removeprefix("pre-")` | `'x'` (3.9+) |
| `partition` | `"a=b".partition("=")` | `('a', '=', 'b')` |
| `casefold` | `"STRASSE".casefold()` | `'strasse'` |
| `encode` / `decode` | `"é".encode("utf-8")` | `b'\xc3\xa9'` |

```python
name, age, pi = "night", 30, 3.14159

f"hello {name}, age {age}"
f"{age:03d}"              # 030
f"{age:>5}"               # '   30'
f"{pi:.2f}"               # 3.14
f"{pi:10.3f}"             # '     3.142'
f"{1234567:,}"            # 1,234,567
f"{0.25:.1%}"             # 25.0%
f"{255:#x}"               # 0xff
f"{name!r}"               # "'night'"
f"{age=}"                 # 'age=30'  (debug form, 3.8+)
f"{pi:{5}.{2}f}"          # dynamic width/precision

"{0}-{1}-{0}".format("a", "b")     # 'a-b-a'
"%s has %d items, %.2f%%" % ("cart", 3, 12.5)
```

Format spec: `[[fill]align][sign][#][0][width][grouping][.precision][type]`, align `< > ^ =`, type `b c d e f g o s x %`. PEP 701 (3.12) allows the same quote type, backslashes and multi-line expressions inside f-strings.

```python
s = "naïve café"
len(s)                 # 10 code points
s.encode("utf-8")      # bytes
b"na\xc3\xafve".decode("utf-8")
b"\xff".decode("utf-8", errors="replace")   # strict, ignore, replace, backslashreplace
"\N{SNOWMAN}", "\u2603", "\U0001F600"
unicodedata.normalize("NFC", "e\u0301")     # 'é'
open("f.txt", encoding="utf-8")             # always be explicit
```

- `str` holds code points, not bytes; `len` counts code points, not grapheme clusters.
- `open()` defaults to the locale encoding — pass `encoding="utf-8"` everywhere.

## 8) Regex and textwrap

```python
import re

text = "Order 42 shipped 2024-05-01, order 7 pending."
re.search(r"order (\d+)", text, re.I)        # first match or None
re.findall(r"\d+", text)                     # ['42', '2024', '05', '01', '7']
re.finditer(r"\d+", text)                    # iterator of Match
re.sub(r"\s+", " ", text)
re.sub(r"(\w+)@(\w+)", r"\2:\1", "me@site")  # backreferences
re.split(r"[,;]\s*", "a, b; c")              # ['a', 'b', 'c']
re.fullmatch(r"[A-Z]{2}\d{4}", "AB1234")
re.escape("a.b?")                            # escape metacharacters

m = re.search(r"(?P<year>\d{4})-(?P<month>\d{2})", text)
m.group(0), m.group("year"), m.groups(), m.groupdict()
m.start(), m.end(), m.span()

pattern = re.compile(r"^ERROR\s+(?P<msg>.+)$", re.MULTILINE)
pattern.findall(log_text)
```

| Element | Meaning |
|---|---|
| `.` | Any char except newline (`re.S` makes it any) |
| `^ $` | Line/string anchors (`re.M` for per-line) |
| `* + ? {m,n}` | Greedy repetition; append `?` for lazy |
| `[...]`, `[^...]` | Character class / negation |
| `\d \w \s \b` | Digit, word char, whitespace, word boundary |
| `(...)`, `(?:...)` | Capturing / non-capturing group |
| `(?P<name>...)` | Named group |
| `(?=...)`, `(?!...)` | Lookahead; `(?<=...)`, `(?<!...)` lookbehind |
| `A\|B`, `\1` | Alternation, backreference |

Flags: `re.I` ignore case, `re.M` multiline, `re.S` dot-all, `re.X` verbose, `re.A` ASCII classes.

```python
import textwrap

textwrap.wrap("long text " * 10, width=40)     # list of lines
textwrap.fill("long text " * 10, width=40)     # single string
textwrap.shorten("one two three four", width=15, placeholder="...")
textwrap.dedent("""
    line one
""")
textwrap.indent("a\nb", "> ")
```

> Patterns are cached, but compile once in hot loops. Never build a pattern from untrusted input without `re.escape` — regex denial of service is real.

## 9) Collections and data structures

```python
# list: ordered, mutable, heterogeneous
xs = [3, 1, 2]
xs.append(4); xs.extend([5, 6]); xs.insert(0, 0)
xs.pop(); xs.pop(0); xs.remove(1); xs.index(2); xs.count(2)
xs.sort(); xs.sort(key=abs, reverse=True); xs.reverse()
xs.copy(); xs.clear()

# tuple: ordered, immutable, hashable if elements are
point = (3, 4); x, y = point
single = (1,); empty = ()
hash((1, 2))                  # usable as dict key

# dict: insertion-ordered (guaranteed since 3.7)
d = {"a": 1, "b": 2}; d["c"] = 3
d.get("z", 0)                 # 0, no exception
d.setdefault("a", 9)          # 1, does not overwrite
d.update({"d": 4}); d.pop("d"); d.popitem()
d | {"e": 5}                  # merge, new dict (3.9+)
d |= {"e": 5}                 # in-place merge (3.9+)
del d["a"]; "a" in d; len(d)

# set / frozenset: unique, O(1) membership
a = {1, 2, 3}; b = frozenset({3, 4})
a | b; a & b; a - b; a ^ b; a <= {1, 2, 3, 4}
a.add(4); a.discard(9); a.remove(1)
```

```python
squares = [n * n for n in range(10) if n % 2 == 0]
mapping = {k: v * 2 for k, v in d.items()}
unique = {n % 3 for n in range(10)}
gen = (n * n for n in range(10))         # lazy generator
matrix = [[0] * 3 for _ in range(3)]     # independent rows
```

> `[[0] * 3] * 3` creates three references to one list — mutate one row and all change.

```python
sorted([3, 1, 2])                        # new list
sorted(words, key=str.lower)
sorted(people, key=lambda p: (p.age, p.name))
sorted(people, key=operator.attrgetter("age"))
sorted(xs, reverse=True)                 # stable: equal keys keep input order
xs.sort(key=functools.cmp_to_key(compare))
min(xs), max(xs), sum(xs), any(xs), all(xs)

import heapq
h = [5, 1, 3]; heapq.heapify(h)      # min-heap in place, O(n)
heapq.heappush(h, 0); heapq.heappop(h)
heapq.nlargest(2, h); heapq.nsmallest(2, h)
heapq.merge(sorted_a, sorted_b)      # lazy merge
heapq.heappush(h, -value)            # max-heap via negation

import bisect
xs = [1, 3, 5, 7]
bisect.bisect_left(xs, 5)            # 2  (first index >= 5)
bisect.bisect_right(xs, 5)           # 3  (first index > 5)
bisect.insort(xs, 4)                 # insert keeping order, O(n)
```

```python
from collections import Counter, ChainMap, OrderedDict, defaultdict, deque, namedtuple

Counter("hello").most_common(2)      # [('l', 2), ('h', 1)]
Counter(a=1) + Counter(a=2)          # combine counts
Counter("hello").total()             # 5 (3.10+)

dd = defaultdict(list); dd["k"].append(1)    # missing key creates []
dq = deque([1, 2, 3], maxlen=3)
dq.appendleft(0); dq.pop(); dq.rotate(1); dq.popleft()

Point = namedtuple("Point", ["x", "y"])
p = Point(1, 2); p.x; p._replace(x=5); p._asdict()

od = OrderedDict(); od["a"] = 1; od.move_to_end("a")
cm = ChainMap({"a": 1}, {"b": 2})    # layered lookup

from array import array
a = array("i", [1, 2, 3])   # typecodes: b B h H i I l L q Q f d
```

| Operation | list | dict / set | deque |
|---|---|---|---|
| Index / key access | O(1) | O(1) avg | O(n) middle |
| Append / push | O(1) amortized | O(1) avg | O(1) both ends |
| Insert / delete front | O(n) | — | O(1) |
| Membership `in` | O(n) | O(1) avg | O(n) |
| Sort | O(n log n) | — | — |

> `list` for ordered sequences, `dict` for lookup, `set` for membership/dedup, `deque` for queues, `heapq` for priority, `array`/NumPy for numeric bulk data.

## 10) Control flow and pattern matching

```python
if score >= 90:
    grade = "A"
elif score >= 75:
    grade = "B"
else:
    grade = "C"

while queue:
    item = queue.pop()
    if item is None:
        break
else:
    print("loop ended without break")     # while/for else runs if no break

for i in range(0, 10, 2):                 # 0 2 4 6 8
    if i == 4:
        continue
    if i == 8:
        break

for i, item in enumerate(items, start=1):
    print(i, item)
for a, b in zip(xs, ys, strict=True):      # strict: 3.10+, raises on length mismatch
    ...
for key in sorted(d): ...
range(5)          # 0..4
range(2, 5)       # 2..4
range(0, 10, 3)   # 0, 3, 6, 9
```

```python
def handle(event: dict) -> str:
    match event:
        case {"type": "click", "pos": (x, y)} if x > 0 and y > 0:
            return f"click {x},{y}"
        case {"type": "key", "code": str(code)}:
            return f"key {code}"
        case [first, *rest]:
            return f"list starting {first}, {len(rest)} more"
        case Point(x=0, y=0):
            return "origin"
        case Color.RED | Color.GREEN:
            return "warm"
        case _:
            return "unknown"
```

| Pattern | Example | Matches |
|---|---|---|
| Literal | `case 0:` | equality |
| Capture | `case x:` | anything, binds `x` |
| Wildcard | `case _:` | anything, binds nothing |
| Value | `case Color.RED:` | dotted name equality |
| OR | `case 1 \| 2:` | either alternative |
| Sequence | `case [a, b, *rest]:` | list/tuple/str shape |
| Mapping | `case {"k": v, **rest}:` | dict with key `k` |
| Class | `case Point(x=0):` | instance + attributes |
| Guard | `case x if x > 0:` | pattern plus condition |
| `as` | `case [x] as one:` | bind the whole value |

> A bare name in a pattern captures — it does not compare. Use a dotted name or a guard for equality. The subject is evaluated once.

## 11) Functions and decorators

```python
def add(a: int, b: int = 0) -> int:
    """Return a + b."""
    return a + b

def connect(host, /, port=5432, *, timeout=5.0, retries=3):
    # host positional-only, port positional-or-keyword,
    # timeout and retries keyword-only
    ...

def collect(*args: int, **kwargs: str) -> tuple[tuple[int, ...], dict[str, str]]:
    return args, kwargs

add(1, 2); add(b=2, a=1)
connect("db", 5433, timeout=1.0)
collect(1, 2, mode="fast")
```

| Form | Meaning |
|---|---|
| `def f(a, b=1)` | Defaults evaluated once, at definition time |
| `def f(a, /)` | Positional-only (3.8+) |
| `def f(*, a)` | Keyword-only |
| `def f(*args)` | Extra positionals as a tuple |
| `def f(**kwargs)` | Extra keywords as a dict |
| `f(*xs, **kw)` | Unpack at the call site |

```python
def bad(item, acc=[]):        # BUG: shared across calls
    acc.append(item)
    return acc

def good(item, acc=None):
    if acc is None:
        acc = []
    acc.append(item)
    return acc

def counter():
    n = 0
    def inc() -> int:
        nonlocal n
        n += 1
        return n
    return inc

c = counter(); c(), c()       # (1, 2)

funcs = [lambda: i for i in range(3)]
[f() for f in funcs]          # [2, 2, 2] — late binding
funcs = [lambda i=i: i for i in range(3)]
[f() for f in funcs]          # [0, 1, 2] — bind at definition
```

```python
from functools import cache, lru_cache, partial, reduce, singledispatch

list(map(str.upper, ["a", "b"]))
list(filter(None, [0, 1, "", "x"]))
reduce(lambda acc, x: acc + x, [1, 2, 3], 0)

@lru_cache(maxsize=128)       # memoize; args must be hashable
def fib(n: int) -> int:
    return n if n < 2 else fib(n - 1) + fib(n - 2)

@cache                        # unbounded, 3.9+
def expensive(x: int) -> int: ...

add10 = partial(add, 10); add10(5)    # 15

@singledispatch
def render(value):
    return str(value)

@render.register
def _(value: int):
    return f"int:{value}"
```

```python
import functools, time

def timed(fn):
    @functools.wraps(fn)                  # keeps __name__, __doc__, __wrapped__
    def wrapper(*args, **kwargs):
        t0 = time.perf_counter()
        try:
            return fn(*args, **kwargs)
        finally:
            print(f"{fn.__name__}: {time.perf_counter() - t0:.3f}s")
    return wrapper

@timed
def fetch(url: str) -> bytes: ...
```

> Order matters: the decorator closest to the function wraps first. `@functools.wraps` is not optional — without it introspection, docs and frameworks break.

## 12) Type hints in depth

```python
from typing import (
    Annotated, Callable, ClassVar, Final, Generic, Literal, Optional,
    Protocol, Self, TypedDict, TypeVar, cast, get_args, get_origin,
    get_type_hints, runtime_checkable,
)

def parse(raw: str | bytes, *, strict: bool = False) -> dict[str, int]: ...
def find(name: str) -> int | None: ...      # PEP 604, 3.10+
MaybeInt = Optional[int]                    # same as int | None
Handler = Callable[[str], None]

class Repo(Protocol):                       # structural typing
    def get(self, key: str) -> str: ...

@runtime_checkable
class Closeable(Protocol):
    def close(self) -> None: ...

class Movie(TypedDict):
    title: str
    year: int

Mode = Literal["r", "w", "a"]

T = TypeVar("T")
N = TypeVar("N", int, float)                # constrained

class Box(Generic[T]):
    def __init__(self, item: T) -> None:
        self.item = item

class Base:
    kind: ClassVar[str] = "base"            # class attribute, not per-instance
    id: Final[int] = 0                      # cannot be reassigned

type Point = tuple[float, float]            # 3.12+ type alias statement
```

| Construct | Use |
|---|---|
| `list[int]`, `dict[str, int]` | Built-in generics (3.9+) |
| `X \| Y` | Union (3.10+); works in `isinstance` |
| `Optional[X]` | `X \| None` |
| `Protocol` | Duck-typed interface, no inheritance |
| `TypedDict` | Dict with fixed string keys |
| `Literal[...]` | Exact allowed values |
| `Generic[T]` / `TypeVar` | Parametric classes/functions |
| `Annotated[T, meta]` | Attach metadata (validators, units) |
| `Self` | Return type of the class (3.11+) |

```python
get_type_hints(parse)              # {'raw': str | bytes, ...}
get_origin(list[int])              # list
get_args(dict[str, int])           # (str, int)
isinstance(3, int | str)           # True, 3.10+
```

> Annotations are evaluated at definition time unless `from __future__ import annotations` is used. They are documentation plus tool input — nothing is enforced at runtime. Use `mypy` or `pyright` in CI.

## 13) Classes, inheritance, MRO

```python
class Account:
    bank = "NPX"                      # class variable, shared

    def __init__(self, owner: str, balance: float = 0.0) -> None:
        self.owner = owner            # instance variable
        self._balance = balance       # convention: protected
        self.__audit = []             # name-mangled to _Account__audit

    @property
    def balance(self) -> float:
        return self._balance

    @balance.setter
    def balance(self, value: float) -> None:
        if value < 0:
            raise ValueError("balance cannot be negative")
        self._balance = value

    def __repr__(self) -> str:
        return f"Account({self.owner!r}, {self._balance!r})"


class Savings(Account):
    def __init__(self, owner: str, rate: float = 0.01) -> None:
        super().__init__(owner)       # cooperative initialization
        self.rate = rate

    def deposit(self, amount: float) -> None:
        super().deposit(amount * (1 + self.rate))
```

```python
class A:
    def ping(self) -> str: return "A"

class B(A):
    def ping(self) -> str: return "B" + super().ping()

class C(A):
    def ping(self) -> str: return "C" + super().ping()

class D(B, C):
    pass

D().ping()        # 'BCA'
D.__mro__         # (D, B, C, A, object)
```

- Python uses C3 linearization; `Cls.__mro__` shows the resolution order.
- `super()` starts after the current class in the MRO, enabling cooperative multiple inheritance.
- Prefer composition over deep hierarchies; call `super().__init__()` in every `__init__`.

```python
class User:
    def __init__(self, name: str) -> None:
        self.name = name

    @classmethod
    def from_csv(cls, line: str) -> "User":       # receives the class
        return cls(line.split(",")[0].strip())

    @staticmethod
    def valid_name(name: str) -> bool:            # no self/cls
        return bool(name) and name.isidentifier()

    @property
    def display(self) -> str:                     # computed attribute
        return self.name.title()

    @display.setter
    def display(self, value: str) -> None:
        self.name = value.strip()
```

`functools.cached_property` (3.8+) caches a computed value on the instance.

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self) -> float: ...

    def describe(self) -> str:
        return f"{type(self).__name__}: {self.area():.2f}"

class Circle(Shape):
    def __init__(self, r: float) -> None: self.r = r
    def area(self) -> float: return 3.14159 * self.r ** 2

# Shape() -> TypeError: can't instantiate abstract class
```

`collections.abc` provides ready interfaces: `Iterable`, `Sequence`, `Mapping`, `MutableMapping`, `Set`, `Callable`, `Hashable`.

```python
from dataclasses import asdict, dataclass, field, replace

@dataclass(frozen=True, slots=True, order=True)
class Point:
    x: float
    y: float
    tags: tuple[str, ...] = ()
    meta: dict[str, str] = field(default_factory=dict, compare=False)

@dataclass
class Job:
    name: str
    retries: int = 3

    def __post_init__(self) -> None:
        if self.retries < 0:
            raise ValueError("retries must be >= 0")

p = Point(1, 2)
asdict(p)                 # nested dict
replace(p, x=5)           # copy with changes
hash(Point(1, 2))         # frozen + eq -> hashable
```

| Option | Effect |
|---|---|
| `frozen=True` | Immutable, hashable, `__setattr__` raises |
| `slots=True` | `__slots__` generated, less memory (3.10+) |
| `order=True` | Generates `<`, `<=`, `>`, `>=` |
| `kw_only=True` | All fields keyword-only (3.10+) |
| `field(default_factory=...)` | Per-instance mutable default |
| `field(compare=False)` | Exclude from `__eq__` |
| `InitVar[...]` | Init-only argument for `__post_init__` |

> Third-party `attrs` (`@attrs.define`) adds validators, converters and slots by default. The stdlib `dataclasses` module covers most needs.

```python
from enum import Enum, Flag, IntEnum, StrEnum, auto, unique

@unique
class Color(Enum):
    RED = auto()
    GREEN = auto()
    BLUE = auto()

Color.RED.name, Color.RED.value      # ('RED', 1)
list(Color); Color(1) is Color.RED

class Level(IntEnum):
    LOW = 1
    HIGH = 2

class Perm(Flag):
    READ = auto()
    WRITE = auto()
    EXEC = auto()

Perm.READ | Perm.WRITE               # combined flag
```

`StrEnum` is 3.11+ and compares equal to its string value.

```python
class Pixel:
    __slots__ = ("x", "y")

    def __init__(self, x: int, y: int) -> None:
        self.x = x
        self.y = y

# No __dict__: lower memory, faster attributes,
# but no dynamic attributes.
```

## 14) Data model and dunder methods

| Method | Triggered by |
|---|---|
| `__new__` | Instance creation, before `__init__` |
| `__init__` | `Cls(...)` after allocation |
| `__repr__` | `repr()`, REPL, debugging |
| `__str__` | `str()`, `print()`, falls back to `__repr__` |
| `__format__` | `f"{obj:spec}"`, `format()` |
| `__eq__` / `__hash__` | `==`; `hash()` and dict/set keys |
| `__lt__ __le__ __gt__ __ge__` | Ordering; `@functools.total_ordering` fills gaps |
| `__len__` / `__bool__` | `len()`, truthiness |
| `__iter__` / `__next__` | `for`, `iter()`, `next()` |
| `__getitem__` / `__setitem__` / `__delitem__` | `obj[key]` |
| `__contains__` | `x in obj` |
| `__enter__` / `__exit__` | `with obj:` |
| `__call__` | `obj(...)` |
| `__add__` / `__radd__` / `__iadd__` | `+`, reflected, `+=` |
| `__getattr__` / `__getattribute__` | Missing attribute / every access |
| `__setattr__` / `__delattr__` | Attribute assignment/deletion |
| `__del__` | Finalization — do not rely on it |
| `__init_subclass__` | Subclass creation hook |
| `__post_init__` | Dataclass hook after `__init__` |

```python
class Vector:
    __slots__ = ("x", "y")

    def __init__(self, x: float, y: float) -> None:
        self.x, self.y = x, y

    def __repr__(self) -> str:
        return f"Vector({self.x!r}, {self.y!r})"

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Vector):
            return NotImplemented
        return (self.x, self.y) == (other.x, other.y)

    def __hash__(self) -> int:
        return hash((self.x, self.y))

    def __add__(self, other: "Vector") -> "Vector":
        return Vector(self.x + other.x, self.y + other.y)

    def __len__(self) -> int: return 2

    def __iter__(self):
        yield self.x
        yield self.y

    def __getitem__(self, i: int) -> float:
        return (self.x, self.y)[i]

    def __call__(self, scale: float) -> "Vector":
        return Vector(self.x * scale, self.y * scale)
```

- Return `NotImplemented` (not `False`) from binary dunders when the other type is unsupported.
- Defining `__eq__` sets `__hash__ = None`; restore it explicitly when the object is immutable.
- `__repr__` should be unambiguous and, ideally, valid Python.

## 15) Iterators, generators, itertools

```python
it = iter([1, 2, 3])
next(it), next(it), next(it)     # 1, 2, 3
next(it, "done")                 # 'done' instead of StopIteration

class Countdown:
    def __init__(self, n: int) -> None: self.n = n
    def __iter__(self): return self
    def __next__(self) -> int:
        if self.n <= 0:
            raise StopIteration
        self.n -= 1
        return self.n + 1

def fib(limit: int):
    a, b = 0, 1
    while a < limit:
        yield a                  # suspends and resumes here
        a, b = b, a + b

list(fib(20))                    # [0, 1, 1, 2, 3, 5, 8, 13]

def chain_all(*iterables):
    for it in iterables:
        yield from it            # delegate to a sub-iterator

gen = (n * n for n in range(5))  # generator expression, lazy
sum(n * n for n in range(1000))
```

```python
import itertools as it

it.chain([1, 2], [3])                 # 1 2 3
it.product("ab", "12")                # Cartesian product
it.combinations([1, 2, 3], 2)         # (1,2) (1,3) (2,3)
it.permutations([1, 2, 3], 2)         # ordered arrangements
it.groupby(sorted(rows, key=key), key=key)   # requires sorted input
it.islice(it.count(), 5)              # first 5
it.count(10, 2), it.cycle("ab"), it.repeat("x", 3)
it.accumulate([1, 2, 3])              # 1 3 6
it.pairwise([1, 2, 3])                # (1,2) (2,3)  3.10+
it.batched("abcdef", 2)               # 'ab' 'cd' 'ef'  3.12+
it.zip_longest([1], [2, 3], fillvalue=0)
```

```python
from contextlib import ExitStack, contextmanager, nullcontext, suppress

with suppress(FileNotFoundError):
    Path("missing").unlink()

with ExitStack() as stack:
    files = [stack.enter_context(open(p)) for p in paths]   # closed in reverse order
```

> `groupby` only groups adjacent equal keys — sort first. Generators are lazy; errors surface at consumption time.

## 16) Exceptions and context managers

```text
BaseException
├── SystemExit, KeyboardInterrupt, GeneratorExit
└── Exception
    ├── ArithmeticError: ZeroDivisionError, OverflowError
    ├── LookupError: IndexError, KeyError
    ├── ValueError, TypeError, AttributeError
    ├── NameError: UnboundLocalError
    ├── OSError: FileNotFoundError, PermissionError, TimeoutError
    ├── RuntimeError: RecursionError, NotImplementedError
    ├── StopIteration, ImportError: ModuleNotFoundError
    ├── UnicodeError: UnicodeDecodeError, UnicodeEncodeError
    └── AssertionError
```

```python
try:
    value = int(raw)
except ValueError as exc:
    print("bad number", exc)
except (KeyError, IndexError) as exc:
    print("lookup failed", exc)
except Exception:
    raise                             # last resort; log and re-raise
else:
    print("no exception:", value)     # runs only on success
finally:
    print("always runs")              # cleanup, even after return/raise

class ValidationError(Exception):
    def __init__(self, field: str, message: str) -> None:
        super().__init__(f"{field}: {message}")
        self.field = field

try:
    age = int(raw)
except ValueError as exc:
    raise ValidationError("age", "must be an integer") from exc   # chains __cause__

try:
    raise ExceptionGroup("batch", [ValueError("a"), TypeError("b")])
except* ValueError as eg:                 # 3.11+
    print(eg.exceptions)
except* TypeError as eg:
    print(eg.exceptions)
```

| Rule | Why |
|---|---|
| Catch the narrowest type | Broad handlers hide bugs |
| Never use bare `except:` | It also catches `KeyboardInterrupt` |
| Prefer EAFP over pre-checks | Pythonic and race-free |
| Chain with `raise ... from exc` | Preserves the cause |
| `except ... as e` unbinds `e` after the block | Store it if needed later |
| `assert` is for invariants, not input | Removed under `python -O` |

```python
from contextlib import contextmanager

class Transaction:
    def __init__(self, conn) -> None: self.conn = conn
    def __enter__(self):
        self.conn.execute("BEGIN")
        return self.conn
    def __exit__(self, exc_type, exc, tb) -> bool:
        self.conn.execute("COMMIT" if exc_type is None else "ROLLBACK")
        return False          # False: do not swallow the exception

@contextmanager
def timed(label: str):
    import time
    t0 = time.perf_counter()
    try:
        yield                 # body runs here
    finally:
        print(f"{label}: {time.perf_counter() - t0:.3f}s")
```

`__exit__` returning `True` suppresses the exception; `None`/`False` propagates it.

## 17) Modules, packages, packaging

```text
project/
├── pyproject.toml
├── src/myapp/
│   ├── __init__.py        # marks a regular package
│   ├── __main__.py        # python -m myapp
│   └── api/routes.py
└── tests/test_api.py
```

```python
# src/myapp/api/routes.py
from ..config import SETTINGS          # relative import within the package

def health() -> dict[str, str]:
    return {"status": "ok"}

# src/myapp/__init__.py
__all__ = ["main"]
__version__ = "1.0.0"
```

| Concept | Detail |
|---|---|
| Module | One `.py` file, imported once and cached in `sys.modules` |
| Package | Directory with `__init__.py` (or a namespace package, PEP 420) |
| `__name__` | `"__main__"` when run directly, module name when imported |
| Relative imports | `from .x import y`; only inside packages, run with `python -m` |
| Circular imports | Break them with local imports or a third module |

> `python src/myapp/api/routes.py` breaks relative imports. Run `python -m myapp.api.routes`, or install with `pip install -e .`.

```toml
# pyproject.toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "myapp"
version = "1.0.0"
requires-python = ">=3.10"
dependencies = ["requests>=2.31"]

[project.optional-dependencies]
dev = ["pytest", "ruff", "mypy"]

[project.scripts]
myapp = "myapp.__main__:main"

[tool.ruff]
line-length = 100
```

```bash
python -m build                 # dist/*.whl and dist/*.tar.gz
python -m twine check dist/* && python -m twine upload dist/*
pip install dist/myapp-1.0.0-py3-none-any.whl
pip install -e .                # editable install
```

| Artifact | Contents |
|---|---|
| sdist (`.tar.gz`) | Source tree plus metadata; built on install |
| wheel (`.whl`) | Prebuilt, installable without a compiler |
| `pyproject.toml` | Build backend, metadata, dependencies, tool config |
| Entry point | `[project.scripts]` creates a console command |

> Never commit `dist/`, `build/`, `*.egg-info/` or `.venv/`. Build in a clean environment to catch missing dependencies.

## 18) Memory model

```python
import copy, gc, sys, weakref

a = [1, 2, [3]]
b = a                  # alias, same object
c = a[:]               # shallow copy: inner list still shared
e = copy.deepcopy(a)   # recursive, independent

a is b                 # True
id(a) == id(b)         # True
c[2] is a[2]           # True  (shallow)
e[2] is a[2]           # False (deep)

sys.getrefcount(a)     # >= 2 (argument adds a temporary reference)
sys.getsizeof(a)       # bytes of the container, not its contents
gc.collect()           # force a cycle collection pass
gc.get_threshold()     # (700, 10, 10) default

obj = SomeObject()
r = weakref.ref(obj)   # does not keep the object alive
r() is obj             # True while alive
del obj
r()                    # None

class Cache:
    def __init__(self) -> None:
        self._items = weakref.WeakValueDictionary()
```

| Concept | Detail |
|---|---|
| Names | Bindings to objects, not memory boxes |
| Assignment | Never copies; creates a new reference |
| Reference counting | Frees immediately when the count hits zero |
| Cycle collector | Finds unreachable reference cycles |
| Interning | Small ints and some strings are shared |
| `__slots__` | Removes per-instance `__dict__`, saves memory |
| `weakref` | Reference that does not keep the object alive |

> `del x` deletes the name, not the object. Memory returns to the allocator when the last reference dies. `__del__` is not a destructor contract — use context managers for cleanup.

## 19) I/O and files

| Mode | Meaning |
|---|---|
| `"r"` | Read text (default), error if missing |
| `"w"` | Write text, truncate or create |
| `"a"` | Append, create if missing |
| `"x"` | Exclusive create, fail if exists |
| `"r+"` | Read/write, file must exist |
| `"rb"`, `"wb"` | Binary read/write |
| `"rt"`, `"wt"` | Explicit text mode |

```python
from pathlib import Path
import os

p = Path("/tmp") / "data" / "file.txt"
p.parent.mkdir(parents=True, exist_ok=True)
text = p.read_text(encoding="utf-8")
p.write_text("hello\n", encoding="utf-8")
data = p.read_bytes(); p.write_bytes(b"\x00\x01")

with p.open("r", encoding="utf-8", errors="strict", newline=None) as f:
    for line in f:                       # streams line by line
        print(line.rstrip("\n"))

with p.open("a", encoding="utf-8") as f:
    f.write("line\n")
    f.flush()
    os.fsync(f.fileno())                 # durable write

p.exists(), p.is_file(), p.is_dir(), p.is_symlink()
p.name, p.stem, p.suffix, p.parts, p.parent
p.stat().st_size, p.stat().st_mtime
p.resolve(), p.with_suffix(".json"), p.with_name("other.txt")
p.replace(target)                        # atomic on same filesystem
p.unlink(missing_ok=True); p.chmod(0o600)
list(Path(".").glob("*.py")); list(Path(".").rglob("**/*.py"))
Path(".").iterdir(); Path.walk(Path("."))   # walk is 3.12+
```

```python
import os.path, shutil, tempfile

os.path.join("a", "b")        # 'a/b'
os.path.basename(p), os.path.dirname(p)
os.path.splitext("x.tar.gz")  # ('x.tar', '.gz')

with tempfile.TemporaryDirectory() as td:
    tmp = Path(td) / "x.txt"
    tmp.write_text("hi", encoding="utf-8")

fd, name = tempfile.mkstemp(suffix=".log"); os.close(fd)
shutil.copy2(src, dst)                     # content + metadata
shutil.copytree(src, dst, dirs_exist_ok=True)
shutil.rmtree(path, ignore_errors=True)
shutil.move(src, dst); shutil.which("python3")
shutil.make_archive("backup", "zip", "data")
```

```python
import configparser, csv, json

with open("rows.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        print(row["name"], row["age"])

with open("rows.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "age"])
    writer.writeheader()
    writer.writerow({"name": "night", "age": 30})

with open("data.json", encoding="utf-8") as f:
    obj = json.load(f)
with open("data.json", "w", encoding="utf-8") as f:
    json.dump(obj, f, ensure_ascii=False, indent=2, default=str)

cfg = configparser.ConfigParser(interpolation=None)
cfg.read("app.ini", encoding="utf-8")
cfg["db"]["host"]; cfg.getint("db", "port")
```

> `csv` needs `newline=""` on both read and write, otherwise blank lines appear on Windows.

```python
import pickle, sqlite3, subprocess

# SECURITY: unpickling arbitrary data executes code. Never load untrusted pickles.
blob = pickle.dumps({"a": 1}, protocol=pickle.HIGHEST_PROTOCOL)

with sqlite3.connect("app.db") as con:          # commits/rolls back, does not close
    con.row_factory = sqlite3.Row
    con.execute("CREATE TABLE IF NOT EXISTS user (id INTEGER PRIMARY KEY, name TEXT)")
    con.execute("INSERT INTO user (name) VALUES (?)", ("night",))
    for row in con.execute("SELECT id, name FROM user"):
        print(row["id"], row["name"])
con.close()

cp = subprocess.run(
    ["git", "status", "--short"],
    check=True, text=True, capture_output=True, timeout=10,
)
print(cp.stdout)
```

> Always use `?` placeholders in SQL; string formatting into SQL is an injection vulnerability.

## 20) Dates, math, randomness, hashing, environment

```python
from datetime import date, datetime, timedelta, timezone
from zoneinfo import ZoneInfo

now = datetime.now(timezone.utc)             # aware, preferred
datetime(2024, 5, 1, 12, 30, tzinfo=timezone.utc)
now + timedelta(days=7, hours=2)
now.timestamp()                              # POSIX seconds
now.isoformat()
datetime.fromisoformat("2024-05-01T12:30:00+00:00")
now.strftime("%Y-%m-%d %H:%M:%S")
datetime.strptime("2024-05-01", "%Y-%m-%d")
now.astimezone(ZoneInfo("Europe/Berlin"))

import math
math.floor(2.9), math.ceil(2.1), math.trunc(-2.9)
math.isclose(0.1 + 0.2, 0.3, rel_tol=1e-9)
math.inf, math.nan, math.isnan(math.nan)
math.gcd(12, 18), math.lcm(4, 6)
math.prod([1, 2, 3]), math.factorial(5)
math.sqrt(2), math.log(100, 10), math.hypot(3, 4)
math.comb(5, 2), math.perm(5, 2)

import random, statistics
random.seed(42)                # reproducible, NOT cryptographic
random.random()                # [0.0, 1.0)
random.uniform(1, 2); random.randint(1, 6)
random.choice(["a", "b"]); random.shuffle(items)
random.choices(["a", "b"], weights=[3, 1], k=5)
random.sample(range(100), 5)
statistics.mean([1, 2, 3]), statistics.median([1, 2, 3])
statistics.stdev([1, 2, 3]), statistics.variance([1, 2, 3])
```

```python
import base64, hashlib, hmac, secrets, uuid

hashlib.sha256(b"data").hexdigest()
hashlib.file_digest(open("f.bin", "rb"), "sha256").hexdigest()   # 3.11+
hmac.new(b"key", b"msg", hashlib.sha256).hexdigest()
hmac.compare_digest(a, b)                  # constant-time comparison

secrets.token_hex(16); secrets.token_urlsafe(32)
secrets.randbelow(100); secrets.choice("abcdef")

base64.b64encode(b"data").decode("ascii")
base64.urlsafe_b64encode(b"\xfb\xff").decode()
b"data".hex(); bytes.fromhex("64617461")
uuid.uuid4(); uuid.uuid5(uuid.NAMESPACE_DNS, "example.com")

import os, sys
os.environ["APP_ENV"] = "prod"; os.getenv("APP_ENV", "dev")
sys.argv; sys.exit(0)                      # 0 ok, non-zero error
os.getpid(), os.getcwd(), os.chdir("/tmp")
```

## 21) Concurrency and async

> **GIL:** CPython runs one thread's bytecode at a time. Threads help with I/O; CPU-bound work needs processes. Python 3.13 ships an experimental free-threaded build (`python3.13t`, PEP 703) without the GIL.

```python
import threading

lock = threading.Lock()
counter = 0

def worker() -> None:
    global counter
    for _ in range(10_000):
        with lock:                 # RLock for re-entrant use
            counter += 1

threads = [threading.Thread(target=worker, daemon=True) for _ in range(4)]
for t in threads: t.start()
for t in threads: t.join()

import queue
q: queue.Queue[int] = queue.Queue(maxsize=100)
q.put(1); item = q.get(timeout=1); q.task_done(); q.join()
event = threading.Event(); event.set(); event.wait(timeout=1)
sem = threading.Semaphore(3); barrier = threading.Barrier(4)
```

```python
from multiprocessing import Pool
from concurrent.futures import ProcessPoolExecutor, ThreadPoolExecutor, as_completed

def square(x: int) -> int:
    return x * x

if __name__ == "__main__":     # required on Windows/macOS spawn
    with Pool(processes=4) as pool:
        print(pool.map(square, range(10)))

with ThreadPoolExecutor(max_workers=8) as ex:
    futures = [ex.submit(square, i) for i in range(10)]
    for fut in as_completed(futures):
        print(fut.result())

with ProcessPoolExecutor() as ex:
    print(list(ex.map(square, range(10))))
```

```python
import asyncio

async def fetch(i: int) -> int:
    await asyncio.sleep(0.1)
    return i * 2

async def main() -> None:
    async with asyncio.TaskGroup() as tg:      # 3.11+
        t1 = tg.create_task(fetch(1))
        t2 = tg.create_task(fetch(2))
    print(t1.result(), t2.result())

    results = await asyncio.gather(*(fetch(i) for i in range(3)))
    try:
        await asyncio.wait_for(fetch(1), timeout=1.0)
    except TimeoutError:
        print("timed out")

    async with asyncio.timeout(0.5):           # 3.11+
        await fetch(3)
    value = await asyncio.to_thread(sum, range(10))   # 3.9+

asyncio.run(main())

async def countdown(n: int):
    while n > 0:
        yield n                    # async generator
        await asyncio.sleep(0)
        n -= 1
```

| Tool | Best for |
|---|---|
| `threading` | Blocking I/O, small concurrency |
| `multiprocessing` | CPU-bound work, true parallelism |
| `concurrent.futures` | Uniform pool API for both |
| `asyncio` | Many concurrent network connections |
| `queue.Queue` / `asyncio.Queue` | Thread / coroutine handoff |

> Deadlock checklist: consistent lock order, timeouts, never block the event loop with `time.sleep` or CPU work (use `asyncio.to_thread`), never `await` while holding a `threading.Lock`.

## 22) Networking

```python
import socket

with socket.create_connection(("example.com", 80), timeout=5) as s:
    s.sendall(b"GET / HTTP/1.0\r\nHost: example.com\r\n\r\n")
    chunks = []
    while chunk := s.recv(4096):
        chunks.append(chunk)
    response = b"".join(chunks)

import http.client
conn = http.client.HTTPSConnection("example.com", timeout=5)
conn.request("GET", "/", headers={"User-Agent": "night/1.0"})
resp = conn.getresponse()
print(resp.status, resp.reason, resp.read()); conn.close()

from urllib.parse import parse_qs, urlencode, urlparse
from urllib.request import Request, urlopen
req = Request("https://example.com", headers={"User-Agent": "night/1.0"})
with urlopen(req, timeout=5) as resp:
    html = resp.read().decode("utf-8", errors="replace")
urlparse("https://u:p@host:8443/path?q=1#f")
parse_qs("a=1&b=2"); urlencode({"q": "a b"})

import ssl
ctx = ssl.create_default_context()          # verifies certs and hostnames
```

```bash
python -m http.server 8000 --bind 127.0.0.1 --directory public
```

> `requests` is the common third-party client (`requests.get(url, timeout=5)`); it is not in the stdlib. Always set timeouts; never disable certificate verification outside tests.

## 23) Standard library tour

| Module | Purpose |
|---|---|
| `sys`, `os`, `pathlib` | Interpreter state, environment, paths |
| `json`, `csv`, `configparser`, `tomllib` | Data and configuration formats |
| `re`, `textwrap`, `string` | Patterns and text helpers |
| `datetime`, `zoneinfo` | Dates, times, time zones |
| `math`, `statistics`, `random`, `secrets` | Math, stats, randomness |
| `collections`, `itertools`, `functools`, `array` | Containers and iterator tools |
| `typing`, `dataclasses`, `enum`, `abc` | Types, records, constants, interfaces |
| `logging`, `argparse` | Diagnostics and CLI parsing |
| `subprocess`, `shutil`, `tempfile` | Commands, file ops, temp resources |
| `sqlite3` | Embedded relational database |
| `http`, `socket`, `ssl`, `urllib` | Networking and TLS |
| `threading`, `multiprocessing`, `asyncio` | Concurrency |
| `unittest`, `doctest` | Stdlib testing |
| `hashlib`, `hmac`, `base64`, `uuid` | Digests, MACs, encoding, IDs |
| `contextlib`, `copy`, `gc`, `weakref`, `pickle` | Contexts, memory, serialization |

## 24) Testing

```python
import unittest

class TestMath(unittest.TestCase):
    def setUp(self) -> None:
        self.x = 2

    def test_square(self) -> None:
        self.assertEqual(self.x ** 2, 4)

    def test_raises(self) -> None:
        with self.assertRaises(ZeroDivisionError):
            1 / 0

if __name__ == "__main__":
    unittest.main()
```

```python
# test_calc.py
import pytest

@pytest.fixture
def user() -> dict[str, str]:
    return {"name": "night"}

def test_name(user: dict[str, str]) -> None:
    assert user["name"] == "night"

@pytest.mark.parametrize("n,expected", [(2, 4), (3, 9), (-2, 4)])
def test_square(n: int, expected: int) -> None:
    assert n * n == expected

def test_raises() -> None:
    with pytest.raises(ZeroDivisionError, match="division"):
        1 / 0

def test_tmp(tmp_path) -> None:
    p = tmp_path / "f.txt"
    p.write_text("x", encoding="utf-8")
    assert p.read_text(encoding="utf-8") == "x"

def test_approx() -> None:
    assert 0.1 + 0.2 == pytest.approx(0.3)
```

```python
from unittest.mock import MagicMock, patch

with patch("pathlib.Path.exists", return_value=True) as exists:
    assert Path("x").exists()

mock = MagicMock(return_value=42)
mock(1, key="v")
mock.assert_called_once_with(1, key="v")

def add(a: int, b: int) -> int:
    """Return the sum.

    >>> add(2, 3)
    5
    """
    return a + b
```

```bash
pytest -q
pytest -q -k "square and not slow"
pytest -q --cov=src --cov-report=term-missing
coverage run -m pytest && coverage report -m && coverage html
python -m unittest discover -s tests -v
python -m doctest -v module.py
```

## 25) Debugging, logging, profiling

```text
l / n / s / c        list / next / step / continue
p expr / pp expr     print / pretty-print
b 42 / w / u / d     breakpoint / where / up / down
q / !stmt            quit / execute statement
```

```bash
python -m pdb script.py
python -m trace --trace script.py
python -m cProfile -s tottime script.py
python -m cProfile -o out.prof script.py && python -m pstats out.prof
python -m timeit -s "xs=list(range(1000))" "sum(xs)"
```

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s: %(message)s",
)
log = logging.getLogger(__name__)
log.info("started")
try:
    1 / 0
except ZeroDivisionError:
    log.exception("failed")      # includes traceback

import cProfile, timeit, tracemalloc
cProfile.run("main()", sort="cumtime")
timeit.timeit("'-'.join(str(i) for i in range(100))", number=1000)

tracemalloc.start()
main()
for stat in tracemalloc.take_snapshot().statistics("lineno")[:5]:
    print(stat)
```

> `breakpoint()` drops into pdb (3.7+). `memory_profiler` (`python -m memory_profiler script.py`) is third-party; `tracemalloc` is built in.

## 26) Performance and security

```python
total = sum(xs)                         # C-level loop
joined = "".join(parts)                 # not += in a loop
found = any(x > 0 for x in xs)

append = out.append                     # localize hot lookups
for item in data:
    append(item * 2)

from functools import cache
@cache
def normalize(s: str) -> str:
    return s.strip().lower()

allowed = set(big_list)                 # O(1) membership
```

| Win | Detail |
|---|---|
| Right data structure | `set`/`dict` lookup vs `list` scan |
| Batch I/O | Read/write in blocks, not per byte |
| Avoid quadratic strings | `join`, `StringIO` |
| Localize hot names | Locals beat globals/attributes |
| `__slots__` | Less memory, faster attributes |
| `lru_cache`/`cache` | Memoize pure functions |
| Processes for CPU | The GIL blocks parallel threads |
| Profile first | Optimize the measured hotspot |

```python
import secrets
token = secrets.token_urlsafe(32)          # session tokens, reset links
secrets.compare_digest(user_input, expected)   # constant-time compare

import hashlib
salt = secrets.token_bytes(16)             # per-user salt
digest = hashlib.pbkdf2_hmac("sha256", password.encode(), salt, 600_000)

import hmac
mac = hmac.new(key, message, hashlib.sha256).hexdigest()
hmac.compare_digest(mac, received_mac)
```

| Risk | Rule |
|---|---|
| `eval` / `exec` | Never on user input; use `ast.literal_eval` for data |
| `pickle` | Code execution on load; use JSON for untrusted data |
| `yaml.load` | Use `yaml.safe_load` (third-party PyYAML) |
| Shell injection | `subprocess.run([...], shell=False)`; never interpolate input |
| SQL injection | Parameterized queries with `?` placeholders |
| Path traversal | Resolve and verify the path stays under a base directory |
| Secrets in code | Read from env/secret store; never commit `.env` |
| Weak crypto | `hashlib.sha256`, `hmac`, `secrets`; not `random` |
| File permissions | `os.chmod(path, 0o600)` for private files |
| Dependencies | `pip-audit`, `pip list --outdated`, pin versions |

```python
import ast, subprocess
from pathlib import Path

value = ast.literal_eval("[1, 2, 3]")       # data only, no code

base = Path("/srv/data").resolve()
target = (base / user_name).resolve()
if not target.is_relative_to(base):          # 3.9+
    raise ValueError("path escapes base")
subprocess.run(["ls", "-l", str(target)], check=True)   # no shell
```

> `assert` disappears under `python -O`; never use it for authorization. `python -I` isolates the interpreter from user site-packages and `PYTHON*` env vars.

## 27) Idioms, style, pitfalls

| Topic | Convention |
|---|---|
| Naming | `snake_case` functions/vars, `PascalCase` classes, `UPPER_CASE` constants |
| Imports | Stdlib, third-party, local — separated by blank lines |
| Truthiness | `if not items:` instead of `len(items) == 0` |
| None checks | `is None` / `is not None` |
| Iteration | `enumerate`, `zip(..., strict=True)`, `items()` |
| Resources | `with` for files, locks, connections |
| Errors | Raise specific exceptions; catch narrowly |
| Formatting | f-strings; `%` only for logging |
| Paths | `pathlib.Path`, not string concatenation |
| Line length | 88 (Black) or 100 (team choice), enforced by Ruff |

```python
# EAFP: easier to ask forgiveness than permission
try:
    value = mapping[key]
except KeyError:
    value = default

a, b = b, a              # swap
first, *rest = items     # unpack
x = y = z = 0            # chain assignment
```

| Pitfall | Symptom | Fix |
|---|---|---|
| Mutable default `def f(x=[])` | State leaks between calls | `None` + create inside |
| Late-binding closure | All lambdas see the final value | Bind with `i=i` or `partial` |
| `is` vs `==` | Identity works for small ints, fails later | `==` for values, `is` for `None` |
| `/` returns float | `4 / 2 == 2.0` | Use `//` for integer division |
| Modifying a list while iterating | Skips elements | Iterate `lst[:]` |
| `[[0] * 3] * 3` | Rows alias each other | Comprehension per row |
| `import *` | Name collisions | Explicit imports |
| Circular imports | `ImportError` at startup | Local import or shared module |
| Bare `except:` | Swallows `KeyboardInterrupt` | Catch specific exceptions |
| `sort()` returns `None` | `x = xs.sort()` gives `None` | `x = sorted(xs)` |
| Float equality | `0.1 + 0.2 != 0.3` | `math.isclose` / `Decimal` |
| `+=` on strings in a loop | O(n²) copying | `"".join(parts)` |
| Shadowing built-ins | `list`, `id`, `type` break | Rename the variable |
| `assert` for validation | Vanishes with `-O` | Explicit `if` + `raise` |
| GIL myth | "Threads make CPU code faster" | Processes for CPU work |
| Forgetting `encoding=` | Mojibake across platforms | Always `encoding="utf-8"` |
| Naive `datetime.now()` | Timezone bugs | `datetime.now(timezone.utc)` |

Version timeline:

| Version | Highlights |
|---|---|
| 3.6 | f-strings, ordered dict implementation, `secrets` |
| 3.7 | `dataclasses`, dict order guaranteed, `breakpoint()` |
| 3.8 | Walrus `:=`, positional-only `/` |
| 3.9 | `list[int]`, dict `\|`, `str.removeprefix`, `zoneinfo` |
| 3.10 | `match`/`case`, `X \| Y`, `zip(strict=True)`, `slots=True` |
| 3.11 | `ExceptionGroup`/`except*`, `TaskGroup`, `tomllib`, `Self` |
| 3.12 | `type` alias statement, PEP 701 f-strings, `batched`, `Path.walk` |
| 3.13 | Free-threaded build (experimental), JIT (experimental), new REPL |

## 28) Command appendix and resources

```bash
# Interpreter and environment
python3 --version
python3 -m venv .venv && source .venv/bin/activate
deactivate
python -I script.py                  # isolated mode
python -O script.py                  # strip asserts and __debug__
python -X dev script.py              # development mode warnings

# Packages
pip install pkg
pip install -e ".[dev]"
pip install -r requirements.txt
pip freeze > requirements.txt
pip list --outdated && pip check
pipx install ruff
uv add requests && uv run pytest
poetry add requests && poetry install

# Quality and tests
ruff check . --fix && ruff format .
black . && isort .
mypy src && pyright
pytest -q
pytest -q --cov=src --cov-report=term-missing

# Build and publish
python -m build
python -m twine check dist/*
python -m twine upload dist/*

# Debug, profile, inspect
python -m pdb script.py
python -m cProfile -s tottime script.py
python -m timeit -s "xs=list(range(1000))" "sum(xs)"
python -m trace --trace script.py
python -m doctest -v module.py
python -m unittest discover -s tests -v

# Network and servers
python -m http.server 8000 --bind 127.0.0.1
python -m json.tool data.json
```

| Resource | URL |
|---|---|
| Language reference | https://docs.python.org/3/reference/ |
| Standard library | https://docs.python.org/3/library/ |
| Tutorial | https://docs.python.org/3/tutorial/ |
| PEP index | https://peps.python.org/ |
| Packaging guide | https://packaging.python.org/ |
| `pyproject.toml` spec | https://packaging.python.org/en/latest/specifications/pyproject-toml/ |
| Python downloads | https://www.python.org/downloads/ |
| `venv` docs | https://docs.python.org/3/library/venv.html |
| `asyncio` docs | https://docs.python.org/3/library/asyncio.html |
| `unittest.mock` docs | https://docs.python.org/3/library/unittest.mock.html |
| `sqlite3` docs | https://docs.python.org/3/library/sqlite3.html |
| `subprocess` docs | https://docs.python.org/3/library/subprocess.html |
| `hashlib` docs | https://docs.python.org/3/library/hashlib.html |
| `secrets` docs | https://docs.python.org/3/library/secrets.html |

