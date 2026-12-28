---
title: Moving Data
aliases: [/hpc/simd/vectorization]
weight: 2
---

หากคุณใช้เวลา study [the reference](https://software.intel.com/sites/landingpage/IntrinsicsGuide) คุณอาจสังเกตว่ามี essentially two major groups of vector operations:

1. Instructions ที่ทำการ elementwise operation (`+`, `*`, `<`, `acos` เป็นต้น)
2. Instructions ที่ load, store, mask, shuffle และโดยทั่วไป move data รอบ

ขณะที่การใช้ elementwise instructions ง่าย แต่ largest challenge กับ SIMD คือการได้ data เข้ vector registers ตั้งแต่แรก โดยมี overhead ต่ำเพียงพอเพื่อให้ entire endeavor คุ้มค่า

### Aligned Loads and Stores

Operations ของการอ่านและเขียน contents ของ SIMD register เข้ memory มีสอง versions แต่ละ: `load` / `loadu` และ `store` / `storeu` ตัวอักษร "u" ที่นี่หมายถึง "unaligned" ความแตกต่างคือ former ones ทำงาน correctly เฉพาะเมื่อ read / written block fit inside single [cache line](/hpc/cpu-cache/cache-lines) (และ crash มิฉะนั้น) ขณะที่ latter ทำงานได้ทั้งสองอย่าง แต่มี slight performance penalty หาก block cross cache line

บางครั้ง โดยเฉพาะเมื่อ "inner" operation มีน้ำหนักเบามาก performance difference กลายเป็น significant (อย่างน้อยเพราะคุณต้อง fetch สอง cache lines แทนหนึ่ง) เป็น extreme example วิธีบวกสอง arrays เข้าด้วยกันแบบนี้:

```c++
for (int i = 3; i + 7 < n; i += 8) {
    __m256i x = _mm256_loadu_si256((__m256i*) &a[i]);
    __m256i y = _mm256_loadu_si256((__m256i*) &b[i]);
    __m256i z = _mm256_add_epi32(x, y);
    _mm256_storeu_si256((__m256i*) &c[i], z);
}
```

…ช้ากว่า aligned version ประมาณ 30%:

```c++
for (int i = 0; i < n; i += 8) {
    __m256i x = _mm256_load_si256((__m256i*) &a[i]);
    __m256i y = _mm256_load_si256((__m256i*) &b[i]);
    __m256i z = _mm256_add_epi32(x, y);
    _mm256_store_si256((__m256i*) &c[i], z);
}
```

ในเวอร์ชันแรก สมมติว่า arrays `a`, `b` และ `c` ทั้งหมด 64-byte *aligned* (addresses ของ first elements Divisible ด้วย 64 และดังนั้นเริ่มที่ beginning ของ cache line) โดยประมาณครึ่งหนึ่งของ reads และ writes จะ "bad" เพราะ cross cache line boundary

สังเกตว่า performance difference เกิดจาก cache system ไม่ใช่ instructions เอง บน most modern architectures intrinsics `loadu` / `storeu` ควรเร็วเท่ากับ `load` / `store` เมื่อในทั้งสองกรณี blocks span เพียงหนึ่ง cache line ข้อได้เปรียบของ latter คือพวกมันสามารถ act เป็น free run time assertions ว่าทุก reads และ writes aligned

สิ่งนี้ทำให้สำคัญที่ต้อง properly [align](/hpc/cpu-cache/alignment) arrays และข้อมูลอื่นตอน allocation และยังเป็นหนึ่งเหตุผลที่ compilers ไม่ always [auto-vectorize](../auto-vectorization) Efficient สำหรับ most purposes เราเพียงต้อง guarantee ว่า any 32-byte SIMD block จะไม่ cross cache line boundary และเราสามารถ specify alignment นี้ด้วย specifier `alignas`:

<!--

By default, when you allocate an array, the only guarantee about its alignment you get is that none of its elements are split by a cache line. For an array of `int`, this means that it gets the alignment of 4 bytes (`sizeof int`), which lets you load exactly one cache line when reading any element. For our purposes, we want to guarantee that any (256-bit = 32-byte) SIMD block will not be split, so we need to specify the alignment of 32 bytes. For static arrays, we can do so with the `alignas` specifier:

-->

```c++
alignas(32) float a[n];

for (int i = 0; i < n; i += 8) {
    __m256 x = _mm256_load_ps(&a[i]);
    // ...
}
```

[built-in vector types](../intrinsics) มี corresponding alignment requirements อยู่แล้วและ assume aligned memory reads และ writes — ดังนั้นคุณ always safe เมื่อ allocating array ของ `v8si` แต่เมื่อ converting จาก `int*` คุณต้องแน่ใจว่า aligned

คล้าย scalar case มี arithmetic instructions มากที่ take memory addresses เป็น operands — [vector addition](/hpc/simd/intrinsics) เป็น example — แม้คุณไม่สามารถใช้ explicit เป็น intrinsic และต้องพึ่ง compiler มี instructions อื่นอีกสองสามที่อ่าน SIMD block จาก memory โดยเฉพาะ [non-temporal](/hpc/cpu-cache/bandwidth#bypassing-the-cache) load และ store operations ที่ไม่ lift accessed data ใน cache hierarchy

### Register Aliasing

SIMD extension แรก MMX เริ่มค่อนข้างเล็ก มันใช้เพียง 64-bit vectors ซึ่ง conveniently aliased ไป mantissa part ของ [80-bit float](/hpc/arithmetic/ieee-754) เพื่อให้ไม่มีความจำเป็น introduce separate set ของ registers ขณะที่ vector size เติบโตกับ extensions ต่อ ๆ ไป same [register aliasing](/hpc/architecture/assembly#instructions-and-registers) mechanism ที่ใช้ใน general-purpose registers ถูกนำมาใช้สำหรับ vector registers เพื่อรักษา backward compatibility: `xmm0` เป็น first half (128 bits) ของ `ymm0`, `xmm1` เป็น first half ของ `ymm1` และต่อ ๆ đi

Feature นี้ รวม fact ว่า vector registers อยู่ใน FPU ทำให้ moving data ระหว่างพวกเขาและ general-purpose registers ค่อนข้างซับซ้อน

### Extract and Insert

เพื่อ *extract* specific value จาก vector คุณสามารถใช้ `_mm256_extract_epi32` และ intrinsics คล้าย มัน takes index ของ integer ที่ต้องการ extract เป็น second parameter และ generates different instruction sequences ขึ้นอยู่กับ value

หากคุณต้องการ extract first element มัน generates instruction `vmovd` (สำหรับ `xmm0`, first half ของ vector):

```nasm
vmovd eax, xmm0
```

สำหรับ elements อื่นของ SSE vector มัน generates possibly slightly slower `vpextrd`:

```nasm
vpextrd eax, xmm0, 1
```

เพื่อ extract สิ่งใดจาก second half ของ AVX vector มันต้อง extract second half นั้นก่อน แล้ว scalar เอง ตัวอย่างเช่นนี่คือวิธี extract last (eighth) element:

```nasm
vextracti128 xmm0, ymm0, 0x1
vpextrd      eax, xmm0, 3
```

มี intrinsic คล้าย `_mm256_insert_epi32` สำหรับ overwriting specific elements:

```nasm
mov          eax, 42

; v = _mm256_insert_epi32(v, 42, 0);
vpinsrd xmm2, xmm0, eax, 0
vinserti128     ymm0, ymm0, xmm2, 0x0

; v = _mm256_insert_epi32(v, 42, 7);
vextracti128 xmm1, ymm0, 0x1
vpinsrd      xmm2, xmm1, eax, 3
vinserti128  ymm0, ymm0, xmm2, 0x1
```

Takeaway: moving scalar data ไปและจาก vector registers ช้า โดยเฉพาะเมื่อไม่ใช่ first element

### Making Constants

หากคุณต้องการ populate ไe vector คุณสามารถใช้ intrinsic `_mm256_setr_epi32`:

```c++
__m256 iota = _mm256_setr_epi32(0, 1, 2, 3, 4, 5, 6, 7);
```

"r" ที่นี่หมายถึง "reversed" — จาก [the CPU point of view](/hpc/arithmetic/integer#integer-types) ไม่ใช่สำหรับ humans ยังมี `_mm256_set_epi32` (without "r") ที่ fills values จาก opposite direction ทั้งสองส่วนใหญ่ใช้เพื่อสร้าง compile-time consเข้ register ด้วย block load หาก use case ของคุณคือ filling vector ด้วย zeros ใช้ `_mm256_setzero_si256` แทน: มัน `xor`-s register กับตัวเอง

ใน built-in vector types คุณเพียงใช้ normal braced initialization:

```c++
vec zero = {};
vec iota = {0, 1, 2, 3, 4, 5, 6, 7};
```

### Broadcast

แทนการ modify เพียงหนึ่ง element คุณยัง *broadcast* single value ลงทุก positions:

```nasm
; __m256i v = _mm256_set1_epi32(42);
mov          eax, 42
vmovd        xmm0, eax
vpbroadcastd ymm0, xmm0
```

นี่เป็น frequently used operation ดังนั้นคุณยังใช้ memory location:

```nasm
; __m256 v = _mm256_broadcast_ss(&a[i]);
vbroadcastss ymm0, DWORD PTR [rdi]
```

เมื่อใช้ built-in vector types คุณสร้าง zero vector และบวก scalar ให้มัน:

```c++
vec v = 42 + vec{};
```

### Mapping to Arrays

หากคุณต้องการหลีกเลี่ยงความซับซ้อนทั้งหมดเหล่านี้ คุณเพียง dump vector ใน memory และ read values กลับเป็น scalars:

```c++
void print(__m256i v) {
    auto t = (unsigned*) &v;
    for (int i = 0; i < 8; i++)
        std::cout << std::bitset<32>(t[i]) << " ";
    std::cout << std::endl;
}
```

นี่อาจไม่ fast หรือ technically legal (C++ standard ไม่ specify ว่าเกิดอะไรเมื่อคุณ cast data แบบนี้) แต่ simple และฉันมักใช้โค้ดนี้เพื่อ print contents ของ vector ระหว่าง debugging

<!-- vector types syntax -->

### Non-Contiguous Load

Later SIMD extensions เพิ่ม special "gather" และ "scatter instructions ที่อ่าน/write data non-sequentially โดยใช้ arbitrary array indices เหล่านี้ไม่ทำงาน 8 เท่าเร็วกว่า และ usually limited โดย memory แทน CPU แต่ยังมีประโยชน์สำหรับ applications บางอย่าง เช่น sparse linear algebra

Gather มีตั้ง AVX2 และ various scatter instructions มีตั้ง AVX512

เราจะดูว่า they สามารถทำงานเร็วกว่า scalar reads หรือไม่ ก่อนอื่นเราสร้าง array ขนาด $N$ และ $Q$ random read queries:

```c++
int a[N], q[Q];

for (int i = 0; i < N; i++)
    a[i] = rand();

for (int i = 0; i < Q; i++)
    q[i] = rand() % N;
```

ใน scalar code เราบวก elements ที่ queries ระบุให้ checksum หนึ่งต่อหนึ่ง:

```c++
int s = 0;

for (int i = 0; i < Q; i++)
    s += a[q[i]];
```

และใน SIMD code เราใช้ instruction `gather` เพื่อทำสิ่งนั้นสำหรับ 8 different indexes พร้อมกัน:

```c++
reg s = _mm256_setzero_si256();

for (int i = 0; i < Q; i += 8) {
    reg idx = _mm256_load_si256( (reg*) &q[i] );
    reg x = _mm256_i32gather_epi32(a, idx, 4);
    s = _mm256_add_epi32(s, x);
}
```

พวกเขา perform ประมาณเดียวกัน เว้นเมื่อ array fit into L1 cache:

วัตถุประสงค์ของ `gather` และ `scatter` ไม่ใช่เพื่อทำ memory operations เร็วกว่า แต่เพื่อได้ data เข้ registers เพื่อทำการ heavy computations บนพวกเขา สำหรับ anything costlier กว่าการบวกหนึ่งครั้ง พวกเขามีข้อได้เปรียบมาก

การขาด (fast) gather และ scatter instructions ทำให้ SIMD programming บน CPUs ค่อนข้างต่างจาก proper parallel computing environments ที่รองรับ independent memory access คุณต้อง always engineer รอบมันและ employ วิธีต่าง ๆ ในการจัด data ของคุณ sequentially เพื่อให้ load เข้ registers

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Moving Data](https://en.algorithmica.org/hpc/simd/moving) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

## ภาพประกอบต้นฉบับ

![](../img/gather-scatter.png)

![](../img/gather.svg)

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/simd/moving.md
