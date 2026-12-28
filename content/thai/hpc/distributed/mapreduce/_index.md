---
title: MapReduce
weight: 3
---

MapReduce แบ่งการประมวลผลข้อมูลขนาดใหญ่เป็นสองขั้นตอน:

1. **Map** แปลงแต่ละ record เป็นคู่ key–value
2. **Shuffle** จัดกลุ่มค่าที่มี key เดียวกันและส่งไปยัง reducer
3. **Reduce** รวมค่าของแต่ละกลุ่ม

เฟรมเวิร์กจัดการการแบ่งงาน การทำซ้ำ และการกู้คืนเมื่อโหนดล้มเหลว ทำให้สามารถประมวลผลข้อมูลที่เกินหน่วยความจำของเครื่องเดียว

ข้อดีคือ simple data-parallel model และ scale ได้ดี ข้อเสียคือ shuffle อาจเป็นคอขวดและงานที่ต้องการ state ต่อเนื่องทำได้ยาก

## ที่มาและใบอนุญาต
แปลและขยายจากบทความภาษาอังกฤษ “MapReduce” โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้สัญญาอนุญาต CC BY-NC 4.0 — ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/distributed/mapreduce/_index.md
