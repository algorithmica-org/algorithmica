---
title: การถดถอย
---

อีกประเภทหนึ่งคือ **regression**

ตัวอย่างเช่น เราอาจต้องการใช้ความสูงของพ่อแม่เพื่อทำนายว่าลูกจะสูงเพียงใด โดยทั่วไปมีความสัมพันธ์ว่าลูกของพ่อแม่ที่สูงก็มักจะสูงตามไปด้วย และในทางกลับกัน

กล่าวคือโจทย์ regression แตกต่างจาก classification ตรงที่ target variable เป็นจำนวนจริง

**Training set** ในโจทย์นี้คือชุดของ triples: (ความสูงของพ่อคนที่ 1, ความสูงของแม่คนที่ 2, ความสูงของลูก)

**Test set** คือชุดของ pairs: ความสูงของพ่อคนที่ 1 และความสูงของแม่คนที่ 2

แหล่งที่มา: [Algorithmica (รัสเซีย)](https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/ml/problems/regression.md) โดย Sergey Slotin / Algorithmica, CC BY-SA 4.0
