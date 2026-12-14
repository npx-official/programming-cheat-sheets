# Bash — Cheat Sheet

> Bash 5.x · Linux/macOS · للأتمتة وسكربتات البناء وسطر الأوامر.

## 1) نظرة عامة: POSIX `sh` مقابل Bash

Bash هي صدفة متوافقة مع POSIX ولها إضافات. السكربت الذي يجب أن
يعمل في كل مكان يستخدم POSIX `sh` فقط؛ أما سكربت Bash فيستخدم
المصفوفات و`[[ ]]` واستبدال العمليات وغيرها من ميزات Bash الخاصة.

| الجانب | POSIX `sh` | Bash |
|---|---|---|
| `/bin/sh` الشائع | `dash` على Debian/Ubuntu و`bash` في غيره | Bash نفسه |
| المصفوفات | لا شيء | مفهرسة وترابطية |
| اختبار `[[ ]]` | لا (`[ ]` فقط) | نعم |
| استبدال العمليات `<()` | لا | نعم |
| النصوص `${var^^}` وغيرها | لا | نعم (Bash 4 فأحدث) |
| `set -o pipefail` | غير مضمون | نعم |

```bash
#!/bin/sh   # portable: do not use Bash features after this line
#!/usr/bin/env bash   # Bash: find bash via PATH, then use Bash features
bash --version        # Bash 5.1 (older LTS distros) or 5.2
echo "$BASH_VERSION"  # version of the running shell
echo "$0"             # sh, bash, or -bash (login shell)
```

- Bash 5.0: أضاف `inherit_errexit`. و5.1: إصلاحات في التوسيع و`wait -n`.
  و5.2: تحسينات في الإكمال والمصفوفات.
- الاستخدامات الشائعة: سكربتات التثبيت/البناء وخطوط CI وأعمال الملفات
  الجماعية وأغلفة الخدمات وربط أدوات Unix الصغيرة. ليس مناسباً للتطبيقات
  الكبيرة التي تحتاج بيانات منظمة أو تزامناً حقيقياً أو كتابة أنواع.

## 2) التثبيت والأدوات

```bash
# Debian/Ubuntu, Fedora, macOS (Homebrew), Arch
sudo apt install bash shellcheck shfmt   # Debian/Ubuntu (dnf/brew similarly)
bash --version
shellcheck script.sh          # static analysis: catches quoting bugs
shfmt -d script.sh            # show formatting diff
shfmt -w -i 2 script.sh       # format, 2-space indent
bash -n script.sh             # syntax check only, do not run
checkbashisms script.sh       # flag Bash-only features in a sh script
```

- لا يوجد مدير حزم: السكربتات ملفات نصية؛ أعد الاستخدام عبر `source`
  (القسم 11). الصدفة التفاعلية: `bash -i` أو `bash --norc`.

## 3) الـ Shebang وخيارات `set`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail   # recommended header for most scripts
IFS=$'\n\t'          # optional: splitting on newline/tab only
```

| الخيار | التأثير |
|---|---|
| `-e` / `errexit` | الخروج عند فشل أمر بسيط (انظر التحذيرات) |
| `-u` / `nounset` | خطأ عند توسيع متغير غير معرّف |
| `-o pipefail` | يفشل الخط عندما تفشل أي مرحلة منه |
| `-E` / `errtrace` | يعمل مصيدة `ERR` أيضاً داخل الدوال والصدفات الفرعية |
| `-x` / `xtrace` | طباعة كل أمر قبل تنفيذه |
| `-v` / `verbose` | طباعة أسطر الإدخال أثناء قراءتها |
| `-n` | قراءة الأوامر فقط دون تنفيذها (noexec) |
| `-o noclobber` | يرفض `>` الكتابة فوق ملف موجود |
| `-o physical` | يتبع `cd` المسار الفيزيائي المحلول |
| `-o functrace` | تورث الدوال مصيدتي `DEBUG` و`RETURN` |
| `set +e` و`set +u` | إيقاف خيار سبق تفعيله |
| `shopt -s extglob` | غلوب موسّع: `*(p)` و`+(...)` و`@(...)` و`!(...)` |
| `nullglob` / `dotglob` / `failglob` | عدم المطابقة فارغ / مطابقة المخفية / خطأ عند عدم المطابقة |

### تحذيرات `set -e` (errexit)

لا يخرج `set -e` عندما يكون الأمر الفاشل:

- مختبراً في شروط `if` أو `elif` أو `while` أو `until`؛
- جزءاً من `&&` أو `||` (باستثناء الأمر الذي يلي المشغّل الأخير)؛
- منفيّاً بـ`!`؛
- دالة (أو صدفة فرعية) مستدعاة في أي من السياقات أعلاه —
  داخلها يُعطَّل `-e` بصمت طوال الاستدعاء.

```bash
set -e
false || true        # OK: false is tested by ||
if false; then :; fi # OK: condition is tested
! false              # OK: negated
foo() { false; echo "never reached if -e is active here"; }
foo                  # plain call: exits at false
foo || true          # guarded call: -e disabled inside foo too!
```

الحلول: افحص الحالة صراحة (`cmd || exit 1`)، أو تجنّب `-e` داخل
الدوال وامنح كل أمر قابل للفشل معالجاً خاصاً.

### غرائب أخرى في `set`

```bash
set -u
echo "${UNSET:-default}"        # OK: :- guards the expansion
echo "$UNSET"                    # error: unbound variable, shell exits
echo "${arr[@]}"                 # Bash < 4.4: error if arr is empty/unset
set -o pipefail
false | true; echo "status=$?"   # 1 with pipefail, 0 without it
PS4='+ ${BASH_SOURCE}:${LINENO}: '  # prefix used by set -x
```

## 4) الاقتباس وترتيب التوسيع

### ترتيب التوسيع

لكل كلمة، ينفّذ Bash بالترتيب:

1. توسيع الأقواس: `{a,b}` و`{1..5}`.
2. توسيع التلدة: `~` و`~user` في بداية الكلمة.
3. استبدال المتغيرات والحساب والأوامر، من اليسار إلى اليمين.
4. تقسيم الكلمات على `$IFS` (يُتخطى داخل الاقتباس و`[[ ]]`).
5. توسيع المسار (الغلوب) مقابل نظام الملفات.
6. إزالة علامات الاقتباس.

لأن التقسيم (4) يحدث بعد الاستبدال (3)، كل توسيع غير مقتبس فيه
مسافات يُقسَّم إلى كلمات منفصلة — وهو مصدر معظم أخطاء Bash.
اقتبس التوسيعات لقمع الخطوتين 4 و5.

### صور الاقتباس

| الصورة | يوسّع المتغيرات؟ | تقسيم/غلوب؟ | ملاحظات |
|---|---|---|---|
| `'text'` | لا | لا | حرفي تماماً؛ لا يمكن تضمين `'` |
| `"text"` | نعم | لا (لا تقسيم/غلوب) | الافتراضي للمتغيرات و`$@` و`"$(cmd)"` |
| `text` | نعم | نعم | ينطبق تقسيم الكلمات والغلوب |
| `$'text\n\t'` | لا | لا | اقتباس ANSI-C: `\n` و`\t` و`\x41` و`\u00e9` |
| `$"text"` | نعم | لا | بحث ترجمة اللغة (نادر الاستخدام) |
| `\c` | يهرب `c` | لا | خارج الاقتباس، الشرط المائلة تقتبس الحرف التالي |

```bash
s='a  b'                  # two spaces preserved by single quotes
printf '%s\n' "$s"        # a  b      (quoted: one word)
printf '%s\n' $s          # a / b     (unquoted: split into two words)
printf '%s\n' $'a\tb'     # a<TAB>b   (ANSI-C quoting interprets \t)
echo ~                    # /home/user (tilde at word start)
echo ~root                # /root
echo file_{1..3}.txt      # file_1.txt file_2.txt file_3.txt
echo {start,end}.log      # start.log end.log (brace expansion)
x=abc; echo "${x}_\n"     # abc_\n (\n is literal in double quotes)
```

- داخل الاقتباس المزدوج، تبقى `\` خاصة فقط قبل `$` و`` ` ``
  و`"` و`\` والسطر الجديد. في غير ذلك هي شرط مائلة حرفية.
- `"$(cmd)"` يحذف الأسطر الجديدة الزائدة من نهاية الناتج.
- `"${arr[@]}"` المقتبس يبقي كل عنصر كلمة واحدة حتى مع المسافات؛
  أما `"${arr[*]}"` فيجمعها في كلمة واحدة بفاصل أول حرف من `$IFS`.

## 5) المتغيرات وتوسيع المتغيرات

```bash
name="night"          # no spaces around = (spaces mean a command)
count=42
readonly PI=3.14159   # cannot be reassigned or unset
declare -r LIMIT=10
declare -i total=0    # integer attribute: arithmetic on assignment
declare -l lower=x    # lowercase on assignment (Bash 4.2+)
declare -u upper=x    # uppercase on assignment (Bash 4.2+)
export EDITOR=vim     # visible to child processes
local_tmp=$(mktemp)   # ordinary assignment from command output
unset name            # delete a variable
declare -p name       # print declaration, type and value
```

ليس في Bash قيم قياسية مكتوبة الأنواع سوى سمة العدد الصحيح `-i`
وسمات الحالة `-l`/`-u`؛ كل قيمة نص. وسياق الحساب (القسم 8) يفسّر
النصوص أعداداً عند الحاجة.

### توسيع المتغيرات: الجدول الكامل

كلمة `word` أدناه تُوسَّع بدورها. الصور ذات `:` تعامل المتغير غير
المعرّف **أو الفارغ** على أنه مفقود؛ وبدون `:` لا يُحسب إلا غير المعرّف.

| التوسيع | المعنى |
|---|---|
| `${var}` | قيمة `var` (فارغة إن لم تُعرّف) |
| `${var:-word}` | `word` إن كان غير معرّف أو فارغاً، وإلا القيمة |
| `${var-word}` | `word` إن كان غير معرّف، وإلا القيمة (الفارغ يبقى فارغاً) |
| `${var:=word}` | عيّن `word` إن كان غير معرّف/فارغاً، ثم القيمة |
| `${var=word}` | عيّن `word` إن كان غير معرّف، ثم القيمة |
| `${var:?word}` | اطبع `word` كخطأ واخرج إن كان غير معرّف/فارغاً |
| `${var?word}` | نفسه، لكن فقط إن كان غير معرّف |
| `${var:+word}` | `word` إن كان معرّفاً وغير فارغ، وإلا فارغ |
| `${var+word}` | `word` إن كان معرّفاً، وإلا فارغ |
| `${#var}` | طول القيمة بالأحرف |
| `${var#pattern}` | إزالة أقصر بادئة مطابقة |
| `${var##pattern}` | إزالة أطول بادئة مطابقة |
| `${var%pattern}` | إزالة أقصر لاحقة مطابقة |
| `${var%%pattern}` | إزالة أطول لاحقة مطابقة |
| `${var/pat/repl}` | استبدال أول مطابقة للغلوب `pat` بـ`repl` |
| `${var//pat/repl}` | استبدال كل مطابقة |
| `${var/#pat/repl}` | الاستبدال في البداية فقط |
| `${var/%pat/repl}` | الاستبدال في النهاية فقط |
| `${var^}` / `${var^^}` | الحرف الأول / كل الأحرف إلى كبيرة |
| `${var,}` / `${var,,}` | الحرف الأول / كل الأحرف إلى صغيرة |
| `${var^pat}` / `${var^^pat}` | أحرف كبيرة للمطابقة مع الغلوب `pat` |
| `${var~}` / `${var~~}` | قلب حالة الحرف الأول / كل الأحرف |
| `${var:offset}` | جزء فرعي من `offset` (يبدأ من 0) |
| `${var:offset:length}` | جزء فرعي بطول `length` حرفاً |
| `${var@Q}` | اقتباس القيمة لإعادة إدخال آمنة (Bash 4.4 فأحدث) |
| `${var@E}` وغيرها | توسيع الهروب / فك المطالبة / السمات / المفاتيح (4.4 فأحدث) |
| `${!var}` | غير مباشر: قيمة المتغير المسمى بـ`var` |
| `${!prefix*}` / `${!prefix@}` | أسماء المتغيرات التي تبدأ بـ`prefix` |

```bash
path="/var/log/app.log"
echo "${path##*/}"        # app.log   (longest prefix up to last /)
echo "${path%/*}"         # /var/log  (shortest suffix /...)
echo "${path%.log}"       # /var/log/app
echo "${path/foo/bar}"    # unchanged: no match
echo "${path//[aeiou]/_}" # replace all vowels
echo "${path:4:3}"        # log
echo "${path: -3}"        # log  (negative: space required before -)
echo "${path/l/L}"        # /var/log/app.Log -> use /l/L for first l
name=VAR; VAR=hello
echo "${!name}"           # hello (indirect expansion)
echo "${UNSET:-fallback}" # fallback
echo "${EMPTY-fallback}"  # (empty)  EMPTY="" is set but null
echo "${EMPTY:-fallback}" # fallback (colon form treats null as unset)
: "${PORT:=8080}"         # assign default via the no-op command :
```

ملاحظة: في `${var: -3}` المسافة مطلوبة؛ و`${var:-3}` يعني
«استخدم `3` كافتراضي». الأنماط في `#` و`%` و`/` غلوب وليست تعبيرات نمطية.

### سمات `declare`

`-a` مصفوفة مفهرسة - `-A` ترابطية - `-i` عدد صحيح - `-r` للقراءة فقط -
`-x` تصدير - `-l`/`-u` صغيرة/كبيرة عند التعيين -
`-n` اسم مرجعي (4.3 فأحدث) - `-p` طباعة - `-f` دالة (`export -f`).

## 6) المتغيرات الخاصة

| المتغير | المعنى |
|---|---|
| `$@` | كل المعاملات الموضعية؛ و`"$@"` يبقي كلاً منها منفصلاً |
| `$*` | كل المعاملات مجمعة بأول حرف من `$IFS` |
| `$#` | عدد المعاملات الموضعية |
| `$?` | حالة خروج آخر أمر أمامي (0-255) |
| `$$` | PID الصدفة (في صدفة فرعية، PID الصدفة الأب) |
| `$!` | PID أحدث مهمة في الخلفية |
| `$-` | الأعلام المفعّلة حالياً، مثل `ehux` |
| `$_` | آخر وسيط من الأمر السابق؛ وعند البدء، مسار الصدفة/السكربت |
| `$0` | الاسم الذي استُدعيت به الصدفة أو السكربت |
| `$1` .. `$9` | المعاملات الموضعية 1-9 (`${10}` يحتاج أقواساً) |
| `$BASH_VERSION` | نص إصدار Bash، مثل `5.2.15(1)-release` |
| `$BASH_SOURCE` | مصفوفة: ملف مصدر كل دالة/الملف الحالي |
| `$FUNCNAME` | مصفوفة: مكدّس استدعاء أسماء الدوال |
| `$LINENO` | رقم السطر الحالي في السكربت/الملف |
| `$UID` / `$EUID` | معرّف المستخدم الحقيقي / الفعّال (للقراءة فقط) |
| `$PPID` | PID العملية الأب |
| `$RANDOM` | عدد عشوائي 0-32767؛ عيّن بذرة: `RANDOM=42` |
| `$SECONDS` | الثواني منذ بدء الصدفة؛ التعيين يصفّرها |
| `$EPOCHSECONDS` و`$EPOCHREALTIME` | وقت Unix ‏(Bash 5 فأحدث)؛ والثاني بميكروثانية |
| `$HOSTNAME` و`$OSTYPE` و`$MACHTYPE` | حقائق الجهاز |
| `$HOME` و`$PATH` و`$PWD` وغيرها | متغيرات البيئة/المطالبة القياسية |

```bash
printf 'args=%s pid=%s last=%s line=%s uid=%s\n' "$#" "$$" "$?" "$LINENO" "$UID"
echo "$RANDOM $RANDOM"        # two different values each reference
echo "$SECONDS"               # seconds since shell startup
s=$SECONDS; sleep 2; echo $((SECONDS - s))   # elapsed seconds
show_args() {
  echo "quoted:  $#"          # count first
  printf 'arg: %s\n' "$@"     # each arg separate, spaces preserved
  printf 'joined: %s\n' "$*"  # one word, joined with $IFS first char
}
show_args "a b" c             # quoted: 2 args; joined: "a b c"
```

تنبيه: `$*` غير المقتبس و`"$*"` يختلفان عن `"$@"`؛ والسكربتات تريد
غالباً `"$@"`. وفي `"$@"`، المصفوفة الفارغة تتوسع إلى صفر كلمات.

## 7) المصفوفات

```bash
arr=(alpha "beta gamma" delta)   # indexed array, 0-based
arr[3]="epsilon"
arr+=(zeta)                      # append
arr+=(eta theta)                 # append several
echo "${arr[0]}"                 # alpha
echo "${#arr[@]}"                # 7 elements
echo "${!arr[@]}"                # indices: 0 1 2 3 4 5 6
echo "${arr[@]}"                 # all values (unquoted: splitting!)
printf '%s\n' "${arr[@]}"        # safe: one element per line
echo "${arr[@]:2:3}"             # slice: elements 2,3,4
echo "${arr[@]: -2}"             # last two (space before -)
echo "${arr[-1]}"                # last element (Bash 4.3+)
echo "${arr[@]^^}"               # uppercase expansion per element
declare -A scores                 # associative array (needs Bash 4+)
scores[alice]=90
scores[bob]=85
echo "${scores[alice]}"           # 90
echo "${!scores[@]}"              # keys: alice bob
printf '%s=%s\n' "${!scores[@]}" "${scores[@]}"  # pairs (order differs!)
for k in "${!scores[@]}"; do
  printf '%s: %s\n' "$k" "${scores[$k]}"
done
unset 'arr[1]'                    # remove one element, indices unchanged
arr=("${arr[@]:0:1}" "${arr[@]:2}")  # rebuild without index 1
arr=()                            # clear the array
```

### مزالق التكرار وقراءة الأسطر في مصفوفات

```bash
for x in "${arr[@]}"; do :; done        # correct, keeps spaces
for x in ${arr[@]}; do :; done           # WRONG: splits and globs
for x in "$(ls)"; do :; done             # WRONG: one blob, ls parsing
mapfile -t lines < file.txt              # read all lines, strip \n
mapfile -t -d '' names < <(find . -print0)  # NUL-delimited names
readarray -t lines < file.txt            # readarray is a synonym
mapfile -t -n 2 -O 5 lines < file.txt    # 2 lines appended at offset 5
mapfile -t pairs < <(printf 'a\nb\n')    # process substitution input
printf '%s\n' "${lines[@]}"
declare -n ref=arr                       # nameref (Bash 4.3+)
ref+=(extra)                             # appends to arr itself
```

ملاحظات:

- مفاتيح المصفوفات الترابطية غير مرتبة: كرّر على المفاتيح وابحث عن القيم.
- المصفوفات المتفرقة جائزة (`a[100]=x`)؛ و`${#a[@]}` يعدّ العناصر.
- `mapfile -t` يحذف الأسطر الجديدة الزائدة؛ ودورات الأسماء المرجعية تخطئ عند الاستخدام.

## 8) الحساب

```bash
n=$((2 + 3 * 4))       # 14  (arithmetic expansion)
(( n = n + 1 ))        # command form, no spaces required inside
((total += 4 * 3))     # compound assignment also works in $(( ))
m=$((10 / 3))          # 3  (integer division truncates toward zero)
r=$((10 % 3))          # 1
neg=$((-7 / 2))        # -3 (truncation toward zero, not floor)
pow=$((2 ** 10))       # 1024 (exponent operator, Bash)
big=$((0xFF))          # 255 (hex literal with 0x)
oct=$((8#10))          # 8  (base#number literal)
echo $(( 5 > 3 ? 10 : 20 ))   # 10 (ternary)
echo $(( (5 & 3) | 8 ))       # 9  bitwise AND/OR
echo $(( ~5 ))                # -6 bitwise NOT
echo $(( 1 << 4 ))            # 16 shift left
echo $(( 16 >> 2 ))           # 4  shift right
echo $(( 3 <= 3 && 2 != 0 ))  # 1  comparisons/logical give 0 or 1
(( n++ )); (( ++n ))          # post/pre increment
```

الأولوية (من الأعلى): لاحق `++ --`؛ وأحادي `+ - ! ~` وبادئ `++ --`؛
ثم `**` (ارتباط يميني)؛ ثم `* / %`؛ ثم `+ -`؛ ثم `<< >>`؛
ثم `< <= > >=`؛ ثم `== !=`؛ ثم `&`؛ ثم `^`؛ ثم `|`؛ ثم `&&` و`||`؛ ثم `?:`؛
ثم التعيينات `= += -= *= /= %= <<= >>= &= ^= |=` (يمينية الارتباط).

قواعد ومزالق:

- حساب Bash عدد صحيح موقّع 64 بتاً (متمّم ثنائي عادة)؛ والفيض يلتف
  بصمت. استخدم `bc`/`awk` للكسور: `awk 'BEGIN{printf "%.2f", 10/3}'`.
- أسماء المتغيرات لا تحتاج `$` داخل الحساب: `$((n + 1))` و
  `$(( $n + 1 ))` تعملان، لكن الأسماء المجردة تبحث في المصفوفات أيضاً.
- المتغير الفارغ أو غير المعرّف يُقرأ 0 في الحساب.
- **مزلق رمز عودة الزيادة/النقصان:** يعيد `((n++))` القيمة *القديمة*
  كحالة خروج. إن كان `n` يساوي 0 «يفشل» الأمر (حالة 1) ويقتل `set -e`
  السكربت. استخدم `((n+=1))` أو `((++n))` أو `n=$((n+1))` في الحلقات.

```bash
set -e
n=0
((n++))            # WRONG under set -e: status 1, script exits
((n+=1))           # correct: result 1, status 0
for ((i = 0; i < 3; i++)); do echo "$i"; done  # C-style: safe
```
## 9) الشروط: `[ ]` مقابل `[[ ]]`

`[ expr ]` هو مدمج POSIX ‏`test` — أمر، لذا يحتاج مسافات واقتباساً
و`=` لمساواة النصوص. أما `[[ expr ]]` فكلمة Bash مفتاحية: لا تقسيم
كلمات ولا غلوب للطرف الأيمن من المقارنات، وتسمح بـ`&&`/`||` في الداخل
ومطابقة الأنماط بـ`==` والتعبيرات النمطية بـ`=~`. فضّل `[[ ]]` في سكربتات
Bash؛ واستخدم `[ ]`/`test` فقط في POSIX ‏`sh`.

```bash
if [[ -f "$file" ]]; then
  echo "exists"
elif [[ -d "$dir" ]]; then
  echo "dir"
else
  echo "missing"
fi
[[ "$a" == "$b" ]]        # string equality (== is pattern match!)
[[ "$a" = "$b" ]]         # same, POSIX spelling
[[ "$a" == b* ]]          # glob pattern on RHS (unquoted)
[[ "$a" != "$b" ]]
[[ "$a" < "$b" ]]         # lexicographic (locale-dependent)
[[ -z "$s" ]]             # empty string
[[ -n "$s" ]]             # non-empty
[[ "$n" -gt 10 ]]         # numeric comparisons
[[ "$n" -eq 0 && "$m" -lt 5 ]]
[[ "$s" =~ ^[0-9]+$ ]]    # regex match (POSIX ERE)
[[ -r "$f" && -s "$f" ]]  # readable and non-empty
[[ "$s" =~ ^a(.+)z$ ]] && echo "${BASH_REMATCH[1]}"  # capture groups
case "$1" in
  start) echo go ;;
  stop|halt) echo stop ;;
  *.sh) echo script ;;
  *) echo "usage: $0 {start|stop}" >&2; exit 1 ;;
esac
```

### معاملات الاختبار

| المعامل | النوع | المعنى |
|---|---|---|
| `=` / `==` | نص | تساوٍ ‏(`==` في `[[ ]]` يطابق أنماطاً أيضاً) |
| `!=` | نص | غير متساوٍ |
| `<` / `>` | نص | معجمي أصغر/أكبر (اقتبس في `[ ]`) |
| `-z s` / `-n s` | نص | طول صفر / غير صفر |
| `-eq -ne` | عددي | متساوٍ / غير متساوٍ |
| `-lt -le -gt -ge` | عددي | أصغر / أصغر أو يساوي / أكبر / أكبر أو يساوي |
| `-e` `-f` `-d` `-s` | ملف | موجود / عادي / مجلد / بحجم > 0 |
| `-r` `-w` `-x` | ملف | قابل للقراءة / الكتابة / التنفيذ |
| `-L` (`-h`) `-p` `-S` `-b` `-c` | ملف | رابط / FIFO / مقبس / كتلة / حرفي |
| `-t fd` `-O` `-G` `-N` | ملف | طرفية / مملوك euid / egid / عُدّل منذ القراءة |
| `f1 -nt f2` | ملف | ‏f1 أحدث من f2 |
| `f1 -ot f2` | ملف | ‏f1 أقدم من f2 |
| `f1 -ef f2` | ملف | نفس الجهاز والعقدة |

في `[ ]`، يعني `-a`/`-o` AND/OR (مهملان)؛ استخدم اختبارين موصولين
بـ`&&`/`||`. وفي `[[ ]]` استخدم `&&` و`||` و`!` مباشرة. والطرف الأيمن
من `=~` يجب أن يبقى غير مقتبس ليكون تعبيراً نمطياً؛ اقتبسه للمطابقة الحرفية.

## 10) الحلقات

```bash
for item in "${arr[@]}"; do        # over a list
  printf '%s\n' "$item"
done
for f in *.log; do                 # over a glob (literal if no match!)
  [[ -e "$f" ]] || continue        # guard for the no-match case
  echo "$f"
done
for i in {1..5}; do echo "$i"; done        # brace sequence 1 2 3 4 5
for ((i = 0; i < 5; i++)); do echo "$i"; done   # C-style
for ((i = 10; i >= 0; i--)); do echo "$i"; done
n=0
while [[ "$n" -lt 3 ]]; do
  echo "$n"; ((n+=1))
done
while read -r line; do             # line by line from a file
  printf '%s\n' "$line"
done < file.txt
while IFS= read -r line; do        # keep leading/trailing spaces
  printf '<%s>\n' "$line"
done < file.txt
until curl -fsS http://127.0.0.1:8080/health >/dev/null 2>&1; do
  sleep 1                          # wait until the command succeeds
done
select opt in start stop quit; do  # interactive menu
  case "$opt" in
    start) echo go; break ;;
    stop)  echo halt; break ;;
    quit)  break ;;
    *) echo "invalid" ;;
  esac
done
```

- يقبل `break`/`continue` مستوى: ‏`break 2` يخرج من حلقتين،
  و`continue 2` يعيد بدء الحلقة الخارجية.
- ‏`while read` في خط أنابيب (`cmd | while ...`) يعمل في صدفة فرعية
  في Bash: المتغيرات المعيّنة في الداخل تضيع. حوّل الإدخال بدلاً من ذلك،
  أو استخدم استبدال العمليات (القسم 22): ‏`while ...; done < <(cmd)`.
- السطر الأخير بلا سطر جديد ختامي يتخطاه `read`:
  ‏`while IFS= read -r line || [[ -n "$line" ]]; do ...; done`.
- ‏`for f in *` لا يطابق الملفات المخفية؛ و`dotglob` يغيّر ذلك،
  و`nullglob` يجعل عدم المطابقة يتوسع إلى لا شيء.

## 11) الدوال

```bash
log() {                                    # define: name() { body; }
  printf '[%s] %s\n' "$(date '+%H:%M:%S')" "$*" >&2
}
add() {
  local a=$1 b=$2                          # local hides outer variables
  echo $((a + b))                          # return via stdout
}
sum=$(add 2 3)                             # capture output
echo "$sum"                                # 5
check() {
  local x=$1
  [[ -n "$x" ]] || return 1               # return via exit code
  return 0
}
check "$value" || echo "empty"
```

- الوسائط: `$1`..`$9` و`"$@"` للكل و`"${@:2}"` من `$2` فصاعداً
  و`"${@: -1}"` للوسيط الأخير. و`shift [n]` يحذف الوسائط الأولى.
- ‏`return [n]` يخرج من الدالة بحالة `n` ‏(0-255، ويلتف). ودالة بلا
  `return` تعيد حالة آخر أمر فيها.
- أعد البيانات عبر stdout ‏(`echo`/`printf`) ملتقطة بـ`$(...)`، أو عبر
  متغير عام/`local` تعيّنه الدالة. لا تخلط التسجيل إلى stdout مع بيانات
  العودة أبداً — سجّل إلى stderr.

```bash
# The "local masks exit code" trap:
bad() {
  local out=$(some_command)   # local returns 0 even if command fails!
}
good() {
  local out
  out=$(some_command)         # status preserved, set -e sees failure
}
```

- النطاق **ديناميكي**: يرى المستدعى متغيرات `local` الخاصة بالمستدعي.
  فالدوال التي تتشارك الأسماء قد تفاجئ بعضها؛ ضع بادئات للمساعدات
  واجعل المحليات محلية حقاً.
- التكرار الذاتي يعمل بشكل طبيعي؛ احمِ الحالة الأساسية بـ`return`:

```bash
countdown() { local n=$1; (( n <= 0 )) && return 0; echo "$n"; countdown $((n - 1)); }
```

### ‏`source` مقابل `exec` مقابل تشغيل سكربت

```bash
source ./lib.sh        # or: . ./lib.sh  -- run in current shell
. ./lib.sh             # dot form is POSIX; needs a slash or PATH hit
exec ./other.sh "$@"   # replace this process; PID and fds carry over
bash ./other.sh        # child process: env exported, state isolated
./other.sh             # child process via shebang + exec permission
declare -f log         # print a function's definition
export -f log          # export a function to child bash processes
```

يتشارك `source` المتغيرات والمصيدات وآثار `cd`؛ وملف مدمج فاشل تحت
`set -e` ينهي المستدعي. و`exec` لا يعود أبداً، ففرّغ الناتج أولاً.
والملفات المدمجة يجب ألا تحوي `exit` في المستوى الأعلى إلا عن قصد،
واحمِ إعادة الدخول بمتغير.

## 12) تحويل التدفقات

| الصورة | المعنى |
|---|---|
| `cmd < file` | الإدخال القياسي (fd 0) من ملف |
| `cmd > file` | الإخراج القياسي (fd 1) إلى ملف، مع قصّه |
| `cmd >> file` | إلحاق بالإخراج القياسي |
| `cmd 2> file` | الخطأ القياسي (fd 2) إلى ملف |
| `cmd 2>> file` | إلحاق بالخطأ القياسي |
| `cmd > file 2>&1` | الإخراج والخطأ إلى ملف |
| `cmd 2>&1 > file` | الخطأ إلى الإخراج *القديم* (غالباً طرفية) |
| `cmd &> file` | كلاهما إلى ملف (Bash)؛ و`&>> file` يلحق |
| `cmd >\| file` | كتابة فوقية حتى مع تفعيل `noclobber` |
| `cmd <<< "$s"` | نص هنا: الإدخال هو `$s` مع سطر جديد |
| `cmd <<EOF ... EOF` | وثيقة هنا: الإدخال من الأسطر الحرفية |
| `cmd <<-EOF` | وثيقة هنا مع حذف التابات الأولى |
| `cmd <<'EOF'` | وثيقة هنا بلا توسيع (محدد مقتبس) |
| `cmd < <(other)` | الإدخال من إخراج أمر آخر |
| `cmd > >(tee file)` | الإخراج القياسي يمر عبر `tee` |
| `exec 3>file` / `exec 3>&-` | فتح / إغلاق fd 3 للسكربت |
| `exec {fd}>file` | تخصيص fd حر في `$fd` ‏(Bash 4.1 فأحدث) |

```bash
cmd >out.txt 2>err.txt
cmd 2>&1 | tee log.txt        # both streams through tee
if ! cmd >out.txt 2>&1; then
  echo "failed:" >&2; cat out.txt >&2
fi
{
  echo "header"        # command group: all lines share redirection
  cmd1
  cmd2
} > combined.log 2>&1
exec 3>results.tsv     # write extra output to fd 3
printf 'ok\n' >&3
exec 3>&-
exec {logfd}>app.log   # $logfd holds the fd number
printf '%s\n' "msg" >&"$logfd"
exec {logfd}>&-
while IFS= read -r line; do   # read from a here-string
  echo "got: $line"
done <<< "$input"
```

وثائق هنا بمحدد غير مقتبس توسّع `$vars` و`$(cmd)`؛ اقتبس المحدد
(`<<'EOF'`) للنص الحرفي. ووثائق هنا المزاحة تحتاج `<<-` وتابات حقيقية، لا مسافات.

## 13) خطوط الأنابيب وحالات الخروج والصدفات الفرعية

```bash
set -o pipefail
grep pattern file | sort | uniq -c | sort -rn | head
echo "pipeline status=$?"          # 0 only if every stage succeeded
echo "stages: ${PIPESTATUS[*]}"    # status of each stage (copy it NOW)
grep x f | head -1
statuses=("${PIPESTATUS[@]}")      # PIPESTATUS is overwritten by any
                                    # intervening command - save first
{ echo a; echo b; } > both.txt     # group: same shell, same redirections
( echo a; n=5 ); echo "n=${n:-unset}"   # subshell: changes are lost
(cd /tmp && pwd); pwd              # subshell cd does not move you
x=$(cd /tmp && pwd)                # capture the subshell result
```

- بدون `pipefail`، حالة الخط هي حالة **آخر** أمر. ومع
  `set -o pipefail` هي آخر حالة غير صفرية (0 إن لم توجد).
- ‏`PIPESTATUS` مصفوفة؛ أي أمر — حتى `echo` — يكتب فوقها. انسخها فوراً.
- مجموعات الأوامر `{ a; b; }` تعمل في الصدفة الحالية: المسافات و`;`
  ختامية (أو سطر جديد) قبل `}` مطلوبة. والمتغيرات وتغييرات `cd` تبقى.
- الصدفات الفرعية `( ... )` تتفرع: تعزل المتغيرات ومجلد العمل والمصيدات
  وتغييرات `set`. وخطوط الأنابيب تشغّل كل مرحلة في صدفة فرعية (باستثناء
  أوامر المرحلة الأخيرة البسيطة تحت `lastpipe`، المعطّل في السكربتات).
- ‏`coproc` يبدأ عملية مشتركة ثنائية الاتجاه بمعرّفات في `$COPROC`.

```bash
grep -q x missing.txt | cat >/dev/null   # pipefail catches the grep failure
```

## 14) معاملات التحكم: `&&` و`||` و`;` و`&` و`!`

```bash
make && make install          # second runs only if first succeeds
make || { echo build failed; exit 1; }
cmd1; cmd2                    # always both, in order
cmd &                         # background; $! is its PID
cmd && echo ok || echo failed # careful: || also fires if echo ok fails
! grep -q pattern file        # invert status: true if grep fails
```

- ‏`!` ينفي الحالة ولا يُشغّل errexit أبداً. و`a && b || c` يشغّل `c`
  إن فشل `a` **أو** `b`: فضّل `if` الصريح للمنطق الثلاثي.
- ‏`&` يضع الخط/القائمة السابقة كلها في الخلفية، لا مرحلة واحدة.
- في `case`: ‏`;;` تنهي عنصراً، و`;&` تسقط لما بعده، و`;;&` تعيد اختبار الأنماط.
- `cmd & wait $!` ينتظر تلك المهمة؛ و`wait` العادي ينتظر الكل.

## 15) التحكم في المهام

التحكم في المهام (`jobs` و`fg` و`bg`) للصدفات التفاعلية؛ وفي
السكربتات فعّله بـ`set -m` عند الحاجة، أو أدر معرّفات العمليات مباشرة.

```bash
sleep 60 &            # background job, PID in $!
job_pid=$!
bg_pid=$!             # same, most recent background PID
jobs                  # list jobs (interactive or set -m)
jobs -l               # list with PIDs
fg %1                 # bring job 1 to the foreground
bg %2                 # resume job 2 in the background
kill %1               # send TERM to job 1
kill -TERM "$job_pid" # signal a PID directly
kill -0 "$job_pid"    # existence check (no signal sent)
wait "$job_pid"       # wait for one job, returns its status
wait                  # wait for all background jobs
wait -n               # wait for the next job to finish (Bash 4.3+)
disown %1             # remove from job table (survives shell exit)
nohup cmd >out.log 2>&1 &   # ignore SIGHUP, keep running after logout
```

- ‏`fg`/`bg` في السكربتات يحتاجان `set -m`. و`wait "$pid"` يعيد حالته؛
  و`wait` المجرد يعيد 0. فضّل TERM على `-9` (غير القابل للاصطياد).

## 16) المصيدات والإشارات

| الإشارة | المعنى |
|---|---|
| `EXIT` (0) و`ERR` و`DEBUG` و`RETURN` | إشارات وهمية: خروج / أمر فاشل / قبل أمر / عودة دالة |
| `HUP` (1) و`INT` (2) و`QUIT` (3) | إغلاق الطرفية / Ctrl-C / Ctrl-\ |
| `PIPE` (13) و`TERM` (15) | أنبوب مكسور / إنهاء مهذب (افتراضي `kill`) |
| `USR1` (10) و`USR2` (12) | يعرّفها المستخدم |

```bash
tmp=$(mktemp) || exit 1
tmpdir=$(mktemp -d) || exit 1
trap 'rm -f "$tmp"' EXIT                        # cleanup on any exit
trap 'rm -rf "${tmpdir:?...}"' EXIT             # guarded rm -rf
trap 'echo "interrupted" >&2; exit 130' INT     # Ctrl-C: 128+2
trap 'echo "terminated" >&2; exit 143' TERM     # SIGTERM: 128+15
trap 'cleanup' EXIT INT TERM                    # one handler, many signals
trap '' PIPE                                    # ignore SIGPIPE
trap - INT                                      # remove a trap
```

نمط التنظيف — دالة واحدة آمنة لإعادة الدخول:

```bash
workdir=""
cleanup() {
  [[ -n "$workdir" && -d "$workdir" ]] && rm -rf -- "$workdir"
  workdir=""
}
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
workdir=$(mktemp -d) || exit 1
# ... use "$workdir" ...
```

- مصيدات `EXIT` لا تعمل عند `SIGKILL`؛ صمّم لـTERM بدلاً من ذلك.
- معالجات مصيدات INT/TERM يجب أن تخرج (130 / 143 = 128+رقم الإشارة)
  وإلا يستأنف السكربت. والصدفات الفرعية تصفّر المصيدات الملتقطة؛
  و`ERR` يحتاج `set -E` ليعمل داخل الدوال.

## 17) معالجة النصوص

```bash
s="Hello, World! hello"
echo "${#s}"                  # 19 characters (in a UTF-8 locale)
echo "${s:0:5}"               # Hello
echo "${s: -5}"               # hello (space before negative offset)
echo "${s/hello/Hi}"          # Hi, World! hello (first match)
echo "${s//hello/HI}"         # Hello, World! HI (all matches)
echo "${s/#Hello/HI}"         # HI, World! hello (anchored start)
echo "${s/%hello/world}"      # Hello, World! world (anchored end)
echo "${s^^}"                 # HELLO, WORLD! HELLO
echo "${s,,}"                 # hello, world! hello
echo "${s^}"                  # Hello, World! hello (first char upper)
echo "${s~}"                  # toggle case of first character
echo "${s%%, *}"              # Hello (longest suffix ", *" removed)
echo "${s%, *}"               # Hello, World! hello (shortest suffix)
IFS=', ' read -ra parts <<< "$s"   # split into an array
printf '<%s>\n' "${parts[@]}"
lower=$(printf '%s' "$s" | tr '[:upper:]' '[:lower:]')
printf '%s\n' "${s}" | awk '{print length, $0}'
```

- ‏`${#s}` يعدّ الأحرف في لغة متعددة البايتات، والبايتات في لغة C.
  وللبايتات صراحة: ‏`printf '%s' "$s" | wc -c`.
- الأنماط بعد `# % /` غلوب (`* ? [...]`)، بأقصر مطابقة لـ`#`/`%`
  وأطولها لـ`##`/`%%`.
- لقصّ المسافات بالأسلوب المدمج:

```bash
trim() {
  local s=$1
  s="${s#"${s%%[![:space:]]*}"}"; s="${s%"${s##*[![:space:]]}"}"
  printf '%s' "$s"
}
```
## 18) تحليل الوسائط: `getopts` و`getopt`

‏`getopts` مدمج Bash/POSIX للخيارات القصيرة. والنقطتان الرائدتان `:`
في سلسلة الخيارات تختاران وضع الخطأ الصامت (الأخطاء تعيد `:` أو `?`
مع الخيار المخالف في `OPTARG` بدلاً من رسالة).

```bash
usage() {
  printf 'usage: %s [-v] [-o file] [-h] input\n' "$0" >&2
  exit 1
}
verbose=0
out=""
while getopts ":vo:h" opt; do
  case "$opt" in
    v) verbose=1 ;;
    o) out="$OPTARG" ;;
    h) usage ;;
    :) printf 'missing argument for -%s\n' "$OPTARG" >&2; exit 1 ;;
    *) usage ;;
  esac
done
shift $((OPTIND - 1))        # remaining args start at $1
[[ $# -ge 1 ]] || usage
input=$1
```

اصطلاحات:

- ‏`--` تنهي تحليل الخيارات؛ و`getopts` يتوقف قبلها، و`shift` أعلاه
  يتركها مستهلكة. والوسائط الموضعية بعد `--` قد تبدأ بـ`-`.
- الخيارات الطويلة (`--output=file`) لا يدعمها `getopts`. نفّذها يدوياً:

```bash
while [[ $# -gt 0 ]]; do
  case "$1" in
    -v|--verbose) verbose=1; shift ;;
    -o|--output)  [[ $# -ge 2 ]] || usage; out=$2; shift 2 ;;
    --output=*)   out=${1#--output=}; shift ;;
    -h|--help)    usage ;;
    --)           shift; break ;;
    -*)           printf 'unknown option: %s\n' "$1" >&2; exit 1 ;;
    *)            break ;;
  esac
done
```

‏GNU ‏`getopt` (خارجي، util-linux) يوحّد الخيارات الطويلة لكن مخرجه
يجب تحليله بحذر شديد:

```bash
eval set -- "$(getopt -o vo:h --long verbose,output:,help -n "$0" -- "$@")"  # exact quoting required
```

في سكربتات الإنتاج، حلقة `case` يدوية (أعلاه) هي الخيار الأكثر
قابلية للتنبؤ ولا تحتاج `getopt` خارجياً.

## 19) التسجيل وألوان ANSI

```bash
# Colour only when stdout is a terminal and NO_COLOR is unset
if [[ -t 1 && -z "${NO_COLOR:-}" ]]; then
  RED=$'\033[31m'; GREEN=$'\033[32m'; YELLOW=$'\033[33m'; RESET=$'\033[0m'
else
  RED=''; GREEN=''; YELLOW=''; RESET=''
fi
log() {  # log to stderr so stdout stays machine-readable
  local level=$1; shift
  printf '[%s] %s: %s\n' "$(date '+%Y-%m-%d %H:%M:%S')" "$level" "$*" >&2
}
info()  { printf '%s[INFO]%s %s\n'  "$GREEN"  "$RESET" "$*" >&2; }
warn()  { printf '%s[WARN]%s %s\n'  "$YELLOW" "$RESET" "$*" >&2; }
die()   { printf '%serror: %s%s\n' "$RED" "$*" "$RESET" >&2; exit 1; }
info "starting"
warn "slow disk"
die "cannot continue"     # exits 1, message on stderr
```

- ‏`printf '\033[...m'` محمول (`tput` يولّد عملية). احترم `NO_COLOR`؛
  وافحص `[[ -t 2 ]]` للخطأ. وسجلات التفاصيل تذهب إلى stderr.
- ‏`printf -v var 'fmt' args` ينسّق في متغير بلا صدفة فرعية.

## 20) أدوات نظام الملفات

```bash
mkdir -p path/to/dir                 # create parents, no error if exists
cp -a src/. dst/                     # archive copy into dst/
mv old new
rm -i file                           # prompt before deleting
rm -rf -- "$dir"                     # recursive force, -- ends options
ln -s target link                    # symbolic link
ln -sf target link                   # force-replace existing link
ln -n -s target link                 # do not follow an existing symlink dir
realpath file                        # canonical absolute path
readlink -f file                     # GNU equivalent
basename /a/b.txt                    # b.txt
dirname /a/b.txt                     # /a
stat -c '%n %s %y' file              # GNU: name size mtime
stat -f '%N %z %Sm' file             # BSD/macOS: name size mtime
find . -type f -name '*.log'         # find by name/type
find . -type f -mtime -7             # modified in the last 7 days
find . -type f -size +1M             # larger than 1 MiB
find . -newer reference.txt          # newer than a reference file
find . -type f -name '*.tmp' -delete # delete matches (check -print first)
find . -type f -name '*.log' -print0 # safe with spaces/newlines in names
find . -type f -name '*.log' -exec rm {} +        # batch in groups
find . -type f -name '*.log' -exec gzip -v {} \;  # one process per file
find . -print0 | xargs -0 rm -f      # safe pipeline
xargs -r -0 -n 100 rm -f < list0     # -r: do not run on empty input
xargs -0 -P 4 -I{} cp {} backup/     # parallel, {} placeholder
du -sh dir; df -h; ls -la            # disk usage / space / listing
```

```bash
tar czf backup.tar.gz dir/           # create gzipped archive
tar tzf backup.tar.gz                # list contents
tar xzf backup.tar.gz                # extract
tar xzf backup.tar.gz -C dest/       # extract into dest/
tar xzf backup.tar.gz --strip-components=1   # drop first path level
tar cJf backup.tar.xz dir/           # xz variant
```

- فضّل دائماً `find ... -print0` + ‏`xargs -0` (أو `-exec ... {} +`)
  على تحليل مخرج `ls`؛ فأسماء الملفات قد تحوي مسافات/أسطراً جديدة.
- أعلام `stat` تختلف بين GNU وBSD؛ اختبر قبل النقل.

## 21) أدوات معالجة النصوص

```bash
grep 'pattern' file.txt              # regex (basic) search
grep -E 'a|b' file.txt               # extended regex
grep -F 'literal string' file.txt    # fixed string
grep -v 'skip' file.txt              # invert match
grep -n 'pattern' file.txt           # line numbers
grep -c 'pattern' file.txt           # count matching lines
grep -i 'pattern' file.txt           # case-insensitive
grep -q 'pattern' file.txt           # quiet: status only (for if)
grep -r 'pattern' dir/               # recursive
grep -- '-leading-dash' file.txt     # -- ends options
sed -n '3p' file.txt                 # print line 3 only
sed -i 's/old/new/g' file.txt        # in-place replace (GNU -i)
sed -i '' 's/old/new/g' file.txt     # BSD/macOS form of -i
sed -e 's/old/new/' -e '/^#/d' file  # multiple expressions
awk '{print $1}' file.txt            # first field
awk -F: '{print $1}' /etc/passwd     # field separator colon
awk 'NR==1 || $3>10 {print $0}' file # NR is the record number
awk -v threshold=10 '$2>threshold' file
awk '{sum+=$3} END{print sum}' file # aggregate in END
cut -d: -f1,3 /etc/passwd            # comma-separated fields 1 and 3
sort file.txt                        # sort lines
sort -n -k2 file.txt                 # numeric sort on field 2
sort -r file.txt                     # reverse
sort -u file.txt                     # unique sorted lines
uniq                                 # adjacent duplicates only (sort first)
sort | uniq -c | sort -rn | head     # classic frequency pipeline
head -n 5 file.txt                   # first 5 lines
head -n +3 file.txt                  # first 2 lines
tail -n 5 file.txt                   # last 5 lines
tail -n +5 file.txt                  # from line 5 onward
tail -f app.log                      # follow appends (Ctrl-C to stop)
tr '[:upper:]' '[:lower:]' < file    # translate characters
tr -d '\r' < file.txt                # delete carriage returns
wc -l file.txt                       # line count
tee file.txt                         # copy stdin to file and stdout
tee -a file.txt                      # append instead of truncate
jq -r '.name' data.json              # raw string field
jq '.users[] | .email' data.json     # iterate an array
jq '[.items[].price] | add' data.json
jq --arg name "$n" '.[] | select(.name==$name)' data.json
```

ملاحظات: ‏`grep pattern file` يتفوق على `cat file | grep pattern`
(استخدام عديم الفائدة لـcat). و`uniq` يدمج المكررات *المتجاورة* فقط،
فرتّب أولاً. و`jq -r` يحذف علامات JSON عن النصوص العادية.

## 22) أنماط استبدال العمليات

يشغّل `<(...)` أمراً ويعطي إخراجه القياسي كمسار ملف قابل للقراءة؛
و`>(...)` يعطي مساراً قابلاً للكتابة. ويعمل في أي موضع يُقبل فيه اسم ملف،
ويبقي خطوط الأنابيب في الصدفة الحالية.

```bash
diff <(sort a.txt) <(sort b.txt)         # compare sorted outputs
while IFS= read -r line; do              # stays in current shell
  echo "got: $line"
done < <(some_command)
exec 3< <(tail -f app.log)   # long-lived producer on fd 3
read -u 3 line <&3           # ... read lines from it
comm -23 <(sort a.txt) <(sort b.txt)   # lines only in a.txt
cmd > >(tee out.log)         # stdout tee'd to file AND terminal
cmd 2> >(tee -a err.log >&2) # stderr tee'd likewise
mapfile -t lines < <(find . -name '*.txt')  # fill array, no subshell loss
```

- يحتاج `/dev/fd` (البديل: `mkfifo`). متغيرات المنتج لا تعود؛ اقرأ
  مخرجه. وأغلق معرّفات `exec` ‏(`exec 3<&-`) في النهاية.

## 23) التصحيح والتدقيق اللغوي للكود

```bash
bash -x script.sh              # trace every command (+ prefix)
bash -v script.sh              # echo lines as read (pre-execution)
bash -n script.sh              # syntax check, execute nothing
bash -x -euo pipefail script.sh
set -x                         # enable tracing mid-script
set +x                         # disable it
PS4='+ ${BASH_SOURCE}:${LINENO}: '   # richer trace prefix
set -x; { cmd; set +x; } 2>/dev/null  # trace only one command block
```

- ‏`{ set +x; } 2>/dev/null` يوقف التتبع بلا سطر تتبع إضافي
  لأمر `set +x` نفسه.
- مصيدتا `DEBUG`/`RETURN` يمكنهما تسجيل دخول/خروج الدوال (تحتاج
  `set -o functrace`):

```bash
set -o functrace
trap 'echo "enter ${FUNCNAME[0]}" >&2' DEBUG
trap 'echo "exit  ${FUNCNAME[0]} rc=$?" >&2' RETURN
```

- ShellCheck: ‏`shellcheck script.sh` (أصلح كل تحذير؛ اقتبس التوسيعات
  واستخدم `mapfile` وتجنّب تحليل `ls`).
- shfmt: ‏`shfmt -i 2 -d script.sh` (الفرق) / ‏`shfmt -w script.sh`.
- checkbashisms: ‏`checkbashisms script.sh` يعلّم بناء Bash الخاص
  عند الاستهداف `sh`.
- سكربت معلّق: ‏`bash -x` يُظهر آخر أمر؛ وعلى Linux افحص بـ
  `strace -f -p <pid>`.

## 24) الأداء والاصطلاحات

- فضّل المدمجات داخل الحلقات (`[[ ]]` و`printf` و`read`) على توليد
  أوامر خارجية لكل تكرار — فكل fork/exec يكلّف.
- اقرأ الأسطر بـ`mapfile` بدل حلقة `while read` عندما تحتاج البيانات
  فقط، لا آثاراً جانبية لكل سطر.
- استخدم `printf '%s\n' ...` بدل `echo -e`: أعلام `echo` ‏(`-e` و`-n`)
  تختلف بين الصدفات؛ وتنسيقات `printf` متماثلة في كل مكان. كما أن
  `echo` يطبع `-n` الأولى حرفياً في بعض الصدفات، بينما `printf '%s'`
  لا يفعل ذلك أبداً.
- استخدم الغلوب بدل `ls`: ‏`for f in dir/*` آمن إن حميت حالة عدم
  المطابقة الحرفية (القسم 10). أو `find -print0|xargs -0`.
- تجنّب `cat file | grep`: مرّر الملف مباشرة (`grep p file`).
- أبقِ الحلقات الساخنة خالية من استبدال الأوامر `$(...)` (صدفة فرعية
  لكل تكرار)؛ استخدم `read` أو `printf -v` أو الحساب بدلاً من ذلك.
- اختبر الملفات بلا توليد `test` لكل ملف: ‏`[[ -e $f ]]` مدمج ولا يقسّم.
- الترتيب/التمييز بتمرير واحد بأدوات خارجية جيد؛ لا تعيد تنفيذه بحلقات Bash متداخلة بطيئة.

```bash
cat file | while read -r l; do echo "$l"; done   # slow: useless cat + subshell
mapfile -t lines < file                            # fast: builtin read
printf '%s\n' "${lines[@]}"
```

## 25) الأمن

```bash
# Quote every expansion: word splitting can inject extra arguments
rm -- "$file"                       # -- stops option injection
rm -rf -- "${dir:?}/"               # :? aborts if dir is unset/empty
tmp=$(mktemp) || exit 1             # unpredictable name, mode 600
tmpdir=$(mktemp -d) || exit 1
trap 'rm -rf -- "${tmpdir:?...}"' EXIT
umask 077                           # new files private by default
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
export PATH                         # fixed PATH defeats hijacking in tmp dirs
```

- **مخاطر eval:** ‏`eval "$input"` ينفّذ ما في `$input`. لا تبنِ أوامر
  بـ`eval` من متغيرات أو أسماء ملفات أو بيانات بيئة أبداً. استخدم
  المصفوفات: ‏`cmd=("$@"); "${cmd[@]}"`.
- **‏IFS:** تقسيم الكلمات يعتمد على `$IFS` الذي قد تؤثر فيه البيئة.
  عيّن `IFS` صراحة لكل أمر (`IFS= read -r`) ولا تعتمد أبداً على
  `$IFS` عام معدّل في فحوصات الأمن.
- **اختطاف PATH:** سكربت يُشغَّل من مجلد قابل للكتابة وبمدخل `PATH`
  نسبي (`.`) قد يُخدع لتشغيل `ls` مزروع. استخدم مسارات مطلقة للأوامر
  الحرجة في السكربتات المميزة، أو ثبّت `PATH` كما أعلاه.
- **ملفات مؤقتة قابلة للتنبؤ:** يمكن لمستخدم آخر إنشاء رابط رمزي
  مسبقاً باسم `/tmp/output.$$` — فتتبع الكتابة الرابط. استخدم دائماً
  `mktemp`/`mktemp -d` اللذين ينشئان الملفات ذرّياً.
- **حقن الخيارات:** اسم ملف يبدأ بـ`-` يصبح علماً. مرّر `--` قبل
  المسارات المتحكم بها من المستخدم حيثما يُدعم.
- **الأسرار:** لا تطبع الرموز، ولا تشغّل `set -x` في CI مع وسائط
  سرية، ولا تخزّن الاعتماديات في ملفات قابلة للقراءة للجميع. فضّل
  متغيرات بيئة المنصة، بصلاحية 600.

## 26) مزالق شائعة

| المزلق | العَرَض | الإصلاح |
|---|---|---|
| `$var` غير المقتبس | التقسيم/الغلوب يفسد القيم ذات المسافات | `"$var"`, `"${arr[@]}"`, `"$@"` |
| تحليل مخرج `ls` | ينكسر مع المسافات/الأسطر الجديدة/الأسماء الغريبة | الغلوب أو `find -print0` + ‏`xargs -0`/`mapfile -d ''` |
| `[` بلا مسافات | `[` أمر؛ يحتاج مسافات حول الوسائط و`]` | `[ "$a" = "$b" ]` (أو استخدم `[[ ]]`) |
| `==` داخل `[ ]` | ‏`test` في POSIX يستخدم `=`؛ و`==` في Bash مطابقة غلوب | `[ "$a" = "$b" ]` or `[[ "$a" == "$b" ]]` |
| `-eq` على النصوص | المقارنة العددية لغير الأعداد تخطئ/تخرج قمامة | ‏`=`/`==` للنصوص و`-eq` للأعداد الصحيحة |
| `$(( ))` مع متغير فارغ | يُقرأ 0 بصمت فيخفي الإدخال المفقود | ‏`${var:?}` أو تحقق أولاً |
| ‏`local x=$(cmd)` | ‏`local` يعيد 0 فيخفي فشل الأمر | صرّح `local x` ثم عيّن منفصلاً |
| `cd` بلا فحص | يكتب الملفات في المجلد الخاطئ | `cd dir || exit 1` |
| `rm -rf $dir/` بلا فحص | ‏`$dir` الفارغ يصبح `rm -rf /` | `rm -rf -- "${dir:?}/"` |
| `set -e` مع سلاسل `&&`/`||` | لا خروج حيث متوقع، أو خروجات مفاجئة | ‏`if` صريح ومعالجات `|| exit` |
| ‏`((n++))` من 0 | يعيد حالة 1، و`set -e` يخرج | ‏`((n+=1))` أو `n=$((n+1))` |
| خط أنابيب في حلقة `while` | الحلقة تعمل في صدفة فرعية؛ المتغيرات تضيع | حوّل الإدخال أو `< <(cmd)` |
| ‏`read` يقصّ المسافات | المسافات الأولى/الأخيرة والشرطات تضيع | `IFS= read -r line` |
| آخر سطر بلا سطر جديد | يتخطاه `read` | `while read \|\| [[ -n $line ]]` |
| `echo -e` / ‏`-n` الأولى | أعلام غير متسقة بين الصدفات | `printf '%s\n'` |
| المصفوفة `"$arr"` مقابل `"${arr[@]}"` | العنصر الأول فقط يتوسع | دائماً `"${arr[@]}"` |
| ‏`[[ $a == $b ]]` الطرف الأيمن نمط | ‏`$b` غير المقتبس غلوب | اقتبس الطرف الأيمن للمقارنة الحرفية |
| مصيدات `INT` بلا `exit` | السكربت يستأنف بعد Ctrl-C | `trap 'exit 130' INT` |
| ‏`source` في صدفة فرعية/`$()` | تغييرات الحالة تضيع ومفاجآت | ‏`source` في الصدفة الرئيسية |

## 27) ملحق الأوامر

مجمّعة حسب المهمة؛ والأعلام المعروضة هي الشائعة.

| المهمة | الأوامر |
|---|---|
| التحكم في الصدفة | `set -euo pipefail`, `set -x`, `shopt -s nullglob`, `exec`, `source`/`.`, `exit`, `return`, `shift`, `trap`, `umask`, `readonly`, `export`, `unset`, `declare`, `local` |
| الفحص | `echo`, `printf`, `printf -v`, `read`, `mapfile`/`readarray`, `command -v`, `type`, `which`, `hash`, `jobs`, `fc`, `history` |
| الشروط | `[[ ]]`, `[ ]`/`test`, `case`, `if/elif/else/fi`, `while`, `until`, `for`, `select`, `break`, `continue` |
| الملفات | `mkdir -p`, `cp -a`, `mv`, `rm`, `ln -s/-f`, `touch`, `stat`, `realpath`, `readlink -f`, `basename`, `dirname`, `du -sh`, `df -h`, `ls`, `file` |
| البحث عن الملفات | `find` (`-name -type -mtime -size -newer -print0 -delete -exec`), `xargs` (`-0 -r -n -P -I`), `locate`, `fd` (خارجي، إن ثُبّت) |
| الأرشيفات | `tar` (`czf`, `tzf`, `xzf`, `-C`, `--strip-components`), `gzip`/`gunzip`, `zip`/`unzip` |
| البحث النصي | `grep` (`-E -F -v -n -c -i -q -r`), `rg` (خارجي، إن ثُبّت) |
| تحرير النصوص | `sed` (`s///g`, `-i`, `-n p`), `awk` (`-F`, `-v`, `BEGIN/END`), `cut`, `tr`, `rev`, `jq` |
| الترتيب/التصفح | `sort` (`-n -k -r -u`), `uniq -c`, `head`, `tail -f`, `less`, `wc -l/-c`, `tee`/`tee -a` |
| العمليات/المهام | `sleep`, `wait`, `wait -n`, `jobs`, `fg`, `bg`, `kill`, `kill -0`, `disown`, `nohup`, `ps`, `pgrep`, `pkill` |
| المؤقت/الخدش | `mktemp`, `mktemp -d`, `mkfifo` |
| التواريخ/المعرّفات | `date +%s`, `date '+%Y-%m-%d %H:%M:%S'`, `uuidgen` (خارجي), `$RANDOM`, `$SECONDS`, `$EPOCHREALTIME` |
| الحساب/منوعات | `bc`, `dc` (خارجي، إن ثُبّت), `expr` (تجنّبه؛ استخدم `$(( ))`), `seq`, `yes`, `true`, `false`, `:` (بلا عملية) |
| الفحوصات | `bash -n`, `bash -x`, `shellcheck`, `shfmt -d/-w`, `checkbashisms` |
| الشبكة (أوامر سريعة) | `curl -fsS`, `wget -qO-`, `ssh`, `scp`, `nc`/`netcat`, `ping` |

## 28) الموارد الرسمية

- دليل GNU Bash: <https://www.gnu.org/software/bash/manual/>
- الصفحة الرئيسية وسجل تغييرات Bash: <https://www.gnu.org/software/bash/>
- مواصفات صدفة POSIX ‏(Open Group): <https://pubs.open-group.org/onlinepubs/9699919799/>
- ويكي ShellCheck (الاقتباس والمزالق): <https://www.shellcheck.net/wiki/>
- ‏`man bash` و`man shellcheck` و`man shfmt` على نظامك لإصدار
  كل أداة المثبّت.
