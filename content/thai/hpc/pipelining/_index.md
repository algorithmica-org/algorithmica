---
title: Instruction-Level Parallelism
weight: 3
---

เมื่อโปรแกรมเมอร์ได้ยินคำว่า *parallelism* พวกเขาส่วนใหญ่นึกถึง *multi-core parallelism* ซึ่งเป็นการแบ่งการคำนวณออกเป็น *threads* กึ่งอิสระที่ทำงานร่วมกันเพื่อแก้ปัญหาเดียวกันอย่างชัดเจน

parallelism แบบนี้หลัก ๆ เกี่ยวกับการลด *latency* และการบรรลุ *scalability* แต่ไม่ใช่การเพิ่ม *efficiency* คุณสามารถแก้ปัญหาที่ใหญ่เป็นสิบเท่าด้วยอัลกอริทึมแบบขนาน แต่จะต้องใช้ทรัพยากรการคำนวณอย่างน้อยสิบเท่า แม้ว่าฮาร์ดแวร์แบบขนานกำลัง [มีอยู่มากขึ้นเรื่อย ๆ](/hpc/complexity/hardware) และการออกแบบอัลกอริทึมแบบขนานกำลังเป็นสาขาที่สำคัญขึ้นเรื่อย ๆ แต่ตอนนี้เราจะจำกัดตัวเองให้พิจารณาเฉพาะ single CPU core

แต่มี parallelism แบบอื่นที่มีอยู่แล้ว داخل cores ของ CPU ที่คุณสามารถใช้ *ฟรี*

### Instruction Pipelining

เพื่อดำเนินการคำสั่ง *ใดก็ตาม* โปรเซสเซอร์ต้องทำ preparatory work มากก่อน ซึ่งรวมถึง:

- **fetching** ช patch ของ machine code จาก memory
- **decoding** มันและแบ่งเป็น instructions
- **executing** คำสั่งเหล่านี้ซึ่งอาจเกี่ยวข้องกับการทำ **memory** operations และ
- **writing** ผลลัพธ์กลับเข้า registers

ลำดับการดำเนินการทั้งหมดนี้ *ยาว* มันใช้ถึง 15-20 CPU cycles แม้สำหรับสิ่งง่ายอย่างการ `add` ค่าสองค่าที่เก็บใน registers ด้วยกัน เพื่อซ่อน latency นี้ modern CPUs ใช้ *pipelining*: หลังจากคำสั่งผ่าน stage แรก พวกเขาเริ่มประมวลผลคำสั่งถัดไปทันที โดยไม่ต้องรอให้คำสั่งก่อนหน้าทำงานเสร็จทั้งหมด

Pipelining ไม่ได้ลด *actual* latency แต่ functional ทำให้ดูเหมือนว่ามันประกอบด้วยเฉพาะ execution และ memory stage เท่านั้น คุณยังต้องจ่าย cycle เหล่านี้ 15-20 แต่คุณต้องจ่ายเพียงครั้งเดียวหลังจากพบลำดับของ instructions ที่จะ execute

เมื่อคำนึงถึงสิ่งนี้ hardware manufacturers จึงชอบใช้ *cycles per instruction* (CPI) แทนสิ่งเช่น "average instruction latency" เป็น ตัวชี้วัดหลักสำหรับ CPU designs มันเป็น [metric ที่ค่อนข้างดี](/hpc/profiling/benchmarking) สำหรับ algorithm designs ด้วย หากเราพิจารณาเฉพาะ *useful* instructions

CPI ของ processor ที่ pipelined อย่างสมบูรณ์แบบควรเข้าใกล้หนึ่ง แต่จริง ๆ อาจต่ำกว่านั้นหากเราทำให้แต่ละ stage ของ pipeline "กว้าง" ขึ้นโดย duplication เพื่อให้ประมวลผลมากกว่าหนึ่งคำสั่งพร้อมกัน เพราะ cache และ ALU ส่วนใหญ่สามารถแชร์กันได้ สิ่งนี้จึงถูกกว่า adding fully separate core สถาปัตยกรรมเช่นนี้ที่สามารถ execute มากกว่าหนึ่งคำสั่งต่อ cycle เรียกว่า *superscalar* และ CPU สมัยใหม่ส่วนใหญ่เป็นเช่นนั้น

คุณสามารถใช้ประโยชน์จาก superscalar processing ได้เฉพาะเมื่อ stream of instructions มีกลุ่มของ logically independent operations ที่สามารถประมวลผลแยกกันได้ Instructions ไม่ได้อยู่ในลำดับที่สะดวกที่สุดเสมอไป ดังนั้นเมื่อเป็นไปได้ modern CPUs จึงสามารถ execute พวกมัน *out of order* เพื่อเพิ่ม overall utilization และลด pipeline stalls อย่างไร magic นี้ทำงานเป็นหัวข้อสำหรับการอภิปรายที่ advance กว่า แต่ตอนนี้คุณสามารถสมมติว่า CPU รักษา buffer ของ pending instructions ไปข้างหน้าสักระยะหนึ่ง และ execute พวกมันทันทีเมื่อ operand values ถูกคำนวณและมี execution unit ว่าง

### An Education Analogy

พิจารณาว่าระบบการศึกษาของเราทำงานอย่างไร:

1. Topics ถูกสอนให้กลุ่มนักเรียน แทน individuals เพราะ broadcasting สิ่งเดียวกันให้ทุกคนพร้อมกันมีประสิทธิภาพกว่า
2. กลุ่มนักเรียนถูกแบ่งเป็นกลุ่มนำโดย teachers ต่างกัน assignments และ course materials อื่น ๆ ถูกแชร์ระหว่างกลุ่ม
3. ทุกปี course เดียวกันถูกสอนให้ intake ใหม่ เพื่อให้ teachers ยุ่งอยู่ตลอด

นวัตกรรมเหล่านี้เพิ่ม *throughput* ของระบบทั้งหมดอย่างมาก แม้ว่า *latency* (เวลาจนจบการศึกษาของนักเรียนคนหนึ่ง) จะไม่เปลี่ยนแปลง (และอาจเพิ่มขึ้นเล็กน้อยเพราะ personalized tutoring มีประสิทธิภาพกว่า)

คุณสามารถพบ analogies มากมายกับ modern CPUs:

1. CPUs ใช้ [SIMD parallelism](/hpc/simd) เพื่อ execute operation เดียวกันบน block ของ different data points (ประกอบด้วย 16, 32 หรือ 64 bytes)
2. มี multiple execution units ที่สามารถประมวลผล instructions เหล่านี้พร้อมกันขณะแชร์ CPU facilities อื่น ๆ (โดยทั่วไป 2-4 execution units)
3. Instructions ถูกประมวลผลแบบ pipelined (ประหยัด cycles ประมาณจำนวนปีระหว่าง kindergarten และ PhD)

นอกจากนี้ยังมีอีกหลาย aspects ที่ตรงกัน:

- Execution paths แตกต่างกันมากขึ้นเมื่อเวลาผ่านไป และต้องการ execution units ต่างกัน
- บาง instructions อาจถูก stall ด้วยเหตุผลต่าง ๆ
- บาง instructions ถูก speculated (execute ล่วงหน้า) แต่แล้ว discarded
- บาง instructions อาจถูกแบ่งเป็นหลาย distinct micro-operations ที่สามารถ proceed แยกกันได้

การเขียนโปรแกรม pipelined และ superscalar processors มี challenges ของตัวเอง ซึ่งเราจะ address ในบทนี้

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Instruction-Level Parallelism](https://en.algorithmica.org/hpc/pipelining/) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

## ภาพประกอบต้นฉบับ

![](img/pipeline.png)

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/pipelining/_index.md
