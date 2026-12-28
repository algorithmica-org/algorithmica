---
title: เมตริกการจำแนกประเภท
---

ข้อผิดพลาดในการจำแนกประเภทมี **False Positive** และ **False Negative** ในสถิติ ข้อผิดพลาดแบบแรกเรียกว่า type I error และแบบหลังเรียกว่า type II error

../img/errors.png

## Accuracy

$$\text { accuracy }=\frac{T P+T N}{T P+T N+F P+F N}$$

**Accuracy** คือสัดส่วนของคำตอบที่ถูกต้องจากอัลกอริทึม เมตริกนี้ไร้ประโยชน์ในโจทย์ที่คลาสมีจำนวนไม่เท่ากัน

## Precision

$$\text { precision }=\frac{T P}{T P+F P}$$

**Precision** คือสัดส่วนของวัตถุที่ classifier ระบุว่าเป็น positive และที่จริงแล้วเป็น positive จริง

## Recall

$$\text { recall }=\frac{T P}{T P+F N}$$

**Recall** คือสัดส่วนของวัตถุใน positive class จากวัตถุ positive class ทั้งหมด

*Recall* แสดงความสามารถของอัลกอริทึมในการตรวจจับ class นั้นโดยรวม ส่วน *precision* แสดงความสามารถในการแยก class นั้นจาก class อื่น

## F-measure

$$F_{\beta}=\left(1+\beta^{2}\right) \cdot \frac{\text { precision } \cdot \text { recall }}{\left(\beta^{2} \cdot \text { precision }\right)+\text { recall }}$$

**F-measure** (โดยทั่วไปคือ $F_{\beta}$) คือค่าเฉลี่ยฮาร์มอนิกของ *precision* และ *recall*

$\beta$ กำหนดน้ำหนักของ precision ในเมตริก และเมื่อ $\beta=1$ จะเป็นค่าเฉลี่ยฮาร์มอนิก โดยมีตัวคูณ 2 เพื่อให้เมื่อ *precision* = 1 และ *recall* = 1 แล้ว $F_{1}=1$

**F-measure** จะสูงสุดเมื่อ precision และ recall เท่ากับหนึ่ง และเข้าใกล้ศูนย์หากสมาชิกตัวใดตัวหนึ่งเข้าใกล้ศูนย์ เพราะค่าเฉลี่ยฮาร์มอนิก ต่างจากค่าเฉลี่ยเลขคณิต จะเข้าใกล้ศูนย์เมื่อค่าอย่างน้อยหนึ่งค่าเข้าใกล้ศูนย์

## ROC-AUC

**ROC AUC** คือพื้นที่ (Area Under Curve) ใต้ error curve (Receiver Operating Characteristic curve) เส้นโค้งนี้เป็นเส้นจาก (0,0) ถึง (1,1) ในพิกัด *True Positive Rate (TPR)* และ *False Positive Rate (FPR)*:

$$\begin{aligned}
T P R &=\frac{T P}{T P+F N} \\
F P R &=\frac{F P}{F P+T N}
\end{aligned}$$

::: center
![](../img/errors.png)
:::

## LogLoss

$$\text { logloss }=-\frac{1}{l} \cdot \sum_{i=1}^{l}\left(y_{i} \cdot \log \left(\hat{y}_{i}\right)+\left(1-y_{i}\right) \cdot \log \left(1-\hat{y}_{i}\right)\right)$$

ที่นี่ $\hat{y}$ คือคำตอบของอัลกอริทึมสำหรับวัตถุที่ $i$, $y$ คือ class label ที่แท้จริงของวัตถุที่ $i$ และ $l$ คือขนาดของชุดข้อมูล

สามารถมองว่าการลด *logloss* เป็นการเพิ่ม *accuracy* โดยลงโทษคำทำนายที่ผิด แต่ *logloss* ลงโทษความมั่นใจของ classifier ในคำตอบที่ผิดอย่างรุนแรงมาก

## โจทย์หลายคลาส

แนวทางหลักในการลดโจทย์หลายคลาสเป็นไบนารีคือ:

- **one-vs-all:** $K$ binary classifiers สำหรับแต่ละ class เทียบกับทั้งหมดที่เหลือ
- **all-vs-all:** $C_{K}^{2}$ classifiers สำหรับ class ที่แตกต่างกันเป็นคู่ และผลลัพธ์คือ class ที่ได้คะแนนเสียงมากที่สุด

การลดการวัดคุณภาพเป็นเมตริกการจำแนกประเภทมีสองแนวทางคือ **micro-averaging** และ **macro-averaging**

ให้ชุดข้อมูลประกอบด้วย $K$ classes พิจารณา $K$ ไบนารีโจทย์ โดยแต่ละโจทย์แยก class ของตนออกจากทั้งหมดที่เหลือ สำหรับโจทย์เหล่านี้สามารถคำนวณ $\mathrm{TP}_{k}, \mathrm{FP}_{k}, \mathrm{FN}_{k}, \mathrm{TN}_{k}$

## Micro-averaging {#micro-averaging .unnumbered}

เมื่อทำ *micro-averaging* จะเฉลี่ยค่าดังกล่าวทั่วทุก class ก่อน แล้วจึงคำนวณไบนารีเมตริกสุดท้าย เช่น *precision*, *recall* หรือ *F-measure* ตัวอย่างเช่น *precision* จะคำนวณจาก
$$\operatorname{precision}(a, X)=\frac{\overline{\mathrm{TP}}}{\overline{\mathrm{TP}}+\overline{\mathrm{FP}}}$$
โดยที่ เช่น $\overline{\mathrm{TP}}$ คำนวณได้จาก
$$\overline{\mathrm{TP}}=\frac{1}{K} \sum_{k=1}^{K} \mathrm{TP}_{k}$$

## Macro-averaging {#macro-averaging .unnumbered}

เมื่อทำ *macro-averaging* จะคำนวณเมตริกสุดท้ายสำหรับแต่ละ class ก่อน แล้วจึงเฉลี่ยผลลัพธ์ทั่วทุก class ตัวอย่างเช่น *precision* จะคำนวณดังนี้
$$\operatorname{precision}(a, X)=\frac{1}{K} \sum_{k=1}^{K} \operatorname{precision}_{k}(a, X) ; \quad \text { precision }_{k}(a, X)=\frac{\mathrm{TP}_{k}}{\mathrm{TP}_{k}+\mathrm{FP}_{k}}$$

แหล่งที่มา: [Algorithmica (รัสเซีย)](https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/ml/problems/metrics.md) โดย Sergey Slotin / Algorithmica, CC BY-SA 4.0
