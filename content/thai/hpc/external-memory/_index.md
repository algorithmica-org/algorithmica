---
title: External Memory
weight: 8
---

ใช้เวลานานแค่ไหนในการบวกสองจำนวน? ในฐานะหนึ่งใน instructions ที่ใช้บ่อยที่สุด `add` เองใช้เวลาเพียงหนึ่ง cycle ในการ execute ดังนั้น หาก data ถูก load เข้าสู่ registers แล้ว มันใช้เพียงหนึ่ง cycle

แต่ในกรณีทั่วไป (`*c = *a + *b`) เราต้อง fetch operands จาก memory ก่อน:

```nasm
mov eax, DWORD PTR [rsi]
add eax, DWORD PTR [rdi]
mov DWORD PTR [rdx], eax
```

เมื่อคุณ fetch อะไรก็ตามจาก memory มัน always มี latency บางอย่างก่อนที่ data จะมาถึง ยิ่งไปกว่านั้น request ไม่ go ตรงไปยัง ultimate storage location ของมัน แต่ผ่าน complex system ของ address translation units และ caching layers ที่ออกแบบมาเพื่อทั้งช่วยในการ memory management และลด latency

ดังนั้น คำตอบที่ถูกต้องเพียงอย่างเดียวสำหรับคำถามนี้คือ “มันขึ้นกับ” — เป็นหลักตามที่ operands ถูกเก็บ:

- หาก data เก็บใน main memory (RAM) มันจะใช้เวลาประมาณ ~100ns หรือประมาณ 200 cycles เพื่อ fetch และอีก 200 cycles เพื่อเขียนกลับ
- หากถูก accessed ล่าสุด มันน่าจะ *cached* และจะใช้เวลาน้อยกว่านั้นเพื่อ fetch ขึ้นกับว่า accessed นานแค่ไหน — อาจ ~50 cycles สำหรับ slowest layer ของ cache และประมาณ 4–5 cycles สำหรับ fastest
- แต่ก็อาจเก็บบน *external memory* บางประเภท เช่น hard drive และในกรณีนั้นจะใช้เวลาประมาณ 5ms หรือประมาณ $10^7$ cycles (!) เพื่อ access

ความแปรผันสูงของ memory performance นี้เกิดจาก memory hardware ไม่ follow [laws of silicon scaling](/hpc/complexity/hardware) เดียวกับ CPU chips memory ยังปรับปรุงผ่านวิธีอื่น ๆ แต่หาก 50 ปีก่อน meวกับ instruction latencies วันนี้พวกมัน lag far behind

เพื่อเป็น limiting factor น้อยกว่า modern memory systems กลายเป็น increasingly [hierarchical](hierarchy) โดย higher layers trade off capacity บางส่วนเพื่อ reduced latency เนื่องจาก characteristics เหล่านี้อาจเปลี่ยนใน orders of magnitude ระหว่าง layers — โดยเฉพาะในกรณีของ external memory types — มันจึงสำคัญมากสำหรับ many memory-intensive algorithms ที่จะ optimize I/O operations ก่อนสิ่งอื่นใด

สิ่งนี้กระตุ้นการสร้าง cost model ใหม่ เรียกว่า *external memory model* ซึ่ง primitive operations เพียงอย่างเดียวคือ block reads และ writes และทุกอย่างอื่นมี zero cost ตราบใดที่มัน involves เฉพาะ data ที่เก็บใน limited-sized local memory มัน spawned exciting new field ของ *external memory algorithms* ซึ่งเราจะศึกษาในบทนี้

## ที่มาและใบอนุญาต
แปลจากบทความภาษาอังกฤษ “External Memory” โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้สัญญาอนุญาต CC BY-NC 4.0 — ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/external-memory/_index.md

## ภาพประกอบต้นฉบับ

![](img/memory-vs-compute.png)
