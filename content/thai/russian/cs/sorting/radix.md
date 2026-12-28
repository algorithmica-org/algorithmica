---
title: การเรียงลำดับแบบดิจิทัล
weight: 9
authors:
- เซอร์เกย์ สโลติน
---
การเรียงลำดับแบบดิจิทัลคือวิธีนำแนวคิดของการเรียงลำดับแบบนับ (counting sort) มาประยุกต์ใช้กับคีย์ที่มีขนาดใหญ่

สมมติว่าเราต้องการเรียงลำดับอาร์เรย์ขนาดใหญ่ของ `int` — เช่น มี $10^5$ องค์ประกอบ เราสามารถเรียงลำดับมันก่อนตาม 2 ไบต์แรก (โดยใช้ $\lfloor x / 2^{16} \rfloor$ เป็นคีย์) ด้วยการเรียงลำดับแบบนับอย่างเสถียร จากนั้นจึงนำลำดับที่ได้ไปเรียงตาม 2 ไบต์ถัดไป (โดยใช้ $x \bmod 2^{16}$ เป็นคีย์)

การนำไปใช้ที่อาศัยการนับผ่านอาร์เรย์ของเวกเตอร์:

```cpp
const int c = (1<<16);

void radix_sort(vector<int> &a) {
    int n = (int) a.size();
    vector<int> b[c];

    for (int i = 0; i < n; i++)
        b[a[i] % c].push_back(a[i]);
    
    int k = 0;
    for (int i = 0; i < c; i++) {
        for (size_t j = 0; j < b[i].size(); j++)
            a[k++] = b[i][j];
        b[i].clear();
    }

    for (int i = 0; i < n; i++)
        b[a[i]/c].push_back(a[i]);
    
    k = 0;
    for (int i = 0; i < c; i++)
        for (size_t j = 0; j < b[i].size(); j++)
            a[k++] = b[i][j];
}
```
วิธีนี้สามารถนำไปใช้ทั่วไปกับคีย์ได้ทุกประเภทและทุกขนาด

ที่มา: [Algorithmica ฉบับรัสเซีย](https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/cs/sorting/radix.md) โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้ [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
