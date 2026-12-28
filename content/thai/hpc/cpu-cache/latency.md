---
title: เวลาแฝงของหน่วยความจำ
weight: 2
---

แม้ว่า [bandwidth](../bandwidth) จะเป็นแนวคิดที่ซับซ้อนกว่า แต่ latency กลับสังเกตและวัดได้ง่ายกว่า: เพียงดำเนินการคำขออ่านหรือเขียนอิสระจำนวนมากอย่างต่อเนื่อง และ scheduler ที่สามารถเข้าถึงคำขอเหล่านั้นได้ล่วงหน้า sẽ จัดลำดับใหม่และทำงานซ้อนกัน ทำให้ latency ของคำขอเหล่านั้นถูกซ่อนไว้ และเพิ่ม total throughput ให้สูงสุด

เพื่อวัด *latency* เราจำเป็นต้องออกแบบการทดลองที่ CPU ไม่สามารถ “โกง” ได้ด้วยการรู้ตำแหน่งของหน่วยความจำที่เราจะร้องขอไว้ล่วงหน้า วิธีหนึ่งในการรับประกันสิ่งนี้คือ สร้างการสลับตำแหน่งแบบสุ่มขนาด $N$ ที่สอดคล้องกับ cycle หนึ่งรอบ แล้ววนทำตามการสลับตำแหน่งนั้นซ้ำ ๆ:

```cpp
int p[N], q[N];

// generating a random permutation
iota(p, p + N, 0);
random_shuffle(p, p + N);

// this permutation may contain multiple cycles,
// so instead we use it to construct another permutation with a single cycle
int k = p[N - 1];
for (int i = 0; i < N; i++)
    k = q[k] = p[i];

for (int t = 0; t < K; t++)
    for (int i = 0; i < N; i++)
        k = q[k];
```

เมื่อเปรียบเทียบกับการวนลูปแบบเชิงเส้น การเข้าถึงสมาชิกทุกตัวในอาร์เรย์ด้วยวิธีนี้จะ *ช้ากว่า* — ช้ากว่าหลายลำดับความใหญ่ — นอกจากนี้ยังทำให้ [SIMD](/hpc/simd) เป็นไปไม่ได้ และยัง [stalls the pipeline](/hpc/pipelining) ทำให้เกิดคิวคำสั่งจำนวนมาก ซึ่งทุกคำสั่งรอให้ข้อมูลเพียงชิ้นเดียวถูกดึงจากหน่วยความจำ

รูปแบบประสิทธิภาพแบบนี้เป็นที่รู้จักในชื่อ *pointer chasing* และพบได้บ่อยในโครงสร้างข้อมูล โดยเฉพาะในภาษาระดับสูงที่ใช้ object ใน heap จำนวนมากและ pointer ไปยัง object เหล่านั้น ซึ่งจำเป็นสำหรับ dynamic typing

เมื่อพูดถึง latency การใช้หน่วย cycles หรือ nanoseconds จะสมเหตุสมผลกว่าหน่วย throughput ดังนั้นเราจึงreplace กราฟนี้ด้วยค่าส่วนกลับ:

### Theoretical Latency

อย่างเป็นทางการมากยิ่งขึ้น หากใน hierarchy ของ cache มี $k$ ระดับ โดยมีขนาด $s_i$ และ latency $l_i$ แทนที่จะเท่ากับเวลาการเข้าถึงที่ช้าที่สุด ค่าความหน่วงเฉลี่ย (expected latency) ของมันจะเป็น:

$$
E[L] = \frac{
      s_1 \cdot l_1
    + (s_2 - s_1) \cdot l_2
%    + (s_3 - s_2) \cdot l_3
    + \ldots
    + (N - s_k) \cdot l_{RAM}
    }{N}
$$

หากเราตัดรายละเอียดทั้งหมดก่อนชั้น cache ที่ช้าที่สุดออกไป เราสามารถทำให้สูตรนี้ง่ายลงเหลือเพียง:

$$
E[L] = \frac{N \cdot l_{last} - C}{N} = l_{last} - \frac{C}{N}
$$

เมื่อ $N$ เพิ่มขึ้น ค่าความหน่วงเฉลี่ยจะค่อย ๆ เข้าใกล้ $l_{last}$ และหากเพ่งดูอย่างละเอียด กราฟของ throughput (ค่าผกผันของ latency) ควรมีลักษณะโดยประมาณเหมือนประกอบด้วยไฮเปอร์โบลาไม่กี่รูปที่สลับแกนและปรับขนาดแล้ว:

$$
\begin{aligned}
E[L]^{-1} &= \frac{1}{l_{last} - \frac{C}{N}}
\\        &= \frac{N}{N \cdot l_{last} - C}
\\        &= \frac{1}{l_{last}} \cdot \frac{N + \frac{C}{l_{last}} - \frac{C}{l_{last}}}{N - \frac{C}{l_{last}}}
\\        &= \frac{1}{l_{last}} \cdot \left(\frac{1}{N \cdot \frac{l_{last}}{C} - 1} + 1\right)
\\        &= \frac{1}{k \cdot (x - x_0)} + y_0
\end{aligned}
$$

เพื่อให้ได้ตัวเลข latency จริง เราสามารถนำสูตรแรกมาใช้ซ้ำ ๆ เพื่อหาค่า $l_1$ ต่อด้วย $l_2$ และดำเนินการเช่นนี้เรื่อย ๆ หรืออาจเพียงดูค่าตรงช่วงก่อน cliff — ซึ่งควรมีค่าภายใน 10-15% ของ latency จริง

มีวิธีวัด latency ที่ตรงไปตรงมามากกว่า รวมถึงการใช้ [non-temporal reads](../bandwidth) แต่เกณฑ์มาตรฐานนี้สะท้อนรูปแบบการเข้าถึงข้อมูลในทางปฏิบัติมากกว่า

<!--

E[L] \approx \frac{s_{k} \cdot l_{k} + (N - s_k) \cdot l_{k+1}}{N}
= l_{k+1} - \frac{s_k \cdot (l_{k+1} - l_k)}{N} 

-->

### การปรับ Frequency Scaling

เช่นเดียวกับ bandwidth ค่า latency ของ CPU caches ทุกตัวจะปรับตามความถี่สัญญาณนาฬิกาในสัดส่วนที่เท่ากัน ในขณะที่ RAM ไม่เป็นเช่นนั้น เราสามารถสังเกตความแตกต่างนี้ได้เช่นกันเมื่อเปลี่ยนความถี่โดยเปิดใช้งาน turbo boost

 และ [RAM-specific timings](../mlp) ซึ่งเราจะกล่าวถึงในภายหลัง

## ที่มาของเนื้อหา

ที่มาของเนื้อหา: บทความต้นฉบับภาษาอังกฤษ [Memory Latency](https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/cpu-cache/latency.md) — Sergey Slotin / Algorithmica เผยแพร่ภายใต้ [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)

## ภาพประกอบต้นฉบับ

![](../img/latency-throughput.svg)

![](../img/permutation-latency.svg)

![](../img/permutation-boost.svg)

![](../img/permutation-boost-speedup.svg)
