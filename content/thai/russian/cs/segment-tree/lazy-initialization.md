---
title: การก่อสร้างแบบล่าช้า
weight: 5
prerequisites: 
- pointers
- lazy-propagation
---
ลองพิจารณาปัญหาผลรวมบนช่วงย่อยที่เราชื่นชอบอีกครั้ง แต่คราวนี้ดัชนีทั้งหมดไม่ได้อยู่ในขอบเขต $10^5$ หรือ $10^6$ หากแต่อยู่ได้ถึง $10^9$ หรือแม้แต่ $10^{18}$.

ค่าประเมินอสมตยังคงอยู่ในเกณฑ์ที่ยอมรับได้เช่นเดิม:

$$
    \log_2 10^6 \approx 20
\\  \log_2 10^9 \approx 30
\\  \log_2 10^{18} \approx 60
$$

ปัญหาเดียวคือขั้นตอนการสร้างโครงสร้าง ซึ่งใช้เวลาและหน่วยความจำเป็นเส้นตรงตาม $n$

แก้ไขได้โดยไม่ต้องสร้างโหนดทั้งหมดของต้นไม้ตั้งแต่เริ่มต้น เริ่มจากสร้างเฉพาะโหนดรากเท่านั้น แล้วค่อยสร้างโหนดอื่น ๆ ระหว่างการทำงาน เมื่อจำเป็นต้องเขียนค่าที่แตกต่างจากค่าเริ่มต้นลงไปในโหนดนั้น เช่นเดียวกับ [lazy propagation](../lazy-propagation):
```cpp
struct Segtree {
    int lb, rb;
    int s = 0;
    Segtree *l = 0, *r = 0;

    Segtree(int lb, int rb) : lb(lb), rb(rb) {
        // а тут ничего нет
    }

    // создает детей, если нужно
    void extend() {
        if (!l && lb + 1 < rb) {
            int t = (lb + rb) / 2;
            l = new segtree(lb, t);
            r = new segtree(t, rb);
        }
    }
    
    // ...
};
```
ตอนนี้ เราจะดำเนินการแบบเดียวกับที่ทำกับ `push` นั่นคือ ในตอนเริ่มต้นของทุกเมธอด เราจะตรวจสอบว่ามีการสร้างโหนดลูกหรือไม่ และสร้างขึ้นหากยังไม่มี

```cpp
void add(int k, int x) {
    extend();
    s += x;
    if (l) {
        if (k < l->rb)
            l->add(k, x);
        else
            r->add(k, x);
    }
}

int sum(int lq, int rq) {
    if (lb >= lq && rb <= rq)
        return s;
    if (max(lb, lq) >= min(rb, rq))
        return 0;
    extend();
    return l->sum(lq, rq) + r->sum(lq, rq);
}
```
เมธอดลักษณะนี้โดยทั่วไปใช้เฉพาะกับการใช้งานแบบพอยน์เตอร์ อย่างไรก็ตาม เมื่อใช้การจัดทำดัชนี เราสามารถเก็บโหนดไว้ในแฮชเทเบิลแทนอาร์เรย์ได้ คำขอจะใช้เวลาในการประมวลผลนานขึ้น แต่ไม่เปลี่ยนความซับซ้อนเชิงอสมมาตร นอกจากนี้ ไม่ว่ากรณีใด แต่ละคำขอจะต้องใช้ $O(\log n)$ หน่วยความจำเพิ่มเติมสำหรับการสร้างโหนดใหม่ ซึ่งโดยทั่วไปมักทำให้ความซับซ้อนด้านหน่วยความจำเป็น $O(q \log n)$

หากทราบคำขอทั้งหมดล่วงหน้าแล้ว เราสามารถบีบอัดพิกัดของคำขอเหล่านั้นได้ก่อนที่จะประมวลผล ผู้เขียนมักทำดังนี้:
```cpp
vector<int> compress(vector<int> a) {
    vector<int> b = a;
    sort(b.begin(), b.end());
    b.erase(unique(b.begin(), b.end()), b.end());
    for (int &x : a) 
        x = int(lower_bound(b.begin(), b.end(), x) - b.begin());
    return a;
}
```
ในกรณีส่วนใหญ่ การใช้วิธีสร้างแบบไดนามิกก็เหมือนกับการยิงปืนใหญ่ใส่นกกระจอก ลองใช้วิธีที่ง่ายกว่าก่อน บางทีทุกอย่างอาจใส่ลงใน `set` ได้ทั้งหมด

ที่มา: [Algorithmica ฉบับรัสเซีย](https://github.com/algorithmica-org/algorithmica/blob/master/content/thai/russian/cs/segment-tree/lazy-initialization.md) โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้ [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/cs/segment-tree/lazy-initialization.md
