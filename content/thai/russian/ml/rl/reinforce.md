---
title: Policy Gradient
---

Policy gradient เป็นครอบครัวของวิธีการเรียนรู้แบบเสริมกำลังที่ปรับ **policy** โดยตรง แทนที่จะประมาณฟังก์ชันค่า

แนวคิดคือกำหนด parametrized policy $\pi_\theta$ แล้วปรับพารามิเตอร์ $\theta$ ตาม gradient ของ expected return โดยใช้ความน่าจะเป็นของ trajectory ที่สังเกตได้เป็นน้ำหนัก

REINFORCE เป็นอัลกอริทึม policy gradient พื้นฐานที่สุด โดยใช้ผลตอบแทนรวมของ trajectory เป็นสัญญาณในการอัปเดต policy วิธีนี้ง่ายแต่มีความแปรปรวนสูง จึงมักใช้เทคนิคอย่าง baseline เพื่อลดความแปรปรวน

แหล่งที่มา: [Algorithmica (รัสเซีย)](https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/ml/rl/reinforce.ru.md) โดย Sergey Slotin / Algorithmica, CC BY-SA 4.0
