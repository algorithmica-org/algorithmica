---
title: โมเดลแบบ Flow-based
---

โมเดลแบบ Flow-based (Flow-based models) เป็นโมเดลผลิตเชิงกำเนิดที่เรียนรู้การกระจายความน่าจะเป็นของข้อมูลโดยใช้ การแปลงที่ invert ได้ (invertible transformations)

แนวคิดหลัก: เริ่มจากการกระจายพื้นฐานที่รู้จัก เช่น ปกติแบบ Gaussian แล้วแปลงย้อนกลับผ่านชุดของการแปลงที่ invert ได้ ทำให้สามารถคำนวณ likelihood ของข้อมูลได้แม่นยำ:

$$ \log p(x) = \log p(z) + \log \left|\det \frac{\partial f^{-1}(x)}{\partial x}\right| $$

ข้อดีคือสามารถประเมิน likelihood ได้อย่างตรงไปตรงมา และรองรับการอนุมานและการสร้างข้อมูล ข้อเสียคือการคำนวณ Jacobian determinant อาจ costly กับข้อมูลมิติสูง

*ที่มา: ต้นฉบับภาษารัสเซียจาก Algorithmica โดย Sergey Slotin / Algorithmica ใช้ภายใต้สัญญาอนุญาต CC BY-SA 4.0 — https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/dl/generative/flow.ru.md*
