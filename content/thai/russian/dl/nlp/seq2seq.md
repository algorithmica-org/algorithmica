---
title: Seq2seq
---

โมเดล Seq2seq (Sequence-to-Sequence) ถูกออกแบบเพื่อแปลงลำดับ input หนึ่งไปเป็นลำดับ output อีกแบบหนึ่ง เช่น การแปลภาษา การสรุปข้อความ หรือการสนทนา

สถาปัตยกรรมพื้นฐานประกอบด้วย:

* **Encoder**: อ่านลำดับ input และบีบอัดเป็นเวกเตอร์แทน (context vector)
* **Decoder**: สร้างลำดับ output ทีละโทเคนโดยอ้างอิง context vector

เมื่อรวมกับกลไก Attention decoder สามารถอ้างอิงส่วนต่าง ๆ ของ input ได้โดยตรง ทำให้ผลลัพธ์แม่นยำขึ้น โดยเฉพาะกับลำดับที่ยาว

*ที่มา: ต้นฉบับภาษารัสเซียจาก Algorithmica โดย Sergey Slotin / Algorithmica ใช้ภายใต้สัญญาอนุญาต CC BY-SA 4.0 — https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/dl/nlp/seq2seq.ru.md*
