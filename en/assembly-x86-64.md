# Assembly x86-64 — Cheat Sheet

> Linux x86-64 long mode, NASM/YASM (Intel syntax) and GAS (AT&T syntax), SysV AMD64 ABI. For systems programming, reverse engineering, compiler output reading, and authorized lab work.

## 1) Overview: Long Mode, Intel Syntax vs AT&T Syntax

x86-64 (AMD64/Intel 64) runs the CPU in **long mode**: 64-bit general registers, a flat memory model (segment bases are mostly ignored except FS/GS), RIP-relative addressing, and a 16-byte stack alignment convention on Linux (System V). Legacy 32-bit code runs in compatibility mode; this sheet covers native 64-bit code unless stated.

- **Intel syntax** (NASM, YASM, and `objdump -M intel`): destination first, no register prefix, memory in brackets.
- **AT&T syntax** (GNU GAS, default `objdump`): source first, `$` before immediates, `%` before registers, size suffix on the mnemonic (`movq`, `addl`).
- The assembler only translates text to machine code; the calling convention (which register holds which argument) is a separate agreement defined by the ABI, not by syntax.

```asm
; Intel syntax (NASM)
mov  rax, rbx           ; destination, source
mov  rax, 42            ; immediate
mov  rax, [rdi]         ; load from memory
lea  rax, [rbx + rcx*4] ; compute address
add  rax, 5
```

```asm
; AT&T syntax (GAS) — same instructions
movq %rbx, %rax
movq $42, %rax
movq (%rdi), %rax
leaq (%rbx,%rcx,4), %rax
addq $5, %rax
```

| Aspect | Intel (NASM) | AT&T (GAS) |
|---|---|---|
| Operand order | destination, source | source, destination |
| Immediate | `mov rax, 42` | `movq $42, %rax` |
| Register | `rax` | `%rax` |
| Memory | `[rbx+8]` | `8(%rbx)` |
| Indexed | `[rbx+rcx*4]` | `(%rbx,%rcx,4)` |
| Size suffix | operand size inferred / `byte`,`word`,`dword`,`qword` | required: `movb movw movl movq` |
| Dereference | brackets `[ ]` | parentheses `( )`, prefix `*` for indirect jumps/calls |

## 2) Toolchain: Assemblers, Linkers, Binutils

| Tool | Role | Typical use |
|---|---|---|
| `nasm` | Netwide Assembler (Intel syntax) | `nasm -f elf64 file.asm -o file.o` |
| `yasm` | NASM-compatible assembler | same flags as NASM |
| `as` (GAS) | GNU Assembler (AT&T or `.intel_syntax`) | compile a `.s` file |
| `ld` | static linker, no libc startup | link raw `_start` programs |
| `gcc` / `clang` | compiler + linker driver, links libc | link `main` programs that call libc |
| `objdump` | disassembler / section dump | `objdump -d -M intel prog` |
| `readelf` | ELF header/program/section/symbol inspect | `readelf -h -l -s prog` |
| `nm` | symbol table of an object/binary | `nm prog.o` |
| `strings` | printable strings inside a binary | `strings -a prog \| head` |
| `size` | section sizes (text/data/bss) | `size prog` |

```bash
# raw syscall program: assemble + link with ld (no libc)
nasm -f elf64 hello.asm -o hello.o
ld hello.o -o hello
./hello

# libc program: assemble + link with gcc
nasm -f elf64 main.asm -o main.o
gcc main.o -o main -no-pie
./main

# GAS variant (AT&T syntax in a .s file)
gcc -c prog.s -o prog.o
gcc prog.o -o prog

# clang as assembler/linker driver
clang -c prog.s -o prog.o
```

Notes:

- `-f elf64` selects the 64-bit ELF object format for NASM/YASM. Other targets: `elf32`, `macho64`, `win64`.
- `ld` leaves `_start` as the entry point and adds no C runtime; `gcc`/`clang` link the CRT startup code that calls `main` and then `exit`.
- `-no-pie` disables position-independent executable layout (useful in labs so addresses stay fixed); omit it for normal PIE builds.
- `objdump -d` disassembles executable sections only; add `-M intel` for Intel syntax (default is AT&T).
- `readelf -h` ELF header, `-l` program headers, `-S` section headers, `-s` symbols, `-r` relocations.
- `nm` shows `T` (text/global), `t` (local), `U` (undefined/imported), `D/B/R` data symbols; works on unstripped binaries and `.o` files.

## 3) Registers: Full Table

Each 64-bit general register has narrower views. Writing a 32-bit name (`eax`) zero-extends into the full 64-bit register; writing a 16-bit or 8-bit name leaves the upper bits unchanged.

| 64-bit | 32-bit | 16-bit | 8-bit low | Common role (Linux SysV) |
|---|---|---|---|---|
| `rax` | `eax` | `ax` | `al` | return value, syscall number, accumulator |
| `rbx` | `ebx` | `bx` | `bl` | callee-saved general purpose |
| `rcx` | `ecx` | `cx` | `cl` | 4th integer argument, shift count, loop counter |
| `rdx` | `edx` | `dx` | `dl` | 3rd integer argument, high half of `rdx:rax` for mul/div |
| `rsi` | `esi` | `si` | `sil` | 2nd integer argument, string source |
| `rdi` | `edi` | `di` | `dil` | 1st integer argument, string destination |
| `rbp` | `ebp` | `bp` | `bpl` | base pointer / frame pointer, callee-saved |
| `rsp` | `esp` | `sp` | `spl` | stack pointer, top of stack |
| `r8` | `r8d` | `r8w` | `r8b` | 5th integer argument |
| `r9` | `r9d` | `r9w` | `r9b` | 6th integer argument |
| `r10` | `r10d` | `r10w` | `r10b` | caller-saved, syscall 4th argument |
| `r11` | `r11d` | `r11w` | `r11b` | caller-saved, holds RFLAGS after `syscall` |
| `r12` | `r12d` | `r12w` | `r12b` | callee-saved |
| `r13` | `r13d` | `r13w` | `r13b` | callee-saved |
| `r14` | `r14d` | `r14w` | `r14b` | callee-saved |
| `r15` | `r15d` | `r15w` | `r15b` | callee-saved |

Special registers and notes:

- `rip` instruction pointer: next instruction to execute; not directly writable except via jumps/calls/returns. RIP-relative addressing uses it implicitly.
- `rflags` flags register (see Section 4). `pushf`/`popf` push/pop it.
- `xmm0`–`xmm15` SSE registers hold floating-point and vector data. First eight FP arguments go in `xmm0`–`xmm7` (SysV); FP return value in `xmm0`. Full 128-bit, or wider with AVX (`ymm`/`zmm`) — same numbering.
- High byte registers `ah bh ch dh` exist only in 16/8-bit legacy views and cannot be encoded together with `r8`–`r15` operands (a REX prefix is required for `r8b`–`r15b`, and REX makes the high-byte registers unavailable). The low byte registers `sil dil bpl spl` require a REX prefix and replace `ah`-style access in 64-bit code.
- Segment registers `cs ss ds es fs gs`: in 64-bit long mode the flat model sets most bases to 0 and limits are ignored, **except** `fs` and `gs`, which hold TLS bases (thread-local storage, stack canary at `fs:0x28` in libc binaries). Ordinary code rarely touches segments directly.

```asm
mov eax, 1          ; rax becomes 0x0000000000000001 (upper 32 bits cleared)
mov ax, 2           ; only low 16 bits change; bits 63:16 of rax unchanged
mov al, 3           ; only low 8 bits change
xor eax, eax        ; rax = 0, fastest way to zero a register
```

## 4) Addressing Modes

Effective address = **displacement + base + index × scale**, where scale is 1, 2, 4, or 8. This one formula covers locals, array elements, struct fields, and computed arithmetic.

| Form | Meaning | Example |
|---|---|---|
| immediate | constant embedded in the instruction | `mov rax, 42` |
| register | value in a register | `mov rax, rbx` |
| memory direct | address is a label/absolute | `mov rax, [var]` (PIC: prefer RIP-relative) |
| `[base]` | load/store at address in base | `mov rax, [rsi]` |
| `[base+disp]` | base plus signed displacement | `mov rax, [rbp-8]` local variable |
| `[base+index*scale]` | array element | `mov rax, [rbx+rcx*4]` int array |
| `[base+index*scale+disp]` | full form, struct array field | `mov rax, [rbx+rcx*8+16]` |
| `[rip+disp32]` | RIP-relative (assembler writes `rel`) | `lea rdi, [rel msg]` position-independent |
| absolute 64-bit | full address as immediate, `movabs` in GAS | `mov rax, 0x1122334455667788` |

```asm
; --- addressing examples (rdi = pointer, rcx = index) ---
mov rax, [rdi]              ; *p
mov rax, [rdi+8]            ; *(p+1) for 8-byte elements, or p->field2
mov rax, [rdi+rcx*8]        ; arr[i] for a long array
mov rax, [rbp-16]           ; local variable at rbp-16
mov [rdi+rax*4], ebx        ; arr[i] = value (store)
lea rsi, [rel msg]          ; address of a string, RIP-relative
lea rax, [rbx+rcx]          ; rax = rbx+rcx (math, no memory read)
lea rax, [rcx*3]            ; rax = rcx*3 (computed by CPU)
lea rax, [rax+rax*2]        ; rax = rax*3
```

LEA (load effective address) uses and idioms:

- Load the address of a label or field without dereferencing: `lea rdi, [rel fmt]`.
- Fast arithmetic without a multiply instruction: `lea rax, [rcx+rcx]` is `x*2`, `[rcx*4+rcx]` is `x*5`, `[rcx*8+8]` is `x*8+8`.
- LEA does **not** set flags (unlike `add`/`inc`), which is handy inside flag-sensitive sequences.

## 5) Flags and Conditional Jumps

`rflags` bits most code cares about:

| Bit | Flag | Meaning when set (1) |
|---|---|---|
| 0 | `CF` | carry out of unsigned addition, or borrow from unsigned subtraction; also last bit shifted/rotated out |
| 2 | `PF` | parity: low byte of result has even parity |
| 4 | `AF` | auxiliary carry: carry from/to bit 4 (used by BCD instructions) |
| 6 | `ZF` | result is zero |
| 7 | `SF` | sign: most significant bit of result is 1 (negative if signed) |
| 8 | `TF` | trap/single-step (debugger) |
| 9 | `IF` | interrupts enabled |
| 10 | `DF` | direction flag for string ops: 0 = forward (`cld`), 1 = backward (`std`) |
| 11 | `OF` | signed overflow: result out of range for two's complement |
| 21 | `ID` | CPUID supported (settable test bit) |

```asm
cmp rax, rbx        ; compute rax - rbx, set flags, discard result
test rax, rax       ; compute rax AND rax, set flags (ZF=1 if rax is 0)
add rax, 1          ; sets CF ZF SF OF PF AF
xor eax, eax        ; ZF=1 SF=0 CF=0 OF=0 — the idiom to zero rax
```

Signed vs unsigned interpretation matters after `cmp a, b`:

| Condition | Unsigned jump | Signed jump | Flag test |
|---|---|---|---|
| equal | `je`/`jz` | `je` | `ZF=1` |
| not equal | `jne`/`jnz` | `jne` | `ZF=0` |
| above / greater | `ja` | `jg` | unsigned: `CF=0 and ZF=0`; signed: `SF=OF and ZF=0` |
| above or equal / greater or equal | `jae`/`jnb`/`jnc` | `jge` | unsigned: `CF=0`; signed: `SF=OF` |
| below / less | `jb`/`jc`/`jnae` | `jl` | unsigned: `CF=1`; signed: `SF!=OF` |
| below or equal / less or equal | `jbe`/`jna` | `jle` | unsigned: `CF=1 or ZF=1`; signed: `ZF=1 or SF!=OF` |

Rule of thumb: pointers, sizes, and counts are **unsigned** (`ja/jb` family); values that can be negative are **signed** (`jg/jl` family). Using the wrong family is a classic bug (see Section 25).

## 6) Data Movement: MOV, XCHG, LEA, PUSH, POP

```asm
mov  rax, rbx            ; register to register
mov  eax, 42             ; immediate (zero-extends to rax)
mov  rax, [rsi]          ; load qword from memory (size from rax)
mov  [rdi], rax          ; store rax to memory
mov  rax, [rel var]      ; load via RIP-relative label
mov  byte [rdi], 'A'     ; size prefix needed: immediate has no size
mov  dword [rsp], 0      ; store a 4-byte zero
mov  qword [rsp], 0      ; store an 8-byte zero
xchg rax, rbx            ; swap two registers
xchg rax, [rsi]          ; swap with memory (implicit lock)
lea  rax, [rbx+8]        ; address arithmetic, no memory access
lea  rdi, [rel msg]      ; take the address of data (PIC-safe)
push rax                 ; rsp -= 8; store rax at [rsp]
push 42                  ; push immediate (sign-extended to 64-bit)
pop  rax                 ; load rax from [rsp]; rsp += 8
push rbp
pop  rbp
```

Rules and details:

- Memory-to-memory `mov` is illegal: `mov [rdi], [rsi]` does not encode. Go through a register: `mov rax,[rsi]` then `mov [rdi],rax`.
- When one operand is an immediate and the other is memory, the size is ambiguous, so write the prefix: `byte`, `word`, `dword`, `qword` (NASM), e.g. `mov dword [rbp-4], 0`.
- `mov` to a 32-bit register zero-extends; `mov` to a 16/8-bit register preserves upper bits. `movsx`/`movzx` sign-/zero-extend smaller sources (Section 25).
- `push`/`pop` always move `rsp` by 8 in 64-bit mode and are the only single-instruction ways to save/restore registers around calls.
- `xchg` with memory is implicitly locked (atomic exchange), rarely used for plain swaps.

## 7) Arithmetic: ADD, SUB, ADC, SBB, INC, DEC, NEG

```asm
add  rax, 5              ; rax += 5, sets CF/ZF/SF/OF
add  rax, rbx            ; rax += rbx
sub  rax, rdx            ; rax -= rdx
adc  rax, rcx            ; rax += rcx + CF (add with carry, multi-word math)
sbb  rax, rcx            ; rax -= rcx + CF (subtract with borrow)
inc  rax                 ; rax += 1 (does NOT set CF)
dec  rax                 ; rax -= 1 (does NOT set CF)
neg  rax                 ; rax = -rax (two's complement)
```

```asm
; 128-bit add: low halves then high halves with carry
add rax, rbx             ; low 64 bits
adc rdx, rcx             ; high 64 bits plus carry
```

- `inc`/`dec` update `OF SF ZF AF PF` but deliberately leave `CF` alone — important when a carry must survive a loop counter.
- `adc`/`sbb` chain multi-precision arithmetic: clear CF first (`xor eax,eax` is not enough if CF matters after... actually `xor` clears CF, or use `clc`), then `adc` per word.
- `neg 0` sets `CF=0`, `neg` of anything nonzero sets `CF=1`.

## 8) Logic and Bit Operations: AND, OR, XOR, NOT, TEST

```asm
and  rax, rbx            ; rax &= rbx
or   rax, 0xff           ; set low 8 bits
xor  rax, rbx            ; rax ^= rbx
not  rax                 ; bitwise NOT (no flags affected)
test rax, rax            ; AND with itself: ZF=1 iff rax==0
test al, 1               ; is the low bit set? (ZF=0 if odd)
xor  eax, eax            ; rax = 0 (also clears CF and OF)
```

Common idioms:

```asm
mov rax, rbx
and rax, 0xf             ; isolate low nibble (mask)
or  rax, 0x80            ; set bit 7
mov rbx, rax
not rax                  ; flip all bits
and rax, rbx             ; ~(a|b) building blocks, etc.
```

`test` is `and` that discards the result but keeps the flags — the standard way to check "is this zero / is this bit set" before a conditional jump.

## 9) Shifts and Rotates

```asm
shl rax, 3               ; left shift by 3 = multiply by 8
shr rax, 1               ; logical right shift = divide by 2 (unsigned)
sar rax, 1               ; arithmetic right shift = divide by 2 (signed, sign-filling)
rol rax, 8               ; rotate left (bits wrap around)
ror rax, 8               ; rotate right
rcl rax, 1               ; rotate through carry, left (9-bit rotate with CF)
rcr rax, 1               ; rotate through carry, right
shl rax, cl              ; count from CL register
```

- Count is an immediate (`imm8`) or the `cl` register only. In 64-bit mode the count is masked to 6 bits (0–63) for 64-bit operands.
- `shl`/`shr`/`sar` set `CF` to the last bit shifted out and set `ZF/SF/PF` from the result; `rol`/`ror` set only `CF` (and `OF` for 1-bit counts).
- `shr` on a negative signed value gives a huge positive result — use `sar` for signed division by powers of two.
- `rcl`/`rcr` rotate through `CF` (total width = operand size + 1 bit) and are used in multi-word shift sequences.

## 10) Multiply and Divide: MUL, IMUL, DIV, IDIV

```asm
; unsigned multiply: rdx:rax = rax * src
mul  rcx                 ; full 128-bit product in rdx:rax

; signed multiply, three forms
imul rcx                 ; rdx:rax = rax * rcx (full)
imul rax, rcx            ; rax = rax * rcx (low 64 bits)
imul rax, rcx, 10        ; rax = rcx * 10 (immediate third operand)

; unsigned divide: quotient in rax, remainder in rdx
xor  edx, edx            ; zero the high half first!
div  rcx                 ; rax = rdx:rax / rcx, rdx = remainder

; signed divide
cqo                      ; sign-extend rax into rdx:rax (rdx = all 1s if rax<0)
idiv rcx                 ; rax = rdx:rax / rcx, rdx = remainder (sign of dividend)
```

| Instruction | Operands | Result | Use for |
|---|---|---|---|
| `mul src` | implicit `rax` | `rdx:rax` = unsigned product | unsigned full multiply |
| `imul src` | implicit `rax` | `rdx:rax` = signed product | signed full multiply |
| `imul dst, src` | two operands | low half of product in dst | common case, faster than full form |
| `imul dst, src, imm` | three operands | dst = src × imm | constant multiplication (`x*10`) |
| `div src` | implicit `rdx:rax` | `rax` quotient, `rdx` remainder | unsigned division |
| `idiv src` | implicit `rdx:rax` | `rax` quotient, `rdx` remainder | signed division (needs `cqo` first) |

Sign extension before division:

- `cdq` sign-extends `eax` into `edx` (32-bit), `cqo` sign-extends `rax` into `rdx` (64-bit). Without it, a negative dividend becomes a huge positive 128-bit number and `idiv` gives wrong results or raises `#DE` (SIGFPE).
- For unsigned `div`, zero `rdx` instead: `xor edx, edx` (32-bit) or `xor edx, edx` also clears upper `rdx` because a 32-bit write zero-extends.
- Division by zero, or a quotient that does not fit in `rax`, raises the `#DE` exception, which Linux reports as SIGFPE (crash).
- 8/16-bit forms use `ax`/`al` and the `dx:ax` pair analogously; prefer 32/64-bit forms in modern code.

```asm
; example: print-ish math — (a * 10 + b) / 3, remainder kept
mov  eax, 7              ; a
imul eax, eax, 10        ; a*10 (32-bit form, zero-extends result is NOT guaranteed — see pitfalls)
add  eax, 5              ; + b
xor  edx, edx            ; zero high half for unsigned div
mov  ecx, 3
div  ecx                 ; eax = quotient, edx = remainder
```

Note: `imul eax, eax, 10` writes only `eax`; upper bits of `rax` are cleared by any 32-bit register write, so using `eax` throughout keeps `rax` clean.

## 11) Jumps: JMP and the Complete Jcc Table

```asm
jmp  label               ; unconditional near jump
je   equal_label         ; ZF=1
jne  not_equal_label     ; ZF=0
cmp  rax, 10
jg   greater_signed      ; signed >
ja   greater_unsigned    ; unsigned >
```

Complete conditional mnemonic table (all set by the preceding `cmp`/`test`/arithmetic):

| Mnemonic(s) | Condition (after `cmp dst, src`, flags from dst−src) | Signed/unsigned |
|---|---|---|
| `jo` | overflow | OF=1 |
| `jno` | no overflow | OF=0 |
| `js` | sign | SF=1 |
| `jns` | no sign | SF=0 |
| `je` / `jz` | equal / zero | ZF=1 |
| `jne` / `jnz` | not equal / nonzero | ZF=0 |
| `jb` / `jc` / `jnae` | below / carry | unsigned dst < src, CF=1 |
| `jae` / `jnb` / `jnc` | above or equal / no carry | unsigned dst ≥ src, CF=0 |
| `jna` / `jbe` | not above / below or equal | unsigned dst ≤ src, CF=1 or ZF=1 |
| `ja` / `jnbe` | above | unsigned dst > src, CF=0 and ZF=0 |
| `jl` / `jnge` | less | signed dst < src, SF≠OF |
| `jge` / `jnl` | greater or equal | signed dst ≥ src, SF=OF |
| `jle` / `jng` | less or equal | signed dst ≤ src, ZF=1 or SF≠OF |
| `jg` / `jnle` | greater | signed dst > src, SF=OF and ZF=0 |
| `jp` / `jpe` | parity even | PF=1 |
| `jnp` / `jpo` | parity odd | PF=0 |
| `jcxz` / `jecxz` / `jrcxz` | cx/ecx/rcx = 0 | (no flags) |

```asm
; signed max(a, b) skeleton: result in rax
cmp  rdi, rsi
jge  .done               ; if a >= b keep a in rax
mov  rax, rsi            ; else rax = b
.done:
```

Indirect jumps: `jmp rax` and `jmp [tbl+rax*8]` jump to a computed/computed-table address. A far jump (`jmp far [mem]`, loads a new CS plus EIP) exists on x86 but is almost never used in 64-bit Linux user code; near jumps dominate.

## 12) Loop Instructions: LOOP, LOOPE, LOOPNE, JRCXZ

These decrement `rcx` and jump if the counter is nonzero. They do **not** read or set flags (except the `E`/`NE` variants test ZF after decrementing).

```asm
mov  rcx, 10             ; trip count
xor  eax, eax            ; sum = 0
.loop:
    add  rax, rcx        ; sum += rcx
    loop .loop           ; rcx--; jump if rcx != 0

; loop while condition also holds (scan until ZF=1 or rcx=0)
mov  rcx, len
.scan:
    cmp  byte [rdi], 0
    je   .found          ; early exit on zero byte
    inc  rdi
    dec  rcx
    jnz  .scan           ; manual loop: clearer than LOOPNE
```

| Instruction | Decrements `rcx`? | Jump condition |
|---|---|---|
| `loop label` | yes | `rcx != 0` |
| `loope` / `loopz label` | yes | `rcx != 0` and `ZF=1` (equal/zero) |
| `loopne` / `loopnz label` | yes | `rcx != 0` and `ZF=0` (not equal) |
| `jrcxz label` | no | `rcx == 0` (64-bit form; `jecxz` 32-bit, `jcxz` 16-bit) |

Modern compilers rarely emit `loop` (it is slow on some microarchitectures and `rcx` is a valuable argument register); write explicit `dec`/`cmp` + jump instead. The string instructions in Section 14 are the useful counter-based primitives.

## 13) Stack Discipline, CALL, RET, ENTER/LEAVE

The stack grows **downward**. `push` subtracts 8 from `rsp` and stores; `pop` loads and adds 8. `call` pushes the return address (the next instruction's address) and jumps; `ret` pops it back into `rip`.

```asm
call func                ; push return address, jump to func
func:
    ret                  ; pop return address, jump back

; --- standard frame (prologue / epilogue) ---
myfunc:
    push rbp             ; save caller's frame pointer
    mov  rbp, rsp        ; rbp = base of this frame
    sub  rsp, 32         ; allocate 32 bytes of locals (multiple of 16, see alignment)
    ; ... locals accessed as [rbp-8], [rbp-16], ...
    mov  rsp, rbp        ; tear down locals
    pop  rbp             ; restore caller's rbp
    ret

; leave is exactly: mov rsp, rbp ; pop rbp
leave
ret
```

Call/return variants and notes:

- `call rel32` (near call) is what assemblers emit for a direct label: push RIP + jump relative. `call rax` / `call [mem]` are indirect calls through a register or function pointer.
- `call far [mem]` loads a new code segment + instruction pointer from memory (48/80-bit descriptor pointer). In 64-bit long mode far calls are heavily restricted and effectively unused in Linux user code.
- `ret imm16` (e.g. `ret 16`) pops the return address **and** adds `imm16` to `rsp`, discarding stack arguments. The SysV ABI cleans arguments in the caller, so plain `ret` is the norm on Linux; `ret imm` appears in 32-bit stdcall (Windows x86) code.
- `enter 32, 0` is a macro for `push rbp; mov rbp, rsp; sub rsp, 32`; `leave` undoes it. Compilers rarely emit `enter` (hard to optimize); write the explicit sequence or just `leave` after `mov rsp, rbp` style frames.
- Never `pop` more values than you pushed: after `ret`, `rsp` must be exactly where the caller expects, or the next `ret` jumps into garbage.

## 14) String Operations: MOVS, CMPS, SCAS, LODS, STOS

String instructions use implicit registers: `rsi` = source, `rdi` = destination, `rcx` = count, `rax` = accumulator, and they walk in the direction set by `DF`. Size suffixes `b/w/d/q` select byte/word/dword/qword elements. Always `cld` (clear DF) before relying on forward direction.

| Instruction | Implicit operands | Action |
|---|---|---|
| `movs` | `rsi` → `rdi`, `rcx` count | copy one element, advance both pointers |
| `cmps` | `rsi` vs `rdi`, `rcx` count | compare elements, set flags like `cmp`, advance both |
| `scas` | `rax` (accumulator) vs `rdi`, `rcx` count | compare accumulator element with `[rdi]`, advance `rdi` only |
| `lods` | `rsi` → `rax` | load element into accumulator, advance `rsi` |
| `stos` | `rax` → `rdi` | store accumulator element to `[rdi]`, advance `rdi` |

Repeat prefixes:

| Prefix | Behavior |
|---|---|
| `rep` | repeat while `rcx != 0` (for `movs`/`stos`/`lods`) |
| `repe` / `repz` | repeat while `rcx != 0` and `ZF=1` (for `cmps`/`scas`: keep going while elements are equal) |
| `repne` / `repnz` | repeat while `rcx != 0` and `ZF=0` (for `cmps`/`scas`: keep going while elements differ) |

```asm
cld                      ; DF=0, forward direction (required before rep string ops)

; memcpy(rdi=dst, rsi=src, rdx=len): copy bytes
mov  rcx, rdx
rep  movsb               ; copy len bytes from [rsi] to [rdi]

; memset(rdi=dst, rsi=byte value, edx=len): fill with a byte
mov  rcx, rdx
mov  eax, esi            ; AL = fill byte
rep  stosb               ; store AL at [rdi], rcx times

; strlen via scasb: find the NUL terminator
mov  rcx, -1             ; huge count
xor  eax, eax            ; AL = 0 (searching for NUL)
repne scasb              ; scan until AL == [rdi]
mov  rax, rcx            ; rax = ~remaining; length computed below
not  rax                 ; length = -1 - rcx (bytes including terminator, minus 1)
; rax is now the string length
```

Direction flag: `cld` clears DF (forward, pointers increase); `std` sets DF (backward, pointers decrease — used for copying a buffer from its end). The ABI requires DF=0 on function entry and exit, so always `cld` before string code you write.

## 15) Miscellaneous and Control Instructions

```asm
nop                      ; 0x90, no-op (alignment padding, patch placeholder)
hlt                      ; halt until interrupt (privileged; crashes in user mode)
cpuid                    ; load CPU feature flags into eax/ebx/ecx/edx (input in eax)
rdtsc                    ; timestamp counter into edx:eax (cycle-ish time source)
ud2                      ; deliberately invalid opcode -> SIGILL (abort / __builtin_trap)
int3                     ; breakpoint instruction -> SIGTRAP (debuggers use it)
syscall                  ; Linux kernel entry (Section 16)
sysret                   ; return from kernel to user (privileged, kernel code)
```

| Instruction | Purpose / notes |
|---|---|
| `nop` | single/multi-byte padding to align loops and branches; also produced by assemblers for `.p2align` fills |
| `hlt` | stops the CPU until an interrupt arrives; only ring 0. In user code it faults |
| `cpuid` | reports vendor string, feature bits (SSE/AVX), max leaf. Input leaf number in `eax` (and sub-leaf in `ecx`); results in `eax ebx ecx edx`. Leaf 1: `ecx` bit 28 = AVX, `edx` bit 25 = SSE, etc. |
| `rdtsc` | reads the time-stamp counter into `edx:eax` (EDX high, EAX low); invariant TSC makes it roughly cycles since boot on modern CPUs; not a reliable wall clock |
| `ud2` | undefined instruction, raises SIGILL — compilers emit it after `unreachable`/`abort` paths |
| `int3` | 0xCC breakpoint byte; GDB sets it to plant breakpoints |
| `syscall` | fast kernel entry: jumps to LSTAR MSR handler, saves RIP in `rcx`, RFLAGS in `r11`. See Section 16 |
| `sysret` | kernel-only return to user mode; restores RIP from `rcx`, RFLAGS from `r11` |
| `int 0x80` | legacy 32-bit Linux syscall gate (ia32 table); works in compat mode, numbers differ from the 64-bit table |

## 16) Linux Syscalls: INT/SYSCALL and the Number Table

`syscall` instruction protocol: number in `rax`, arguments in `rdi rsi rdx r10 r8 r9` (note: **r10**, not rcx — rcx is clobbered with the return RIP and r11 with RFLAGS). Return value (or negative errno) in `rax`. Only `rax`, `rcx`, and `r11` are changed by the kernel side of `syscall` itself; the rest follow the usual caller-saved rules of the ABI.

| rax | Name | Arguments (rdi, rsi, rdx, r10, r8, r9) | Returns |
|---|---|---|---|
| 0 | `read` | fd, buf, count | bytes read or −errno |
| 1 | `write` | fd, buf, count | bytes written or −errno |
| 2 | `open` | pathname, flags, mode | new fd or −errno |
| 3 | `close` | fd | 0 or −errno |
| 5 | `fstat` | fd, statbuf | 0 or −errno |
| 8 | `lseek` | fd, offset, whence | new offset or −errno |
| 9 | `mmap` | addr, length, prot, flags, fd, offset | address or −errno (in rax, looks like a huge pointer on error) |
| 10 | `mprotect` | addr, length, prot | 0 or −errno |
| 11 | `munmap` | addr, length | 0 or −errno |
| 12 | `brk` | new_end (0 = query) | current program break |
| 16 | `ioctl` | fd, request, arg | result or −errno |
| 17 | `pread64` | fd, buf, count, offset | bytes read |
| 18 | `pwrite64` | fd, buf, count, offset | bytes written |
| 21 | `access` | pathname, mode | 0 or −errno |
| 22 | `pipe` | pipefd[2] | 0 or −errno |
| 35 | `nanosleep` | req, rem | 0 or −errno |
| 39 | `getpid` | — | process id |
| 41 | `socket` | domain, type, protocol | new fd |
| 42 | `connect` | fd, addr, addrlen | 0 or −errno |
| 43 | `accept` | fd, addr, addrlen | new fd |
| 49 | `bind` | fd, addr, addrlen | 0 or −errno |
| 50 | `listen` | fd, backlog | 0 or −errno |
| 56 | `clone` | flags, stack, ... | child pid (in parent) / 0 (in child) |
| 57 | `fork` | — | child pid in parent, 0 in child, −errno on error |
| 58 | `vfork` | — | like fork, shares address space until exec/exit |
| 59 | `execve` | pathname, argv, envp | only returns on error (−errno) |
| 60 | `exit` | status | never returns (single thread) |
| 61 | `wait4` | pid, status, options, rusage | child pid or −errno |
| 62 | `kill` | pid, sig | 0 or −errno |
| 72 | `fcntl` | fd, cmd, arg | varies |
| 78 | `getdents64` | fd, dirp, count | bytes read |
| 89 | `readlink` | path, buf, bufsiz | bytes read |
| 102 | `getuid` | — | user id |
| 104 | `getgid` | — | group id |
| 106 | `stat` | pathname, statbuf | 0 or −errno |
| 107 | `fstat` is 5 — use `newfstatat` (262) for `fstatat` |
| 137 | `statfs` | path, buf | 0 or −errno |
| 202 | `futex` | uaddr, op, val, timeout, uaddr2, val2 | varies (threading primitive) |
| 217 | `getdents` is 78; `readdir` uses `getdents64` |
| 218 | `set_tid_address` | tidptr | tid |
| 228 | `clock_gettime` | clk_id, timespec | 0 or −errno |
| 231 | `exit_group` | status | never returns (all threads) |
| 257 | `openat` | dirfd, pathname, flags, mode | new fd |
| 262 | `newfstatat` (`fstatat`) | dirfd, pathname, statbuf, flags | 0 or −errno |
| 281 | `epoll_pwait` | epfd, events, maxevents, timeout, sigmask | ready count |
| 302 | `prlimit64` | pid, resource, new, old | 0 or −errno |
| 313 | `finit_module` | fd, param_values, flags | 0 or −errno |
| 318 | `getrandom` | buf, buflen, flags | bytes read |
| 435 | `clone3` | cl_args, size | like clone, struct-based |

Essential subset most often written by hand:

```asm
; write(1, msg, len)
mov  rax, 1              ; sys_write
mov  rdi, 1              ; fd = stdout
lea  rsi, [rel msg]      ; buf
mov  rdx, msg_len        ; count
syscall

; read(0, buf, 128) — stdin into a .bss buffer
mov  rax, 0              ; sys_read
xor  edi, edi            ; fd = stdin
lea  rsi, [rel buf]
mov  edx, 128
syscall                  ; rax = bytes read

; open("file", O_RDONLY=0, 0) then close(fd)
mov  rax, 2              ; sys_open
lea  rdi, [rel path]
xor  esi, esi            ; flags = O_RDONLY
xor  edx, edx            ; mode unused without O_CREAT
syscall                  ; rax = fd
mov  r12, rax            ; save fd in callee-saved r12
; ... use r12 as fd ...
mov  rax, 3              ; sys_close
mov  rdi, r12
syscall

; exit(0)
mov  rax, 60
xor  edi, edi
syscall
```

Full authoritative table: `ausyscall x86_64 --dump`, or `/usr/include/x86_64-linux-gnu/asm/unistd_64.h`, or the man-pages `syscalls(2)`. Error values are negative errno in `rax` (range −1..−4095 means error); libc wrappers translate them to −1 plus `errno`.

## 17) System V ABI (Linux/macOS x86-64): Calling Convention Deep Dive

The System V AMD64 ABI is the contract between caller and callee on Linux. Every rule below is observable in compiler-generated assembly.

### Argument registers

| Argument # | Integer/pointer | Floating point (SSE) |
|---|---|---|
| 1 | `rdi` | `xmm0` |
| 2 | `rsi` | `xmm1` |
| 3 | `rdx` | `xmm2` |
| 4 | `rcx` | `xmm3` |
| 5 | `r8` | `xmm4` |
| 6 | `r9` | `xmm5` |
| 7, 8 | stack: `[rsp+8]`, `[rsp+16]` at call site (before the call pushes the return address) | `xmm6`, `xmm7` |
| 9+ | further stack slots `[rsp+24]`, `[rsp+32]`, ... | stack (passed by reference semantics for some classes) |

Return value: integer/pointer in `rax`; a second integer-class eightbyte in `rdx`; floating point in `xmm0` (and `xmm1` for complex/pairs). Structs up to 16 bytes can return in `rax`/`rdx` register pairs by classification; larger structs use a **hidden pointer**: the caller allocates space for the result, passes a pointer to it as an implicit first argument in `rdi` (shifting every explicit argument one register), and the callee writes the struct there and returns that same pointer in `rax`.

### Register preservation

| Class | Registers | Rule |
|---|---|---|
| Caller-saved (volatile) | `rax rcx rdx rsi rdi r8 r9 r10 r11` | may be destroyed by any call; save them yourself if needed after the call |
| Callee-saved (nonvolatile) | `rbx rbp r12 r13 r14 r15` (+ `rsp`) | callee must restore original values before `ret` if it uses them |
| Scratch by convention | `rax` return, `rcx`/`r11` clobbered by `syscall` | |

`rsp` and `rbp`: `rsp` tracks the current top of stack at all times. `rbp` (if the frame pointer is kept) points at the saved-rbp slot; locals live at negative offsets from `rbp`. Optimized code often omits the frame pointer, but the alignment and preservation rules still apply.

### Stack alignment — the 16-byte rule

> **At the moment just before a `call` instruction executes, `rsp` must be 16-byte aligned.** Equivalently, on function entry (after the call pushed the 8-byte return address) `rsp % 16 == 8`.

Why it exists: SSE/AVX `movaps`/`movups`-aligned spills, libc `printf` family, and vectorized code assume it. Violating it is the classic cause of a crash inside `printf` (SIGSEGV in `movaps`) — the alignment bug only shows up when a library function touches aligned SSE registers.

Worked example — entry to `main` has `rsp ≡ 8 (mod 16)` because `call main` pushed a return address:

```asm
main:
    push rbp             ; rsp now 16-byte aligned (rsp % 16 == 0)
    mov  rbp, rsp        ; frame base
    sub  rsp, 24         ; 24 bytes of locals would misalign: 0 - 24 ≡ 8 (mod 16) — WRONG before a call
    ; fix: round the allocation up to a multiple of 16 that also leaves rsp aligned:
    sub  rsp, 16         ; one 16-byte local slot: rsp stays aligned, safe to call
    ; ... or sub rsp, 32 for two slots
    call printf          ; safe: rsp % 16 == 0 at the call
```

Padding rule: after establishing the frame pointer, allocate locals in multiples of 16 bytes total (locals rounded up, plus 8 if needed so that `rsp` is aligned before each call). If you push an odd number of registers, add a compensating `sub rsp, 8` (or push a dummy) before calling.

### Red zone

The 128 bytes **below** `rsp` (`[rsp-128, rsp)`) are the *red zone*: leaf functions (functions that make no calls) may use it for temporaries without adjusting `rsp`, because signal handlers and interrupts are required to preserve it. The moment a function makes a call, the red zone is gone (the callee owns stack below the new `rsp`). Compilers use it for leaf-function locals; never rely on it across a `call`.

### Variadic functions

For variadic calls (`printf` and friends): the number of vector (SSE) registers used must be in `al` on entry (0–8); set `xor eax, eax` when passing no floating-point arguments. The callee may spill the register save area (the six integer argument registers and eight SSE registers are saved at fixed offsets in the prologue of variadic functions such as `printf` itself).

### Structs, by-value, and other ABI details

- Structs are classified eightbyte-by-eightbyte (INTEGER, SSE, etc.) and passed in registers when small; memory-class structs are copied onto the stack by the caller.
- `rax` also carries the count of vector registers for variadic calls (above) — a frequent assembly bug is forgetting `xor eax, eax` before calling `printf`, which makes the callee spill garbage SSE registers (usually benign, but still wrong).
- Tail calls: `jmp` to another function with arguments already in place reuses the current frame — the callee's `ret` returns directly to the original caller.

## 18) Windows x64 Calling Convention (Contrast)

Windows x64 (`Microsoft x64 ABI`, used for Win64 and UEFI) differs from SysV in argument registers, stack arguments, and alignment details.

| Aspect | Linux SysV | Windows x64 |
|---|---|---|
| Integer args 1–4 | `rdi rsi rdx rcx` | `rcx rdx r8 r9` |
| Integer args 5+ | stack at `[rsp+8]` downward from `[rsp]` | stack, first stack arg at `[rsp+32]` at call site (after 32-byte shadow space) |
| FP args 1–4 | `xmm0`–`xmm3` (independent sequence) | `xmm0`–`xmm3` by position, matching integer slots |
| Shadow space | none | caller reserves 32 bytes (4 slots) for callee to spill rcx/rdx/r8/r9 home space |
| Alignment at call | `rsp` 16-byte aligned before `call` | `rsp` 16-byte aligned before `call` (same rule, entry `rsp % 16 == 8`) |
| Caller-saved | `rax rcx rdx rsi rdi r8–r11` | `rax rcx rdx r8 r9 r10 r11` (rsi/rdi are callee-saved on Windows) |
| Red zone | 128 bytes below `rsp` | none (no red zone; stack probing for large frames) |
| Variadic `al` | yes, count of SSE regs | no (position-based xmm slots) |

```asm
; Windows x64: call func(a=rcx, b=rdx, c=r8, d=r9, e=[rsp+32])
sub  rsp, 40             ; 32-byte shadow space + 8 alignment padding
mov  qword [rsp+32], e   ; 5th argument
mov  rcx, a
mov  rdx, b
mov  r8, c
mov  r9, d
call func
add  rsp, 40
```

When reading Windows binaries (or UEFI firmware), expect `rcx` first and look for the 32-byte shadow space the caller reserves. Cross-convention calls are a common cause of "works on Linux, crashes on Windows" assembly bugs.

## 19) ELF File Layout: Sections, Program Headers, Entry Points

An ELF executable has two views: **sections** (for linking/debugging) and **segments/program headers** (for loading). The loader cares about program headers; `objdump`/`nm` care about sections.

| Section | Contents | Typical flags |
|---|---|---|
| `.text` | machine code | read + execute (`AX`) |
| `.rodata` | read-only constants: strings, float literals, jump tables | read (`A`) |
| `.data` | initialized writable globals/statics | read + write (`WA`) |
| `.bss` | uninitialized (zero-filled) writable globals; occupies no file space | read + write (`WA`, `NOBITS`) |
| `.data.rel.ro` | read-only after relocation (vtable-style pointers) | read (`A`) |
| `.got` / `.got.plt` | global offset table: resolved addresses of external functions/variables | read + write |
| `.plt` | procedure linkage table stubs that jump through `.got` | read + execute |
| `.symtab` / `.strtab` | symbol table + names (absent when stripped) | debug/link info |
| `.eh_frame` | exception/unwind metadata | read |
| `.note*` | build-id and ABI notes | read |

Program headers (`PT_LOAD` segments) describe what the kernel maps into memory: code segment (R-X), data segment (RW-), plus `PT_INTERP` (dynamic linker path, e.g. `/lib64/ld-linux-x86-64.so.2`), `PT_DYNAMIC` (relocations/libraries), `PT_TLS`, `PT_GNU_RELRO`, `PT_GNU_STACK` (executable-stack or NX marking).

Entry points:

- **`_start`** — raw program entry (no libc). The kernel sets up the stack with `argc`, `argv[]`, `envp[]`, and auxv; `_start` must parse them itself and finish with the `exit`/`exit_group` syscall. Linked with `ld`.
- **`main`** — C entry. The CRT startup (`__libc_start_main`) runs initializers, calls `main(argc, argv, envp)`, then calls `exit` with the return value. Linked with `gcc`/`clang` and the C library.
- A static binary has no `PT_INTERP`; a dynamic (PIE or non-PIE) binary loads libc via the interpreter. `readelf -h` shows `Entry point address` and `Type: EXEC` (non-PIE) vs `DYN` (PIE/shared object).

```bash
readelf -h ./prog          # ELF header: class, entry, type (EXEC/DYN)
readelf -l ./prog          # program headers: LOAD segments, INTERP, GNU_STACK
readelf -S ./prog          # section headers: .text .rodata .data .bss sizes
readelf -s ./prog          # symbol table
size ./prog                # text/data/bss totals
file ./prog                # quick: ELF 64-bit, pie/non-pie, stripped?
```

## 20) Assembler Directives: NASM and GAS

### NASM / YASM directives

```asm
section .data            ; choose the current output section
section .text
section .bss
section .rodata

global _start            ; export symbol to the linker (underscore: _start, main)
extern printf            ; import symbol from another object/libc
global helper:function   ; (size hint form, optional)

msg   db "hello", 10, 0  ; define byte(s): db = byte, dw = word, dd = dword, dq = qword
count dw 42              ; 16-bit initialized value
table dd 1, 2, 3         ; 32-bit values
ptr   dq msg             ; 64-bit address constant
flt   dd 3.14            ; float literal (dd = single, dq = double? NASM: dd float, dq double)
buf   times 64 db 0      ; repeat: 64 zero bytes
pad   times 16-$+$$ db 0 ; pad to offset 16 within the section/dollar scale

len   equ $ - msg        ; $ = current address, $$ = start of current section
ALIGN equ 16
%define SYS_write 1      ; preprocessor-style constant (does not emit bytes)
%macro RETZ 0            ; macro definition
    test rax, rax
    jz %1
%endmacro
```

| Directive | Meaning |
|---|---|
| `section .text/.data/.bss/.rodata` | switch output section |
| `global name` | make `name` visible to the linker (linkable entry) |
| `extern name` | declare imported symbol resolved at link time |
| `db/dw/dd/dq` (also `do`, `dt`, `dy` for legacy x87 sizes) | emit initialized bytes/words/dwords/qwords |
| `resb/resw/resd/resq` | reserve uninitialized space in `.bss` (no file bytes) |
| `times N <directive>` | repeat an emission N times |
| `equ expr` | assemble-time constant (emits no bytes); `$ - label` measures sizes |
| `$` / `$$` | current position / start of current section |
| `align 16` (or `alignb`) | pad to a 16-byte boundary with NOPs/zeros |
| `%define`, `%macro`, `%ifdef` | preprocessor constants, macros, conditionals |

### GAS directives (brief)

GAS uses `.section`, `.globl`, `.extern` is implicit, `.equ`, `.align`, and data directives `.byte .word .long .quad` (`.value/.short`, `.int`, `.float/.double` aliases). Labels end with `:`; comments are `#` (or `//` in some modes); strings with `.asciz` are NUL-terminated.

```asm
    .section .rodata
msg:
    .asciz "hello\n"
    .section .text
    .globl _start
_start:
    mov $1, %rax
    mov $1, %rdi
    lea msg(%rip), %rsi
    mov $6, %rdx
    syscall
    mov $60, %rax
    xor %rdi, %rdi
    syscall
    .section .bss
buf: .skip 128           ; reserve 128 zero bytes
len = . - msg            ; . = current position (GAS equivalent of $)
```

## 21) Complete Programs

### Hello world — raw syscalls, no libc (NASM, `ld`)

```asm
; hello.asm — build: nasm -f elf64 hello.asm -o hello.o && ld hello.o -o hello
section .data
    msg db "hello, world!", 10
    msg_len equ $ - msg

section .text
    global _start

_start:
    mov rax, 1           ; sys_write
    mov rdi, 1           ; stdout
    lea rsi, [rel msg]   ; buffer (RIP-relative, PIC-safe)
    mov rdx, msg_len     ; count
    syscall

    mov rax, 60          ; sys_exit
    xor edi, edi         ; status 0
    syscall
```

### Libc printf version (NASM, `gcc`)

```asm
; main.asm — build: nasm -f elf64 main.asm -o main.o && gcc main.o -o main -no-pie
extern printf

section .data
    fmt db "value=%d, hex=%#x", 10, 0

section .text
    global main

main:
    push rbp             ; entry rsp%16==8; after push, rsp%16==0: aligned for call
    mov  rbp, rsp

    mov  rsi, 42         ; 2nd arg (%d)
    mov  rdx, 42         ; 3rd arg (%#x)
    lea  rdi, [rel fmt]  ; 1st arg (format string)
    xor  eax, eax        ; variadic: 0 SSE registers used
    call printf

    xor  eax, eax        ; return 0 from main
    pop  rbp
    ret
```

### strlen function (SysV: `rax` = length of string in `rdi`)

```asm
; size_t strlen(const char *s)  — rdi = s, returns rax = length
global my_strlen
my_strlen:
    xor eax, eax         ; i = 0 (also rax return value)
.loop:
    cmp byte [rdi+rax], 0
    je  .done            ; NUL terminator reached
    inc rax              ; i++
    jmp .loop
.done:
    ret                  ; rax already holds the length
```

### atoi-style digit loop (parse a decimal string to an integer)

```asm
; int atoi_simple(const char *s) — rdi = NUL-terminated decimal string
; handles an optional leading '-', stops at the first non-digit
global atoi_simple
atoi_simple:
    xor eax, eax         ; result = 0
    xor ecx, ecx         ; negative flag = 0
    cmp byte [rdi], '-'
    jne .digits
    mov ecx, 1           ; negative = 1
    inc rdi              ; skip '-'
.digits:
    movzx edx, byte [rdi]
    test dl, dl
    jz  .apply_sign      ; NUL: done
    cmp dl, '0'
    jb  .apply_sign      ; below '0': done (unsigned compare)
    cmp dl, '9'
    ja  .apply_sign      ; above '9': done
    sub edx, '0'         ; digit value
    imul eax, eax, 10    ; result *= 10
    add eax, edx         ; result += digit
    inc rdi
    jmp .digits
.apply_sign:
    test ecx, ecx
    jz  .done
    neg eax              ; two's complement negation
.done:
    ret
```

### Echo stdin to stdout (raw read/write loop)

```asm
; echo.asm — read chunks from stdin and write them back until EOF
section .bss
    buf resb 128

section .text
    global _start

_start:
.read_loop:
    mov rax, 0           ; sys_read
    xor edi, edi         ; fd = stdin
    lea rsi, [rel buf]
    mov edx, 128         ; count
    syscall              ; rax = bytes read (0 = EOF, negative = errno)
    test rax, rax
    jle .exit            ; EOF or error: finish
    mov rdx, rax         ; count = bytes just read
    mov rax, 1           ; sys_write
    mov rdi, 1           ; stdout
    lea rsi, [rel buf]
    syscall
    jmp .read_loop
.exit:
    mov rax, 60          ; sys_exit
    xor edi, edi
    syscall
```

## 22) Debugging with GDB

```bash
gdb -q ./prog
gdb -q ./prog -ex "break _start" -ex run
objdump -d -M intel ./prog | head -50
```

| Task | GDB command |
|---|---|
| Start / set breakpoint / run | `start`, `break main`, `break *0x401000`, `run`, `continue` (c) |
| Step one instruction (into calls) | `stepi` (si) |
| Step one instruction (over calls) | `nexti` (ni) |
| Step one source line | `step` / `next` |
| Disassemble current function | `disassemble` / `disassemble main` |
| Show ASM layout | `layout asm` or `layout split` |
| Registers | `info registers`, `info r registers` (subset), `print $rax`, `set $rax = 5` |
| Examine memory as instructions | `x/i $rip`, `x/10i $rip`, `x/20i main` |
| Examine memory as data | `x/gx $rsp` (qword hex), `x/16xb $rsp` (bytes), `x/s $rdi` (string), `x/wx &var`, `x/4gx $rbp-8` |
| Memory formats | `x/x` hex, `x/d` decimal, `x/u` unsigned, `x/c` char, `x/s` string, `x/i` instruction, `x/f` float; suffixes `b/h/w/g` = 1/2/4/8-byte units; count prefix `x/10i` |
| Backtrace | `bt`, `bt full`, `frame N`, `up` / `down` |
| Watchpoints | `watch var`, `rwatch var`, `awatch var`, `info breakpoints` |
| Condition + ignore count | `break *0x401000 if $rcx==5`, `ignore 1 10`, `commands` ... `end` |
| List source lines | `list`, `info listing` |
| Set raw memory | `set {int}0x601000 = 0x42`, `set {char*}($rsi) = 0` |
| Quit / restart | `quit`, `run` again restarts the program |

```bash
# typical asm debugging session
gdb -q ./prog
layout asm               # split view: asm + registers
break _start
run
si                       # single-step instructions into the program
info registers          # inspect the GP registers
x/5i $rip               # disassemble around the current PC
x/16gx $rsp             # dump the stack as qwords
continue
```

## 23) Binary Analysis: checksec Concepts and Binutils

```bash
checksec --file=./prog
readelf -h -l -s ./prog     # header, program headers, symbols
objdump -d -M intel ./prog  # disassembly in Intel syntax
nm ./prog                   # symbol names (if not stripped)
strings -a ./prog | head    # printable strings (paths, messages)
ldd ./prog                  # shared libraries the binary loads
size ./prog                 # .text/.data/.bss sizes
file ./prog                 # PIE? stripped? interpreter?
```

Mitigation concepts reported by `checksec` (and visible with `readelf -l`/`-h`):

| Mitigation | What it means | Effect on analysis |
|---|---|---|
| PIE (Position-Independent Executable) | `Type: DYN`, loaded at a randomized base address each run | Code/data addresses change per run; readelf/objdump offsets are relative (`$rip+off`) instead of absolute. Gadgets must be located relative to a known base (needs a leak in exploitation scenarios) |
| NX (non-executable stack) | `PT_GNU_STACK` without execute permission; stack/heap cannot hold machine code | Injected bytes on the stack cannot run directly; code-reuse techniques (ROP, see Section 24) are the lab topic |
| Stack canary | a sentinel value from TLS (`%fs:0x28`) checked before `ret` | Overwriting the saved return address also overwrites the canary; the check fails and the program aborts. Defeats naive stack smashing unless the canary is leaked/known |
| RELRO (Relocation Read-Only) | partial: `.got` still writable; full: `.got.plt` resolved then remapped read-only (`PT_GNU_RELRO` + `BIND_NOW`) | Limits GOT-overwrite attacks; visible via `readelf -l` GNU_RELRO segment and `-z now` flag in `readelf -d` |
| FORTIFY_SOURCE | libc checked variants (`__printf_chk`, `__memcpy_chk`, etc. in `.plt`/symbols) abort on detected overflows at runtime | `gcc -O2 -D_FORTIFY_SOURCE=3` adds checked calls; `nm`/`objdump` show `_chk` symbols |

Reading symbols: `nm` prints address, type letter, name (`T` global text, `U` undefined/import — resolved via `.got`/PLT at load). A stripped binary has no `.symtab`, only dynamic symbols (`nm -D`).

## 24) Security Concepts (Educational / Authorized Lab Context)

For authorized CTN/lab training only: reversing and hardening your own binaries, or CTF-style exercises in a sandbox. The concepts below explain *why* modern binaries have the mitigations in Section 23.

- **Buffer overflow anatomy**: a function copies unbounded input into a stack buffer with `strcpy`/`gets`/`read`. Bytes past the buffer overwrite saved `rbp`, then the saved return address. On `ret`, control jumps to the attacker-chosen address. The stack layout an analyst sees in GDB (local buffer, saved rbp, saved rip) is exactly this picture.
- **ROP (return-oriented programming) idea**: with NX enabled the stack cannot execute, so instead of jumping to injected shellcode, a crafted stack reuses short instruction sequences already in the binary/libc ("gadgets", typically ending in `ret`) chained together by fake return addresses. Each `ret` pops the next gadget address. Defenses that matter here: PIE (unknown base), full RELRO (GOT frozen), and canaries.
- **Shellcode constraints**: hand-written position-independent payload bytes must avoid NUL bytes (string functions stop at them), avoid bad characters filtered by the program, and typically end with a syscall/exec sequence. In `_start`-style raw binaries this is visible directly; in libc binaries it interacts with the mitigations above.
- **Input validation mindset (the defensive side)**: bounds-checked copies (`strncpy`/`snprintf` with correct sizes, `read` with a count limit), `-fstack-protector-strong`, `-D_FORTIFY_SOURCE`, PIE + full RELRO, and dropping privileges / sandboxing (`seccomp`) are the standard hardening set. The same `readelf`/`objdump` skills that find a weakness also verify the fix is present.

```bash
# lab hygiene: confirm mitigations before/after hardening your own build
gcc -fstack-protector-strong -pie -Wl,-z,relro,-z,now -D_FORTIFY_SOURCE=3 -O2 prog.c -o prog
checksec --file=./prog
```

## 25) Common Pitfalls

| Pitfall | Why it bites | Fix |
|---|---|---|
| Memory-to-memory `mov` (`mov [rdi],[rsi]`) | not encodable on x86 | go through a register, or use `movs`/`rep movsb` |
| Missing size prefix before an immediate store (`mov [rdi], 1`) | assembler cannot infer the size | write `mov byte/word/dword/qword [rdi], 1` |
| Sign-extension bugs: loading a byte with `mov` then treating it as signed | `mov al, [..]` leaves upper bits; negative bytes look huge positive | use `movzx` (zero-extend, unsigned) or `movsx` (sign-extend, signed) from the smaller source |
| Writing a 32-bit register and expecting the old upper bits | **any** 32-bit write (`eax`, `mov eax,...`, `add eax,...`) zero-extends to 64 bits | use the 16/8-bit names when you must preserve upper bits, or embrace zero-extension deliberately |
| Forgetting `xor edx, edx` before `div` (or `cqo` before `idiv`) | garbage high half becomes part of the dividend: wrong quotient or SIGFPE crash | zero `rdx` (unsigned) or `cqo` (signed) immediately before every `div`/`idiv` |
| Stack misalignment before `call` | `rsp % 16 != 0` at the call: SSE `movaps` in libc `printf` segfaults | keep `rsp` 16-byte aligned before every `call`; round local allocations to multiples of 16 (Section 17) |
| Signed vs unsigned compare mix-up (`jg` vs `ja`) | negative numbers sort below positive signed, but above everything unsigned | pick the jump family by operand meaning: counts/sizes → unsigned, possibly-negative → signed |
| `syscall` clobbers `rcx` and `r11` | kernel entry stores return RIP in `rcx`, flags in `r11` — loop counters in `rcx` silently corrupt | never keep live values in `rcx`/`r11` across a `syscall`; save them first |
| Arguments in the wrong registers (rcx is 4th on SysV, 1st on Windows) | swapped args produce garbage results that look like uninitialized memory | check the ABI for the target OS (Sections 17–18) |
| `mov rax, var` vs `mov rax, [var]` | the label is the address; brackets dereference it | `lea rax, [rel var]` (or `mov rax, offset var`) for the address, `[var]` for the contents |
| Forgetting `global _start` / `extern` mismatches | symbol never reaches the linker, or stays undefined | export entry points with `global`, declare imports with `extern` |
| Initialized data in `.bss` | `.bss` emits no file bytes; initial values are dropped or rejected by some assemblers | put initialized values in `.data`, reservations only in `.bss` |
| Leaving DF set (`std` without `cld`) | string ops walk backward; next function misbehaves (ABI requires DF=0 at entry/exit) | `cld` before string loops and at function entry assumptions |
| Assuming `loop` preserves argument registers | `loop` decrements `rcx`, the SysV 4th argument | use a callee-saved register (`rbx`, `r12`) or save `rcx` around loops |
| `ret` after unbalanced push/pop | stack imbalance sends `rip` to garbage | count pushes: every `push` needs a matching `pop` (or `mov rsp, rbp` teardown) before `ret` |

## 26) Command Appendix

```bash
# assemble / link
nasm -f elf64 file.asm -o file.o        # NASM object
yasm -f elf64 file.asm -o file.o        # YASM object
as --64 file.s -o file.o                # GAS object
ld file.o -o file                       # static link, _start entry (no libc)
gcc file.o -o file                      # link with libc (main entry)
gcc file.o -o file -no-pie              # fixed load address (labs)
clang file.o -o file                    # clang driver equivalent
gcc -static file.o -o file              # fully static binary
strip file                              # remove symbol table
strip -s file -o file.stripped          # stripped copy

# inspect
objdump -d -M intel file                # disassembly (Intel syntax)
objdump -d file                         # disassembly (AT&T syntax)
objdump -t file                         # symbol table
readelf -h file                         # ELF header / entry point / type
readelf -l file                         # program headers (segments)
readelf -S file                         # section headers
readelf -s file                         # symbols
readelf -r file                         # relocations
readelf -d file                         # dynamic linking info
nm file                                 # symbol names + types
nm -D file                              # dynamic symbols only
strings -a file                         # printable strings
size file                               # text/data/bss sizes
file file                               # type, PIE, stripped?
ldd file                                # shared library dependencies
checksec --file=file                    # PIE/NX/canary/RELRO/FORTIFY summary

# debug
gdb -q ./file                           # interactive debugger
gdb -q ./file -ex "break _start" -ex run
objdump -d -M intel ./file | less       # static disassembly browsing

# syscall reference
ausyscall x86_64 --dump                 # full syscall number table
cat /usr/include/x86_64-linux-gnu/asm/unistd_64.h
man 2 write                             # syscall manual page
```

## 27) Official Resources

- Intel Software Developer Manuals (SDM), Volumes 1–4 — instruction reference, `rflags`, long mode: https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html
- System V ABI, AMD64 Architecture Processor Supplement — calling convention, red zone, alignment: https://refspecs.linuxfoundation.org/PSP/ABI360/historic/x86-64-psABI-0.99.pdf (and the maintained Linux Foundation ABI spec)
- NASM Documentation — directives, macros, `equ`/`times`, syntax: https://www.nasm.us/doc/
- GNU GAS and binutils manuals — AT&T syntax, `.intel_syntax`, directives: https://sourceware.org/binutils/docs/as/
- Linux man-pages, `syscalls(2)` and section 2 syscall pages — numbers, arguments, error returns: https://man7.org/linux/man-pages/man2/syscalls.2.html
- OSDev Wiki — `_start` vs libc startup, ELF layout, syscall examples: https://wiki.osdev.org/
- Microsoft x64 calling convention — Windows argument registers, shadow space: https://learn.microsoft.com/en-us/cpp/build/x64-calling-convention


