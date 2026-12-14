# Bash — Cheat Sheet

> Bash 5.x · Linux/macOS · automation, build scripts, and the command line.

## 1) Overview: POSIX `sh` vs Bash

Bash is a POSIX-compatible shell with extensions. A script that must
run everywhere uses only POSIX `sh`; a Bash script uses arrays,
`[[ ]]`, process substitution, and other Bash-only features.

| Aspect | POSIX `sh` | Bash |
|---|---|---|
| Common `/bin/sh` | `dash` on Debian/Ubuntu, `bash` elsewhere | Bash itself |
| Arrays | none | indexed and associative |
| `[[ ]]` test | no (`[ ]` only) | yes |
| Process substitution `<()` | no | yes |
| String `${var^^}` etc. | no | yes (Bash 4+) |
| `set -o pipefail` | not guaranteed | yes |

```bash
#!/bin/sh   # portable: do not use Bash features after this line
#!/usr/bin/env bash   # Bash: find bash via PATH, then use Bash features
bash --version        # Bash 5.1 (older LTS distros) or 5.2
echo "$BASH_VERSION"  # version of the running shell
echo "$0"             # sh, bash, or -bash (login shell)
```

- Bash 5.0: `inherit_errexit`. 5.1: expansion/`wait -n` fixes.
  5.2: completion and array improvements.
- Typical uses: install/build scripts, CI pipelines, file batch jobs,
  service wrappers, glue between small Unix tools. Not for large
  applications needing structured data, real concurrency, or typing.

## 2) Install and toolchain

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

- No package manager: scripts are plain files; reuse via `source`
  (section 11). Interactive shell: `bash -i` / `bash --norc`.

## 3) Shebang and `set` options

```bash
#!/usr/bin/env bash
set -Eeuo pipefail   # recommended header for most scripts
IFS=$'\n\t'          # optional: splitting on newline/tab only
```

| Option | Effect |
|---|---|
| `-e` / `errexit` | exit if a simple command fails (see caveats) |
| `-u` / `nounset` | error on unset variable expansion |
| `-o pipefail` | a pipeline fails if any stage fails |
| `-E` / `errtrace` | `ERR` trap also fires inside functions/subshells |
| `-x` / `xtrace` | print each command before running it |
| `-v` / `verbose` | print input lines as they are read |
| `-n` | read commands only, do not execute (noexec) |
| `-o noclobber` | `>` refuses to overwrite an existing file |
| `-o physical` | `cd` follows physical (resolved) path |
| `-o functrace` | `DEBUG`/`RETURN` traps inherited by functions |
| `set +e`, `set +u` | turn an option off again |
| `shopt -s extglob` | extended globs: `*(p)`, `+(...)`, `@(...)`, `!(...)` |
| `shopt -s nullglob` / `dotglob` / `failglob` | no-match empty / dotfiles match / no-match errors |

### `set -e` caveats (errexit)

`set -e` does **not** exit when the failing command is:

- tested in `if`, `elif`, `while`, or `until` conditions;
- part of `&&` / `||` (except the command after the final operator);
- negated with `!`;
- a function (or subshell) called in any of the above contexts —
  inside it, `-e` is silently disabled for the whole call.

```bash
set -e
false || true        # OK: false is tested by ||
if false; then :; fi # OK: condition is tested
! false              # OK: negated
foo() { false; echo "never reached if -e is active here"; }
foo                  # plain call: exits at false
foo || true          # guarded call: -e disabled inside foo too!
```

Workarounds: check status explicitly (`cmd || exit 1`), or avoid `-e`
in functions and give every fallible command a handler.

### Other `set` quirks

```bash
set -u
echo "${UNSET:-default}"        # OK: :- guards the expansion
echo "$UNSET"                    # error: unbound variable, shell exits
echo "${arr[@]}"                 # Bash < 4.4: error if arr is empty/unset
set -o pipefail
false | true; echo "status=$?"   # 1 with pipefail, 0 without it
PS4='+ ${BASH_SOURCE}:${LINENO}: '  # prefix used by set -x
```

## 4) Quoting and expansion order

### Expansion order

For each word, Bash performs, in order:

1. Brace expansion: `{a,b}`, `{1..5}`.
2. Tilde expansion: `~`, `~user` at the start of a word.
3. Parameter, arithmetic, and command substitution, left to right.
4. Word splitting on `$IFS` (skipped inside quotes and `[[ ]]`).
5. Pathname expansion (globbing) against the filesystem.
6. Quote removal.

Because splitting (4) happens after substitution (3), every
unquoted expansion with spaces is split into separate words —
the source of most Bash bugs. Quote expansions to suppress 4 and 5.

### Quote forms

| Form | Expands variables? | Splitting/globbing? | Notes |
|---|---|---|---|
| `'text'` | no | no | fully literal; cannot embed `'` |
| `"text"` | yes | no (no split/glob) | default for variables, `$@`, `"$(cmd)"` |
| `text` | yes | yes | word splitting and globbing apply |
| `$'text\n\t'` | no | no | ANSI-C quoting: `\n`, `\t`, `\x41`, `\u00e9` |
| `$"text"` | yes | no | locale translation lookup (rarely used) |
| `\c` | escapes `c` | no | outside quotes, backslash quotes the next char |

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

- Inside double quotes, `\` stays special only before `$`, `` ` ``,
  `"`, `\`, and newline. Elsewhere it is a literal backslash.
- `"$(cmd)"` strips trailing newlines from the output.
- `"${arr[@]}"` (quoted) keeps each element as one word even with
  spaces; `"${arr[*]}"` joins them into one word with `$IFS` sep.

## 5) Variables and parameter expansion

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

Bash has no typed scalars besides the `-i` integer attribute and
`-l`/`-u` case attributes; every value is a string. Arithmetic
context (section 8) interprets strings as numbers on demand.

### Parameter expansion: full table

`word` below is itself expanded. The `:` forms treat an unset **or
null** (empty) variable as missing; without `:` only unset counts.

| Expansion | Meaning |
|---|---|
| `${var}` | value of `var` (empty if unset) |
| `${var:-word}` | `word` if unset or null, else the value |
| `${var-word}` | `word` if unset, else the value (empty stays empty) |
| `${var:=word}` | assign `word` if unset/null, then the value |
| `${var=word}` | assign `word` if unset, then the value |
| `${var:?word}` | print `word` as an error and exit if unset/null |
| `${var?word}` | same, but only if unset |
| `${var:+word}` | `word` if set and non-null, else empty |
| `${var+word}` | `word` if set, else empty |
| `${#var}` | length of the value in characters |
| `${var#pattern}` | remove shortest matching prefix |
| `${var##pattern}` | remove longest matching prefix |
| `${var%pattern}` | remove shortest matching suffix |
| `${var%%pattern}` | remove longest matching suffix |
| `${var/pat/repl}` | replace first match of glob `pat` with `repl` |
| `${var//pat/repl}` | replace every match |
| `${var/#pat/repl}` | replace only at the start |
| `${var/%pat/repl}` | replace only at the end |
| `${var^}` / `${var^^}` | first char / all chars to uppercase |
| `${var,}` / `${var,,}` | first char / all chars to lowercase |
| `${var^pat}` / `${var^^pat}` | uppercase chars matching glob `pat` |
| `${var~}` / `${var~~}` | toggle case of first / all characters |
| `${var:offset}` | substring from `offset` (0-based) |
| `${var:offset:length}` | substring of `length` characters |
| `${var@Q}` | quote the value for safe re-input (Bash 4.4+) |
| `${var@E}`, `${var@P}`, `${var@A}`, `${var@K}`, `${var@a}`, `${var@k}` | expand escapes / prompt decode / attributes / keys (4.4+) |
| `${!var}` | indirect: value of the variable named by `var` |
| `${!prefix*}` / `${!prefix@}` | names of variables starting with `prefix` |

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

Note: in `${var: -3}` the space is required; `${var:-3}` means
"use `3` as default". Patterns in `#`, `%`, `/` are globs, not regex.

### `declare` attributes

`-a` indexed array - `-A` associative - `-i` integer - `-r` readonly -
`-x` export - `-l`/`-u` lowercase/uppercase on assignment -
`-n` nameref alias (4.3+) - `-p` print - `-f` function (`export -f`).

## 6) Special variables

| Variable | Meaning |
|---|---|
| `$@` | all positional parameters; `"$@"` keeps each one separate |
| `$*` | all positional parameters joined by first char of `$IFS` |
| `$#` | number of positional parameters |
| `$?` | exit status of the last foreground command (0-255) |
| `$$` | PID of the shell (in a subshell, the parent shell's PID) |
| `$!` | PID of the most recent background job |
| `$-` | flags currently set, e.g. `ehux` |
| `$_` | last argument of the previous command; at startup, the shell/script path |
| `$0` | name the shell or script was invoked with |
| `$1` .. `$9` | positional parameters 1-9 (`${10}` needs braces) |
| `$BASH_VERSION` | Bash version string, e.g. `5.2.15(1)-release` |
| `$BASH_SOURCE` | array: source file of each function/current file |
| `$FUNCNAME` | array: call stack of function names |
| `$LINENO` | current line number in the script/file |
| `$UID` / `$EUID` | real / effective user id (readonly) |
| `$PPID` | PID of the parent process |
| `$RANDOM` | random integer 0-32767; assign a seed: `RANDOM=42` |
| `$SECONDS` | seconds since shell start; assigning resets it |
| `$EPOCHSECONDS`, `$EPOCHREALTIME` | Unix time (Bash 5+); realtime has microseconds |
| `$HOSTNAME`, `$OSTYPE`, `$MACHTYPE` | machine facts |
| `$HOME`, `$PATH`, `$PWD`, `$OLDPWD`, `$SHELL`, `$USER`, `$IFS`, `$PS1`-`$PS4` | standard environment/prompt variables |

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

Trap: `$*` unquoted and `"$*"` differ from `"$@"`; scripts almost
always want `"$@"`. In `"$@"`, an empty array expands to zero words.

## 7) Arrays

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

### Iteration pitfalls and reading lines into arrays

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

Notes:

- Associative keys are unordered: iterate keys and look values up.
- Sparse arrays are legal (`a[100]=x`); `${#a[@]}` counts elements.
- `mapfile -t` strips trailing newlines; nameref cycles error at use.

## 8) Arithmetic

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

Precedence (high to low): postfix `++ --`; unary `+ - ! ~` and
prefix `++ --`; `**` (right-assoc); `* / %`; `+ -`; `<< >>`;
`< <= > >=`; `== !=`; `&`; `^`; `|`; `&&`; `||`; `?:`;
assignments `= += -= *= /= %= <<= >>= &= ^= |=` (right-assoc).

Rules and traps:

- Bash arithmetic is 64-bit signed integer (two's complement on
  typical platforms); overflow wraps silently. Use `bc`/`awk` for
  floating point: `awk 'BEGIN{printf "%.2f", 10/3}'`.
- Variable names need no `$` inside arithmetic: `$((n + 1))` and
  `$(( $n + 1 ))` both work, but bare names also look up arrays:
  `$((arr[1] + 1))`.
- An empty or unset variable in arithmetic reads as 0.
- **Inc/dec return-code trap:** `((n++))` returns the *old* value as
  its exit status. If `n` was 0, the command "fails" (status 1) and
  `set -e` kills the script. Use `((n+=1))`, `((++n))`, or
  `n=$((n+1))` in loops under `set -e`.

```bash
set -e
n=0
((n++))            # WRONG under set -e: status 1, script exits
((n+=1))           # correct: result 1, status 0
for ((i = 0; i < 3; i++)); do echo "$i"; done  # C-style: safe
```
## 9) Conditionals: `[ ]` vs `[[ ]]`

`[ expr ]` is the POSIX `test` builtin — a command, so it needs
spaces, quotes, and `=` for string equality. `[[ expr ]]` is a Bash
keyword: no word splitting or globbing of the right-hand side of
comparisons, `&&`/`||` inside, pattern matching with `==`, regex
with `=~`. Prefer `[[ ]]` in Bash scripts; use `[ ]`/`test` only
for POSIX `sh`.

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

### Test operators

| Operator | Type | Meaning |
|---|---|---|
| `=` / `==` | string | equal (`==` in `[[ ]]` also pattern-matches) |
| `!=` | string | not equal |
| `<` / `>` | string | lexicographic less/greater (quote in `[ ]`) |
| `-z s` / `-n s` | string | length zero / non-zero |
| `-eq -ne` | numeric | equal / not equal |
| `-lt -le -gt -ge` | numeric | less / less-equal / greater / greater-equal |
| `-e` `-f` `-d` `-s` | file | exists / regular / directory / size>0 |
| `-r` `-w` `-x` | file | readable / writable / executable |
| `-L` (`-h`) `-p` `-S` `-b` `-c` | file | symlink / FIFO / socket / block / char |
| `-t fd` `-O` `-G` `-N` | file | tty fd / owned euid / egid / modified since read |
| `f1 -nt f2` | file | f1 newer than f2 |
| `f1 -ot f2` | file | f1 older than f2 |
| `f1 -ef f2` | file | same device and inode |

In `[ ]`, `-a`/`-o` mean AND/OR (deprecated); use two tests joined
by `&&`/`||`. In `[[ ]]` use `&&`, `||`, `!` directly. Regex RHS of
`=~` must stay unquoted to be regex; quote it to match literally.

## 10) Loops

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

- `break` / `continue` accept a level: `break 2` exits two loops,
  `continue 2` restarts the outer loop.
- `while read` in a pipeline (`cmd | while ...`) runs in a subshell
  in Bash: variables set inside are lost. Redirect input instead,
  or use process substitution (section 22): `while ...; done < <(cmd)`.
- A final line without a trailing newline is skipped by `read`:
  `while IFS= read -r line || [[ -n "$line" ]]; do ...; done`.
- `for f in *` does not match dotfiles; `shopt -s dotglob` changes
  that, and `nullglob` makes no-match expand to nothing.

## 11) Functions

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

- Arguments: `$1`..`$9`, `"$@"` for all, `"${@:2}"` from `$2` onward,
  `"${@: -1}"` last argument. `shift [n]` drops leading arguments.
- `return [n]` exits the function with status `n` (0-255, wraps).
  A function with no `return` returns the last command's status.
- Return data through stdout (`echo`/`printf`) captured with
  `$(...)`, or through a global/`local` variable set by the function.
  Never mix logging to stdout with return data — log to stderr.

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

- Scoping is **dynamic**: a callee sees the caller's `local`
  variables. Functions that share names can surprise each other;
  prefix helpers and keep locals truly local.
- Recursion works normally; guard the base case with `return`:

```bash
countdown() { local n=$1; (( n <= 0 )) && return 0; echo "$n"; countdown $((n - 1)); }
```

### `source` vs `exec` vs running a script

```bash
source ./lib.sh        # or: . ./lib.sh  -- run in current shell
. ./lib.sh             # dot form is POSIX; needs a slash or PATH hit
exec ./other.sh "$@"   # replace this process; PID and fds carry over
bash ./other.sh        # child process: env exported, state isolated
./other.sh             # child process via shebang + exec permission
declare -f log         # print a function's definition
export -f log          # export a function to child bash processes
```

`source` shares variables, traps, and `cd` effects; a failing
`source`d file under `set -e` ends the caller. `exec` never returns,
so flush output first. Sourced files should have no top-level
`exit` unless intended, and guard re-entry with a variable.

## 12) Redirection

| Form | Meaning |
|---|---|
| `cmd < file` | stdin (fd 0) from file |
| `cmd > file` | stdout (fd 1) to file, truncating |
| `cmd >> file` | stdout appended |
| `cmd 2> file` | stderr (fd 2) to file |
| `cmd 2>> file` | stderr appended |
| `cmd > file 2>&1` | stdout and stderr to file |
| `cmd 2>&1 > file` | stderr to the *old* stdout (often a terminal) |
| `cmd &> file` | both to file (Bash); `&>> file` appends |
| `cmd >\| file` | overwrite even with `noclobber` set |
| `cmd <<< "$s"` | here-string: stdin is `$s` plus a newline |
| `cmd <<EOF ... EOF` | here-doc: stdin from the literal lines |
| `cmd <<-EOF` | here-doc, leading tabs stripped |
| `cmd <<'EOF'` | here-doc with no expansion (quoted delimiter) |
| `cmd < <(other)` | stdin from another command's stdout |
| `cmd > >(tee file)` | stdout piped into `tee` |
| `exec 3>file` / `exec 3>&-` | open / close fd 3 for the script |
| `exec {fd}>file` | allocate a free fd into `$fd` (Bash 4.1+) |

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

Here-docs with an unquoted delimiter expand `$vars` and `$(cmd)`;
quote the delimiter (`<<'EOF'`) for literal text. Indented here-docs
need `<<-` and real tab characters, not spaces.

## 13) Pipelines, exit codes, and subshells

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

- Without `pipefail`, a pipeline's status is the **last** command's.
  With `set -o pipefail` it is the last non-zero status (0 if none).
- `PIPESTATUS` is an array; any command — even `echo` — overwrites
  it. Copy it immediately: `st=("${PIPESTATUS[@]}")`.
- Command groups `{ a; b; }` run in the current shell: spacing and
  a trailing `;` (or newline) before `}` are required. Variables
  and `cd` changes persist.
- Subshells `( ... )` fork: they isolate variables, cwd, traps, and
  `set` changes. Pipelines run each stage in a subshell (except
  simple last-stage commands under `lastpipe`, off in scripts).
- `coproc` starts a two-way coprocess with fds in `$COPROC`.

```bash
grep -q x missing.txt | cat >/dev/null   # pipefail catches the grep failure
```

## 14) Control operators: `&&`, `||`, `;`, `&`, `!`

```bash
make && make install          # second runs only if first succeeds
make || { echo build failed; exit 1; }
cmd1; cmd2                    # always both, in order
cmd &                         # background; $! is its PID
cmd && echo ok || echo failed # careful: || also fires if echo ok fails
! grep -q pattern file        # invert status: true if grep fails
```

- `!` negates status and never triggers errexit. `a && b || c` runs
  `c` if `a` **or** `b` fails: prefer explicit `if` for three-way logic.
- `&` backgrounds the whole preceding pipeline/list, not one stage.
- Case: `;;` ends an item, `;&` falls through, `;;&` re-tests patterns.
- `cmd & wait $!` waits for that job; plain `wait` waits for all.

## 15) Job control

Job control (`jobs`, `fg`, `bg`) is for interactive shells; in
scripts enable it with `set -m` if needed, or manage PIDs directly.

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

- `fg`/`bg` in scripts need `set -m`. `wait "$pid"` returns its status;
  bare `wait` returns 0. Prefer TERM over `-9` (untrappable).

## 16) Traps and signals

| Signal | Meaning |
|---|---|
| `EXIT` (0), `ERR`, `DEBUG`, `RETURN` | pseudo-signals: exit / failing command / before a command / function return |
| `HUP` (1) `INT` (2) `QUIT` (3) | terminal closed / Ctrl-C / Ctrl-backslash |
| `PIPE` (13) `TERM` (15) | broken pipe / polite termination (`kill` default) |
| `USR1` (10) `USR2` (12) | user-defined |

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

Cleanup pattern — one function, re-entrant-safe:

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

- `EXIT` traps do not run on `SIGKILL`; design for TERM instead.
- Trap INT/TERM handlers should `exit` (130 / 143 = 128+signo) or the
  script resumes. Subshells reset caught traps; `ERR` needs `set -E`
  to fire inside functions.

## 17) String manipulation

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

- `${#s}` counts characters in a multibyte locale, bytes in the
  C locale. For bytes explicitly: `printf '%s' "$s" | wc -c`.
- Patterns after `# % /` are globs (`* ? [...]`), shortest match
  for `#`/`%`, longest for `##`/`%%`.
- For trimming whitespace built-in style:

```bash
trim() {
  local s=$1
  s="${s#"${s%%[![:space:]]*}"}"; s="${s%"${s##*[![:space:]]}"}"
  printf '%s' "$s"
}
```
## 18) Argument parsing: `getopts` and `getopt`

`getopts` is a Bash/POSIX builtin for short options. Leading `:`
in the optstring selects silent error mode (errors return `:` or
`?` with the offending option in `OPTARG` instead of a message).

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

Conventions:

- `--` ends option parsing; `getopts` stops before it, and the
  `shift` above leaves it consumed. Positional args after `--`
  may start with `-`.
- Long options (`--output=file`) are not supported by `getopts`.
  Hand-roll them:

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

GNU `getopt` (external, util-linux) normalises long options but
its output must be parsed with extreme care:

```bash
eval set -- "$(getopt -o vo:h --long verbose,output:,help -n "$0" -- "$@")"  # exact quoting required
```

For production scripts, a hand-rolled `case` loop (above) is the
most predictable option and needs no external `getopt`.

## 19) Logging and ANSI colors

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

- `printf '\033[...m'` is portable (`tput` spawns a process). Respect
  `NO_COLOR`; check `[[ -t 2 ]]` for stderr. Verbose logs go to stderr.
- `printf -v var 'fmt' args` formats into a variable, no subshell.

## 20) Filesystem tools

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

- Always prefer `find ... -print0` + `xargs -0` (or `-exec ... {} +`)
  over parsing `ls` output; filenames may contain spaces/newlines.
- `stat` flags differ between GNU and BSD; test before porting.

## 21) Text-processing tools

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

Notes: `grep pattern file` beats `cat file | grep pattern`
(useless use of cat). `uniq` only collapses *adjacent* duplicates,
so sort first. `jq -r` drops JSON quotes for plain strings.

## 22) Process substitution patterns

`<(...)` runs a command and gives its stdout as a file path that
can be read; `>(...)` gives a writable path. It works anywhere a
filename is accepted, and keeps pipelines in the current shell.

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

- Needs `/dev/fd` (fallback: `mkfifo`). Producer variables do not
  come back; read their output. Close `exec` fds (`exec 3<&-`) at the end.

## 23) Debugging and linting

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

- `{ set +x; } 2>/dev/null` turns tracing off without an extra
  trace line for the `set +x` itself.
- `DEBUG`/`RETURN` traps can log function entry/exit (needs
  `set -o functrace`):

```bash
set -o functrace
trap 'echo "enter ${FUNCNAME[0]}" >&2' DEBUG
trap 'echo "exit  ${FUNCNAME[0]} rc=$?" >&2' RETURN
```

- ShellCheck: `shellcheck script.sh` (fix every warning; quote
  expansions, use `mapfile`, avoid `ls` parsing).
- shfmt: `shfmt -i 2 -d script.sh` (diff) / `shfmt -w script.sh`.
- checkbashisms: `checkbashisms script.sh` flags Bash-only syntax
  when targeting `sh`.
- Hanging script: `bash -x` shows the last command; on Linux
  inspect with `strace -f -p <pid>`.

## 24) Performance and idioms

- Prefer builtins inside loops (`[[ ]]`, `printf`, `read`) over
  spawning external commands per iteration — each fork/exec costs.
- Read lines with `mapfile` instead of a `while read` loop when
  only the data is needed, not per-line side effects.
- Use `printf '%s\n' ...` instead of `echo -e`: `echo` flags
  (`-e`, `-n`) behave differently across shells; `printf` formats
  are identical everywhere. Also `echo` prints a leading `-n`
  literally in some shells, while `printf '%s'` never does.
- Glob instead of `ls`: `for f in dir/*` is safe if you guard the
  unmatched-literal case (section 10). Or `find -print0|xargs -0`.
- Avoid `cat file | grep`: pass the file directly (`grep p file`).
- Keep hot loops free of command substitution `$(...)` (a subshell
  per iteration); use `read`, `printf -v`, or arithmetic instead.
- Test files without spawning `test` per file: `[[ -e $f ]]` is a
  builtin and does no splitting.
- Sort/uniq in one pass with external tools is fine; do not
  reimplement with slow nested Bash loops.

```bash
cat file | while read -r l; do echo "$l"; done   # slow: useless cat + subshell
mapfile -t lines < file                            # fast: builtin read
printf '%s\n' "${lines[@]}"
```

## 25) Security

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

- **eval dangers:** `eval "$input"` executes whatever is in
  `$input`. Never build commands with `eval` from variables, file
  names, or environment data. Use arrays: `cmd=("$@"); "${cmd[@]}"`.
- **IFS:** word splitting depends on `$IFS`, which the environment
  can influence. Set `IFS` explicitly per command (`IFS= read -r`)
  and never rely on a modified global `$IFS` for security checks.
- **PATH hijack:** a script run from a writable directory with a
  relative `PATH` entry (`.`) can be tricked into running a planted
  `ls`. Use absolute paths for critical commands in privileged
  scripts, or pin `PATH` as above.
- **Predictable temp files:** `/tmp/output.$$` can be pre-created
  as a symlink by another user — writes then follow the link.
  Always use `mktemp`/`mktemp -d`, which create files atomically.
- **Option injection:** a filename beginning with `-` becomes a
  flag. Pass `--` before user-controlled paths where supported.
- **Secrets:** do not echo tokens, `set -x` scripts in CI with
  secret arguments, or store credentials in world-readable files.
  Prefer environment variables passed by the platform, mode 600.

## 26) Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Unquoted `$var` | splitting/globbing corrupts values with spaces | `"$var"`, `"${arr[@]}"`, `"$@"` |
| Parsing `ls` output | breaks on spaces/newlines/weird names | globs or `find -print0` + `xargs -0`/`mapfile -d ''` |
| `[` without spaces | `[` is a command; needs spaces around args and `]` | `[ "$a" = "$b" ]` (or use `[[ ]]`) |
| `==` inside `[ ]` | POSIX `test` uses `=`; `==` is Bash-extension/glob match | `[ "$a" = "$b" ]` or `[[ "$a" == "$b" ]]` |
| `-eq` on strings | numeric compare of non-numbers errors/garbage | `=`/`==` for strings, `-eq` for integers |
| `$(( ))` with empty var | reads as 0 silently, masking missing input | `${var:?}` or validate first |
| `local x=$(cmd)` | `local` returns 0, hiding command failure | declare `local x`, then assign separately |
| `cd` without check | writes files in the wrong directory | `cd dir || exit 1` |
| `rm -rf $dir/` unchecked | empty `$dir` becomes `rm -rf /` | `rm -rf -- "${dir:?}/"` |
| `set -e` with `&&`/`||` chains | no exit where expected, or surprise exits | explicit `if` and `|| exit` handlers |
| `((n++))` from 0 | returns status 1, `set -e` exits | `((n+=1))` or `n=$((n+1))` |
| Pipeline in a `while` loop | loop runs in a subshell; variables lost | redirect input or `< <(cmd)` |
| `read` trims spaces | leading/trailing blanks and backslashes lost | `IFS= read -r line` |
| Last line without newline | skipped by `read` loops | `while read \|\| [[ -n $line ]]` |
| `echo -e` / leading `-n` | inconsistent flags across shells | `printf '%s\n'` |
| Array `"$arr"` vs `"${arr[@]}"` | only first element expands | always `"${arr[@]}"` |
| `[[ $a == $b ]]` pattern RHS | unquoted `$b` is a glob pattern | quote RHS for literal compare |
| Traps on `INT` without `exit` | script resumes after Ctrl-C | `trap 'exit 130' INT` |
| `source` in a subshell/`$()` | state changes lost, surprises | `source` in the main shell |

## 27) Command appendix

Grouped by task; flags shown are the common ones.

| Task | Commands |
|---|---|
| Shell control | `set -euo pipefail`, `set -x`, `shopt -s nullglob`, `exec`, `source`/`.`, `exit`, `return`, `shift`, `trap`, `umask`, `readonly`, `export`, `unset`, `declare`, `local` |
| Inspection | `echo`, `printf`, `printf -v`, `read`, `mapfile`/`readarray`, `command -v`, `type`, `which`, `hash`, `jobs`, `fc`, `history` |
| Conditionals | `[[ ]]`, `[ ]`/`test`, `case`, `if/elif/else/fi`, `while`, `until`, `for`, `select`, `break`, `continue` |
| Files | `mkdir -p`, `cp -a`, `mv`, `rm`, `ln -s/-f`, `touch`, `stat`, `realpath`, `readlink -f`, `basename`, `dirname`, `du -sh`, `df -h`, `ls`, `file` |
| Finding files | `find` (`-name -type -mtime -size -newer -print0 -delete -exec`), `xargs` (`-0 -r -n -P -I`), `locate`, `fd` (external, if installed) |
| Archives | `tar` (`czf`, `tzf`, `xzf`, `-C`, `--strip-components`), `gzip`/`gunzip`, `zip`/`unzip` |
| Text search | `grep` (`-E -F -v -n -c -i -q -r`), `rg` (external, if installed) |
| Text editing | `sed` (`s///g`, `-i`, `-n p`), `awk` (`-F`, `-v`, `BEGIN/END`), `cut`, `tr`, `rev`, `jq` |
| Sorting/paging | `sort` (`-n -k -r -u`), `uniq -c`, `head`, `tail -f`, `less`, `wc -l/-c`, `tee`/`tee -a` |
| Processes/jobs | `sleep`, `wait`, `wait -n`, `jobs`, `fg`, `bg`, `kill`, `kill -0`, `disown`, `nohup`, `ps`, `pgrep`, `pkill` |
| Temp/scratch | `mktemp`, `mktemp -d`, `mkfifo` |
| Dates/ids | `date +%s`, `date '+%Y-%m-%d %H:%M:%S'`, `uuidgen` (external), `$RANDOM`, `$SECONDS`, `$EPOCHREALTIME` |
| Arithmetic/misc | `bc`, `dc` (external, if installed), `expr` (avoid; use `$(( ))`), `seq`, `yes`, `true`, `false`, `:` (no-op) |
| Checks | `bash -n`, `bash -x`, `shellcheck`, `shfmt -d/-w`, `checkbashisms` |
| Network (one-liners) | `curl -fsS`, `wget -qO-`, `ssh`, `scp`, `nc`/`netcat`, `ping` |

## 28) Official resources

- GNU Bash manual: <https://www.gnu.org/software/bash/manual/>
- Bash home page and change log: <https://www.gnu.org/software/bash/>
- POSIX shell specification (Open Group): <https://pubs.open-group.org/onlinepubs/9699919799/>
- ShellCheck wiki (quoting and pitfalls): <https://www.shellcheck.net/wiki/>
- `man bash`, `man shellcheck`, `man shfmt` on your system for the
  installed version of each tool.
