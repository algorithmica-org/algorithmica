---
title: การเพิ่มประสิทธิภาพการดำเนินการแบบมอดูลาร์
authors:
- อีวาน ซาฟอนอฟ
weight: 100
draft: true
---
ลองพิจารณาว่าจะคำนวณค่าของนิพจน์ภายใต้การหารเอาเศษอย่างไร โดยใช้จำนวนการดำเนินการของโปรเซสเซอร์น้อยที่สุด

หากเราบวกค่าต่าง ๆ ที่ค่าแต่ละค่ามีค่าน้อยกว่า $MOD$ เราสามารถไม่หารเอาเศษ แต่ใช้ $if$ และแทนค่านั้นด้วยการลบได้:

``` c++ numberLines
int res = a + b;
if (res >= MOD) {
    res -= MOD;
}
```

ในบางปัญหาที่ต้องคำนวณผลรวมของการคูณค่าต่าง ๆ ซึ่งค่าแต่ละค่ามีค่าน้อยกว่า $MOD$ การปรับประสิทธิภาพแบบ <i>ที่ไม่ใช่แบบเชิงเส้นเมื่อขนาดข้อมูลเพิ่มขึ้น</i> ต่อไปนี้อาจเป็นประโยชน์
ให้คำนวณการคูณทั้งหมดภายใต้การหารเอาเศษ $MOD^2$ แล้วใช้เทคนิคก่อนหน้าในการหาผลรวมของค่าดังกล่าว จากนั้นจึงหารผลลัพธ์เอาเศษ $MOD$ เพียงครั้งเดียว
กลเม็ดเช่นนี้อาจเป็นประโยชน์ เช่น ในการ [[การคูณเมทริกซ์](Возведение_матрицы_в_степень "wikilink")]
``` c++ numberLines
matrix multiple(matrix& a, matrix &b) {
    int n = a.size();
    int m = b[0].size();
    int k = b.size();
    matrix c(n, m);
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < m; j++) {
            int res = 0;
            for (int t = 0; t < k; t++) {
                res += a[i][t] * b[t][j];
                if (res >= MOD2) {
                   res -= MOD2;
                }
            }
            c[i][j] = res % MOD;
        }
    }
    return res;
}
```

ที่มา: [Algorithmica ฉบับรัสเซีย](https://github.com/algorithmica-org/algorithmica/blob/master/content/thai/russian/cs/modular/modulo-optimization.md) โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้ [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/cs/modular/modulo-optimization.md
