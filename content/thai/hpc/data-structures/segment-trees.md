---
title: Segment Trees
weight: 4
published: true
---

บทเรียนที่ได้จากการ [ optimizing](../data-structures/s-tree) [binary search](../data-structures/binary-search) สามารถนำไปใช้กับโครงสร้างข้อมูลได้หลากหลาย

ในบทความนี้ แทนที่จะพยายามปรับบางอย่างจาก STL อีกครั้ง เราจะมุ่งเน้นที่ *segment trees* โครงสร้างที่อาจไม่คุ้นเคยกับโปรแกรมเมอร์ *ทั่วไป*ส่วนใหญ่ และอาจรวมถึงนักวิจัยด้านวิทยาการคอมพิวเตอร์ส่วนใหญ่[^tcs] แต่กลับถูกใช้ [อย่างกว้างขวาง](https://www.google.com/search?q=segment+tree+site%3Acodeforces.com)ในการแข่งขันเขียนโปรแกรมด้วยความเร็วและความเรียบง่ายในการนำไปใช้

[^tcs]: Segment trees มักไม่ค่อยถูกกล่าวถึงในวรรณกรรมด้านวิทยาการคอมพิวเตอร์เชิงทฤษฎี เนื่องจากค่อนข้างใหม่ (คิดค้นราวปี 2000) ส่วนใหญ่ไม่ได้ทำอะไรที่ [ต้นไม้ไบนารี](https://en.wikipedia.org/wiki/Tree_(data_structure)) อื่นทำไม่ได้ และ *ตาม asymptotics* ก็ไม่เร็วกว่า — แม้ในทางปฏิบัติพวกมันมักชนะอย่างมากในด้านความเร็ว

(หากคุณรู้บริบทแล้ว สามารถข้ามไปที่ [ส่วนสุดท้าย](#wide-segment-trees) เพื่อดูความแปลกใหม่: *wide segment tree* ที่ทำงานเร็วกว่า Fenwick tree ถึง 4 ถึง 12 เท่า)

### Dynamic Prefix Sum

Segment trees มีความน่าสนใจและทำได้หลายอย่าง แต่ในบทความนี้เราจะมุ่งเน้นที่การประยุกต์ใช้ที่ง่ายที่สุดและไม่ใช่เรื่อง trivial — *ปัญหาผลรวมย่อยแบบไดนามิก*:

```cpp
void add(int k, int x); // react to a[k] += x (zero-based indexing)
int sum(int k);         // return the sum of the first k elements (from 0 to k - 1)
```

เนื่องจากเราต้องรองรับคำค้นสองประเภท ปัญหาการ optimize ของเราจึงกลายเป็นหลายมิติ และวิธีแก้ที่เหมาะสมขึ้นกับการแจกแจงของคำค้น ตัวอย่างเช่น หากคำค้นประเภทหนึ่งเกิดขึ้นน้อยมาก เราจะ optimize สำหรับอีกประเภทหนึ่งซึ่งค่อนข้างง่าย:

- หากเราสนใจเฉพาะต้นทุนของ *การอัปเดตอาร์เรย์* เราจะเก็บมันตามเดิมและ [คำนวณผลรวม](/hpc/simd/reduction) โดยตรงในแต่ละคำค้น `sum`
- หากเราสนใจเฉพาะต้นทุนของ *คำค้น prefix sum* เราจะเก็บไว้พร้อมใช้และ [คำนวณใหม่ทั้งหมด](/hpc/algorithms/prefix) ตั้งแต่เริ่มทุกครั้งที่มีการอัปเดต

ทั้งสองตัวเลือกนี้ทำงาน $O(1)$ สำหรับคำค้นประเภทหนึ่ง แต่ $O(n)$ สำหรับอีกประเภท เมื่อความถี่ของคำค้นค่อนข้างใกล้เคียงกัน เราสามารถแลกประสิทธิภาพบางส่วนของคำค้นประเภทหนึ่งเพื่อเพิ่มประสิทธิภาพของอีกประเภท Segment trees ให้คุณทำสิ่งนี้ได้พอดี โดยบรรลุสมดุลของการทำงาน $O(\log n)$ สำหรับทั้งสองคำค้น

### Segment Tree Structure

แนวคิดหลักเบื้องหลัง segment trees คือ:

- คำนวณผลรวมของอาร์เรย์ทั้งหมดและบันทึกลง somewhere;
- แบ่งอาร์เรย์ออกเป็นสองส่วน คำนวณผลรวมของแต่ละส่วน และบันทึกลง somewhere เช่นเดียวกัน
- แบ่งส่วนเหล่านั้นออกเป็นส่วนย่อย คำนวณผลรวมของทั้งสี่ส่วน และบันทึกลงเช่นเดียวกัน
- …และอื่น ๆ จนกว่าจะ recursive ไปถึง segments ที่มีความยาวหนึ่ง

ผลรวมของ subsegment ที่คำนวณเหล่านี้สามารถแทน logically เป็น binary tree — ซึ่งเรเรียกว่า *segment tree*:

Segment trees มีคุณสมบัติที่น่าสนใจหลายอย่าง:

- หากอาร์เรย์พื้นฐานมี $n$ องค์ประกอบ segment tree จะมี chínhข $(2n - 1)$ nodes — $n$ leaves และ $(n - 1)$ internal nodes — เนื่องจากแต่ละ internal node แบ่ง segment ออกเป็นสอง และคุณต้องการเพียง $(n - 1)$ ตัวในการแบ่งช่วงเดิม $[0, n-1]$ อย่างสมบูรณ์
- ความสูงของ tree เป็น $\Theta(\log n)$: ในแต่ละระดับถัดไปจาก root จำนวน nodes จะเพิ่มขึ้นประมาณสองเท่า และขนาดของ segments ของพวกมันจะลดลงประมาณครึ่งหนึ่ง
- แต่ละ segment สามารถแบ่งออกเป็น $O(\log n)$ segments ที่ไม่ intersect กัน ซึ่ง correspond กับ nodes ของ segment tree: คุณต้องการอย่างมากสองตัวจากแต่ละ layer

เมื่อ $n$ ไม่เป็นพหุคูณที่สมบูรณ์ของสอง ไม่ทุก layers จะเต็มทั้งหมด — last layer อาจ incomplete — แต่ความจริงของคุณสมบัติเหล่านี้ยังคงไม่เปลี่ยน คุณสมบัติแรกอนุญาตให้เราใช้เพียง $O(n)$ memory ในการเก็บ tree และสองคุณสมบัติสุดท้าย lets เร solve ปัญหาใน $O(\log n)$ เวลา:

- คำค้น `add(k, x)` สามารถจัดการโดยการเพิ่มค่า `x` ไปทุก nodes ที่ segments ของมัน contain element `k` และเรได้ establish แล้วว่ามีเพียง $O(\log n)$ ตัว
- คำค้น `sum(k)` สามารถตอบโดยการ find ทุก nodes ที่รวมกัน compose `[0, k)` prefix และ summing ค่าที่เก็บในพวกมัน — และเรยัง establish แล้วว่าจะมีอย่างมาก $O(\log n)$ ตัว

แต่สิ่งนี้ยังคงเป็น theory ตามที่เรจะเห็นในภายหลัง มีหลายวิธีน่าประหลาดใจที่คนสามารถ implement data structure นี้

### Pointer-Based Implementation

วิธีที่ตรงไปตรงมาที่สุดในการ implement segment tree คือเก็บทุกอย่างที่เรต้องการใน node อย่างชัดเจน: รวมถึง array segment boundaries, result และ pointers ไป children ของมัน

หากเรอยู่ในคลาส "Introduction to OOP" เรจะ implement segment tree อย่าง recursive ดังนี้:

```c++
struct segtree {
    int lb, rb;                         // the range this node is responsible for 
    int s = 0;                          // the sum of elements [lb, rb)
    segtree *l = nullptr, *r = nullptr; // pointers to its children

    segtree(int lb, int rb) : lb(lb), rb(rb) {
        if (lb + 1 < rb) { // if the node is not a leaf, create children
            int m = (lb + rb) / 2;
            l = new segtree(lb, m);
            r = new segtree(m, rb);
        }
    }

    void add(int k, int x) { /* react to a[k] += x */ }
    int sum(int k) { /* compute the sum of the first k elements */ }
};
```

หากเรต้องการ build มัน above existing array เรจะ rewrite body ของ constructor ดังนี้:

```c++
if (lb + 1 == rb) {
    s = a[lb]; // the node is a leaf -- its sum is just the element a[lb]
} else {
    int t = (lb + rb) / 2;
    l = new segtree(lb, t);
    r = new segtree(t, rb);
    s = l->s + r->s; // we can use the sums of children that we've just calculated
}
```

construction time ไม่มี significant interest สำหรับเรา เพื่อลด mental burden เรจะสมมติว่าอาร์เรย์ถูก zero-initialized ใน all future implementations

ตอนนี้ เพื่อ implement `add` เรต้อง descend ลง tree จนกว่า reach leaf node โดยเพิ่ม delta ไป `s` fields:

```c++
void add(int k, int x) {
    s += x;
    if (l != nullptr) { // check whether it is a leaf node
        if (k < l->rb)
            l->add(k, x);
        else
            r->add(k, x);
    }
}
```

เพื่อคำนวณผลรวมบน segment เรสามารถตรวจว่าคำค้น covers current segment ทั้งหมดหรือไม่มี intersection กับมันเลย — และ return ผลลัพธ์สำหรับ node นี้ทันที หากทั้งสองกรณีนี้ไม่เป็นจริง เร recursively pass คำค้นไป children เพื่อให้พวกมัน figure มันเอง:

```c++
int sum(int lq, int rq) {
    if (rb <= lq && rb <= rq) // if we're fully inside the query, return the sum
        return s;
    if (rq <= lb || lq >= rb) // if we don't intersect with the query, return zero
        return 0;
    return l->sum(lq, rq) + r->sum(lq, rq);
}
```

ฟังก์ชันนี้ visits ทั้งหมด $O(\log n)$ nodes เนื่องจากมันเพียง spawns children เมื่อ segment เพียง partially intersects กับคำค้น และมีอย่างมาก $O(\log n)$ ของ segments เช่นนั้น

สำหรับ *prefix sums* checks เหล่านี้สามารถ simplified เนื่องจาก left border ของคำค้น always ศูนย์:

```c++
int sum(int k) {
    if (rb <= k)
        return s;
    if (lb >= k)
        return 0;
    return l->sum(k) + r->sum(k);
}
```

เนื่องจากเรามีสอง types ของ queries เรยัง got สอง graphs ที่จะดู:

แม้ implementation แบบ object-oriented นี้คe engineering practices มี several aspects ที่ทำให้มัน terrible ใน terms ของ performance:

- ทั้งสอง query implementations ใช้ [recursion](/hpc/architecture/functions) — แม้ `add` query สามารถ tail-call optimized
- ทั้งสอง query implementations ใช้ unpredictable [branching](/hpc/pipelining/branching) ซึ่ง stalls CPU pipeline
- Nodes เก็บ additional metadata โครงสร้าง takes $4+4+4+8+8=28$ bytes และ gets padded ไป 32 bytes เพื่อ [memory alignment](/hpc/cpu-cache/alignment) reasons ขณะที่เพียง 4 bytes เป็นจริงที่จำเป็นเพื่อ hold integer sum
- ที่สำคัญที่สุด เรกำลัง doing lots ของ [pointer chasing](/hpc/cpu-cache/latency): เรต้อง fetch pointers ไป children เพื่อ descend เข้าไปในพวกมัน แม้เรสามารถ infer ล่วงหน้าแล้วว่า segments ไหนที่เร'll need เพียงจากคำค้น

Pointer chasing outweighs ปัญหาอื่น ๆ ทั้งหมดโดย orders of magnitude — และเพื่อ negate มัน เรต้องกำจัด pointers ทำให้ structure *implicit*

### Implicit Segment Trees

เนื่องจาก segment tree เป็น type ของ binary tree เรสามารถใช้ [Eytzinger layout](../data-structures/binary-search#eytzinger-layout) เพื่อเก็บ nodes ของมันใน one large array และใช้ index arithmetic แทน explicit pointers เพื่อ navigate มัน

อย่าง formally เร define node $1$ เป็น root ซึ่ง hold result ของ entire array $[0, n)$ แล้ว สำหรับทุก node $v$ ที่ correspond กับ range $[l, r]$ เร define:

- node $2v$ เป็น left child ของมันที่ correspond กับ range $[l, \lfloor \frac{l+r}{2} \rfloor)$
- nodeนที่ correspond กับ range $[\lfloor \frac{l+r}{2} \rfloor, r)$

เมื่อ $n$ เป็นพหุคูณที่สมบูรณ์ของสอง layout นี้ packs entire tree อย่างมาก:

![The memory layout of the implicit segment tree with the same query path highรยังมี chínhข $(2n - 1)$ nodes ไม่ว่าจะ split segments อย่างไรก็ตาม พวกมันไม่ mapped อย่างสมบูรณ์แบบไป $[1, 2n)$ range

สำหรับตัวอย่าง พิจารณาว่าอะไรเกิดขึ้นเมื่อเร descend ไป rightmost leaf ใน segment tree ของขนาด $17 = 2^4 + 1$:

- เรเริ่มที่ root numbered $1$ ซึ่ง represent range $[0, 16]$
- เร go ไป node $3 = 2 \times 1 + 1$ ซึ่ง represent range $[8, 16]$
- เร go ไป node $7 = 2 \times 2 + 1$ ซึ่ง represent range $[12, 16]$
- เร go ไป node $15 = 2 \times 7 + 1$ ซึ่ง represent range $[14, 16]$
- เร go ไป node $31 = 2 \times 15 + 1$ ซึ่ง represent range $[15, 16]$
- และในที่สุด reach node $63 = 2 \times 31 + 1$ ซึ่ง represent range $[16, 16]$

ดังนั้น เนื่องจาก $63 > 2 \times 17 - 1 = 33$ มี empty spaces บางส่วนใน layout แต่ structure ของ tree ยังคงเหมือนเดิม และความสูงยังคง $O(\log n)$ สำหรับ now เรสามารถ ignore ปัญหานี้ และ just allocate larger array เพื่อเก็บ nodes — มันสามารถแสดงได้ว่า index ของ rightmost leaf ไม่ exceeds $4n$ ดังนั้น allocating จำนวน cells นั้นจะ always suffice:

```c++
int t[4 * N]; // contains the node sums
```

Now, to implement `add`, we create a similar recursive function but using index arithmetic instead of pointers. Since we've also stopped storing the borders of the segment in the nodes, we need to re-calculate them and pass them as parameters for each recursive call:

```c++
void add(int k, int x, int v = 1, int l = 0, int r = N) {
    t[v] += x;
    if (l + 1 < r) {
        int m = (l + r) / 2;
        if (k < m)
            add(k, x, 2 * v, l, m);
        else
            add(k, x, 2 * v + 1, m, r);
    }
}
```

The implementation of the prefix sum query is largely the same:

```c++
int sum(int k, int v = 1, int l = 0, int r = N) {
    if (l >= k)
        return 0;
    if (r <= k)
        return t[v];
    int m = (l + r) / 2;
    return sum(k, 2 * v, l, m)
         + sum(k, 2 * v + 1, m, r);
}
```

Passing around five variables in a recursive function seems clumsy, but the performance gains are clearly worth it:

Apart from requiring much less memory, which is good for fitting into the CPU caches, the main advantage of this implementation is that we can now make use of the [memory parallelism](/hpc/cpu-cache/mlp) and fetch the nodes we need in parallel, considerably improving the running time for both queries.

To improve the performance further, we can:

- manually optimize the index arithmetic (e.g., noticing that we need to multiply `v` by `2` either way),
- replace division by two with an explicit binary shift (because [compilers aren't always able to do it themselves](/hpc/compilation/contracts/#arithmetic)),
- and, most importantly, get rid of [recursion](/hpc/architecture/functions) and make the implementation fully iterative.

As `add` is tail-recursive and has no return value, it is easy turn it into a single `while` loop:

```c++
void add(int k, int x) {
    int v = 1, l = 0, r = N;
    while (l + 1 < r) {
        t[v] += x;
        v <<= 1;
        int m = (l + r) >> 1;
        if (k < m)
            r = m;
        else
            l = m, v++;
    }
    t[v] += x;
}
```

Doing the same for the `sum` query is slightly harder as it has two recursive calls. The key trick is to notice that when we make these calls, one of them is guaranteed to terminate immediately as `k` can only be in one of the halves, so we can simply check this condition before descending the tree:

```c++
int sum(int k) {
    int v = 1, l = 0, r = N, s = 0;
    while (true) {
        int m = (l + r) >> 1;
        v <<= 1;
        if (k >= m) {
            s += t[v++];
            if (k == m)
                break;
            l = m;
        } else {
            r = m;
        }
    }
    return s;
}
```

This implementation still has some problems: we are using up to twice as much memory as necessary, we have costly [branching](/hpc/pipelining/branching), and we have to maintain and re-compute array bounds on each iteration. To get rid of these problems, we need to change our approach a little bit.

### Bottom-Up Implementation

Let's change the definition of the implicit segment tree layout. Instead of relying on the parent-to-child relationship, we first forcefully assign all the leaf nodes numbers in the  $[n, 2n)$ range, and then recursively define the parent of node $k$ to be equal to node $\lfloor \frac{k}{2} \rfloor$.

This structure is largely the same as before: you can still reach the root (node $1$) by dividing any node number by two, and each node still has at most two children: $2k$ and $(2k + 1)$, as anything else yields a different parent number when floor-divided by two. The advantage we get is that we've forced the last layer to be contiguous and start from $n$, so we can use the array of half the size:

```c++
int t[2 * N];
```

When $n$ is a power of two, the structure of the tree is exactly the same as before and when implementing the queries, we can take advantage of this bottom-up approach and start from the $k$-th leaf node (simply indexed $N + k$) and ascend the tree until we reach the root:

```c++
void add(int k, int x) {
    k += N;
    while (k != 0) {
        t[k] += x;
        k >>= 1;
    }
}
```

To calculate the sum on the $[l, r)$ subsegment, we can maintain pointers to the first and the last element that needs to be added, increase/decrease them respectively when we add a node and stop after they converge to the same node (which would be their least common ancestor):

```c++
void add(int k, int x) {
    k += N;
    while (k != 0) {
        t[k] += x;
        k >>= 1;
    }
}
```

To calculate the sum on the $[l, r)$ subsegment, we can maintain pointers to the first and the last element that needs to be added, increase/decrease them respectively when we add a node and stop after they converge to the same node (which would be their least common ancestor):

```c++
int sum(int l, int r) {
    l += N;
    r += N - 1;
    int s = 0;
    while (l <= r) {
        if ( l & 1) s += t[l++]; // l is a right child: add it and move to a cousin
        if (~r & 1) s += t[r--]; // r is a left child: add it and move to a cousin
        l >>= 1, r >>= 1;
    }
    return s;
}
```

Surprisingly, both queries work correctly even when $n$ is not a power of two. To understand why, consider a 13-element segment tree:

![](../img/segtree-permuted.png)

ใจ ทั้งสอง queries work อย่างถูกต้องแม้เมื่อ $n$ ไม่เป็น power of two เพื่อเข้าใจ why พิจารณา 13-element segmeermuted.png)

first index ของ last layer always เป็น power of two แต่เมื่อ array size ไม่เป็น perfect power of two some prefix ของ leaf elements getง tree มัน fact นี้ magically ไม่ pose ปัญหาสำหรับ implementation ของเรา:

- คำค้น `add` ยังคง updates parent nodes ของมัน แม้ว่าบางคนจะ correspond กับบาง prefix และบาง suffix ของอาร์เรย์ แทนที่จะ contiguous subsegment
- คำค้น `sum` ยังคง computes ผลรวมบน correct subsegment แม้เมื่อ `l` อยู่บน wrapped prefix และ logically "to the right" ของ `r` เนื่องจากในที่สุด `l` กลายเป็น last node บน layer และ gets incremented suddenly jumping ไปแรก element ของ next layer และ proceeding ปกติหลังจาก adding เพียง right nodes บน wrapped-around part ของ tree (ดู nodes ที่ dimmed ในภาพ)

เปรียบเทียบกับ top-down approach เรใช้ half memory และไม่ต้อง maintain query ranges ซึ่งส่งผลให้ code simpler และ consequentee-bottomup.svg)

เมื่อ running benchmarks เรใช้ `sum(l, r)` procedure สำหรับ computing general subsegment sum และ just fix `l` เท่ากับ `0` เพื่อ achieve sum query เร want หลีกเลี่ยง maintaining `l` และ only move right border ดังนี้:

```c++
int sum(int l, int r) {
    l += N;
    r += N - 1;
    int s = 0;
    while (l <= r) {
        if ( l & 1) s += t[l++]; // l is a right child: add it and move to a cousin
        if (~r & 1) s += t[r--]; // r is a left child: add it and move to a cousin
        l >>= 1, r >>= 1;
    }
    return s;
}
```

ใน contrast implementation ของ prefix sum นี้ไม่ work เว้นแต่ $n$ ไม่เป็น power of two — เนื่องจาก `k` อาจอยู่ใน wrapped-around part และเร'd sum เกือบ entire array แทน small prefix

เพื่อ make มัน work สำหรับ arbitrary array sizes เรสามารถ permute leaves เพื่อให้พวกมันอยู่ใน left-to-right logical order ในสอง layers สุดท้ายของ tree ใน example ข้างต้น นี่จะหมายถึงเพิ่ม $3$ ไป all leaf indexes และจากนั้น moving สาม leaves สุดท้ายหนึ่ง level สูงขึ้นโดย subtracting $13$

ในกรณีทั่วไป สิ่งนี้สามารถทำด้วย predication ในไม่กี่ cycles ดังนี้:

```c++
int sum(int k) {
    int s = 0;
    k += N - 1;
    while (k != 0) {
        if (~k & 1) // if k is a right child
            s += t[k--];
        k = k >> 1;
    }
    return s;
}
```

เมื่อ impทำคือ call `leaf` function เพื่อ get correct leaf index:

```c++
const int last_layer = 1 << __lg(2 * N - 1);

// calculate the index of the leaf k
int leaf(int k) {
    k += last_layer;
    k -= (k >= 2 * N) * N;
    return k;
}
```

last touch: โดย replacing `s += t[k--]` line กับ [predication](/hpc/pipelining/branchless) เรสามารถ make implementation branchless (ยกเว้น last branch — เรายังต้องตรวจ loop condition):

```c++
void add(int k, int x) {
    k = leaf(k);
    while (k != 0) {
        t[k] += x;
        k >>= 1;
    }
}

int sum(int k) {
    k = leaf(k - 1);
    int s = 0;
    while (k != 0) {
        if (~k & 1)
            s += t[k--];
        k >>= 1;
    }
    return s;
}
```

เมื่อรวมกัน optimizations เหล่านี้ทำให้ prefix sum queries tree-branchless.svg)

สังเกตว่า bump ใน latency สำหรับ prefix sum query เริ่มที่ $2^{19}$ และไม่ $2^{20}$ L3 cache boundary สิ่งนี้เป็นเพราะเรยังคงเก็บ $2n$ ielement ไม่ว่าคุณจะ add มันไป `s` หรือไม่ เร actually สามารถ solve ทั้งสองปัญหา

### Fenwick Trees

Implicit structures ดี: พวกมันหลีกเลี่ยง pointer chasing อนุญาต visiting ทุก relevant nodes พร้อมกัน และ takes น้อยกว่า space เนื่องจากไม่เก็บ metadata ใน nodes แม้ดีกว่า implicit structures เป็น *succinct* structures: พวกมันเพียงต้องการ information-theoretical minimum space เพื่อเก็บ structure โดยใช้เพียง $O(1)$ additional memory

เพื่อ make segment tree succinct เรต้อง look ที่ values ที่เก็บใน nodes และ search สำหรับ redundancies — values ที่สามารถ infer จากคนอื่น ๆ — และ remove พวกมัน หนึ่งวิธีในการทำสิ่งนี้คือ notice ว่าในทุก implementation of prefix sum, we've never used sums stored in right children — therefore, for computing prefix sums, such nodes are redundant:

*The Fenwick tree* (ก็เรียกว่า *binary indexed tree* — ในไม่กี่ครั้งคุณจะเข้าใจ why) เป็น type ของ segment tree ที่ใช้ consideration นี้และกง essentially removing ทุกสอง nodes ในแต่ละ layer และทำให้ total node count เหมือน underlying array

```c++
int t[N + 1]; // +1 because we use use one-based indexing
```

เพื่อเก็บ segment sums เหล่านี้ compactly Fenwick tree ditches Eytzinger layout: แทนที่จะเป็นทุก element $k$ ที่จะเป็น leaf ใน last layer ของ segment tree มันเก็บผลรวมของ first non-removed ancestor ของมัน สำหรับตัวอย่าง:

- element $7$ จะ hold ผลรวมบน range $[0, 7]$ ($282$)
- element $9$ จะ hold ผลรวมบน range $[8, 9]$ ($-86$)
- element $10$ จะ hold ผลรวมบน range $[10, 10]$ ($-52$ คือ element เอง)

วิธีคำนวณ range นี้สำหรับ given element $k$ (left boundary เพื่อให้ชัดเจน: right boundary always เป็น element $k$  ปรากฏว่ามี smee size เป็น power of two และเรใช้ one-based indexing — เพียง remove least significant bit ของ index:

- left bound สำหรับ element $7 + 1 = 8 = 1000_2$ เป็น $0000_2 = 0$
- left bound สำหรับ element $9 + 1 = 10 = 1010_2$ เป็น $1000_2 = 8$
- left bound สำหรับ element $10 + 1 = 11 = 1011_2$ as $1010_2 = 10$.

And to get the last set bit of an integer, we can use this procedure:

```c++
int lowbit(int x) {
    return x & -x;
}
```

This trick works by the virtue of how signed numbers are stored in binary using [two's complement](/hpc/arithmetic/integer). When we compute `-x`, we implicitly subtract it from a large power of two: some prefix of the number flips, some suffix of zeros at the end remains, and the only one-bit that stays unchanged is the last set bit — which will be the only one surviving `x & -x`. For example:

```
+90 = 64 + 16 + 8 + 2 = (0)10110
-90 = 00000 - 10110   = (1)01010
    → (+90) & (-90)   = (0)00010
```

We've established what a Fenwick tree is just an array of size `n` where each element `k` is defined to be the sum of elements from `k - lowbit(k) + 1` and `k` inclusive in the original array, and now it's time to implement some queries.

Implementing the prefix sum query is easy. The `t[k]` holds the sum we need except for the first `k - lowbit(k)` elements, so we can just add it to the result and then jump to `k - lowbit(k)` and continue doing this until we reach the beginning of the array:

```c++
int sum(int k) {
    int s = 0;
    for (; k != 0; k -= lowbit(k))
        s += t[k];
    return s;
}
```

Since we are repeatedly removing the lowest set bit from `k`, and also since this procedure is equivalent to visiting the same left-child nodes in a segment tree, each `sum` query can touch at most $O(\log n)$ nodes:

To slightly improve the performance of the `sum` query, we use `k &= k - 1` to remove the lowest bit in one go, which is one instruction faster than `k -= k & -k`:

```c++
int sum(int k) {
    int s = 0;
    for (; k != 0; k &= k - 1)
        s += t[k];
    return s;
}
```

Unlike all previous segment tree implementations, a Fenwick tree is a structure where it is easier and more efficient to calculate the sum on a subsegment as the difference of two prefix sums:

```c++
// [l, r)
int sum (int l, int r) {
    return sum(r) - sum(l);
}
```

The update query is easier to code but less intuitive. We need to add a value `x` to all nodes that are left-child ancestors of leaf `k`. Such nodes have indices `m` larger than `k` but `m - lowbit(m) < k` so that `k` is included in their ranges.

All such indices need to have a common prefix with `k`, then a `1` where it was `0` in `k`, and then a suffix of zeros so that that `1` canceled and the result of `m - lowbit(m)` is less than `k`. All such indices can be generated iteratively like this:

```c++
void add(int k, int x) {
    for (k += 1; k <= N; k += k & -k)
        t[k] += x;
}
```

Repeatedly adding the lowest set bit to `k` makes it "more even" and lifts it to its next left-child segment tree ancestor:

Now, if we leave all the code as it is, it works correctly even when $n$ is not a power of two. In this case, the Fenwick tree is not equivalent to a segment tree of size $n$ but to a *forest* of up to $O(\log n)$ segment trees of power-of-two sizes — or to a single segment tree padded with zeros to a large power of two, if you like to think this way. In either case, all procedures still work correctly as they never touch anything outside the $[1, n]$ range.

The performance of the Fenwick tree is similar to the optimized bottom-up segment tree for the update queries and slightly faster for the prefix sum queries:

There is one weird thing on the graph. After we cross the L3 cache boundary, the performance takes off very rapidly. This is a [cache associativity](/hpc/cpu-cache/associativity) effect: the most frequently used cells all have their indices divisible by large powers of two, so they get aliased to the same cache set, kicking each other out and effectively reducing the cache size.

One way to negate this effect is to insert "holes" in the layout like this:

```c++
inline constexpr int hole(int k) {
    return k + (k >> 10);
}

int t[hole(N) + 1];

void add(int k, int x) {
    for (k += 1; k <= N; k += k & -k)
        t[hole(k)] += x;
}

int sum(int k) {
    int res = 0;
    for (; k != 0; k &= k - 1)
        res += t[hole(k)];
    return res;
}
```

Computing the `hole` function is not on the critical path between iterations, so it does not introduce any significant overhead but completely removes the cache associativity problem and shrinks the latency by up to 3x on large arrays:

Unlike all previous segment tree implementations, a Fenwick tree is a structure where it is easier and more efficient to calculate the sum on a subsegment as the difference of two prefix sums:

```c++
// [l, r)
int sum (int l, int r) {
    return sum(r) - sum(l);
}
```

The update query is easier to code but less intuitive. We need to add a value `x` to all nodes that are left-child ancestors of leaf `k`. Such nodes have indices `m` larger than `k` but `m - lowbit(m) < k` so that `k` is included in their ranges.

All such indices need to have a common prefix with `k`, then a `1` where it was `0` in `k`, and then a suffix of zeros so that that `1` canceled and the result of `m - lowbit(m)` is less than `k`. All such indices can be generated iteratively like this:

```c++
void add(int k, int x) {
    for (k += 1; k <= N; k += k & -k)
        t[k] += x;
}
```

Fenwick trees are fast, but there are still other minor issues with them. Similar to [binary search](../binary-search), the temporal locality of their memory accesses is not the greatest, as rarely accessed elements are grouped with the most frequently accessed ones. Fenwick trees also execute a non-constant number of iterations and have to perform end-of-loop checks, very likely causing a branch misprediction — although just a single one.

Fenwick trees are fast, but there are still other minor issues with them. Similar to [binary search](../binary-search), the temporal locality of their memory accesses is not the greatest, as rarely accessed elements are grouped with the most frequently accessed ones. Fenwick trees also execute a non-constant number of iterations and have to perform end-of-loop checks, very likely causing a branch misprediction — although just a single one.

There are probably still some things to optimize, but we are going to leave it there and focus on an entirely different approach, and if you know [S-trees](../s-tree), you probably already know where this is headed.

### Wide Segment Trees

Here is the main idea: if the memory system is fetching a full [cache line](/hpc/cpu-cache/cache-lines) for us anyway, let's fill it to the maximum with information that lets us process the query quicker. For segment trees, this means storing more than one data point in a node. This lets us reduce the tree height and perform fewer iterations when descending or ascending it:

We will use the term *wide (B-ary) segment tree* to refer to this modification.

To implement this layout, we can use a similar [constexpr](/hpc/compilation/precalc)-based approach we used in [S+ trees](../s-tree#implicit-b-tree-1):

```c++
const int b = 4, B = (1 << b); // cache line size (in integers, not bytes)

// the height of the tree over an n-element array 
constexpr int height(int n) {
    return (n <= B ? 1 : height(n / B) + 1);
}

// where the h-th layer starts
constexpr int offset(int h) {
    int s = 0, n = N;
    while (h--) {
        n = (n + B - 1) / B;
        s += n * B;
    }
    return s;
}

constexpr int H = height(N);
alignas(64) int t[offset(H)]; // an array for storing nodes
```

This way, we effectively reduce the height of the tree by approximately $\frac{\log_B n}{\log_2 n} = \log_2 B$ times ($\sim4$ times if $B = 16$), but it becomes non-trivial to implement in-node operations efficiently. For our problem, we have two main options:

1. We could store $B$ *sums* in each node (for each of its $B$ children).
2. We could store $B$ *prefix sums* in each node (the $i$-th being the sum of the first $(i + 1)$ children).

If we go with the first option, the `add` query would be largely the same as in the bottom-up segment tree, but the `sum` query would need to add up to $B$ scalars in each node it visits. And if we go with the second option, the `sum` query would be trivial, but the `add` query would need to add `x` to some suffix on each node it visits.

In either case, one operation would perform $O(\log_B n)$ operations, touching just one scalar in each node, while the other would perform $O(B \cdot \log_B n)$ operations, touching up to $B$ scalars in each node. We can, however, use [SIMD](/hpc/simd) to accelerate the slower operation, and since there are no fast [horizontal reductions](/hpc/simd/reduction) in SIMD instruction sets, but it is easy to add a vector to a vector, we will choose the second approach and store prefix sums in each node.

This makes the `sum` query extremely fast and easy to implement:

```c++
int sum(int k) {
    int s = 0;
    for (int h = 0; h < H; h++)
        s += t[offset(h) + (k >> (h * b))];
    return s;
}
```

The `add` query is more complicated and slower. We need to add a number only to a suffix of a node, and we can do this by [masking out](/hpc/simd/masking) the positions that should not be modified.

We can pre-calculate a $B \times B$ array corresponding to $B$ such masks that tell, for each of $B$ positions within a node, whether a certain prefix sum value needs to be updated or not:

```c++
struct Precalc {
    alignas(64) int mask[B][B];

    constexpr Precalc() : mask{} {
        for (int k = 0; k < B; k++)
            for (int i = 0; i < B; i++)
                mask[k][i] = (i > k ? -1 : 0);
    }
};

constexpr Precalc T;
```

Apart from this masking trick, the rest of the computation is simple enough to be handled with [GCC vector types](/hpc/simd/intrinsics#gcc-vector-extensions) only. When processing the `add` query, we just use these masks to bitwise-and them with the broadcasted `x` value to mask it and then add it to the values stored in the node:

```c++
typedef int vec __attribute__ (( vector_size(32) ));

constexpr int round(int k) {
    return k & ~(B - 1); // = k / B * B
}

void add(int k, int x) {
    vec v = x + vec{};
    for (int h = 0; h < H; h++) {
        auto a = (vec*) &t[offset(h) + round(k)];
        auto m = (vec*) T.mask[k % B];
        for (int i = 0; i < B / 8; i++)
            a[i] += v & m[i];
        k >>= b;
    }
}
```

This speeds up the `sum` query by more than 10x and the `add` query by up to 4x compared to the Fenwick tree:

Unlike [S-trees](../s-tree), the block size can be easily changed in this implementation (by literally changing one character). Expectedly, when we increase it, the update time also increases as we need to fetch more cache lines and process them, but the `sum` query time decreases as the height of the tree becomes smaller:

## ที่มาและใบอนุญาต
แปลจากบทความภาษาอังกฤษ “Segment Trees” โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้สัญญาอนุญาต CC BY-NC 4.0 — ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/data-structures/segment-trees.md

## ภาพประกอบต้นฉบับ

![](../img/segtree-path.png)

![](../img/segtree-pointers.svg)

![](../img/segtree-layout.png)

![](../img/segtree-topdown.svg)

![](../img/segtree-iterative.svg)

![](../img/segtree-permuted.png)

![](../img/segtree-bottomup.svg)

![](../img/segtree-branchless.svg)

![](../img/segtree-succinct.png)

![](../img/fenwick-sum.png)

![](../img/fenwick-update.png)

![](../img/segtree-fenwick.svg)

![](../img/segtree-fenwick-holes.svg)

![](../img/segtree-wide.png)

![](../img/segtree-simd.svg)

![](../img/segtree-simd-others.svg)

![](../img/segtree-popular.svg)

![](../img/segtree-popular-relative.svg)
