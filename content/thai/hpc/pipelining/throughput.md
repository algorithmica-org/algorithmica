---
title: Throughput Computing
weight: 4
---

Optimizing สำหรับ *latency* มักต่างจาก optimizing สำหรับ *throughput* มาก:

- เมื่อ optimizing data structure queries หรือ small one-time หรือ branchy algorithms คุณต้อง [look up latencies](../tables) ของ instructions ของมัน mentally construct execution graph ของ computation แล้วพยายาม reorganize มันเพื่อให้ critical path สั้นลง
- เมื่อ optimizing hot loops และ large-dataset algorithms คุณต้อง look up throughputs ของ instructions ของมัน นับว่ามันถูกใช้กี่ครั้งต่อ iteration กำหนดว่าใด bottleneck แล้วพยายาม restructure loop เพื่อให้ใช้น้อยลง

คำแนะนำสุดท้ายใช้ได้เฉพาะกับ *data-parallel* loops ซึ่งแต่ละ iteration เป็นอิสระอย่างสมบูรณ์จาก previous one เมื่อมี interdependency บางอย่างระหว่าง consecutive iterations อาจมี pipeline stall ที่เกิดจาก [data hazard](../hazards) เนื่องจาก next iteration รอ previous one ให้ complete

### Example

เป็น simple example พิจารณาว่าการบวก array คำนวณอย่างไร:

```c++
int s = 0;

for (int i = 0; i < n; i++)
    s += a[i];
```

สมมติชั่วคราวว่า compiler ไม่ต้อง [vectorize](/hpc/simd) loop นี้ [memory bandwidth](/hpc/cpu-cache/bandwidth) ไม่ใช่ concern และ loop [unrolled](/hpc/architecture/loops) เพื่อให้เราไม่จ่าย additional cost ที่เกี่ยวข้องกับ maintaining loop variables ในกรณีนี้ computation กลายเป็นง่ายมาก:

```c++
int s = 0;
s += a[0];
s += a[1];
s += a[2];
s += a[3];
// ...
```

เราสามารถคำนวณเร็วแค่ไหน? ที่ exactly หนึ่ง cycle ต่อ element — เพราะเราต้องการหนึ่ง cycle แต่ละ iteration เพื่อ `add` อีก value ให้ `s` Latency ของ memory read ไม่ได้สำคัญเพราะ CPU สามารถเริ่มมันล่วงหน้า

แต่เราสามารถไปสูงกว่านั้น *Throughput* ของ `add`[^throughput] คือ 2 บน CPU ของฉัน (Zen 2) หมายความว่าในทางทฤษฎีเราสามารถ execute สองอย่างทุก cycle แต่ตอนนี้เป็นไปไม่ได้: ขณะที่ `s` ถูกใช้เพื่อ accumulate $i$-th element มันไม่สามารถใช้สำหรับ $(i+1)$-th เป็นอย่างน้อยหนึ่ง cycle

[^throughput]: Throughput ของ register-register `add` คือ 4 แต่เนื่องจากเราอ่าน operand ที่สองจาก memory มันถูก bottlenecked โดย throughput ของ memory `mov` ซึ่งเป็น 2 บน Zen 2

ทางออกคือใช้ *two* accumulators และเพียงบวก odd และ even elements แยกกัน:

```c++
int s0 = 0, s1 = 0;
s0 += a[0];
s1 += a[1];
s0 += a[2];
s1 += a[3];
// ...
int s = s0 + s1;
```

ตอนนี้ superscalar CPU ของเราสามารถ execute สอง "threads" พร้อมกัน และ computation ของเราไม่มี critical paths ที่จำกัด throughput อีกต่อไป

<!--

By the virtue of out-of-order execution

-->

### The General Case

หาก instruction มี latency $x$ และ throughput $y$ แล้วคุณต้องใช้ $x \cdot y$ accumulators เพื่อ saturate มัน สิ่งนี้ยังหมายความว่าคุณต้อง $x \cdot y$ logical registers เพื่อถือ values ของพวกเขา ซึ่งเป็น consideration สำคัญสำหรับ CPU designs จำกัด maximum number ของ usable execution units สำหรับ high-latency instructions

Technique นี้ส่วนใหญ่ใช้กับ [SIMD](/hpc/simd) และไม่ใน scalar code คุณสามารถ [generalize](/hpc/simd/reduction) โค้ดข้างบนและคำนวณ sums และ reductions อื่น ๆ เร็วกว่าที่ compiler

โดยทั่วไปเมื่อ optimizing loops คุณมักมีเพียงหนึ่งหรือสอง *execution ports* ที่คุณต้องการใช้เต็มที่สุด และคุณ engineer ส่วนอื่นของ loop รอบพวกเขา เนื่องจาก different instructions อาจใช้ ports ต่างกัน ไม่ชัดเสมอว่าใดจะ overused ในสถานการณ์เช่นนี้ [machine code analyzers](/hpc/profiling/mca) สามารถช่วยมากในการค้นหา bottlenecks ของ small assembly loops

<!--

Compilers don't always produce the optimal code.

This only applies to the variables that you have to preserve between iterations. You can "fire and forget" instructions that compute temporary values as much as you want.

Memory operations may have [very high latencies](/hpc/cpu-cache/latency), but you don't need hundreds or registers for them because because they are bottlenecked for different reasons.

But they are bottlenecked for different reasons.

You still need to imaging execution graph, but now loop it around. In most cases, there is one instruction that is the bottleneck.

This is different. For single-invocation procedures you essentially want to minimize the latency on the critical data path. For stuff that gets called in a loop, you need to maximize throughput.

Bandwidth is the rate at which data can be read or stored. For the purpose of designing algorithms, a more important characteristic is the bandwidth-latency product which basically tells how many cache lines you can request while waiting for the first one without queueing up. It is around 5 or more on most systems. This is like having friends whom you can send for beers asynchronously.

In the previous version, we have an inherently sequential chain of operations in the innermost loop. We accumulate the minimum in variable v by a sequence of min operations. There is no way to start the second operation before we know the result of the first operation; there is no room for parallelism here:

The result will be clearly the same, but we are calculating the operations in a different order. In essence, we split the work in two independent parts, calculating the minimum of odd elements and the minimum of even elements, and finally combining the results. If we calculate the odd minimum v0 and even minimum v1 in an interleaved manner, as shown above, we will have more opportunities for parallelism. For example, the 1st and 2nd operation could be calculated simultaneously in parallel (or they could be executed in a pipelined fashion in the same execution unit). Once these results are available, the 3rd and 4th operation could be calculated simultaneously in parallel, etc. We could potentially obtain a speedup of a factor of 2 here, and naturally the same idea could be extended to calculating, e.g., 4 minimums in an interleaved fashion.

Instruction-level parallelism is automatic Now that we know how to reorganize calculations so that there is potential for parallelism, we will need to know how to realize the potential. For example, if we have these two operations in the C++ code, how do we tell the computer that the operations can be safely executed in parallel?

The delightful answer is that it happens completely automatically, there is nothing we need to do (and nothing we can do)!

-->

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Throughput Computing](https://en.algorithmica.org/hpc/pipelining/throughput) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/pipelining/throughput.md
