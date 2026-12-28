---
title: การถดถอยโลจิสติกส์
---

ในบทที่แล้วเราเรียนรู้แก้โจทย์ *regression* ด้วย *linear regression* คำถามที่ตามมาอย่างชัดเจนคือ แล้วจะแก้โจทย์ *classification* ได้อย่างไร ลองขยายโมเดล *linear regression* ไปใช้กับ *classification*

## โมเดล

เริ่มต้นพิจารณาโจทย์ *binary classification*

หากใช้ *linear regression* ทำนาย 0 หรือ 1 โดยตรง และถือว่าค่าที่มากกว่า 0.5 อยู่ใน *class แรก* ค่าที่น้อยกว่าใน *class ที่สอง* จะเป็นอย่างไร

วิธีนี้ไม่คำนึงถึง *ความมั่นใจ* ของโมเดลในคำตอบ เราจะไม่เห็นความแตกต่างระหว่างค่าที่เท่ากับ 0.5 กับค่าที่เท่ากับ 1000 จึงควรเรียนรู้ที่จะได้ **ความน่าจะเป็นที่วัตถุอยู่ใน class 1**

ให้แปลงคำตอบของโมเดลจากช่วง $(-\infty;+\infty)$ เป็นคำตอบในช่วง $(0; 1)$ การแปลงเช่นนี้เรียกว่า **sigmoid**

![](../img/sigmoid.png)

โดยทั่วไปใช้ sigmoid $\sigma(y) = \frac{1}{1 + e^{-y}}$

## ฟังก์ชัน loss

เนื่องจากคำตอบของโมเดลเปลี่ยนไป เราจึงต้องเปลี่ยนฟังก์ชันข้อผิดพลาดด้วย พิจารณาคำทำนายของโมเดลและคำนวณความน่าจะเป็นที่โมเดลจะ “ทาย” คลาสได้ถูกต้องสำหรับวัตถุทั้งหมด:

$$P_{all} = \prod_{i | y_i=1}p_i \prod_{i | y_i=0}(1 - p_i)$$

เราต้องการทำให้ความน่าจะเป็นนี้มีค่าสูงสุด

การทำงานกับผลคูณไม่สะดวก จึงใช้ลอการิทึม

$$\ln{P_{all}} = \sum_{i | y_i=1}\ln{p_i} + \sum_{i | y_i=0}\ln(1 - p_i)$$

หากนำค่าดังกล่าวมาคูณกับ $-1$ จะได้ฟังก์ชัน loss ใหม่ นั่นคือ **Logloss**:

$$Logloss = -\ln{P_{all}} = -\sum_{i | y_i=1}\ln{p_i} - \sum_{i | y_i=0}\ln(1 - p_i)$$

อัลกอริทึมที่อธิบายนี้เรียกว่า **logistic regression** และใช้สำหรับ binary classification

## การจำแนกประเภทหลายคลาส

หากมีโจทย์ multiclass classification กับ **n** คลาส ให้ฝึก logistic regression $n$ ตัว โดย logistic regression ตัวที่ $i$ ทำนายความน่าจะเป็นว่าวัตถุอยู่ใน class ที่ $i$

คำตอบอาจเลือกคลาสที่มีความน่าจะเป็นสูงสุด

แหล่งที่มา: [Algorithmica (รัสเซีย)](https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/ml/models/linear-models/logistic-regression.md) โดย Sergey Slotin / Algorithmica, CC BY-SA 4.0
