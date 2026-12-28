---
title: SIMD Parallelism
weight: 10
---

พิจารณาโปรแกรมเล็ก ๆ ต่อไปนี้ ซึ่งเราคำนวณผลรวมของ integer array:

```c++
const int n = 1e5;
int a[n], s = 0;

int main() {
    for (int t = 0; t < 100000; t++)
        for (int i = 0; i < n; i++)
            s += a[i];

    return 0;
}
```

หากคอมไพล์ด้วย plain `g++ -O3` และรัน มันใช้ 2.43 วินาที

ตอนนี้เราจะเพิ่ม magic directive ต่อไปนี้ที่จุดเริ่มต้น:

```c++
#pragma GCC target("avx2")
// ...the rest is the same as before
```

เมื่อคอมไพล์และรันในสภาพแวดล้อมเดียวกัน มันใช้ 1.24 วินาที เร็วกว่าเกือบสองเท่า และเราไม่เปลี่ยนโค้ดแม้แต่บรรทัดเดียวหรือ optimization level

สิ่งที่เกิดขึ้นคือเราให้ข้อมูลเล็กน้อยเกี่ยวกับคอมพิวเตอร์ที่โค้ดนี้ควรรันบน โดยเฉพาะบอกคอมไพเลอร์ว่า target CPU รองรับส่วนขยายของชุดคำสั่ง x86 ที่เรียกว่า "AVX2" AVX2 เป็นหนึ่งในหลาย "SIMD extensions" สำหรับ x86 ส่วนขยายเหล่านี้รวมคำสั่งที่ operate บน special registers สามารถถือข้อมูล 128, 256 หรือแม้ 512 bits ด้วยแนวทาง "single instruction, multiple data" (SIMD) แทนที่จะทำงานกับ single scalar value SIMD instructions แบ่งข้อมูลใน registers เป็น blocks ของ 8, 16, 32 หรือ 64 bits และทำ operation เดียวกันพร้อมกัน ทำให้ประสิทธิภาพเพิ่มขึ้นแบบ proportion[^power]

[^power]: บน CPU บavy SIMD instructions ใช้พลังงานมากขึ้นและดังนั้น [require downclocking](https://blog.cloudflare.com/on-the-dangers-of-intels-frequency-scaling/) เพื่อ balance total power consumption ดังนั้น real-time speedup ไม่เสมอ proportion

ส่วนขยายเหล่านี้ค่อนข้างใหม่ และการรองรับใน CPU ถูก implement ทีละน้อยขณะรักษ backward compatibility[^avx512] นอกจากการเพิ่ม specialized instructions แล้ว ความแตกต่างสำคัญที่สุดระหว่างพวกมันคือการแนะนำ progressively wider registers

โดยเฉพาะ AVX2 มี instructions สำหรับ 256-bit registers ขณะที่ằngค่า GCC สมมติว่าไม่มีอะไรเกิน 128-bit SSE2 เปิดใช้งาน ดังนั้นหลังบอก optimizer ว่าสามารถใช้ instructions 4 ประสิทธิภาพจึงเพิ่มเป็นสองเท่า

[^avx512]: เริ่มจาก AVX512 backward compatibility ไม่ถูก maintain อีกต่อไป: มี "flavors" หลายแบบ tailored ให้ความต้องการเฉพาะ เช่น data compression, encryption หรือ machine learning

คอมไพเลอร์มักทำงานได้ดีในการ rewrite simple loops ด้วย SIMD instructions เหมือนกรณีข้างบน Optimization นี้เรียกว่า [auto-vectorization](auto-vectorization) และเป็นวิธีที่นิยมที่สุดในการใช้ SIMD

ปัญหาคือมันใช้ได้เฉพาะ loops บางประเภท และแม้ในกรณีนั้นมักได้ผลลัพธ์ suboptimal เพื่อเข้าใจ limitations ของมันเราต้องลงมือและสำรวจเทคโนโลยีนี้ในระดับที่ต่ำกว่า ซึ่งเป็นสิ่งที่เราจะทำในบทนี้

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [SIMD Parallelism](https://en.algorithmica.org/hpc/simd/) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

## ภาพประกอบต้นฉบับ

![](img/simd.png)

![](img/intel-extensions.webp)

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/simd/_index.md
