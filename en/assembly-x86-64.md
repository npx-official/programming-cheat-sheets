# Assembly x86-64 — Cheat Sheet

> Linux · NASM (Intel syntax) · SysV AMD64 ABI. Reference for lab experiments and analysis.

## 1) Structure

```
nasm -f elf64 hello.asm -o hello.o
ld hello.o -o hello
./hello
```

```bash
# disassemble a file
objdump -d -M intel ./bin
gdb ./bin
# layout asm / break _start / si / info registers
```

## 2) Registers (64-bit)

| Register | 32 | 16 | 8 | Role |
|---|---|---|---|---|
| `rax` | `eax` | `ax` | `al` | return value |
| `rbx` | `ebx` | `bx` | `bl` | preserved |
| `rcx` | `ecx` | `cx` | `cl` | 4th arg / counter |
| `rdx` | `edx` | `dx` | `dl` | 3rd arg |
| `rsi` | `esi` | `si` | `sil` | 2nd arg / source |
| `rdi` | `edi` | `di` | `dil` | 1st arg / destination |
| `rbp` | `ebp` | `bp` | `bpl` | stack frame |
| `rsp` | `esp` | `sp` | `spl` | top of the stack |
| `r8–r15` | `r8d…` | `r8w…` | `r8b…` | arguments/callee-saved |

- `rax` for the return value, `rdx:rax` for division/large multiplication.
- `rsp` must stay 16-byte aligned before `call`.
- `rbp, rbx, r12–r15` are preserved across calls (callee-saved).

## 3) Function Arguments (SysV)

| Argument | Register |
|---|---|
| 1 | `rdi` |
| 2 | `rsi` |
| 3 | `rdx` |
| 4 | `rcx` |
| 5 | `r8` |
| 6 | `r9` |
| 7+ | on the stack |

Return value: `rax` (and `rdx` for 128-bit).

## 4) Basic Instructions

### Move

```asm
mov  rax, rbx        ; rax = rbx
mov  eax, 42         ; 32-bit
mov  rax, [rsi]      ; load from memory
mov  [rdi], rax      ; store
lea  rax, [rbx+8]    ; address (not the value)
lea  rax, [rel msg]  ; relative address
```

### Arithmetic

```asm
add  rax, 5
sub  rax, rdx
imul rax, rbx
idiv rcx             ; rdx:rax / rcx → rax and remainder rdx
inc  rax
dec  rax
neg  rax
```

> Before `idiv`, zero `rdx` (`xor edx, edx`) for unsigned numbers, or use `cqo` for signed.

### Bitwise

```asm
and rax, rbx
or  rax, 0xff
xor rax, rax         ; fast zeroing
not rax
shl rax, 3           ; ×8
shr rax, 1           ; ÷2 (logical)
sar rax, 1           ; ÷2 (arithmetic)
rol rax, 8
```

### Compare and Jump

```asm
cmp rax, rbx         ; rax - rbx (updates flags)
test rax, rax        ; rax & rax (zero?)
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

| Flag | Meaning |
|---|---|
| `ZF` | result is zero |
| `SF` | sign |
| `CF` | carry/borrow |
| `OF` | overflow |

### Stack and Calls

```asm
push rax
pop  rax
call func            ; pushes the return address
ret

; prologue
push rbp
mov  rbp, rsp
sub  rsp, 32         ; local space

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

### Via libc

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
    xor  eax, eax        ; number of SSE arguments
    call printf
    xor  eax, eax
    pop  rbp
    ret
```

```bash
nasm -f elf64 main.asm -o main.o
gcc main.o -o main -no-pie
```

## 6) Syscall Numbers (Linux x86-64)

| rax | syscall | Arguments |
|---|---|---|
| 0 | `read` | rdi=fd, rsi=buf, rdx=count |
| 1 | `write` | rdi=fd, rsi=buf, rdx=count |
| 2 | `open` | rdi=path, rsi=flags, rdx=mode |
| 3 | `close` | rdi=fd |
| 60 | `exit` | rdi=status |
| 231 | `exit_group` | rdi=status |

> Full table: `ausyscall --dump` or `/usr/include/x86_64-linux-gnu/asm/unistd_64.h`.

## 7) Memory

```asm
section .data
    var dd 42          ; 4 bytes
    buf times 64 db 0

section .bss
    space resb 256     ; reserved uninitialized space

section .rodata
    msg db "constant", 0
```

```asm
mov eax, dword [var]
mov byte [buf], 'A'
mov qword [rsp], 0
```

| Size | Suffix |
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

> The order is reversed in AT&T: source then destination.

## 9) Security Analysis (Brief)

```bash
checksec --file=./bin
readelf -h ./bin
readelf -s ./bin
objdump -d -M intel ./bin
strings -a ./bin
```

- **PIE**: randomized addresses → you need a leak.
- **NX**: the stack is non-executable → ROP instead of shellcode.
- **Canary**: stack protection → you need a leak.
- **RELRO**: `Full` prevents GOT modification.

```python
# pwntools
from pwn import *
p = process("./bin")
p.recvuntil(b"> ")
p.sendline(b"A" * 40)
```

> These notes are for lab training and authorized testing only.

## 10) Common Mistakes

| Mistake | Fix |
|---|---|
| `mov rax, [var]` instead of `var` | `lea` for the address |
| forgetting `xor edx, edx` before `div` | zero the remainder |
| `rsp` not aligned | 16 bytes before `call` |
| using `eax` and forgetting the upper part | `xor eax, eax` zeroes `rax` |
| `syscall` with wrong arguments | check the table |
| `section .bss` with initial values | put them in `.data` |
| forgetting `global _start` | required by the linker |
| signed/unsigned comparison | `jg` vs `ja` |

## 11) Helper Commands

```bash
nasm -f elf64 file.asm -o file.o
ld file.o -o file
gcc file.o -o file -no-pie
objdump -d -M intel file
gdb -q ./file
```
