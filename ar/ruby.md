# Ruby — Cheat Sheet

> Ruby 3.2+ · كل شيء كائن.

## 1) التشغيل

```bash
ruby script.rb
irb
gem install bundler
bundle init
bundle install
bundle exec ruby app.rb
```

```ruby
#!/usr/bin/env ruby
puts "hello"
```

## 2) الأنواع والمتغيرات

```ruby
n = 42                # Integer
f = 3.14              # Float
s = "night"           # String
b = true              # TrueClass
sym = :name           # Symbol
arr = [1, 2, 3]       # Array
h = { "a" => 1, b: 2 } # Hash
r = 1..5              # Range
nil_val = nil

NAME = "constant"

p n        # inspect
puts n     # to_s
print n
```

> Symbol (`:name`) مفتاح خفيف شائع في الـHash. `{a: 1}` = `{:a => 1}`.

## 3) النصوص

```ruby
name = "night"
"hello #{name}"           # interpolation
'literal #{name}'         # بلا تفسير

s.upcase
s.downcase
s.strip
s.length
s.include?("ell")
s.start_with?("ni")
s.split(",")
s.gsub("a", "b")
s[0..2]
s * 3
%s[hello]
```

## 4) المصفوفات والـHashes

```ruby
a = [3, 1, 2]
a << 4                     # append
a.push(5); a.pop
a.first; a.last
a.sort
a.uniq
a.reverse
a.include?(2)
a.map { |x| x * 2 }
a.select { |x| x > 1 }
a.reject { |x| x.odd? }
a.reduce(0) { |sum, x| sum + x }
a.each_with_index { |x, i| }
a.join("-")
a.length
```

```ruby
h = { a: 1, b: 2 }
h[:c] = 3
h[:a]
h.fetch(:missing, 0)
h.key?(:a)
h.delete(:a)
h.keys; h.values
h.each { |k, v| }
h.map { |k, v| [k, v * 2] }.to_h
```

## 5) التحكم

```ruby
if x > 0
  puts "pos"
elsif x == 0
  puts "zero"
else
  puts "neg"
end

puts "big" if x > 10
puts "empty" unless arr.any?

case x
when 0 then puts "zero"
when 1..9 then puts "small"
else puts "other"
end

case value
in { name: String => n, age: Integer => a } if a > 18
  puts "#{n} adult"
in [first, *rest]
  puts first
end

while cond
end

5.times { |i| puts i }
(1..5).each { |i| puts i }
3.upto(5) { |i| }
```

## 6) الدوال والبلوكات

```ruby
def add(a, b = 0)
  a + b
end

def greet(name, loud: false)
  loud ? name.upcase : name
end

def collect(*args, **opts)
  [args, opts]
end

def find(id)
  return nil unless id == 1
  "night"
end

# block
def twice
  yield 1
  yield 2
end
twice { |x| puts x }

# lambda / proc
sq = ->(x) { x * x }
sq.call(4)
sq.(4)
```

## 7) الأصناف والوحدات

```ruby
class Account
  attr_reader :balance

  def initialize(balance = 0)
    @balance = balance
  end

  def deposit(amount)
    @balance += amount
  end

  def to_s
    "Account(#{@balance})"
  end
end

class Savings < Account
  def deposit(amount)
    super(amount * 1.01)
  end
end

module Describable
  def describe = "I am #{self.class}"
end

class User
  include Describable
end
```

```ruby
# Struct / Data (3.2+)
Point = Struct.new(:x, :y)
User = Data.define(:name, :age)
u = User.new(name: "night", age: 30)
```

## 8) الأخطاء

```ruby
begin
  raise ArgumentError, "bad"
rescue ArgumentError => e
  puts e.message
rescue StandardError => e
  puts e.message
else
  puts "no error"
ensure
  puts "always"
end

def risky
  yield
rescue ZeroDivisionError
  nil
end
```

## 9) الملفات وJSON

```ruby
text = File.read("data.txt")
File.write("out.txt", "hello\n")

File.open("data.txt", "r") do |f|
  f.each_line { |line| puts line.chomp }
end

require "json"
data = JSON.parse('{"a":1}')
JSON.pretty_generate({ a: 1 })
```

```ruby
require "pathname"
p = Pathname.new("data") / "file.txt"
p.exist?
```

## 10) المكتبة القياسية

```ruby
require "set"
require "time"
Time.now
Time.now.strftime("%Y-%m-%d")

[1, 2, 3].sum
[1, 2, 3].minmax
h.transform_values { |v| v * 2 }
arr.each_slice(2).to_a
arr.zip([4, 5, 6])
arr.each_with_object([]) { |x, acc| acc << x }

# string formatting
format("%s-%03d", "id", 7)
```

## 11) أخطاء شائعة

| الخطأ | الحل |
|---|---|
| string مقابل symbol في Hash | وحّد النوع |
| `==` مع `equal?` | `==` للمساواة القيمية |
| `nil` غير متوقع | `&.` أو `fetch` |
| تعديل مصفوفة أثناء `each` | نسخة أو `select` |
| `return` من block | `next` / `break` |
| استثناءات واسعة | حدّد النوع |
| `puts` بدل `p` للتصحيح | `p` يظهر nil بوضوح |
| تعريف `method_missing` بلا `respond_to_missing?` | أضفه |

## 12) Gemfile

```ruby
source "https://rubygems.org"

gem "sinatra"
gem "json"

group :development, :test do
  gem "rspec"
  gem "rubocop"
end
```

```bash
bundle exec rspec
bundle exec rubocop
```
