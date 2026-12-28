---
title: กลไก Attention
---

กลไก Attention ช่วยให้โมเดลสามารถให้น้ำหนักกับส่วนต่าง ๆ ของ input ได้อย่างยืดหยุ่น แทนที่จะบีบข้อมูลทั้งหมดไว้ในเวกเตอร์เดียว

แนวคิดหลัก: ที่ขั้น decoder แต่ละขั้น จะคำนวณคะแนนความเกี่ยวข้อง (attention score) ระหว่างสถานะปัจจุบันกับสถานะทั้งหมดของ encoder แล้วนำมาถ่วงน้ำหนักและรวมกันเป็น context

Attention คือหัวใจของสถาปัตยกรรม Transformer ซึ่งแทนที่ RNN ในงาน NLP สมัยใหม่ส่วนใหญ่ และยังใช้ในงานด้านการมองเห็นด้วยคอมพิวเตอร์อีกด้วย

*ที่มา: ต้นฉบับภาษารัสเซียจาก Algorithmica โดย Sergey Slotin / Algorithmica ใช้ภายใต้สัญญาอนุญาต CC BY-SA 4.0 — https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/dl/nlp/attention.ru.md*
