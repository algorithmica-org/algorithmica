---
title: Theoretical Performance Limits
weight: 5
draft: true
---

ฉันอยากพูดถึงเรื่องนี้ที่นี่หรือใน ILP section?

- Decode width
- Throughput ของ certain instruction หรือมากกว่านั้น execution port
- Instruction Latency (บน critical path)
- 
- Cache/Memory latency
- Cache/Memory throughput

Model ที่ดีมากคือ identifying the bottleneck แล้ว working รอบมัน

### Decode Width

บวกสอง arrays เข้าด้วยกันและเขียนลง third

Thanks to fused operations

### Memory-Bandwidth Algorithm

Single-pass SIMD algorithms จะถูก bottlenecked โดย memory

### Memory-Latency

คุณต้องการ $n$ random memory accesses แต่ละ

อย่างไรก็ตามยากเพียงใด bạnไม่สามารถทำ latency ให้ต่ำกว่า slowest memory read

### Comparison-Based Sorting

### Linear Algebra

มี FMA instruction

นี่คือจำนวนที่ normally reported

** Exercise: theoretical peak performance. ** โดย the way สมมติว่า infinite bandwidth throughput ของ loop นั้นจะเป็นอย่างไร? วิธีตรวจสอบว่า 14 GFLOPS figure คือ CPU limit ไม่ใช่ L1 peak bandwidth? สำหรับเรื่องนั้นเราต้องดู closer ว่า processor จะ execute loop อย่างไร

Incrementing an array สามารถทำด้วย SIMD; เมื่อ compiled มันใช้เพียงสอง operations ต่อ 8 elements — ทำการ read-fused addition และเขียน result กลับ:

```asm
vpaddd  ymm0, ymm1, YMMWORD PTR [rax]
vmovdqa YMMWORD PTR [rax], ymm0
```

การคำนวณนี้ bottlenecked โดย write ซึ่งมี throughput 1 หมายความว่าโดยทฤษฎีเราสามารถ increment และ write back 8 values ต่อ cycle โดยเฉลี่ย ได้ประสิทธิภาพ 2 GHz × 8 = 16 GFLOPS (หรือ 32.8 ใน boost mode) ซึ่งใกล้เคียงกับที่เราสังเกต

บน modern architectures ทั้งหมด โดยทั่วไปคุณสามารถสมมติว่าคุณจะไม่เคยถูก bottlenecked โดย throughput ของ L1 cache แต่แทนที่จะเป็น read/write execution ports หรือ arithmetic ใน extreme cases เหล่านี้ อาจ beneficial ที่จะเก็บ data บางส่วนใน registers โดยไม่แตะ memory เลย ซึ่งเราจะ cover ภายหลังในหนังสือ

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Theoretical Performance Limits](https://en.algorithmica.org/hpc/pipelining/limits) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/pipelining/limits.md
