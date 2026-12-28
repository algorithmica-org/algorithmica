---
title: Instruction Scheduling
weight: 4
draft: true
---

เราจะ down ลึกลงไปอีก

### Superscalar Processors

CPI ของ processor ที่ pipelined อย่างสมบูรณ์แบบควรเข้าใกล้หนึ่ง แต่จริง ๆ อาจต่ำกว่าหนึ่ง

เนื่องจากมี instructions มากมาย จึงเป็นเรื่องทั่วไปมากที่ programs จะมีกลุ่มของ logically independent operations ที่สามารถประมวลผลแยกกันโดย different execution units เพื่อปรับปรุง utilization ของพวกเขา เราสามารถ duplicate สิ่งอื่น ๆ ของ pipeline เพื่อให้มากกว่าหนึ่งคำสั่งถูกประมวลผลในเวลา แล้วหากเป็นไปได้ schedule instructions บนส่วนต่าง ๆ ของ ALU สถาปัตยกรรมเช่นนี้ที่สามารถ execute มากกว่า หนึ่ง เรียกว่า *superscalar* และ modern CPUs ส่วนใหญ่เป็นเช่นนั้น

<!-- Pipeline of a superscalar CPU with the width of 2  -->

Interleaving the stages of execution เป็น general idea ใน digital electronics และใช้ไม่เพียงใน main CPU pipeline แต่ยังในระดับของ separate instructions และ [memory](/hpc/cpu-cache/mlp) Most execution units มี pipelines เล็ก ๆ ของตัวเอง และสามารถรับอีกคำสั่งเพียงหนึ่งหรือสอง cycles หลังคำสั่งก่อนหน้า หาก certain instruction ถูกใช้บ่อย สมเหตุสมผลที่จะ duplicate execution unit ของมันด้วย และยังวาง frequently jointly used instructions บน execution unit เดียวกัน: เช่น ไม่ใช้เดียวกันสำหรับ arithmetic และ memory operation

### Microcode

ขณะที่ complex instruction sets มีประโยชน์ โดยมี superscalar processors คุณต้องการให้ instructions ของคุณ tiny และ atomic เท่าที่จะเป็นไปได้ เช่น fused add instruction สิ่งนี้ยังให้วิธีง่าย ๆ ในการ "retire" old instructions ที่ไม่มีใครใช้และคุณไม่ต้องการ support อีกต่อไป: เพียงแทนที่พวกมันด้วยร้อยกว่ามicrocoded instruction พวกเขาไม่ได้ใช้อยู่แล้ว

Instructions ถูก microcoded

uOps ("micro-ops," ตัวอักษรแรกหมายถึง greek letter mu เป็น us (microsecond) แต่ไม่มีใครสนใจพอที่จะพิมพ์มัน)

แต่ละ architecture มี set ของ "ports" ของตัวเอง แต่ละ capable of executing set ของ instructions ของตัวเอง (uOps ให้แม่นยำยิ่งขึ้น)

แต่ยังเมื่อคุณใช้มัน มันปรากฏและรู้สึกเหมือน single instruction คอมพิวเตอร์ทำอย่างนั้นได้อย่างไร?

### Instruction Scheduling

สิ่งนี้ก่อให้เกิด additional challenges ในการประสานงานว่าจะ execute instruction และในลำดับใด นี่คือเหตุผลที่ modern schedulers ใช้ die space มากกว่าทั้งหมดของ integer ALU พวกเขา insanely complex แต่ mental model นี้ใช้ได้ดีพอสมควรส่วนใหญ่ของเวลา

Modern processors ไม่ actually execute instructions หนึ่งต่อหนึ่ง แต่รักษ *pipeline* ของ pending instructions เพื่อให้สอง independent operations สามารถ execute พร้อมกันโดยไม่ต้องรอให้กันและกันเสร็จ

Out-of-order execution เป็น buffer ของ pending instructions

แม่นยำกว่านี้ CPU จะมอง instruction stream ไปข้างหน้าถึงระยะทางหนึ่ง หากมี branches มันจะทำ branch prediction เพื่อสร้าง sequential stream of instructions จากนั้นมันจะเห็นว่า instructions ใดพร้อมสำหรับ execution ตัวอย่างเช่นหากมันเห็น future instruction X ที่ใช้เฉพาะ registers A และ B และไม่มี instructions ก่อนหน้ามันที่แตะต้อง registers เหล่านั้น และไม่มี instructions ที่ currently อยู่ใน pipeline เปลี่ยน registers เหล่านั้นเช่นกัน แล้วปลอดภัยที่จะเริ่ม execute X ทันทีเมื่อมี execution unit ว่าง

ทั้งหมดนี้เกิดขึ้นใน hardware ตลอดเวลา โดยอัตโนมัติเต็มที่ สิ่งเดียวที่ programmer ต้องทำคือทำให้แน่ใจว่ามี independent instructions เพียงพอพร้อมสำหรับ execution เสมอ Magic เกิดขึ้นภายใน CPU compiler เพียงผลิตสอง machine language instructions โดยไม่มี special annotation ที่บ่งชี้ว่าคำสั่งเหล่านั้นสามารถ execute พร้อมกันหรือไม่ CPU จะ automatically figure out ว่า instructions ใดสามารถ execute พร้อมกัน

คุณสามารถ schedule independent instructions แยกกัน แต่เพียงบาง extent เท่านั้น Buffer นี้ใหญ่ ร้อย operations ยังไม่พอสำหรับบางสิ่งยาว extra เช่น main memory accesses

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Instruction Scheduling](https://en.algorithmica.org/hpc/pipelining/scheduling) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/pipelining/scheduling.md
