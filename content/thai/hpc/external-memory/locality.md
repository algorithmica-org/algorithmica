---
title: Spatial and Temporal Locality
weight: 8
---

เพื่อ precisely assess performance ของอัลกอริทึมใน terms ของ memory operations เราต้องพิจารณา multiple characteristics ของ cache system: จำนวน cache layers, [memory and block sizes](../external-memory/hierarchy) ของแต่ละ layer, exact [strategy](../external-memory/policies) ที่ใช้สำหรับ cache eviction โดยแต่ละ layer และบางครั้ง even details ของ [memory paging](../external-memory/virtual) mechanism

การ abstract away จาก minor details เหล่านี้ช่วยมากในแรก stages ของการออกแบบ algorithms แทนที่จะคำนวณ theoretical cache hit rates มัน often ทำ sense ที่จะ reason เกี่ยวกับ cache performance ใน more qualitative terms

ในบริบทนี้ เราสามารถพูดเกี่ยวกับ degree ของ cache reuse เป็นหลักสอง ways:

- *Temporal locality* หมายถึง repeated access ของเดียวกัน data ภายใน relatively small time period ซึ่ง data likely remains cached ระหว่าง requests
- *Spatial locality* หมายถึงใช้ elements ที่ relatively close กันใน terms ของ memory locations ของพวกมัน ซึ่ง likely fetched ใน same memory block

พูดอีกอย่าง temporal locality คือเมื่อ likely ว่า same memory location จะถูก request อีกเร็ว ๆ นี้ ในขณะที่ spatial locality คือเมื่อ likely ว่า nearby location จะถูก request ทันทีหลัง

ในส่วนนี้ เราจะทำ case studies ไม่กี่ที่จะแสดงว่า high-level concepts เหล่านี้สามารถช่วยใน practical optimization ได้อย่างไร

### Depth-First vs. Breadth-First

พิจารณา divide-and-conquer algorithm เช่น merge sorting มีสอง approaches ในการ implement มัน:

- เราสามารถ implement มันอย่าง recursive หรือ “depth-first” ใน way ที่ normally ทำ: sort left half, sort right half แล้ว merge results
- เราสามารถ implement มันอย่าง iterative หรือ “breadth-first:” do lowest “layer” แรก looping ผ่าน entire dataset และ comparing odd elements กับ even elements จากนั้น merge แรกสอง elements กับที่สองสอง elements ที่สามสองกับที่สี่สอง และอื่น ๆ

มัน seems ว่า second approach more cumbersome แต่ faster — เพราะ recursion always ช้าใช่ไหม?

โดยทั่วไป recursion [indeed ช้า](/hpc/architecture/functions) แต่ไม่ใช่กรณีนี้และ many similar divide-and-conquer algorithms แม้ iterative approach มีข้อได้เปรียบของการทำเพียง sequential I/O recursive approach มี much better temporal locality: เมื่อ segment fit ทั้งหมดใน cache มัน stays มันสำหรับทุก lower layers ของ recursion ส่งผลให้ better access times ในภายหลัง

ในความเป็นจริง เนื่องจากเรต้อง split array เพียง $O(\log \frac{N}{M})$ ครั้งจนกว่านี้จะเกิดขึ้น เราต้อง read $O(\frac{N}{B} \log \frac{N}{M})$ blocks รวมเท่านั้น ในขณะที่ใน iterative approach entire array จะ read จาก scratch $O(\log N)$ ครั้งไม่ว่าว่า นี้ส่งผลให้ speedup ของ $O(\frac{\log N}{\log N - \log M})$ ซึ่งอาจ up to order of magnitude

ในทางปฏิบัติ ยังมี overhead บางอย่างที่เกี่ยวข้องกับ recursion และด้วยเหตุนี้มันสมเหตุสมผลที่ใช้ hybrid algorithms ที่เราไม่ go সবทางลงไป base case และแทนที่จะ switch ไป iterative code บน lower levels ของ recursion

### Dynamic Programming

similar reasoning สามารถ apply กับ implementations ของ dynamic programming algorithms แต่นำไปสู่ reverse result พิจารณา classic *knapsack problem:* ให้ $N$ items ที่มี positive integer costs $c_i$ pick subset ของ items ที่มี maximum total cost ที่ไม่เกิน given constant $W$

วิธี solve มันคือ introduce *state* $f[n, w]$ ซึ่ง correspond กับ maximum total cost ไม่เกิน $w$ ที่สามารถ achieved โดยใช้เฉพาะแรก $n$ items values เหล่านี้สามารถ computed ใน $O(1)$ เวลา per entry หากเราพิจารณา either taking หรือไม่ taking $n$-th item และใช้ previous states ของ dynamic เพื่อทำ optimal decision

Python มี handy `lru_cache` decorator ซึ่งสามารถใช้ implement มันด้วย memoized recursion:

```python
@lru_cache
def f(n, w):
    # check if we have no items to choose
    if n == 0:
        return 0
    
    # check if we can't pick the last item (note zero-based indexing)
    if c[n - 1] > w:
        return f(n - 1, w)
    
    # otherwise, we can either pick the last item or not
    return max(f(n - 1, w), c[n - 1] + f(n - 1, w - c[n - 1]))
```

เมื่อ computing $f[N, W]$ recursion อาจ visit up to $O(N \cdot W)$ different states ซึ่ง asymptotically efficient แต่ค่อนข้างช้าในความเป็นจริง แม้หลัง nullifying overhead ของ Python recursion และ all [hash table queries](../external-memory/policies/#implementing-caching) ที่ required สำหรับ LRU cache เพื่อทำงาน มันยังช้าเพราะมัน does random I/O ตลอด most of execution

สิ่งที่เราสามารถทำแทนคือ create two-dimensional array สำหรับ dynamic และ replace recursion กับ nice nested loop ดังนี้:

```cpp
int f[N + 1][W + 1] = {0}; // this zero-fills the array

for (int n = 1; n <= N; n++)
    for (int w = 0; w <= W; w++)
        f[n][w] = c[n - 1] > w ?
                  f[n - 1][w] :
                  max(f[n - 1][k], c[n - 1] + f[n - 1][w - c[n - 1]]);
```

สังเกตว่าเรา only ใช้ previous layer ของ dynamic เพื่อคำนวณ next one นี่หมายความว่า หากเราสามารถ store หนึ่ง layer ใน cache เราจะต้อง write เพียง $O(\frac{N \cdot W}{B})$ blocks ใน external memory

ยิ่งไปกว่านั้น หากเราต้องการเพียงคำตอบ เรไม่จำเป็นต้องเก็บอาร์เรย์สองมิติทั้งหมด แต่เก็บเพียงเลเยอร์สุดท้าย สิ่งนี้ช่วยให้เราใช้หน่วยความจำเพียง $O(W)$ โดยรักษาอาร์เรย์เดียวที่มี $W$ ค่าลงเพื่อทำให้โค้ดง่ายขึ้น เรสามารถปรับพลวัตเล็กน้อยเพื่อเก็บค่าไบนารี: ว่าเป็นไปได้ที่จะได้ผลรวมของ chínhข $w$ โดยใช้รายการที่เราพิจารณาแล้วหรือไม่ พลวัตนี้คำนวณได้เร็วขึ้น:

```cpp
bool f[W + 1] = {0};
f[0] = 1;
for (int n = 0; n < N; n++)
    for (int x = W - c[n]; x >= 0; x--)
        f[x + c[n]] |= f[x];
```

เป็น side note ตอนนี้ที่มันใช้เพียง simple bitwise operations มันสามารถ optimize เพิ่มเติมโดยใช้ bitset:

```cpp
std::bitset<W + 1> b;
b[0] = 1;
for (int n = 0; n < N; n++)
    b |= b << c[n];
```

น่าประหลาดใจ ยังคงมี room สำหรับ improvement และเรจะกลับไปปัญหานี้ในภายหลัง

### Sparse Table

*Sparse table* เป็น *static* data structure ที่ often ใช้เพื่อ solving *static RMQ* problem และ computing แต่ละ similar *idempotent range reductions* โดยทั่วไป มันสามารถ formally defined เป็น two-dimensional array ของขนาด $\log n \times n$:

$$
t[k][i] = \min \{ a_i, a_{i+1}, \ldots, a_{i+2^k-1} \}
$$

ใน plain English: เราเก็บ minimum บนแต่ละ segment ที่มี length เป็น power of two

array เช่นนี้สามารถใช้ calculates minima บน arbitrary segments ใน constant time เพราะสำหรับแต่ละ segment เรalways สามารถ find สอง segments ที่อาจ overlap ที่มีขนาดเดียวกัน power of two ซึ่ง union ของพวกมันให้ whole segment

นี่หมายความว่าเรแค่ต้อง take minimum ของสอง precomputed minimums เป็น answer:

```cpp
int rmq(int l, int r) { // half-interval [l; r)
    int t = __lg(r - l);
    return min(mn[t][l], mn[t][r - (1 << t)]);
}
```

ฟังก์ชัน `__lg` เป็น intrinsic ที่ available ใน GCC ที่คำนวณ binary logarithm ของจำนวน rounded down ภายในมัน uses `clz` (“count leading zeros”) instruction และ subtracts count นี้จาก 32 (ในกรณีของ 32-bit integer) และดังนั้นใช้เพียงไม่กี่ cycles

eventที่ฉันนำขึ้นในบทความนี้คือ มี multiple alternative ways ที่มันสามารถสร้าง โดยมี different efficiencies ใน terms ของ memory operations โดยทั่วไป sparse table สามารถสร้างใน $O(n \log n)$ เวลาใน dynamic programming fashion โดย iterating ใน order ของ increasing $i$ หรือ $k$ และ apply identity ต่อไปนี้:

$$
t[k][i] = \min(t[k-1][i], t[k-1][i+2^{k-1}])
$$

ตอนนี้ มีสอง design choices ที่จะทำ: ว่า log-size $k$ ควรเป็น first หรือ second dimension และว่า iterate ผ่าน $k$ แล้ว $i$ หรืออื่นกันด้วย นี้หมายความว่ามี $2×2=4$ ways ที่จะสร้างมัน และนี่คือ optimal one:

```cpp
int mn[logn][maxn];

memcpy(mn[0], a, sizeof a);

for (int l = 0; l < logn - 1; l++)
    for (int i = 0; i + (2 << l) <= n; i++)
        mn[l + 1][i] = min(mn[l][i], mn[l][i + (1 << l)]);
```

นี่คือเพียง combination ของ memory layout และ iteration order ที่ส่งผลให้ beautiful linear passes ที่ทำงาน ~3x เร็วกว่า เป็นแบบฝึกหัด ลองพิจารณาอีกสาม variants และคิดเกี่ยวกับ *ทำไม* พวกมันช้ากว่า

### Array-of-Structs vs. Struct-of-Arrays

สมมติว่าคุณต้องการ implement binary tree และ store fields ของมันใน separate arrays ดังนี้:

```cpp
int left_child[maxn], right_child[maxn], key[maxn], size[maxn];
```

memory layout เช่นนี้ เมื่อเราเก็บแต่ละ field แยกจากคนอื่น เรียกว่า *struct-of-arrays* (SoA) ใน most cases เมื่อ implementing tree operations คุณ access node แล้วไม่นานหลังทั้งหมดหรือ most ของ internal data ของมัน หาก fields เหล่านี้เก็บแยกกัน สิ่งนี้จะหมายความว่าพวกมันยังอยู่ใน different memory blocks หากบาง requested fields บังเอิญ cached ในขณะที่คนอื่นไม่ คุณยังคงต้องรอ slowest ของพวกมันถูก fetch

ใน contrast หากมันถูกเก็บเป็น array-of-structs (AoS) แทน คุณจะต้อง ~4 times fewer block reads เนื่องจาก all data ของ node ถูกเก็บใน same block และ fetched พร้อมกัน:

```cpp
struct Node {
    int left_child, right_child, key, size;
};

Node t[maxn];
```

AoS layout มัก preferred สำหรับ data structures แต่ SoA ยังคงมี good uses: แม้ว่ามันแย่กว่าสำหรับ searching มัน much ดีกว่าสำหรับ linear scanning

difference in design นี้สำคัญใน data processing applications สำหรับตัวอย่าง databases สามารถเป็น *row-* หรือ *column-oriented* (ก็เรียกว่า *columnar*) ดังนี้:

- *Row-oriented* storage formats ใช้เมื่อต้อง search เพียงจำนวนจำกัดของ objects ใน large dataset และ/หรือ fetch ทั้งหมดหรือ most ของ fields ของพวกมัน ตัวอย่าง: PostgreSQL, MongoDB
- *Columnar* storage formats ใช้สำหรับ big data processing และ analytics ที่คุณต้อง scan ผ่านทุกอย่างอยู่แล้วเพื่อคำนวณ certain statistics ตัวอย่าง: ClickHouse, Hbase

Columnar formats มี additional advantage ที่คุณสามารถ read เพียง fields ที่คุณต้องการ เนื่องจาก different fields เก็บใน separate external memory regions

## ที่มาและใบอนุญาต
แปลจากบทความภาษาอังกฤษ “Spatial and Temporal Locality” โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้สัญญาอนุญาต CC BY-NC 4.0 — ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/external-memory/locality.md

## ภาพประกอบต้นฉบับ

![](../img/sparse-table.png)
