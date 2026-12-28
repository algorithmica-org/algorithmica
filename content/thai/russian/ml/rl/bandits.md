---
title: Multi-armed Bandits
---

ปัญหา multi-armed bandit เป็นกรณีง่ายของการเรียนรู้แบบเสริมกำลัง Agent ต้องเลือกการกระทำจากตัวเลือกหลายตัว โดยแต่ละตัวให้รางวัลตามความน่าจะเป็นที่ไม่ทราบล่วงหน้า เป้าหมายคือเรียนรู้ที่จะเลือกตัวที่ให้รางวัลเฉลี่ยสูงสุด

ความท้าทายหลักคือ trade-off ระหว่าง **exploration** (ลองตัวเลือกอื่นเพื่อค้นหาข้อมูลเพิ่มเติม) กับ **exploitation** (ใช้ตัวเลือกที่รู้ว่าดีที่สุดแล้ว)

อัลกอริทึมทั่วไป ได้แก่ epsilon-greedy ซึ่งสุ่มเลือกการสำรวจในสัดส่วน epsilon และ upper confidence bound (UCB) ซึ่งเลือกตัวเลือกโดยพิจารณาทั้งค่าเฉลี่ยที่ประมาณได้และความไม่แน่นอน

แหล่งที่มา: [Algorithmica (รัสเซีย)](https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/ml/rl/bandits.ru.md) โดย Sergey Slotin / Algorithmica, CC BY-SA 4.0
