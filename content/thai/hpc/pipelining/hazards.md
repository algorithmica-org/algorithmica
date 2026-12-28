---
title: Pipeline Hazards
weight: 1
published: true
---

[Pipelining](../) ช่วยให้คุณซ่อน latencies of instructions โดยการรันพร้อมกัน แต่ยังสร้าง potential obstacles ของตัวเอง — เรียกว่า *pipeline hazards* กล่าวคือ สถานการณ์เมื่อ next instruction ไม่สามารถ execute ใน clock cycle ถัดไป

มีหลายวิธีที่สิ่งนี้อาจเกิดขึ้น:

* *Structural hazard* เกิดขึ้นเมื่อ two or more instructions ต้องการส่วนเดียวกันของ CPU (เช่น execution unit)
* *Data hazard* เกิดขึ้นเมื่อคุณต้องรอ operand ให้ถูกคำนวณจาก previous step
* *Control hazard* เกิดขึ้นเมื่อ CPU บอกไม่ได้ว่าคำสั่งใดที่ต้อง execute ถัดไป

วิธีเดียวที่จะ resolve hazard คือมี *pipeline stall*: หยุด progress ของทุก previous steps จนกว่า cause of congestion จะหายไป สิ่งนี้สร้าง *bubbles* ใน pipeline — คล้าย air bubbles ใน fluid pipes — เป็น time-propagating condition เมื่อ execution units idle และไม่มี useful work ถูกทำ

Different hazards มี penalties ต่างกัน:

- ใน structural hazards คุณต้องรอ (โดยปกติอีกหนึ่ง cycle) จน execution unit พร้อม พวกเขา fundamental bottlenecks ต่อ performance และหลีกเลี่ยงไม่ได้ — คุณต้อง engineer รอบพวกเขา
- ใน data hazards คุณต้องรอ required data ให้ถูกคำนวณ (latency ของ *critical path*) Data hazards ถูกแก้โดย restructuring computations เพื่อให้ critical path สั้นลง
- ใน control hazards โดยทั่วไปคุณต้อง flush entire pipeline และเริ่มใหม่ เสียเวลา تمام 15-20 cycles พวกเขาแก้โดย إما removing branches completely หรือ making them predictable เพื่อให้ CPU สามารถ effectively *speculate* ว่าจะ execute อะไรถัดไป

เนื่องจากพวกเขามี impacts ต่อ performance ที่ต่างกันมาก เราจะไปใน reversed order และเริ่มจากที่ grave กว่า

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Pipeline Hazards](https://en.algorithmica.org/hpc/pipelining/hazards) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

## ภาพประกอบต้นฉบับ

![](../img/bubble.png)

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/pipelining/hazards.md
