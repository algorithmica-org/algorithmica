---
title: Extended Euclidean Algorithm
weight: 3
---

[Fermat’s theorem](../number-theory/modular/#fermats-theorem) ช่วยคำนวณ modular multiplicative inverses ผ่าน [binary exponentiation](../number-theory/exponentiation/) ใน $O(\log n)$ การดำเนินการ แต่ใช้ได้เฉพาะกับ prime modulo เท่านั้น มีการขยายความทั่วไปคือ [Euler's theorem](https://en.wikipedia.org/wiki/Euler%27s_theorem) ซึ่งระบุว่า หาก $m$ และ $a$ เป็น coprime, แล้ว

$$
a^{\phi(m)} \equiv 1 \pmod m
$$

โดยที่ $\phi(m)$ คือ [Euler's totient function](https://en.wikipedia.org/wiki/Euler%27s_totient_function) ซึ่งนิยามเป็นจำนวนของ positive integers $x < m$ ที่ coprime กับ $m$ ในกรณีพิเศษเมื่อ $m$ เป็น prime residues ทั้งหมด $m - 1$ ค่าเป็น coprime และ $\phi(m) = m - 1$ จึงได้ Fermat's theorem

สิ่งนี้ช่วยคำนวณ inverse ของ $a$ เป็น $a^{\phi(m) - 1}$ หากรู้ $\phi(m)$ แต่การคำนวณ $\phi(m)$ เองไม่เร็ว: โดยทั่วไปต้องได้ [factorization](/hpc/algorithms/factorization/) ของ $m$ ก่อน มีวิธีทั่วไปกว่านั้นที่ทำโดยปรับ [Euclidean algorithm](/hpc/algorithms/gcd/)

### Algorithm

*Extended Euclidean algorithm* นอกจากหา $g = \gcd(a, b)$ แล้วยังหา integers $x$ และ $y$ ที่ทำให้

$$
a \cdot x + b \cdot y = g
$$

ซึ่งแก้ปัญหาการหา modular inverse เมื่อแทน $b$ ด้วย $m$ และ $g$ ด้วย $1$:

$$
a^{-1} \cdot a + k \cdot m = 1
$$

สังเกตว่า หาก $a$ ไม่ coprime กับ $m$ จะไม่มีคำตอบ เพราะไม่มี integer combination ของ $a$ และ $m$ ที่ได้ค่าอื่นนอกจากพหุคูณของ greatest common divisor

อัลกอริทึมก็ recursive เช่นกัน: คำนวณ coefficients $x'$ และ $y'$ สำหรับ $\gcd(b, a \bmod b)$ แล้วสร้างคำตอบสำหรับคู่ asli numbers เดิม หากมีคำตอบ $(x', y')$ สำหรับคู่ $(b, a \bmod b)$

$$
b \cdot x' + (a \bmod b) \cdot y' = g
$$

ดังนั้นเพื่อได้คำตอบสำหรับอินพุตเริ่มต้น เขียน $(a \bmod b)$ ใหม่เป็น $(a - \lfloor \frac{a}{b} \rfloor \cdot b)$ แล้วแทนลงในสมการข้างต้น:

$$
b \cdot x' + (a - \Big \lfloor \frac{a}{b} \Big \rfloor \cdot b) \cdot y' = g
$$

ตอนนี้จัดTerms ใหม่โดยรวมตาม $a$ และ $b$:

$$
a \cdot \underbrace{y'}_x + b \cdot \underbrace{(x' - \Big \lfloor \frac{a}{b} \Big \rfloor \cdot y')}_y = g
$$

เมื่อเทียบกับนิพจน์เริ่มต้น เราแยกได้ว่าสามารถใช้ coefficients ของ $a$ และ $b$ เป็น $x$ และ $y$ สำหรับค่าเริ่มต้นได้เลย

### Implementation

เรา implement อัลกอริทึมเป็น recursive function เนื่องจาก output ไม่ใช่หนึ่งแต่สาม integers จึงส่ง coefficients เข้าไปโดย reference:

```c++
int gcd(int a, int b, int &x, int &y) {
    if (a == 0) {
        x = 0;
        y = 1;
        return b;
    }
    int x1, y1;
    int d = gcd(b % a, a, x1, y1);
    x = y1 - (b / a) * x1;
    y = x1;
    return d;
}
```

เพื่อคำนวณ inverse เพียงส่ง $a$ และ $m$ แล้วคืน coefficient $x$ ที่อัลกอริทึมพบ เนื่องจากส่งสองจำนวนบวก coefficient หนึ่งจะเป็นบวกและอีกหนึ่งเป็นลบ (ขึ้นกับจำนวน iterations ว่าเป็นคู่หรือคี่) จึงอาจต้องตรวจว่า $x$ ติดลบและบวก $m$ เพื่อได้ residue ที่ถูกต้อง:

```c++
int inverse(int a) {
    int x, y;
    gcd(a, M, x, y);
    if (x < 0)
        x += M;
    return x;
}
```

เวอร์ชันนี้ใช้เวลาประมาณ 160ns — เร็วกว่า 10ns เมื่อเทียบกับการ invert numbers ด้วย [binary exponentiation](../number-theory/exponentiation) เพื่อ optimize เพิ่มเติมสามารถทำให้ iterative คล้ายกัน ซึ่งใช้เวลา 135ns:

```c++
int inverse(int a) {
    int b = M, x = 1, y = 0;
    while (a != 1) {
        y -= b / a * x;
        b %= a;
        swap(a, b);
        swap(x, y);
    }
    return x < 0 ? x + M : x;
}
```

สังเกตว่า ต่างจาก binary exponentiation running time ขึ้นกับค่าของ $a$ เช่น สำหรับค่า $m$ นี้ ($10^9 + 7$) อินพุตที่แย่ที่สุดคือ 564400443 ซึ่งอัลกอริทึมทำ 37 iterations และใช้เวลา 250ns

**แบบฝึกหัด.** ลองปรับเทคนิคเดียวกันสำหรับ [binary GCD](/hpc/algorithms/gcd/#binary-gcd) (แม้จะไม่ได้ performance speedup เว้นแต่คุณจะ optimize เก่งกว่าผู้เขียน)

## ที่มาและใบอนุญาต
แปลจากบทความภาษาอังกฤษ “Extended Euclidean Algorithm” โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้สัญญาอนุญาต CC BY-NC 4.0 — ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/number-theory/euclid-extended.md
