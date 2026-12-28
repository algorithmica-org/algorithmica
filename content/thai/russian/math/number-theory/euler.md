---
title: ฟังก์ชันออยเลอร์
authors:
- Maksim Ivanov
---

ฟังก์ชันออยเลอร์ $\varphi(n)$ (บางครั้งเขียน $\phi(n)$) คือจำนวนจำนวนตั้งแต่ $1$ ถึง $n$ ที่ coprime กับ $n$ ค่าแรกคือ $\varphi(1)=1$, $\varphi(2)=1$, $\varphi(3)=2$, $\varphi(4)=2$, $\varphi(5)=4$ (A000010 ใน OEIS)

## คุณสมบัติ

สามคุณสมบัติพื้นฐานเพียงพอสำหรับคำนวณค่าทุก $n$:

* ถ้า $p$ เป็นจำนวนเฉพาะ แล้ว $\varphi(p)=p-1$
* ถ้า $p$ เป็นจำนวนเฉพาะและ $a$ เป็นจำนวนธรรมชาติ แล้ว $\varphi(p^a)=p^a-p^{a-1}$
* ถ้า $a,b$ coprime กัน แล้ว $\varphi(ab)=\varphi(a)\varphi(b)$

คุณสมบัติสุดท้ายมาจากทฤษฎีบทเหลือของจีน เพราะ $z$ coprime กับ $ab$ ก็ต่อเมื่อส่วนเหลือ $x,y$ ของมัน modulo $a,b$ เป็น coprime กับ $a,b$ ตามลำดับ และทุกคู่ $(x,y)$ สอดคล้องกับ $z$ หนึ่งเดียว

ดังนั้นถ้า

$$n=p_1^{a_1}p_2^{a_2}\cdots p_k^{a_k}$$

แล้ว

$$\varphi(n)=\prod_i(p_i^{a_i}-p_i^{a_i-1})=n\prod_i\left(1-\frac1{p_i}\right).$$

## การใช้งาน

```text
int phi (int n) {
    int result = n;
    for (int i=2; i*i<=n; ++i)
        if (n % i == 0) {
            while (n % i == 0)
                n /= i;
            result -= result / i;
        }
    if (n > 1)
        result -= result / n;
    return result;
}
```

โค้ดนี้ใช้การแยกตัวประกอบแบบธรรมดาใน $O(\sqrt n)$ ส่วนสำคัญคือการหา factorization ของ $n$ ซึ่งมีอัลกอริทึมที่เร็วกว่า

การประยุกต์ที่รู้จักที่สุดคือทฤษฎีบทของออยเลอร์: ถ้า $a,m$ coprime กันแล้ว

$$a^{\varphi(m)}\equiv1\pmod m.$$

เมื่อ $m$ เป็นจำนวนเฉพาะจะได้ทฤษฎีบทขนาดเล็กของ Fermat $a^{m-1}\equiv1\pmod m$

*ที่มาต้นฉบับ: [Russian Algorithmica](https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/math/number-theory/euler.md) โดย Sergey Slotin / Algorithmica, CC BY-SA 4.0*
