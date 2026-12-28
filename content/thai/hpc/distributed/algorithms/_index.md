---
title: Distributed Algorithms
weight: 2
---

Distributed algorithms ศึกษาวิธีให้โหนดที่สื่อสารกันคำนวณผลร่วมกันโดยไม่มีศูนย์กลางที่รู้สถานะทั้งหมด คำถามหลักคือต้องส่งข้อความกี่รอบ ใช้ข้อความขนาดเท่าใด และทนต่อโหนดหรือลิงก์ที่ล้มเหลวได้หรือไม่

ตัวอย่างพื้นฐาน ได้แก่ consensus ซึ่งโหนดตกลงบนค่าเดียวกัน, leader election ซึ่งเลือกโหนดประสานงาน และ consensus ภายใต้ Byzantine faults ที่บางโหนดอาจทำงานผิดพลาดหรือเป็นอันตราย

ผลลัพธ์มักขึ้นกับจำนวนโหนด network diameter และว่าระบบซิงโครนัสหรือ asynchronous

## ที่มาและใบอนุญาต
แปลและขยายจากบทความภาษาอังกฤษ “Distributed Algorithms” โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้สัญญาอนุญาต CC BY-NC 4.0 — ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/distributed/algorithms/_index.md
