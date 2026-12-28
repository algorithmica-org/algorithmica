---
title: Mergesort Tree
draft: true
---

## โจทย์

กำหนดอาร์เรย์ $a_0,\ldots,a_{n-1}$ และต้องตอบ $q$ คำถาม:

- $?\ l,\ r,\ x$ — จำนวนองค์ประกอบในช่วง $a_l,\ldots,a_r$ ที่มีค่าน้อยกว่า $x$

## วิธีแก้

หากซับอาร์เรย์เรียงลำดับแล้ว สามารถนับจำนวนค่า ที่น้อยกว่า $x$ ได้ในเวลา $O(\log n)$ ด้วย [การค้นหาแบบไบนารี](Бинпоиск "wikilink")

สร้าง [ต้นไม้ช่วง](Дерево_отрезков "wikilink") บนอาร์เรย์นี้ และเก็บเวอร์ชันที่เรียงลำดับแล้วของซับอาร์เรย์ที่สอดคล้องกับแต่ละโหนด เมื่อตอบคำถามจะเดินในต้นไม้ช่วงตามปกติ แต่ในโหนดที่ช่วงอยู่ในคำถามครบถ้วนจะใช้การค้นหาแบบไบนารีบนอาร์เรย์ที่เรียงแล้ว ดังนั้นเวลาตอบแต่ละคำถามเป็น $O(\log^2 n)$

## การสร้าง

ใช้แนวคิดเดียวกับ [การเรียงลำดับแบบผสาน](Сортировка_слиянием "wikilink") ซึ่งเป็นที่มาของชื่อ สำหรับแต่ละโหนดเก็บสำเนาของซับอาร์เรย์ที่โหนดนั้นรับผิดชอบ

หากโหนดรับผิดชอบช่วงความยาวหนึ่ง อาร์เรย์ของโหนดนั้นเรียงลำดับอยู่แล้ว หากอาร์เรย์ของโหนดลูกทั้งสองเรียงลำดับแล้ว สามารถผสานเป็นอาร์เรย์ของโหนดพ่อแม่ได้ในเวลาช่วงเชิงเส้น

## เวลาในการทำงานและหน่วยความจำ

แต่ละองค์ประกอบของอาร์เรย์จะปรากฏใน $O(\log n)$ อาร์เรย์ ตามเส้นทางจากใบไปยังราก โครงสร้างจึงใช้หน่วยความจำ $O(n\log n)$ การสร้างใช้เวลา $O(n\log n)$ (ดู [ที่นี่](Сортировка_слиянием#Асимптотика "wikilink")) และการตอบแต่ละคำถามใช้เวลา $O(\log^2 n)$

``` c++ numberLines
struct segtree {
    vector<int> val;
};

segtree t[4 * MAXN];

void build(int v, int tl, int tr) {
    if (tl + 1 == tr) {
        t[v].val.push_back(a[tl]);
        return;
    }
    int tm = (tl + tr) / 2;
    build(2 * v, tl, tm);
    build(2 * v + 1, tm, tr);
    t[v].val.resize(t[2 * v].val.size() + t[2 * v + 1].val.size());
    merge(t[2 * v].val.begin(), t[2 * v].val.end(),
              t[2 * v + 1].val.begin(), t[2 * v + 1].val.end(),
              t[v].val.begin());
}

int get(int v, int tl, int tr, int l, int r, int x) {
    if (tl >= r || l >= tr) {
        return 0;
    }
    if (l <= tl && tr <= r) {
        return lower_bound(t[v].val.begin(), t[v].val.end(), x - 1) - t[v].val.begin();
    }
    int tm = (tl + tr) / 2;
    return get(2 * v, tl, tm, l, r, x) + get(2 * v + 1, tm, tr, l, r, x);
}
```

เวอร์ชันของโจทย์ที่มีคำขอเปลี่ยนแปลงค่าจะต้องใช้ [โครงสร้างข้อมูลที่ซับซ้อนยิ่งขึ้น](Двумерные_структуры_данных "wikilink").

[หมวดหมู่:บันทึก](Категория:Конспект "wikilink") [หมวดหมู่:โครงสร้างข้อมูลสำหรับการสอบถามบนช่วง](Категория:Структуры_данных_для_запросов_на_отрезке "wikilink")

ที่มา: [Algorithmica ฉบับรัสเซีย](https://github.com/algorithmica-org/algorithmica/blob/master/content/thai/russian/cs/segment-tree/mergesort-tree.md) โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้ [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/cs/segment-tree/mergesort-tree.md
