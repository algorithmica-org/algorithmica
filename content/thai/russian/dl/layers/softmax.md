---
title: Softmax
---

Softmax เป็นฟังก์ชันที่แปลงเวกเตอร์ของค่าคะแนน (logits) ใด ๆ ให้เป็น การกระจายความน่าจะเป็น:

$$ \sigma(x)_k = \frac{e^{x_k}}{\sum_i e^{x_i}} $$

คุณสมบัติสำคัญ:

* ทุกองค์ประกอบมีค่าไม่เป็นลบ
* ผลรวมของทุกองค์ประกอบเท่ากับ 1

Softmax มักใช้เป็นชั้นสุดท้ายในงานจำแนก (classification) เพื่อให้โมเดลส่งออกความน่าจะเป็นของแต่ละคลาส ใน PyTorch ใช้ `nn.Softmax()` หรือ `nn.LogSoftmax()`

*ที่มา: ต้นฉบับภาษารัสเซียจาก Algorithmica โดย Sergey Slotin / Algorithmica ใช้ภายใต้สัญญาอนุญาต CC BY-SA 4.0 — https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/dl/layers/softmax.ru.md*
