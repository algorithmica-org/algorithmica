---
title: ความขนานระดับหน่วยความจำ
weight: 5
---

คำขอหน่วยความจำสามารถซ้อนทับกันตามเวลาได้: ในขณะที่คุณรอให้คำขออ่านเสร็จสมบูรณ์ คุณสามารถส่งคำขออื่นๆ อีกสองสามรายการ ซึ่งจะถูกประมวลผลพร้อมกันกับคำขอนั้น นี่เป็นเหตุผลหลักที่ทำให้ [linear iteration](../bandwidth) เร็วกว่ามากเมื่อเทียบกับ [pointer jumping](../latency): CPU ทราบตำแหน่งหน่วยความจำที่ต้องดึงข้อมูลถัดไปและส่งคำขอหน่วยความจำล่วงหน้ากันมาก

จำนวนการประมวลผลหน่วยความจำพร้อมกันมีมากแต่ก็มีขีดจำกัด และแตกต่างกันตามประเภทของหน่วยความจำ เมื่อออกแบบอัลกอริทึมและโดยเฉพาะโครงสร้างข้อมูล คุณอาจต้องทราบค่านี้ เพราะมันจำกัดระดับความขนานที่การคำนวณของคุณสามารถทำได้

หากต้องการหาขีดจำกัดนี้ในทางทฤษฎีสำหรับหน่วยความจำประเภทใดประเภทหนึ่ง คุณสามารถคูณค่าหน่วงเวลา (เวลาที่ใช้ในการดึงข้อมูลหนึ่ง cache line) ด้วยอัตราการรับส่งข้อมูล (จำนวน cache line ที่ดึงได้ต่อวินาที) ซึ่งจะได้ค่าเฉลี่ยของจำนวนการประมวลผลหน่วยความจำที่กำลังดำเนินการอยู่:

Cache L1/L2 มีค่าหน่วงเวลาต่ำ จึงไม่จำเป็นต้องมี pipeline ยาวสำหรับคำขอที่รอดำเนินการ แต่หน่วยความจำประเภทที่ใหญ่กว่าสามารถรองรับการอ่านพร้อมกันได้ถึง 25-40 รายการ

### การทดลองโดยตรง

ลองวัดความขนานของหน่วยความจำที่มีอยู่โดยตรงมากขึ้นด้วยการปรับเปลี่ยนเกณฑ์ทดสอบ pointer chasing ของเรา ให้วนรอบวงจรแยกกัน $D$ วงจรพร้อมกัน แทนที่จะวนเพียงวงจรเดียว:

```c++
const int M = N / D;
int p[M], q[D][M];

for (int d = 0; d < D; d++) {
    iota(p, p + M, 0);
    random_shuffle(p, p + M);
    k[d] = p[M - 1];
    for (int i = 0; i < M; i++)
        k[d] = q[d][k[d]] = p[i];
}

for (int i = 0; i < M; i++)
    for (int d = 0; d < D; d++)
        k[d] = q[d][k[d]];
```

The L2 cache run is limited by ~6 concurrent operations, as predicted, but larger memory types all max out between 13 and 17. You can't make use of more memory lanes as there is a conflict over logical registers. When the number of lanes is fewer than the number of registers, you can issue just one read instruction per lane:

```nasm
dec     edx
movsx   rdi, DWORD PTR q[0+rdi*4]
movsx   rsi, DWORD PTR q[1048576+rsi*4]
movsx   rcx, DWORD PTR q[2097152+rcx*4]
movsx   rax, DWORD PTR q[3145728+rax*4]
jne     .L9
```

But when it is over ~15, you have to use temporary memory storage:

```nasm
mov     edx, DWORD PTR q[0+rdx*4]
mov     DWORD PTR [rbp-128+rax*4], edx
```

คุณไม่จำเป็นต้องบรรลุระดับความขนานของหน่วยความจำ (memory parallelism) สูงสุดที่เป็นไปได้เสมอไป แต่สำหรับแอปพลิเคชันส่วนใหญ่ จำนวน 12 คำขอที่ทำงานพร้อมกันก็เพียงพอเกินความต้องการแล้ว

## ที่มาของเนื้อหา

ที่มาของเนื้อหา: บทความต้นฉบับภาษาอังกฤษ [Memory-Level Parallelism](https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/cpu-cache/mlp.md) — Sergey Slotin / Algorithmica เผยแพร่ภายใต้ [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)

## ภาพประกอบต้นฉบับ

![](../img/latency-bandwidth.svg)

![](../img/permutation-mlp.svg)
