---
title: หลักการความน่าจะเป็นสูงสุด
---

Maximum Likelihood Estimation (MLE) เป็นวิธีประมาณพารามิเตอร์ $\theta$ ของการกระจายจากข้อมูลที่สังเกตได้

ให้ตัวอย่างสุ่ม $X = (x_1, \dots, x_n)$ ฟังก์ชัน likelihood คือ:

$$P(X \mid \theta) = \prod_{i=1}^{n} P(x_i \mid \theta)$$

MLE เลือก $\hat{\theta}$ ที่ทำให้ likelihood มีค่าสูงสุด:

$$\hat{\theta} = \underset{\theta}{\operatorname{argmax}} \prod_{i=1}^{n} P(x_i \mid \theta)$$

โดยทั่วไปจะใช้ลอการิทึมของ likelihood เพราะผลคูณของความน่าจะเป็นจำนวนมากอาจมีค่าเล็กมากเกินไป และการหาอนุพันธ์ของผลบวกทำได้ง่ายกว่า:

$$\hat{\theta} = \underset{\theta}{\operatorname{argmax}} \sum_{i=1}^{n} \log P(x_i \mid \theta)$$

ตัวอย่างเช่น หากมีลูกเต๋าที่หน้าบางหน้าหนักกว่า และสังเกตการโยน 1000 ครั้ง หน้าที่ปรากฏบ่อยที่สุดมักจะเป็นหน้าที่หนักกว่า ซึ่งสอดคล้องกับหลักการ MLE

แหล่งที่มา: [Algorithmica (รัสเซีย)](https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/ml/stats/maximum-likelihood.ru.md) โดย Sergey Slotin / Algorithmica, CC BY-SA 4.0
