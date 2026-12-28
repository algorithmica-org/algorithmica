---
title: ทฤษฎีบทมาสเตอร์
weight: 3
---

ในบทความนี้ เราจะพิสูจน์ทฤษฎีบทสำคัญเกี่ยวกับพฤติกรรมเชิงอสมมตระของปัญหา “แบ่งแล้วแก้” จำนวนมาก ซึ่งปัญหาขนาด $n$ ถูกแบ่งเป็นปัญหา $a$ ปัญหา ที่มีขนาดเล็กลง $b$ เท่า โดยใช้เวลา “รวมผล” ที่ $\Theta(n^c)$

**ทฤษฎีบทมาสเตอร์.** ให้มีความสัมพันธ์เวียนเกิดดังนี้:

$$
T(n) = \begin{cases}
a T(\frac{n}{b}) + \Theta(n^c), & n > n_0
\\ \Theta(1), & n \leq n_0
\end{cases}
$$

แล้ว:

* **ก.** ถ้า $c > \log_b a$ แล้ว $T(n) = \Theta(n^c)$
* **ข.** ถ้า $c = \log_b a$ แล้ว $T(n) = \Theta(n^c \log n)$
* **ค.** ถ้า $c < \log_b a$ แล้ว $T(n) = \Theta(n^{\log_b a})$

---

![ต้นไม้เวียนเกิด](../img/divide-and-conquer.png)

---

**การพิสูจน์.** พิจารณา “ต้นไม้เวียนเกิด” ของความสัมพันธ์นี้ ซึ่งจะมี $\log_b n$ ระดับ ในระดับที่ $k$ จะมี $a^k$ โหนด โดยแต่ละโหนดต้องทำ $\left(\frac{n}{b^k}\right)^c$ การดำเนินการ นำค่าของทุกโหนดบนทุกระดับมาบวกกัน:

$$
T(n) = \sum_{k=0}^{\log_b n} a^k \left(\frac{n}{b^k}\right)^c = n^c \sum_{k=0}^{\log_b n} \left(\frac{a}{b^c}\right)^k
$$

**ก.** ถ้า $c > \log_b a$ แล้ว $\sum (\frac{a}{b^c})^k$ เป็นผลบวกของอนุกรมเรขาคณิตแบบลดลง ซึ่งไม่ขึ้นกับ $n$ และมีค่าเท่ากับค่าคงที่บางค่า ดังนั้น $T(n) = \Theta(n^c)$

**ข.** ถ้า $c = \log_b a$ แล้ว

$$
T(n) = n^c \sum_{k=0}^{\log_b n} \left(\frac{a}{b^c}\right)^k = n^c \sum_{k=0}^{\log_b n} 1^k = \Theta(n^c \log_b n)
$$

**ค.** ถ้า $c < \log_b a$ เนื่องจากผลบวกของอนุกรมมีขนาดเชิงอสมมตระเทียบเท่ากับพจน์ที่มีค่าสูงสุด จึงได้

$$
T(n) = n^c \sum_{k=0}^{\log_b n} \left(\frac{a}{b^c}\right)^k = \Theta\left(n^c \left(\frac{a}{b^c}\right)^{\log_b n}\right) = \Theta\left(n^c \cdot \frac{a^{\log_b n}}{n^c}\right) = \Theta(a^{\log_b n}) = \Theta(n^{\log_b a})
$$

**หมายเหตุ.** ทฤษฎีบทนี้ไม่ได้ให้ข้อมูลเกี่ยวกับการประมาณค่าพฤติกรรมเชิงอสมมตระของ “การรวมผล” อย่างละเอียด ตัวอย่างเช่น ถ้าการรวมผลใช้เวลา $\Theta(n \log n)$ และปัญหาถูกแบ่งเป็นสองส่วนทุกครั้ง พฤติกรรมเชิงอสมมตระจะเท่ากับ:

$$
\sum_{k=0}^{\log n} n \log \frac{n}{2^k}
= \sum_{k=0}^{\log n} n (\log n - k)
= n \sum_{k=0}^{\log n} k
= \Theta (n \log^2 n)
$$

อย่างไรก็ตาม ความสัมพันธ์เวียนเกิดนี้ไม่เข้าหลักเกณฑ์ของทฤษฎีบท หากแทน $c = 1$ และ $c = 1 + \varepsilon$ ตามลำดับ ก็สามารถได้เพียงขอบเขตที่ไม่แน่ชัดคือ $\Omega (n \log n)$ และ $O(n^{1+\varepsilon})$ เท่านั้น สังเกตว่า $n \log n$ และ $n \log^2 n$ มีขนาดเชิงอสมมตระน้อยกว่า $n^{1+\varepsilon}$ ไม่ว่า $\varepsilon$ จะมีค่าเล็กเพียงใดก็ตาม

---

*ที่มาต้นฉบับ: [Russian Algorithmica](https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/cs/complexity/master-theorem.md) โดย Sergey Slotin / Algorithmica, CC BY-SA 4.0*
