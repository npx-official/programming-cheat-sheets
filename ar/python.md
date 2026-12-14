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

## 10) التحكم في التدفق ومطابقة الأنماط

```python
if score >= 90:
    grade = "A"
elif score >= 50:
    grade = "B"
else:
    grade = "C"

# while with else: else runs if no break
n = 0
while n < 3:
    n += 1
else:
    print("done", n)

for i, ch in enumerate("abc"):
    if ch == "b":
        continue
    print(i, ch)
```

### match / case (مطابقة الأنماط، 3.10+)

```python
def describe(cmd):
    match cmd:
        case ["quit"]:
            return "exit"
        case ["go", direction]:
            return f"moving {direction}"
        case {"text": t, "lang": "ar"}:
            return f"arabic: {t}"
        case Point(x=0, y=0):
            return "origin"
        case [first, *rest] if first > 0:
            return f"positive head: {first}, rest={rest}"
        case _:
            return "unknown"

class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y

# common patterns: literal, capture, sequence, mapping, class, OR with |, if guard
```

- `case _` هو البديل الافتراضي؛ المطابقة تسلسلية ومن أعلى إلى أسفل.
- الأنماط لا تُقيّم تسلسلياً مثل if/elif بترتيبنا فقط — المترجم يفحص الشمول (exhaustiveness) جزئياً.

## 11) الدوال والديكوريتور

```python
def add(a, b=0, /, scale=1, *, verbose=False):
    # a, b positional-only (/), scale normal, verbose keyword-only (*)
    result = (a + b) * scale
    if verbose:
        print(result)
    return result

def collect(*args, **kwargs):
    return args, kwargs

# defaults are evaluated once at definition time - avoid [] and {}
def append_item(x, box=None):
    if box is None:
        box = []
    box.append(x)
    return box

# closure with nonlocal
def counter():
    n = 0
    def inc():
        nonlocal n
        n += 1
        return n
    return inc

next_id = counter()
next_id()  # 1
```

### الديكوريتور (decorator)

```python
import functools

def logged(fn):
    @functools.wraps(fn)
    def wrapper(*args, **kwargs):
        print(f"call {fn.__name__} args={args}")
        return fn(*args, **kwargs)
    return wrapper

def retry(times=3):
    def deco(fn):
        @functools.wraps(fn)
        def inner(*args, **kwargs):
            for attempt in range(times):
                try:
                    return fn(*args, **kwargs)
                except ValueError:
                    if attempt == times - 1:
                        raise
        return inner
    return deco

@logged
@retry(times=2)
def fetch(url):
    ...
```

| الأداة | الاستخدام |
|---|---|
| `functools.lru_cache` | تخزين نتائج دالة (memoization) |
| `functools.cache` | نفسها بلا حد (3.9+) |
| `functools.partial` | تثبيت وسائط جزئياً |
| `functools.reduce` | طي تسلسل إلى قيمة |
| `map/filter/sorted(key=)` | دوال عالية الرتبة مدمجة |

## 12) التلميحات النوعية (Type Hints) بعمق

```python
from typing import Any, Protocol, TypeVar, TypedDict, Literal, Generic

def total(xs: list[int]) -> int:          # built-in generics (3.9+)
    return sum(xs)

def find(name: str) -> int | None:        # union with | (3.10+)
    return None

def first(xs: list[T]) -> T | None: ...   # see TypeVar below

T = TypeVar("T")
S = TypeVar("S")

class Box(Generic[T]):
    def __init__(self, value: T):
        self.value = value

class Sized(Protocol):
    def __len__(self) -> int: ...         # structural conformance

class User(TypedDict, total=False):
    name: str
    age: int

Role = Literal["admin", "user", "guest"]
Alias = list[dict[str, Any]]

type Point = tuple[float, float]            # 3.12+ type alias statement
```

- `Any` يعطّل الفحص في ذلك الموضع؛ فضّله لـ`object` إن أردت تقبّل أي شيء دون تلوث نوعي.
- التلميحات لا تُنفَّذ وقت التشغيل افتراضياً؛ أدوات خارجية (mypy/pyright) تتحقق منها ساكناً.
- `from __future__ import annotations` يؤجّل تقييم التلميحات كسلاسل (يحل مشكلات الترتيب/الأصناف الأمامية).

## 13) الأصناف والوراثة وMRO

```python
from abc import ABC, abstractmethod
from enum import Enum, StrEnum, auto

class Shape(ABC):
    kind = "shape"                        # class variable

    def __init__(self, name: str):
        self.name = name

    @abstractmethod
    def area(self) -> float: ...

    @classmethod
    def unit(cls, name):
        obj = cls(name)
        return obj

    @staticmethod
    def pi() -> float:
        return 3.14159

    @property
    def label(self) -> str:
        return f"{self.kind}:{self.name}"

class Circle(Shape):
    kind = "circle"

    def __init__(self, name, r):
        super().__init__(name)
        self.r = r

    def area(self):
        return Shape.pi() * self.r ** 2

print(Circle.__mro__)   # [Circle, Shape, ABC, object] - C3 algorithm
```

### dataclass وenum

```python
from dataclasses import dataclass, field

@dataclass(frozen=True, slots=True)       # slots: less memory, frozen: immutable
class User:
    name: str
    age: int = 0
    tags: list[str] = field(default_factory=list)

class Status(StrEnum):
    OK = "ok"
    FAIL = "fail"

class Priority(Enum):
    LOW = auto()
    HIGH = auto()
```

> التكوين (composition) يفضَّل على الوراثة العميقة. `__slots__` يمنع `__dict__` للنسخ فيقلّل الذاكرة ويمنع إضافة سمات عشوائية.

## 14) نموذج البيانات وطرائق dunder

| الطريقة | المعنى | مثال للمقارنة |
|---|---|---|
| `__init__` | تهيئة النسخة | `User("n")` |
| `__repr__` | تمثيل للمطوّر | `repr(x)` |
| `__str__` | تمثيل للمستخدم | `str(x)` |
| `__eq__/__hash__` | مساواة وتجزئة | `a == b`, مفاتيح dict |
| `__len__` | الطول | `len(x)` |
| `__getitem__/__setitem__` | فهرسة | `x[i]` |
| `__iter__/__next__` | تكرار | `for x in obj` |
| `__bool__` | قيمة منطقية | `if obj:` |
| `__call__` | قابل للاستدعاء | `obj()` |
| `__enter__/__exit__` | مدير سياق | `with obj:` |
| `__add__/__mul__...` | عمليات | `a + b` |

```python
class Bag:
    def __init__(self, items):
        self.items = list(items)

    def __len__(self):
        return len(self.items)

    def __iter__(self):
        return iter(self.items)

    def __contains__(self, item):
        return item in self.items

    def __repr__(self):
        return f"Bag({self.items!r})"

    def __eq__(self, other):
        return isinstance(other, Bag) and self.items == other.items

    __hash__ = None   # mutable => unhashable
```

## 15) المكررات والمولدات وitertools

```python
def countdown(n):
    while n > 0:
        yield n
        n -= 1

gen = countdown(3)       # generator: produces on demand
list(gen)                # [3, 2, 1]
sum(x * x for x in range(100))   # generator without intermediate list

def flatten_nested(nested):
    for sub in nested:
        yield from sub   # delegate to another iterator
```

| دالة itertools | الوصف |
|---|---|
| `count(start, step)` | عدّاد لا نهائي |
| `cycle(iterable)` | تكرار دوري |
| `chain(a, b)` | سلاسل متصلة |
| `product(a, b)` | جداء ديكارتي |
| `permutations/combinations` | تبديلات/تركيبات |
| `groupby` | تجميع (يحتاج فرز مسبق عادة) |
| `islice(it, n)` | أول n عنصر |
| `accumulate(it, func)` | تراكم (مجموع تراكمي افتراضياً) |
| `tee(it, n)` | نسخ المكرر |

> المولّدات كسولة: لا تستهلك الذاكرة ولا تُحسَب حتى تُطلب القيم. لكنها أحادية الاستهلاك — بعد استنفادها لا تعود.

## 16) الاستثناءات ومديرو السياق

```python
class InsufficientFunds(Exception):
    def __init__(self, amount, balance):
        super().__init__(f"need {amount}, have {balance}")
        self.amount = amount
        self.balance = balance

def withdraw(balance, amount):
    if amount > balance:
        raise InsufficientFunds(amount, balance) from None
    return balance - amount

try:
    withdraw(50, 100)
except InsufficientFunds as e:
    print(e.amount, e.balance)
except (ValueError, TypeError) as e:
    print("bad input", e)
else:
    print("ok")
finally:
    print("always runs")

# exception groups (3.11+)
try:
    ...
except* ValueError as eg:
    for exc in eg.exceptions:
        print(exc)
```

```python
from contextlib import contextmanager, suppress

@contextmanager
def managed(path):
    f = open(path, "w", encoding="utf-8")
    try:
        yield f
    finally:
        f.close()

with suppress(FileNotFoundError):
    with managed("out.txt") as f:
        f.write("hi\n")
```

> اسلوب EAFP (اطلب المغفرة) شائع في Python: جرّب العملية والقط الاستثناء، بدل الفحص المسبق المطوّل.

## 17) الوحدات والحزم والتغليف

```python
import os
import json as js                          # aliased
from pathlib import Path
from collections import Counter, defaultdict

# inside a package: explicit relative import
# from .utils import helper
# from ..config import settings
```

هيكل مشروع قياسي:

```
myapp/
├── pyproject.toml
├── src/
│   └── myapp/
│       ├── __init__.py
│       ├── __main__.py      # python -m myapp
│       ├── core.py
│       └── utils/
│           └── __init__.py
└── tests/
    └── test_core.py
```

```toml
# pyproject.toml (abridged)
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "myapp"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = ["requests>=2.32"]

[project.scripts]
myapp = "myapp.core:main"
```

- `if __name__ == "__main__":` نقطة دخول للسكربتات المفردة.
- تجنب نطاقات الأسماء المشابهة لأسماء وحدات قياسية (`json.py` محلي سيظلّل القياسية) — سبب شائع لأخطاء استيراد محيرة.
- الاستيرادات النسبية داخل الحزم فقط؛ السكربتات المفردة تستخدم المطلقة.

## 18) نموذج الذاكرة

```python
a = [1, 2, 3]
b = a                  # alias, same object
b.append(4)
print(a)                 # [1, 2, 3, 4] - shared mutation

c = a.copy()             # shallow copy: new list, shared elements
d = list(a)              # equivalent

x = 10
y = x
y += 1                   # integers are immutable: y is a new object
print(x)                 # 10

s1 = "hello"
s2 = "hello"
print(s1 is s2)          # may be True (string interning) - do not rely on it
print(s1 == s2)          # always True for equal values
```

- المتغير اسم مرتبط بكائن؛ الإسناد يربط الاسم، لا ينسخ الكائن.
- قابل للتعديل (`list/dict/set`): التعديل ينعكس على كل المراجع. غير قابل (`int/str/tuple/frozenset`): أي «تعديل» يخلق كائناً جديداً.
- CPython يدير الذاكرة بعدّ المراجع + جامع قمامة دوري للحلقات المرجعية (`gc` module). تفاصيل التنفيذ ليست جزءاً من اللغة في بدائل التنفيذ الأخرى.
- `copy.deepcopy` للنسخ العميق (مكلف؛ فضّل التصميم الذي يتجنبه).

## 19) الإدخال/الإخراج والملفات

```python
from pathlib import Path

p = Path("data") / "notes.txt"
p.parent.mkdir(parents=True, exist_ok=True)

# read/write whole text
text = p.read_text(encoding="utf-8")
p.write_text(text + "line\n", encoding="utf-8")

# line by line (constant memory)
with p.open("r", encoding="utf-8") as f:
    for line in f:
        print(line.rstrip("\n"))

# binary
raw = p.read_bytes()
p.write_bytes(raw)

# append
with p.open("a", encoding="utf-8") as f:
    f.write("appended\n")
```

| الوضع | المعنى |
|---|---|
| `"r"` | قراءة نصية (الافتراضي) |
| `"w"` | كتابة (يفرّغ الملف) |
| `"x"` | إنشاء حصري (خطأ إن وُجد) |
| `"a"` | إضافة في النهاية |
| `"b"` | ثنائي (`rb`, `wb`...) |
| `"+"` | قراءة وكتابة (`r+`, `w+`...) |

```python
import json, csv, tempfile, shutil

data = json.loads('{"a": 1}')
out = json.dumps(data, indent=2, ensure_ascii=False)

with Path("rows.csv").open(newline="", encoding="utf-8") as f:
    rows = list(csv.DictReader(f))

with tempfile.NamedTemporaryFile("w+", encoding="utf-8", delete=False) as tf:
    tf.write("tmp")
    tmp_name = tf.name

shutil.copy("src.txt", "dst.txt")
shutil.copytree("dir", "dir_copy", dirs_exist_ok=True)
Path(tmp_name).unlink(missing_ok=True)
```

> `pickle` ينشئ قراءة كود عند فك التسلسل — لا تفك أبداً ملفات pickle من مصادر غير موثوقة. فضّل JSON.

## 20) التواريخ والرياضيات والعشوائية والتجزئة والبيئة

```python
from datetime import date, datetime, time, timedelta, timezone
from zoneinfo import ZoneInfo

today = date.today()
now = datetime.now(ZoneInfo("Africa/Casablanca"))
later = now + timedelta(days=7)
span = later - now                     # timedelta

now.strftime("%Y-%m-%d %H:%M:%S")
datetime.fromisoformat("2026-12-14T10:00:00+01:00")

import math, statistics
math.sqrt(16), math.gcd(12, 18), math.hypot(3, 4)
statistics.mean([1, 2, 3]), statistics.median([1, 2, 3])
```

```python
import random, secrets, hashlib, hmac, base64, uuid, os

random.randint(1, 6)                   # not cryptographically secure
random.choice(["a", "b"])
random.shuffle(lst)

secrets.token_hex(16)                  # cryptographically secure tokens
secrets.randbelow(100)

hashlib.sha256(b"data").hexdigest()
hmac.new(key, msg, hashlib.sha256).hexdigest()
base64.b64encode(b"hi").decode()      # "aGk="
uuid.uuid4()

os.environ.get("PORT", "8080")
os.getenv("HOME")
```

> التوقيتات الواعية بالمنطقة الزمنية (aware) فقط آمنة للحساب؛ تجنب `datetime.now()` الساذجة في الأنظمة الموزعة.

## 21) التزامن وasync

```python
import threading, queue

q = queue.Queue()
lock = threading.Lock()

def worker(q, lock):
    while True:
        item = q.get()
        if item is None:
            break
        with lock:
            print("got", item)
        q.task_done()

t = threading.Thread(target=worker, args=(q, lock), daemon=True)
t.start()
q.put(42)
q.join()                               # wait for all items to complete
```

```python
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor, as_completed

def fetch(url): ...

with ThreadPoolExecutor(max_workers=8) as ex:
    futures = [ex.submit(fetch, u) for u in urls]
    for fut in as_completed(futures):
        print(fut.result(timeout=10))

with ProcessPoolExecutor() as ex:
    results = list(ex.map(cpu_heavy, items))
```

### asyncio

```python
import asyncio

async def fetch(url):
    await asyncio.sleep(0.1)
    return url

async def main():
    results = await asyncio.gather(fetch("a"), fetch("b"))
    # TaskGroup (3.11+): structured cancellation on task failure
    async with asyncio.TaskGroup() as tg:
        tg.create_task(fetch("c"))
        tg.create_task(fetch("d"))
    data = await asyncio.wait_for(fetch("e"), timeout=5)

asyncio.run(main())
```

- GIL (CPython) يمنع التوازي الحقيقي للخيوط في الحساب النقي؛ الخيوط ممتازة لـI/O، والعمليات (multiprocessing) للحساب.
- في async: لا تحظر الحلقة (لا `time.sleep` ولا حساب ثقيل) وإلا تجمّد كل المهام.

## 22) الشبكات

```python
import socket

with socket.create_connection(("example.com", 80), timeout=5) as s:
    s.sendall(b"GET / HTTP/1.0\r\nHost: example.com\r\n\r\n")
    data = b""
    while chunk := s.recv(4096):
        data += chunk
print(data[:100])
```

```python
from http.client import HTTPSConnection
from urllib.parse import urlparse, urlencode

conn = HTTPSConnection("example.com", timeout=10)
conn.request("GET", "/")
resp = conn.getresponse()
print(resp.status, resp.reason)
body = resp.read().decode("utf-8", "replace")

query = urlencode({"q": "python", "page": 1})
url = urlparse("https://example.com/search?" + query)
```

- للمشاريع الحقيقية استخدم `requests`/`httpx` (طرف ثالث) أو `urllib.request` القياسية مع إدارة أخطاء ومهلات.
- `http.server` القياسية مناسبة للتطوير المحلي فقط، لا للإنتاج.

```bash
python -m http.server 8000 --directory ./public
```

## 23) جولة في المكتبة القياسية

| الوحدة | أبرز ما فيها |
|---|---|
| `pathlib` | مسارات كائنات (`Path`, `read_text`, `glob`) |
| `os`, `sys` | نظام ملفات، وسائط، إصدار، مسارات |
| `json`, `csv`, `configparser` | تسلسل بيانات شائع |
| `re` | تعبيرات نمطية |
| `datetime`, `zoneinfo`, `calendar` | وقت وتواريخ ومناطق زمنية |
| `collections` | Counter, deque, defaultdict, namedtuple |
| `itertools`, `functools` | أدوات تكرار ودوال |
| `dataclasses`, `enum`, `typing` | هياكل وتصنيفات |
| `contextlib` | مديرو سياق جاهزون |
| `logging` | تسجيل متدرج المستويات |
| `argparse` | واجهات سطر أوامر |
| `subprocess`, `shutil`, `tempfile` | عمليات خارجية ونظام ملفات |
| `sqlite3` | قاعدة بيانات مضمّنة |
| `threading`, `multiprocessing`, `asyncio` | تزامن |
| `socket`, `http.client`, `urllib` | شبكات |
| `hashlib`, `hmac`, `secrets`, `base64` | تشفير خفيف وترميز |
| `unittest`, `doctest` | اختبارات مدمجة |
| `pickle` | تسلسل Python (تحذير أمني) |
| `warnings`, `weakref`, `gc` | تحذيرات وذاكرة |
| `textwrap`, `string`, `pprint` | نصوص وعرض |

## 24) الاختبارات

```python
# unittest
import unittest

class TestMath(unittest.TestCase):
    def test_add(self):
        self.assertEqual(add(1, 2), 3)

    def test_raises(self):
        with self.assertRaises(ValueError):
            int("x")

if __name__ == "__main__":
    unittest.main()
```

```python
# pytest (third-party, most popular)
import pytest

@pytest.mark.parametrize("a,b,expected", [(1, 2, 3), (0, 0, 0), (-1, 1, 0)])
def test_add(a, b, expected):
    assert add(a, b) == expected

def test_file(tmp_path):
    p = tmp_path / "x.txt"
    p.write_text("hi", encoding="utf-8")
    assert p.read_text(encoding="utf-8") == "hi"

def test_env(monkeypatch):
    monkeypatch.setenv("MODE", "test")
    assert load_mode() == "test"

def test_mock(mocker):
    m = mocker.patch("app.fetch")
    m.return_value = "ok"
    assert run() == "ok"
```

```bash
python -m unittest discover -s tests -v
pytest -q
pytest --cov=src --cov-report=term-missing
python -m doctest app.py -v
```

## 25) التصحيح والتسجيل والتحليل الأدائي

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s: %(message)s",
)
log = logging.getLogger(__name__)
log.info("started %s", "app")
log.warning("slow path")
log.exception("failed")   # inside except: logs the full traceback
```

```python
breakpoint()   # drops into pdb here
```

```bash
python -m pdb script.py
# (Pdb) l / n / s / c / p expr / pp expr / bt / q

python -X dev script.py              # development mode warnings
python -W error::DeprecationWarning script.py
python -m cProfile -s cumtime script.py
python -m timeit -s 'import json' 'json.loads("{}")'
python -c "import tracemalloc; tracemalloc.start(); ..."
```

| الأداة | الغرض |
|---|---|
| `pdb` / `breakpoint()` | تصحيح تفاعلي سطر بسطر |
| `logging` | سجلات متدرجة قابلة للتصدير للملفات/الشبكة |
| `cProfile` + `pstats` | ربط زمني الدوال (CPU) |
| `timeit` | قياس مقاطع صغيرة بدقة |
| `tracemalloc` | تتبع تخصيصات الذاكرة |
| `resource` (Unix) | حدود واستخدام موارد العملية |

## 26) الأداء والأمان

### الأداء

- فضّل المدمجات السريعة (`sum`, `min/max`, `sorted` بلا حلقات يدوية) على الحلقات الصريحة عند الإمكان.
- المولّدات والتعبيرات توفر الذاكرة لكنها ليست أسرع دائماً من القوائم — قِس قبل التحسين.
- تجنب `+` المتكرر للنصوص في حلقة: استخدم `"".join(parts)` أو `io.StringIO`.
- التخزين المؤقت (`functools.cache`) يفوز كثيراً مع الدوال النقية المكلفة.
- للعمل الحسابي الثقيل: NumPy (طرف ثالث) أو عمليات منفصلة، لا حلقات Python خام.

### الأمان

```python
import subprocess, shlex

# safe: argument list, no shell
subprocess.run(["git", "status"], check=True)

# dangerous: shell=True with user input = command injection
# subprocess.run(f"ls {user_input}", shell=True)
```

| الخطر | التخفيف |
|---|---|
| `eval`/`exec` على مدخلات | تجنّب كلياً؛ استخدم `ast.literal_eval` للبيانات |
| `pickle.load` من ملف غير موثوق | رفض؛ استخدم JSON |
| `subprocess(..., shell=True)` | قائمة وسائط + `shlex.quote` عند الضرورة |
| SQL injection | معاملات مهيأة (`execute(sql, params)`) أبداً لا تجميع سلسلة |
| أسرار في الكود | متغيرات بيئة / ملفات أسرار، لا commit للأسرار |
| عشوائية ضعيفة للرموز | `secrets` لا `random` |
| كلمات مرور | `hashlib` مع ملح + تكرار (أو bcrypt/argon2 طرف ثالث)؛ لا MD5/SHA1 وحيدة |
| مسارات من مستخدم | تحقق من الحدود (`Path.resolve()` داخل الجذر المسموح) |

```bash
pip-audit                 # dependency vulnerability scan (third-party)
bandit -r src/            # static security scan (third-party)
pip install --require-hashes -r requirements.txt   # consistent installs
```

## 27) الأساليب والاصطلاحات والأخطاء الشائعة

- PEP 8: أربعة مسافات، أسطر ≤ 79 حرفاً تقريباً، سطران فارغان بين الدوال العلوية.
- تسمية: `snake_case` للدوال/المتغيرات، `PascalCase` للأصناف، `UPPER_SNAKE` للثوابت، بادئة `_` للخاص.
- اكتب docstring للدوال العامة (`"""..."""`) مع الوسائط والقيمة المرجعة والأخطاء.

| الخطأ | التصحيح |
|---|---|
| قيمة افتراضية قابلة للتعديل (`def f(x=[])`) | `None` ثم إنشاء داخل الجسم |
| مقارنة `is` للقيم | استخدم `==` (احتفظ بـ`is` لـ`None` والهويات) |
| تعديل قائمة أثناء المرور عليها | مرّر على نسخة أو ابنِ قائمة جديدة |
| `except:` عارية تبتلع كل شيء | حدّد الاستثناءات دائماً |
| الاعتماد على ترتيب `set` | غير مضمون؛ رتّب عند الحاجة لعرض حتمي |
| `import *` | استورد أسماء صريحة |
| نسيان `encoding="utf-8"` | السلوك الافتراضي يختلف حسب النظام |
| إغلاق متأخر الربط في حلقة (`lambda` داخل `for`) | التقط بالقيمة عبر وسيط افتراضي أو `functools.partial` |
| قسمة صحيحة بـ `/` | `//` للقِسم الصحيح، `%` للباقي |
| مقارنة عائمة بـ `==` | قارن بفرق مطلق صغير أو `Decimal` |
| استثناءات بلا سياق | `raise ... from e` للحفاظ على السلسلة |
| `os.system` | `subprocess.run` بقائمة وسائط |

## 28) ملحق الأوامر والمصادر

### البيئة والحزم

```bash
python3 --version
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -U pip
pip install requests
pip freeze > requirements.txt
pip install -r requirements.txt
pip list
pip show requests
deactivate
```

### التشغيل والفحص

```bash
python script.py arg1 arg2
python -m package.module
python -m py_compile app.py
python -m json.tool data.json
python -m http.server 8000
python -m zipapp appdir -o app.pyz -p "/usr/bin/env python3"
python -m site
python -m sysconfig | head
```

### الجودة والاختبار

```bash
pytest -q
pytest tests/test_api.py -v -k login
python -m unittest discover -s tests
python -m mypy src/
python -m ruff check .
python -m ruff format .
python -m black --check .
python -m bandit -r src/
coverage run -m pytest && coverage report
```

### المصادر الرسمية

- التوثيق الكامل: https://docs.python.org/3/
- مرجع اللغة: https://docs.python.org/3/reference/
- مكتبة قياسية: https://docs.python.org/3/library/
- أدوات التغليف (PyPA): https://packaging.python.org/
- PEP 8 (الأسلوب): https://peps.python.org/pep-0008/
- PEP 484 (Typing): https://peps.python.org/pep-0484/

