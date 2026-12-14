# Assembly x86-64 — Cheat Sheet

> Linux · NASM (Intel syntax) · SysV AMD64 ABI. المرجع للتجارب المعملية والتحليل.

## 1) البنية

```
nasm -f elf64 hello.asm -o hello.o
ld hello.o -o hello
./hello
```

```bash
# تفكيك ملف
objdump -d -M intel ./bin
gdb ./bin
# layout asm / break _start / si / info registers
```

## 2) السجلات (64-bit)

| السجل | 32 | 16 | 8 | الدور |
|---|---|---|---|---|
| `rax` | `eax` | `ax` | `al` | قيمة الإرجاع |
| `rbx` | `ebx` | `bx` | `bl` | محفوظ |
| `rcx` | `ecx` | `cx` | `cl` | 4th arg / عدّاد |
| `rdx` | `edx` | `dx` | `dl` | 3rd arg |
| `rsi` | `esi` | `si` | `sil` | 2nd arg / source |
| `rdi` | `edi` | `di` | `dil` | 1st arg / destination |
| `rbp` | `ebp` | `bp` | `bpl` | إطار المكدس |
| `rsp` | `esp` | `sp` | `spl` | قمة المكدس |
| `r8–r15` | `r8d…` | `r8w…` | `r8b…` | وسائط/محفوظة |

- `rax` للإرجاع، `rdx:rax` للقسمة/الضرب الكبير.
- `rsp` يجب أن يبقى محاذياً 16 بايت قبل `call`.
- `rbp, rbx, r12–r15` محفوظة عبر الاستدعاء (callee-saved).

## 3) وسائط الدوال (SysV)

| الوسيط | السجل |
|---|---|
| 1 | `rdi` |
| 2 | `rsi` |
| 3 | `rdx` |
| 4 | `rcx` |
| 5 | `r8` |
| 6 | `r9` |
| 7+ | على المكدس |

القيمة المرجعة: `rax` (و`rdx` للـ128-bit).

## 4) التعليمات الأساسية

### نقل

```asm
mov  rax, rbx        ; rax = rbx
mov  eax, 42         ; 32-bit
mov  rax, [rsi]      ; تحميل من الذاكرة
mov  [rdi], rax      ; تخزين
lea  rax, [rbx+8]    ; العنوان (ليس القيمة)
lea  rax, [rel msg]  ; عنوان نسبي
```

### حساب

```asm
add  rax, 5
sub  rax, rdx
imul rax, rbx
idiv rcx             ; rdx:rax / rcx → rax والباقي rdx
inc  rax
dec  rax
neg  rax
```

> قبل `idiv` صفّر `rdx` (`xor edx, edx`) للأعداد غير الموقعة، أو استخدم `cqo` للموقعة.

### بتّي

```asm
and rax, rbx
or  rax, 0xff
xor rax, rax         ; تصفير سريع
not rax
shl rax, 3           ; ×8
shr rax, 1           ; ÷2 (منطقي)
sar rax, 1           ; ÷2 (حسابي)
rol rax, 8
```

### مقارنة وقفز

```asm
cmp rax, rbx         ; rax - rbx (يحدّث الأعلام)
test rax, rax        ; rax & rax (صفر؟)
je  label            ; equal / zero
jne label
jg  label            ; signed >
jge label
jl  label
jle label
ja  label            ; unsigned >
jb  label
jmp label
```

| العلم | المعنى |
|---|---|
| `ZF` | النتيجة صفر |
| `SF` | الإشارة |
| `CF` | حمل/استعارة |
| `OF` | فيض |

### المكدس والاستدعاء

```asm
push rax
pop  rax
call func            ; يدفع عنوان العودة
ret

; prologue
push rbp
mov  rbp, rsp
sub  rsp, 32         ; مساحة محلية

; epilogue
mov rsp, rbp
pop rbp
ret
```

## 5) Hello World (NASM)

```asm
section .data
    msg db "hello", 10
    len equ $ - msg

section .text
    global _start

_start:
    mov rax, 1          ; sys_write
    mov rdi, 1          ; stdout
    mov rsi, msg
    mov rdx, len
    syscall

    mov rax, 60         ; sys_exit
    xor rdi, rdi
    syscall
```

### عبر libc

```asm
extern printf
extern exit

section .data
    fmt db "value=%d", 10, 0

section .text
    global main
main:
    push rbp
    mov  rbp, rsp
    mov  rsi, 42
    lea  rdi, [rel fmt]
    xor  eax, eax        ; عدد وسائط SSE
    call printf
    xor  eax, eax
    pop  rbp
    ret
```

```bash
nasm -f elf64 main.asm -o main.o
gcc main.o -o main -no-pie
```

## 6) أرقام syscall (Linux x86-64)

| rax | syscall | الوسائط |
|---|---|---|
| 0 | `read` | rdi=fd, rsi=buf, rdx=count |
| 1 | `write` | rdi=fd, rsi=buf, rdx=count |
| 2 | `open` | rdi=path, rsi=flags, rdx=mode |
| 3 | `close` | rdi=fd |
| 60 | `exit` | rdi=status |
| 231 | `exit_group` | rdi=status |

> جدول كامل: `ausyscall --dump` أو `/usr/include/x86_64-linux-gnu/asm/unistd_64.h`.

## 7) الذاكرة

```asm
section .data
    var dd 42          ; 4 بايت
    buf times 64 db 0

section .bss
    space resb 256     ; مساحة محجوزة غير مهيأة

section .rodata
    msg db "constant", 0
```

```asm
mov eax, dword [var]
mov byte [buf], 'A'
mov qword [rsp], 0
```

| الحجم | لاحقة |
|---|---|
| 1 | `byte` |
| 2 | `word` |
| 4 | `dword` |
| 8 | `qword` |

## 8) AT&T vs Intel

| Intel (NASM) | AT&T (GAS) |
|---|---|
| `mov rax, rbx` | `movq %rbx, %rax` |
| `mov rax, 42` | `movq $42, %rax` |
| `mov rax, [rdi]` | `movq (%rdi), %rax` |
| `lea rax, [rbx+8]` | `leaq 8(%rbx), %rax` |
| `add rax, 5` | `addq $5, %rax` |

> الترتيب معكوس في AT&T: المصدر ثم الهدف.

## 9) التحليل الأمني (مختصر)

```bash
checksec --file=./bin
readelf -h ./bin
readelf -s ./bin
objdump -d -M intel ./bin
strings -a ./bin
```

- **PIE**: عناوين عشوائية → تحتاج تسريب (leak).
- **NX**: المكدس غير قابل للتنفيذ → ROP بدل shellcode.
- **Canary**: حماية المكدس → تحتاج تسريب.
- **RELRO**: `Full` يمنع تعديل GOT.

```python
# pwntools
from pwn import *
p = process("./bin")
p.recvuntil(b"> ")
p.sendline(b"A" * 40)
```

> هذه الملاحظات للتدريب المعملي والاختبار المصرّح فقط.

## 10) أخطاء شائعة

| الخطأ | الحل |
|---|---|
| `mov rax, [var]` بدل `var` | `lea` للعنوان |
| نسيان `xor edx, edx` قبل `div` | تصفير الباقي |
| عدم محاذاة `rsp` | 16 بايت قبل `call` |
| استخدام `eax` ونسيان الجزء الأعلى | `xor eax, eax` يصفّر `rax` |
| `syscall` مع وسائط خاطئة | تحقّق من الجدول |
| `section .bss` بقيم أولية | ضعها في `.data` |
| نسيان `global _start` | يلزم للرابط |
| مقارنة موقّعة/غير موقّعة | `jg` مقابل `ja` |

## 11) أوامر مساعدة

```bash
nasm -f elf64 file.asm -o file.o
ld file.o -o file
gcc file.o -o file -no-pie
objdump -d -M intel file
gdb -q ./file
```
