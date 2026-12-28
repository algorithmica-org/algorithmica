---
title: การแพร่ย้อนกลับ
---

การแพร่ย้อนกลับ (Backpropagation) เป็นอัลกอริทึมที่ใช้คำนวณเกรเดียนต์ของฟังก์ชันการสูญเสียเทียบกับพารามิเตอร์ทุกตัวของโครงข่ายประสาทเทียมอย่างมีประสิทธิภาพ โดยอาศัย กฎลูกโซ่ (chain rule) ของแคลคูลัส

แนวคิดหลัก: เริ่มจากเกรเดียนต์ที่ชั้นสุดท้ายแล้วแพร่ย้อนกลับไปยังชั้นก่อนหน้าเรื่อย ๆ ทำให้สามารถคำนวณเกรเดียนต์ของพารามิเตอร์ทั้งหมดได้ในการเดินผ่านเครือข่ายเพียงครั้งเดียว

 frameworks อย่าง PyTorch จะสร้างกราฟการคำนวณ (computational graph) โดยอัตโนมัติและเรียกใช้ backpropagation เมื่อเราสั่ง `.backward()` บนค่านิพจน์

*ที่มา: ต้นฉบับภาษารัสเซียจาก Algorithmica โดย Sergey Slotin / Algorithmica ใช้ภายใต้สัญญาอนุญาต CC BY-SA 4.0 — https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/dl/fundamentals/backprop.ru.md*
