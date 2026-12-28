---
title: ทำไมต้องไปไกลกว่า Big O?
outputs: [Reveal]
---

# Performance Engineering

Sergey Slotin

$x + y$

7 พฤษภาคม 2022

---

### เกี่ยวกับผู้บรรยาย

- อดีต [competitive programmer](https://codeforces.com/profile/sslotin)
- สร้าง [Algorithmica.org](https://ru.algorithmica.org/cs) และร่วมก่อตั้ง "Tinkoff Generation" ([algocode.ru](https://algocode.ru/))
- เขียนหนังสือ [Algorithms for Modern Hardware](https://en.algorithmica.org/hpc/) ซึ่งเป็นพื้นฐานของการบรรยายชุดนี้
- Twitter: [@sergey_slotin](https://twitter.com/sergey_slotin); Telegram: [@bydlokoder](https://t.me/bydlokoder); บัญชีอื่น: @sslotin

----

### เกี่ยวกับ mini-course นี้

- การปรับแต่งอัลกอริทึมระดับต่ำ
- สองวัน รวมหกการบรรยาย
- **วันที่ 1:** สถาปัตยกรรม CPU และ assembly, pipelining, การเขียนโปรแกรม SIMD
- **วันที่ 2:** CPU caches และ memory, binary search, โครงสร้างข้อมูลแบบต้นไม้
- พื้นฐานที่ต้องมี: CS 102 และ C/C++
- ไม่มีการบ้าน แต่สนับสนุนให้คุณลองทำ case studies ด้วยตัวเอง: https://github.com/sslotin/amh-code

---

## บรรยายที่ 0: ทำไมต้องไปไกลกว่า Big O

*(บทที่ 1 ของ AMH)*

---

## แบบจำลองการคำนวณของ RAM

- มีชุด * elementary operations* (อ่าน, เขียน, บวก, คูณ, หาร)
- แต่ละ operation ทำงานตามลำดับและมี *cost* คงที่
- เวลารันประมาณผลรวมของ elementary operations ทั้งหมดถ่วงด้วย costs ของมัน

----

- "elementary operations" ของ CPU เรียกว่า *instructions*
- "costs" ของพวกมันเรียกว่า *latencies* (วัดเป็น cycles)
- Instructions เปลี่ยนสถานะของ CPU ที่เก็บในจำนวน *registers*
- เพื่อแปลงเป็นเวลาจริง ให้บวก latencies ของ instructions ที่ทำงานทั้งหมด แล้วหารด้วย *clock frequency* (จำนวน cycles ที่ CPU เฉพาะทำต่อวินาที) <!-- .element: class="fragment" data-fragment-index="1" -->
- ความเร็วสัญญาณนาฬิกาเปลี่ยนแปลงได้ การนับ cyclew.redd.it/6PIp0RLbdWFGFUOT6tFuufpMlplgWdnXWOmjuqkpMMU.jpg?auto=webp&s=9bed495f3dbb994d7cdda33cc114aba1cock-cycles/

----

### Asymptotic complexity

![](https://en.algorithmica.org/hpc/complexity/ =400x)

เมื่อ $n$ ใหญ่พอ เราสนใจเฉพาะ asymptotic complexity: $O(n) = O(1000 \cdot n)$

$\implies$ costs ของ basic ops ไม่สำคัญ เพราะไม่ส่งผลต่อ complexity <!-- .element: cหรือไม่? <!-- .element: class="fragment" data-fragment-index="2" -->

---
e/Eniac.jpg/640px-Eniac.jpg =500x)

เทอะทะ มีราคาแพง และโดยพื้นฐานช้า (เนื่องจากจำกัดความเร็วของแสง)

----

![](https://researchresearch-news-wordpress-media-live.s3.eu-west-1.amazonaws.com/2022ร่กระจายเร็วขึ้น

----

<style>
.randomname{
    display: flex;
    flex: 1em 5em;
}
</style>

<div class="randomname">

<div style="flex: 1; margin-top: -30px">

![](https://en.algorithmica.org/hpc/complexity/ =450x)    

</div>

<div style="flex: 2">

ไมโครชิปถูก "พิมพ์" บนแผ่นซิลิกอนด้วยกระบวนการที่เรียกว่า [photolithography](https://en.wikipedia.org/wiki/Photolithography):

1. เพาะและตัด [very pure silicon crystal](https://en.wikipedia.org/wiki/Wafer_(electronics))
2. เคลือบชั้น [photoresist](https://en.wikipedia.org/wiki/Photoresist)
3. ยิงด้วยโฟตอนตามรูปแบบที่กำหนด
4. กัด [etch](https://en.wikipedia.org/wiki/Etching_(microfabrication)) ส่วนที่เปิดเผยทางเคมี
5. นำ photoresist ที่เหลือออก

(ยังมีอีก 40-50 ขั้นตอนตลอดหลายเดือนเพื่อทำography ทำให้เกิด:

- ความถี่สัญญาณนาฬิกาที่สูงขึ้น
- ความสามารถในการขยายกำลังการผลิต
- **ต่ำ**ลงมากในการใช้วัสดุและพลังงาน (= ต้นทุนที่ต่ำลง)

----

![](https://upload.wikimedia.org/wikipedia/commons/4/49/MOS_6502AD_4585_top.jpg =500x)

MOS Technology 6502 (1975), Atari 2600 (1977), Apple II (1977), Commodore 64 (1982)

----

ยังมีแนวทางการปรับปรุงที่ชัดเจน: แค่ทำเลนส์ให้แข็งแรงขึ้นและชิปให้เล็กลง

**กฎของมัวร์:** จำนวนทรานซิสเตอร์เพิ่มเป็นสองเท่าทุกสองปี <!-- .element: class="fragment" data-fragment-index="1" -->

----

**Dennard scaling:** ลดขนาดของ die ลง 30%

- เพิ่มทรานซิสเตอร์ density เป็นสองเท่า ($0.7^2 \approx 0.5$)
- เพิ่มขึ้นความเร็วสัญญาณนาฬิกา 40% ($\frac{1}{0.7} \approx 1.4$)
- รักษ overall *power density* ให้เท่าเดิม
  (เรามีขีดจำกัดเชิงกลเกี่ยวกับความร้อนที่ระบายได้)

$\implies$ แต่ละ "generation" ใหม่ควรมี total cost โดยประมาณเท่าเดิม แต่มีความถี่สูงขึ้น 40% และทรานซิสเตอร์สองเท่า

(ซึ่งอาจใช้ เช่น เพื่อเพิ่ม instructions ใหม่หรือเพิ่ม word size) <!-- .element: class="fragm หยุดลง — เนื่องจากปัญหา *leakage*:

- ทรานซิสเตอร์มีขนาดเล็กมาก
- $\implies$ สนามแม่เหล็กของพวกมันเริ่มรบกวนวงจรข้างเคียง
- $\implies$ มีความร้อนที่ไม่จำเป็นและบิตพลิกเป็นครั้งคราว
- $\implies$ ต้องเพิ่มแรงดันเพื่อแก้ปัญหา
- $\implies$ ต้องลดความถี่เพื่อ balance การใช้พลังงาน

----

![](https://en.algorithmica.org/hpc/complexity/ =600x)

ขีดจำกัดของความเร็วสัญญาณนาฬิกา

---

ความถี่สัญญาณนาฬิกาหยุดเพิ่มขึ้น แต่เรายังมีทรานซิสเตอร์เพิ่มเติมให้ใช้:

- **Pipelining:** ซ้อนการทำงานของ sequential instructions เพื่อให้ส่วนต่าง ๆ ของ CPU ยุ่งอยู่เสมอ
- **Out-of-order execution:** ไม่ต้องรอให้ instructions ก่อนหน้าทำงานเสร็จ
- **Superscalar processing:** เพิ่มหน่วยประมวลผลที่ซ้ำกัน
- *M
- **SIMD:** เพิ่ม instructions ที่จัดการข้อมูล block ละ 128, 256 หรือ 512 bits
- **Parallel computing:** เพิ่มหลาย cores ที่เหมือนกันบนชิป
- **Distributed computing:** หลายชิปในเมนบอร์ดหรือหลายคอมพิวเตอร์
- **FPGAs** และ **ASICs:** ใช้ฮาร์ดแวร์ที่ออกแบบเองเพื่อแก้ปัญหาเฉพาะ

----

![](https://en.algorithmica.org/hpc/complexity/ =500x)

สำหรับคอมพิวเตอร์สมัยใหม่ วิธี "นับการดำเนินการทั้งหมด" เพื่อทำนายประสิทธิภาพของอัลกอริทึมคลาดเคลื่อนหลาย order of magnitude

---

### Matrix multiplication

```python
n = 1024

a = [[random.random()
      for row in range(n)]
      for col in range(n)]

b = [[random.random()
      for row in range(n)]
      for col in range(n)]

c = [[0
      for row in range(n)]
      for col in range(n)]

for i in range(n):
    for j in range(n):
        for k in range(n):
            c[i][j] += a[i][k] * b[k][j]
```

ใช้ 630 วินาทีหรือ 10.5 นาทีเพื่อคูณ matrices ขนาด $1024 \times 1024$ ด้วย plain Python

ประมาณ 880 cycles ต่อการคูณ

----

```java
public class Matmul {
    static int n = 1024;
    static double[][] a = new double[n][n];
    static double[][] b = new double[n][n];
    static double[][] c = new double[n][n];

    public static void main(String[] args) {
        Random rand = new Random();

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                a[i][j] = rand.nextDouble();
                b[i][j] = rand.nextDouble();
                c[i][j] = 0;
            }
        }

        for (int i = 0; i < n; i++)
            for (int j = 0; j < n; j++)
                for (int k = 0; k < n; k++)
                    c[i][j] += a[i][k] * b[k][j];
    }
}
```

Java ใช้ 10 วินาที เร็วกว่า 63 เท่า

ประมาณ 13 cycles ต่อการคูณ

----

```c
#define n 1024
double a[n][n], b[n][n], c[n][n];

int main() {
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            a[i][j] = (double) rand() / RAND_MAX;
            b[i][j] = (double) rand() / RAND_MAX;
        }
    }

    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            for (int k = 0; k < n; k++)
                c[i][j] += a[i][k] * b[k][j];
    
    return 0;
}
```

`GCC -O3` ใช้ 9 วินาที แต่ถ้าเพิ่ม `-march=native` และ `-ffast-math` คอมไพเลอร์จะ vectorize โค้ดและเวลาลดลงเหลือ 0.6 วินาที

----

```python
import time
import numpy as np

n = 1024

a = np.random.rand(n, n)
b = np.random.rand(n, n)

start = time.time()

c = np.dot(a, b)

duration = time.time() - start
print(duration)
```

BLAS ใช้ประมาณ 0.12 วินาที
(เร็วกว่า auto-vectorized C ประมาณ 5 เท่า และเร็วกว่า plain Python ประมาณ 5250 เท่า)

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Why Go Beyond Big O?](https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/slides/01-intro/_index.md) — Sergey Slotin / Algorithmica, CC BY-NC 4.0