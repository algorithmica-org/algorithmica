---
title: การประมวลผลภาพ
---

การประมวลผลภาพ (Image processing) เป็นขั้นตอนพื้นฐานก่อนนำภาพไปใช้กับโมเดลเรียนรู้เชิงลึก ขั้นตอนที่พบบ่อย ได้แก่:

* **Normalization**: ปรับค่าพิกเซลให้อยู่ในช่วงที่เหมาะสม เช่น $[0, 1]$ หรือ standardization ด้วยค่าเฉลี่ยและส่วนเบี่ยงเบนมาตรฐาน
* **Resizing / Cropping**: ปรับขนาดภาพให้ตรงกับ input ของโมเดล
* **Augmentation**: เพิ่มความหลากหลายของข้อมูลด้วยการหมุน พลิก เลื่อน หรือปรับความสว่าง เพื่อลด overfitting
* **Color space conversion**: เช่นแปลงจาก RGB เป็น grayscale

ใน PyTorch สามารถใช้ `torchvision.transforms` เพื่อดำเนินการเหล่านี้ก่อนส่งข้อมูลเข้าสู่โครงข่าย

*ที่มา: ต้นฉบับภาษารัสเซียจาก Algorithmica โดย Sergey Slotin / Algorithmica ใช้ภายใต้สัญญาอนุญาต CC BY-SA 4.0 — https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/dl/cv/processing.ru.md*
