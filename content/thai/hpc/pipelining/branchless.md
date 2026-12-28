---
title: Branchless Programming
weight: 3
published: true
---

ตามที่เราสร้างใน [section ก่อนหน้า](../branching) branches ที่ CPU ไม่สามารถ predict ได้ effectively มีราคาแพงเพราะอาจทำให้ long pipeline stall เพื่อ fetch new instructions หลัง branch mispredict ใน section นี้เราจะกล่าวถึงวิธีการกำจัด branches ตั้งแต่แรก

### Predication

เราจะ continue same case study ที่เราเริ่มก่อน — เราสร้าง array ของ random numbers และบวก elements ทั้งหมด below 50:

```c++
for (int i = 0; i < N; i++)
    a[i] = rand() % 100;

volatile int s;

for (int i = 0; i < N; i++)
    if (a[i] < 50)
        s += a[i];
```

เป้าหมายของเราคือกำจัด branch ที่เกิดจาก `if` statement เราสามารถลองกำจัดมันแบบนี้:

```c++
for (int i = 0; i < N; i++)
    s += (a[i] < 50) * a[i];
```

Loop ตอนนี้ใช้ ~7 cycles ต่อ element แทนเดิม ~14 นอกจากนี้ performance ยังคง constant หากเราเปลี่ยน `50` เป็น threshold อื่น ดังนั้นมันไม่ขึ้นกับ branch probability

แต่รอ… ควรยังมี branch อยู่ใช่ไหม? `(a[i] < 50)` map ไป assembly อย่างไร?

ไม่มี Boolean types ใน assembly หรือ instructions ใดที่ให้ one หรือ zero ตาม comparison result แต่เราสามารถคำนวณมัน indirectly แบบนี้: `(a[i] - 50) >> 31` Trick นี้พึ่งพา [binary representation of integers](/hpc/arithmetic/integer) โดยเฉพาะ fact ที่หาก expression `a[i] - 50` เป็นลบ (หมายถึง `a[i] < 50`) highest bit ของ result จะถูก set เป็นหนึ่ง ซึ่งเราสามารถ extract ด้วย right-shift

```nasm
mov  ebx, eax   ; t = x
sub  ebx, 50    ; t -= 50
sar  ebx, 31    ; t >>= 31
imul  eax, ebx   ; x *= t
```

อีกวิธีที่ซับซ้อนกว่าในการ implement sequence ทั้งหมดนี้คือแปลง sign bit เป็น mask แล้วใช้ bitwise `and` แทน multiplication: `((a[i] - 50) >> 31 - 1) & a[i]` สิ่งนี้ทำให้ sequence ทั้งหมดหนึ่ง cycle เร็วกว่า โดยพิจารณาว่า unlike other instructions `imul` ใช้ 3 cycles:

```nasm
mov  ebx, eax   ; t = x
sub  ebx, 50    ; t -= 50
sar  ebx, 31    ; t >>= 31
; imul  eax, ebx ; x *= t
sub  ebx, 1     ; t -= 1 (causing underflow if t = 0)
and  eax, ebx   ; x &= t
```

สังเกตว่า optimization นี้ technically ไม่ถูกต้องจาก compiler's perspective: สำหรับ 50 lowest representable integers — เหล่านั้นใน $[-2^{31}, - 2^{31} + 49]$ range — result จะผิดเพราะ underflow เรารู้ว่าทุก numbers อยู่ระหว่าง 0 และ 100 และสิ่งนี้จะไม่เกิด แต่ compiler ไม่รู้

แต่ compiler จริง ๆ เลือกทำสิ่งต่างกัน แทนที่จะไปกับ arithmetic trick นี้ มันใช้ special `cmov` ("conditional move") instruction ที่ assign value ตาม condition (ซึ่ง computed และ checked ด้วย flags register เดียวกับ jumps):

```nasm
mov     ebx, 0      ; cmov doesn't support immediate values, so we need a zero register
cmp     eax, 50
cmovge  eax, ebx    ; eax = (eax >= 50 ? eax : ebx=0)
```

ดังนั้น code ข้างบนจริง ๆ ใกล้กับการใช้ ternary operator แบบนี้:

```c++
for (int i = 0; i < N; i++)
    s += (a[i] < 50 ? a[i] : 0);
```

ทั้งสอง variants ถูก compiler optimize และผลิต assembly ต่อไปนี้:

```nasm
    mov     eax, 0
    mov     ecx, -4000000
loop:
    mov     esi, dword ptr [rdx + a + 4000000]  ; load a[i]
    cmp     esi, 50
    cmovge  esi, eax                            ; esi = (esi >= 50 ? esi : eax=0)
    add     dword ptr [rsp + 12], esi           ; s += esi
    add     rdx, 4
    jnz     loop                                ; "iterate while rdx is not zero"
```

Technique ทั่วไปนี้เรียกว่า *predication* และโดยประมาณเทียบเท่ากับ algebraic trick นี้:

$$
x = c \cdot a + (1 - c) \cdot b
$$

ดังนั้นคุณสามารถกำจัด branching แต่สิ่งนี้มาพร้อม cost ของการ evaluate *both* branches และ `cmov` เอง เพราะ evaluating "`">="" branch ไม่เสียค่าใช้จ่าย performance จึงเท่ากับ [the "always yes" case](/hpc/pipelining/branching/#branch-prediction) ใน branchy version

### When Predication Is Beneficial

Using predication eliminates [a control hazard](/hpc/pipelining/hazards) แต่ introduces data hazard ยังมี pipeline stall แต่เป็น cheaper one: คุณเพียงต้องรอ `cmov` ให้ resolved และไม่ flush entire pipeline ในกรณี mispredict

อย่างไรก็ตาม มีหลายสถานการณ์ที่มีประสิทธิภาพกว่าที่จะปล่อย branchy code ตามเดิม นี่คือกรณีเมื่อ cost ของการคำนวณ *both* branches แทนเพียง *one* มีน้ำหนักมากกว่า penalty สำหรับ potential branch mispredictions

ใน example ของเรา branchy code ชนะเมื่อ branch สามารถ predict ด้วย probability มากกว่าประมาณ 75%

75% threshold นี้ commonly used โดย compilers เป็น heuristic สำหรับ determining ว่าจะใช้ `cmov` หรือไม่ โชคร้าย probability นี้มัก unknown ที่ compile time ดังนั้นต้องให้ในหลายวิธี:

- เราสามารถใช้ [profile-guided optimization](/hpc/compilation/situational/#profile-guided-optimization) ซึ่งจะ decide เองว่าจะใช้ predication หรือไม่
- เราสามารถใช้ [likeliness attributes](/hpc/pipelining/branching#hinting-likeliness-of-branches) และ [compiler-specific intrinsics](/hpc/compilation/situational) เพื่อ hint likeliness ของ branches: `__builtin_expect_with_probability` ใน GCC และ `__builtin_unpredictable` ใน Clang
- เราสามารถ rewrite branchy code ด้วย ternary operator หรือ various arithmetic tricks ซึ่ง acts เป็น sort ของ implicit contract ระหว่าง programmers และ compilers: หาก programmer เขียนโค้ดแบบนี้ แสดงว่ามันน่าจะหมายถึง branchless

The "right way" คือใช้ branching hints แต่โชคร้าย support สำหรับพวกเขาขาดอยู่ ตอนนี้ [these hints seem to be lost](https://bugs.llvm.org/show_bug.cgi?id=40027) โดยเวลาที่ compiler back-end ตัดสินใจว่า `cmov` มีประโยชน์กว่า มี [some progress](https://discourse.llvm.org/t/rfc-cmov-vs-branch-optimization/6040) Towards making มัน possible แต่ปัจจุบันไม่มี good way ของ forcing compiler เพื่อ generate branch-free code ดังนั้นบางครั้ง best hope คือเพียงเขียน small snippet ใน assembly

<!--

Because this is very architecture-specific.

in the absence of branch likeliness hints

While any program that uses a ternary operator is equivalent to a program that uses an `if` statement

The codes seem equivalent. My guess is that the compiler doesn't know that `s + a[i]` does not cause integer overflow.

(The compiler can't optimize it because it's technically [not allowed to](/hpc/compilation/contracts): despite `y - x` being valid, `x - y` could over/underflow, causing undefined behavior. Although fully correct, I guess the compiler just doesn't date executing it.)

Branchless computing tricks like this one are especially important in all sorts of parallel algorithms.

The `cmov` variant doesn't care about probabilities of branches. It only wins if the branch probability if 75% chance, which usually is the heuristic threshold set in compilers.

This is a legal optimization, but I guess an implicit contract has evolved between application programmers and compiler engineers that if you write a ternary operator, then you kind of telling that it is likely going to be an unpredictable branch.

The general technique is called *branchless* or *branch-free* programming. Predication is the main tool of it, but there are more complicated ways.

-->

<!--

Let's do a few more examples as an exercise.

```c++
int max(int a, int b) {
    return (a > b) * a + (a <= b) * b;
}
```

```c++
int max(int a, int b) {
    return (a > b ? a : b);
}
```

```c++
int abs(int a, int b) {
    return max(diff, -diff);
}
```

```c++
int abs(int a, int b) {
    int diff = a - b;
    return (diff < 0 ? -diff : diff);
}
```

```c++
int abs(int a) {
    return (a > 0 ? a : -a);
}
```

```c++
int abs(int a) {
    int mask = a >> 31;
    a ^= mask;
    a -= mask;
    return a;
}
```

-->

### Larger Examples

**Strings.** Oversimplifying things, an `std::string` is comprised of a pointer to a null-terminated `char` array (also known as a "C-string") allocated somewhere on the heap and one integer containing the string size.

A common value for a string คือ empty string — ซึ่งก็คือ default value ของมัน คุณยังต้อง handle พวกมัน somehow และ idiomatic approach คือ assign `nullptr` เป็น pointer และ `0` เป็น string size แล้ว check ว่า pointer เป็น null หรือ size เป็น zero ที่ beginning ของ every procedure involving strings

อย่างไรก็ตาม สิ่งนี้ requires a separate branch ซึ่ง costly (เว้นแต่ majority of strings เป็น empty หรือ non-empty) เพื่อ remove check และดังนั้น branch ด้วย เราสามารถ allocate "zero C-string," ซึ่งก็คือ zero byte allocated ที่ไหนสักแห่ง แล้ว simply point all empty strings ไปที่นั่น ตอนนี้ all string operations กับ empty strings ต้อง read useless zero byte แต่ยัง cheaper มากกว่ branch misprediction

**Binary search.** Standard binary search [can be implemented](/hpc/data-structures/binary-search) โดยไม่มี branches และบน small arrays (ที่ fit into cache) มันทำงาน ~4x เร็วกว่ branchy `std::lower_bound`:

```c++
int lower_bound(int x) {
    int *base = t, len = n;
    while (len > 1) {
        int half = len / 2;
        base += (base[half - 1] < x) * half; // will be replaced with a "cmov"
        len -= half;
    }
    return *base;
}
```

Other than being more complex, มันมี slight drawback ที่ potentially does more comparisons (constant $\lceil \log_2 n \rceil$ แทน either $\lfloor \log_2 n \rfloor$ หรือ $\lceil \log_2 n \rceil$) และ can't speculate on future memory reads (which acts as prefetching เพราะ loses on very large arrays)

โดยทั่วไป data structures ถูกทำให้ branchless โดย implicitly หรือ explicitly *padding* พวกมัน เพื่อให้ operations ใช้ constant number ของ iterations ดู [article](/hpc/data-structures/binary-search) สำหรับ complex examples มากกว่า

<!--

The only downside of the branchless implementation is that it potentially does more memory reads: 

There are typically two ways to achieve this:

And in general, data structures can be "padded" to be made constant size or height.

That there are no substantial reasons why compilers can't do this on their own, but unfortunately this is just how it is right now.

-->

**Data-parallel programming.** Branchless programming มี importance มากสำหรับ [SIMD](/hpc/simd) applications เพราะพวกเขาไม่มี branching ตั้งแต่แรก

ใน array sum example ของเรา การ remove `volatile` type qualifier จาก accumulator ช่วยให้ compiler [vectorize](/hpc/simd/auto-vectorization) loop:

```c++
/* volatile */ int s = 0;

for (int i = 0; i < N; i++)
    if (a[i] < 50)
        s += a[i];
```

ตอนนี้มันทำงานใน ~0.3 ต่อ element ซึ่งหลัก ๆ [bottlenecked by memory](/hpc/cpu-cache/bandwidth)

Compiler มักสามารถ vectorize any loop ที่ไม่มี branches หรือ dependencies ระหว่าง iterations — และ some specific small deviations จากนั้น เช่น [reductions](/hpc/simd/reduction) หรือ simple loops ที่มีเพียง one if-without-else Vectorization ของ anything ซับซ้อนกว่าเป็น very nontrivial problem ซึ่งอาจ involve techniques ต่าง ๆ เช่น [masking](/hpc/simd/masking) และ [in-register permutations](/hpc/simd/shuffling)

<!--

**Binary exponentiation.** However, when it is constant

When we can iterate in small batches, [autovectorization](/hpc/simd/autovectorization) speeds it up 13x.

-->

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Branchless Programming](https://en.algorithmica.org/hpc/pipelining/branchless) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

## ภาพประกอบต้นฉบับ

![](../img/branchy-vs-branchless.svg)

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/pipelining/branchless.md
