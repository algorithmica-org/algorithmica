---
title: "การเรียนรู้เชิงลึก"
---

# การเรียนรู้เชิงลึก

บรรยายครั้งที่ 1

Sergey Slotin  
12 กุมภาพันธ์ 2021

---

## การสร้างแบบจำลอง

* พยายามหาฟังก์ชันความสัมพันธ์ระหว่างคุณลักษณะ ($X$) กับตัวแปรเป้าหมาย ($y$)
* ใช้สมมติฐานเกี่ยวกับลักษณะของคำตอบที่สมบูรณ์แบบ เช่น «$y = f_k(x) = kx + \epsilon$ สำหรับบางค่า $k$»
* จากนั้นกำหนด **ฟังก์ชันการสูญเสีย** (loss function) เช่น $l(y') = (y'-y)^2$ และเลือกพารามิเตอร์ของโมเดลที่ทำให้ค่าคาดหวังของมันน้อยที่สุด

---

![](https://sqream.com/wp-content/uploads/2017/03/cpu_vs_gpu-11.png)

---

![](https://ml4a.github.io/images/figures/non_convex_function.png)

*ที่มา: ต้นฉบับภาษารัสเซียจาก Algorithmica โดย Sergey Slotin / Algorithmica ใช้ภายใต้สัญญาอนุญาต CC BY-SA 4.0 — https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/dl/aux/01-intro/slides.ru.md*
