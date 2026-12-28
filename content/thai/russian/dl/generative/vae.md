---
title: การเข้ารหัสแบบแปรผัน
---

VAE (Variational Autoencoder) เป็นออโตเอนโคเดอร์แบบความน่าจะเป็น ที่เรียนรู้การกระจายของการแทนแบบแฝง แทนที่จะเข้ารหัสข้อมูลเป็นจุดเดียว VAE จะเข้ารหัสเป็น การกระจาย (เช่น Gaussian) โดยมีค่าเฉลี่ยและความแปรปรวน

การฝึกใช้สองส่วนประกอบ:

* **Reconstruction loss**: ความแตกต่างระหว่างข้อมูลเดิมกับข้อมูลที่สร้างกลับ
* **KL divergence**: บังคับให้การกระจายแฝงใกล้เคียงกับ prior (มักเป็น Gaussian มาตรฐาน)

VAE สร้างตัวอย่างใหม่ได้โดยสุ่มจากการกระจายแฝงแล้วส่งผ่าน decoder ข้อได้เปรียบคือให้ likelihood lower bound ที่ชัดเจน (ELBO) และสามารถสร้างข้อมูลที่หลากหลาย

*ที่มา: ต้นฉบับภาษารัสเซียจาก Algorithmica โดย Sergey Slotin / Algorithmica ใช้ภายใต้สัญญาอนุญาต CC BY-SA 4.0 — https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/dl/generative/vae.ru.md*
