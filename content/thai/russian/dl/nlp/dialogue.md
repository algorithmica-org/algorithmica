---
title: ระบบสนทนา
---

ระบบสนทนา (Dialogue system) หรือแชตบอต เป็นโมเดลที่สร้างการตอบกลับในการสนทนากับผู้ใช้ งานนี้อาศัยความเข้าใจบริบทของบทสนทนาทั้งหมด ไม่ใช่แค่ข้อความล่าสุด

แนวทางหลัก:

* **Retrieval-based**: เลือกการตอบกลับจากคลังคำตอบที่เตรียมไว้
* **Generative**: สร้างข้อความตอบกลับใหม่ด้วยโมเดลภาษา เช่น seq2seq หรือ transformer

ระบบสนทนาสมัยใหม่มักใช้โมเดลภาษาขนาดใหญ่ที่ฝึกมาก่อน (pre-trained) แล้วปรับแต่ง (fine-tune) กับข้อมูลสนทนาเฉพาะโดเมน

*ที่มา: ต้นฉบับภาษารัสเซียจาก Algorithmica โดย Sergey Slotin / Algorithmica ใช้ภายใต้สัญญาอนุญาต CC BY-SA 4.0 — https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/dl/nlp/dialogue.ru.md*
