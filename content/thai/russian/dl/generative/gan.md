---
title: GAN (Generative Adversarial Networks)
---

GAN (Generative Adversarial Network) ประกอบด้วยโครงข่ายสองอันที่แข่งขันกัน:

* **Generator**: สร้างตัวอย่างใหม่จาก noise
* **Discriminator**: แยกแยะว่าตัวอย่างนั้นมาจากข้อมูลจริงหรือถูกสร้างโดย generator

ทั้งสองถูกฝึกพร้อมกันเป็นเกม minimax: generator พยายามหลอก discriminator ให้เชื่อว่าของปลอมคือของจริง ขณะที่ discriminator พยายามแยกให้ถูก

GAN สามารถสร้างภาพและข้อมูลที่สมจริงได้ แต่การฝึกอาจไม่เสถียรเนื่องจากปัญหา mode collapse หรือการที่ discriminator แข็งแกร่งเกินไป

*ที่มา: ต้นฉบับภาษารัสเซียจาก Algorithmica โดย Sergey Slotin / Algorithmica ใช้ภายใต้สัญญาอนุญาต CC BY-SA 4.0 — https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/dl/generative/gan.ru.md*
