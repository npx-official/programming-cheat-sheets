# Assembly x86-64 — Cheat Sheet

> وضع long mode على Linux x86-64، وNASM/YASM (صياغة Intel) وGAS (صياغة AT&T)، واتفاقية SysV AMD64 ABI. مرجع لبرمجة الأنظمة والهندسة العكسية وقراءة مخرجات المترجم والعمل المعملي المصرّح.

## 1) نظرة عامة: وضع Long Mode وصياغتا Intel مقابل AT&T

يشغّل x86-64 (‏AMD64/Intel 64) المعالج في **وضع long mode**: سجلات عامة 64-بت، ونموذج ذاكرة مسطّح (تُتجاهل قواعد المقاطع غالباً باستثناء FS/GS)، وعنونة نسبية إلى RIP، واتفاقية محاذاة مكدس 16 بايت على Linux ‏(System V). يعمل كود 32-بت القديم في وضع التوافق؛ وتغطي هذه الورقة الكود الأصلي 64-بت ما لم يُذكر خلاف ذلك.

- **صياغة Intel** ‏(NASM وYASM و`objdump -M intel`): الهدف أولاً، بدون بادئة للسجل، والذاكرة بين قوسين مربعين.
- **صياغة AT&T** ‏(GNU GAS و`objdump` الافتراضي): المصدر أولاً، و`$` قبل القيم الفورية، و`%` قبل السجلات، ولاحقة حجم على اسم التعليمات ‏(`movq`، ‏`addl`).
- يترجم المجمّع النص إلى كود الآلة فقط؛ أما اتفاقية الاستدعاء (أي سجل يحمل أي وسيط) فهي اتفاق مستقل يحدده ABI لا الصياغة.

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

| الجانب | Intel (NASM) | AT&T (GAS) |
|---|---|---|
| ترتيب المعاملات | الهدف، المصدر | المصدر، الهدف |
| القيمة الفورية | `mov rax, 42` | `movq $42, %rax` |
| السجل | `rax` | `%rax` |
| الذاكرة | `[rbx+8]` | `8(%rbx)` |
| المفهرس | `[rbx+rcx*4]` | `(%rbx,%rcx,4)` |
| لاحقة الحجم | يُستنتج حجم المعامل / ‏`byte` و`word` و`dword` و`qword` | مطلوبة: ‏`movb movw movl movq` |
| إلغاء الإحالة | القوسان `[ ]` | القوسان `( )` وبادئة `*` للقفزات/الاستدعاءات غير المباشرة |

## 2) سلسلة الأدوات: المجمّعات والروابط وأدوات Binutils

| الأداة | الدور | الاستخدام الشائع |
|---|---|---|
| `nasm` | مجمّع Netwide ‏(صياغة Intel) | `nasm -f elf64 file.asm -o file.o` |
| `yasm` | مجمّع متوافق مع NASM | بنفس أعلام NASM |
| `as` (GAS) | مجمّع GNU ‏(AT&T أو `.intel_syntax`) | compile a `.s` file |
| `ld` | رابط ثابت بدون بدء تشغيل libc | link raw `_start` programs |
| `gcc` / `clang` | مترجم + مشغّل رابط يربط libc | ربط برامج ‏`main` التي تستدعي libc |
| `objdump` | تفكيك / تفريغ الأقسام | `objdump -d -M intel prog` |
| `readelf` | فحص ترويسة ELF والبرامج والأقسام والرموز | `readelf -h -l -s prog` |
| `nm` | جدول رموز كائن/ملف ثنائي | `nm prog.o` |
| `strings` | سلاسل قابلة للطباعة داخل ملف ثنائي | `strings -a prog \| head` |
| `size` | أحجام الأقسام (نص/بيانات/‏bss) | `size prog` |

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

ملاحظات:

- ‏`-f elf64` يختار صيغة كائن ELF ‏64-بت في NASM/YASM. أهداف أخرى: ‏`elf32` و`macho64` و`win64`.
- يترك `ld` ‏`_start` نقطةَ دخول ولا يضيف وقت تشغيل C؛ أما `gcc`/`clang` فيربطان كود بدء CRT الذي يستدعي `main` ثم `exit`.
- ‏`-no-pie` يعطّل تخطيط التنفيذي المستقل عن الموضع (مفيد في المعامل لثبات العناوين)؛ احذفه في بناءات PIE العادية.
- ‏`objdump -d` يفكك الأقسام التنفيذية فقط؛ أضف `-M intel` لصياغة Intel ‏(الافتراضية AT&T).
- ‏`readelf -h` ترويسة ELF، ‏`-l` ترويسات البرامج، ‏`-S` ترويسات الأقسام، ‏`-s` الرموز، ‏`-r` الإحالات الموضعية.
- يعرض `nm` الرموز ‏`T` ‏(نص/عام) و`t` ‏(محلي) و`U` ‏(غير معرّف/مستورد) و`D/B/R` للبيانات؛ ويعمل على الملفات غير المجردة وملفات `.o`.

## 3) السجلات: الجدول الكامل

لكل سجل عام 64-بت عروض أضيق. كتابة اسم 32-بت ‏(`eax`) تمتدّ بصفر إلى السجل الكامل 64-بت؛ أما كتابة اسم 16-بت أو 8-بت فتترك البتات العليا دون تغيير.

| 64-بت | 32-بت | 16-بت | 8-بت السفلي | الدور الشائع (Linux SysV) |
|---|---|---|---|---|
| `rax` | `eax` | `ax` | `al` | قيمة الإرجاع ورقم نداء النظام والمجمّع |
| `rbx` | `ebx` | `bx` | `bl` | عام الغرض محفوظ عند المستدعى |
| `rcx` | `ecx` | `cx` | `cl` | وسيط صحيح رابع وعدّاد إزاحة وعدّاد حلقة |
| `rdx` | `edx` | `dx` | `dl` | وسيط صحيح ثالث والنصف الأعلى من `rdx:rax` في الضرب/القسمة |
| `rsi` | `esi` | `si` | `sil` | وسيط صحيح ثانٍ ومصدر السلاسل |
| `rdi` | `edi` | `di` | `dil` | وسيط صحيح أول وهدف السلاسل |
| `rbp` | `ebp` | `bp` | `bpl` | مؤشر القاعدة/الإطار، محفوظ عند المستدعى |
| `rsp` | `esp` | `sp` | `spl` | مؤشر المكدس وقمة المكدس |
| `r8` | `r8d` | `r8w` | `r8b` | وسيط صحيح خامس |
| `r9` | `r9d` | `r9w` | `r9b` | وسيط صحيح سادس |
| `r10` | `r10d` | `r10w` | `r10b` | محفوظ عند المستدعي، وسيط نداء النظام الرابع |
| `r11` | `r11d` | `r11w` | `r11b` | محفوظ عند المستدعي، يحمل RFLAGS بعد `syscall` |
| `r12` | `r12d` | `r12w` | `r12b` | callee-saved |
| `r13` | `r13d` | `r13w` | `r13b` | callee-saved |
| `r14` | `r14d` | `r14w` | `r14b` | callee-saved |
| `r15` | `r15d` | `r15w` | `r15b` | callee-saved |

سجلات خاصة وملاحظات:

- ‏`rip` مؤشر التعليمات: التعليمات التالية للتنفيذ؛ لا يُكتب مباشرة إلا عبر القفزات/الاستدعاءات/الإرجاعات. والعنونة النسبية إلى RIP تستخدمه ضمنياً.
- ‏`rflags` سجل الأعلام (انظر القسم 4). يدفعان `pushf`/`popf` قيمته ويسحبانها.
- تحمل سجلات SSE ‏`xmm0`–`xmm15` بيانات النقطة العائمة والمتجهات. تذهب أول ثمانية وسائط FP في `xmm0`–`xmm7` ‏(SysV)؛ وقيمة الإرجاع FP في `xmm0`. كاملة 128-بت أو أوسع مع AVX ‏(`ymm`/`zmm`) — بنفس الترقيم.
- توجد سجلات البايت الأعلى `ah bh ch dh` في عروض 16/8-بت القديمة فقط ولا يمكن ترميزها مع `r8`–`r15` ‏(يلزم بادئة REX لـ`r8b`–`r15b`، وبادئة REX تجعل سجلات البايت الأعلى غير متاحة). وتتطلب سجلات البايت السفلي `sil dil bpl spl` بادئة REX وتحل محل وصول `ah` في كود 64-بت.
- سجلات المقاطع `cs ss ds es fs gs`: في وضع long mode ‏64-بت يضبط النموذج المسطح معظم القواعد على 0 وتُتجاهل الحدود، **باستثناء** `fs` و`gs` اللذين يحملان قواعد TLS ‏(التخزين المحلي للخيط، وكاناري المكدس عند `fs:0x28` في ثنائيات libc). والكود العادي نادراً ما يلمس المقاطع مباشرة.

```asm
mov eax, 1          ; rax becomes 0x0000000000000001 (upper 32 bits cleared)
mov ax, 2           ; only low 16 bits change; bits 63:16 of rax unchanged
mov al, 3           ; only low 8 bits change
xor eax, eax        ; rax = 0, fastest way to zero a register
```

## 4) أنماط العنونة

العنوان الفعّال = **الإزاحة + القاعدة + الفهرس × المقياس**، حيث المقياس 1 أو 2 أو 4 أو 8. وتغطي هذه الصيغة الواحدة المتغيرات المحلية وعناصر المصفوفات وحقول البنى والحساب المحسوب.

| الصيغة | المعنى | مثال |
|---|---|---|
| immediate | ثابت مضمّن في التعليمات | `mov rax, 42` |
| register | قيمة في سجل | `mov rax, rbx` |
| ذاكرة مباشرة | العنوان تسمية/مطلق | `mov rax, [var]` ‏(PIC: فضّل النسبي إلى RIP) |
| `[base]` | تحميل/تخزين عند العنوان في القاعدة | `mov rax, [rsi]` |
| `[base+disp]` | القاعدة زائد إزاحة موقّعة | `mov rax, [rbp-8]` متغير محلي |
| `[base+index*scale]` | عنصر مصفوفة | `mov rax, [rbx+rcx*4]` int array |
| `[base+index*scale+disp]` | الصيغة الكاملة، حقل مصفوفة بنية | `mov rax, [rbx+rcx*8+16]` |
| `[rip+disp32]` | نسبي إلى RIP ‏(يكتب المجمّع `rel`) | `lea rdi, [rel msg]` مستقل عن الموضع |
| absolute 64-بت | عنوان كامل كقيمة فورية، ‏`movabs` في GAS | `mov rax, 0x1122334455667788` |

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

استخدامات LEA ‏(تحميل العنوان الفعّال) وأساليبها:

- حمّل عنوان تسمية أو حقل دون إلغاء إحالة: ‏`lea rdi, [rel fmt]`.
- حساب سريع بدون تعليمة ضرب: ‏`lea rax, [rcx+rcx]` تساوي `x*2`، و`[rcx*4+rcx]` تساوي `x*5`، و`[rcx*8+8]` تساوي `x*8+8`.
- لا يضبط LEA الأعلام (**بخلاف** `add`/`inc`)، وهو مفيد داخل التسلسلات الحساسة للأعلام.

## 5) الأعلام والقفزات الشرطية

أهم بتات ‏`rflags` في معظم الكود:

| البت | العلم | المعنى عند الضبط (1) |
|---|---|---|
| 0 | `CF` | حمل خارج الجمع غير الموقّع أو استعارة من الطرح غير الموقّع؛ وأيضاً آخر بت مُزاح/مُدوَّر |
| 2 | `PF` | التكافؤ: البايت السفلي من النتيجة له تكافؤ زوجي |
| 4 | `AF` | حمل مساعد: حمل من/إلى البت 4 ‏(تستخدمه تعليمات BCD) |
| 6 | `ZF` | النتيجة صفر |
| 7 | `SF` | الإشارة: البت الأعلى من النتيجة 1 ‏(سالب عند التفسير الموقّع) |
| 8 | `TF` | فخ/خطوة مفردة (المصحح) |
| 9 | `IF` | المقاطعات مفعّلة |
| 10 | `DF` | علم الاتجاه لعمليات السلاسل: 0 = أمامي ‏(`cld`)، 1 = خلفي ‏(`std`) |
| 11 | `OF` | فيض موقّع: النتيجة خارج مدى التكملة الثنائية |
| 21 | `ID` | دعم CPUID ‏(بت اختبار قابل للضبط) |

```asm
cmp rax, rbx        ; compute rax - rbx, set flags, discard result
test rax, rax       ; compute rax AND rax, set flags (ZF=1 if rax is 0)
add rax, 1          ; sets CF ZF SF OF PF AF
xor eax, eax        ; ZF=1 SF=0 CF=0 OF=0 — the idiom to zero rax
```

يهمّ التفسير الموقّع مقابل غير الموقّع بعد ‏`cmp a, b`:

| الشرط | القفزة غير الموقّعة | القفزة الموقّعة | اختبار العلم |
|---|---|---|---|
| يساوي | `je`/`jz` | `je` | `ZF=1` |
| لا يساوي | `jne`/`jnz` | `jne` | `ZF=0` |
| أكبر (غير موقّع) / أكبر (موقّع) | `ja` | `jg` | غير موقّع: ‏`CF=0` و`ZF=0`؛ موقّع: ‏`SF=OF` و`ZF=0` |
| أكبر أو يساوي | `jae`/`jnb`/`jnc` | `jge` | غير موقّع: ‏`CF=0`؛ موقّع: ‏`SF=OF` |
| أصغر (غير موقّع) / أصغر (موقّع) | `jb`/`jc`/`jnae` | `jl` | غير موقّع: ‏`CF=1`؛ موقّع: ‏`SF!=OF` |
| أصغر أو يساوي | `jbe`/`jna` | `jle` | غير موقّع: ‏`CF=1` أو `ZF=1`؛ موقّع: ‏`ZF=1` أو `SF!=OF` |

قاعدة عملية: المؤشرات والأحجام والعدّادات **غير موقّعة** ‏(عائلة `ja/jb`)؛ والقيم التي قد تكون سالبة **موقّعة** ‏(عائلة `jg/jl`). واستخدام العائلة الخاطئة خطأ كلاسيكي (انظر القسم 25).

## 6) نقل البيانات: MOV وXCHG وLEA وPUSH وPOP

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

القواعد والتفاصيل:

- ‏`mov` من ذاكرة إلى ذاكرة غير قانوني: ‏`mov [rdi], [rsi]` لا يُرمَّز. مرّر عبر سجل: ‏`mov rax,[rsi]` ثم ‏`mov [rdi],rax`.
- عندما يكون أحد المعاملين فورياً والآخر ذاكرة يكون الحجم غامضاً، فاكتب البادئة: ‏`byte` و`word` و`dword` و`qword` ‏(NASM)، مثلاً ‏`mov dword [rbp-4], 0`.
- ‏`mov` إلى سجل 32-بت يمتد بصفر؛ وإلى سجل 16/8-بت يحفظ البتات العليا. و`movsx`/`movzx` يمدّدان المصادر الأصغر بإشارة/صفر (القسم 25).
- ‏`push`/`pop` يحرّكان `rsp` دائماً بمقدار 8 في وضع 64-بت وهما الطريقة الوحيدة بتعليمة مفردة لحفظ السجلات/استعادتها حول الاستدعاءات.
- ‏`xchg` مع الذاكرة مقفل ضمنياً (تبادل ذرّي)، ونادراً ما يُستخدم للتبديل العادي.

## 7) الحساب: ADD وSUB وADC وSBB وINC وDEC وNEG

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

- ‏`inc`/`dec` يحدّثان `OF SF ZF AF PF` لكنهما يتركان `CF` عمداً — وهو مهم عندما يجب بقاء الحمل عبر عدّاد حلقة.
- تسلسل `adc`/`sbb` الحساب متعدد الدقة: صفّر CF أولاً ‏(`xor` يصفّر CF ‏أو استخدم `clc`)، ثم `adc` لكل كلمة.
- ‏`neg 0` يضبط ‏`CF=0`، و`neg` أي قيمة غير صفرية يضبط ‏`CF=1`.

## 8) العمليات المنطقية والبتّية: AND وOR وXOR وNOT وTEST

```asm
and  rax, rbx            ; rax &= rbx
or   rax, 0xff           ; set low 8 bits
xor  rax, rbx            ; rax ^= rbx
not  rax                 ; bitwise NOT (no flags affected)
test rax, rax            ; AND with itself: ZF=1 iff rax==0
test al, 1               ; is the low bit set? (ZF=0 if odd)
xor  eax, eax            ; rax = 0 (also clears CF and OF)
```

أساليب شائعة:

```asm
mov rax, rbx
and rax, 0xf             ; isolate low nibble (mask)
or  rax, 0x80            ; set bit 7
mov rbx, rax
not rax                  ; flip all bits
and rax, rbx             ; ~(a|b) building blocks, etc.
```

`test` هو `and` يتجاهل النتيجة لكنه يبقي الأعلام — الطريقة القياسية للتحقق "هل هذا صفر / هل هذا البت مضبوط" قبل قفزة شرطية.

## 9) الإزاحات والتدويرات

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

- العدّاد فوري ‏(`imm8`) أو سجل `cl` فقط. وفي وضع 64-بت يُقنَّع العدّاد إلى 6 بتات (0–63) للمعاملات 64-بت.
- ‏`shl`/`shr`/`sar` تضبط `CF` على آخر بت مُزاح وتضبط `ZF/SF/PF` من النتيجة؛ و`rol`/`ror` تضبطان `CF` فقط ‏(و`OF` لعدّادات بت واحد).
- ‏`shr` على قيمة موقّعة سالبة يعطي نتيجة موجبة ضخمة — استخدم `sar` للقسمة الموقّعة على قوى الاثنين.
- ‏`rcl`/`rcr` تدوّران عبر `CF` ‏(العرض الكلي = حجم المعامل + 1 بت) وتُستخدمان في تسلسلات إزاحة متعددة الكلمات.

## 10) الضرب والقسمة: MUL وIMUL وDIV وIDIV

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

| التعليمة | المعاملات | النتيجة | الاستخدام |
|---|---|---|---|
| `mul src` | ضمني ‏`rax` | `rdx:rax` = حاصل ضرب غير موقّع | ضرب كامل غير موقّع |
| `imul src` | ضمني ‏`rax` | `rdx:rax` = حاصل ضرب موقّع | ضرب كامل موقّع |
| `imul dst, src` | معاملان | النصف السفلي من الحاصل في dst | الحالة الشائعة، أسرع من الصيغة الكاملة |
| `imul dst, src, imm` | ثلاثة معاملات | dst = src × imm | ضرب بثابت ‏(`x*10`) |
| `div src` | ضمني ‏`rdx:rax` | `rax` الخارج، والباقي في `rdx` | قسمة غير موقّعة |
| `idiv src` | ضمني ‏`rdx:rax` | `rax` الخارج، والباقي في `rdx` | قسمة موقّعة (يلزمها `cqo` أولاً) |

التمديد بالإشارة قبل القسمة:

- ‏`cdq` يمدّ `eax` بإشارة إلى `edx` ‏(32-بت)، و`cqo` يمدّ `rax` بإشارة إلى `rdx` ‏(64-بت). وبدونه يصبح المقسوم السالب عدداً موجباً ضخماً 128-بت فيعطي `idiv` نتائج خاطئة أو يرفع ‏`#DE` ‏(SIGFPE).
- لقسمة `div` غير الموقّعة صفّر `rdx` بدلاً من ذلك: ‏`xor edx, edx` ‏(32-بت) ويصفّر أيضاً `rdx` الأعلى لأن كتابة 32-بت تمتد بصفر.
- القسمة على صفر أو خارج لا يتسع في `rax` ترفع استثناء ‏`#DE`، الذي يبلّغ عنه Linux كـSIGFPE ‏(انهيار).
- تستخدم صيغ 8/16-بت ‏`ax`/`al` والزوج ‏`dx:ax` قياساً؛ وفضّل صيغ 32/64-بت في الكود الحديث.

```asm
; example: print-ish math — (a * 10 + b) / 3, remainder kept
mov  eax, 7              ; a
imul eax, eax, 10        ; a*10 (32-bit form, zero-extends result is NOT guaranteed — see pitfalls)
add  eax, 5              ; + b
xor  edx, edx            ; zero high half for unsigned div
mov  ecx, 3
div  ecx                 ; eax = quotient, edx = remainder
```

ملاحظة: ‏`imul eax, eax, 10` يكتب ‏`eax` فقط؛ والبتات العليا من `rax` تُصفَّر بأي كتابة سجل 32-بت، لذا استخدام `eax` طوال الوقت يبقي `rax` نظيفاً.

## 11) القفزات: JMP وجدول Jcc الكامل

```asm
jmp  label               ; unconditional near jump
je   equal_label         ; ZF=1
jne  not_equal_label     ; ZF=0
cmp  rax, 10
jg   greater_signed      ; signed >
ja   greater_unsigned    ; unsigned >
```

جدول أسماء الشروط الكامل (تضبطها كلها ‏`cmp`/`test`/الحساب السابق):

| Mnemonic(s) | الشرط (بعد ‏`cmp dst, src`، الأعلام من dst−src) | موقّع/غير موقّع |
|---|---|---|
| `jo` | فيض | OF=1 |
| `jno` | لا فيض | OF=0 |
| `js` | إشارة | SF=1 |
| `jns` | لا إشارة | SF=0 |
| `je` / `jz` | يساوي / صفر | ZF=1 |
| `jne` / `jnz` | لا يساوي / غير صفر | ZF=0 |
| `jb` / `jc` / `jnae` | أصغر (غير موقّع) / حمل | غير موقّع dst < src, CF=1 |
| `jae` / `jnb` / `jnc` | أكبر أو يساوي / لا حمل | غير موقّع dst ≥ src, CF=0 |
| `jna` / `jbe` | ليس أكبر / أصغر أو يساوي | غير موقّع dst ≤ src, CF=1 or ZF=1 |
| `ja` / `jnbe` | أكبر (غير موقّع) | غير موقّع dst > src, CF=0 and ZF=0 |
| `jl` / `jnge` | أصغر (موقّع) | موقّع dst < src, SF≠OF |
| `jge` / `jnl` | أكبر أو يساوي (موقّع) | موقّع dst ≥ src, SF=OF |
| `jle` / `jng` | أصغر أو يساوي (موقّع) | موقّع dst ≤ src, ZF=1 or SF≠OF |
| `jg` / `jnle` | أكبر (موقّع) | موقّع dst > src, SF=OF and ZF=0 |
| `jp` / `jpe` | تكافؤ زوجي | PF=1 |
| `jnp` / `jpo` | تكافؤ فردي | PF=0 |
| `jcxz` / `jecxz` / `jrcxz` | cx/ecx/rcx = 0 | (لا flags) |

```asm
; signed max(a, b) skeleton: result in rax
cmp  rdi, rsi
jge  .done               ; if a >= b keep a in rax
mov  rax, rsi            ; else rax = b
.done:
```

القفزات غير المباشرة: ‏`jmp rax` و`jmp [tbl+rax*8]` تقفزان إلى عنوان محسوب/من جدول. وتوجد قفزة بعيدة ‏(`jmp far [mem]`، تحمّل CS جديداً زائد EIP) في x86 لكنها لا تُستخدم تقريباً في كود مستخدم Linux ‏64-بت؛ والقفزات القريبة هي الغالبة.

## 12) تعليمات الحلقات: LOOP وLOOPE وLOOPNE وJRCXZ

هذه تنقص `rcx` وتقفز إذا كان العدّاد غير صفري. ولا تقرأ ولا تضبط الأعلام ‏(باستثناء صيغتَي `E`/`NE` اللتين تختبران ZF بعد الإنقاص).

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

| التعليمة | تنقص `rcx`؟ | شرط القفز |
|---|---|---|
| `loop label` | نعم | `rcx != 0` |
| `loope` / `loopz label` | نعم | `rcx != 0` and `ZF=1` (equal/zero) |
| `loopne` / `loopnz label` | نعم | `rcx != 0` and `ZF=0` (لا يساوي) |
| `jrcxz label` | لا | `rcx == 0` (64-بت form; `jecxz` 32-بت, `jcxz` 16-بت) |

نادراً ما يصدر المترجمون الحديثون ‏`loop` ‏(بطيئة على بعض البنى الدقيقة و`rcx` سجل وسيط قيّم)؛ اكتب ‏`dec`/`cmp` صريحة + قفزة بدلاً من ذلك. وتعليمات السلاسل في القسم 14 هي البدائيات المفيدة المعتمدة على العدّاد.

## 13) انضباط المكدس وCALL وRET وENTER/LEAVE

ينمو المكدس **نحو الأسفل**. ‏`push` يطرح 8 من `rsp` ويخزّن؛ و`pop` يحمّل ويضيف 8. و`call` يدفع عنوان الإرجاع (عنوان التعليمات التالية) ويقفز؛ و`ret` يسحبه إلى `rip`.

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

صيغ الاستدعاء/الإرجاع وملاحظاتها:

- ‏`call rel32` ‏(استدعاء قريب) هو ما يصدره المجمّع لتسمية مباشرة: دفع RIP + قفز نسبي. و`call rax` / ‏`call [mem]` استدعاءات غير مباشرة عبر سجل أو مؤشر دالة.
- ‏`call far [mem]` يحمّل مقطع كود جديد + مؤشر تعليمات من الذاكرة (مؤشر واصف 48/80-بت). وفي وضع long mode ‏64-بت تُقيَّد الاستدعاءات البعيدة بشدة ولا تُستخدم فعلياً في كود مستخدم Linux.
- ‏`ret imm16` ‏(مثلاً `ret 16`) يسحب عنوان الإرجاع **ويضيف** ‏`imm16` إلى `rsp` متجاهلاً وسائط المكدس. وتنظّف SysV ABI الوسائط عند المستدعي، لذا ‏`ret` العادي هو القاعدة على Linux؛ ويظهر ‏`ret imm` في كود stdcall ‏32-بت ‏(Windows x86).
- ‏`enter 32, 0` ماكرو لـ‏`push rbp; mov rbp, rsp; sub rsp, 32`؛ و`leave` يلغيه. ونادراً ما يصدر المترجمون ‏`enter` ‏(صعب التحسين)؛ اكتب التسلسل الصريح أو ‏`leave` فقط بعد إطارات ‏`mov rsp, rbp`.
- لا تسحب بـ`pop` قيماً أكثر مما دفعت: بعد ‏`ret` يجب أن يكون `rsp` في المكان الذي يتوقعه المستدعي تماماً، وإلا قفز ‏`ret` التالي إلى قمامة.

## 14) عمليات السلاسل: MOVS وCMPS وSCAS وLODS وSTOS

تستخدم تعليمات السلاسل سجلات ضمنية: ‏`rsi` = المصدر، ‏`rdi` = الهدف، ‏`rcx` = العدّاد، ‏`rax` = المجمّع، وتمشي في الاتجاه الذي يحدده `DF`. وتختار لاحقات الحجم `b/w/d/q` عناصر بايت/كلمة/كلمة مزدوجة/رباعية. نفّذ دائماً `cld` ‏(تصفير DF) قبل الاعتماد على الاتجاه الأمامي.

| التعليمة | المعاملات الضمنية | الإجراء |
|---|---|---|
| `movs` | `rsi` → `rdi`, `rcx` count | ينسخ عنصراً واحداً ويقدّم المؤشرين |
| `cmps` | `rsi` vs `rdi`, `rcx` count | يقارن العناصر ويضبط الأعلام كـ`cmp` ويقدّم كليهما |
| `scas` | `rax` (accumulator) vs `rdi`, `rcx` count | يقارن عنصر المجمّع بـ`[rdi]` ويقدّم `rdi` فقط |
| `lods` | `rsi` → `rax` | يحمّل عنصراً في المجمّع ويقدّم `rsi` |
| `stos` | `rax` → `rdi` | يخزّن عنصر المجمّع في `[rdi]` ويقدّم `rdi` |

Repeat prefixes:

| البادئة | السلوك |
|---|---|
| `rep` | يكرّر بينما ‏`rcx != 0` ‏(لـ`movs`/`stos`/`lods`) |
| `repe` / `repz` | يكرّر بينما ‏`rcx != 0` و`ZF=1` ‏(لـ`cmps`/`scas`: يستمر بينما العناصر متساوية) |
| `repne` / `repnz` | يكرّر بينما ‏`rcx != 0` و`ZF=0` ‏(لـ`cmps`/`scas`: يستمر بينما العناصر مختلفة) |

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

علم الاتجاه: ‏`cld` يصفّر DF ‏(أمامي، المؤشرات تزداد)؛ و`std` يضبط DF ‏(خلفي، المؤشرات تنقص — يُستخدم لنسخ مخزن من نهايته). ويشترط ABI أن يكون DF=0 عند دخول الدالة وخروجها، لذا نفّذ دائماً `cld` قبل كود السلاسل الذي تكتبه.

## 15) تعليمات التحكم والتعليمات المتنوعة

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

| التعليمة | الغرض / ملاحظات |
|---|---|
| `nop` | حشو أحادي/متعدد البايت لمحاذاة الحلقات والفروع؛ ينتجه المجمّعون أيضاً لحشوات `.p2align` |
| `hlt` | يوقف المعالج حتى يأتي مقاطع؛ الحلقة 0 فقط. وفي كود المستخدم يُحدث خطأ |
| `cpuid` | يبلّغ عن سلسلة البائع وبتات المزايا (SSE/AVX) وأقصى ورقة. رقم الورقة المدخلة في `eax` ‏(والورقة الفرعية في `ecx`)؛ والنتائج في `eax ebx ecx edx`. ورقة 1: ‏`ecx` البت 28 = AVX، ‏`edx` البت 25 = SSE، إلخ. |
| `rdtsc` | يقرأ عدّاد الطابع الزمني إلى `edx:eax` ‏(EDX أعلى وEAX أدنى)؛ ويجعل TSC الثابت منه تقريباً دورات منذ الإقلاع على المعالجات الحديثة؛ وهو ليس ساعة جدارية موثوقة |
| `ud2` | تعليمة غير معرّفة ترفع SIGILL — يصدرها المترجمون بعد مسارات `unreachable`/`abort` |
| `int3` | بايت نقطة توقف 0xCC؛ يضعه GDB لزرع نقاط التوقف |
| `syscall` | دخول سريع للنواة: يقفز إلى معالج LSTAR MSR ويحفظ RIP في `rcx` وRFLAGS في `r11`. انظر القسم 16 |
| `sysret` | عودة من النواة فقط إلى وضع المستخدم؛ تستعيد RIP من `rcx` وRFLAGS من `r11` |
| `int 0x80` | بوابة نداء نظام Linux ‏32-بت القديمة (جدول ia32)؛ تعمل في وضع التوافق بأرقام مختلفة عن جدول 64-بت |

## 16) نداءات النظام في Linux: INT/SYSCALL وجدول الأرقام

بروتوكول تعليمة `syscall`: الرقم في `rax` والوسائط في `rdi rsi rdx r10 r8 r9` ‏(لاحظ: **r10** لا rcx — إذ يتضرر rcx بـRIP الإرجاع وr11 بـRFLAGS). وقيمة الإرجاع (أو errno سالب) في `rax`. ولا تتغير إلا `rax` و`rcx` و`r11` من جانب النواة في ‏`syscall` نفسها؛ والباقي يتبع قواعد المحفوظ عند المستدعي المعتادة في ABI.

| rax | الاسم | الوسائط (rdi، ‏rsi، ‏rdx، ‏r10، ‏r8، ‏r9) | الإرجاع |
|---|---|---|---|
| 0 | `read` | fd, buf, count | بايتات مقروءة أو −errno |
| 1 | `write` | fd, buf, count | بايتات مكتوبة أو −errno |
| 2 | `open` | pathname, flags, mode | وصف ملف جديد أو −errno |
| 3 | `close` | fd | 0 أو −errno |
| 5 | `fstat` | fd, statbuf | 0 أو −errno |
| 8 | `lseek` | fd, offset, whence | new offset or −errno |
| 9 | `mmap` | addr, length, prot, flags, fd, offset | عنوان أو −errno ‏(في rax، يبدو كمؤشر ضخم عند الخطأ) |
| 10 | `mprotect` | addr, length, prot | 0 أو −errno |
| 11 | `munmap` | addr, length | 0 أو −errno |
| 12 | `brk` | new_end (0 = query) | نهاية البرنامج الحالية |
| 16 | `ioctl` | fd, request, arg | نتيجة أو −errno |
| 17 | `pread64` | fd, buf, count, offset | بايتات مقروءة |
| 18 | `pwrite64` | fd, buf, count, offset | بايتات مكتوبة |
| 21 | `access` | pathname, mode | 0 أو −errno |
| 22 | `pipe` | pipefd[2] | 0 أو −errno |
| 35 | `nanosleep` | req، ‏rem | 0 أو −errno |
| 39 | `getpid` | — | معرّف العملية |
| 41 | `socket` | domain, type, protocol | وصف ملف جديد |
| 42 | `connect` | fd, addr, addrlen | 0 أو −errno |
| 43 | `accept` | fd, addr, addrlen | وصف ملف جديد |
| 49 | `bind` | fd, addr, addrlen | 0 أو −errno |
| 50 | `listen` | fd, backlog | 0 أو −errno |
| 56 | `clone` | flags, stack, ... | معرّف الطفل (في الأب) / 0 (في الطفل) |
| 57 | `fork` | — | معرّف الطفل في الأب، 0 في الطفل، −errno عند الخطأ |
| 58 | `vfork` | — | كـfork، يتشارك فضاء العناوين حتى exec/exit |
| 59 | `execve` | pathname, argv, envp | لا يعود إلا عند الخطأ (−errno) |
| 60 | `exit` | status | لا يعود أبداً (خيط واحد) |
| 61 | `wait4` | pid, status, options, rusage | معرّف الطفل أو −errno |
| 62 | `kill` | pid, sig | 0 أو −errno |
| 72 | `fcntl` | fd, cmd, arg | يتنوع |
| 78 | `getdents64` | fd, dirp, count | بايتات مقروءة |
| 89 | `readlink` | path, buf, bufsiz | بايتات مقروءة |
| 102 | `getuid` | — | معرّف المستخدم |
| 104 | `getgid` | — | معرّف المجموعة |
| 106 | `stat` | pathname, statbuf | 0 أو −errno |
| 107 | `fstat` is 5 — use `newfstatat` (262) for `fstatat` |
| 137 | `statfs` | path, buf | 0 أو −errno |
| 202 | `futex` | uaddr, op, val, timeout, uaddr2, val2 | يتنوع (بدائية خيوط) |
| 217 | `getdents` is 78; `readdir` uses `getdents64` |
| 218 | `set_tid_address` | tidptr | tid |
| 228 | `clock_gettime` | clk_id، ‏timespec | 0 أو −errno |
| 231 | `exit_group` | status | لا يعود أبداً (كل الخيوط) |
| 257 | `openat` | dirfd, pathname, flags, mode | وصف ملف جديد |
| 262 | `newfstatat` (`fstatat`) | dirfd, pathname, statbuf, flags | 0 أو −errno |
| 281 | `epoll_pwait` | epfd, events, maxevents, timeout, sigmask | عدد الجاهز |
| 302 | `prlimit64` | pid، ‏resource، ‏new، ‏old | 0 أو −errno |
| 313 | `finit_module` | fd، ‏param_values، ‏flags | 0 أو −errno |
| 318 | `getrandom` | buf، ‏buflen، ‏flags | بايتات مقروءة |
| 435 | `clone3` | cl_args, size | كـclone، معتمد على بنية |

المجموعة الأساسية الأكثر كتابة يدوياً:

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

الجدول الموثوق الكامل: ‏`ausyscall x86_64 --dump` أو ‏`/usr/include/x86_64-linux-gnu/asm/unistd_64.h` أو صفحات الدليل ‏`syscalls(2)`. وقيم الخطأ errno سالبة في `rax` ‏(المدى −1..−4095 يعني خطأ)؛ وتحولها أغلفة libc إلى −1 زائد `errno`.

## 17) اتفاقية System V ABI (‏Linux/macOS x86-64): تعمّق في اتفاقية الاستدعاء

اتفاقية System V AMD64 ABI هي العقد بين المستدعي والمستدعى على Linux. وكل قاعدة أدناه قابلة للملاحظة في تجميع المترجم.

### سجلات الوسائط

| الوسيط رقم | صحيح/مؤشر | نقطة عائمة (SSE) |
|---|---|---|
| 1 | `rdi` | `xmm0` |
| 2 | `rsi` | `xmm1` |
| 3 | `rdx` | `xmm2` |
| 4 | `rcx` | `xmm3` |
| 5 | `r8` | `xmm4` |
| 6 | `r9` | `xmm5` |
| 7, 8 | المكدس: ‏`[rsp+8]` و`[rsp+16]` عند موقع الاستدعاء (قبل دفع الاستدعاء لعنوان الإرجاع) | `xmm6`, `xmm7` |
| 9+ | مواضع مكدس إضافية ‏`[rsp+24]` و`[rsp+32]`، ... | المكدس (تمرير بدلالة مرجعية لبعض الفئات) |

قيمة الإرجاع: الصحية/المؤشرات في `rax`؛ وثمانية بايت ثانية من فئة الصحيح في `rdx`؛ والنقطة العائمة في `xmm0` ‏(و`xmm1` للأعداد المركبة/الأزواج). ويمكن للبنى حتى 16 بايت أن تعود في زوجي السجلين `rax`/`rdx` بالتصنيف؛ أما البنى الأكبر فتستخدم **مؤشراً خفياً**: يخصص المستدعي مساحة للنتيجة ويمرر مؤشراً إليها كوسيط أول ضمني في `rdi` ‏(فيزيح كل وسيط صريح سجلاً واحداً)، ويكتب المستدعى البنية هناك ويعيد المؤشر نفسه في `rax`.

### الحفاظ على السجلات

| الفئة | السجلات | القاعدة |
|---|---|---|
| محفوظ عند المستدعي (متطاير) | `rax rcx rdx rsi rdi r8 r9 r10 r11` | قد يُدمَّر بأي استدعاء؛ احفظها بنفسك إن احتجتها بعد الاستدعاء |
| محفوظ عند المستدعى (غير متطاير) | `rbx rbp r12 r13 r14 r15` (+ `rsp`) | يجب على المستدعى استعادة القيم الأصلية قبل ‏`ret` إن استخدمها |
| خردة بالاتفاق | ‏`rax` إرجاع، و`rcx`/`r11` يتضرران بـ`syscall` | |

‏`rsp` و`rbp`: يتتبع `rsp` قمة المكدس الحالية في كل الأوقات. ويشير `rbp` ‏(إن بقي مؤشر الإطار) إلى موضع rbp المحفوظ؛ وتعيش المحليات عند إزاحات سالبة من `rbp`. وغالباً يحذف الكود المحسّن مؤشر الإطار، لكن قواعد المحاذاة والحفظ تبقى سارية.

### محاذاة المكدس — قاعدة الـ16 بايت

> **عند اللحظة التي تسبق تنفيذ تعليمة ‏`call` مباشرة يجب أن يكون `rsp` محاذياً 16 بايت.** وبالمقابل عند دخول الدالة (بعد دفع الاستدعاء لعنوان الإرجاع 8 بايت) يكون ‏`rsp % 16 == 8`.

لماذا توجد: تفترضها فيضانات SSE/AVX ‏`movaps`/`movups` المحاذاة وعائلة libc ‏`printf` والكود المتجه. ومخالفتها سبب كلاسيكي لانهيار داخل ‏`printf` ‏(SIGSEGV في ‏`movaps`) — ولا يظهر خطأ المحاذاة إلا عندما تمس دالة مكتبية سجلات SSE محاذاة.

مثال محلول — دخول ‏`main` له ‏`rsp ≡ 8 (mod 16)` لأن ‏`call main` دفع عنوان إرجاع:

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

قاعدة الحشو: بعد تأسيس مؤشر الإطار خصّص المحليات بمضاعفات 16 بايت إجمالاً (المحليات مدوَّرة لأعلى، زائد 8 عند الحاجة ليكون ‏`rsp` محاذياً قبل كل استدعاء). وإن دفعت عدداً فردياً من السجلات أضف ‏`sub rsp, 8` تعويضياً (أو ادفع قيمة وهمية) قبل الاستدعاء.

### المنطقة الحمراء Red Zone

الـ128 بايت **أسفل** ‏`rsp` ‏(`[rsp-128, rsp)`) هي *المنطقة الحمراء*: يمكن للدوال الورقية (التي لا تستدعي) استخدامها للمؤقتات دون ضبط ‏`rsp`، لأن معالجات الإشارات والمقاطعات ملزمة بحفظها. وحين تستدعي دالة ما تنتهي المنطقة الحمراء ‏(المستدعى يملك المكدس أسفل ‏`rsp` الجديد). وتستخدمها المترجمات لمحليات الدوال الورقية؛ ولا تعتمد عليها أبداً عبر ‏`call`.

### الدوال متغيرة الوسائط Variadic

للاستدعاءات متغيرة الوسائط ‏(`printf` وأخواتها): يجب أن يكون عدد سجلات المتجه (SSE) المستخدمة في ‏`al` عند الدخول (0–8)؛ واضبط ‏`xor eax, eax` عند عدم تمرير وسائط نقطة عائمة. وقد يفيض المستدعى منطقة حفظ السجلات ‏(تُحفظ سجلات الوسائط الصحيحة الستة وثمانية سجلات SSE عند إزاحات ثابتة في مقدمة الدوال متغيرة الوسائط مثل ‏`printf` نفسها).

### البِنَى بالقيمة وتفاصيل أخرى في ABI

- تُصنَّف البنى بثمانيات بايت ‏(INTEGER وSSE إلخ) وتُمرَّر في السجلات عندما تكون صغيرة؛ وتُنسخ بنى فئة الذاكرة على المكدس من المستدعي.
- يحمل ‏`rax` أيضاً عدد سجلات المتجه للاستدعاءات متغيرة الوسائط (أعلاه) — وخطأ تجميع شائع نسيان ‏`xor eax, eax` قبل استدعاء ‏`printf`، مما يجعل المستدعى يفيض سجلات SSE قمامة ‏(غالباً حميد لكنه خاطئ).
- استدعاءات الذيل: ‏`jmp` إلى دالة أخرى والوسائط في مكانها يعيد استخدام الإطار الحالي — و‏`ret` المستدعى يعود مباشرة إلى المستدعي الأصلي.

## 18) اتفاقية استدعاء Windows x64 (مقارنة)

يختلف Windows x64 ‏(`Microsoft x64 ABI`، المستخدم في Win64 وUEFI) عن SysV في سجلات الوسائط ووسائط المكدس وتفاصيل المحاذاة.

| الجانب | Linux SysV | Windows x64 |
|---|---|---|
| الوسائط الصحيحة 1–4 | `rdi rsi rdx rcx` | `rcx rdx r8 r9` |
| الوسائط الصحيحة 5+ | المكدس عند ‏`[rsp+8]` نزولاً من ‏`[rsp]` | المكدس، أول وسيط مكدس عند ‏`[rsp+32]` عند موقع الاستدعاء (بعد فضاء الظل 32 بايت) |
| وسائط النقطة العائمة 1–4 | `xmm0`–`xmm3` (تسلسل مستقل) | `xmm0`–`xmm3` بالموضع، مطابقة لمواضع الصحيح |
| فضاء الظل Shadow Space | لا شيء | يحجز المستدعي 32 بايت (4 مواضع) ليفيض المستدعى ‏rcx/rdx/r8/r9 إلى فضاء المنزل |
| المحاذاة عند الاستدعاء | `rsp` 16-byte aligned before `call` | ‏`rsp` محاذي 16 بايت قبل ‏`call` ‏(القاعدة نفسها، الدخول ‏`rsp % 16 == 8`) |
| محفوظ عند المستدعي | `rax rcx rdx rsi rdi r8–r11` | `rax rcx rdx r8 r9 r10 r11` ‏(rsi/rdi محفوظان عند المستدعى في Windows) |
| المنطقة الحمراء | 128 bytes below `rsp` | لا شيء ‏(لا منطقة حمراء؛ سبر المكدس للإطارات الكبيرة) |
| ‏`al` متغيرة الوسائط | نعم، عدد سجلات SSE | لا ‏(مواضع xmm بالموضع) |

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

عند قراءة ثنائيات Windows ‏(أو برامج UEFI) توقّع ‏`rcx` أولاً وابحث عن فضاء الظل 32 بايت الذي يحجزه المستدعي. والاستدعاءات عبر الاتفاقيتين سبب شائع لأخطاء تجميع "تعمل على Linux وتنهار على Windows".

## 19) بنية ملف ELF: الأقسام وترويسات البرامج ونقاط الدخول

للتنفيذي ELF منظران: **الأقسام** ‏(للربط/التصحيح) و**المقاطع/ترويسات البرامج** ‏(للتحميل). ويهتم المحمّل بترويسات البرامج؛ و‏`objdump`/`nm` بالأقسام.

| القسم | المحتوى | الأعلام الشائعة |
|---|---|---|
| `.text` | كود الآلة | قراءة + تنفيذ ‏(`AX`) |
| `.rodata` | ثوابت للقراءة فقط: سلاسل وقيم عائمة وجداول قفز | قراءة ‏(`A`) |
| `.data` | عموميات/ثوابت قابلة للكتابة مهيأة | قراءة + كتابة ‏(`WA`) |
| `.bss` | عموميات قابلة للكتابة غير مهيأة (مصفّرة)؛ لا تشغل مساحة في الملف | قراءة + كتابة ‏(`WA`، ‏`NOBITS`) |
| `.data.rel.ro` | للقراءة فقط بعد الإحالة (مؤشرات بأسلوب vtable) | قراءة ‏(`A`) |
| `.got` / `.got.plt` | جدول الإزاحة العام: عناوين محلولة لدوال/متغيرات خارجية | read + write |
| `.plt` | كعوب جدول ربط الإجراءات تقفز عبر `.got` | read + execute |
| `.symtab` / `.strtab` | جدول الرموز + الأسماء (غائب عند التجريد) | معلومات تصحيح/ربط |
| `.eh_frame` | بيانات وصفية للاستثناءات/التراجع | read |
| `.note*` | معرّف البناء وملاحظات ABI | read |

تصف ترويسات البرامج (مقاطع ‏`PT_LOAD`) ما يرسمه النواة في الذاكرة: مقطع الكود (R-X) ومقطع البيانات (RW-)، زائد ‏`PT_INTERP` ‏(مسار الرابط الديناميكي، مثلاً ‏`/lib64/ld-linux-x86-64.so.2`) و`PT_DYNAMIC` ‏(الإحالات/المكتبات) و`PT_TLS` و`PT_GNU_RELRO` و`PT_GNU_STACK` ‏(علامة مكدس تنفيذي أو NX).

نقاط الدخول:

- ‏**`_start`** — دخول البرنامج الخام (بدون libc). يجهّز النواة المكدس بـ`argc` و`argv[]` و`envp[]` وauxv؛ ويجب على ‏`_start` تحليلها بنفسه والإنهاء بنداء ‏`exit`/`exit_group`. يُربط بـ`ld`.
- ‏**`main`** — دخول C. يشغّل بدء CRT ‏(`__libc_start_main`) المهيئات ويستدعي ‏`main(argc, argv, envp)` ثم يستدعي ‏`exit` بقيمة الإرجاع. يُربط بـ`gcc`/`clang` ومكتبة C.
- لا يحمل الثنائي الثابت ‏`PT_INTERP`؛ أما الديناميكي (PIE أو غير PIE) فيحمّل libc عبر المفسر. ويعرض ‏`readelf -h` ‏`Entry point address` و`Type: EXEC` ‏(غير PIE) مقابل ‏`DYN` ‏(PIE/كائن مشترك).

```bash
readelf -h ./prog          # ELF header: class, entry, type (EXEC/DYN)
readelf -l ./prog          # program headers: LOAD segments, INTERP, GNU_STACK
readelf -S ./prog          # section headers: .text .rodata .data .bss sizes
readelf -s ./prog          # symbol table
size ./prog                # text/data/bss totals
file ./prog                # quick: ELF 64-bit, pie/non-pie, stripped?
```

## 20) توجيهات المجمّع: NASM وGAS

### توجيهات NASM / YASM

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

| التوجيه | المعنى |
|---|---|
| `section .text/.data/.bss/.rodata` | بدّل قسم الإخراج |
| `global name` | اجعل ‏`name` مرئياً للرابط (دخول قابل للربط) |
| `extern name` | عرّف رمزاً مستورداً يُحل عند الربط |
| `db/dw/dd/dq` (also `do`, `dt`, `dy` for legacy x87 sizes) | اصدر بايتات/كلمات/مزدوجات/رباعيات مهيأة |
| `resb/resw/resd/resq` | احجز مساحة غير مهيأة في `.bss` ‏(بدون بايتات ملف) |
| `times N <directive>` | كرّر إصداراً N مرة |
| `equ expr` | ثابت زمن التجميع (لا يصدر بايتات)؛ ‏`$ - label` يقيس الأحجام |
| `$` / `$$` | الموضع الحالي / بداية القسم الحالي |
| `align 16` (or `alignb`) | احشِ إلى حد 16 بايت بـNOP/أصفار |
| `%define`, `%macro`, `%ifdef` | ثوابت وماكرو وشروط المعالج المسبق |

### توجيهات GAS (باختصار)

يستخدم GAS ‏`.section` و`.globl` و`.extern` ضمني و`.equ` و`.align` وتوجيهات بيانات ‏`.byte .word .long .quad` ‏(أسماء بديلة ‏`.value/.short` و`.int` و`.float/.double`). وتنتهي التسميات بـ`:`؛ والتعليقات `#` ‏(أو ‏`//` في بعض الأوضاع)؛ وسلاسل ‏`.asciz` تنتهي بـNUL.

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

## 21) برامج كاملة

### مرحباً بالعالم — نداءات نظام خام بدون libc ‏(NASM، ‏`ld`)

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

### نسخة printf عبر libc ‏(NASM، ‏`gcc`)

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

### دالة strlen ‏(SysV:‏ `rax` = طول السلسلة في `rdi`)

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

### حلقة أرقام بأسلوب atoi (تحويل سلسلة عشرية إلى عدد صحيح)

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

### إعادة صدى stdin إلى stdout (حلقة قراءة/كتابة خام)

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

## 22) التصحيح باستخدام GDB

```bash
gdb -q ./prog
gdb -q ./prog -ex "break _start" -ex run
objdump -d -M intel ./prog | head -50
```

| المهمة | أمر GDB |
|---|---|
| البدء / ضبط نقطة توقف / التشغيل | `start`, `break main`, `break *0x401000`, `run`, `continue` (c) |
| خطوة تعليمة واحدة (إلى الاستدعاءات) | `stepi` (si) |
| خطوة تعليمة واحدة (فوق الاستدعاءات) | `nexti` (ni) |
| خطوة سطر مصدر واحد | `step` / `next` |
| فكك الدالة الحالية | `disassemble` / `disassemble main` |
| اعرض تخطيط ASM | `layout asm` or `layout split` |
| السجلات | `info registers`, `info r registers` (subset), `print $rax`, `set $rax = 5` |
| افحص الذاكرة كتعليمات | `x/i $rip`, `x/10i $rip`, `x/20i main` |
| افحص الذاكرة كبيانات | `x/gx $rsp` (qword hex), `x/16xb $rsp` (bytes), `x/s $rdi` (string), `x/wx &var`, `x/4gx $rbp-8` |
| صيغ الذاكرة | `x/x` هيكس، و`x/d` عشري، و`x/u` غير موقّع، و`x/c` حرف، و`x/s` سلسلة، و`x/i` تعليمة، و`x/f` عائم؛ ولواحق ‏`b/h/w/g` = وحدات 1/2/4/8 بايت؛ وبادئة عدّاد ‏`x/10i` |
| أثر رجعي | `bt`, `bt full`, `frame N`, `up` / `down` |
| نقاط مراقبة | `watch var`, `rwatch var`, `awatch var`, `info breakpoints` |
| شرط + عدّاد تجاهل | `break *0x401000 if $rcx==5`, `ignore 1 10`, `commands` ... `end` |
| اسرد أسطر المصدر | `list`, `info listing` |
| اضبط ذاكرة خام | `set {int}0x601000 = 0x42`, `set {char*}($rsi) = 0` |
| إنهاء / إعادة تشغيل | `quit`, `run` again restarts the program |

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

## 23) تحليل الملفات الثنائية: مفاهيم checksec وBinutils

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

مفاهيم التخفيف التي يبلّغ عنها ‏`checksec` ‏(وتظهر بـ`readelf -l`/`-h`):

| التخفيف | ما معناه | الأثر على التحليل |
|---|---|---|
| PIE (Position-Independent Executable) | ‏`Type: DYN`، يُحمَّل عند عنوان قاعدة عشوائي كل تشغيل | تتغير عناوين الكود/البيانات كل تشغيل؛ وإزاحات readelf/objdump نسبية ‏(`$rip+off`) بدل المطلقة. ويجب تحديد مواضع الأدوات بالنسبة لقاعدة معروفة (يحتاج تسريباً في سيناريوهات الاستغلال) |
| NX (لاn-executable stack) | ‏`PT_GNU_STACK` بدون إذن تنفيذ؛ لا يمكن للمكدس/الكومة حمل كود آلة | لا يمكن للبايتات المحقونة على المكدس أن تعمل مباشرة؛ وتقنيات إعادة استخدام الكود (ROP، انظر القسم 24) هي موضوع المختبر |
| Stack canary | قيمة حارسة من TLS ‏(`%fs:0x28`) تُفحص قبل ‏`ret` | الكتابة فوق عنوان الإرجاع المحفوظ تكتب أيضاً فوق الكاناري؛ فيفشل الفحص ويجهض البرنامج. ويهزم تحطيم المكدس الساذج ما لم يُسرَّب الكاناري/يُعرف |
| RELRO (Relocation Read-Only) | جزئي: `.got` لا يزال قابلاً للكتابة؛ كامل: تُحلّ ‏`.got.plt` ثم تُعاد رسمها للقراءة فقط ‏(`PT_GNU_RELRO` + ‏`BIND_NOW`) | يحدّ من هجمات الكتابة فوق GOT؛ يظهر في مقطع ‏`readelf -l` ‏GNU_RELRO وعلم ‏`-z now` في ‏`readelf -d` |
| FORTIFY_SOURCE | نسخ libc المفحوصة ‏(`__printf_chk` و`__memcpy_chk` إلخ في ‏`.plt`/الرموز) تجهض عند اكتشاف فيض وقت التشغيل | ‏`gcc -O2 -D_FORTIFY_SOURCE=3` يضيف استدعاءات مفحوصة؛ ويعرض ‏`nm`/`objdump` رموز ‏`_chk` |

قراءة الرموز: يطبع ‏`nm` العنوان وحرف النوع والاسم ‏(`T` نص عام، و`U` غير معرّف/مستورد — يُحل عبر ‏`.got`/PLT عند التحميل). ولا يحمل الثنائي المجرد ‏`.symtab` بل الرموز الديناميكية فقط ‏(`nm -D`).

## 24) مفاهيم أمنية (سياق تعليمي / معملي مصرّح)

للتدريب المصرّح في المعامل/CTF فقط: هندسة عكسية وتحصين ثنائياتك الخاصة، أو تمارين بأسلوب CTF في صندوق رمل. وتشرح المفاهيم أدناه *لماذا* تحمل الثنائيات الحديثة تخفيفات القسم 23.

- **تشريح فيض المخزن**: تنسخ دالة إدخالاً غير محدود إلى مخزن مكدس بـ`strcpy`/`gets`/`read`. والبايتات بعد المخزن تكتب فوق ‏`rbp` المحفوظ ثم عنوان الإرجاع المحفوظ. وعند ‏`ret` يقفز التحكم إلى العنوان الذي اختاره المهاجم. وتخطيط المكدس الذي يراه المحلل في GDB ‏(مخزن محلي وrbp محفوظ وrip محفوظ) هو هذه الصورة تماماً.
- **فكرة ROP ‏(برمجة موجهة للإرجاع)**: مع تفعيل NX لا يمكن للمكدس التنفيذ، فبدل القفز إلى شيل كود محقون يعيد مكدس مصنوع استخدام تسلسلات تعليمات قصيرة موجودة أصلاً في الثنائي/libc ‏("أدوات"، تنتهي عادة بـ`ret`) مسلسلة بعناوين إرجاع مزيفة. وكل ‏`ret` يسحب عنوان الأداة التالية. والدفاعات المهمة هنا: PIE ‏(قاعدة مجهولة) وRELRO الكامل ‏(GOT مجمّد) والكاناري.
- **قيود الشيل كود**: يجب أن تتجنب بايتات الحمولة اليدوية المستقلة عن الموضع بايتات NUL ‏(تتوقف عندها دوال السلاسل)، وتتجنب الحروف السيئة التي يرشحها البرنامج، وتنتهي عادة بتسلسل syscall/exec. وفي الثنائيات الخام بأسلوب ‏`_start` يظهر هذا مباشرة؛ وفي ثنائيات libc يتفاعل مع التخفيفات أعلاه.
- **عقلية التحقق من الإدخال (الجانب الدفاعي)**: نسخ مفحوصة الحدود ‏(`strncpy`/`snprintf` بأحجام صحيحة و`read` بحد عدّاد) و`-fstack-protector-strong` و`-D_FORTIFY_SOURCE` وPIE + RELRO كامل وإسقاط الامتيازات/العزل ‏(`seccomp`) هي مجموعة التحصين القياسية. ومهارات ‏`readelf`/`objdump` نفسها التي تجد الثغرة تتحقق أيضاً من وجود الإصلاح.

```bash
# lab hygiene: confirm mitigations before/after hardening your own build
gcc -fstack-protector-strong -pie -Wl,-z,relro,-z,now -D_FORTIFY_SOURCE=3 -O2 prog.c -o prog
checksec --file=./prog
```

## 25) الأخطاء الشائعة

| الخطأ | لماذا يؤذي | الحل |
|---|---|---|
| ‏`mov` من ذاكرة إلى ذاكرة ‏(`mov [rdi],[rsi]`) | غير قابل للترميز في x86 | مرّر عبر سجل، أو استخدم ‏`movs`/`rep movsb` |
| بادئة حجم مفقودة قبل تخزين فوري ‏(`mov [rdi], 1`) | لا يستطيع المجمّع استنتاج الحجم | اكتب ‏`mov byte/word/dword/qword [rdi], 1` |
| أخطاء التمديد بالإشارة: تحميل بايت بـ`mov` ثم معاملته كموقّع | ‏`mov al, [..]` يترك البتات العليا؛ والبايتات السالبة تبدو موجبة ضخمة | استخدم ‏`movzx` ‏(تمديد بصفر، غير موقّع) أو ‏`movsx` ‏(تمديد بإشارة، موقّع) من المصدر الأصغر |
| كتابة سجل 32-بت وتوقّع البتات العليا القديمة | **أي** كتابة 32-بت ‏(`eax` و`mov eax,...` و`add eax,...`) تمتد بصفر إلى 64-بت | استخدم أسماء 16/8-بت عندما يجب حفظ البتات العليا، أو تبنَّ التمديد بصفر عن قصد |
| نسيان ‏`xor edx, edx` قبل ‏`div` ‏(أو ‏`cqo` قبل ‏`idiv`) | النصف الأعلى القمامة يصبح جزءاً من المقسوم: خارج خاطئ أو انهيار SIGFPE | صفّر ‏`rdx` ‏(غير موقّع) أو ‏`cqo` ‏(موقّع) فوراً قبل كل ‏`div`/`idiv` |
| عدم محاذاة المكدس قبل ‏`call` | ‏`rsp % 16 != 0` عند الاستدعاء: ‏`movaps` ‏SSE في ‏`printf` ‏libc يسبب خطأ تقسيم | ابقِ ‏`rsp` محاذياً 16 بايت قبل كل ‏`call`؛ ودوّر تخصيصات المحليات لمضاعفات 16 ‏(القسم 17) |
| خلط مقارنة موقّعة/غير موقّعة ‏(`jg` مقابل ‏`ja`) | الأعداد السالبة تترتب أسفل الموجبة موقّعاً، لكنها فوق كل شيء غير موقّع | اختر عائلة القفز بمعنى المعامل: العدّادات/الأحجام ← غير موقّع، وقد تكون سالبة ← موقّع |
| ‏`syscall` تتضرر ‏`rcx` و`r11` | دخول النواة يخزن RIP الإرجاع في ‏`rcx` والأعلام في ‏`r11` — وعدّادات الحلقات في ‏`rcx` تتلف صامتاً | لا تبقِ قيماً حية في ‏`rcx`/`r11` عبر ‏`syscall`؛ احفظها أولاً |
| وسائط في سجلات خاطئة ‏(rcx رابع في SysV وأول في Windows) | الوسائط المبدَّلة تنتج نتائج قمامة تبدو كذاكرة غير مهيأة | تحقق من ABI لنظام الهدف ‏(القسان 17–18) |
| ‏`mov rax, var` مقابل ‏`mov rax, [var]` | التسمية هي العنوان؛ والقوسان يلغيانه كإحالة | ‏`lea rax, [rel var]` ‏(أو ‏`mov rax, offset var`) للعنوان، و`[var]` للمحتوى |
| نسيان ‏`global _start` / عدم توافق ‏`extern` | الرمز لا يصل الرابط أبداً، أو يبقى غير معرّف | صدّر نقاط الدخول بـ`global` وعرّف المستوردات بـ`extern` |
| بيانات مهيأة في ‏`.bss` | ‏`.bss` لا يصدر بايتات ملف؛ وتُسقط القيم الأولية أو تُرفض من بعض المجمّعات | ضع القيم المهيأة في ‏`.data`، والحجوزات فقط في ‏`.bss` |
| ترك DF مضبوطاً ‏(`std` بدون ‏`cld`) | عمليات السلاسل تمشي للخلف؛ وتنحرف الدالة التالية ‏(ABI يشترط DF=0 عند الدخول/الخروج) | ‏`cld` قبل حلقات السلاسل وعند افتراضات دخول الدوال |
| افتراض أن ‏`loop` تحفظ سجلات الوسائط | ‏`loop` ينقص ‏`rcx`، وسيط SysV الرابع | استخدم سجلاً محفوظاً عند المستدعى ‏(`rbx`، ‏`r12`) أو احفظ ‏`rcx` حول الحلقات |
| ‏`ret` بعد دفع/سحب غير متوازن | عدم توازن المكدس يرسل ‏`rip` إلى قمامة | عُدّ الدفعات: كل ‏`push` يحتاج ‏`pop` مقابلاً (أو تفكيك ‏`mov rsp, rbp`) قبل ‏`ret` |

## 26) ملحق الأوامر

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

## 27) المصادر الرسمية

- أدلة مطور برامج Intel ‏(SDM)، المجلدات 1–4 — مرجع التعليمات و`rflags` ووضع long mode: https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html
- اتفاقية System V ABI، ملحق معالج AMD64 — اتفاقية الاستدعاء والمنطقة الحمراء والمحاذاة: https://refspecs.linuxfoundation.org/PSP/ABI360/historic/x86-64-psABI-0.99.pdf (and the maintained Linux Foundation ABI spec)
- توثيق NASM — التوجيهات والماكرو و`equ`/`times` والصياغة: https://www.nasm.us/doc/
- أدلة GNU GAS وbinutils — صياغة AT&T و`.intel_syntax` والتوجيهات: https://sourceware.org/binutils/docs/as/
- صفحات دليل Linux، ‏`syscalls(2)` وصفحات القسم 2 — الأرقام والوسائط وإرجاعات الخطأ: https://man7.org/linux/man-pages/man2/syscalls.2.html
- OSDev Wiki — ‏`_start` مقابل بدء libc وتخطيط ELF وأمثلة نداء النظام: https://wiki.osdev.org/
- اتفاقية استدعاء Microsoft x64 — سجلات وسائط Windows وفضاء الظل: https://learn.microsoft.com/en-us/cpp/build/x64-calling-convention


