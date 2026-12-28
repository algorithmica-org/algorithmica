---
title: Transfer learning
---

Transfer learning คือการนำความรู้ที่โมเดลเรียนรู้จากงานหนึ่งมาใช้กับอีกงานหนึ่ง โดยมักเริ่มจากโมเดลที่ฝึกมาก่อน (pre-trained model) บนชุดข้อมูลขนาดใหญ่ เช่น ImageNet แล้วปรับแต่ง (fine-tune) บางส่วนหรือทั้งหมดกับชุดข้อมูลของงานใหม่

วิธีนี้ช่วยลดความต้องการข้อมูลป้ายกำกับและเวลาฝึกโมเดล เพราะคุณลักษณะระดับต่ำและกลาง เช่น ขอบ สี และโครงสร้าง แนะนำแล้วในโมเดลต้นทาง

ในการใช้ transfer learning ต้องระวังความแตกต่างของโดเมนและขนาดข้อมูล หากข้อมูลเป้าหมายต่างจากข้อมูลต้นทางมาก อาจต้อง fine-tune หลายชั้นหรือฝึกจากศูนย์บางส่วน

*ที่มา: ต้นฉบับภาษารัสเซียจาก Algorithmica โดย Sergey Slotin / Algorithmica ใช้ภายใต้สัญญาอนุญาต CC BY-SA 4.0 — https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/dl/advanced/transfer-learning.ru.md*
