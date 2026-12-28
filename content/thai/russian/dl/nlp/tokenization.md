---
title: การแบ่งโทเคน
---

การแบ่งโทเคน (Tokenization) คือกระบวนการแบ่งข้อความออกเป็นหน่วยย่อยที่เรียกว่า โทเคน (tokens) ซึ่งอาจเป็นคำ ส่วนของคำ หรืออักขระ โทเคนเหล่านี้คือ input พื้นฐานของโมเดลภาษา

วิธีการแบ่งโทเคนที่พบบ่อย:

* **Word-level**: แบ่งตามช่องว่าง เหมาะกับภาษาที่คำแยกชัดเจน เช่น ภาษาอังกฤษ
* **Subword-level**: เช่น BPE (Byte Pair Encoding) หรือ WordPiece ซึ่งแบ่งคำที่ไม่พบในคลังคำเป็นส่วนย่อย ช่วยจัดการคำหายากและคำใหม่ได้ดี
* **Character-level**: แบ่งเป็นรายอักขระ ใช้ทรัพยากรน้อยกว่าแต่ลำดับยาวขึ้น

ในงาน NLP สมัยใหม่ การแบ่งโทเคนต้องสอดคล้องกับ tokenizer ที่โมเดลใช้ เช่น BERT ใช้ WordPiece ส่วน GPT ใช้ BPE

*ที่มา: ต้นฉบับภาษารัสเซียจาก Algorithmica โดย Sergey Slotin / Algorithmica ใช้ภายใต้สัญญาอนุญาต CC BY-SA 4.0 — https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/dl/nlp/tokenization.ru.md*
