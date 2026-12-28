---
title: Actor Model
weight: 4
---

Actor model เป็นแบบจำลองการคำนวณแบบขนานที่กระจายสถานะออกเป็น actor แต่ละตัวมี mailbox ของข้อความของตัวเอง และประมวลผลข้อความทีละตัว Actor ไม่แชร์หน่วยความจำโดยตรงกับ actor อื่นๆ แต่สื่อสารกันด้วยการส่งข้อความ

เมื่อได้รับข้อความ actor อาจส่งข้อความใหม่ สร้าง actor ใหม่ หรือเปลี่ยนสถานะภายใน การออกแบบเช่นนี้ลด race condition เพราะสถานะของแต่ละ actor ถูกเปลี่ยนโดย thread เดียวในแต่ละขณะ

ข้อดีคือ ง่ายต่อการ reason และขยายออกไปยังหลายเครื่อง ข้อเสียคือ messages อาจถูกหน่วงหรือส่งซ้ำ ดังนั้นระบบต้องมี timeout, idempotency และกลไก recovery

## ที่มาและใบอนุญาต
แปลและขยายจากบทความภาษาอังกฤษ “Actor Model” โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้สัญญาอนุญาต CC BY-NC 4.0 — ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/distributed/actor.md
