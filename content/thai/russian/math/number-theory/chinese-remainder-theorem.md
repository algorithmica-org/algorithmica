---
title: ทฤษฎีบทเหลือของจีน
authors:
- Maksim Ivanov
---

## ข้อความ

ให้ $p=p_1p_2\cdots p_k$ โดยที่ $p_i$ เป็นจำนวนที่ coprime กันเป็นคู่ สำหรับจำนวน $a$ ใด ๆ ที่ $0\le a<p$ ให้คู่ลำดับ $(a_1,\ldots,a_k)$ โดย $a_i\equiv a\pmod{p_i}$:

$$a\Longleftrightarrow(a_1,\ldots,a_k).$$

ความสัมพันธ์ระหว่างจำนวนและคู่ลำดับนี้เป็นแบบหนึ่งต่อหนึ่ง และยังสามารถใช้ดำเนินการแทนการดำเนินการกับจำนวนได้ โดยดำเนินการอย่างอิสระกับแต่ละองค์ประกอบของคู่ลำดับ หาก

$$a\Longleftrightarrow(a_1,\ldots,a_k),\qquad b\Longleftrightarrow(b_1,\ldots,b_k),$$

แล้ว

$$(a+b)\pmod p\Longleftrightarrow((a_1+b_1),\ldots,(a_k+b_k)),$$

$$(a-b)\pmod p\Longleftrightarrow((a_1-b_1),\ldots,(a_k-b_k)),$$

$$(a\cdot b)\pmod p\Longleftrightarrow((a_1b_1),\ldots,(a_kb_k)).$$

ในรูปแบบเดิม ทฤษฎีบทนี้พิสูจน์โดยนักคณิตศาสตร์ชาวจีน Sunzi ประมาณปี 100 ค.ศ. เขาแสดงกรณีพิเศษว่าการแก้ระบบสมการมอดูลาร์สมมูลกับการแก้สมการมอดูลาร์หนึ่งสมการ

### ผลสืบเนื่องจากที่หนึ่ง

ระบบ

$$\begin{cases}x\equiv a_1\pmod{p_1},\\ \ldots,\\x\equiv a_k\pmod{p_k}\end{cases}$$

มีคำตอบหนึ่งเดียว modulo $p$ เมื่อ $p=p_1\cdots p_k$ และ $p_i$ coprime กันเป็นคู่

### ผลสืบเนื่องจากที่สอง

สมการ $x\equiv a\pmod p$ สมมูลกับระบบ $x\equiv a\pmod{p_i}$ สำหรับทุก $i$

## อัลกอริทึมของ Garner

จากทฤษฎีบทนี้สามารถแทนการดำเนินการกับจำนวนด้วยการดำเนินการกับคู่ลำดับของส่วนเหลือใน long arithmetic สามารถเก็บจำนวนใหญ่เป็นอาร์เรย์ของ “จำนวนสั้น” ได้ เช่น ใช้ $1000$ จำนวนเฉพาะแรกอาจแทนจำนวนประมาณ $3000$ หลัก หรือใช้จำนวนเฉพาะใกล้ $10^9$ อาจแทนจำนวนประมาณ $9000$ หลัก แต่ต้องกู้จำนวน $a$ จากคู่ลำดับได้ ซึ่งทำได้และเป็นเอกลักษณ์เมื่อ $0\le a<p_1\cdots p_k$ อัลกอริทึมของ Garner ทำการกู้นี้อย่างมีประสิทธิภาพ

ให้หาคำตอบในรูป mixed radix:

$$a=x_1+x_2p_1+x_3p_1p_2+\cdots.$$

ให้ $r_{ij}$ เป็น inverse ของ $p_i$ modulo $p_j$:

$$r_{ij}=(p_i)^{-1}\pmod{p_j}.$$

แทนลงในสมการแรกได้ $a_1\equiv x_1$ แทนลงในสมการที่สองและตัด $x_1$ กับหารด้วย $p_1$ ได้

$$x_2\equiv(a_2-x_1)r_{12}\pmod{p_2}.$$

ทำเช่นเดียวกันกับสมการที่สาม จะเห็นรูปแบบทั่วไป จึงเขียนเป็นโค้ดได้:

```text
for (int i=0; i<k; ++i) {
    x[i] = a[i];
    for (int j=0; j<i; ++j) {
        x[i] = r[j][i] * (x[i] - x[j]);
        x[i] = x[i] % p[i];
        if (x[i] < 0)  x[i] += p[i];
    }
}
```

คำนวณค่าสัมประสิทธิ์ $x_i$ ได้ใน $O(k^2)$ แล้วกู้ $a$ ด้วย mixed radix formula ด้านบน แม้คำตอบสุดท้ายมักต้องใช้ long arithmetic แต่ค่าสัมประสิทธิ์ยังใช้ประเภทข้อมูลในตัวได้

## การใช้งานใน Java

Java เหมาะสำหรับการใช้งานนี้เพราะมี long arithmetic ในตัวผ่าน `BigInteger` โค้ดด้านล่างรองรับการบวก การลบ การคูณ และจำนวนลบ รวมทั้งการแปลงระหว่างรูปทศนิยมทั่วไปกับระบบมอดูลาร์ ตัวอย่างนี้ใช้ $100$ จำนวนเฉพาะหลัง $10^9$ จึงจัดการจำนวนได้ถึงประมาณ $10^{900}$

```java
final int SZ = 100;
int pr[] = new int[SZ];
int r[][] = new int[SZ][SZ];

void init() {
    for (int x=1000*1000*1000, i=0; i<SZ; ++x)
        if (BigInteger.valueOf(x).isProbablePrime(100))
            pr[i++] = x;
    for (int i=0; i<SZ; ++i)
        for (int j=i+1; j<SZ; ++j)
            r[i][j] = BigInteger.valueOf(pr[i])
                .modInverse(BigInteger.valueOf(pr[j])).intValue();
}
```

คลาส `Number` เก็บส่วนเหลือใน `a[]` และมี constructor จาก `int` หรือ `BigInteger` พร้อมเมทอด `add`, `subtract`, `multiply` และ `bigIntegerValue(boolean can_be_negative)`

สำหรับจำนวนลบ ฟังก์ชันจะเทียบผลลัพธ์กับครึ่งหนึ่งของผลคูณจำนวนเฉพาะทั้งหมด หากเกินครึ่งจะลบด้วยผลคูณนั้น ทำให้ได้แทนจำนวนลบ

*ที่มาต้นฉบับ: [Russian Algorithmica](https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/math/number-theory/chinese-remainder-theorem.ru.md) โดย Sergey Slotin / Algorithmica, CC BY-SA 4.0*
