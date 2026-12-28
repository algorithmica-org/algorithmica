---
title: Program Simulation
weight: 3
---

แนวทางสุดท้ายของ profiling (หรือกลุ่มของวิธี) คือไม่เก็บข้อมูลโดยรันโปรแกรมจริง แต่ analiz ว่าควรเกิดอะไรขึ้นโดย *simulating* ด้วยเครื่องมือพิเศษ

มี profiler ย่อย ๆ หลายประเภทที่ต่างกันใน aspect ของ computation ที่ถูก simulate ในบทความนี้เราจะโฟกัสที่ [caching](/hpc/cpu-cache) และ [branch prediction](/hpc/pipelining/branching) และใช้ [Cachegrind](https://valgrind.org/docs/manual/cg-manual.html) สำหรับเรื่องนั้น ซึ่งเป็น profiling-oriented part ของ [Valgrind](https://valgrind.org/) เครื่องมือที่เป็นที่ยอมรับสำหรับ memory leak detection และ memory debugging โดยทั่วไป

### Profiling with Cachegrind

Cachegrind โดยพื้นฐานตรวจ binary เพื่อหา "interesting" instructions — ที่ทำ memory reads / writes และ conditional / indirect jumps — แล้วแทนที่พวกมันด้วยโค้ดที่ simulate corresponding hardware operations ด้วย software data structures ดังนั้นไม่ต้อง access ซอร์สโค้ดและทำงานกับโปรแกรมที่คอมไพล์แล้วได้ และรันบนโปรแกรมใดก็ได้แบบนี้:

```bash
valgrind --tool=cachegrind --branch-sim=yes ./run
#       also simulate branch prediction ^   ^ any command, not necessarily one process
```

มัน instruments binaries ที่เกี่ยวข้องทั้งหมด รันพวกมัน และส่งออก summary คล้าย [perf stat](../events):

```
I   refs:      483,664,426
I1  misses:          1,858
LLi misses:          1,788
I1  miss rate:        0.00%
LLi miss rate:        0.00%

D   refs:      115,204,359  (88,016,970 rd   + 27,187,389 wr)
D1  misses:      9,722,664  ( 9,656,463 rd   +     66,201 wr)
LLd misses:         72,587  (     8,496 rd   +     64,091 wr)
D1  miss rate:         8.4% (      11.0%     +        0.2%  )
LLd miss rate:         0.1% (       0.0%     +        0.2%  )

LL refs:         9,724,522  ( 9,658,321 rd   +     66,201 wr)
LL misses:          74,375  (    10,284 rd   +     64,091 wr)
LL miss rate:          0.0% (       0.0%     +        0.2%  )

Branches:       90,575,071  (88,569,738 cond +  2,005,333 ind)
Mispredicts:    19,922,564  (19,921,919 cond +        645 ind)
Mispred rate:         22.0% (      22.5%     +        0.0%   )
```

เราให้ Cachegrind code ตัวอย่างเดียวกับ [ส่วนก่อนหน้า](../events): สร้าง array ของล้าน random integers เรียงลำดับ แล้วทำ ล้าน binary searches Cachegrind แสดงตัวเลขประมาณเดียวกับ perf ยกเว้นตัวเลขที่ perf วัด memory reads และ branches สูงกว่าเล็กน้อยเนื่องจาก [speculative execution](/hpc/pipelining): พวกมันเกิดจริงในฮาร์ดแวร์และจึงเพิ่ม hardware counters แต่ถูก discard และไม่ impact actual performance ดังนั้น simulation จึง ignore

Cachegrind modell เฉพาะ first (`D1` สำหรับ data, `I1` สำหรับ instructions) และ last (`LL`, unified) levels ของ cache ซึ่ง characteristics ถูก infer จากระบบ มันไม่จำกัดคุณใด ๆ เมื่อคุณยังตั้งค่าจาก command line เช่น เพื่อ modell L2 cache: `--LL=<size>,<associativity>,<line size>`

ดูเหมือนว่ามันเพียง slowed โปรแกรมของเราและยังไม่มีข้อมูลที่ `perf stat` ให้ไม่ได้ เพื่อได้มากกว่าสรุป info เราตรวจ special file กับ profiling info ซึ่ง dump โดย default ใน directory เดียวกันชื่อ `cachegrind.out.<pid>` มัน human-readable แต่คาดว่าจะอ่านผ่านคำสั่ง `cg_annotate`:

```bash
cg_annotate cachegrind.out.4159404 --show=Dr,D1mr,DLmr,Bc,Bcm
#                                    ^ we are only interested in data reads and branches
```

ก่อนอื่นมันแสดง parameters ที่ใช้ระหว่าง run รวมถึง characteristics ของ cache system:

```
I1 cache:         32768 B, 64 B, 8-way associative
D1 cache:         32768 B, 64 B, 8-way associative
LL cache:         8388608 B, 64 B, direct-mapped
```

มันได้ L3 cache ไม่ค่อยถูก need: มันไม่ unified (8M รวม แต่ single core เห็นเพียง 4M) และยัง 16-way associative แต่เราจะ ignore ชั่วคราว

ถัดไปมันส่งออก per-function summary คล้าย `perf report`:

```
Dr         D1mr      DLmr Bc         Bcm         file:function
--------------------------------------------------------------------------------
19,951,476 8,985,458    3 41,902,938 11,005,530  ???:query()
24,832,125   585,982   65 24,712,356  7,689,480  ???:void std::__introsort_loop<...>
16,000,000        60    3  9,935,484    129,044  ???:random_r
18,000,000         2    1  6,000,000          1  ???:random
 4,690,248    61,999   17  5,690,241  1,081,230  ???:setup()
 2,000,000         0    0          0          0  ???:rand
```

คุณเห็นว่ามี branch mispredicts จำนวนมากใน sorting stage และยังมีทั้ง L1 cache misses และ branch mispredicts จำนวนมากระหว่าง binary searching เราไม่ได้ข้อมูลนี้กับ perf — มันจะบอกเพียง counts สำหรับทั้งโปรแกรม

อีก feature ที่ Cachegrind มีคือ line-by-line annotation ของซอร์สโค้ด สำหรับเรื่องนั้นคุณต้องคอมไพล์โปรแกรมด้วย debug information (`-g`) และหรือบอก `cg_annotate` ชัดเจนว่า source files ใดควร annotate หรือเพียง pass option `--auto=yes` เพื่อให้ annotate ทุกสิ่งที่ reaches รวมถึง standard library source code

ดังนั้นทั้งหมด source-to-analysis process จะเป็นแบบนี้:

```bash
g++ -O3 -g sort-and-search.cc -o run
valgrind --tool=cachegrind --branch-sim=yes --cachegrind-out-file=cachegrind.out ./run
cg_annotate cachegrind.out --auto=yes --show=Dr,D1mr,DLmr,Bc,Bcm
```

เนื่องจาก glibc implementations ไม่ readable ที่สุด เพื่อวัตถุประสงค์ exposition เราแทน `lower_bound` ด้วย binary search ของเราเอง ซึ่งจะ annotated แบบนี้:

```c++
Dr         D1mr      DLmr Bc         Bcm       
         .         .    .          .         .  int binary_search(int x) {
         0         0    0          0         0      int l = 0, r = n - 1;
         0         0    0 20,951,468 1,031,609      while (l < r) {
         0         0    0          0         0          int m = (l + r) / 2;
19,951,468 8,991,917   63 19,951,468 9,973,904          if (a[m] >= x)
         .         .    .          .         .              r = m;
         .         .    .          .         .          else
         0         0    0          0         0              l = m + 1;
         .         .    .          .         .      }
         .         .    .          .         .      return l;
         .         .    .          .         .  }
```

โชคร้าย Cachegrind ติดตามเฉพาะ memory accesses และ branches เมื่อ bottleneck เกิดจากสิ่งอื่น เราต้อง [อื่น simulation tools](../mca)

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Program Simulation](https://en.algorithmica.org/hpc/profiling/simulation) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/profiling/simulation.md
