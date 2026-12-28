---
# TODO:обновить реализацию
title: Convex Hull Trick
weight: 3
prerequisites:
- .
---
*บทความนี้เป็นส่วนหนึ่งของ [ชุดบทความ](../). ควรอ่านบทความก่อนหน้าเหล่านี้ทั้งหมดก่อน*

รับสูตรต้นฉบับสำหรับ $f$ แล้วขยายวงเล็บใน `cost`:

$$
\begin{aligned}
f[i, j] &= \min_{k < i} \{ f[k, j-1] + (x_{i-1}-x_k)^2 \}
\\      &= \min_{k < i} \{ f[k, j-1] + x_{i-1}^2 - 2x_{i-1} x_k + x_k^2 \}
\end{aligned}
$$

สังเกตว่า $x_{i-1}^2$ ไม่ขึ้นอยู่กับ $k$ ดังนั้นจึงสามารถแยกออกมาได้ ภายใต้เครื่องหมายหาค่าต่ำสุดจะเหลือเพียง

$$
\underbrace{(f[k, j-1] + x_k^2)}_{a_k}
+
\underbrace{(-2 x_k)}_{b_k} \cdot x_{i-1}
$$

เมื่อจัดกลุ่มใหม่แล้วจะได้ว่าผลิตภัณฑ์ต้นฉบับสามารถเขียนใหม่ได้เป็น

$$
f[i, j] = \min_k \{ (a_k, b_k) \cdot (1, x_{i-1}) \}
$$
โดย «$\cdot$» หมายถึง [ผลคูณเกลี่ยว](/cs/geometry-basic/products).

### อัลกอริทึม

สมมติว่าเราต้องการหา $k$ ที่ดีที่สุดสำหรับ $f[i, j]$ แทนที่จะคำนวณทุกค่าสถานะพลวัตที่เกี่ยวข้องจากเลเยอร์ก่อนหน้า ให้แทนแต่ละค่าสถานะที่คำนวณไว้แล้วด้วยจุด $(a_k, b_k)$ บนระนาบ
เพื่อค้นหาอย่างมีประสิทธิภาพว่าจุดใดในบรรดาจุดเหล่านี้ให้ผลคูณสเกลาร์น้อยที่สุด เราสามารถรักษายัง *เส้นโค้งล่าง* ของจุดเหล่านั้นไว้ได้ โดยเวกเตอร์ $(1, x_{i-1})$ หันขึ้นเสมอ ดังนั้นเราจึงสนใจเฉพาะส่วนนั้นเท่านั้น แล้วใช้การค้นหาทวิภาคบนส่วนนั้นเพื่อหาจุดที่เหมาะสมที่สุด

เนื่องจากจุดต่างๆ จะถูกเพิ่มตามลำดับ $x$ เราจึงสามารถจัดเก็บเส้นโค้งล่างไว้ในสแต็กได้โดยตรง ทำให้การสร้างเส้นโค้งใช้เวลาเชิงเส้น และความซับซ้อนรวมของอัลกอริทึมจึงขึ้นอยู่กับความซับซ้อนของการค้นหาทวิภาค นั่นคือเท่ากับ $O(n m \log n)$
```c++
struct line {
    int k, b;
    line() {}
    line(int a, int _b) { k = a, b = _b; }
    int get(int x) { return k * x + b; }
};

vector<line> lines; // храним прямые нижней огибающей
vector<int> dots; // храним x-координаты точек нижней огибающей
//     ^ первое правило вещественных чисел
//      считаем, что в dots лежит округленная вниз x-координата

int cross(line a, line b) { // считаем точку пересечения
                            // считаем a.k > b.k
    int x = (b.b - a.b) / (a.k - b.k);
    if (b.b < a.b) x--; // боремся с округлением у отрицательных чисел
    return x;
}


void add(line cur) {
    while (lines.size() && lines.back().get(dots.back()) > cur.get(dots.back())) {
        lines.pop_back();
        dots.pop_back();
    }
    if (lines.empty())
        dots.push_back(-inf);
    else 
        dots.push_back(cross(lines.back(), cur));
    lines.push_back(cur);
}

int get(int x) {
    int pos = lower_bound(dots.begin(), dots.end(), x) - dots.begin() - 1;
    return lines[pos].get(x);
}

```
ในกรณีของโจทย์เฉพาะของเรา สามารถปรับอัลกอริทึมให้มีประสิทธิภาพดียิ่งขึ้นอีกได้ หากระลึกได้ว่า $opt[i, j] \leq opt[i][j+1]$ นั่นคือจุดที่เหมาะสมที่สุดจะอยู่ «ทางขวา» เสมอ สิ่งนี้ทำให้สามารถใช้วิธีสองตัวชี้แทนการค้นหาแบบทวิภาค และปรับประสิทธิภาพของวิธีแก้ปัญหาให้เหลือเพียง $O(n m)$ ได้

ที่มา: [Algorithmica ฉบับรัสเซีย](https://github.com/algorithmica-org/algorithmica/blob/master/content/thai/russian/cs/layer-optimizations/convex-hull-trick.md) โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้ [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/cs/layer-optimizations/convex-hull-trick.md
