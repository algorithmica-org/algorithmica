---
title: ReLU
---

ReLU (Rectified Linear Unit) เป็นฟังก์ชันกระตุ้น (activation function) แบบไม่เป็นเชิงเส้นที่นิยมใช้มากที่สุด:

$$ \mathrm{ReLU}(x) = \max(0, x) $$

ข้อดีของ ReLU:

* ทำให้โครงข่ายสามารถเรียนรู้ความสัมพันธ์ที่ไม่เป็นเชิงเส้นได้
* ช่วยแก้ปัญหาเกรเดียนต์หายไป (vanishing gradient) ได้ดีกว่า sigmoid
* คำนวณง่ายและมีประสิทธิภาพ

ใน PyTorch ใช้ `nn.ReLU()`

*ที่มา: ต้นฉบับภาษารัสเซียจาก Algorithmica โดย Sergey Slotin / Algorithmica ใช้ภายใต้สัญญาอนุญาต CC BY-SA 4.0 — https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/dl/layers/relu.ru.md*
