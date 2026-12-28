---
title: การกระจายตัวของความน่าจะเป็น
weight: 1
---

การกระจายตัวของความน่าจะเป็นระบุว่าค่าแต่ละค่าของตัวแปรสุ่มมีความน่าจะเป็นเท่าไร สำหรับตัวแปรไม่ต่อเนื่อง ใช้ฟังก์ชันความน่าจะเป็น $\rho_X(k)=P(X=k)$ สำหรับตัวแปรต่อเนื่องใช้ฟังก์ชันหนาแน่นความน่าจะเป็น $p_X(x)$ ซึ่ง satisfy $\int_{-\infty}^{\infty}p_X(x)\,dx=1$

ฟังก์ชันการกระจายตัวสะสม $F_X(x)=P(X\le x)$ ให้ความน่าจะสะสม และสำหรับตัวแปรต่อเนื่อง $F_X'(x)=p_X(x)$

ตัวอย่างการกระจายที่สำคัญคือการกระจายแบบสม่ำเสมอ การกระจายแบบจอร์จ และการกระจายแบบปกติ การกระจายแบบปกติ $N(\mu,\sigma^2)$ มีหนาแน่น

$$p(x)=\frac{1}{\sigma\sqrt{2\pi}}e^{-\frac{(x-\mu)^2}{2\sigma^2}},$$

มีค่าคาดหวัง $\mu$ และความแปรปรวน $\sigma^2$

*ที่มาต้นฉบับ: [Russian Algorithmica](https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/math/probability/distributions.ru.md) โดย Sergey Slotin / Algorithmica, CC BY-SA 4.0*
