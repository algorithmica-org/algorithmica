---
title: Summary
weight: 99
ignoreIndexing: true
draft: true
---

ตอนนี้เรามีข้อมูลเพียงพอที่จะสรุปสิ่งที่เราเรียนรู้แล้ว

Loop unrolling เป็นหนึ่งเทคนิคสำคัญ

นี่คือ checklist (จาก easiest ถึง hardest):

0. เปิด optimization (`-march=native`, `-O3`, `-ffast-math`, `-funroll-loops`)
1. กำหนดว่า algorithm ถูก memory-bound หรือ compute-bound
2. Blocking: ลอง split data เป็นส่วนที่ fit cache
3. Memory access patterns: ลอง linearize การอ่านทุกครั้ง
4. Prefetching: หาก access pattern ไม่คาดเดาได้ดี หรือ port ว่าง ให้เพิ่ม prefetching step
5. Branching: กำจัด branching
6. Loop Unrolling: `#pragma GCC unroll n`
7. Data Dependencies: ปรึกษา instruction table หรือ llvm-mca
8. SIMD: simplify a loop
9. Arithmetic: ใช้ smallest type ที่มีและเปิด `-ffast-math`
10. Temporal locality
11. Allocations
12. Profile stuff

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Summary](https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/summary.md) — Sergey Slotin / Algorithmica, CC BY-NC 4.0
