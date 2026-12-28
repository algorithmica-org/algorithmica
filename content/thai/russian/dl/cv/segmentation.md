---
title: การแบ่งส่วนภาพ
---

การแบ่งส่วนภาพ (Image segmentation) คือการกำหนดป้ายกำกับ (class) ให้กับทุกพิกเซลในภาพ แทนที่จะ classify ทั้งภาพเพียงป้ายเดียว งานนี้แบ่งเป็นสองประเภทหลัก:

* **Semantic segmentation**: กำหนดคลาสของทุกพิกเซล เช่น รูปภาพทางการแพทย์หรือภาพดาวเทียม
* **Instance segmentation**: แยกวัตถุแต่ละชิ้นที่อยู่ในภาพ

โมเดลสมัยใหม่เช่น U-Net, DeepLab ใช้โครงสร้าง encoder–decoder โดย encoder บีบอัดข้อมูลและ decoder สร้างแผนที่การแบ่งส่วนกลับคืนมา

*ที่มา: ต้นฉบับภาษารัสเซียจาก Algorithmica โดย Sergey Slotin / Algorithmica ใช้ภายใต้สัญญาอนุญาต CC BY-SA 4.0 — https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/dl/cv/segmentation.ru.md*
