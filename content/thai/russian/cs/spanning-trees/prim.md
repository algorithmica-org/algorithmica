---
title: อัลกอริทึมของพริม
weight: 2
prerequisites:
  - safe-edge
published: true
---

เลมมาของขอบปลอดภัยระบุว่า เราสามารถสร้างต้นไม้แผ่ที่มีน้ำหนักน้อยที่สุด (ค่าน้อยที่สุด spanning tree) ได้อย่างค่อยเป็นค่อยไป โดยเพิ่มขอบทีละเส้น และแต่ละเส้นเป็นขอบที่เราทราบแน่นอนว่าเป็นขอบที่มีน้ำหนักน้อยที่สุดสำหรับการเชื่อมข้าม cut บางส่วน

วิธีหนึ่งในการใช้หลักข้อนี้คือ *อัลกอริทึมของพริม*:

- เริ่มต้น ต้นไม้ประกอบด้วยโหนดใดก็ได้เพียงหนึ่งโหนด
- ตราบใดที่ยังไม่พบ ค่าน้อยที่สุด spanning tree จะเลือกขอบที่มีน้ำหนักน้อยที่สุดซึ่งออกจากโหนดใดโหนดหนึ่งของต้นไม้ปัจจุบันไปยังโหนดที่เรายังไม่ได้เพิ่ม ขอบดังกล่าวจะถูกเพิ่มเข้ามาในต้นไม้ แล้วทำขั้นตอนเดิมซ้ำจนกว่าจะพบต้นไม้

อัลกอริทึมนี้มีความคล้ายคลึงกับอัลกอริทึมของไดก์สตรามาก เพียงแต่เราเลือกโหนดถัดไปด้วยฟังก์ชันน้ำหนักที่ต่างกัน กล่าวคือ ใช้ค่าน้ำหนักของขอบเชื่อมที่น้อยที่สุด แทนระยะทางรวมจากต้นทางถึงโหนดนั้น

การนำไปใช้อย่างตรงไปตรงมาที่สุดใช้เวลา $O(nm)$ โดยเราจะตรวจสอบขอบทั้งหมดทุกครั้ง:

```c++
const int maxn = 1e5, inf = 1e9;
vector from, to, weight;
bool used[maxn]

// อ่านขอบทั้งหมดลงในอาร์เรย์

used[0] = 1;
for (int i = 0; i < n-1; i++) {
    int opt_w = inf, opt_from, opt_to;
    for (int j = 0; j < m; j++)
        if (opt_w > weight[j] && used[from[j]] && !used[to[j]])
            opt_w = weight[j], opt_from = from[j], opt_to = to[j]
    used[opt_to] = 1;
    cout << opt_from << " " << opt_to << endl;
}
```

การนำไปใช้แบบ $O(n^2)$:

```c++
const int maxn = 1e5, inf = 1e9;
bool used[maxn];
vector< pair<int, int> > g[maxn];
int min_edge[maxn] = {inf}, best_edge[maxn];
min_edge[0] = 0;

// ...

for (int i = 0; i < n; i++) {
    int v = -1;
    for (int u = 0; u < n; u++)
        if (!used[u] && (v == -1 || min_edge[u] < min_edge[v]))
            v = u;

    used[v] = 1;
    if (v != 0)
        cout << v << " " << best_edge[v] << endl;

    for (auto e : g[v]) {
        int u = e.first, w = e.second;
        if (w < min_edge[u]) {
            min_edge[u] = w;
            best_edge[u] = v;
        }
    }
}
```

เช่นเดียวกับอัลกอริทึมของไดก์สตรา เราไม่จำเป็นต้องทำการค้นหาอย่างเป็นเส้นตรงเพื่อหาโหนดที่เหมาะสมที่สุด แต่สามารถรักษาผลการค้นหาไว้ใน priority queue ได้ วิธีนี้ทำให้การนำไปใช้แบบ $O(m \log n)$:

```c++
set< pair<int, int> > q;
int d[maxn];

while (q.size()) {
    v = q.begin()->second;
    q.erase(q.begin());

    for (auto e : g[v]) {
        int u = e.first, w = e.second;
        if (w < d[u]) {
            q.erase({d[u], u});
            d[u] = w;
            q.insert({d[u], u});
        }
    }
}
```

นอกจากนี้ เราไม่ควรลืมวิธีการแบบ $O(n^2)$ เพราะวิธีนี้ทำงานได้ดีกว่าในกราฟที่มีขอบจำนวนมากหรือ dense graphs

แปลจากต้นฉบับภาษารัสเซียของ Algorithmica (Sergey Slotin / Algorithmica) ตามสัญญาอนุญาต CC BY-SA 4.0 ต้นฉบับ: https://github.com/algorithmica-org/algorithmica

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/cs/spanning-trees/prim.md
