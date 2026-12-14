# Bash — Cheat Sheet

> Bash 5+ · Linux/macOS. للأتمتة اليومية وسطر الأوامر.

## 1) الهيكل

```bash
#!/usr/bin/env bash
set -euo pipefail          # توقف عند خطأ/متغير غير معرّف/خطأ في pipe

IFS=$'\n\t'
```

```bash
chmod +x script.sh
./script.sh
bash -x script.sh          # تتبّع
shellcheck script.sh
```

## 2) المتغيرات

```bash
name="night"
count=42
readonly PI=3.14
declare -i n=5             # عدد صحيح

echo "$name"
echo "${name}_x"           # أقواس للفصل
readonly
unset name
```

### مصفوفات

```bash
arr=("a" "b" "c")
arr+=("d")
echo "${arr[0]}"
echo "${#arr[@]}"          # الطول
echo "${arr[@]}"           # كل العناصر
echo "${arr[@]:1:2}"       # شريحة

declare -A map
map[host]="localhost"
echo "${map[host]}"
echo "${!map[@]}"          # المفاتيح
```

### قيم افتراضية

```bash
echo "${VAR:-default}"     # إن كان فارغاً
echo "${VAR:=default}"     # عيّن إن كان فارغاً
echo "${VAR:?message}"     # خطأ إن كان فارغاً
echo "${VAR:+alt}"         # بديل إن كان موجوداً
```

## 3) الاقتباس

| الصيغة | السلوك |
|---|---|
| `"$var"` | يوسّع المتغير |
| `'$var'` | حرفي |
| `$'line\n'` | يفسّر الهروب |
| `"$(cmd)"` | يوسّع الناتج |
| `$((1+2))` | حساب |

> اقتبس دائماً: `"$var"`، `"${arr[@]}"`، `"$@"`. المسافات سبب معظم الأخطاء.

## 4) الشروط

```bash
if [[ -f "$file" ]]; then
  echo "exists"
elif [[ -d "$dir" ]]; then
  echo "dir"
else
  echo "missing"
fi

[[ "$a" == "$b" ]]
[[ "$a" != "$b" ]]
[[ -z "$s" ]]             # فارغ
[[ -n "$s" ]]             # غير فارغ
[[ "$n" -gt 10 ]]
[[ "$n" -eq 0 ]]
[[ "$s" =~ ^[0-9]+$ ]]    # regex
[[ -r "$f" && -s "$f" ]]
```

| الاختبار | المعنى |
|---|---|
| `-e` | موجود |
| `-f` | ملف عادي |
| `-d` | مجلد |
| `-r/-w/-x` | صلاحية |
| `-s` | غير فارغ |
| `-L` | رابط رمزي |

```bash
[ "$a" = "$b" ]           # POSIX، يتطلب مسافات
test -f "$file"
```

## 5) الحلقات

```bash
for item in "${arr[@]}"; do
  echo "$item"
done

for i in {1..5}; do echo "$i"; done
for ((i = 0; i < 5; i++)); do echo "$i"; done

while read -r line; do
  echo "$line"
done < file.txt

while [[ "$n" -lt 3 ]]; do
  ((n++))
done

until cond; do
  :
done
```

```bash
find . -name '*.log' -print0 | while IFS= read -r -d '' f; do
  echo "$f"
done
```

## 6) الدوال

```bash
log() {
  printf '[%s] %s\n' "$(date +%H:%M:%S)" "$*" >&2
}

add() {
  local a=$1 b=$2
  echo $((a + b))
}

sum=$(add 2 3)
```

> `local` مهم داخل الدوال. القيمة ترجع بـ`echo`/`printf` أو رمز خروج.

## 7) الأوامر والأنابيب

```bash
cmd1 | cmd2 | cmd3
cmd > out.txt
cmd >> out.txt
cmd 2> err.txt
cmd &> all.txt
cmd < input.txt

a && b        # b فقط عند نجاح a
a || b        # b عند فشل a
a ; b         # دائماً

cmd &
wait
jobs
fg %1
```

```bash
xargs -r -n1 -P4 command
tee file.txt
sort | uniq -c | sort -rn | head
awk '{print $1}'
sed -i 's/old/new/g' file.txt
cut -d: -f1 /etc/passwd
```

## 8) الحساب

```bash
n=$((2 + 3 * 4))
((n++))
let "n += 5"
echo "scale=2; 10/3" | bc
```

## 9) النصوص

```bash
s="hello world"
echo "${s#hello }"        # إزالة بادئة
echo "${s%world}"         # إزالة لاحقة
echo "${s/world/bash}"    # استبدال أول
echo "${s//l/L}"          # استبدال كل
echo "${s^^}"             # أحرف كبيرة
echo "${s,,}"             # صغيرة
echo "${#s}"              # الطول
```

## 10) getopts والخيارات

```bash
usage() {
  echo "usage: $0 [-v] [-o file] input" >&2
  exit 1
}

verbose=0
out=""

while getopts ":vo:h" opt; do
  case "$opt" in
    v) verbose=1 ;;
    o) out="$OPTARG" ;;
    h) usage ;;
    :) echo "missing arg for -$OPTARG" >&2; exit 1 ;;
    *) usage ;;
  esac
done
shift $((OPTIND - 1))

[[ $# -ge 1 ]] || usage
input=$1
```

## 11) الملفات والمجلدات

```bash
mktemp
mktemp -d
mkdir -p path/to/dir
cp -r src/ dst/
mv old new
rm -rf dir
ln -s target link
realpath file
basename /a/b.txt        # b.txt
dirname /a/b.txt         # /a
stat file
```

```bash
trap 'rm -f "$tmp"' EXIT
trap 'echo interrupted; exit 130' INT
```

## 12) أخطاء شائعة

| الخطأ | الحل |
|---|---|
| `$var` بلا اقتباس | `"$var"` |
| `for f in $(ls)` | `for f in *` أو `find -print0` |
| `cat file | grep` | `grep pattern file` |
| `[` بلا مسافات | `[ "$a" = "$b" ]` |
| `-eq` للنصوص | `=` أو `==` |
| نسيان `local` | أضفها |
| `cd` بلا فحص | `cd dir || exit 1` |
| `rm -rf $dir/` وفارغ | `${dir:?}` |
| قراءة سطر يفقد المسافات | `IFS= read -r line` |
| `set -e` مع `&&` | توقّع السلوك بدقة |

## 13) أنماط مفيدة

```bash
# هل الأمر موجود؟
command -v jq >/dev/null 2>&1 || { echo "jq required" >&2; exit 1; }

# مسار السكربت
script_dir=$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)

# قيمة افتراضية من متغير بيئة
: "${PORT:=8080}"

# ملف مؤقت آمن
tmp=$(mktemp) || exit 1
trap 'rm -f "$tmp"' EXIT

# انتظار خدمة
until curl -fsS http://127.0.0.1:8080/health >/dev/null; do sleep 1; done
```
