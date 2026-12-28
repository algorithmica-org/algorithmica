---
title: ฟังก์ชันและการเรียกซ้ำ
weight: 3
published: true
---

ในการ \"เรียกฟังก์ชัน\" ใน assembly คุณต้อง [กระโดด](../loops) ไปยังจุดเริ่มต้นของฟังก์ชัน แล้วกระโดดกลับมา แต่เมื่อทำเช่นนั้นก็เกิดปัญหาสำคัญสองประการ:

1. หาก caller จัดเก็บข้อมูลไว้ในรีจิสเตอร์ชุดเดียวกับ callee จะเกิดอะไรขึ้น?
2. \"กลับ\" (back) อยู่ที่ไหน?

ปัญหาทั้งสองนี้สามารถแก้ได้โดยกำหนดตำแหน่งเฉพาะใน memory สำหรับเขียนข้อมูลทั้งหมดที่จำเป็นต้องใช้ในการกลับออกจากฟังก์ชัน ก่อนทำการเรียกฟังก์ชัน ตำแหน่งนี้เรียกว่า *the stack*

### The Stack

hardware stack ทำงานเหมือนกับ software stack และใช้การ Implemented เช่นเดียวกันในรูปแบบของ pointer เพียงสองตัว:

- The *base pointer* ใช้กำหนดจุดเริ่มต้นของ stack และโดยทั่วไปจะจัดเก็บไว้ใน `rbp`
- The *stack pointer* ใช้กำหนดองค์ประกอบสุดท้ายของ stack และโดยทั่วไปจะจัดเก็บไว้ใน `rsp`

เมื่อต้องเรียกฟังก์ชัน คุณจะต้อง push ตัวแปร local ทั้งหมดลง stack (ซึ่งคุณสามารถทำในสถานการณ์อื่นได้เช่นกัน เช่น เมื่อรีจิสเตอร์ไม่เพียงพอ) จากนั้น push instruction pointer ปัจจุบัน และกระโดดไปยังจุดเริ่มต้นของฟังก์ชัน เมื่อออกจากฟังก์ชัน คุณต้องดู pointer ที่อยู่บนสุดของ stack กระโดดไปยังตำแหน่งนั้น แล้วอ่านค่าตัวแปรทั้งหมดที่จัดเก็บไว้ใน stack กลับเข้าไปในรีจิสเตอร์เดิมอย่างระมัดระวัง

<!--

เข้าถึง function parameters และ local variables โดยบวกและลบ offset ค่าคงที่จาก `ebp` ตามลำดับ

`ebp` เองจริง ๆ แล้วชี้ไปยัง base pointer ของ frame ก่อนหน้า ซึ่งช่วยให้สามารถทำ stack walking ใน debugger และดู local variables ของ frame อื่น ๆ ได้ สิ่งที่น่าสนใจ เช่น การหยุดโปรแกรมและดูว่าฟังก์ชันใดเรียกฟังก์ชันใด

push ebp      ; เก็บ frame pointer ปัจจุบันไว้
mov ebp, esp  ; สร้าง frame pointer ใหม่ที่ชี้ไปยังจุดบนสุดของ stack ปัจจุบัน
sub esp, 20   ; จัดสรร local variables จำนวน 20 ไบต์ไว้ใน stack

frame pointer omission optimization ที่คุณเปิดใช้งานได้ จะช่วยกำจัดสิ่งนี้จริง ๆ โดยใช้ `ebp` เป็นรีจิสเตอร์อีกตัวหนึ่งและเข้าถึง local variables โดยตรงจาก `esp` แต่การทำเช่นนี้ทำให้การดีบักยากขึ้นเล็กน้อย เนื่องจาก debugger ไม่สามารถเข้าถึง stack frames ของการเรียก function ก่อนหน้าได้โดยตรงอีกต่อไป

เมื่อเริ่มเรียกฟังก์ชัน จะมีการทำ *function prologue*: บันทึก previous base pointer ไว้ใน stack และตั้งค่า `rbp = rsp`

-->

คุณสามารถทำทั้งหมดนี้ได้ด้วย memory operations และ jumps ทั่วไป แต่เนื่องจาก instruction นี้ถูกใช้อยู่บ่อยมาก จึงมี 4 special instructions สำหรับทำสิ่งนี้:

- `push` เขียนข้อมูลที่ stack pointer และลดค่าลง
- `pop` อ่านข้อมูลจาก stack pointer และเพิ่มค่า
- `call` วาง address ของ instruction ถัดไปไว้บนสุดของ stack แล้วกระโดดไปยัง label
- `ret` อ่าน return address จากบนสุดของ stack แล้วกระโดดไปยัง address นั้น

หาก instruction เหล่านี้ไม่ใช่ actual hardware instructions เราจะเรียกพวกมันว่า "syntactic sugar" — แต่ในความเป็นจริง พวกมันเป็นเพียงการรวมฟังก์ชันเทียบเท่าของ these two-instruction snippets:

```nasm
; "push rax"
sub rsp, 8
mov QWORD PTR[rsp], rax

; "pop rax"
mov rax, QWORD PTR[rsp]
add rsp, 8

; "call func"
push rip ; <- instruction pointer (although accessing it like that is probably illegal)
jmp func

; "ret"
pop  rcx ; <- choose any unused register
jmp rcx
```

บริเวณ memory ระหว่าง `rbp` และ `rsp` เรียกว่า *stack frame* และนี่คือตำแหน่งที่มักจัดเก็บ local variables ของฟังก์ชัน โดยจะจัดสรรไว้ล่วงหน้าตั้งแต่เริ่มต้นโปรแกรม และหากคุณ push ข้อมูลลง stack มากกว่าความจุของมัน (โดยค่าเริ่มต้น 8MB บน Linux) คุณจะพบกับข้อผิดพลาด *stack overflow* เนื่องจาก operating systems สมัยใหม่ไม่ได้จัดสรร memory pages ให้คุณจริง จนกว่าคุณจะอ่านหรือเขียนไปยัง address space ของพวกมัน คุณจึงสามารถระบุขนาด stack ที่ใหญ่มากได้อย่างอิสระ ขนาดนี้ทำหน้าที่เหมือนเป็นขีดจำกัดของปริมาณ stack memory ที่สามารถใช้ได้ มากกว่าที่จะเป็นจำนวนคงที่ที่ทุกโปรแกรมต้องใช้

<!--

สะดวกในการบันทึก frame pointer `rbp` ไว้ที่จุดเริ่มต้นของฟังก์ชัน และแทนที่ด้วย `rsp` — ด้วยวิธีนี้ เมื่อออกจากฟังก์ชัน คุณเพียงกู้คืน `rbp` และละเลย local variables ทั้งหมดของมันได้ ลำดับคำสั่งนี้เรียกว่า *function prologue* และโดยทั่วไปจะมีลักษณะคล้ายลักษณะนี้ (ซึ่งมักถูก compiler กำจัดทิ้งไปผ่านการ optimize):

```nasm
push rbp     ; preserve the current frame pointer
mov rbp, rsp ; create a new frame pointer pointing to the current top of the stack
sub rsp, 20  ; allocate 20 bytes worth of locals on stack
```

-->

<!--
พื้นที่หน่วยความจำที่ใช้สำหรับ stack memory (เรียกว่า *stack frame*) ไม่แตกต่างจากพื้นที่หน่วยความจำอื่นใด มันถูกจัดสรรขึ้นในช่วงเริ่มต้นของโปรแกรม คุณยังสามารถทำสิ่งที่ซับซ้อนได้ เช่น

ฟังก์ชันจะทำงาน *prologue* ซึ่งมักมีลักษณะคล้ายกับที่กล่าวมา:

```nasm
push rbp     ; preserve the current frame pointer
mov rbp, rsp ; create a new frame pointer pointing to the current top of the stack
sub rsp, 20  ; allocate 20 bytes worth of locals on stack
```

สังเกตว่าข้อมูลใน stack ถูกเขียนจากบนลงล่าง นี่เป็นเพียงข้อตกลงเท่านั้น: มันอาจเป็นในทางกลับกันก็ได้ เมื่อคุณต้องการ "leave" ฟังก์ชันหรือ visibility scope เช่น body ของ `if` หรือ `for` คุณเพียงเพิ่ม stack pointer

-->

### อนุสัญญาในการเรียกใช้ฟังก์ชัน

นักพัฒนา compilers และ operating systems ในที่สุดก็ได้กำหนด [อนุสัญญา](https://wiki.osdev.org/Calling_Conventions) สำหรับการเขียนและเรียกใช้ฟังก์ชัน อนุสัญญาเหล่านี้ช่วยให้เกิดสิ่งมหัศจรรย์ด้านวิศวกรรมซอฟต์แวร์ที่สำคัญ เช่น [การแบ่งการคอมไพล์ออกเป็นหน่วยแยกต่างหาก การนำไลบรารีที่คอมไพล์แล้วกลับมาใช้ซ้ำ และแม้แต่การเขียนหน่วยเหล่านั้นด้วยภาษาการเขียนโปรแกรมที่แตกต่างกัน](/hpc/compilation/stages/)

พิจารณาตัวอย่างต่อไปนี้ใน C:

```c
int square(int x) {
    return x * x;
}

int distance(int x, int y) {
    return square(x) + square(y);
}
```

<!--

เมื่อคอมไพล์โดยไม่มี optimization flags ใด ๆ จะได้ assembly ดังต่อไปนี้:

```nasm
square:
    push    rbp
    mov     rbp, rsp
    mov     DWORD PTR [rbp-4], edi
    mov     eax, DWORD PTR [rbp-4]
    imul    eax, eax
    pop     rbp
    ret
length:
    push    rbp
    mov     rbp, rsp
    push    rbx
    sub     rsp, 8
    mov     DWORD PTR [rbp-12], edi
    mov     DWORD PTR [rbp-16], esi
    mov     eax, DWORD PTR [rbp-12]
    mov     edi, eax
    call    square
    mov     ebx, eax
    mov     eax, DWORD PTR [rbp-16]
    mov     edi, eax
    call    square
    add     eax, ebx
    mov     rbx, QWORD PTR [rbp-8]
    leave
    ret
```
-->

ตามธรรมเนียม ฟังก์ชันควรรับอาร์กิวเมนต์ใน `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9` (และรับส่วนที่เหลือใน stack หากเรจิสเตอร์เหล่านี้ไม่เพียงพอ) จากนั้นใส่ค่าที่คืนกลับไว้ใน `rax` และ return ตามลำดับ ดังนั้น `square` ซึ่งเป็นฟังก์ชันง่าย ๆ ที่มีอาร์กิวเมนต์หนึ่งตัว จึงสามารถเขียนได้ดังนี้:

```nasm
square:             ; x = edi, ret = eax
    imul edi, edi
    mov  eax, edi
    ret
```

ทุกครั้งที่เรียกใช้จาก `distance` เราจำเป็นต้องจัดการรักษาตัวแปรเฉพาะที่ของฟังก์ชันให้คงอยู่ก่อน:

```nasm
distance:           ; x = rdi/edi, y = rsi/esi, ret = rax/eax
    push rdi
    push rsi
    call square     ; eax = square(x)
    pop  rsi
    pop  rdi

    mov  ebx, eax   ; save x^2
    mov  rdi, rsi   ; move new x=y

    push rdi
    push rsi
    call square     ; eax = square(x=y)
    pop  rsi
    pop  rdi

    add  eax, ebx   ; x^2 + y^2
    ret
```

ยังมีรายละเอียดปลีกย่อยอีกมาก แต่เราจะไม่กล่าวถึงในที่นี้ เนื่องจากหนังสือเล่มนี้ว่าด้วยประสิทธิภาพ และวิธีที่ดีที่สุดในการจัดการกับการเรียกใช้ฟังก์ชันก็คือการหลีกเลี่ยงไม่เรียกใช้ตั้งแต่แรก

### Inlining

การย้ายข้อมูลเข้าและออกจาก stack ทำให้เกิด overhead ที่สังเกตได้สำหรับฟังก์ชันขนาดเล็กแบบเหล่านี้ สาเหตุที่คุณต้องทำเช่นนั้นคือ โดยทั่วไปแล้ว คุณไม่ทราบว่า callee จะแก้ไขค่าของเรจิสเตอร์ที่คุณใช้เก็บตัวแปรเฉพาะที่หรือไม่ แต่เมื่อคุณสามารถเข้าถึงโค้ดของ `square` ได้ คุณสามารถแก้ปัญหานี้ได้โดยจัดเก็บข้อมูลไว้ในเรจิสเตอร์ที่คุณทราบแน่ว่าจะไม่ถูกแก้ไข

```nasm
distance:
    call square
    mov  ebx, eax
    mov  edi, esi
    call square
    add  eax, ebx
    ret
```

วิธีนี้ดีขึ้น แต่เรายังเข้าถึงหน่วยความจำบน stack โดยทางอ้อมอยู่ เนื่องจากต้อง push และ pop instruction pointer ในการเรียกใช้ฟังก์ชันทุกครั้ง ในกรณีง่าย ๆ แบบนี้ เราสามารถ *inline* การเรียกใช้ฟังก์ชันได้โดยต่อโค้ดของ callee เข้ากับโค้ดของ caller และแก้ปัญหาการแย่งชิงเรจิสเตอร์ ในตัวอย่างของเราคือ:

```nasm
distance:
    imul edi, edi       ; edi = x^2
    imul esi, esi       ; esi = y^2
    add  edi, esi
    mov  eax, edi       ; there is no "add eax, edi, esi", so we need a separate mov
    ret
```

นี่ค่อนข้างใกล้เคียงกับผลลัพธ์ที่คอมไพเลอร์แบบปรับแต่ง (optimizing compiler) สร้างจากส่วนโค้ดนี้ — ต่างกันก็ตรงที่คอมไพเลอร์เหล่านั้นใช้ [lea trick](../assembly) เพื่อทำให้ลำดับ machine code ที่ได้มีขนาดเล็กลงอีกไม่กี่ไบต์:

```nasm
distance:
    imul edi, edi       ; edi = x^2
    imul esi, esi       ; esi = y^2
    lea  eax, [rdi+rsi] ; eax = x^2 + y^2
    ret
```

ในกรณีเช่นนี้ การทำ function inlining เป็นประโยชน์อย่างชัดเจน และคอมไพเลอร์ส่วนใหญ่ดำเนินการนั้น [โดยอัตโนมัติ](/hpc/compilation/situational) แต่ก็มีกรณีที่ไม่เป็นเช่นนั้น — ซึ่งเราจะกล่าวถึง [ในอีกสักครู่](../layout)

### การกำจัด Tail Call

การทำ Inlining ทำได้ง่ายเมื่อฟังก์ชันที่ถูกเรียก (callee) ไม่เรียกฟังก์ชันอื่นใด หรืออย่างน้อยก็เมื่อการเรียกเหล่านั้นไม่เป็น recursive มาเริ่มดูตัวอย่างที่ซับซ้อนขึ้นกันเถอะ ลองพิจารณาการคำนวณ factorial แบบ recursive นี้:

```cpp
int factorial(int n) {
    if (n == 0)
        return 1;
    return factorial(n - 1) * n;
}
```

โค้ด assembly ที่เทียบเท่ากัน:

```nasm
; n = edi, ret = eax
factorial:
    test edi, edi   ; test if a value is zero
    jne  nonzero    ; (the machine code of "cmp rax, 0" would be one byte longer)
    mov  eax, 1     ; return 1
    ret
nonzero:
    push edi        ; save n to use later in multiplication
    sub  edi, 1
    call factorial  ; call f(n - 1)
    pop  edi
    imul eax, edi
    ret
```

หากฟังก์ชันเป็นแบบ recursive ก็ยังคงมีโอกาสบ่อยครั้งที่จะทำให้มันเป็น “call-less” ได้ด้วยการปรับโครงสร้างใหม่ กรณีนี้คือเมื่อฟังก์ชันเป็น *tail recursive* นั่นคือมันจะ return ทันทีหลังจากทำการเรียก recursive แล้ว เนื่องจากไม่จำเป็นต้องมีการดำเนินการใด ๆ หลังการเรียก จึงไม่จำเป็นต้องจัดเก็บสิ่งใดบน stack ด้วย และสามารถแทนที่การเรียก recursive นั้นด้วยการ jump ไปยังจุดเริ่มต้นได้อย่างปลอดภัย ซึ่งโดยผลลัพธ์แล้วจะทำให้ฟังก์ชันกลายเป็น loop

เพื่อให้ฟังก์ชัน `factorial` ของเราเป็น tail-recursive เราสามารถส่งอาร์กิวเมนต์ “current product” ไปให้มันได้:

```cpp
int factorial(int n, int p = 1) {
    if (n == 0)
        return p;
    return factorial(n - 1, p * n);
}
```

จากนั้นฟังก์ชันนี้สามารถยุบรวมให้กลายเป็น loop ได้ง่ายๆ:

```nasm
; assuming n > 0
factorial:
    mov  eax, 1
loop:
    imul eax, edi
    sub  edi, 1
    jne  loop
    ret
```

สาเหตุหลักที่ recursion อาจทำงานช้าเป็นเพราะต้องอ่านและเขียนข้อมูลไปยัง stack ในขณะที่อัลกอริทึมแบบ iterative และ tail-recursive ไม่จำเป็นต้องทำเช่นนั้น concept นี้มีความสำคัญอย่างมากในการเขียนโปรแกรมแบบ functional programming ซึ่งไม่มี loops และสิ่งที่คุณสามารถใช้ได้มีเพียง functions เท่านั้น หากปราศจาก tail call elimination โปรแกรมแบบ functional programming จะต้องใช้เวลาและหน่วยความจำในการประมวลผลมากกว่าเดิมอย่างมาก

## ที่มาของเนื้อหา

ที่มาของเนื้อหา: บทความต้นฉบับภาษาอังกฤษ [Functions and Recursion](https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/architecture/functions.md) — Sergey Slotin / Algorithmica เผยแพร่ภายใต้ [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)
