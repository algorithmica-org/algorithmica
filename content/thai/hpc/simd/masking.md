---
title: Masking and Blending
weight: 4
---

หนึ่งในความท้าทายที่ใหญ่ของ SIMD programming คือตัวเลือกสำหรับ control flow มีจำกัดมาก — เพราะ operations ที่คุณ apply ให้ vector เหมือนกันสำหรับทุก elements

สิ่งนี้ทำให้ problems ที่มัก trivially resolved ด้วย `if` หรือ branching ประเภทอื่น ยากขึ้นมาก ด้วย SIMD พวกมันต้องถูกจัดการด้วย [branchless programming](/hpc/pipelining/branchless) techniques ต่าง ๆ ซึ่งไม่ always straightforward ที่จะ apply

### Masking

วิธีหลักที่ทำให้ computation branchless คือ *predication* — คำนวณ results ของทั้ง branches แล้วใช้ arithmetic trick บางอย่างหรือ special "conditional move" instruction:

```c++
for (int i = 0; i < N; i++)
    a[i] = rand() % 100;

int s = 0;

// branch:
for (int i = 0; i < N; i++)
    if (a[i] < 50)
        s += a[i];

// no branch:
for (int i = 0; i < N; i++)
    s += (a[i] < 50) * a[i];

// also no branch:
for (int i = 0; i < N; i++)
    s += (a[i] < 50 ? a[i] : 0);
```

เพื่อ vectorize loop นี้เราต้องการสอง instructions ใหม่:

- `_mm256_cmpgt_epi32` ซึ่ง compare integers ในสอง vectors และผลิต mask ของ all ones หาก first element มากกว่า second และ mask ของ full zeros มิฉะนั้น
- `_mm256_blendv_epi8` ซึ่ง blends (combines) values ของสอง vectors ตาม provided mask

โดย masking และ blending elements ของ vector เพื่อให้เฉพาะ selected subset เท่านั้นที่ affected โดย computation เราสามารถทำ predication ในลักษณะคล้าย conditional move:

```c++
const reg c = _mm256_set1_epi32(49);
const reg z = _mm256_setzero_si256();
reg s = _mm256_setzero_si256();

for (int i = 0; i < N; i += 8) {
    reg x = _mm256_load_si256( (reg*) &a[i] );
    reg mask = _mm256_cmpgt_epi32(x, c);
    x = _mm256_blendv_epi8(x, z, mask);
    s = _mm256_add_epi32(s, x);
}
```

(Minor details เช่น [horizontal summation และ accounting สำหรับ remainder ของ array](../reduction) ถูก omit เพื่อ brevity)

นี่คือวิธีที่ predication ส่วนใหญ่ทำใน SIMD แต่ไม่ always most optimal approach เราสามารถใช้ fact ว่าหนึ่งใน blended values เป็น zero และใช้ bitwise `and` กับ mask แทน blending:

```c++
const reg c = _mm256_set1_epi32(50);
reg s = _mm256_setzero_si256();

for (int i = 0; i < N; i += 8) {
    reg x = _mm256_load_si256( (reg*) &a[i] );
    reg mask = _mm256_cmpgt_epi32(c, x);
    x = _mm256_and_si256(x, mask);
    s = _mm256_add_epi32(s, x);
}
```

Loop นี้ทำงานเร็วกว่านิดหน่อยเพราะบน CPU นี้ vector `and` ใช้หนึ่ง cycle น้อยกว่า `blend`

ยังมี instructions อื่น ๆ อีกมากที่รองรับ masks เป็น inputs โดยเฉพาะ:

- Intrinsic `_mm256_blend_epi32` เป็น `blend` ที่รับ 8-bit integer mask แทน vector (ซึ่งเป็นเหตุผลที่ไม่มี `v` ท้าย)
- Intrinsics `_mm256_maskload_epi32` และ `_mm256_maskstore_epi32` ที่ load/store SIMD block จาก memory และ `and` กับ mask ในครั้งเดียว

เรายังใช้ predication กับ built-in vector types:

```c++
vec *v = (vec*) a;
vec s = {};

for (int i = 0; i < N / 8; i++)
    s += (v[i] < 50 ? v[i] : 0);
```

ทุก versions นี้ทำงานประมาณ 13 GFLOPS เพราะตัวอย่างนี้ง่ายมากจนคอมไพเลอร์ vectorize loop เองได้ทั้งหมด เราจะ move ไป examples ที่ซับซ้อนกว่าที่ auto-vectorize ไม่ได้

### Searching

ในตัวอย่างถัดไปเราต้อง find specific value ใน array และ return position (aka `std::find`):

```c++
const int N = (1<<12);
int a[N];

int find(int x) {
    for (int i = 0; i < N; i++)
        if (a[i] == x)
            return i;
    return -1;
}
```

เพื่อ benchmark ฟังก์ชัน `find` เรา fill array ด้วย numbers จาก $0$ ถึง $(N - 1)$ แล้ว repeatedly search หา random element:

```c++
for (int i = 0; i < N; i++)
    a[i] = i;

for (int t = 0; t < K; t++)
    checksum ^= find(rand() % N);
```

Scalar version ให้ ~4 GFLOPS ของประสิทธิภาพ ตัวเลขนี้รวม elements ที่เราไม่ต้อง process ดังนั้นหารตัวเลขนี้ด้วยสองในหัว (expected fraction ของ elements ที่เราต้องตรวจ)

เพื่อ vectorize เราต้อง compare vector ของ elements กับ searched value เพื่อ equality ผลิต mask แล้ว somehow check ว่า mask เป็น zero หรือไม่ หากไม่ใช่ needed element อยู่ที่ไหนสักแห่งใน block 8 นี้

เพื่อ check ว่า mask เป็น zero เราสามารถใช้ intrinsic `_mm256_movemask_ps` ซึ่ง takes first bit ของแต่ละ 32-bit element ใน vector และผลิต 8-bit integer mask ออกจากพวกเขา เราสามารถ check ว่า mask nonzero — และหากเป็นยัง immediately get index ด้วย instruction `ctz`:

```c++
int find(int needle) {
    reg x = _mm256_set1_epi32(needle);

    for (int i = 0; i < N; i += 8) {
        reg y = _mm256_load_si256( (reg*) &a[i] );
        reg m = _mm256_cmpeq_epi32(x, y);
        int mask = _mm256_movemask_ps((__m256) m);
        if (mask != 0)
            return i + __builtin_ctz(mask);
    }

    return -1;
}
```

Version นี้ให้ ~20 GFLOPS หรือประมาณห้าเท่าเร็วกว่า scalar one มันใช้เพียง 3 instructions ใน hot loop:

```nasm
vpcmpeqd  ymm0, ymm1, YMMWORD PTR a[0+rdx*4]
vmovmskps eax, ymm0
test      eax, eax
je        loop
```

Checking if a vector is zero เป็น common operation และมี operation คล้าย `test` ใน SIMD ที่เราสามารถใช้:

```c++
int find(int needle) {
    reg x = _mm256_set1_epi32(needle);

    for (int i = 0; i < N; i += 8) {
        reg y = _mm256_load_si256( (reg*) &a[i] );
        reg m = _mm256_cmpeq_epi32(x, y);
        if (!_mm256_testz_si256(m, m)) {
            int mask = _mm256_movemask_ps((__m256) m);
            return i + __builtin_ctz(mask);
        }
    }

    return -1;
}
```

เรายังใช้ `movemask` เพื่อทำ `ctz` ต่อ แต่ hot loop ตอนนี้สั้นลงหนึ่ง instruction:

```nasm
vpcmpeqd ymm0, ymm1, YMMWORD PTR a[0+rdx*4]
vptest   ymm0, ymm0
je       loop
```

สิ่งนี้ไม่ improve performance มากเพราะทั้ง `vptest` และ `vmovmskps` มี throughput หนึ่งและจะ bottleneck computation ไม่ว่าเราทำอะไรอย่างอื่นใน loop

เพื่อ workaround limitation นี้ เราสามารถ iterate ใน blocks ของ 16 elements และ combine results ของ independent comparisons ของสอง 256-bit AVX2 registers ด้วย bitwise `or`:

```c++
int find(int needle) {
    reg x = _mm256_set1_epi32(needle);

    for (int i = 0; i < N; i += 16) {
        reg y1 = _mm256_load_si256( (reg*) &a[i] );
        reg y2 = _mm256_load_si256( (reg*) &a[i + 8] );
        reg m1 = _mm256_cmpeq_epi32(x, y1);
        reg m2 = _mm256_cmpeq_epi32(x, y2);
        reg m = _mm256_or_si256(m1, m2);
        if (!_mm256_testz_si256(m, m)) {
            int mask = (_mm256_movemask_ps((__m256) m2) << 8)
                     +  _mm256_movemask_ps((__m256) m1);
            return i + __builtin_ctz(mask);
        }
    }

    return -1;
}
```

เมื่อ obstacle นี้ถูก remove performance ตอนนี้ peak ที่ ~34 GFLOPS แต่ทำไมไม่ใช่ 40? ควรเร็วเป็นสองเท่าใช่ไหม?

นี่คือวิธีที่หนึ่ง iteration ของ loop ดูใน assembly:

```nasm
vpcmpeqd ymm2, ymm1, YMMWORD PTR a[0+rdx*4]
vpcmpeqd ymm3, ymm1, YMMWORD PTR a[32+rdx*4]
vpor     ymm0, ymm3, ymm2
vptest   ymm0, ymm0
je       loop
```

ทุก iteration เราต้อง execute 5 instructions แม้ throughputs ของ relevant execution ports ทั้งหมดอนุญาตให้ทำในหนึ่ง cycle โดยเฉลี่ย แต่เราไม่สามารถทำเพราะ decode width ของ CPU นี้ (Zen 2) คือ 4 ดังนั้น performance ถูกจำกัดด้วย ⅘ ของสิ่งที่มันอาจเป็น

<!--

To process the CPU (Zen 2) can only process 4. Here is the relevant part of the [llvm-mca report](/hpc/profiling/mca):

vpcmpeqd 013
vpcmpeqd 013
vpor 0123
vptest 2

[7]    [8]    [9]    [10]   Instructions:
0.46   0.09    -     0.45   vpcmpeqd	ymm2, ymm1, ymmword ptr [4*rdx + a]
0.40   0.09   0.22   0.29   vpcmpeqd	ymm3, ymm1, ymmword ptr [4*rdx + a+32]
0.34   0.11   0.08   0.47   vpor	ymm0, ymm3, ymm2
 -     1.00   1.00    -     vptest	ymm0, ymm0

-->

To mitigate นี่เราสามารถอีกครั้ง double จำนวน SIMD blocks ที่เราประมวลผลในแต่ละ iteration:

```c++
unsigned get_mask(reg m) {
    return _mm256_movemask_ps((__m256) m);
}

reg cmp(reg x, int *p) {
    reg y = _mm256_load_si256( (reg*) p );
    return _mm256_cmpeq_epi32(x, y);
}

int find(int needle) {
    reg x = _mm256_set1_epi32(needle);

    for (int i = 0; i < N; i += 32) {
        reg m1 = cmp(x, &a[i]);
        reg m2 = cmp(x, &a[i + 8]);
        reg m3 = cmp(x, &a[i + 16]);
        reg m4 = cmp(x, &a[i + 24]);
        reg m12 = _mm256_or_si256(m1, m2);
        reg m34 = _mm256_or_si256(m3, m4);
        reg m = _mm256_or_si256(m12, m34);
        if (!_mm256_testz_si256(m, m)) {
            unsigned mask = (get_mask(m4) << 24)
                          + (get_mask(m3) << 16)
                          + (get_mask(m2) << 8)
                          +  get_mask(m1);
            return i + __builtin_ctz(mask);
        }
    }

    return -1;
}
```

ตอนนี้มันแสดง throughput 43 GFLOPS — หรือประมาณ 10x เร็วกว่ original scalar implementation

Extending ไป 64 values ต่อ cycle ไม่ช่วย: small arrays suffer จาก overhead ของ all additional `movemask`-s เมื่อเรา hit condition และ larger arrays ถูก [memory bandwidth](/hpc/cpu-cache/bandwidth) bottleneck อยู่แล้ว

### Counting Values

เป็น final exercise ลอง find count ของ value ใน array แทนเพียง first occurrence:

```c++
int count(int x) {
    int cnt = 0;
    for (int i = 0; i < N; i++)
        cnt += (a[i] == x);
    return cnt;
}
```

เพื่อ vectorize เราเพียงต้อง convert comparison mask เป็น either one หรือ zero ต่อ element และคำนวณ sum:

```c++
const reg ones = _mm256_set1_epi32(1);

int count(int needle) {
    reg x = _mm256_set1_epi32(needle);
    reg s = _mm256_setzero_si256();

    for (int i = 0; i < N; i += 8) {
        reg y = _mm256_load_si256( (reg*) &a[i] );
        reg m = _mm256_cmpeq_epi32(x, y);
        m = _mm256_and_si256(m, ones);
        s = _mm256_add_epi32(s, m);
    }

    return hsum(s);
}
```

ทั้งสอง implementations ให้ ~15 GFLOPS: คอมไพเลอร์สามารถ vectorize อันแรกเองได้ทั้งหมด

แต่ trick ที่คอมไพเลอร์หาไม่ได้คือสังเกตว่า mask ของ all ones เป็น [minus one](/hpc/arithmetic/integer) เมื่อ reinterpret เป็น integer ดังนั้นเราสามารถ skip and-the-lowest-bit part และใช้ mask เอง แล้วเพียง negate final result:

```c++
int count(int needle) {
    reg x = _mm256_set1_epi32(needle);
    reg s = _mm256_setzero_si256();

    for (int i = 0; i < N; i += 8) {
        reg y = _mm256_load_si256( (reg*) &a[i] );
        reg m = _mm256_cmpeq_epi32(x, y);
        s = _mm256_add_epi32(s, m);
    }

    return -hsum(s);
}
```

สิ่งนี้ไม่ improve performance ใน architecture นี้เพราะ throughput จริง ๆ ถูก [memory bandwidth] bottlenecked โดย updating `s`: มี dependency บน previous iteration ดังนั้น loop ไม่สามารถ proceed เร็วกว่า one iteration ต่อ CPU cycle เราสามารถใช้ [instruction-level parallelism](../reduction#instruction-level-parallelism) หาก split accumulator เป็นสอง:

```c++
int count(int needle) {
    reg x = _mm256_set1_epi32(needle);
    reg s1 = _mm256_setzero_si256();
    reg s2 = _mm256_setzero_si256();

    for (int i = 0; i < N; i += 16) {
        reg y1 = _mm256_load_si256( (reg*) &a[i] );
        reg y2 = _mm256_load_si256( (reg*) &a[i + 8] );
        reg m1 = _mm256_cmpeq_epi32(x, y1);
        reg m2 = _mm256_cmpeq_epi32(x, y2);
        s1 = _mm256_add_epi32(s1, m1);
        s2 = _mm256_add_epi32(s2, m2);
    }

    s1 = _mm256_add_epi32(s1, s2);

    return -hsum(s1);
}
```

ตอนนี้มันให้ ~22 GFLOPS ของประสิทธิภาพ ซึ่งสูงที่สุดเท่าที่จะทำได้

เมื่อ adapting โค้ดนี้สำหรับ shorter data types โปรดจำไว้ว่า accumulator อาจ overflow เพื่อ workaround เพิ่มอีก accumulator ของ larger size และ regularly stop loop เพื่อ add values ใน local accumulator ให้มัน แล้ว reset local accumulator ตัวอย่างเช่นสำหรับ 8-bit integers สิ่งนี้หมายถึงสร้างอีก inner loop ที่ทำ $\lfloor \frac{256-1}{8} \rfloor = 15$ iterations

<!-- TODO: 8-bit example -->
<!-- TODO: ILP first, -1 second -->

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Masking and Blending](https://en.algorithmica.org/hpc/simd/masking) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/simd/masking.md
