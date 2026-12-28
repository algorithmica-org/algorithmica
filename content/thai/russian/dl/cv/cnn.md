---
title: โครงข่ายประสาทแบบคอนโวลูชัน
---

โครงข่ายประสาทแบบคอนโวลูชัน (Convolutional Neural Network — CNN) ถูกออกแบบมาโดยเฉพาะสำหรับข้อมูลที่มีโครงสร้างเป็นกริด เช่น ภาพ ส่วนประกอบหลัก:

* **Convolutional layer**: ใช้เคอร์เนลเลื่อนผ่านภาพเพื่อตรวจจับคุณลักษณะในพื้นที่ เช่น ขอบ มุม หรือรูปแบบ
* **Pooling layer**: ลดขนาดเชิงพื้นที่ (เช่น max pooling) ช่วยลดการคำนวณและเพิ่มความทนทานต่อการเลื่อนตำแหน่ง
* **Fully connected layer**: มักอยู่ส่วนท้ายเพื่อทำการจำแนก

ข้อได้เปรียบสำคัญของ CNN คือการใช้งานร่วมกันของน้ำหนัก (weight sharing) และการเรียนรู้คุณลักษณะตามลำดับชั้น (hierarchical features) ทำให้ CNN เป็นมาตรฐานในงานการมองเห็นด้วยคอมพิวเตอร์

*ที่มา: ต้นฉบับภาษารัสเซียจาก Algorithmica โดย Sergey Slotin / Algorithmica ใช้ภายใต้สัญญาอนุญาต CC BY-SA 4.0 — https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/dl/cv/cnn.ru.md*
