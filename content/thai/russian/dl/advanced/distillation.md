---
title: การกลั่นความรู้
---

การกลั่นความรู้ (Knowledge distillation) เป็นเทคนิคถ่ายโอนความสามารถจากโมเดลขนาดใหญ่ที่ฝึกแล้ว (teacher) ไปยังโมเดลขนาดเล็กกว่า (student) โดยไม่จำเป็นต้องฝึก student จากศูนย์อีกครั้ง

แนวคิดหลักคือให้ student เรียนรู้จากทั้งป้ายกำกับจริงและ “soft targets” ของ teacher ซึ่งคือการกระจายความน่าจะเป็นที่มีข้อมูลเกี่ยวกับความเหมือนระหว่างคลาส วิธีนี้ช่วยให้ student ได้รับสัญญาณการเรียนรู้ที่อุดมกว่า hard label เพียงอย่างเดียว

การกลั่นความรู้มีประโยชน์เมื่อต้อง deploy โมเดลบนอุปกรณ์ที่มีทรัพยากรจำกัด เพราะ student มีขนาดเล็ก เร็วกว่า และใช้พลังงานน้อยกว่า teacher

*ที่มา: ต้นฉบับภาษารัสเซียจาก Algorithmica โดย Sergey Slotin / Algorithmica ใช้ภายใต้สัญญาอนุญาต CC BY-SA 4.0 — https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/dl/advanced/distillation.ru.md*
