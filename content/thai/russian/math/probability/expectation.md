---
title: ค่าคาดหวังทางคณิตศาสตร์
weight: 2
---

ค่าคาดหวังของตัวแปรสุ่ม $X$ ที่รับค่า $x_1,x_2,\ldots$ คือ

$$E[X]=\sum_x p_X(x)x.$$

สำหรับตัวแปรต่อเนื่องแทนผลบวกด้วยอินทิกรัล $E[X]=\int_{-\infty}^{\infty}x p_X(x)\,dx$

คุณสมบัติสำคัญที่สุดคือความเป็นเชิงเส้น:

$$E[X+Y]=E[X]+E[Y],\qquad E[cX]=cE[X].$$

ไม่จำเป็นต้องสมมติว่า $X$ และ $Y$ เป็นอิสระกัน หากพวกมันเป็นอิสระกัน ยังได้ $E[XY]=E[X]E[Y]$

ความเป็นเชิงเส้นช่วยให้คำนวณค่าคาดหวังของตัวแปรสุ่มซับซ้อนได้ โดยแตกตัวแปรนั้นเป็นผลบวกของตัวชี้วัดอย่างง่าย

*ที่มาต้นฉบับ: [Russian Algorithmica](https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/math/probability/expectation.ru.md) โดย Sergey Slotin / Algorithmica, CC BY-SA 4.0*
