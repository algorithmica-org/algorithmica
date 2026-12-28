---
title: Metric learning
---

Metric learning เป็นแนวทางการเรียนรู้ที่มุ่งสร้างการแทนข้อมูล (embedding) โดยให้ระยะทางในปริภูมิคุณลักษณะสะท้อนความคล้ายคลึงกันของข้อมูลจริง

แทนที่จะ classify คลาสโดยตรง โมเดลจะเรียนรู้ให้จุดของข้อมูลเดียวกันอยู่ใกล้กัน และจุดของคลาสต่างกันอยู่ห่างกัน ฟังก์ชันสูญเสียที่ใช้บ่อย ได้แก่ contrastive loss, triplet loss และ N-pair loss

Metric learning มีประโยชน์ในงาน retrieval, recommendation, face recognition และ clustering โดยเฉพาะเมื่อมีคลาสใหม่เกิดขึ้นหลังการฝึก เพราะสามารถเพิ่มตัวอย่างใหม่เข้าในปริภูมิembedding ได้โดยไม่ต้องฝึก classifier ใหม่ทั้งหมด

*ที่มา: ต้นฉบับภาษารัสเซียจาก Algorithmica โดย Sergey Slotin / Algorithmica ใช้ภายใต้สัญญาอนุญาต CC BY-SA 4.0 — https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/dl/advanced/metric-learning.ru.md*
