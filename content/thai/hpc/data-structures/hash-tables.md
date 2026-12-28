---
title: Hash Tables
weight: 8
draft: true
---

## Hash Tables

----

### Chaining

ใช้ linked list หรืออาร์เรย์ที่ขยายได้หลายเส้นเพื่อเก็บรายการที่แฮชลงช่องเดียวกัน

----

### Open Addressing

มีจำนวนช่องคงที่และฟังก์ชัน hash $f_i(x)$ ที่บอกว่าต้องไปดูช่องใดในขั้นตอนที่ $i$

----

การใช้ cyclic array:

```cpp
struct hashmap {
    const int size = (1<<24);
    int a[size] = {-1}, b[size];

    static inline int h(int x) { return (x^179)*7; }

    void add(int x, int y) {
        int k = h(x) % size;
        while (a[k] != -1 && a[k] != x)
            k = (k + 1) % size;
        a[k] = x, b[k] = y; 
    }

    int get(int x) {
        for (int k = h(x) % size; a[k] != -1; k = (k + 1) % size)
            if (a[k] == x)
                return b[k];
        return -1;
    }
};
```

ทั้งสองแบบมีความซับซ้อนเชิง asymptotics เท่ากัน แต่ความเร็วจริงต่างกันประมาณ 2–3 เท่า

----

![](https://upload.wikimedia.org/wikipedia/commons/1/1c/Hash_table_average_insertion_time.png =500x)

ข้อเสียเพียงอย่างเดียวคือต้อง rehash บ่อยขึ้นเมื่อ load factor เพิ่มขึ้น

## ที่มาและใบอนุญาต
แปลจากบทความภาษาอังกฤษ “Hash Tables” โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้สัญญาอนุญาต CC BY-NC 4.0 — ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/data-structures/hash-tables.md