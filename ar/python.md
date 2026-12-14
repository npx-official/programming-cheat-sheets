# Python — Cheat Sheet

> Python 3.12 / 3.13 · اللغة والمكتبة القياسية والاختبار والتغليف والأمان في ملف واحد.

## 1) نظرة عامة

| الجانب | التفصيل |
|---|---|
| النمط | متعدد الأنماط: إجرائي، كائني التوجه، وظيفي |
| الأنواع | ديناميكية وقوية؛ التلميحات اختيارية ولا تُفرَض وقت التشغيل |
| التنفيذ | CPython يترجم المصدر إلى bytecode ثم ينفذه على آلة مكدس |
| الذاكرة | عدّ مراجع مع جامع دورات (GC)؛ لا تحرير يدوي |
| الإصدارات | 3.12 (أكتوبر 2023)، 3.13 (أكتوبر 2024)؛ Python 2 انتهى دعمه 2020 |
| الاستخدامات | سكربتات، خلفيات ويب/API، بيانات وتعلم آلة، أتمتة، أدوات |

```python
import sys
sys.version_info      # sys.version_info(major=3, minor=13, ...)
sys.platform          # 'linux', 'darwin', 'win32'
sys.executable        # absolute path of the running interpreter
```

> CPython هو التنفيذ المرجعي؛ PyPy (JIT) وMicroPython وGraalPy بدائل بنفس دلالات اللغة الأساسية.

## 2) التثبيت والأدوات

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

| الأداة | الدور | الأمر |
|---|---|---|
| `venv` | بيئة افتراضية من المكتبة القياسية | `python -m venv .venv` |
| `pip` | مثبّت من PyPI | `pip install pkg` |
| `pipx` | تطبيقات CLI معزولة | `pipx install ruff` |
| `uv` | محلل/مثبّت سريع ومدير بيئات وإصدارات | `uv add requests`، `uv run pytest` |
| `poetry` | إدارة تبعيات وتغليف | `poetry add requests` |

```bash
uv init demo && cd demo && uv add requests && uv run python main.py
poetry new demo && cd demo && poetry add requests && poetry run python main.py
ruff check . --fix && ruff format .   # lint + format
black . && isort .                    # alternative formatter + import order
mypy src && pyright                   # static type checking
pytest -q                             # tests
```

## 3) بنية البرنامج والتعليقات والمعرّفات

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

| العنصر | القاعدة |
|---|---|
| المعرّفات | حروف وأرقام و`_`؛ لا تبدأ برقم؛ الحروف غير اللاتينية مسموحة |
| حالة الأحرف | `snake_case` للدوال/المتغيرات، `PascalCase` للأصناف، `UPPER_CASE` للثوابت |
| الخصوصية | `_x` عرف فقط؛ `__x` داخل صنف يُشوَّه اسمه (mangling) |
| العبارات | تنتهي بسطر جديد؛ `\` يكمل السطر؛ إزاحة 4 مسافات تحدد الكتل |

الكلمات المحجوزة: `False None True and as assert async await break class continue def del elif else except finally for from global if import in is lambda nonlocal not or pass raise return try while with yield`. كلمات سياقية: `match case type _`.

## 4) الأنواع والقيم الحرفية

| النوع | القيمة الحرفية / الباني | ملاحظات |
|---|---|---|
| `int` | `42`، `0b1010`، `0o17`، `0xFF`، `1_000_000` | دقة غير محدودة، بلا تجاوز |
| `float` | `3.14`، `1e-9`، `float("inf")` | مزدوج IEEE-754، ~15–17 رقماً معنوياً |
| `bool` | `True`، `False` | صنف فرعي من `int`؛ `True + True == 2` |
| `complex` | `3 + 4j` | `.real`، `.imag`، `abs()` |
| `Decimal` | `Decimal("0.1")` | حساب عشري دقيق بسياق قابل للضبط |
| `Fraction` | `Fraction(1, 3)` | حساب كسري دقيق |
| `str` | `"text"`، `"""block"""` | تسلسل ثابت من نقاط Unicode |
| `bytes` / `bytearray` | `b"raw"`، `bytearray(b"abc")` | تسلسل بايتات ثابت / قابل للتعديل |
| `memoryview` | `memoryview(b"abc")` | عرض بلا نسخ على مخزن |
| `NoneType` / `ellipsis` | `None`، `...` | قيم مفردة؛ افحصها بـ`is` |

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

> `Decimal("0.1")` دقيق؛ `Decimal(0.1)` يلتقط خطأ التمثيل الثنائي. ابنِ الكسور العشرية من نصوص عند الحاجة للدقة.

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

## 5) المتغيرات والنطاق والعمر والتحوّل

```python
a = b = 0                     # both names bound to the same int object
x, y = 1, 2                   # unpacking
first, *rest = [1, 2, 3]      # first=1, rest=[2, 3]
name = "night"; name = "day"  # rebinding, not mutation
```

| النطاق | يُنشأ بواسطة | ترتيب LEGB |
|---|---|---|
| محلي | إسناد داخل دالة | 1 |
| محيط | `def` محيطة | 2 |
| عام | مستوى الوحدة | 3 |
| مدمج | وحدة `builtins` | 4 |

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

- الإسناد يربط اسماً بكائن؛ لا ينسخ ضمنياً أبداً.
- الثوابت عرف (`UPPER_CASE`)؛ اللغة لا تفرضه.
- الأعداد الصغيرة (`-5..256`) وبعض النصوص تُخزَّن مشتركة؛ الهوية تفصيل تنفيذي.

## 6) المعاملات وأولوية التنفيذ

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

| المستوى | المعاملات (الأعلى أولاً) |
|---|---|
| 1 | `(expr)`، `[expr]`، `{k: v}`، `f(...)`، `obj.attr`، `obj[i]` |
| 2 | `await`، `**` |
| 3 | `+x`، `-x`، `~x` (أحادية) |
| 4 | `*`، `@`، `/`، `//`، `%` |
| 5 | `+`، `-` |
| 6 | `<<`، `>>` |
| 7 | `&` |
| 8 | `^` |
| 9 | `\|` |
| 10 | `in`، `not in`، `is`، `is not`، `<`، `<=`، `>`، `>=`، `!=`، `==` |
| 11 | `not x` |
| 12 | `and` |
| 13 | `or` |
| 14 | `:=` |
| 15 | `lambda` |
| 16 | `x if c else y` |

> المقارنات تتسلسل وتُقصَّر: `a < b < c` يقيّم `b` مرة واحدة. `and`/`or` يعيدان معاملاً لا قيمة منطقية: `0 or "x"` تساوي `"x"`.

## 7) النصوص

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

| الدالة | مثال | النتيجة |
|---|---|---|
| `upper` / `lower` | `"aB".upper()` | `'AB'` |
| `strip` / `lstrip` / `rstrip` | `" x ".strip()` | `'x'` |
| `split` / `rsplit` | `"a,b".split(",")` | `['a', 'b']` |
| `join` | `"-".join(["a", "b"])` | `'a-b'` |
| `replace` | `"aa".replace("a", "b", 1)` | `'ba'` |
| `find` / `index` | `"abc".find("z")` | `-1` / يرفع استثناءً |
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

مواصفة التنسيق: `[[fill]align][sign][#][0][width][grouping][.precision][type]`، حيث align هي `< > ^ =`، والنوع `b c d e f g o s x %`. سمح PEP 701 (3.12) بنفس نوع الاقتباس والشرطة العكسية والتعبيرات متعددة الأسطر داخل f-strings.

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

- `str` تحمل نقاط شفرة لا بايتات؛ `len` تعدّ النقاط لا مجموعات الحروف المرئية.
- `open()` يستخدم ترميز النظام افتراضياً — مرّر `encoding="utf-8"` دائماً.

## 8) التعبيرات النمطية وtextwrap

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

| العنصر | المعنى |
|---|---|
| `.` | أي محرف عدا السطر الجديد (`re.S` يجعله أي محرف) |
| `^ $` | مراسي السطر/النص (`re.M` لكل سطر) |
| `* + ? {m,n}` | تكرار جشع؛ أضف `?` ليكون كسولاً |
| `[...]`، `[^...]` | صنف محارف / نفيه |
| `\d \w \s \b` | رقم، محرف كلمة، فراغ، حد كلمة |
| `(...)`، `(?:...)` | مجموعة ملتقطة / غير ملتقطة |
| `(?P<name>...)` | مجموعة مسماة |
| `(?=...)`، `(?!...)` | نظرة أمامية؛ `(?<=...)`، `(?<!...)` نظرة خلفية |
| `A\|B`، `\1` | بديل، مرجع خلفي |

الأعلام: `re.I` تجاهل الحالة، `re.M` متعدد الأسطر، `re.S` يشمل السطر الجديد، `re.X` مطوّل، `re.A` أصناف ASCII.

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

> الأنماط تُخزَّن مؤقتاً، لكن جمّعها مرة واحدة في الحلقات الساخنة. لا تبنِ نمطاً من مدخل غير موثوق دون `re.escape` — إنكار الخدمة عبر Regex حقيقي.

## 9) المجموعات وهياكل البيانات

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

> `[[0] * 3] * 3` ينشئ ثلاث إشارات لقائمة واحدة — عدّل صفاً تتغير كلها.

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

| العملية | list | dict / set | deque |
|---|---|---|---|
| وصول بالفهرس/المفتاح | O(1) | O(1) وسطي | O(n) في الوسط |
| إضافة/دفع | O(1) مطفأة | O(1) وسطي | O(1) من الطرفين |
| إدراج/حذف من الأمام | O(n) | — | O(1) |
| العضوية `in` | O(n) | O(1) وسطي | O(n) |
| الترتيب | O(n log n) | — | — |

> `list` للتسلسلات المرتبة، `dict` للبحث، `set` للعضوية/إزالة التكرار، `deque` للطوابير، `heapq` للأولوية، `array`/NumPy للبيانات الرقمية الكثيفة.

<!-- PART2 -->
