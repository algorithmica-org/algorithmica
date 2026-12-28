---
title: Number Theory
weight: 7
---

ในปี 1940 นักคณิตศาสตร์ชาวอังกฤษ [G. H. Hardy](https://en.wikipedia.org/wiki/G._H._Hardy) ตีพิมพ์บทความชื่อ “[A Mathematician's Apology](https://en.wikipedia.org/wiki/A_Mathematician%27s_Apology)” ซึ่งโต้แย้งว่าคณิตศาสตร์ควรถูกศึกษาเพื่อตัวมันเอง ไม่ใช่เพื่อการประยุกต์ใช้

เช่นเดียวกับคณิตศาสตร์ สาขาวิชาต่าง ๆ ของวิทยาการคอมพิวเตอร์ก็เรียงเป็น continuum: ปลายด้านหนึ่งคือ mathematical logic และ computability theory อีกด้านหนึ่งคือ web programming และการพัฒนาแอปพลิเคชัน ผู้อ่านของหนังสือเล่มนี้น่าจะอยู่ฝั่งประยุกต์ เพราะหนังสือเขียนขึ้นเพื่อแสดงว่า ยังมีนักออกแบบอัลกอริทึมเชิงปฏิบัติอยู่น้อยเกินไปเมื่อเทียบกับ theoretical computer science — และหากคุณมาถึงบทที่ 7 แล้ว คุณก็น่าจะเชื่อข้อสังเกตนี้เช่นกัน

ไม่วาทัศนะส่วนบุคคลจะเป็นอย่างไร เราก็เห็นที่มาของมุมมองของ Hardy ได้ เขาอายุ 62 ปีตอนเขียน และได้เห็นความเสียหายจากสงครามโลกครั้งที่หนึ่งและสงครามโลกครั้งที่สองที่กำลังดำเนินอยู่ ซึ่งรุนแรงขึ้นจากการนำวิทยาศาสตร์มาใช้ในทางทหาร ในฐานะ number theorist Hardy พบความสงบในการทำงานในสาขาที่ “ไร้ประโยชน์” และไม่ต้องเผชิญทางเลือกทางศีลธรรม เขาเขียนว่า:

> Still no one has discovered any warlike purpose to be served by the theory of numbers or relativity, and it seems unlikely that anyone will do so for many years.

อย่างประชดประชัน คำกล่าวนี้ถูกพิสูจน์ว่าผิดไปในอีก 5 ปีต่อมา เมื่อมีการพัฒนาระเบิดปรมาณู ซึ่งจะไม่เกิดขึ้นได้หากไม่มี [ความเข้าใจ](https://en.wikipedia.org/wiki/Einstein%E2%80%93Szil%C3%A1rd_letter) ในทฤษฎีสัมพัทธ์ และความถือกำเนิดของ cryptography ในยุคคอมพิวเตอร์ ซึ่งอาศัย number theory อย่างกว้างขวาง — และด้านการคำนวณของมันคือหัวข้อหลักของบทนี้

## ที่มาและใบอนุญาต
แปลจากบทความภาษาอังกฤษ “Number Theory” โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้สัญญาอนุญาต CC BY-NC 4.0 — ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/number-theory/_index.md
