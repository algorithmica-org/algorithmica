---
title: Finite Fields
weight: 5
draft: true
---

มี mathematical objects อื่น ๆ ที่ประพฤติตัวเหมือน remainders modulo prime numbers ขึ้นกับ properties ที่ sets ของ objects เหล่านี้รักษา พวกมันถูกเรียกว่า *groups*, *rings* และ *fields*

### Permutations

เราสามารถนิยาม product of permutations เป็นการ apply หนึ่ง permutation กับอีก permutation

operation นี้ associative ดังนั้นเราสามารถใช้ binary exponentiation คำนวณ $n$-th power ใน $O(n \log n)$ เวลา

โดยทั่วไป นี่เรียกว่า *permutation group* และ *groups* คือ sets ของ elements ที่มี operation นิยามบนมัน

### Roots of unity

Complex numbers คือ numbers ของ form $a + bi$ โดยที่ $a$ และ $b$ เป็น real numbers และ $i$ เรียกว่า imaginary one: มันคือจำนวนที่ $i^2 = -1$

Complex numbers มีประโยชน์ใน algebra เพื่อทำงานกับ roots of negative numbers เพราะ $i$ ในบาง sense เท่ากับ $\sqrt{-1}$ เช่นเดียวกับ negative numbers พวกมันไม่ได้อยู่ในโลกจริง แต่มีอยู่แค่ในใจของ mathematicians

วิธีที่สะดวกที่สุดที่จะคิดถึง complex numbers คือ geometrically

*Modulus* ของ complex number เป็น real number $r = \sqrt{a^2 + b^2}$ Geometrically นี่คือความยาวของ vector $(a, b)$

*Argument* ของ complex number เป็น real number $\phi \in (-\pi, \pi]$ ซึ่ง $\tan \phi = \frac{b}{a}$ Geometrically นี่คือมุมระหว่าง vectors $(a, 0)$ และ $(a, b)$

ด้วยวิธีนี้เราสามารถแทน complex number ด้วย polar coordinates:

$$
a + bi = r \cdot ( \cos \phi + i \sin \phi )
$$

)

 เรียกว่า generating root of unity การยกกำลังมันเป็น 1st, 2nd และอื่น ๆ จะ generate ลำดับของ roots ที่จะ cycle หลัง $n$ iterations

$$
w_n = e^{i \tau \frac{n}{n}} = e^{i \tau} = e^{i \cdot 0} = w_0 = 1
$$

ทุกอย่างที่ไม่อยู่บน unit circle จะมี moduli ที่มากเกินไปหรือน้อยเกินไป และทุกอย่างที่ argument ไม่ถูกหารด้วย $w_1$ จะมี argument ที่ off เกินไป

Structures เช่นนี้เรียกว่า *rings* หรือ มากกว่านั้น *finite rings*

### Galois Fields

 remainders เป็น *finite rings* สิ่งที่ทำให้ remainders modulo a prime แตกต่างคือเสมอมี inverse operation สำหรับ multiplication อยู่เสมอ ในกรณีนั้น เรียกว่า *finite fields* แต่ prime numbers ไม่ใช่เซตขนาดเดียวที่สามารถ house a finite field

ปัญหาของการมี finite fields ของ prime numbers คือพวกมันสิ้นเปลืองเมื่อจัดการกับ computers ที่มี power-of-two data

ปรากฏว่าสามารถสร้างฟิลด์ที่มีขนาด $p^k$ สำหรับ Prime $p$ ใด ๆ ได้ สิ่งนี้มีประโยชน์มากสำหรับคอมพิวเตอร์ เพราะคุณสามารถตั้ง $p=2$ และ $k=8$ และหนึ่งไบต์จะเก็บสมาชิกของเซตนี้ได้พอดี

สำหรับ non-prime fields คุณห่างจาก idea ของการใช้ integers และแทนที่จะ encode information เป็น special type of polynomial ก่อนอื่นคุณเลือก *irreducible polynomial* เช่น สำหรับ GF(8) $p(x) = x^3 + x + 1$ เป็นตัวหนึ่ง: มันไม่สามารถ factor เป็น product

คุณนิยาม member ของ set ด้วย coefficients ของ polynomial เนื่องจากทุก coefficient เป็น 0 หรือ 1 จะมี chínhข 256 ตัว

คุณนิยาม addition เป็น xor-ing elements และ multiplication เป็นการคูณ polynomials แล้ว reduce ด้วย irreducible polynomial (ซึ่งทำใน manner คล้าย GCD)

Xor-ing ok computationally แต่แทนที่จะทำ weird multiplication นี้ เราสามารถใช้ข้อเท็จจริงที่ว่า มีไม่มากนัก และ precompute lookup table ของ 256 one-byte entries

ฟังดูซับซ้อน แต่ทุกอย่างทำเพื่อ efficient implementations:

```c++
char log[256], ilog[256];

char add(char x, char y) {
    return x ^ y;
}

char sub(char x, char y) {
    return x ^ y;
}

char mul(char x, char y) {
    return ilog[log[x] + log[y]];
}

char div(char x, char y) {
    return ilog[log[x] - log[y]];
}
```

field เฉพาะนี้เป็นรากฐานของ many cryptographic และ data compression ในความเป็นจริง เมื่อคุณโหลดหน้านี้ คอมพิวเตอร์ของคุณ did a transform ของทุกอย่างที่ถูกสื่อสารเข้าสู่ form นี้

## ที่มาและใบอนุญาต
แปลและขยายจากบทความภาษาอังกฤษ “Finite Fields” โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้สัญญาอนุญาต CC BY-NC 4.0 — ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/number-theory/finite.md

## ภาพประกอบต้นฉบับ

![](../img/permutation.png)

![](../img/complex-plane.png)

![](../img/roots.png)
