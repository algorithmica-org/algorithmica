---
title: ชั้นเชิงเส้น
---

ชั้นเชิงเส้น (Linear layer) คือชั้นพื้นฐานของโครงข่ายประสาทเทียมที่ดำเนินการแปลงเชิงเส้นกับข้อมูลเข้า:

$$ y = Wx + b $$

โดยที่ $W$ คือเมทริกซ์น้ำหนักและ $b$ คือค่าคงที่ (bias) ทั้งสองเป็นพารามิเตอร์ที่โมเดลต้องเรียนรู้

ใน PyTorch ใช้ `nn.Linear(in_features, out_features)` เช่น `nn.Linear(784, 10)` จะแปลงเทนเซอร์ขนาด `(batch_size, 784)` ไปเป็น `(batch_size, 10)`

*ที่มา: ต้นฉบับภาษารัสเซียจาก Algorithmica โดย Sergey Slotin / Algorithmica ใช้ภายใต้สัญญาอนุญาต CC BY-SA 4.0 — https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/dl/layers/linear.ru.md*
