---
title: In-Register Shuffles
weight: 6
---

[Masking](../masking) ช่วยให้คุณ apply operations เฉพาะกับ subset ของ vector elements มันเป็น data manipulation technique ที่มีประสิทธิภาพและถูกใชบ่อย แต่ในหลายกรณีคุณต้องทำ operations ที่ advance กว่าที่เกี่ยวข้องกับ permuting values ภายใน vector register แทนการเพียง blending กับ vectors อื่น

ปัญหาคือการเพิ่ม instruction แยกสำหรับ shuffling element แต่ละ use case ในฮาร์ดแวร์เป็นไปไม่ได้ สิ่งที่เราทำได้คือเพิ่ม one general permutation instruction ที่รับ indices ของ permutation และผลิต indices เหล่านั้นโดยใช้ precomputed lookup tables

แนวคิดทั่วไปนี้อาจ abstract เกินไป ดังนั้นเราจะ jump ไป examples ทันที

### Shuffles and Popcount

*Population count* หรือรู้จัก *Hamming weight* คือจำนวนบิต `1` ใน binary string

มันเป็น operation ที่ถูกใชบ่อย ดังนั้น x86 จึงมี instruction แยกที่คำนวณ population count ของ word:

```c++
const int N = (1<<12);
int a[N];

int popcnt() {
    int res = 0;
    for (int i = 0; i < N; i++)
        res += __builtin_popcount(a[i]);
    return res;
}
```

มันยังรองรับ 64-bit integers ทำให้ total throughput เพิ่มขึ้นสองเท่า:

```c++
int popcnt_ll() {
    long long *b = (long long*) a;
    int res = 0;
    for (int i = 0; i < N / 2; i++)
        res += __builtin_popcountl(b[i]);
    return res;
}
```

มีเพียงสอง instructions ที่จำเป็นคือ load-fused popcount และ addition ทั้งสองมี throughput สูง ดังนั้นโค้ดประมวลผลประมาณ $8+8=16$ bytes ต่อ cycle เนื่องจากถูกจำกัดด้วย decode width 4 บน CPU นี้

instructions เหล่านี้ถูกเพิ่มใน x86 CPUs ประมาณปี 2008 พร้อม SSE4 เราจะ temporarily กลับเวลาไปก่อนที่ vectorization จะกลายเป็นเรื่อง และลอง implement popcount ด้วยวิธีอื่น

วิธี naive คือไปทีละบิตใน binary string:

```c++
__attribute__ (( optimize("no-tree-vectorize") ))
int popcnt() {
    int res = 0;
    for (int i = 0; i < N; i++)
        for (int l = 0; l < 32; l++)
            res += (a[i] >> l & 1);
    return res;
}
```

ตามที่คาด มันทำงานเร็วกว่า ⅛ byte ต่อ cycle เล็กน้อย — ประมาณ 0.2

เราสามารถลองประมวลผลเป็น bytes แทนรายบิตโดย [precomputing](/hpc/compilation/precalc) küçük 256-element *lookup table* ที่มี population counts ของ individual bytes แล้ว query มันขณะ iterate raw bytes ของ array:

```c++
struct Precalc {
    alignas(64) char counts[256];

    constexpr Precalc() : counts{} {
        for (int m = 0; m < 256; m++)
            for (int i = 0; i < 8; i++)
                counts[m] += (m >> i & 1);
    }
};

constexpr Precalc P;

int popcnt() {
    auto b = (unsigned char*) a; // careful: plain "char" is signed
    int res = 0;
    for (int i = 0; i < 4 * N; i++)
        res += P.counts[b[i]];
    return res;
}
```

ตอนนี้มันประมวลผลประมาณ 2 bytes ต่อ cycle เพิ่มขึ้นเป็น ~2.7 หากสลับไป 16-bit words (`unsigned short`)

วิธีแก้นี้ยังคงช้าเมื่อเทียบกับ `popcnt` instruction แต่ตอนนี้สามารถ vectorize ได้ แทนที่จะพยายาม speed it up ผ่าน [gather](/hpc/simd/moving#non-contiguous-load) instructions เราจะไปอีกแนวทาง: ทำให้ lookup table เล็กพอที่ fit inside register แล้วใช้ special [pshufb](https://software.intel.com/sites/landingpage/IntrinsicsGuide/#text=pshuf&techs=AVX,AVX2&expand=6331) instruction เพื่อ lookup values พร้อมกัน

Original `pshufb` ที่ introduce ใน 128-bit SSE3 รับสอง registers: lookup table ที่มี 16 byte values และ vector ของ 16 4-bit indices (0 ถึง 15) ซึ่งระบุว่า bytes ใดควร pick สำหรับแต่ละ position ใน 256-bit AVX2 แทน 32-byte lookup table ที่มี awkward 5-bit indices เรามี instruction ที่ independently ทำ shuffling operation เดียวกันเหนือสอง 128-bit lanes

ดังนั้นสำหรับ use case ของเรา เราสร้าง 16-byte lookup table ที่มี population counts สำหรับแต่ละ nibble (half-byte) ทำซ้ำสองครั้ง:

```c++
const reg lookup = _mm256_setr_epi8(
    /* 0 */ 0, /* 1 */ 1, /* 2 */ 1, /* 3 */ 2,
    /* 4 */ 1, /* 5 */ 2, /* 6 */ 2, /* 7 */ 3,
    /* 8 */ 1, /* 9 */ 2, /* a */ 2, /* b */ 3,
    /* c */ 2, /* d */ 3, /* e */ 3, /* f */ 4,

    /* 0 */ 0, /* 1 */ 1, /* 2 */ 1, /* 3 */ 2,
    /* 4 */ 1, /* 5 */ 2, /* 6 */ 2, /* 7 */ 3,
    /* 8 */ 1, /* 9 */ 2, /* a */ 2, /* b */ 3,
    /* c */ 2, /* d */ 3, /* e */ 3, /* f */ 4
);
```

ตอนนี้เพื่อคำนวณ population count ของ vector เรา split แต่ละ bytes เป็น lower และ higher nibbles แล้วใช้ lookup table นี้เพื่อ retrieve counts สิ่งเดียวที่เหลือคือบวกพวกมันอย่างระมัดระวัง:

```c++
const reg low_mask = _mm256_set1_epi8(0x0f);

int popcnt() {
    int k = 0;

    reg t = _mm256_setzero_si256();

    for (; k + 15 < N; k += 15) {
        reg s = _mm256_setzero_si256();
        
        for (int i = 0; i < 15; i += 8) {
            reg x = _mm256_load_si256( (reg*) &a[k + i] );
            
            reg l = _mm256_and_si256(x, low_mask);
            reg h = _mm256_and_si256(_mm256_srli_epi16(x, 4), low_mask);

            reg pl = _mm256_shuffle_epi8(lookup, l);
            reg ph = _mm256_shuffle_epi8(lookup, h);

            s = _mm256_add_epi8(s, pl);
            s = _mm256_add_epi8(s, ph);
        }

        t = _mm256_add_epi64(t, _mm256_sad_epu8(s, _mm256_setzero_si256()));
    }

    int res = hsum(t);

    while (k < N)
        res += __builtin_popcount(a[k++]);

    return res;
}
```

โค้ดนี้ประมวลผลประมาณ 30 bytes ต่อ cycle ในทางทฤษฎี inner loop สามารถทำ 32 แต่เราต้องหยุดมันทุก 15 iterations เพราะ 8-bit counters อาจ overflow

Instruction `pshufb` สำคัญมากในบาง SIMD algorithms จน [Wojciech Muła](http://0x80.pl/) — คนที่คิดอัลกอริทึมนี้ — นำมันเป็น [Twitter handle](https://twitter.com/pshufb) คุณสามารถคำนวณ population counts เร็วกว่านี้: ดู [GitHub repository](https://github.com/WojciechMula/sse-popcount) ที่มี different vectorized popcount implementations และ [recent paper](https://arxiv.org/pdf/1611.07612.pdf) ของเขาสำหรับคำอธิบายโดยละเอียดของ state-of-the-art

### Permutations and Lookup Tables

ตัวอย่างใหญ่สุดท้ายในบทนี้คือ `filter` มันเป็น data processing primitive ที่สำคัญมาก ซึ่งรับ array เป็น input และเขียนเพียง elements ที่ satisfy given predicate (ในลำดับเดิม)

ใน single-threaded scalar case มัน trivially implement โดยการรักษ counter ที่เพิ่มเมื่อเขียนแต่ละครั้ง:

```c++
int a[N], b[N];

int filter() {
    int k = 0;

    for (int i = 0; i < N; i++)
        if (a[i] < P)
            b[k++] = a[i];

    return k;
}
```

เพื่อ vectorize เราจะใช้ intrinsic `_mm256_permutevar8x32_epi32` มันรับ vector ของ values และ individually select พวกมันด้วย vector ของ indices แม้ชื่อ แต่ไม่ *permute* values แต่เพียง *copies* พวกมันเพื่อสร้าง vector ใหม่ duplicates ใน result อนุญาต

แนวคิดทั่วไปของอัลกอริทึมของเราคือ:

- คำนวณ predicate บน vector ของ data — ในกรณีนี้หมายถึงทำการ comparisons เพื่อได้ mask
- ใช้ instruction `movemask` เพื่อได้ scalar 8-bit mask
- ใช้ mask นี้เพื่อ index lookup table ที่ return permutation ย้าย elements ที่ satisfy predicate ไปต้น vector (ในลำดับเดิม)
- ใช้ intrinsic `_mm256_permutevar8x32_epi32` เพื่อ permute values
- เขียน whole permuted vector ลง buffer — อาจมี trailing garbage แต่ prefix ถูกต้อง
- คำนวณ population count ของ scalar mask และ move buffer pointer ไปจำนวนนั้น

ก่อนอื่นเราต้อง precompute permutations:

```c++
struct Precalc {
    alignas(64) int permutation[256][8];

    constexpr Precalc() : permutation{} {
        for (int m = 0; m < 256; m++) {
            int k = 0;
            for (int i = 0; i < 8; i++)
                if (m >> i & 1)
                    permutation[m][k++] = i;
        }
    }
};

constexpr Precalc T;
```

จากนั้นเราสามารถ implement อัลกอริทึมเอง:

```c++
const reg p = _mm256_set1_epi32(P);

int filter() {
    int k = 0;

    for (int i = 0; i < N; i += 8) {
        reg x = _mm256_load_si256( (reg*) &a[i] );
        
        reg m = _mm256_cmpgt_epi32(p, x);
        int mask = _mm256_movemask_ps((__m256) m);
        reg permutation = _mm256_load_si256( (reg*) &T.permutation[mask] );
        
        x = _mm256_permutevar8x32_epi32(x, permutation);
        _mm256_storeu_si256((reg*) &b[k], x);
        
        k += __builtin_popcount(mask);
    }

    return k;
}
```

Version ที่ vectorized ต้องใช้ความพยายามในการ implement แต่เร็วกว่า scalar version 6-7 เท่า (speedup น้อยกว่าเล็กน้อยสำหรับค่าต่ำหรือ à¸à¹à¸²à¸ªà¸¹à¸ ของ `P` เพราะ [branch กลายเป็น predictable](/hpc/pipelining/branching))

Performance ของ loop ยัง relatively ต่ำ — ใช้ 4 CPU cycles ต่อ iteration — เพราะบน CPU นี้ (Zen 2) `movemask`, `permute`, และ `store` มี throughput ต่ำ และทั้งหมดต้องผ่าน execution port เดียว (P2) บน x86 CPUs อื่นส่วนใหญ่คุณคาดว่าจะเร็วกว่า ~2 เท่า

Filtering ยังสามารถ implement เร็วกว่ามากบน AVX-512: มันมี special "[compress](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html#ig_expand=7395,7392,7269,4868,7269,7269,1820,1835,6385,5051,4909,4918,5051,7269,6423,7410,150,2138,1829,1944,3009,1029,7077,519,5183,4462,4490,1944,1395&text=_mm512_mask_compress_epi32)" instruction ที่รับ vector ของ data และ mask แล้วเขียน unmasked elements contiguously มันสร้างความแตกต่างมากใน algorithms ที่พึ่งพา filtering subroutines ต่าง ๆ เช่น quicksort

<!--

You can use either registers or fetch them from memory. There are some others that use immediates (compile-time constant too?)

_mm256_permute2x128_si256 — swaps lines
_mm256_slli_si256 srli
_mm256_permute_ps uses a mask

https://stackoverflow.com/questions/9795529/how-to-find-the-horizontal-maximum-in-a-256-bit-avx-vector Norbert P. and Peter Cordes 

_MM_SHUFFLE

https://stackoverflow.com/questions/37088449/macro-for-generating-immediates-for-avx-shuffle-intrinsics

-->

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [In-Register Shuffles](https://en.algorithmica.org/hpc/simd/shuffling) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

## ภาพประกอบต้นฉบับ

![](../img/filter.svg)

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/simd/shuffling.md
