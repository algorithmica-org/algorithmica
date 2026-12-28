---
title: โครงข่ายแบบวนซ้ำ
---

โครงข่ายประสาทแบบวนซ้ำ (Recurrent Neural Network — RNN) ถูกออกแบบมาสำหรับข้อมูลลำดับ (sequential data) เช่น ข้อความหรือเสียง โดยมีสถานะภายใน (hidden state) ที่ถูกส่งต่อไปยังขั้นถัดไป

รูปแบบทั่วไป:

* **Vanilla RNN**: สถานะใหม่ขึ้นกับสถานะเดิมและ input ปัจจุบัน แต่ประสบปัญหาเกรเดียนต์หายไปหรือระเบิด
* **LSTM / GRU**: เกตควบคุมการไหลของข้อมูลช่วยเก็บข้อมูลระยะยาวได้ดีขึ้น

RNN ประมวลผลลำดับทีละขั้น ทำให้การคำนวณขนาน (parallelism) ทำได้จำกัดเมื่อเทียบกับ Transformer

*ที่มา: ต้นฉบับภาษารัสเซียจาก Algorithmica โดย Sergey Slotin / Algorithmica ใช้ภายใต้สัญญาอนุญาต CC BY-SA 4.0 — https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/dl/nlp/rnn.ru.md*
