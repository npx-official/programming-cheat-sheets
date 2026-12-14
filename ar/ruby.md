# Ruby — Cheat Sheet

> Ruby 3.2+ · كل شيء كائن، وتعبيرية عالية، مع بلوكات وأصناف مفتوحة وديناميكية لطيفة.

## 1) نظرة عامة

- **النموذج:** كائني التوجه وإجرائي ووظيفي يتعايشون معًا؛ البلوكات والمكررات هي النواة الوظيفية.
- **النوع:** ديناميكي وبطيء التحديد (duck-typed). لا يوجد مدقق أنواع ساكن في اللغة نفسها؛ تظهر الأخطاء وقت التشغيل أو عبر أدوات خارجية.
- **التنفيذ:** بايت كود مفسر على آلة افتراضية. MRI (CRuby) هو المرجع؛ وJRuby/TruffleRuby يستهدفان JVM/GraalVM.
- **الذاكرة:** جامع قمامة بالتتبع (tracing GC). الأعداد الصغيرة والرموز قيم فورية؛ وبقية الكائنات على الكومة خلف `object_id`.
- **الاستخدامات:** خلفيات ويب (Rails، Sinatra، Hanami)، سكربتات وأتمتة، أدوات، معالجة بيانات، وحزم اختبارات.

| الإصدار | أبرز المزايا |
|---|---|
| 2.3 | التنقل الآمن `&.` |
| 2.5 | `Struct` مع `keyword_init: true`، و`Hash#slice` |
| 2.7 | مطابقة الأنماط (`case/in`)، وبارامترات البلوك المرقمة `_1`، وتمرير الوسائط `...` |
| 3.0 | فصل الوسائط المفتاحية عن الهاشات الموضعية، والدوال اللامتناهية |
| 3.1 | مطابقة الأنماط بسطر واحد `=>`، واختصار الهاش `{x:}`، وحزمة `debug` المدمجة |
| 3.2 | أصناف `Data`، وتمرير الوسائط المجهول |
| 3.3–3.4 | `RubyVM::YJIT.enable` وقت التشغيل، ومحلل Prism |

## 2) التثبيت وسلسلة الأدوات

```bash
# rbenv (Linux/macOS) — simple, system tools
rbenv install 3.4.1; rbenv global 3.4.1; rbenv local 3.4.1   # writes .ruby-version
# rvm — shell integration + gemsets
rvm install 3.4.1; rvm use 3.4.1 --default; rvm gemset create myapp
# Windows: RubyInstaller, or WSL + rbenv. Pin one version per project (.ruby-version).
ruby -v; ruby -c app.rb; ruby -w app.rb; ruby app.rb arg1 arg2; ruby -e 'puts 1+1'
irb; irb -r ./lib/app.rb          # REPL (stdlib); pry gem adds show-source/ls
gem list; gem install pry
```

- `gem`/RubyGems هو مدير الحزم؛ و`bundler` (`bundle`) يحل تبعيات كل مشروع عبر `Gemfile` + `Gemfile.lock` (§23).
- حزمة `debug` مدمجة منذ Ruby 3.1: ‏`binding.irb` / `binding.break` داخل الكود دون تثبيت.
- Rails إطار عمل/حزمة فوق Ruby وليس جزءًا من اللغة: ‏`gem install rails` ثم `rails new myapp`. كل ما يلي ينطبق داخل Rails أيضًا.

```ruby
#!/usr/bin/env ruby   # chmod +x app.rb to run ./app.rb night
puts "hello, #{ARGV[0] || 'world'}"
```

## 3) بنية البرنامج والتعليقات والكلمات المحجوزة

```ruby
# Line comment
=begin
Multiline comment (only at column 0, only in files)
=end
# Magic comments near the top: frozen_string_literal: true / encoding: utf-8 / typed: strict (Sorbet)
name = "ruby"; puts name   # puts adds newline; print does not; p inspects
```

تنتهي العبارات عند الأسطر الجديدة أو `;`. المسافة البادئة غير مؤثرة (الاصطلاح: مسافتان). السطر المنتهي بـ `\` أو `.` أو `+` أو `,` يكمل التعبير. أقواس الاستدعاء اختيارية — ‏`puts foo bar` يُحلَّل كـ `puts(foo(bar))`، لذا استخدم أقواسًا صريحة عند التعشيش. تعليقات توثيق YARD بصيغة `# @param name [Type] description`. ‏`__END__` ينهي نص البرنامج؛ والبيانات بعده تُقرأ عبر `DATA`.

```text
BEGIN END alias and begin break case class def defined? do else elsif
end ensure false for if in module next nil not or redo rescue retry
return self super then true undef unless until when while yield
__ENCODING__ __LINE__ __FILE__ __END__
```

## 4) الأنواع والحرفيات

كل شيء كائن، بما فيه `nil` و`true` و`false` والأعداد والرموز.

### الأنواع العددية

```ruby
42; 1_000_000; 0b1010; 0o17; 0xFF; 0d99        # Integer literals (bin/oct/hex/dec)
3.14; 1.0; 1e3; 1.5e-3                          # Float literals
Rational(3, 4); Rational("3/4"); 3r             # Rational (exact); 3r suffix => (3/1)
Complex(1, 2); 2i                               # Complex; 2i => (0+2i)
5 / 2           # => 2      Integer division (floors: -5 / 2 => -3)
5.0 / 2         # => 2.5
5.fdiv(2)       # => 2.5
Rational(5, 2)  # => (5/2)  exact
-5 % 2          # => 1      Ruby % takes the divisor's sign (like Python, unlike C)
Integer("42"); Float("1.5"); "12x".to_i         # conversions; to_i is lenient => 12
42.to_s(16)     # => "2a"
```

فضّل منشئات `Rational()`/`Complex()` الصريحة على لاحقات `r`/`i` حيث يهم الوضوح.

### النصوص والرموز

```ruby
"mutable"           # String: mutable, encoded byte/char sequence
'literal \n #{x}'   # single quotes: only \\ and \' escapes, no interpolation
:name; :"a b"; %s[symbol]   # Symbol: interned, immutable identity
"a".to_sym; :name.to_s
# frozen_string_literal: true (top of file) freezes every literal in the file;
# mutating one raises FrozenError. Recommended default.
```

الرموز مُداخَلة (interned) — ‏`:a.equal?(:a)` يعطي `true` — وهي مفاتيح الهاش وأسماء الدوال الاصطلاحية. لا تُداخل مدخلات غير موثوقة بـ `to_sym`؛ فالمفاتيح التي يتحكم بها المهاجم قد تستنفد الذاكرة.

### الحقيقة الزائفة (Truthiness)

فقط `false` و`nil` كاذبان؛ أما `0` و`0.0` و`""` و`[]` فكلها صادقة:

```ruby
if 0 then puts "zero is truthy" end
if "" then puts "empty string is truthy" end
```

### المجالات (Range) والتعابير المنتظمة (Regexp)

```ruby
(1..5).include?(3)   # inclusive range; cover? is comparison-based/faster for numbers
(1...5).to_a         # => [1,2,3,4]; (..5) and (5..) are beginless/endless (2.6+)
/^a.*z$/.match?("az"); "abc123" =~ /\d+/    # => 3 (prefer match?/match over =~)
/(?<year>\d{4})-(?<month>\d{2})/.match("2026-01")  # MatchData, named captures
'a'..'z'             # string ranges work
```

أعلام التعابير المنتظمة: `i` تجاهل الحالة، `m` النقطة تطابق السطر الجديد، `x` ممتد (تجاهل المسافات)، `o` الاستيفاء مرة واحدة. و`%r{pat}` هي الصيغة الحرفية المحددة.

## 5) المتغيرات والنطاق والثوابت

| النوع | الصيغة | النطاق |
|---|---|---|
| محلي | `name`، ‏`_x` | جسم الدالة/البلوك/الصنف الحالي؛ البلوكات تلتقط المحليات الخارجية |
| نسخة (instance) | `@name` | لكل كائن؛ غير المُهيأ يُقرأ `nil` (تحذير مع `-w`) |
| صنف | `@@name` | الصنف وأصنافه الفرعية — استخدمه بحذر |
| عام | `$stdout`، ‏`$DEBUG` | في كل مكان؛ تجنبه إلا المعرّفات الجاهزة |
| ثابت | `NAME`، ‏`Mod::CONST` | معجمي (`Module.nesting`)؛ إعادة التعيين تُحذّر مع `-w` |

```ruby
class Counter
  @@count = 0
  LIMIT = 100
  def initialize
    @count = 0        # instance variable
    local = 0         # local variable (method scope)
    @@count += 1
  end
  def bump = (@count += 1)
end
Counter::LIMIT
```

قواعد نطاق تلدغ:

- **الدوال حدود صلبة للمحليات.** المحلي المعرّف خارج `def` غير مرئي داخلها (والعكس). متغيرات النسخة/الصنف/العامة/الثوابت تعبر الدوال.
- **البلوكات تلتقط المحليات بالمرجع.** تعيين محلي خارجي داخل بلوك يعدّله؛ وبارامتر بلوك بنفس الاسم يظلله داخل البلوك فقط.
- **أجسام الأصناف نطاقات:** محلياتها غير مرئية في دوال النسخ.
- **الثوابت مراجع لا نسخ.** ‏`LIST = []` لا يمنع `LIST << 1`؛ جمّد الحاوية للثبات. إعادة التعيين تنجح لكنها تطبع `already initialized constant` مع `-w`.
- إسناد متعدد: `a, b = 1, 2`؛ ‏`first, *rest = arr`؛ ‏`a, b = b, a` للتبديل.
- مثال التظليل: `x = 1; [1].each { |x| }` يترك `x` الخارجي عند 1 (البارامتر يظلله)، بينما `[1].each { x = 2 }` يكتب الخارجي.

## 6) العوامل والأولوية

```ruby
a + b; a - b; a * b; a / b; a % b; a ** b; -a; +a
a <=> b      # spaceship: -1/0/1 or nil if incomparable; powers sort and Comparable
a == b       # value equality      a.equal?(b)  # identity (same object_id)
a === b      # case equality: case/when; Range/Class/Regexp override it
a != b; a =~ b; a !~ b   # != negates ==; =~ is match index (legacy, prefer match?)
a && b; a || b           # short-circuit; return operand values, not just booleans
a and b; a or b; not a   # low-precedence forms; avoid in new code, prefer &&/||/!
a & b; a | b; a ^ b; ~a; a << b; a >> b   # bitwise (and set-like for arrays)
a += b; a ||= b; a &&= b; a **= b          # assignment operators
value => pattern         # one-line pattern matching (3.1+), raises on mismatch
user&.profile&.name      # safe navigation &: nil-safe chain (2.3+)
```

`&.` يقصر بقية السلسلة عندما يكون المستقبِل `nil`؛ ولا يحمي من كائن غير nil تنقصه الدالة. العوامل دوال (`a + b` هو `a.+(b)`، و`a[0]` هو `a.[](0)`) ويمكن تجاوزها (§11).

### الأولوية (من الأعلى إلى الأدنى، مبسطة)

| المستوى | العوامل |
|---|---|
| 1 | `!`، ‏`~`، ‏`+` الأحادي |
| 2 | `**` (تجميعي يمينًا) |
| 3 | `-` الأحادي |
| 4 | `*`، ‏`/ `، ‏`%` |
| 5 | `+`، ‏`-` |
| 6 | `<<`، ‏`>>` |
| 7 | `&` |
| 8 | `\|`، ‏`^` |
| 9 | `>`، ‏`>=`، ‏`<`، ‏`<=` |
| 10 | `<=>`، ‏`==`، ‏`===`، ‏`!=`، ‏`=~`، ‏`!~` |
| 11 | `&&` |
| 12 | `\|\|` |
| 13 | `..`، ‏`...` |
| 14 | `?:` |
| 15 | ‏`rescue` المعدِّل |
| 16 | الإسناد (`=`، ‏`+=`، ‏`\|\|=`) |
| 17 | `defined?`، ‏`not`، ‏`and`، ‏`or` |

## 7) النصوص والنص

### الإنشاء والاستيفاء

```ruby
"dq: #{expr} interpolates, \n escapes"
'sq: #{no interpolation}'
%q(no interpolation); %Q(with #{x}); %s(symbol)
%w(alpha beta)          # Array<String>, whitespace-split, no interpolation
%W(alpha #{x} gamma)    # Array<String> with interpolation
%i(alpha beta); %I(alpha #{x})   # Arrays of Symbols
%x(echo hi)             # command output (String)
<<~HEREDOC              # squiggly: strips common leading whitespace
  text #{x}
HEREDOC
```

حرفيات `%` تقبل `()` و`[]` و`{}` و`<>` أو أي محدد غير أبجدي رقمي.

### الفهرسة والتقطيع

```ruby
s = "hello"
s[0]         # => "h" (1-char String); s[-1] => "o"
s[1..3]      # => "ell";  s[1...3] => "el";  s[1, 2] => "el" (start, length)
s[/l+/]      # => "ll"
s.index("l")     # => 2;  s.rindex("l") => 3
```

### جدول الدوال

| الدالة | التأثير |
|---|---|
| `length`/`size`، ‏`bytesize` | عدد الأحرف؛ عدد البايتات |
| `empty?`، ‏`chars`/`each_char`، ‏`bytes`/`each_byte`، ‏`codepoints` | الفراغ؛ مصفوفات/مكررات الأحرف/البايتات/نقاط الترميز |
| `include?(sub)`، ‏`start_with?(*p)`، ‏`end_with?(*p)` | اختبارات الاحتواء/البادئة/اللاحقة |
| `strip`/`lstrip`/`rstrip`، ‏`chomp` | إزالة المسافات الطرفية؛ إزالة السطر الجديد الختامي |
| `split(pat)` / `split` | التقسيم؛ بدون وسيط يقسم على المسافات |
| `upcase`، ‏`downcase`، ‏`capitalize`، ‏`swapcase`، ‏`reverse` | تحويلات الحالة/العكس |
| `tr(from,to)`، ‏`delete(chars)`، ‏`squeeze` | الترجمة، الحذف، ضغط التكرارات |
| `gsub(pat,repl)`/`sub` | استبدال الكل/الأول؛ `repl` قد يكون بلوكًا أو `"\1"` |
| `scan(pat)`، ‏`match(pat)`، ‏`match?(pat)` | كل المطابقات؛ ‏`MatchData`؛ قيمة منطقية |
| `ljust(n,pad)`/`rjust`/`center` | الحشو إلى العرض |
| `s * 3`، ‏`a + b` | تكرار (جديد)؛ إلحاق (جديد). و`<<`/`concat` يعدّلان المستقبِل |
| `format(fmt, ...)`، ‏`fmt % args` | تنسيق C: ‏`format("%s-%03d", "id", 7)` |
| `freeze`/`frozen?`، ‏`dup`/`clone` | حالة التجميد؛ نسخ (`clone` يبقي حالة التجميد) |
| `each_line` | تكرار الأسطر مع فواصلها |

### الترميز والصلاحية

```ruby
s = "café"
s.encoding       # => #<Encoding:UTF-8>
s.valid_encoding? # => true
s.bytesize       # => 5 (é is 2 bytes UTF-8); s.byteslice(0, 2) => "ca"
s.getbyte(0)     # => 99
bad = "\xFF".dup.force_encoding("UTF-8")
bad.valid_encoding?  # => false
bad.scrub            # valid string with replacement chars
s.encode("UTF-8", "ISO-8859-1")  # raises on unmappable unless invalid:/undef: :replace
```

عامل بيانات الملفات والشبكة كبايتات غير موثوقة حتى يجتاز `valid_encoding?`؛ فعمليات النص/التعابير المنتظمة ترفع `Encoding::InvalidByteSequenceError` على البيانات الفاسدة. و`force_encoding` يعيد تفسير البايتات دون تحويل (خطر إن أخطأت).

## 8) المجموعات وEnumerable

### المصفوفات

```ruby
a = [3, 1, 2]
a << 4; a.push(5); a.pop; a.shift; a.unshift(0)   # append/pop/prepend family
a.first; a.last; a.first(2); a.take(2); a.drop(2) # nil if empty (first/last)
a[0]; a[-1]; a[1..2]; a.fetch(99, :none); a.at(-1); a.dig(0, :x)
a.include?(2); a.index(2); a.count { |x| x > 1 }
a.sort; a.sort_by { |x| -x }; a.minmax; a.sum     # sum since 2.4
a.uniq; a.reverse; a.flatten; a.compact; a.join("-")
a.shuffle; a.sample(2); a.rotate(1)
a.zip([4, 5, 6])            # => [[3,4],[1,5],[2,6]] (nil-padded)
a.delete(2); a.delete_at(0); a.insert(1, 99); a.replace([1, 2])
a.each_slice(2).to_a; a.each_cons(2).to_a
a.combination(2).to_a; a.permutation(2).to_a
a.bsearch_index { |x| x >= 3 }   # on a sorted array
```

### الهاشات: مفاتيح الرموز مقابل النصوص

```ruby
h = { name: "ruby", version: 3 }   # == { :name => "ruby", :version => 3 }
h[:name]        # => "ruby"
h["name"]       # => nil  (different key!)
h.fetch(:missing, "d"); h.fetch(:missing)   # second raises KeyError
h.key?(:name); h.value?("ruby"); h.dig(:a, :b)
h.keys; h.values; h.to_a           # insertion order preserved (since 1.9)
h.merge(other); h.update(other)    # update/merge! mutate
h.slice(:name)                     # since 2.5
h.except(:version)                 # since 3.0
h.transform_values { |v| v.to_s }; h.transform_keys(&:to_s); h.invert; h.compact
counts = Hash.new(0); counts[:a] += 1
bag = Hash.new { |hash, key| hash[key] = [] }; bag[:x] << 1   # default-proc pattern
```

وحّد الاصطلاح: مفاتيح رمزية داخل Ruby، ومفاتيح نصية عند حدود JSON ‏(`transform_keys(&:to_s)` / ‏`(&:to_sym)`). لا تستخدم `Hash.new([])` أبدًا — الافتراضي المشترك القابل للتعديل يُفسد كل المفاتيح.

### المجموعات (Set)

```ruby
require "set"
s = Set[1, 2, 2, 3]        # => #<Set: {1, 2, 3}>
s << 4; s.add?(5); s.include?(2); s.delete(2)
s.union(Set[9]); s.intersection(Set[1, 9]); s.difference(Set[1])
s.subset?(Set[1, 2, 3]); s.superset?(Set[1]); s.to_a
```

### Struct وData وOpenStruct

```ruby
Point = Struct.new(:x, :y); p1 = Point.new(1, 2); p1.x = 9; p1.to_h; p1.members
Cfg = Struct.new(:host, :port, keyword_init: true)      # since 2.5
cfg = Cfg.new(host: "localhost", port: 8080)            # bad keywords raise ArgumentError
User = Data.define(:name, :age)                         # since 3.2, immutable, frozen
u = User.new(name: "night", age: 30); u.with(age: 31)   # => new User (original unchanged)
require "ostruct"; o = OpenStruct.new(name: "x"); o.name = "y"  # dynamic attrs (slower)
```

استخدم `Data` لكائنات القيمة الثابتة (وصديقة لمطابقة الأنماط أيضًا)، و`Struct` للسجلات الموضعية القابلة للتعديل، وتجنب `OpenStruct` في المسارات الساخنة.

### مزيج Enumerable

أي صنف يعرّف `each` ويضمّن `Enumerable` يحصل على:

```ruby
[1,2,3,4].map { |x| x * 2 }            # aliases: collect
[1,2,3,4].select { |x| x.even? }       # alias: filter
[1,2,3,4].reject { |x| x.even? }
[1,2,3,4].find { |x| x > 2 }           # alias: detect
[1,2,3].any? { |x| x > 2 }; [1,2,3].all? { |x| x > 0 }; [1,2,3].none? { |x| x > 9 }
%w[a b a].tally                        # => {"a"=>2,"b"=>1} since 2.7
[1,2,3,4].group_by { |x| x.even? }     # => {false=>[1,3], true=>[2,4]}
[1,2,3].each_with_object([]) { |x, acc| acc << x * 2 }
[1,2,3].reduce(0) { |acc, x| acc + x } # alias: inject; no seed => first element seeds
[1,nil,2].filter_map { |x| x }         # map+compact in one pass (3.1+)
[1,2,3].lazy.map { |x| x * 10 }.first(2)  # lazy enumerator, no intermediate arrays
```

## 9) التحكم في التدفق ومطابقة الأنماط

### الشروط (تعبيرات: تعيد قيمة الفرع المأخوذ)

```ruby
if x > 0 then "pos" elsif x == 0 then "zero" else "neg" end
unless admin? then raise "forbidden" end
puts "big" if x > 10; puts "empty" unless arr.empty?   # modifier forms
label = x > 0 ? "pos" : "neg"                          # ternary
```

### ‏case/when — يُختبر بـ `===`

‏`case expr; when pat` يختبر `pat === expr` بالترتيب: الصنف يعني `is_a?`، والمجال يعني العضوية، والتعابير المنتظمة تعني المطابقة، وغيرها يعني `==`.

```ruby
case x
when 0 then puts "zero"
when 1..9 then puts "small"
when String then puts "text"
when /^a/ then puts "starts with a"
else puts "other"
end
case                       # no subject: when-clauses are boolean conditions
when x < 0 then "neg"
else "pos"
end
```

### مطابقة الأنماط بـ case/in ‏(2.7+، وحُسّنت في 3.x)

```ruby
threshold = 18
case value
in { name: String => n, age: Integer => a } if a >= 18 then puts "#{n} adult"
in { name: String => n } then puts n
in [first, *rest] then puts first
in Integer then puts value
in [1, *middle, 3] then middle      # find pattern: contiguous subsequence
in ^threshold then puts "at threshold"   # pin: matches only if == threshold
in 1 | 2 then puts "one or two"          # alternative pattern
else puts "other"                        # without else, failure raises NoMatchingPatternError
end
point = [3, 4]; point => [x, y]      # one-line matching (3.1+): binds x, y or raises
hash => { name:, age: }             # hash shorthand binds locals
```

الحراس يستخدمون `if`/`unless` الختامية. الأنماط تتكرر داخل المصفوفات والهاشات، وتتجاهل مفاتيح الهاش الزائدة، وتفكك الكائنات المعرضة لـ `deconstruct`/`deconstruct_keys` (مثل `Data`).

### الحلقات

```ruby
while cond; end            # until cond is while !cond
loop do break if done? end # Kernel#loop; exit with break
for i in 1..5; end         # rare; leaks i into outer scope — prefer each
5.times { |i| }; 3.upto(5) { |i| }; 5.downto(1) { |i| }; 0.step(10, 2) { |i| }
i = 0; i += 1 while i < 5  # modifier while
```

### كلمات التحكم في التدفق

| الكلمة | المعنى |
|---|---|
| `next` | التكرار التالي من البلوك؛ و`next v` يحدد نتيجة ذلك التكرار (يستخدمه `map`) |
| `break` | الخروج من البلوك/الحلقة؛ و`break v` يجعل الاستدعاء المُمرِّر يعيد `v` |
| `return` | الخروج الفوري من الدالة/اللامبدا المغلفة. **في بلوك/بروسك عادي يخرج من الدالة المغلفة** |
| `redo` | إعادة بدء تكرار البلوك الحالي (دون إعادة تقييم الوسائط/الشرط) |
| `retry` | في `rescue`: إعادة بدء الجسم المحمي. يدور للأبد دون حارس |

```ruby
[1,2,3,4].map { |x| x.even? ? (next x * 10) : x }   # => [1, 20, 3, 40]
def find_first
  [1,2,3].each { |x| return x if x > 1 }  # exits find_first, not just the block
end
```

## 10) البلوكات والبروسكات واللامبدا

**البلوك** (`{ |x| }` / ‏`do |x| end`) إغلاق مجهول على الاستدعاء. و**البروك (Proc)** بلوك ككائن؛ و**اللامبدا** بروك صارم.

```ruby
def twice
  yield 1; yield 2
  block_given?                 # => true when a block was passed
end
twice { |x| puts x }

def with_block(&blk)
  blk.call(1); blk.(2); blk[3]; blk === 4   # all call the proc (& converts block to Proc)
end

pr = proc { |x| x * 2 }; pr.call(21); pr.lambda?   # => 42, false
sq = ->(x) { x * x }; sq.call(4); sq.(4)           # lambda literal: => 16, 16
inc = -> x { x + 1 }                               # lambda without parens

strict = ->(a, b) { a + b }; strict.call(1)        # ArgumentError (strict arity)
lenient = proc { |a, b| [a, b] }; lenient.call(1)  # => [1, nil] (extras dropped)
%w[a b].map(&:upcase)                              # Symbol#to_proc &:method idiom
method(:puts).to_proc                              # Method object -> proc
add = ->(a, b, c) { a + b + c }; add.curry.(1).(2).(3)  # curry fixes leading args => 6
[1, 2].map { _1 * 2 }                              # numbered params (2.7+)
```

- ‏`return` في اللامبدا يخرج من اللامبدا؛ وفي بروك غير لامبدا يخرج من الدالة المغلفة (`LocalJumpError` إن رجعت تلك الدالة). و`break v` في بلوك يجعل الاستدعاء *الممرِّر* يعيد `v`.
- إنشاء بروك من بلوك الدالة الضمني: ‏`Proc.new { }` دون بلوك يلتقطه.

## 11) الدوال

```ruby
def add(a, b = 0) = a + b                       # default arg, evaluated at call time
def greet(name, loud: false, greeting: "hi")    # keyword args with defaults
  loud ? "#{greeting} #{name}".upcase : "#{greeting} #{name}"
end
def strict_kw(name:, loud:)                     # required keywords (2.1+)
  loud ? name.upcase : name
end
def no_kw(**nil) = "no keywords"                # forbid keywords (2.7+)
def collect(*args, **opts, &blk) = [args, opts, blk]  # splat / double-splat / block
def forward(...) = inner(...)                   # argument forwarding (2.7+)
def shout = "hi".upcase                         # endless method (3.0+)
greet("night", loud: true)                      # wrong keyword => ArgumentError
```

Ruby 3.0 يفصل الهاشات الموضعية عن المفتاحية: ‏`foo({a: 1})` يمرر هاشًا موضعيًا، و`foo(a: 1)` يمرر مفتاحية؛ و`foo(**hash)` ينثر هاشًا كمفتاحية.

### تجاوز العوامل

العوامل دوال (`+ - * / % ** == != < > <= >= <=> === =~ !~ << >> & | ^ ~ ! [] []= call`، والأحادية `-@`/`+@`، والمُعيِّنات `foo=`) :

```ruby
class Vec
  attr_reader :x, :y
  def initialize(x, y); @x, @y = x, y; end
  def +(other) = Vec.new(x + other.x, y + other.y)
  def -@ = Vec.new(-x, -y)
  def ==(other) = other.is_a?(Vec) && x == other.x && y == other.y
  def [](i) = [x, y][i]
  def []=(i, v); i.zero? ? @x = v : @y = v; end
  def call = x + y
  def to_s = "(#{x},#{y})"
end
v = Vec.new(1, 2); v + Vec.new(3, 4); -v; v[0]; v[0] = 9; v.()
```

### ‏method_missing والدوال الأحادية وdefine_method

```ruby
class Dynamic
  def initialize(attrs = {}); @attrs = attrs; end
  def method_missing(name, *args)
    key = name.to_s.chomp("=").to_sym
    return @attrs[key] if @attrs.key?(key) && args.empty?
    return @attrs[key] = args.first if name.to_s.end_with?("=") && args.size == 1
    super                              # always forward unhandled names
  end
  def respond_to_missing?(name, include_private = false)  # keep respond_to? truthful
    @attrs.key?(name.to_s.chomp("=").sub(/\?\z/, "").to_sym) || super
  end
end
Dynamic.new(name: "ruby").name         # => "ruby" via method_missing

obj = Object.new
def obj.greet = "only this object"     # singleton method: one object only

class Greeter                          # define_method builds methods from blocks
  %i[formal casual].each do |kind|
    define_method("#{kind}_hello") { |name| "#{kind}: #{name}" }
  end
end
```

بلوكات `define_method` تلتقط المحليات وتستخدم صرامة البروك المتساهلة.

## 12) الكائنات: الأصناف والوحدات والرؤية

```ruby
class Account
  attr_reader :balance       # #balance
  attr_writer :owner         # #owner=
  attr_accessor :status      # both
  def initialize(owner, balance = 0)
    @owner = owner; @balance = balance
  end
  def deposit(amount) = (@balance += amount)
  def fee = 0
end

class SavingsAccount < Account   # single inheritance
  def fee = 5
  def deposit(amount)
    super(amount - fee)          # explicit super; bare super forwards all original args
  end
end
SavingsAccount.ancestors         # => [SavingsAccount, Account, Object, Kernel, BasicObject]
```

‏`initialize` دالة خاصة يستدعيها `.new` بعد `allocate`. خطّاف `self.inherited(sub)` يتفاعل مع إنشاء صنف فرعي.

### الوحدات: include / extend / prepend

```ruby
module Describable; def describe = "I am a #{self.class}"; end
module ClassMethods; def build(**row) = new(**row); end
module Logged
  def deposit(amount); puts "deposit #{amount}"; super; end
end
class User
  include Describable   # instance methods; appears AFTER User in ancestors
  extend ClassMethods   # becomes User's class methods (singleton class)
  prepend Logged        # appears BEFORE User: wraps its methods, call super to proceed
end
User.ancestors          # => [Logged, User, Describable, Object, Kernel, BasicObject]
```

- ‏`include M`: تحصل النسخ على دوال `M`. و`extend M`: على الصنف، دوال أصنافه. و`prepend M`: تزيين دون توريث فرعي (مفضل للأدوات).

### الرؤية وself والصنف الأحادي

```ruby
class Vault
  def open = combo                    # public (default)
  private def combo = "42"            # private: no explicit receiver allowed
  protected def audit(other) = other.owner   # same-family receivers only
  public def owner = @owner
end
class Vault
  class << self                       # singleton class: defines class methods
    def factory = new("x", 0)
    private def reset_internal = nil
  end
end
```

الرؤية تحكم *الاستدعاء* لا البحث (استثناء: كاتبو الخاص يسمحون بـ `self.foo = x`، ‏2.7+). و`self` هو: النسخة في دوال النسخ، والصنف في أجسام الأصناف ودوال الأصناف، و`main` في الأعلى.

### ‏Comparable عبر `<=>`

```ruby
class Version
  include Comparable
  attr_reader :parts
  def initialize(major, minor = 0); @parts = [major, minor]; end
  def <=>(other)
    return nil unless other.is_a?(Version)
    parts <=> other.parts          # Array#<=> is element-wise
  end
end
Version.new(1, 2) < Version.new(1, 10)   # Comparable gives < <= > >= == (from <=>)
```

## 13) التعميم والبطيء النوعي وStruct/Data

Ruby **لا يملك تعميمًا ساكنًا** — ‏`Array<String>` ليس صيغة Ruby. المكافئات الاصطلاحية:

- **البطيء النوعي (duck typing):** برمج مقابل بروتوكول دوال (`each`، ‏`[]`، ‏`length`) لا أنواع ملموسة.
- **Enumerable** كعقد المجموعات العام: اكتب الخوارزميات مرة مقابل `each`.
- **`Struct`/`Data`** (§8) يصفان الأشكال دون أنواع حقول.
- **Sorbet/RBS + Steep** (خارجياً) يضيفان طبقة كتابة ساكنة اختيارية؛ وقت التشغيل يتجاهلها.

```ruby
class Bag
  include Enumerable
  def initialize(items) = @items = items
  def each(&blk) = @items.each(&blk)   # gains map/select/reduce/... from Enumerable
end
Bag.new([1, 2, 3]).sum                 # => 6, no type parameters anywhere
```

## 14) الاستثناءات ومعالجة الأخطاء

```text
Exception
├── NoMemoryError / ScriptError (LoadError, SyntaxError) / SecurityError / SignalException
├── StandardError   <- bare rescue catches only this subtree
│   ├── ArgumentError, IOError(EOFError), IndexError(KeyError, StopIteration)
│   ├── NameError(NoMethodError), RangeError, RegexpError, RuntimeError(FrozenError)
│   ├── SystemCallError (Errno::*), ThreadError, TypeError, ZeroDivisionError
└── SystemExit / SystemStackError / fatal
```

```ruby
begin
  raise ArgumentError, "bad id"
rescue ArgumentError => e
  puts e.message
rescue KeyError, IndexError => e
  puts "lookup failed"
rescue => e                       # bare rescue = StandardError only
  puts e.backtrace.first(5)
else
  puts "no error"                 # only when nothing raised
ensure
  puts "always"                   # cleanup path
end

attempts = 0
begin
  attempts += 1; flaky_call
rescue StandardError
  retry if attempts < 3           # restarts the begin block
  raise
end

class NotFoundError < StandardError; end
def find_user!(id)                # begin-less rescue: whole method body protected
  raise NotFoundError, "no user #{id}" unless id&.positive?
  { id: id }
rescue NotFoundError
  nil
end

def with_cleanup                  # ensure without begin: runs on every exit path
  yield
rescue IOError then nil
ensure cleanup
end

[1, 2].each do |x|                # begin-less rescue in a block (2.6+)
  raise "boom" if x == 2
rescue StandardError => e
  puts e.message
end

raise "message"                   # RuntimeError
raise ArgumentError, "message"    # class + message
raise                             # re-raises $! inside rescue
err.full_message                  # class + message + backtrace (2.5+)
```

لا تلتقط `Exception` العاري أبدًا (يبتلع `Interrupt`/`SystemExit`). التقط أضيق الأصناف القابلة للمعالجة، وضع التنظيف في `ensure` لا مكررًا في مسار النجاح ومسار الإنقاذ.

## 15) نموذج الذاكرة وهوية الكائنات

- كل قيمة كائن له `object_id`؛ الأعداد الصغيرة والرموز قيم فورية مشفرة في فضاء المؤشرات (دون تخصيص كومة).
- الفتحات تحمل **مراجع**: ‏`b = a` يرادف؛ و`b << 3` مرئي عبر `a`. ‏`dup` = نسخة سطحية (غير مجمدة)، و`clone` = نسخة سطحية تبقي حالة التجميد.
- لا مؤشرات للمستخدم؛ و`instance_eval`/الانعكاس/`singleton_class` هي مخارج الهرب. GC تلقائي بالتتبع؛ لا `free` يدوي. اضبط فقط بقياسات (`GC.stat`، متغيرات `RUBY_GC_*`، ‏`GC.config` ‏3.5+).
- أعد استخدام المخازن المؤقتة في الحلقات الساخنة، وفضّل `each_with_object`/المكررات الكسولة على الوسائط الكبيرة، وجمّد الثوابت. ‏`ObjectSpace.each_object`/`memsize_of` أدوات تصحيح؛ و`WeakRef` ‏(`require "weakref"`) مراجع غير محتفظة.
- فحص الهوية: `a = [1,2]; b = a; b << 3` يجعل `a # => [1,2,3]` (مرادف)؛ و`a.equal?(b)` هو `true`، بينما `a.dup` ينسخ دون تجميد.

## 16) الإدخال/الإخراج والملفات

### مجاري وحدة التحكم

```ruby
puts "line"; print "raw"; p [1, "x"]; warn "to stderr"   # $stdout/$stderr
line = $stdin.gets        # nil at EOF — always line&.chomp
ARGF.each_line { |l| }    # CLI-named files (or stdin)
require "pp"; pp complex_obj   # pretty inspect
```

### الملفات والأوضاع والمجلدات

الأوضاع: `r` قراءة، `r+` قراءة/كتابة، `w` كتابة مع اقتطاع، `w+`، ‏`a` إلحاق، `a+`، ‏`x` إنشاء حصري، `b` ثنائي، `t` نصي.

```ruby
text = File.read("data.txt"); File.write("out.txt", "hi\n")
File.binread("blob.bin"); File.binwrite("blob.bin", bytes)
File.open("data.txt", "r") { |f| f.each_line { |l| puts l.chomp } }  # block auto-closes
File.foreach("data.txt") { |l| }; File.readlines("data.txt", chomp: true)
File.open("log.txt", "a") { |f| f.puts "entry" }
File.open("x.txt", "r+:UTF-8") { |f| }          # mode + encoding suffix
Dir["src/**/*.rb"]; Dir.entries(".")
File.exist?("app.rb"); File.file?("f"); File.directory?("d")
File.size("app.rb"); File.mtime("app.rb"); File.expand_path("app.rb")
File.join("a", "b"); File.basename("a/b.rb", ".rb"); File.dirname("a/b.rb"); File.extname("b.rb")
require "fileutils"
FileUtils.mkdir_p("a/b"); FileUtils.cp("s", "d"); FileUtils.mv("a", "b"); FileUtils.rm_rf("tmp")
```

### ‏Pathname وStringIO والملفات المؤقتة

```ruby
require "pathname"
root = Pathname.new("data"); file = root / "file.txt"
file.exist?; file.read; file.write("c"); file.realpath
Pathname.new("a/b/../c").cleanpath      # => "a/c"

require "stringio"
io = StringIO.new("hello\nworld"); io.each_line { |l| }
io.rewind; io.string                    # => "hello\nworld" (in-memory)

require "tempfile"
Tempfile.create("scratch") { |f| f.write("tmp"); f.rewind; f.read }  # auto-removed
```

استهلك دائمًا صيغ البلوك أو `close` في `ensure` — المقابض المسربة تستنفد الواصفات (`Errno::EMFILE`).

## 17) التسلسل: JSON وYAML وCSV وMarshal

```ruby
require "json"
data = JSON.parse('{"a":1,"b":[2,3]}')                 # string keys
data = JSON.parse('{"a":1}', symbolize_names: true)    # => {a: 1}
JSON.generate({ a: 1 }); JSON.pretty_generate({ a: 1, b: [2] })

require "yaml"
YAML.safe_load(File.read("config.yml"), permitted_classes: [Date])  # Psych 4 / Ruby 3.1+ default
YAML.dump({ a: 1 }); YAML.safe_load(y, aliases: true)   # aliases need explicit opt-in

require "csv"
CSV.parse("a,b\n1,2\n", headers: true).map(&:to_h)    # => [{"a"=>"1","b"=>"2"}]
CSV.generate { |csv| csv << %w[a b]; csv << [1, 2] }
CSV.foreach("data.csv", headers: true) { |row| row["a"] }

# Marshal — Ruby-native binary. NEVER Marshal.load untrusted input (RCE via gadgets):
blob = Marshal.dump([1, "x", { a: 1 }]); Marshal.load(blob)   # trusted dumps only
```

‏`JSON.parse` يعطي بيانات عادية فقط؛ المفاتيح الرمزية اختيارية. و`YAML.load` هو `safe_load` منذ Psych 4 — مرر `permitted_classes` صراحة مع ذلك. أبقِ Marshal داخل حدود الثقة تمامًا.

## 18) التزامن: الخيوط والأقفال وRactors

قفل VM العالمي في CRuby يعني أن الخيوط الحسابية لا تتوزع على النوى، لكن خيوط الإدخال/الإخراج تحرر القفل أثناء الانتظار. Ractors ‏(3.0+) يعزلون الذاكرة لتوازٍ حقيقي.

```ruby
t = Thread.new { sleep 0.1; 42 }
t.join; t.value                        # => 42 (value = block return; join waits)
Thread.current[:request_id] = 123      # Thread#[] is fiber-local storage

mutex = Mutex.new; counter = 0
5.times.map { Thread.new { mutex.synchronize { counter += 1 } } }.each(&:join)
counter                                # => 5

queue = Queue.new                      # thread-safe FIFO
queue << :job; queue.pop               # pop blocks when empty
queue.close                            # 3.x: pops drain to nil after close

cv = ConditionVariable.new             # signal/wait partner for a Mutex
mutex.synchronize { cv.wait(mutex) }   # releases mutex while waiting
mutex.synchronize { cv.broadcast }     # wake all waiters (signal wakes one)

fiber = Fiber.new { Fiber.yield 1; Fiber.yield 2 }   # cooperative coroutines
fiber.resume                           # => 1; fiber.resume => 2

r = Ractor.new(21) { |n| n * 2 }       # isolated memory, message passing only
r.take                                 # => 42
```

احصل على الأقفال بترتيب ثابت، وأبقِ المقاطع الحرجة صغيرة، وفضّل `Monitor` (قابل لإعادة الدخول) عند إمكانية إعادة الدخول. ‏`Thread.kill` يتخطى `ensure` بشكل موثوق — لا تستخدمه للتنظيف أبدًا.

## 19) الشبكات

### ‏URI وعميل HTTP

```ruby
require "uri"; require "net/http"
uri = URI.parse("https://example.com:8443/p?q=1#f")
uri.scheme; uri.host; uri.port; uri.path; uri.query; uri.fragment
URI.join("https://example.com/a/", "b")        # => https://example.com/a/b
URI.encode_www_form({ q: "a b", page: 2 }); URI.decode_www_form("q=a+b")

res = Net::HTTP.get_response(URI("https://example.com/"))
res.code; res.body; res["content-type"]        # code is a String

Net::HTTP.start("example.com", 443, use_ssl: true, open_timeout: 5, read_timeout: 10) do |http|
  req = Net::HTTP::Get.new("/index.html"); req["Accept"] = "application/json"
  data = JSON.parse(http.request(req).body)
end
Net::HTTP.post_form(URI("https://example.com/api"), { name: "widget", qty: "3" })
```

حدد دائمًا `open_timeout`/`read_timeout` (الافتراضات قد تعلق العمال للأبد). التحقق من TLS مفعّل افتراضيًا — لا تستخدم `VERIFY_NONE` خارج التطوير. لعملاء الإنتاج (إعادة محاولة، تجميع) فضّل حزمتي `faraday`/`httparty`.

### مقابس TCP/UDP

```ruby
require "socket"
server = TCPServer.new("127.0.0.1", 9292)
loop do                                        # threaded server sketch
  client = server.accept
  Thread.new(client) { |c| c.puts "hello"; c.close }
end
sock = TCPSocket.new("127.0.0.1", 9292)        # client
sock.puts "ping"; sock.gets; sock.close
```

UDP عبر `UDPSocket` بالمثل: ‏`udp.send("ping", 0, host, port)` و`data, addr = udp.recvfrom(64)`. خوادم HTTP للإنتاج: Puma عبر Rack ‏(`puma`، ‏`rackup`)، لا حلقات مقابس مكتوبة يدويًا.

## 20) الوقت والرياضيات والعشوائية والترميز وENV وARGV

### الوقت والتواريخ

```ruby
require "time"; require "date"
now = Time.now; utc = Time.utc(2026, 1, 15, 12, 30, 0)
Time.at(1_700_000_000); Time.parse("2026-01-15 12:30:00 +09:00")
now.strftime("%Y-%m-%d %H:%M:%S"); now.strftime("%F %T %z"); now.strftime("%s")
now.to_i; now.to_f; now + 3600; Time.now - utc    # +/- => Time; difference => seconds
now.year; now.month; now.day; now.wday            # wday 0=Sunday
now.iso8601; Time.iso8601("2026-01-15T12:30:00Z")  # require "time"

today = Date.today; Date.new(2026, 1, 15); Date.parse("2026-01-15")
today.next_day; today.next_week; today.next_month; today.next_year
today >> 1; today + 7                             # => Date
(Date.today - Date.new(2026, 1, 1)).to_i          # Rational days -> Integer
DateTime.now; DateTime.parse("2026-01-15T12:30:00+09:00")
today.monday?                                     # Date predicates
```

المكتبة القياسية **بلا قاعدة بيانات مناطق زمنية**: ‏`Time`/`Date` يستخدمان `ENV["TZ"]`/وقت النظام المحلي. المناطق المسماة (`Time.zone`) من ActiveSupport/Rails. خزّن UTC ‏(`Time.now.utc`) وحوّل عند العرض فقط. التوجيهات: `%Y %y %m %d %H %M %S`، و`%F`=`%Y-%m-%d`، و`%T`=`%H:%M:%S`، و`%z` إزاحة، و`%Z` اسم، و`%A/%a` يوم، و`%B/%b` شهر، و`%j` يوم السنة، و`%s` إبوك.

### الرياضيات والعشوائية والتجزئة/الترميز

```ruby
Math.sqrt(2); Math.log(100, 10); Math.log2(8); Math.hypot(3, 4); Math::PI
(3.5).ceil; (3.5).floor; 2.5.round(half: :up)

srand(42); rand(10); rand(1.0); [1,2,3].sample     # PRNG — reproducible, NOT secure
require "securerandom"
SecureRandom.uuid; SecureRandom.hex(16); SecureRandom.alphanumeric(20)
SecureRandom.urlsafe_base64(24)

require "digest"
Digest::SHA256.hexdigest("hello"); Digest::SHA256.file("f.bin").hexdigest
Digest::MD5.hexdigest("x")          # checksums only — never password hashes

require "base64"
Base64.strict_encode64("hello"); Base64.decode64("aGVsbG8=")
Base64.urlsafe_encode64(bytes); Base64.urlsafe_decode64(str)
"deadbeef".pack("H*"); "hello".unpack1("H*")       # hex decode/encode
require "openssl"; OpenSSL::HMAC.hexdigest("SHA256", key, data)
```

كلمات المرور: حزم bcrypt/argon2 أو `has_secure_password` في Rails — التجزئات السريعة مجاميع تحقق فقط. الرموز/UUID: ‏`SecureRandom` فقط.

### ‏ENV وARGV وأكواد الخروج

```ruby
ENV.fetch("DATABASE_URL")         # raises KeyError if missing (fail fast)
ENV.fetch("PORT", "3000"); ENV["DEBUG"] = "1"; ENV.key?("CI")
ARGV; $PROGRAM_NAME               # CLI args; program name ($0)
exit(0); exit(1); abort("msg")    # abort: stderr + exit(1)
at_exit { cleanup }

require "optparse"
opts = {}
OptionParser.new do |o|
  o.on("-p PORT", "--port PORT", Integer) { |v| opts[:port] = v }
  o.on("-v", "--verbose") { opts[:verbose] = true }
end.parse!
```

## 21) جولة في المكتبة القياسية

| ‏`require` | ما يعطيه |
|---|---|
| `set` | مجموعات `Set` الفريدة غير المرتبة (§8) |
| `pathname` | مسارات كائنات `Pathname` (§16) |
| `fileutils` | ‏`cp/mv/rm_rf/mkdir_p/touch` |
| `tempfile` | مساحة خدش `Tempfile` و`Dir.mktmpdir` |
| `open3` | عمليات فرعية `Open3.capture3/popen3` (انظر المقتطف أدناه) |
| `optparse` | تحليل خيارات CLI ‏(§20) |
| `logger` | مستويات `Logger` وتدوير: `Logger.new(path, 5, 1_048_576)` |
| `securerandom`، ‏`digest`، ‏`openssl`، ‏`base64` | رموز، تجزئات/HMAC، ‏Base64 ‏(§20) |
| `erb` | ‏`ERB.new(tpl).result(binding)`؛ اهرب بـ `ERB::Util.html_escape` |
| `json`، ‏`yaml`، ‏`csv` | التسلسل (§17) |
| `uri`، ‏`net/http`، ‏`socket` | URLs وHTTP وTCP/UDP ‏(§19) |
| `date`، ‏`time` | تحليل `Date`/`DateTime`/`Time` ‏(§20) |
| `stringio`، ‏`ostruct` | إدخال/إخراج ذاكري؛ كائنات سمات ديناميكية |
| `benchmark` | ‏`Benchmark.realtime/bm` ‏(§25) |
| `pp` | ‏`inspect` جميل للبيانات المتداخلة |
| `find` | ‏`Find.find(path) {}` مشاوير تكرارية |
| `forwardable`، ‏`delegate` | تفويض `Forwardable`؛ ‏`DelegateClass` |
| `monitor` | قفل `Monitor` قابل لإعادة الدخول |
| `weakref` | ‏`WeakRef` ‏(§15) |
| `shellwords` | اقتباس آمن `Shellwords.escape/split` |
| `cgi` | ‏`CGI.escapeHTML/escape` (تجنب أجزاء الخادم) |

```ruby
require "open3"
out, err, status = Open3.capture3("git", "status", "--short")  # array form: no shell
out2, _e, st = Open3.capture2("echo", "hi")
warn "failed #{st.exitstatus}" unless st.success?
```

ERB العادي **لا** يهرّب `<%= %>` تلقائيًا (قوالب Rails تفعل) — اهرب بيانات المستخدم صراحة.

## 22) الاختبارات

### ‏Minitest (مدمج)

```ruby
require "minitest/autorun"
class UserTest < Minitest::Test
  def setup = @user = User.new(name: "night")
  def test_name
    assert_equal "night", @user.name
    refute_nil @user.name
    assert_includes @user.name, "night"
    assert_operator @user.name.length, :>, 0
    assert_in_delta 3.14, Math::PI, 0.01
  end
  def test_raises
    err = assert_raises(ArgumentError) { User.new }
    assert_match(/name/, err.message)
  end
end
```

التشغيل: ‏`ruby test/user_test.rb`، ‏`ruby -Itest test/user_test.rb -n test_name`، ‏`bundle exec rake test` ‏(§29). أسلوب المواصفات: ‏`describe/it` مع `_(actual).must_equal expected`. تجهيزات Rails هي YAML تحت `test/fixtures/*.yml` يحمّلها إطار Rails؛ وMinitest العادي يبني البيانات في `setup`.

### أساسيات RSpec

```ruby
RSpec.describe User do
  subject(:user) { described_class.new(name: "night") }
  describe "#greeting" do
    it "greets by name" do
      expect(user.greeting).to eq("hello night")
    end
    it "raises for blank names" do
      expect { described_class.new(name: "") }.to raise_error(ArgumentError, /name/)
    end
  end
  context "loud mode" do
    it { is_expected.to respond_to(:greeting) }
  end
end
```

```bash
bundle exec rspec; bundle exec rspec spec/user_spec.rb:12; bundle exec rspec --format documentation
```

المحاكاة: ‏RSpec ‏`allow(x).to receive(:m).and_return(v)`، ‏`expect(x).to receive(:m).once`؛ وMinitest ‏`minitest/mock` ‏(`stub`/`expect` بواجهة مختلفة). التغطية عبر حزمة `simplecov` لا المكتبة القياسية.

## 23) ‏Bundler والحزم وهيكل المشروع

```ruby
# Gemfile
source "https://rubygems.org"
ruby "3.4.1"
gem "rails", "~> 7.1"          # >= 7.1, < 8.0
gem "faraday"; gem "pg", ">= 1.5"
group :development, :test do
  gem "rspec"; gem "rubocop", require: false
end
group :test do
  gem "simplecov", require: false
end
```

```bash
bundle install; bundle lock; bundle update pg; bundle add faraday
bundle exec rspec; bundle exec rubocop -a   # exec pins the locked environment
bundle clean; bundle audit check            # bundle-audit gem: known-vuln deps
gem build mygem.gemspec; gem push mygem-0.1.0.gem; gem yank rubygems.org mygem 0.1.0
```

التزم بـ `Gemfile.lock` للتطبيقات (نشر قابل للتكرار)؛ المكتبات تتجاهله عادة في git. مواصفة الحزمة (gemspec) تعلن الاسم/الإصدار/التبعيات/الملفات للنشر.

```text
myapp/ Gemfile Gemfile.lock .ruby-version
lib/myapp.rb      # entry; $LOAD_PATH.unshift File.expand_path("lib", __dir__)
bin/myapp         # executable CLI (shebang + chmod +x)
test/ or spec/    Rakefile   README.md
```

داخل الحزمة استخدم `require_relative`؛ وللمكتبة القياسية/الحزم `require` عاديًا.

## 24) تصحيح الأخطاء والتنميط

```ruby
require "debug"            # bundled since 3.1
def calc(x)
  binding.irb              # IRB console here: locals, stepping, evaluation
  binding.break            # break point for the debug console
  x * 2
end
# Alternatives: require "pry"; binding.pry  |  require "byebug"; byebug
```

```bash
ruby -w app.rb; ruby -c app.rb; ruby -d app.rb   # warnings / syntax / $DEBUG
irb -r ./lib/app.rb
bundle exec rubocop -a                          # lint + autofix
```

‏`p`/`pp` يتفوقان على `puts` للتصحيح (يُظهران `nil` والاقتباسات والأصناف والتداخل). لبيانات المكدس: ‏`e.backtrace`، ‏`e.full_message`، ‏`caller`، وخطافات `TracePoint.new(:call, :return, :raise) { |tp| }` وقت التشغيل. المنمطات: حزمتا `stackprof` (أخذ عينات: `StackProf.run(mode: :cpu) {}`) و`ruby-prof`؛ و`Benchmark` للتوقيت الدقيق. نمّط دائمًا ببيانات واقعية.

## 25) الأداء

- **النصوص المجمدة:** التعليق `# frozen_string_literal: true` لكل ملف أو `--enable-frozen-string-literal`؛ جمّد الثوابت المشتركة. الحرفيات المتطابقة تُزال تكراريتها.
- **بناء النصوص:** ‏`s += x` في حلقة يخصص في كل تكرار — استخدم `<<`/`concat` أو `StringIO` أو اجمع ثم `join`. الاستيفاء لمرة واحدة على ما يرام.
- **YJIT:** ‏`--yjit` عند البدء، أو `RubyVM::YJIT.enable` وقت التشغيل (3.3+)؛ تحقق بـ `RubyVM::YJIT.enabled?`. تكلفة بدء صغيرة ومكاسب كبيرة للخدمات الطويلة.
- **GC:** ‏`GC.compact` ‏(2.7+) يزيل التجزئة أثناء الفترات الهادئة؛ اضبط `RUBY_GC_*` فقط بعد أن يُظهر `GC.stat` مشكلة حقيقية.
- **المجموعات:** ‏`each_with_object`/الكسل فوق الوسائط؛ ‏`reverse_each`؛ مفاتيح رمزية (مداخَلة)؛ `Set` لـ `include?` المتكرر؛ `bsearch_index` للبحث المرتب.
- **الاستثناءات ليست تحكمًا في التدفق:** الإنقاذ في الحلقات الساخنة بطيء — تحقق أولًا (`fetch(k, d)`، ‏`dig`، ‏`key?`).
- قِس بـ `benchmark-ips` ‏(`x.report(name) {}`؛ إحماء + تكرارات). المكاسب الخوارزمية (`O(n²)→O(n)`) تفوق التحسينات الدقيقة.

## 26) الأمن

- **`eval`/`instance_eval`/`class_eval`:** تنفيذ نصوص ككود — لا على مدخلات مستخدم أبدًا. حلّل البيانات (JSON/YAML-safe) بدل تقييمها.
- **`send` مقابل `public_send`:** ‏`send` يتجاوز الخصوصية. الإرسال على أسماء يتحكم بها المستخدم يحتاج `public_send` + قائمة سماح؛ و`obj.send(params[:action])` هو تنفيذ كود عن بعد (RCE).
- **Marshal / YAML:** ‏`Marshal.load` يبني كائنات اعتباطية (RCE عبر سلاسل أدوات) — بيانات موثوقة فقط (§17). وYAML هو `safe_load` افتراضيًا منذ Psych 4؛ أبقِ الأسماء المستعارة مغلقة و`permitted_classes` صريحًا.
- **حقن SQL:** عناصر نائبة فقط — ‏`DB.execute("... WHERE id = ?", id)`، ‏`User.where("email = ?", email)`، والأكثر أمانًا `User.where(email: email)`. لا تستوفِ SQL نصيًا أبدًا.
- **حقن الشل:** الصيغة المصفوفية دون شل: ‏`system("ping", host)`، ‏`Open3.capture3("ping", host)` ‏(§21). إن لزم شل: ‏`Shellwords.escape(host)`.
- **الأسرار:** ‏`ENV.fetch("API_KEY")` ‏(§20)؛ ملفات `.env` متجاهلة في git؛ دوّر ما لامس سجل الالتزامات. الرموز/كلمات المرور: ‏`SecureRandom` ‏+ bcrypt/argon2 ‏(§20).
- **التبعيات:** ‏`bundle audit` في CI ‏(§23). **المسارات/الروابط:** ‏`File.expand_path` + فحص بادئة قاعدة (ارفض `..`)؛ تحقق من أهداف إعادة التوجيه؛ TLS مفعّل (§19).

## 27) الاصطلاحات والأسلوب

- ‏`snake_case` للمحليات والدوال، و`CamelCase` للأصناف والوحدات، و`SCREAMING_SNAKE` للثوابت، و`@ivar`، ‏`@@cvar`، ‏`$gvar`.
- الدوال المسندة تنتهي بـ `?` ‏(`empty?`)؛ ودوال البانغ تنتهي بـ `!` — اصطلاح للمتغير الموضعي (`sort!`، ‏`upcase!`). لاحظ أن بعض بانغات `String` تعيد `nil` عند عدم تغير؛ راجع التوثيق.
- مسافتان للمسافة البادئة، بلا تابات، فواصل ختامية، أقواس صريحة عند التعشيش. فضّل المكررات على حلقات `for`/`while` بالفهرس، والوحدات/التركيب على التوريث عند الكفاية، والتعبيرات (نتائج `if`/`case`) على متغيرات الأعلام.
- مستقبلات ضمنية لنداءات الخاص؛ و`self.` صريحة فقط للمُعيّنات ودوال الأصناف والإزالة الالتباس.
- جمّد افتراضيًا: التعليق السحري + `.freeze` على الثوابت/المجموعات المشتركة.
- RuboCop هو المنفذ الاصطلاحي الفعلي: اشحن `.rubocop.yml`، وشغّل `bundle exec rubocop -a` في CI.

```ruby
# frozen_string_literal: true
class Greeter
  DEFAULT = "hello".freeze
  def initialize(name = DEFAULT, loud: false); @name, @loud = name, loud; end
  def greet = @loud ? @name.upcase : @name
  def empty? = @name.empty?
end
```

## 28) الأخطاء الشائعة

| الخطأ | السبب | الحل |
|---|---|---|
| `0` / `""` صادقان | فقط `false`/`nil` كاذبان | اختبر `== 0` و`empty?` و`nil?` صراحة |
| `5 / 2 # => 2` | قسمة صحيحة (أرضية) | `5.fdiv(2)`، ‏`5.0 / 2`، ‏`Rational(5, 2)` |
| `==` مقابل `equal?` | قيمة مقابل هوية (`object_id`) | `==` للقيم؛ `equal?` للكائن نفسه فقط |
| مفاتيح رموز مقابل نصوص | ‏`:a` ≠ `"a"` في الهاشات | وحّد؛ حوّل عند الحدود |
| ثوابت قابلة للتعديل | ‏`LIST = []; LIST << x` يعدّل حالة مشتركة | ‏`LIST = [].freeze` |
| `return` في بلوك/بروسك | يخرج من *الدالة* المغلفة | ‏`next` في البلوكات؛ لامبدا للرجوع المحلي للدالة |
| مفاجأة `break` | ‏`each` يعيد المستقبِل؛ و`break v` يعيد `v` | اعرف المكرر؛ التقط يدويًا عند الشك |
| غياب `else` / سقوط إلى nil | ‏`case/when` يعيد `nil` بصمت عند عدم المطابقة (`when` يختبر `pat === x`)؛ و`case/in` يرفع | أضف `else` دائمًا؛ رتب الأنماط الخاصة أولًا |
| ‏`Hash.new([])` | مصفوفة واحدة مشتركة لكل المفاتيح | ‏`Hash.new { \|h, k\| h[k] = [] }` |
| مرادفة `String#<<` | ‏`b = a; b << x` يغير `a` | ‏`a + x` (جديد) أو `a.dup << x` |
| إغلاقات البلوك | تلتقط المحليات بالمرجع | مرر القيم صراحة عند أهمية المشاركة |
| حلقات `redo`/`retry` | حلقات لا نهائية دون حراس | عداد + خروج صريح |
| عمى `rescue` العاري | يلتقط فقط شجرة `StandardError` | التقط ضيقًا؛ لا `Exception` عاري أبدًا |
| ‏`method_missing` وحده | ‏`respond_to?` يكذب، والبطيء النوعي ينكسر | عرّف أيضًا `respond_to_missing?` ‏(§11) |
| المفتاحية مقابل الهاش (Ruby 3) | ‏`{a: 1}` ≠ ‏`a: 1` لدوال `**opts` | ‏`foo(**hash)` للنثر كمفتاحية |
| ‏`gets.chomp` عند EOF | ‏`gets` يعيد `nil`؛ و`nil.chomp` يرفع | ‏`gets(chomp: true)` أو `&.` |
| تسلسلات بايت فاسدة | عمليات التعابير المنتظمة ترفع `Encoding::InvalidByteSequenceError` | ‏`scrub` / ‏`encode(invalid: :replace)` ‏(§7) |
| فرز أنواع مختلطة | ‏`<=>` يعيد `nil` ← ‏`ArgumentError` | أنواع متجانسة أو `sort_by` بمفتاح |

## 29) ملحق الأوامر

```bash
# Versions: rbenv install/local 3.4.1 | rvm install/use 3.4.1 --default
# Run/REPL: ruby -v | -c | -w | -d app.rb; ruby app.rb args; ruby -e 'puts 1'; irb [-r file]
# Runtime flags: --yjit | --enable-frozen-string-literal | --debug
# Gems: gem list/install/update; gem build/push/yank
# Bundler: init install lock update add exec clean; bundle audit check
# Lint/test: bundle exec rubocop [-a]; rake test; rspec [file:line] [--format documentation]
# One-liners: ruby app.rb; TESTOPTS="-v" bundle exec rake test
```

## 30) الموارد الرسمية

- توثيق نواة Ruby: https://docs.ruby-lang.org/en/
- Ruby-Doc (مرجع النواة + المكتبة القياسية): https://ruby-doc.org/
- موقع لغة Ruby (تنزيلات وأخبار وإصدارات): https://www.ruby-lang.org/en/documentation/
- RubyGems: https://rubygems.org/ · ‏Bundler: https://bundler.io/


