---
title: Dropout
---

Dropout เป็นเทคนิคการทำให้เป็นบรรทัดฐาน (regularization) ที่นิยมใช้ในโครงข่ายประสาทเทียม เพื่อลดปัญหา overfitting

ระหว่างการฝึกโมเดล Dropout จะสุ่มตั้งค่าองค์ประกอบของแอคติเวชันให้เป็นศูนย์ด้วยความน่าจะเป็น $p$ อย่างอิสระต่อกันในแต่ละรอบ ส่งผลให้โหนดไม่พึ่งพากันมากเกินไปและบังคับให้เครือข่ายเรียนรู้การแทนข้อมูลที่แข็งแกร่งกว่า

ใน PyTorch ใช้ `nn.Dropout(p)` Dropout จะทำงานเฉพาะตอน training และถูกปิดตอน inference

*ที่มา: ต้นฉบับภาษารัสเซียจาก Algorithmica โดย Sergey Slotin / Algorithmica ใช้ภายใต้สัญญาอนุญาต CC BY-SA 4.0 — https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/dl/layers/dropout.ru.md*
