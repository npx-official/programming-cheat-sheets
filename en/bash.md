# Bash — Cheat Sheet

> Bash 5+ · Linux/macOS. For everyday automation and the command line.

## 1) Structure

```bash
#!/usr/bin/env bash
set -euo pipefail          # stop on error/unset variable/pipe failure

IFS=$'\n\t'
```

```bash
chmod +x script.sh
./script.sh
bash -x script.sh          # trace
shellcheck script.sh
```

## 2) Variables

```bash
name="night"
count=42
readonly PI=3.14
declare -i n=5             # integer

echo "$name"
echo "${name}_x"           # braces for separation
readonly
unset name
```

### Arrays

```bash
arr=("a" "b" "c")
arr+=("d")
echo "${arr[0]}"
echo "${#arr[@]}"          # length
echo "${arr[@]}"           # all elements
echo "${arr[@]:1:2}"       # slice

declare -A map
map[host]="localhost"
echo "${map[host]}"
echo "${!map[@]}"          # keys
```

### Default values

```bash
echo "${VAR:-default}"     # if empty
echo "${VAR:=default}"     # assign if empty
echo "${VAR:?message}"     # error if empty
echo "${VAR:+alt}"         # alternative if set
```

## 3) Quoting

| Form | Behavior |
|---|---|
| `"$var"` | Expands the variable |
| `'$var'` | Literal |
| `$'line\n'` | Interprets escapes |
| `"$(cmd)"` | Expands the output |
| `$((1+2))` | Arithmetic |

> Always quote: `"$var"`, `"${arr[@]}"`, `"$@"`. Spaces cause most errors.

## 4) Conditions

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
[[ -z "$s" ]]             # empty
[[ -n "$s" ]]             # not empty
[[ "$n" -gt 10 ]]
[[ "$n" -eq 0 ]]
[[ "$s" =~ ^[0-9]+$ ]]    # regex
[[ -r "$f" && -s "$f" ]]
```

| Test | Meaning |
|---|---|
| `-e` | Exists |
| `-f` | Regular file |
| `-d` | Directory |
| `-r/-w/-x` | Permission |
| `-s` | Not empty |
| `-L` | Symbolic link |

```bash
[ "$a" = "$b" ]           # POSIX, requires spaces
test -f "$file"
```

## 5) Loops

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

## 6) Functions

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

> `local` matters inside functions. A value is returned with `echo`/`printf` or an exit code.

## 7) Commands and pipes

```bash
cmd1 | cmd2 | cmd3
cmd > out.txt
cmd >> out.txt
cmd 2> err.txt
cmd &> all.txt
cmd < input.txt

a && b        # b only if a succeeds
a || b        # b if a fails
a ; b         # always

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

## 8) Arithmetic

```bash
n=$((2 + 3 * 4))
((n++))
let "n += 5"
echo "scale=2; 10/3" | bc
```

## 9) Strings

```bash
s="hello world"
echo "${s#hello }"        # remove prefix
echo "${s%world}"         # remove suffix
echo "${s/world/bash}"    # replace first
echo "${s//l/L}"          # replace all
echo "${s^^}"             # uppercase
echo "${s,,}"             # lowercase
echo "${#s}"              # length
```

## 10) getopts and options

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

## 11) Files and directories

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

## 12) Common mistakes

| Mistake | Fix |
|---|---|
| `$var` without quotes | `"$var"` |
| `for f in $(ls)` | `for f in *` or `find -print0` |
| `cat file | grep` | `grep pattern file` |
| `[` without spaces | `[ "$a" = "$b" ]` |
| `-eq` for strings | `=` or `==` |
| Forgetting `local` | Add it |
| `cd` without checking | `cd dir || exit 1` |
| `rm -rf $dir/` with an empty variable | `${dir:?}` |
| Reading a line loses spaces | `IFS= read -r line` |
| `set -e` with `&&` | Expect the exact behavior |

## 13) Useful patterns

```bash
# Does the command exist?
command -v jq >/dev/null 2>&1 || { echo "jq required" >&2; exit 1; }

# Script path
script_dir=$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)

# Default value from an environment variable
: "${PORT:=8080}"

# Safe temporary file
tmp=$(mktemp) || exit 1
trap 'rm -f "$tmp"' EXIT

# Wait for a service
until curl -fsS http://127.0.0.1:8080/health >/dev/null; do sleep 1; done
```
