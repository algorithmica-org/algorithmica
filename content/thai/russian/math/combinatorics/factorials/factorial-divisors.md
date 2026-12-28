---
title: การหากำลังของตัวหารในแฟกทอเรียล
authors:
- Maksim Ivanov
---

ให้จำนวน $n$ และ $k$ ต้องการหาว่าตัวหาร $k$ เข้าอยู่ใน $n!$ เป็นกำลังเท่าใด นั่นคือหาค่า $x$ ที่มากที่สุดซึ่ง $n!$ หารลงตัวด้วย $k^x$

## กรณี $k$ เป็นจำนวนเฉพาะ

ในผลคูณ $n!=1\cdot2\cdots n$ ทุกพจน์ที่ $k$ หารลงตัวจะเพิ่มกำลังของ $k$ หนึ่ง มี $\lfloor n/k\rfloor$ พจน์เช่นนี้ ทุกพจน์ที่ $k^2$ หารลงตัวจะเพิ่มอีกหนึ่ง มี $\lfloor n/k^2\rfloor$ พจน์ และทำเช่นนี้ต่อไป ดังนั้น

$$x=\left\lfloor\frac nk\right\rfloor+\left\lfloor\frac n{k^2}\right\rfloor+\left\lfloor\frac n{k^3}\right\rfloor+\cdots.$$

เฉพาะพจน์ประมาณ $\log_k n$ แรกเท่านั้นที่ไม่เป็นศูนย์ อัลกอริทึมจึงทำงานใน $O(\log_k n)$:

```text
int fact_pow (int n, int k) {
    int res = 0;
    while (n) {
        n /= k;
        res += n;
    }
    return res;
}
```

## กรณี $k$ เป็นจำนวนประกอบ

ไม่สามารถใช้สูตรเดียวกันโดยตรงได้ ให้แยกตัวประกอบ $k=\prod p_i^{q_i}$ คำนวณกำลังของแต่ละจำนวนเฉพาะ $p_i$ ใน $n!$ แล้วตอบสุดท้ายคือ

$$\min_i\left\lfloor\frac{\operatorname{Ans}_i}{q_i}\right\rfloor.$$

ถ้าแยกตัวประกอบแบบธรรมดาใน $O(\sqrt k)$ ความซับซ้อนรวมจึงเป็น $O(\sqrt k)$ บวกกับส่วนคำนวณกำลัง

*ที่มาต้นฉบับ: [Russian Algorithmica](https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/math/combinatorics/factorials/factorial-divisors.ru.md) โดย Sergey Slotin / Algorithmica, CC BY-SA 4.0*
