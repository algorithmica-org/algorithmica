---
title: Binary Exponentiation
weight: 2
---

ใน modular arithmetic (และ computational algebra โดยทั่วไป) มักต้องยกจำนวนขึ้นกำลัง $n$ — เพื่อทำ [modular division](../number-theory/modular/#modular-division), [primality tests](../number-theory/modular/#fermats-theorem), หรือคำนวณค่าทาง combinatorics — และมักต้องการใช้น้อยกว่า $\Theta(n)$ การดำเนินการ

*Binary exponentiation* หรือ *exponentiation by squaring* เป็นวิธีคำนวณกำลัง $n$ ด้วย $O(\log n)$ การคูณ โดยอาศัยข้อสังเกต:

$$
\begin{aligned}
    a^{2k}       &= (a^k)^2
\\  a^{2k + 1}   &= (a^k)^2 \cdot a
\end{aligned}
$$

เพื่อคำนวณ $a^n$ เราสามารถคำนวณ $a^{\lfloor n / 2 \rfloor}$ แบบ recursive ยกกำลังสอง แล้วคูณด้วย $a$ เป็นทางเลือกหาก $n$ เป็นจำนวนคี่ ซึ่งตรงกับ recurrence:

$$
a^n = f(a, n) = \begin{cases}
   1,               && n = 0
\\ f(a, \frac{n}{2})^2,     && 2 \mid n
\\ f(a, n - 1) \cdot a, && 2 \nmid n
\end{cases}
$$

เนื่องจาก $n$ ลดลงอย่างน้อยครึ่งหนึ่งทุกสอง recursive transitions ความลึกของ recurrence และจำนวนการคูณรวมจะไม่เกิน $O(\log n)$

### Recursive Implementation

เมื่อมี recurrence แล้ว การ implement อัลกอริทึมเป็น recursive function ที่ match กรณีต่าง ๆ จึงเป็นธรรมชาติ:

```c++
const int M = 1e9 + 7; // modulo
typedef unsigned long long u64;

u64 binpow(u64 a, u64 n) {
    if (n == 0)
        return 1;
    if (n % 2 == 1)
        return binpow(a, n - 1) * a % M;
    else {
        u64 b = binpow(a, n / 2);
        return b * b % M;
    }
}
```

ในการวัดประสิทธิภาพ เราใช้ $n = m - 2$ เพื่อคำนวณ [multiplicative inverse](../number-theory/modular/#modular-division) ของ $a$ modulo $m$:

```c++
u64 inverse(u64 a) {
    return binpow(a, M - 2);
}
```

เราใช้ $m = 10^9+7$ ซึ่งเป็น modulo ที่นิยมใน competitive programming เพื่อคำนวณ checksums ใน combinatorial problems เพราะเป็น prime (อนุญาต inverse ผ่าน binary exponentiation), มีขนาดเพียงพอ, การบวกไม่ overflow `int`, การคูณไม่ overflow `long long` และพิมพ์ง่ายเป็น `1e9 + 7`

เนื่องจากใช้เป็น compile-time constant คอมไพเลอร์จึง optimize modulo โดย [แทนที่ด้วยการคูณ](/hpc/arithmetic/division/) (แม้ไม่ใช่ compile-time constant ก็ยังถูกกว่าเมื่อคำนวณ magic constants ด้วยมือครั้งเดียวแล้วใช้ fast reduction)

เส้นทาง execution — และดังนั้น running time — ขึ้นกับค่าของ $n$ สำหรับค่า $n$ นี้ implementation พื้นฐานใช้เวลาประมาณ 330ns ต่อการเรียก เนื่องจาก recursion เพิ่ม [overhead](/hpc/architecture/functions/) จึงสมเหตุสมผลที่จะ unroll implementation เป็น iterative procedure

### Iterative Implementation

ผลลัพธ์ของ $a^n$ สามารถแทนเป็นผลคูณของ $a$ ยกกำลังสองต่าง ๆ — ซึ่งตรงกับบิต 1 ใน binary representation ของ $n$ เช่น หาก $n = 42 = 32 + 8 + 2$, แล้ว

$$
a^{42} = a^{32+8+2} = a^{32} \cdot a^8 \cdot a^2 
$$

เพื่อคำนวณผลคูณนี้ เราสามารถวนผ่านบิตของ $n$ โดยรักษาสองตัวแปร: ค่าของ $a^{2^k}$ และผลคูณปัจจุบันหลังพิจารณา $k$ บิตต่ำสุดของ $n$ ในแต่ละขั้น คูณผลคูณปัจจุบันด้วย $a^{2^k}$ หากบิตที่ $k$ ของ $n$ เป็นหนึ่ง และในทุกกรณียกกำลังสอง $a^k$ เพื่อได้ $a^{2^k \cdot 2} = a^{2^{k+1}}$ ที่จะใช้ในรอบถัดไป

```c++
u64 binpow(u64 a, u64 n) {
    u64 r = 1;
    
    while (n) {
        if (n & 1)
            r = res * a % M;
        a = a * a % M;
        n >>= 1;
    }
    
    return r;
}
```

Implementation แบบ iterative ใช้เวลาประมาณ 180ns ต่อการเรียก การคำนวณหนัก ๆ เหมือนเดิม การปรับปรุง mainly มาจาก reduced dependency chain: `a = a * a % M` ต้องเสร็จก่อนที่ loop จะดำเนินการต่อ และตอนนี้สามารถทำงานพร้อมกันกับ `r = res * a % M`

ประสิทธิภาพยังได้ประโยชน์จากการที่ $n$ เป็นค่าคงที่ [ทำให้ทุก branches ทำนายได้](/hpc/pipelining/branching/) และให้ scheduler รู้ล่วงหน้าว่าต้องประมวลผลอะไร อย่างไรก็ตาม compiler ไม่ใช้ประโยชน์จากเรื่องนี้และไม่ unroll loop `while(n) n >>= 1` เราสามารถเขียนใหม่เป็น `for` loop ที่ทำคงที่ 30 iterations:

```c++
u64 inverse(u64 a) {
    u64 r = 1;
    
    #pragma GCC unroll(30)
    for (int l = 0; l < 30; l++) {
        if ( (M - 2) >> l & 1 )
            r = r * a % M;
        a = a * a % M;
    }

    return r;
}
```

สิ่งนี้บังคับให้ compiler สร้างเฉพาะ instructions ที่ต้องการ ลดอีก 10ns และทำให้ running time รวมประมาณ 170ns

สังเกตว่าประสิทธิภาพขึ้นไม่เพียงกับ binary length ของ $n$ แต่ยังกับจำนวน binary 1s ด้วย หาก $n$ เป็น $2^{30}$ จะใช้เวลาน้อยกว่าโดยประมาณ 20ns เพราะไม่ต้องทำการ off-path multiplications

## ที่มาและใบอนุญาต
แปลจากบทความภาษาอังกฤษ “Binary Exponentiation” โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้สัญญาอนุญาต CC BY-NC 4.0 — ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/number-theory/exponentiation.md
