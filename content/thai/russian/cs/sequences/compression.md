---
title: การบีบอัดพิกัด
authors:
- เซอร์เกย์ สโลติน
weight: -1
date: 2022-04-20
---
บ่อยครั้งที่การแปลงลำดับของตัวเลขหรือออบเจกต์อื่น ๆ ให้เป็นช่วงของจำนวนเต็มแบบต่อเนื่องกันเป็นประโยชน์ — เช่น เพื่อนำองค์ประกอบเหล่านั้นไปใช้เป็นดัชนีในอาร์เรย์หรือโครงสร้างข้อมูลอื่น ๆ

งานนี้เทียบเท่ากับการกำหนดเลขลำดับให้แก่องค์ประกอบในเซต ซึ่งสามารถทำได้ใน $O(n)$ โดยใช้แฮชเทเบิล:

```c++
vector<int> compress(vector<int> a) {
    unordered_map<int, int> m;

    for (int &x : a) {
        if (m.count(x))
            x = m[x];
        else
            m[x] = m.size();
    }

    return a;
}
```

หากต้องการรักษาลำดับ (*ลำดับ*) องค์ประกอบจะได้รับหมายเลขตามลำดับที่ปรากฏเป็นครั้งแรก โดยกำหนดหมายเลขน้อยให้แก่องค์ประกอบที่มีค่าน้อย งานจะซับซ้อนขึ้นเล็กน้อย และมีหลายวิธีในการแก้ปัญหา
อีกวิธีหนึ่งคือจัดเรียงอาร์เรย์ จากนั้นวนซ้ำสองรอบด้วยแฮชเทเบิล—โดยในรอบแรกจะเติมข้อมูลลงในแฮชเทเบิล และในรอบที่สองจะบีบอัดค่าภายในอาร์เรย์นั้นเอง:
```c++
vector<int> compress(vector<int> a) {
    vector<int> b = a;
    sort(b.begin(), b.end());

    unordered_map<int, int> m;

    for (int x : b)
        if (!m.count(x))
            m[x] = m.size();

    for (int &x : a)
        x = m[x];

    return a;
}
```

นอกจากนี้ยังสามารถลบรายการที่ซ้ำกันออกจากอาร์เรย์ที่เรียงลำดับแล้วได้ (ใช้เวลาเชิงเส้น) จากนั้นใช้เพื่อค้นหาดัชนีของแต่ละองค์ประกอบในอาร์เรย์ต้นฉบับด้วยการค้นหาแบบทวิภาค:

```c++
vector<int> compress(vector<int> a) {
    vector<int> b = a;

    sort(b.begin(), b.end());
    b.erase(unique(b.begin(), b.end()), b.end());

    for (int &x : a)
        x = int(lower_bound(b.begin(), b.end(), x) - b.begin());

    return a;
}
```
ทั้งสองวิธีทำงานอยู่ภายใน $O(n \log n)$ ให้เลือกใช้วิธีที่คุณชอบมากกว่า

ที่มา: [Algorithmica ฉบับรัสเซีย](https://github.com/algorithmica-org/algorithmica/blob/master/content/thai/russian/cs/sequences/compression.md) โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้ [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/cs/sequences/compression.md
