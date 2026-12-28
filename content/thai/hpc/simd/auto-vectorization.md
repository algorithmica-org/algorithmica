---
title: Auto-Vectorization and SPMD
weight: 10
---

SIMD parallelism ส่วนใหญ่มักใช้สำหรับ *embarrassingly parallel* computations: ประเภทที่คุณเพียง apply elementwise function ให้ทุก elements ของ array แล้วเขียนกลับที่อื่น ในการ setting นี้คุณไม่จำเป็นต้องรู้ว่า SIMD ทำงานอย่างไร: คอมไพเลอร์ perfectly capable ของ optimizing loopsเช่นนั้นด้วยตัวเอง — คุณเพียงต้องตระหนักว่าการ optimization นี้มีอยู่และมักให้ 5-10x speedup

การไม่ทำอะไรและพึ่ง auto-vectorization จริง ๆ เป็นวิธีที่นิยมที่สุดในการใช้ SIMD จริง ๆ แล้วในหลาย cases ยัง advised ให้Stick กับ plain scalar code เพราะ simplicity และ maintainability

แต่บ่อยครั้ง even loops ที่ seem straightforward to vectorize ก็ไม่ optimized เพราะ technical nuances บางอย่าง [เหมือนหลาย cases อื่น](/hpc/compilation/contracts) คอมไพเลอร์อาจต้องการ additional input จาก programmer เพราะอาจรู้จักปัญหามากกว่าสิ่งที่ infer ได้จาก static analysis

### Potential Problems

พิจารณา "a + b" example ที่เรา [เริ่มกับ](../intrinsics/#simd-intrinsics):

```c++
void sum(int *a, int *b, int *c, int n) {
    for (int i = 0; i < n; i++)
        c[i] = a[i] + b[i];
}
```

เราจะ step เข้ารองเท้าของคอมไพเลอร์ และคิดว่าอะไรอาจผิดเมื่อ vectorize loop นี้

**Array size.** หาก array size ไม่รู้ beforehand อาจเล็กเกินไปจน vectorization ไม่ beneficial ตั้งแต่แรก แม้ sufficiently large เราต้อง insert additional check สำหรับ remainder ของ loop เพื่อประมวลผลเป็น scalar ซึ่งจะ cost เราเป็น branch

เพื่อ eliminate runtime checks เหล่านี้ ใช้ array sizes ที่ compile-time constants และ preferably pad arrays เป็น nearest multiple ของ SIMD block size

**Memory aliasing.** แม้ array size issues จะหมดไป vectorizing loop นี้ก็ไม่ always technically correct ตัวอย่างเช่น arrays `a` และ `c` สามารถ intersect ในลักษณะที่ beginnings ต่างกันเพียงตำแหน่งเดียว — เพราะใครจะรู้ บางที programmer ต้องการคำนวณ Fibonacci sequence ผ่าน convolution แบบนี้ ในกรณีนี้ data ใน SIMD blocks จะ intersect และ observed behavior จะต่างจาก scalar case

เมื่อคอมไพเลอร์พิสูจน์ไม่ได้ว่าฟังก์ชันอาจใช้กับ intersecting arrays มันต้อง generate สอง implementation variants — vectorized และ "safe" — และ insert runtime checks เพื่อเลือก ระหว่างสอง เพื่อหลีกเลี่ยงสิ่งเหล่านี้ เราสามารถบอกคอมไพเลอร์ว่าไม่มี memory aliased โดยเพิ่ม keyword `__restrict__`:

```cpp
void add(int * __restrict__ a, const int * __restrict__ b, int n) {
    for (int i = 0; i < n; i++)
        a[i] += b[i];
}
```

อีกวิธี specific กับ SIMD คือ "ignore vector dependencies" pragma มันเป็น general way ในการบอกคอมไพเลอร์ว่าไม่มี dependencies ระหว่าง loop iterations:

```c++
#pragma GCC ivdep
for (int i = 0; i < n; i++)
    // ...
```

**Alignment.** คอมไพเลอร์ยังไม่รู้อะไรเกี่ยวกับ alignment ของ arrays เหล่านี้ และต้องเพียงประมวลผล elements บางส่วนที่ต้น arrays ก่อนเริ่ม vectorized section หรือ potentially lost some performance ด้วยการใช้ [unaligned memory accesses](../moving)

เพื่อช่วยคอมไพเลอร์ eliminate corner case นี้ เราสามารถใช้ specifier `alignas` บน static arrays และฟังก์ชัน `std::assume_aligned` เพื่อ mark pointers aligned

**Checking if vectorization happened.** ในทั้งสองกรณี มีประโยชน์ที่จะ check ว่าคอมไพเลอร์ vectorized loop ตามที่คุณต้องการหรือไม่ คุณสามารถ [compiling it to assembly](/hpc/compilation/stages) และดู blocks สำหรับ instructions ที่ขึ้นต้นด้วย "v" หรือเพิ่ม compiler flag `-fopt-info-vec-optimized` เพื่อให้คอมไพเลอร์ระบุว่า auto-vectorization เกิดที่ใดและใช้ SIMD width เท่าใด หาก swap `optimized` เป็น `missed` หรือ `all` คุณอาจได้ reasoning บางส่วนว่าทำไมจึงไม่เกิดที่อื่น

มี [หลายวิธี](https://software.intel.com/sites/default/files/m/4/8/8/2/a/31848-CompilerAutovectorizationGuide.pdf) ในการบอกคอมไพเลอร์ว่าเราหมายถึงอะไร แต่ใน cases ที่ complex โดยเฉพาะ — เช่นเมื่อมี branches หรือ function calls มากภายใน loop — มันง่ายกว่าที่จะลงหนึ่ง abstraction level และ vectorize ด้วยตนเอง

### SPMD

มี neat compromise ระหว่าง auto-vectorization และการ manual use ของ SIMD intrinsics: "single program, multiple data" (SPMD) นี่คือ computation model ที่ programmer เขียนสิ่งที่ดูเหมือน regular serial program แต่จริง ๆ execute ใน parallel บนฮาร์ดแวร์

pr Programming experience โดยทั่วไปเหมือนเดิม และยังมี fundamental limitation ว่าการคำนวณต้องเป็น data-parallel แต่ SPMD ensures ว่า vectorization จะเกิด registry ของคอมไพเลอร์และ target CPU architecture มันยังอนุญาตให้ computation ถูก parallelized โดยอัตโนมัติข้าม multiple cores และในบาง cases แม้ offload ไปยัง parallel hardware ประเภทอื่น

มี support สำหรับ SPMD ในบาง modern languages ([Julia](https://docs.julialang.org/en/v1/base/base/#Base.SimdLoop.@simd)), multiprocessing APIs ([OpenMP](https://www.openmp.org/spec-html/5.0/openmpsu42.html)) และ specialized compilers (Intel [ISPC](https://ispc.github.io/)) แต่เห็นความสำเร็จมากที่สุดในบริบท GPU programming ซึ่งทั้ง problems และ hardware massively parallel

เราจะ cover computation model นี้ใน depth มากขึ้นใน Part 2

<!-- This approach is especially popular with [game developers](https://twitter.com/pbrubaker/status/1537041398037303296) because they need to support many platforms and have reliable performance, and also because it resembles the way graphics programming is done. -->

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Auto-Vectorization and SPMD](https://en.algorithmica.org/hpc/simd/auto-vectorization) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/simd/auto-vectorization.md
