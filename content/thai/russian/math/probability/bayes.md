---
title: ทฤษฎีบทของเบส์
---

ความน่าจะเป็นมีเงื่อนไขของเหตุการณ์ $A$ เมื่อทราบว่าเหตุการณ์ $B$ เกิดขึ้นคือ

$$P(A\mid B)=\frac{P(A\cap B)}{P(B)}.$$

เนื่องจาก $P(A\cap B)=P(B\mid A)P(A)$ จึงได้สูตรของเบส์

$$P(A\mid B)=\frac{P(B\mid A)P(A)}{P(B)}.$$

สูตรนี้ช่วยย้อนจากความน่าจะเป็นของเหตุการณ์เมื่อทราบเงื่อนไข ไปหาความน่าจะเป็นของเงื่อนไขเมื่อทราบว่าเหตุการณ์เกิดขึ้นแล้ว ส่วน $P(B)$ สามารถหาได้จากสูตรความน่าจะเป็นรวม หาก $\Omega=B_1\cup\cdots\cup B_n$ และ $B_i$ ไม่ทับซ้อนกัน:

$$P(A)=\sum_i P(A\mid B_i)P(B_i).$$

*ที่มาต้นฉบับ: [Russian Algorithmica](https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/math/probability/bayes.ru.md) โดย Sergey Slotin / Algorithmica, CC BY-SA 4.0*
