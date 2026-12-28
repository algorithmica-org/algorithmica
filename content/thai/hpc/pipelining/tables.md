---
title: Instruction Tables
weight: 3
---

<!-- This poses some additional challenges in coordinating how to execute the instructions — and also in which order. -->

Interleaving the stages of execution เป็น general idea ใน digital electronics และใช้ไม่เพียงใน main CPU pipeline แต่ยังในระดับของ separate instructions และ [memory](/hpc/cpu-cache/mlp) Most execution units มี pipelines เล็ก ๆ และสามารถรับอีกคำสั่งเพียงหนึ่งหรือสอง cycles หลังคำสั่งก่อนหน้า

ในบริบทนี้ สมเหตุสมผลที่จะใช้สอง different "[costs](/hpc/complexity) สำหรับ instructions:

- *Latency*: จำนวน cycles ที่จำเป็นเพื่อรับ results ของคำสั่ง
- *Throughput*: จำนวน instructions ที่ โดยเฉลี่ย สามารถ execute ต่อ cycle

<!-- alternative throughput definitions, maybe in scheduling? -->

คุณสามารถได้ latency and throughput numbers สำหรับ specific architecture จาก special documents ที่เรียกว่า [instruction tables](https://www.agner.org/optimize/instruction_tables.pdf) นี่คือ sample values บางส่วนสำหรับ Zen 2 ของฉัน (ทั้งหมดระบุสำหรับ 32-bit operands หากมีความแตกต่าง):

| Instruction | Latency | RThroughput |
|-------------|---------|:------------|
| `jmp`       | -       | 2           |
| `mov r, r`  | -       | 1/4         |
| `mov r, m`  | 4       | 1/2         |
| `mov m, r`  | 3       | 1           |
| `add`       | 1       | 1/3         |
| `cmp`       | 1       | 1/4         |
| `popcnt`    | 1       | 1/4         |
| `mul`       | 3       | 1           |
| `div`       | 13-28   | 13-28       |

Some comments:

- เนื่องจาก minds ของเราคุ้นเคยกับ cost model ที่ "more" หมายถึง "worse" คนส่วนใหญ่ใช้ *reciprocals* ของ throughput แทน throughput
- หาก certain instruction frequency พิเศษ execution unit ของมันสามารถ duplicated เพื่อเพิ่ม throughput — อาจมากกว่าหนึ่ง แต่ไม่สูงกว่า [decode width](/hpc/architecture/layout)
- บาง instructions มี latency 0 หมายความว่า instructions เหล่านี้ใช้เพื่อ control scheduler และไม่ถึง execution stage พวกเขายังมี non-zero reciprocal throughput เพราะ [CPU front-end](/hpc/architecture/layout) ยังต้องประมวลผลพวกเขา
- Most instructions ถูก pipelined และหากพวกเขามี reciprocal throughput $n$ มันมักหมายความว่า execution unit ของพวกเขาสามารถรับอีกคำสั่งหลัง $n$ cycles (และหากต่ำกว่า 1 หมายความว่ามี multiple execution units ทั้งหมดที่สามารถรับอีกคำสั่งใน next cycle) หนึ่งข้อยกเว้นที่โดดเด่นคือ [integer division](/hpc/arithmetic/division): มัน poorly pipelined มากหรือไม่มี pipelining เลย
- บาง instructions มี variable latency ขึ้นอยู่กับไม่เพียงขนาด แต่ยัง values ของ operands สำหรับ memory operations (รวม fused ones เช่น `add`) latency โดยปกติระบุสำหรับ best case (L1 cache hit)

มีรายละเอียดสำคัญอีกมากมาย แต่ mental model นี้เพียงพอสำหรับตอนนี้

<!--

This mental model covers 80% of your needs.

Some instruction tables also list execution ports (or sometimes "pipes"). This is mostly relevant for SIMD.

This is a bit of an advanced and not well understood topic. Documentation is very obscure. people have to reverse engineer it. There are reasons to believe that folks at Intel don't know that themselves. The most comprehensive one is probably, uops.info.

There are tools like llvm-mca, but they aren't perfect either.

-->

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Instruction Tables](https://en.algorithmica.org/hpc/pipelining/tables) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/pipelining/tables.md
