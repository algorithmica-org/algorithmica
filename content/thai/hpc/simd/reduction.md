---
title: Reductions
weight: 3
---

*Reduction* (หรือรู้จักใน *folding* ใน functional programming) คือการดำเนินการคำนวณ value ของ associative และ commutative operation (เช่น $(a \circ b) \circ c = a \circ (b \circ c)$ และ $a \circ b = b \circ a$) ภายใต้ range ของ arbitrary elements

ตัวอย่างง่ายที่สุดของ reduction คือการคำนวณผลรวมของ array:

```c++
int sum(int *a, int n) {
    int s = 0;
    for (int i = 0; i < n; i++)
        s += a[i];
    return s;
}
```

แนวทาง naive ไม่ straightforward ที่จะ vectorize เพราะ state ของ loop (sum $s$ บน current prefix) ขึ้นกับ previous iteration วิธี overcome คือ split single scalar accumulator $s$ เป็น 8 แยกกัน เพื่อให้ $s_i$ จะ contain sum ของทุก 8th element ของ original array โดย shift ด้วย $i$:

$$
s_i = \sum_{j=0}^{n / 8} a_{8 \cdot j + i }
$$

หากเรา store 8 accumulators เหล่านี้ใน single 256-bit vector เราสามารถ update ทั้งหมดพร้อมกันโดย adding consecutive 8-element segments ของ array ด้วย [vector extensions](../x86-simd) สิ่งนี้ straightforward:

```c++
int sum_simd(v8si *a, int n) {
    //       ^ you can just cast a pointer normally, like with any other pointer type
    v8si s = {0};

    for (int i = 0; i < n / 8; i++)
        s += a[i];
    
    int res = 0;
    
    // sum 8 accumulators into one
    for (int i = 0; i < 8; i++)
        res += s[i];

    // add the remainder of a
    for (int i = n / 8 * 8; i < n; i++)
        res += a[i];
        
    return res;
}
```

คุณใช้แนวทางนี้สำหรับ reductions อื่น เช่น หา minimum หรือ xor-sum ของ array

### Instruction-Level Parallelism

Implementation ของเร match สิ่งที่คอมไพเลอร์ผลิตโดยอัตโนมัติ แต่จริง ๆ suboptimal: เมื่อเราใช้เพียงหนึ่ง accumulator [เราต้องรอ](/hpc/pipelining/throughput) หนึ่ง cycle ระหว่าง loop iterations เพื่อ vector addition ให้ complete ขณะที่ [throughput](/hpc/pipelining/tables/) ของ corresponding instruction คือ 2 บน microarchitecture นี้

หากเราอีกครั้ง divide array ใน $B \geq 2$ parts และใช้ *separate* accumulator แต่ละ มันช่วย saturate throughput ของ vector addition และเพิ่ม performance เป็นสองเท่า:

```c++
const int B = 2; // how many vector accumulators to use

int sum_simd(v8si *a, int n) {
    v8si b[B] = {0};

    for (int i = 0; i + (B - 1) < n / 8; i += B)
        for (int j = 0; j < B; j++)
            b[j] += a[i + j];

    // sum all vector accumulators into one
    for (int i = 1; i < B; i++)
        b[0] += b[i];
    
    int s = 0;

    // sum 8 scalar accumulators into one
    for (int i = 0; i < 8; i++)
        s += b[0][i];

     // add the remainder of a
    for (int i = n / (8 * B) * (8 * B); i < n; i++)
        s += a[i];

    return s;
}
```

หากคุณมีมากกว่า 2 relevant execution ports คุณสามารถเพิ่ม constant `B` ตามนั้น แต่ $n$-fold performance increase จะใช้เฉพาะ arrays ที่ fit into L1 cache — [memory bandwidth](/hpc/cpu-cache/bandwidth) จะเป็น bottleneck สำหรับสิ่งที่ใหญ่กว่า

### Horizontal Summation

ส่วนที่เราบวก 8 accumulators ที่เก็บใน vector register เป็น single scalar เพื่อได้ total sum เรียกว่า "horizontal summation"

แม้ว่าการ extract และบวกทุก scalar หนึ่งต่อหนึ่งใช้เพียง constant number ของ cycles แต่มันคำนวณเร็วกว่าเล็กน้อยด้วย [special instruction](https://software.intel.com/sites/landingpage/IntrinsicsGuide/#techs=AVX,AVX2&text=_mm256_hadd_epi32&expand=2941) ที่บวก pairs ของ adjacent elements ใน register

เนื่องจากเป็น very specific operation มันทำได้เฉพาะด้วย SIMD intrinsics — แม้ว่าคอมไพเลอร์น่าจะ emits approximately same procedure สำหรับ scalar code อยู่แล้ว:

```c++
int hsum(__m256i x) {
    __m128i l = _mm256_extracti128_si256(x, 0);
    __m128i h = _mm256_extracti128_si256(x, 1);
    l = _mm_add_epi32(l, h);
    l = _mm_hadd_epi32(l, l);
    return _mm_extract_epi32(l, 0) + _mm_extract_epi32(l, 1);
}
```

มี [other similar instructions](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html#techs=AVX,AVX2&ig_expand=3037,3009,5135,4870,4870,4872,4875,833,879,874,849,848,6715,4845&text=horizontal) เช่น สำหรับ integer multiplication หรือ calculating absolute differences ระหว่าง adjacent elements (ใช้ใน image processing)

ยังมีหนึ่ง specific instruction `_mm_minpos_epu16` ที่คำนวณ horizontal minimum และ index ใน eight 16-bit integers นี่เป็น horizontal reduction เดียวที่ทำงานในครั้งเดียว: ทั้งหมดอื่นคำนวณในหลาย steps

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Reductions](https://en.algorithmica.org/hpc/simd/reduction) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

## ภาพประกอบต้นฉบับ

![](../img/hsum.png)

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/simd/reduction.md
