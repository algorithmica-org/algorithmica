---
title: Intrinsics and Vector Types
aliases: [/hpc/simd/x86-simd]
weight: 1
---

วิธีที่ low-level ที่สุดในการใช้ SIMD คือใช้ assembly vector instructions โดยตรง — พวกมันไม่ต่างจาก scalar equivalents เลย — แต่เราจะไม่ทำแบบนั้น แทนเราจะใช้ *intrinsic* functions ที่ map ไปยัง instructions เหล่านั้น ซึ่งมีใน modern C/C++ compilers

ในส่วนนี้เราจะกล่าว basics ของ syntax และในบทที่เหลือเราจะใช้อย่าง extensive เพื่อทำสิ่งที่น่าสนใจจริง ๆ

## Setup

เพื่อใช้ x86 intrinsics เราต้องทำ groundwork เล็กน้อย

ก่อนอื่นเราต้อง determine ว่าฮาร์ดแวร์รองรับ extensions ใด บน Linux คุณเรียก `cat /proc/cpuinfo` และบน platforms อื่นคุณควรไปที่ [WikiChip](https://en.wikichip.org/wiki/WikiChip) และค้นหาด้วยชื่อ CPU ในทั้งสองกรณีควรมี `flags` section ที่ lists codes ของ vector extensions ทั้งหมดที่รองรับ

ยังมี special [CPUID](https://en.wikipedia.org/wiki/CPUID) assembly instruction ที่ช่วย query ข้อมูลต่าง ๆ เกี่ยวกับ CPU รวมถึงการรองรับ vector extensions เฉพาะ มันใช้หลักเพื่อ get ข้อมูลเช่นนี้ที่ runtime และหลีกเลี่ยงการแจกจ่าย binary แยกสำหรับแต่ละ microarchitecture ข้อมูลออกถูกรวมแน่นในรูป feature masks ดังนั้นคอมไพเลอร์มี built-in methods เพื่อทำให้เข้าใจได้ นี่คือตัวอย่าง:

```c++
#include <iostream>
using namespace std;

int main() {
    cout << __builtin_cpu_supports("sse") << endl;
    cout << __builtin_cpu_supports("sse2") << endl;
    cout << __builtin_cpu_supports("avx") << endl;
    cout << __builtin_cpu_supports("avx2") << endl;
    cout << __builtin_cpu_supports("avx512f") << endl;

    return 0;
}
```

ประการที่สองเราต้อง include header file ที่มี subset ของ intrinsics ที่ต้องการ คล้ายกับ `<bits/stdc++.h>` ใน GCC มี header `<x86intrin.h>` ที่มีทั้งหมด ดังนั้นเราจะใช้มัน

และสุดท้ายเราต้อง [tell the compiler](/hpc/compilation/flags) ว่า target CPU รองรับ extensions เหล่านี้จริง ๆ สิ่งนี้ทำได้หรือกับ `#pragma GCC target(...)` [เช่นก่อนหน้า](../) หรือกับ flag `-march=...` ใน compiler options หากคอมไพล์และรันโค้ดบนเครื่องเดียวกัน คุณตั้ง `-march=native` เพื่อ auto-detect microarchitecture

ใน code examples ทั้งหมดถัดไป สมมติว่าเริ่มด้วยบรรทัดเหล่านี้:

```c++
#pragma GCC target("avx2")
#pragma GCC optimize("O3")

#include <x86intrin.h>
#include <bits/stdc++.h>

using namespace std;
```

เราจะโฟกัส AVX2 และ SIMD extensions ก่อนหน้าในบทนี้ ซึ่งควร available บน 95% ของ desktop และ server computers ทั้งหมด แม้ general principles transfer ไปยัง AVX512, Arm Neon และ SIMD architectures อื่นได้ดีเช่นกัน

### SIMD Registers

ความแตกต่างที่โดดเด่นที่สุดระหว่าง SIMD extensions คือการรองรับ wider registers:

- SSE (1999) เพิ่ม 16 128-bit registers เรียกว่า `xmm0` ผ่าน `xmm15`
- AVX (2011) เพิ่ม 16 256-bit registers เรียกว่า `ymm0` ผ่าน `ymm15`
- AVX512 (2017) เพิ่ม[^mask] 16 512-bit registers เรียกว่า `zmm0` ผ่าน `zmm15`

[^mask]: AVX512 ยังเพิ่ม 8 so-called *mask registers* ชื่อ `k0` ผ่าน `k7` ซึ่งใช้สำหรับ masking และ blending data เราจะไม่ cover พวกเขาและส่วนใหญ่ใช้ AVX2 และ standards ก่อนหน้า

ตาม naming และ fact ที่ 512 bits ครอบคลุมเต็ม cache line แล้ว x86 designers ไม่วางแผนเพิ่ม wider registers เร็ว ๆ นี้

C/C++ compilers implement special *vector types* ที่ refer ถึง data ที่เก็บใน registers เหล่านี้:

- types 128-bit `__m128`, `__m128d` และ `__m128i` สำหรับ single-precision floating-point, double-precision floating-point และ integer data ต่างกันตามลำดับ
- 256-bit `__m256`, `__m256d`, `__m256i`
- 512-bit `__m512`, `__m512d`, `__m512i`

Registers เองสามารถถือ data หลาย kinds: types เหล่านี้ใช้เพียง type checking คุณแปลง vector variable ไป another vector type เหมือน normally convert types อื่นได้ และไม่ cost อะไร

### SIMD Intrinsics

*Intrinsics* เพียง C-style functions ที่ทำบางสิ่งกับ vector data types เหล่านี้ โดยปกติโดย simply calling associated assembly instruction

ตัวอย่างเช่นนี่คือ cycle ที่บวกสอง arrays ของ 64-bit floating-point numbers ด้วย AVX intrinsics:

```c++
double a[100], b[100], c[100];

// iterate in blocks of 4,
// because that's how many doubles can fit into a 256-bit register
for (int i = 0; i < 100; i += 4) {
    // load two 256-bit segments into registers
    __m256d x = _mm256_loadu_pd(&a[i]);
    __m256d y = _mm256_loadu_pd(&b[i]);

    // add 4+4 64-bit numbers together
    __m256d z = _mm256_add_pd(x, y);

    // write the 256-bit result into memory, starting with c[i]
    _mm256_storeu_pd(&c[i], z);
}
```

ความท้าทายหลักของการใช้ SIMD คือการได้ data เข้าสู่ contiguous fixed-sized blocks ที่ suitable สำหรับ loading เข้ registers ในโค้ดข้างบน โดยทั่วไปเราอาจมีปัญหาหากลength ของ array ไม่ divisible ด้วย block size มีสอง common solutions:

1. เราสามารถ "overshoot" โดย iterate last incomplete segment อย่างใดอย่างหนึ่ง เพื่อแน่ใจว่าไม่ segfault โดยพยายาม read หรือ write memory region ที่เราไม่ own เราต้อง pad arrays เป็น nearest block size (โดยทั่วไปมี "neutral" element เช่น zero)
2. ทำหนึ่ง iteration น้อยกว่าและเขียน little loop ท้ายที่คำนวณ remainder ปกติ (with scalar operations)

Humans prefer #1 เพราะ simpler และ results ใน less code และ compilers prefer #2 เพราะจริง ๆ ไม่มี another legal option

### Instruction References

Most SIMD intrinsics follow naming convention คล้าย `_mm<size>_<action>_<type>` และ correspond ถึง single analogously named assembly instruction พวกเขา relatively self-explanatory หลังคุ้นกับ assembly naming conventions แม้บางครั้ง seem ว่า names ถูก generated โดย cats walking on keyboards (explain this: [punpcklqdq](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html#ig_expand=3037,3009,4870,4870,4872,4875,833,879,874,849,848,6715,4845,6046,3853,288,6570,6527,6527,90,7307,6385,5993,2692,6946,6949,5456,6938,5456,1021,3007,514,518,4875,7253,7183,3892,5135,5260,5259,6385,3915,4027,3873,7401&techs=AVX,AVX2&text=punpcklqdq))

นี่คืออีกสองสาม examples เพื่อให้ gist:

- `_mm_add_epi16`: บวกสอง 128-bit vectors ของ 16-bit *extended packed integers* หรือกล่าวง่าย ๆ `short`s
- `_mm256_acos_pd`: คำนวณ elementwise $\arccos$ สำหรับ 4 *packed doubles*
- `_mm256_broadcast_sd`: broadcast (copy) `double` จาก memory location ไปทุก 4 elements ของ result vector
- `_mm256_ceil_pd`: round up ทุก 4 `double`s เป็น nearest integer
- `_mm256_cmpeq_epi32`: compare 8+8 packed `int`s และ return mask ที่มี ones สำหรับ equal element pairs
- `_mm256_blendv_ps`: pick elements จาก one of two vectors ตาม mask

ตามที่คุณเดา มี intrinsics จำนวน combinatorially ใหญ่ และนอกจากนี้บาง instructions ยังมี immediate values — ดังนั้น intrinsics ของพวกเขาต้องการ compile-time constant parameters ตัวอย่างเช่น floating-point comparison instruction [มี 32 different modifiers](https://stackoverflow.com/questions/16988199/how-to-choose-avx-compare-predicate-variants)

ด้วยเหตุผลบางอย่าง มี operations ที่ agnostic ต่อชนิดข้อมูลที่เก็บใน registers แต่ only take specific vector type (โดยทั่วไป 32-bit float) — คุณต้อง convert ไปและจากเพื่อใช้ intrinsic เพื่อ simplify examples ในบทนี้เราจะส่วนใหญ่ทำงานกับ 32-bit integers (`epi32`) ใน 256-bit AVX2 registers

Very helpful reference สำหรับ x86 SIMD intrinsics คือ [Intel Intrinsics Guide](https://software.intel.com/sites/landingpage/IntrinsicsGuide/) ซึ่งมี groupings โดย categories และ extensions, descriptions, pseudocode, associated assembly instructions และ latency และ throughput บน Intel microarchitectures คุณอาจต้องการ bookmark หน้านั้น

Intel reference มีประโยชน์เมื่อรู้ว่า instruction เฉพาะมีอยู่และเพียงต้องการดู name หรือ performance info เมื่อไม่รู้ว่ามีหรือไม่ [cheat sheet](https://db.in.tum.de/~finis/x86%20intrinsics%20cheat%20sheet%20v1.0.pdf) อาจทำงานได้ดีกว่า

**Instruction selection.** สังเกตว่าคอมไพเลอร์ไม่ necessarily pick exact instruction ที่คุณระบุ คล้าย scalar `c = a + b` ที่เร [discussed before](/hpc/analyzing-performance/assembly) ยังมี fused vector addition instruction ดังนั้นแทนใช้ 2+1+1=4 instructions ต่อ loop cycle คอมไพเลอร์ [rewrites the code above](https://godbolt.org/z/dMz8E5Ye8) ด้วย blocks ของ 3 instructions แบบนี้:

```nasm
vmovapd ymm1, YMMWORD PTR a[rax]
vaddpd  ymm0, ymm1, YMMWORD PTR b[rax]
vmovapd YMMWORD PTR c[rax], ymm0
```

บางครั้ง แม้ค่อนข้าง rare, compiler interference ทำให้ things แย่ลง ดังนั้น always good idea ที่จะ [check the assembly](/hpc/compilation/stages) และ look ใกล้คำ emitted vector instructions (โดยทั่วไปขึ้นต้นด้วย "v")

นอกจากนี้บาง intrinsics ไม่ map ไป single instruction แต่ short sequence ของพวกเขาเป็น convenient shortcut: [broadcasts and extracts](/hpc/simd/moving#register-aliasing) เป็น notable example

<!--

For example, the group of `extract` intrinsics that are used to get individual elements out of vectors: e g., `_mm256_extract_epi32(x, 0)` returns the first element out of 8-integer vector. t is quite slow (~5 cycles) to move data between "normal" and SIMD registers in general.

-->

### GCC Vector Extensions

หากคุณรู้สึกว่า C intrinsics design แย่ คุณไม่ได้อยู่คนเดียว ฉันใช้เวลาหลายร้อยชั่วโมงเขียน SIMD code และอ่าน Intel Intrinsics Guide และยังจำไม่ได้ว่าต้องพิมพ์ `_mm256` หรือ `__m256`

Intrinsics ไม่เพียงยากใช้ แต่ยัง neither portable nor maintainable ใน good software คุณไม่ต้องการ maintain procedures ต่างกันสำหรับทุก CPU: คุณต้องการ implement เพียงครั้งเดียวใน architecture-agnostic way

วันหนึ่ง compiler engineers จาก GNU Project คิดแบบเดียวกันและ develop วิธี define vector types ของคุณเองที่รู้สึกเหมือน arrays กับ operators overloaded เพื่อ match relevant instructions

ใน GCC นี่คือวิธี define vector ของ 8 integers packed ลง 256-bit (32-byte) register:

```c++
typedef int v8si __attribute__ (( vector_size(32) ));
// type ^   ^ typename          size in bytes ^ 
```

โชคร้าย นี่ไม่ใช่ part ของ C หรือ C++ standard ดังนั้น compilers ต่าง ๆ ใช้ syntax ต่างกัน

มี somewhat naming convention คือรวม size และ type ของ elements ในชื่อของ type: ในตัวอย่างข้างบนเรา define "vector of 8 signed integers" แต่คุณอาจเลือกชื่อใดก็ได้เช่น `vec`, `reg` หรืออะไรก็ได้ สิ่งเดียวที่ไม่ควรทำคือตั้งชื่อ `vector` เพราะ confusion มากเทียบ `std::vector`

ข้อได้เปรียบหลักของการใช้ types เหล่านี้คือสำหรับหลาย operations คุณสามารถใช้ normal C++ operators แทนการ lookup relevant intrinsic

```c++
v4si a = {1, 2, 3, 5};
v4si b = {8, 13, 21, 34};

v4si c = a + b;

for (int i = 0; i < 4; i++)
    printf("%d\n", c[i]);

c *= 2; // multiply by scalar

for (int i = 0; i < 4; i++)
    printf("%d\n", c[i]);
```

ด้วย vector types เราสามารถ greatly simplify "a + b" loop ที่เรา implement ด้วย intrinsics ก่อน:

```c++
typedef double v4d __attribute__ (( vector_size(32) ));
v4d a[100/4], b[100/4], c[100/4];

for (int i = 0; i < 100/4; i++)
    c[i] = a[i] + b[i];
```

ตามที่เห็น vector extensions สะอาดกว่าเมื่อเทียบกับ nightmare ที่เรามีกับ intrinsic functions ข้อเสียคือมีบางสิ่งที่เราอาจต้องการทำ แต่ express ด้วย native C++ constructs ไม่ได้ ดังนั้นเรายังต้องการ intrinsics สำหรับพวกเขา โชคดี นี่ไม่ใช่ exclusive choice เพราะ vector types support zero-cost conversion ไป `_mm` types และกลับ:

```c++
v8f x;
int mask = _mm256_movemask_ps((__m256) x)
```

ยังมี third-party libraries มากสำหรับภาษาต่าง ๆ ที่ให้ capability คล้ายในการเขียน portable SIMD code และ implement บางส่วนและโดยทั่วไปใช้สะดวกกว่า both intrinsics และ built-in vector types Notable examples สำหรับ C++ คือ [Highway](https://github.com/google/highway), [Expressive Vector Engine](https://github.com/jfalcou/eve), [Vector Class Library](https://github.com/vectorclass/version2) และ [xsimd](https://github.com/xtensor-stack/xsimd)

การใช้ well-established SIMD library แนะนำเพราะ greatly improves developer experience ในหนังสือเล่มนี้ อย่างไรก็ตามเราจะพยายามรักษาใกล้ hardware และส่วนใหญ่ใช้ intrinsics โดยตรง บางครั้งสลับไป vector extensions เพื่อ simplicity เมื่อทำได้

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Intrinsics and Vector Types](https://en.algorithmica.org/hpc/simd/intrinsics) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/simd/intrinsics.md
