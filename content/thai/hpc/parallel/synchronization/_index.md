---
title: Synchronization Primitives
weight: 2
---

พิจารณาลูปต่อไปนี้:

```cpp
int s = 0;

for (int i = 0; i < n; i++) {
    s += a[i];
}
```

เราสามารถทำให้มันขนานได้แบบนี้:

```cpp
int s = 0;

#pragma omp parallel for
for (int i = 0; i < n; i++) {
    s += a[i];
}
```

โค้ดนี้ใช้ OpenMP ซึ่งจะกล่าวถึงในบทถัดไป สิ่งที่คุณต้องรู้ตอนนี้คือมันสร้างจำนวนเธรดและกระจายงานอย่างสม่ำเสมาระหว่างพวกมัน คุณสามารถเขียนฟังก์ชันที่เทียบเท่ากันด้วย threads ใน C++

ปัญหาคือทุกเธรดพยายามอัปเดต `s` เดียวกัน ทำให้เกิด race condition และต้องใช้ synchronization primitive เช่น mutex, atomic operation หรือ reduction เพื่อรักษาผลลัพธ์ให้ถูกต้อง

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Synchronization Primitives](https://en.algorithmica.org/hpc/parallel/synchronization/) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/parallel/synchronization/_index.md
