---
title: ทฤษฎีบทขนาดเล็กของเฟอร์มา
---

**ทฤษฎีบท.** $a^p\equiv a\pmod p$ สำหรับทุก $a$ ที่ไม่หารด้วย $p$

## การพิสูจน์แรก

(ไม่จำเป็นสำหรับความเข้าใจ สามารถข้ามได้)

$$\begin{aligned}
a^p&=(\underbrace{1+1+\ldots+1+1}_{a\text{ ครั้ง}})^p\\
&=\sum_{x_1+\cdots+x_a=p}\frac{p!}{x_1!x_2!\cdots x_a!}\\
&\equiv P(p,0,\ldots,0)+\cdots+P(0,0,\ldots,p)\\
&=a
\end{aligned}$$

ที่นี่ $P(x_1,\ldots,x_n)$ คือสัมประสิทธิ์ multinomial ซึ่งเป็นจำนวนครั้งที่พจน์ $a_1^{x_1}\cdots a_n^{x_n}$ ปรากฏเมื่อขยาย $(a_1+\cdots+a_n)^k$ สัมประสิทธิ์ทั้งหมดที่ไม่หารด้วย $p$ หายไป modulo $p$ เหลือเฉพาะพจน์ที่ตัวแปรหนึ่งมีค่า $p$

เมื่อ “หาร” ทั้งสองข้างด้วย $a$ สองครั้งจะได้

$$a^p\equiv a\implies a^{p-1}\equiv1\implies a^{p-2}\equiv a^{-1}.$$

ดังนั้น $a^{p-2}$ ทำตัวเหมือน inverse ของ $a$ และสามารถคำนวณได้ใน $O(\log p)$ ด้วยการยกกำลังแบบทวิภาค

## การพิสูจน์ที่สอง

พิจารณาจำนวน $a,2a,3a,\ldots,(p-1)a$ modulo $p$ เซตนี้มีทุกส่วนเหลือ ตั้งแต่ $1$ ถึง $p-1$ เมื่อคูณทั้งหมดจะได้

$$a\cdot2a\cdot3a\cdots(p-1)a\equiv1\cdot2\cdot3\cdots(p-1)\pmod p,$$

$$(p-1)!a^{p-1}\equiv(p-1)!\pmod p.$$

เนื่องจาก $p$ เป็นจำนวนเฉพาะ $(p-1)!$ จึง coprime กับ $p$ และตัดออกได้ ได้

$$a^{p-1}\equiv1\pmod p.$$

*ที่มาต้นฉบับ: [Russian Algorithmica](https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/math/number-theory/little-fermat.md) โดย Sergey Slotin / Algorithmica, CC BY-SA 4.0*
