# Ruby — Cheat Sheet

> Ruby 3.2+ · Everything is an object, highly expressive, with blocks, open classes, and gentle dynamism.

## 1) Overview

- **Paradigm:** object-oriented, procedural, and functional styles coexist; blocks and iterators are the functional core.
- **Typing:** dynamic and duck-typed. No static type checker in the language; errors surface at runtime or via external tools.
- **Execution:** interpreted bytecode on a VM. MRI (CRuby) is the reference; JRuby/TruffleRuby target JVM/GraalVM workloads.
- **Memory:** tracing garbage collector. Small integers/symbols are immediate values; other objects live on the heap behind an `object_id`.
- **Uses:** web backends (Rails, Sinatra, Hanami), scripts/automation, tooling, data processing, test suites.

| Version | Notable features |
|---|---|
| 2.3 | Safe navigation `&.` |
| 2.5 | `Struct` `keyword_init: true`, `Hash#slice` |
| 2.7 | Pattern matching (`case/in`), numbered block params `_1`, forwarding `...` |
| 3.0 | Keyword/positional-hash separation, endless methods |
| 3.1 | One-line pattern `=>`, hash shorthand `{x:}`, bundled `debug` gem |
| 3.2 | `Data` classes, anonymous argument forwarding |
| 3.3–3.4 | Runtime `RubyVM::YJIT.enable`, Prism parser |

## 2) Install & Toolchain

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

- `gem`/RubyGems is the package manager; `bundler` (`bundle`) resolves per-project dependencies via `Gemfile` + `Gemfile.lock` (§23).
- The `debug` gem is bundled since Ruby 3.1: `binding.irb` / `binding.break` in code, no install needed.
- Rails is a framework/gem on top of Ruby, not part of the language: `gem install rails`, `rails new myapp`. Everything below applies inside Rails too.

```ruby
#!/usr/bin/env ruby   # chmod +x app.rb to run ./app.rb night
puts "hello, #{ARGV[0] || 'world'}"
```

## 3) Program Structure, Comments & Keywords

```ruby
# Line comment
=begin
Multiline comment (only at column 0, only in files)
=end
# Magic comments near the top: frozen_string_literal: true / encoding: utf-8 / typed: strict (Sorbet)
name = "ruby"; puts name   # puts adds newline; print does not; p inspects
```

Statements end at newlines or `;`. Indentation is insignificant (convention: 2 spaces). A trailing `\`, `.`, `+`, or `,` continues the expression. Parentheses on calls are optional — `puts foo bar` parses as `puts(foo(bar))`, so use explicit parens when nesting calls. YARD doc comments use `# @param name [Type] description`. `__END__` ends program text; trailing data is readable via `DATA`.

```text
BEGIN END alias and begin break case class def defined? do else elsif
end ensure false for if in module next nil not or redo rescue retry
return self super then true undef unless until when while yield
__ENCODING__ __LINE__ __FILE__ __END__
```

## 4) Types & Literals

Everything is an object, including `nil`, `true`, `false`, numbers, and symbols.

### Numeric types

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

Prefer `Rational()`/`Complex()` constructors over `r`/`i` suffixes where intent matters.

### Strings and symbols

```ruby
"mutable"           # String: mutable, encoded byte/char sequence
'literal \n #{x}'   # single quotes: only \\ and \' escapes, no interpolation
:name; :"a b"; %s[symbol]   # Symbol: interned, immutable identity
"a".to_sym; :name.to_s
# frozen_string_literal: true (top of file) freezes every literal in the file;
# mutating one raises FrozenError. Recommended default.
```

Symbols are interned (`:a.equal?(:a)` → `true`) and are the idiomatic hash keys/method names. Do not intern untrusted input with `to_sym` — attacker-controlled keys can exhaust memory.

### Truthiness

Only `false` and `nil` are falsy; `0`, `0.0`, `""`, `[]` are all truthy:

```ruby
if 0 then puts "zero is truthy" end
if "" then puts "empty string is truthy" end
```

### Ranges and Regexps

```ruby
(1..5).include?(3)   # inclusive range; cover? is comparison-based/faster for numbers
(1...5).to_a         # => [1,2,3,4]; (..5) and (5..) are beginless/endless (2.6+)
/^a.*z$/.match?("az"); "abc123" =~ /\d+/    # => 3 (prefer match?/match over =~)
/(?<year>\d{4})-(?<month>\d{2})/.match("2026-01")  # MatchData, named captures
'a'..'z'             # string ranges work
```

Regexp flags: `i` ignore-case, `m` dot matches newline, `x` extended (ignore whitespace), `o` interpolate once. `%r{pat}` is the delimited literal form.

## 5) Variables, Scope & Constants

| Kind | Syntax | Scope |
|---|---|---|
| Local | `name`, `_x` | Current method/block/class body; blocks capture outer locals |
| Instance | `@name` | Per object; uninitialized reads as `nil` (warning under `-w`) |
| Class | `@@name` | Class and subclasses — use sparingly |
| Global | `$stdout`, `$DEBUG` | Everywhere; avoid except predefined ones |
| Constant | `NAME`, `Mod::CONST` | Lexical (`Module.nesting`); reassignment warns under `-w` |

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

Scope rules that bite:

- **Methods are hard boundaries for locals.** A local defined outside `def` is invisible inside it (and vice versa). Instance/class/global/constant variables cross methods.
- **Blocks close over locals by reference.** Assigning an outer local inside a block mutates it; a block parameter with the same name shadows it inside the block only.
- **Class bodies are scopes:** their locals are not visible in instance methods.
- **Constants are references, not copies.** `LIST = []` still allows `LIST << 1`; freeze the container for immutability. Reassignment succeeds but prints `already initialized constant` under `-w`.
- Multiple assignment: `a, b = 1, 2`; `first, *rest = arr`; `a, b = b, a` swap.
- Shadowing example: `x = 1; [1].each { |x| }` leaves outer `x` at 1 (param shadows), while `[1].each { x = 2 }` writes the outer `x`.

## 6) Operators & Precedence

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

`&.` short-circuits the rest of the chain when the receiver is `nil`; it does not guard against a non-nil object missing the method. Operators are methods (`a + b` is `a.+(b)`, `a[0]` is `a.[](0)`) and can be overridden (§11).

### Precedence (high → low, simplified)

| Level | Operators |
|---|---|
| 1 | `!`, `~`, unary `+` |
| 2 | `**` (right-associative) |
| 3 | unary `-` |
| 4 | `*`, `/`, `%` |
| 5 | `+`, `-` |
| 6 | `<<`, `>>` |
| 7 | `&` |
| 8 | `\|`, `^` |
| 9 | `>`, `>=`, `<`, `<=` |
| 10 | `<=>`, `==`, `===`, `!=`, `=~`, `!~` |
| 11 | `&&` |
| 12 | `\|\|` |
| 13 | `..`, `...` |
| 14 | `?:` |
| 15 | modifier `rescue` |
| 16 | assignment (`=`, `+=`, `\|\|=`) |
| 17 | `defined?`, `not`, `and`, `or` |

## 7) Strings & Text

### Creation and interpolation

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

`%` literals accept `()`, `[]`, `{}`, `<>`, or any non-alphanumeric delimiter.

### Indexing and slicing

```ruby
s = "hello"
s[0]         # => "h" (1-char String); s[-1] => "o"
s[1..3]      # => "ell";  s[1...3] => "el";  s[1, 2] => "el" (start, length)
s[/l+/]      # => "ll"
s.index("l")     # => 2;  s.rindex("l") => 3
```

### Method table

| Method | Effect |
|---|---|
| `length`/`size`, `bytesize` | Char count; byte count |
| `empty?`, `chars`/`each_char`, `bytes`/`each_byte`, `codepoints` | Emptiness; char/byte/codepoint arrays or iterators |
| `include?(sub)`, `start_with?(*p)`, `end_with?(*p)` | Substring/prefix/suffix tests |
| `strip`/`lstrip`/`rstrip`, `chomp` | Whitespace trim; trailing-newline trim |
| `split(pat)` / `split` | Split; no-arg splits on whitespace |
| `upcase`, `downcase`, `capitalize`, `swapcase`, `reverse` | Case/reverse transforms |
| `tr(from,to)`, `delete(chars)`, `squeeze` | Translate, delete, collapse runs |
| `gsub(pat,repl)`/`sub` | Replace all/first; repl may be block or `"\1"` |
| `scan(pat)`, `match(pat)`, `match?(pat)` | All matches; `MatchData`; boolean |
| `ljust(n,pad)`/`rjust`/`center` | Pad to width |
| `s * 3`, `a + b` | Repeat (new); concat (new). `<<`/`concat` mutate receiver |
| `format(fmt, ...)`, `fmt % args` | C-style: `format("%s-%03d", "id", 7)` |
| `freeze`/`frozen?`, `dup`/`clone` | Freeze state; copy (`clone` keeps frozen state) |
| `each_line` | Iterate lines keeping separators |

### Encoding and validity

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

Treat file/network data as untrusted bytes until `valid_encoding?` passes; regex/string ops raise `Encoding::InvalidByteSequenceError` on invalid data. `force_encoding` reinterprets bytes without converting (dangerous if wrong).

## 8) Collections & Enumerable

### Arrays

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

### Hashes: symbol vs string keys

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

Standardize: symbol keys inside Ruby, string keys at JSON boundaries (`transform_keys(&:to_s)` / `(&:to_sym)`). Never `Hash.new([])` — the shared mutable default corrupts every key.

### Sets

```ruby
require "set"
s = Set[1, 2, 2, 3]        # => #<Set: {1, 2, 3}>
s << 4; s.add?(5); s.include?(2); s.delete(2)
s.union(Set[9]); s.intersection(Set[1, 9]); s.difference(Set[1])
s.subset?(Set[1, 2, 3]); s.superset?(Set[1]); s.to_a
```

### Struct, Data, OpenStruct

```ruby
Point = Struct.new(:x, :y); p1 = Point.new(1, 2); p1.x = 9; p1.to_h; p1.members
Cfg = Struct.new(:host, :port, keyword_init: true)      # since 2.5
cfg = Cfg.new(host: "localhost", port: 8080)            # bad keywords raise ArgumentError
User = Data.define(:name, :age)                         # since 3.2, immutable, frozen
u = User.new(name: "night", age: 30); u.with(age: 31)   # => new User (original unchanged)
require "ostruct"; o = OpenStruct.new(name: "x"); o.name = "y"  # dynamic attrs (slower)
```

Use `Data` for immutable value objects (also pattern-matching friendly), `Struct` for mutable positional records, avoid `OpenStruct` in hot paths.

### Enumerable mixin

Any class defining `each` and including `Enumerable` gets:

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

## 9) Control Flow & Pattern Matching

### Conditionals (expressions: they return the taken branch's value)

```ruby
if x > 0 then "pos" elsif x == 0 then "zero" else "neg" end
unless admin? then raise "forbidden" end
puts "big" if x > 10; puts "empty" unless arr.empty?   # modifier forms
label = x > 0 ? "pos" : "neg"                          # ternary
```

### case/when — tested with `===`

`case expr; when pat` tests `pat === expr` in order: Class means `is_a?`, Range means membership, Regexp means match, anything else means `==`.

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

### Pattern matching with case/in (2.7+, refined in 3.x)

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

Guards use trailing `if`/`unless`. Patterns recurse into arrays/hashes, ignore extra hash keys, and destructure objects exposing `deconstruct`/`deconstruct_keys` (e.g. `Data`).

### Loops

```ruby
while cond; end            # until cond is while !cond
loop do break if done? end # Kernel#loop; exit with break
for i in 1..5; end         # rare; leaks i into outer scope — prefer each
5.times { |i| }; 3.upto(5) { |i| }; 5.downto(1) { |i| }; 0.step(10, 2) { |i| }
i = 0; i += 1 while i < 5  # modifier while
```

### Flow keywords

| Keyword | Meaning |
|---|---|
| `next` | Next block iteration; `next v` sets that iteration's result (used by `map`) |
| `break` | Exit block/loop; `break v` makes the yielding call return `v` |
| `return` | Exit the enclosing method/lambda now. **In a plain block/proc it exits the enclosing method** |
| `redo` | Restart current block iteration (no re-evaluation of args/condition) |
| `retry` | In `rescue`: restart the protected body. Loops forever without a guard |

```ruby
[1,2,3,4].map { |x| x.even? ? (next x * 10) : x }   # => [1, 20, 3, 40]
def find_first
  [1,2,3].each { |x| return x if x > 1 }  # exits find_first, not just the block
end
```

## 10) Blocks, Procs & Lambdas

A **block** (`{ |x| }` / `do |x| end`) is an anonymous closure on a call. A **Proc** is a block as an object; a **lambda** is a strict Proc.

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

- `return` in a lambda exits the lambda; in a non-lambda proc it exits the enclosing method (`LocalJumpError` if that method already returned). `break v` in a block makes the *yielding* call return `v`.
- Proc creation from a method's implicit block: `Proc.new { }` without a block captures it.

## 11) Methods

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

Ruby 3.0 separates positional hashes from keywords: `foo({a: 1})` passes a positional Hash, `foo(a: 1)` passes keywords; `foo(**hash)` splats a hash as keywords.

### Operator overloads

Operators are methods (`+ - * / % ** == != < > <= >= <=> === =~ !~ << >> & | ^ ~ ! [] []= call`, unary `-@`/`+@`, setters `foo=`):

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

### method_missing, singleton methods, define_method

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

`define_method` blocks close over locals and use lenient (proc) arity.

## 12) OOP: Classes, Modules & Visibility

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

`initialize` is a private method called by `.new` after `allocate`. Hook `self.inherited(sub)` to react to subclassing.

### Modules: include / extend / prepend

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

- `include M`: instances get `M`'s methods. `extend M`: on a class, its class methods. `prepend M`: decoration without subclassing (instrumentation favorite).

### Visibility, self, singleton class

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

Visibility gates *calling*, not lookup (exception: private writers allow `self.foo = x`, 2.7+). `self` is: the instance in instance methods, the class in class bodies/class methods, `main` at top level.

### Comparable via `<=>`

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

## 13) Generics, Duck Typing & Structs/Data

Ruby has **no static generics** — `Array<String>` is not Ruby. The idiomatic equivalents:

- **Duck typing:** code against a method protocol (`each`, `[]`, `length`), not concrete types.
- **Enumerable** as the generic-collection contract: write algorithms once against `each`.
- **`Struct`/`Data`** (§8) describe shapes without field types.
- **Sorbet/RBS + Steep** (external) layer optional static typing; runtime ignores them.

```ruby
class Bag
  include Enumerable
  def initialize(items) = @items = items
  def each(&blk) = @items.each(&blk)   # gains map/select/reduce/... from Enumerable
end
Bag.new([1, 2, 3]).sum                 # => 6, no type parameters anywhere
```

## 14) Exceptions & Error Handling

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

Never rescue bare `Exception` (swallows `Interrupt`/`SystemExit`). Rescue the narrowest handleable classes; put cleanup in `ensure`, not duplicated in rescue/success paths.

## 15) Memory Model & Object Identity

- Every value is an object with an `object_id`; small integers/symbols are immediate values encoded in pointer space (no heap allocation).
- Variables/slots hold **references**: `b = a` aliases; `b << 3` is visible via `a`. `dup` = shallow copy (unfrozen), `clone` = shallow copy keeping frozen state.
- No user pointers; `instance_eval`/reflection/`singleton_class` are the escape hatches. GC is automatic (tracing); there is no `free`. Tune only with measurements (`GC.stat`, `RUBY_GC_*` env vars, `GC.config` 3.5+).
- Reuse buffers in hot loops, prefer `each_with_object`/lazy enumerators over big intermediates, freeze constants. `ObjectSpace.each_object`/`memsize_of` are debugging aids; `WeakRef` (`require "weakref"`) gives non-keeping references.
- Identity check: `a = [1,2]; b = a; b << 3` makes `a # => [1,2,3]` (aliased); `a.equal?(b)` is `true`, while `a.dup` copies unfreeze.

## 16) I/O & Files

### Console streams

```ruby
puts "line"; print "raw"; p [1, "x"]; warn "to stderr"   # $stdout/$stderr
line = $stdin.gets        # nil at EOF — always line&.chomp
ARGF.each_line { |l| }    # CLI-named files (or stdin)
require "pp"; pp complex_obj   # pretty inspect
```

### Files, modes, directories

Modes: `r` read, `r+` read/write, `w` truncate-write, `w+`, `a` append, `a+`, `x` exclusive-create, `b` binary, `t` text.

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

### Pathname, StringIO, tempfiles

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

Always consume block forms or `close` in `ensure` — leaked handles exhaust descriptors (`Errno::EMFILE`).

## 17) Serialization: JSON, YAML, CSV, Marshal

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

`JSON.parse` yields plain data only; symbol keys are opt-in. `YAML.load` is `safe_load` since Psych 4 — still pass `permitted_classes` explicitly. Keep Marshal strictly inside trust boundaries (your own caches/sessions).

## 18) Concurrency: Threads, Mutexes & Ractors

CRuby's Global VM Lock means CPU-bound threads don't parallelize across cores, but IO-bound threads release the lock while waiting. Ractors (3.0+) isolate memory for true parallelism.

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

Acquire locks in a consistent order, keep critical sections tiny, prefer `Monitor` (reentrant) when re-entry is possible. `Thread.kill` skips `ensure` reliably — never use it for cleanup.

## 19) Networking

### URI and HTTP client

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

Always set `open_timeout`/`read_timeout` (defaults can hang workers). TLS verification is on by default — never `VERIFY_NONE` outside dev. For production clients (retries, pooling) prefer `faraday`/`httparty` gems.

### TCP/UDP sockets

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

UDP uses `UDPSocket` similarly: `udp.send("ping", 0, host, port)` and `data, addr = udp.recvfrom(64)`. Production HTTP servers: Puma via Rack (`puma`, `rackup`), not hand-written socket loops.

## 20) Time, Math, Random, Encoding, ENV & ARGV

### Time and dates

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

Stdlib has **no time-zone database**: `Time`/`Date` use `ENV["TZ"]`/system local time. Named zones (`Time.zone`) are ActiveSupport/Rails. Store UTC (`Time.now.utc`), convert only at display. Directives: `%Y %y %m %d %H %M %S`, `%F`=`%Y-%m-%d`, `%T`=`%H:%M:%S`, `%z` offset, `%Z` name, `%A/%a` weekday, `%B/%b` month, `%j` day-of-year, `%s` epoch.

### Math, randomness, hashing/encoding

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

Passwords: bcrypt/argon2 gems or Rails `has_secure_password` — fast digests are checksums only. Tokens/UUIDs: `SecureRandom` only.

### ENV, ARGV, exit codes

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

## 21) Standard Library Tour

| `require` | Gives you |
|---|---|
| `set` | `Set` unique unordered collections (§8) |
| `pathname` | `Pathname` object paths (§16) |
| `fileutils` | `cp/mv/rm_rf/mkdir_p/touch` |
| `tempfile` | `Tempfile`, `Dir.mktmpdir` scratch space |
| `open3` | `Open3.capture3/popen3` subprocesses (§21 snippet below) |
| `optparse` | CLI option parsing (§20) |
| `logger` | `Logger` levels and rotation: `Logger.new(path, 5, 1_048_576)` |
| `securerandom`, `digest`, `openssl`, `base64` | Tokens, digests/HMAC, Base64 (§20) |
| `erb` | `ERB.new(tpl).result(binding)`; escape with `ERB::Util.html_escape` |
| `json`, `yaml`, `csv` | Serialization (§17) |
| `uri`, `net/http`, `socket` | URLs, HTTP, TCP/UDP (§19) |
| `date`, `time` | `Date`/`DateTime`/`Time` parsing (§20) |
| `stringio`, `ostruct` | In-memory IO; dynamic attribute objects |
| `benchmark` | `Benchmark.realtime/bm` (§25) |
| `pp` | Pretty `inspect` for nested data |
| `find` | `Find.find(path) {}` recursive walks |
| `forwardable`, `delegate` | `Forwardable` delegation; `DelegateClass` |
| `monitor` | Reentrant `Monitor` mutex |
| `weakref` | `WeakRef` (§15) |
| `shellwords` | `Shellwords.escape/split` safe quoting |
| `cgi` | `CGI.escapeHTML/escape` (avoid the server parts) |

```ruby
require "open3"
out, err, status = Open3.capture3("git", "status", "--short")  # array form: no shell
out2, _e, st = Open3.capture2("echo", "hi")
warn "failed #{st.exitstatus}" unless st.success?
```

Plain ERB does **not** auto-escape `<%= %>` (Rails templates do) — escape user data explicitly.

## 22) Testing

### Minitest (bundled)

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

Run: `ruby test/user_test.rb`, `ruby -Itest test/user_test.rb -n test_name`, `bundle exec rake test` (§29). Spec style: `describe/it` with `_(actual).must_equal expected`. Rails fixtures are YAML under `test/fixtures/*.yml` loaded by Rails' harness; plain Minitest builds data in `setup`.

### RSpec basics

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

Mocks: RSpec `allow(x).to receive(:m).and_return(v)`, `expect(x).to receive(:m).once`; Minitest `minitest/mock` (`stub`/`expect` with different API). Coverage via the `simplecov` gem, not stdlib.

## 23) Bundler, Gems & Project Layout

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

Commit `Gemfile.lock` for applications (reproducible deploys); libraries usually gitignore it. The gemspec declares name/version/deps/files for publishing.

```text
myapp/ Gemfile Gemfile.lock .ruby-version
lib/myapp.rb      # entry; $LOAD_PATH.unshift File.expand_path("lib", __dir__)
bin/myapp         # executable CLI (shebang + chmod +x)
test/ or spec/    Rakefile   README.md
```

In-gem requires use `require_relative`; stdlib/gems use plain `require`.

## 24) Debugging & Profiling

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

`p`/`pp` beat `puts` for debugging (show `nil`, quotes, classes, nesting). For stack data: `e.backtrace`, `e.full_message`, `caller`, and `TracePoint.new(:call, :return, :raise) { |tp| }` runtime hooks. Profilers: `stackprof` (sampling: `StackProf.run(mode: :cpu) {}`) and `ruby-prof` gems; `Benchmark` for micro-timing. Always profile with realistic data.

## 25) Performance

- **Frozen strings:** `# frozen_string_literal: true` per file or `--enable-frozen-string-literal`; freeze shared constants. Identical literals are deduplicated.
- **String building:** `s += x` in a loop allocates per iteration — use `<<`/`concat`, `StringIO`, or collect + `join`. One-shot interpolation is fine.
- **YJIT:** `--yjit` at startup, or `RubyVM::YJIT.enable` at runtime (3.3+); check `RubyVM::YJIT.enabled?`. Small startup cost, big long-service wins.
- **GC:** `GC.compact` (2.7+) defragments during quiet pauses; tune `RUBY_GC_*` only after `GC.stat` shows a real problem.
- **Collections:** `each_with_object`/lazy over intermediates; `reverse_each`; symbol hash keys (interned); `Set` for repeated `include?`; `bsearch_index` for sorted lookups.
- **Exceptions are not flow control:** rescuing in hot loops is slow — check first (`fetch(k, d)`, `dig`, `key?`).
- Measure with `benchmark-ips` (`x.report(name) {}`; warmup + iterations). Algorithmic wins (`O(n²)→O(n)`) dwarf micro-opts.

## 26) Security

- **`eval`/`instance_eval`/`class_eval`:** execute strings as code — never on user input. Parse data (JSON/YAML-safe) instead of evaluating it.
- **`send` vs `public_send`:** `send` bypasses privacy. Dispatching on user-controlled names needs `public_send` + an allow-list; `obj.send(params[:action])` is RCE.
- **Marshal / YAML:** `Marshal.load` builds arbitrary objects (gadget-chain RCE) — trusted data only (§17). YAML is `safe_load` by default since Psych 4; keep aliases off and `permitted_classes` explicit.
- **SQL injection:** placeholders only — `DB.execute("... WHERE id = ?", id)`, `User.where("email = ?", email)`, safest `User.where(email: email)`. Never string-interpolate SQL.
- **Shell injection:** array form, no shell: `system("ping", host)`, `Open3.capture3("ping", host)` (§21). If a shell is unavoidable: `Shellwords.escape(host)`.
- **Secrets:** `ENV.fetch("API_KEY")` (§20); `.env` files git-ignored; rotate anything ever committed. Tokens/passwords: `SecureRandom` + bcrypt/argon2 (§20).
- **Dependencies:** `bundle audit` in CI (§23). **Paths/URLs:** `File.expand_path` + base-prefix check (reject `..`); validate redirect targets; TLS verify on (§19).

## 27) Idioms & Style

- `snake_case` locals/methods, `CamelCase` classes/modules, `SCREAMING_SNAKE` constants, `@ivar`, `@@cvar`, `$gvar`.
- Predicates end in `?` (`empty?`); bang methods end in `!` — convention for the in-place variant (`sort!`, `upcase!`). Note some `String` bangs return `nil` when nothing changed; check docs.
- 2-space indent, no tabs, trailing commas, explicit parens when nesting calls. Prefer iterators over `for`/`while`-index loops, modules/composition over inheritance when it suffices, expressions (`if`/`case` results) over flag variables.
- Implicit receivers for private calls; explicit `self.` only for setters, class methods, disambiguation.
- Freeze by default: magic comment + `.freeze` on shared constants/collections.
- RuboCop is the de-facto enforcer: ship `.rubocop.yml`, run `bundle exec rubocop -a` in CI.

```ruby
# frozen_string_literal: true
class Greeter
  DEFAULT = "hello".freeze
  def initialize(name = DEFAULT, loud: false); @name, @loud = name, loud; end
  def greet = @loud ? @name.upcase : @name
  def empty? = @name.empty?
end
```

## 28) Common Pitfalls

| Pitfall | Why | Fix |
|---|---|---|
| `0` / `""` truthy | Only `false`/`nil` are falsy | Test `== 0`, `empty?`, `nil?` explicitly |
| `5 / 2 # => 2` | Integer division (floors) | `5.fdiv(2)`, `5.0 / 2`, `Rational(5, 2)` |
| `==` vs `equal?` | Value vs identity (`object_id`) | `==` for values; `equal?` only for same-object |
| Symbol vs string keys | `:a` ≠ `"a"` in hashes | Standardize; convert at boundaries |
| Mutable constants | `LIST = []; LIST << x` mutates shared state | `LIST = [].freeze` |
| `return` in a block/proc | Exits the enclosing *method* | `next` in blocks; lambda for method-local return |
| `break` surprise | `each` returns the receiver; `break v` returns `v` | Know the iterator; capture manually if unsure |
| Missing `else` / nil fallthrough | `case/when` silently returns `nil` when nothing matches (`when` tests `pat === x`); `case/in` raises | Always add `else`; order specific patterns first |
| `Hash.new([])` | One shared array for all keys | `Hash.new { \|h, k\| h[k] = [] }` |
| `String#<<` aliasing | `b = a; b << x` changes `a` | `a + x` (new) or `a.dup << x` |
| Block closures | Capture locals by reference | Pass values explicitly when sharing matters |
| `redo`/`retry` loops | Infinite loops without guards | Counter + explicit exit |
| Bare `rescue` blind spot | Catches only `StandardError` subtree | Rescue narrowly; never bare `Exception` |
| `method_missing` alone | `respond_to?` lies, duck typing breaks | Also define `respond_to_missing?` (§11) |
| Kwargs vs hash (Ruby 3) | `{a: 1}` ≠ `a: 1` for `**opts` methods | `foo(**hash)` to splat as keywords |
| `gets.chomp` on EOF | `gets` returns `nil`; `nil.chomp` raises | `gets(chomp: true)` or `&.` |
| Invalid byte sequences | Regex ops raise `Encoding::InvalidByteSequenceError` | `scrub` / `encode(invalid: :replace)` (§7) |
| `sort` on mixed types | `<=>` returns `nil` → `ArgumentError` | Homogeneous types or `sort_by` with a key |

## 29) Command Appendix

```bash
# Versions: rbenv install/local 3.4.1 | rvm install/use 3.4.1 --default
# Run/REPL: ruby -v | -c | -w | -d app.rb; ruby app.rb args; ruby -e 'puts 1'; irb [-r file]
# Runtime flags: --yjit | --enable-frozen-string-literal | --debug
# Gems: gem list/install/update; gem build/push/yank
# Bundler: init install lock update add exec clean; bundle audit check
# Lint/test: bundle exec rubocop [-a]; rake test; rspec [file:line] [--format documentation]
# One-liners: ruby app.rb; TESTOPTS="-v" bundle exec rake test
```

## 30) Official Resources

- Ruby core documentation: https://docs.ruby-lang.org/en/
- Ruby-Doc (core + stdlib reference): https://ruby-doc.org/
- Ruby language site (downloads, news, releases): https://www.ruby-lang.org/en/documentation/
- RubyGems: https://rubygems.org/ · Bundler: https://bundler.io/


