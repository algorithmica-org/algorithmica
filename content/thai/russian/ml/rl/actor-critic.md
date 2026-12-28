---
title: Actor–Critic
---

Actor–Critic เป็นวิธีการเรียนรู้แบบเสริมกำลังที่รวม policy gradient กับการประมาณฟังก์ชันค่า (value function approximation) ไว้ด้วยกัน

**Actor** คือ policy ที่เลือกการกระทำ ส่วน **Critic** ทำหน้าที่ประเมินคุณภาพของการกระทำนั้น โดยประมาณค่า expected return และใช้ผลต่างระหว่างค่าที่ประเมินกับค่าที่สังเกตได้เป็นสัญญาณเรียนรู้

แนวทางนี้ช่วยลดความแปรปรวนของ gradient estimate เมื่อเทียบกับ REINFORCE แบบเดิม และทำให้สามารถเรียนรู้ได้มีประสิทธิภาพมากขึ้นในสภาพแวดล้อมที่มีการโต้ตอบต่อเนื่อง

แหล่งที่มา: [Algorithmica (รัสเซีย)](https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/ml/rl/actor-critic.ru.md) โดย Sergey Slotin / Algorithmica, CC BY-SA 4.0
