---
title: Search Trees
weight: 3
---

ใน [บทความก่อนหน้า](../data-structures/s-tree) เราได้ออกแบบและ implement *static* B-trees เพื่อเร่ง binary searching ใน sorted arrays ใน [ส่วนสุดท้าย](../data-structures/s-tree/#as-a-dynamic-tree) ของมัน เราได้พูดถึงสั้น ๆ ว่าจะทำให้พวกมัน *dynamic* กลับมาได้อย่างไร ขณะยังรักษาผลการเร่งความเร็วจาก [SIMD](/hpc/simd) และ validate การทำนายของเราด้วยการ add และ follow explicit pointers ใน internal nodes ของ S+ tree

ในบทความนี้เราติดตาม proposition นั้นและออกแบบ minimally functional search tree สำหรับ integer keys ได้ [ความเร็วขึ้นสูงสุด 18x/8x](/hpc/data-structures/b-tree/#evaluation) เหนือ `std::set` และสูงสุด 7x/2x เหนือ [`absl::btree`](https://abseil.io/blog/20190812-btree) สำหรับ `lower_bound` และ `insert` queries ตามลำดับ — โดยยังมี room สำหรับการปรับปรุงอีกมาก

memory overhead ของโครงสร้างประมาณ 30% สำหรับ 32-bit integers และการ implement สุดท้าย [น้อยกว่า 150 บรรทัดของ C++](https://github.com/sslotin/amh-code/blob/main/b-tree/btree-final.cc) สามารถ generalize ไปยัง arithmetic types อื่น ๆ และ small/fixed-length strings เช่น hashes, country codes และ stock symbols ได้ง่าย

<!--

7-18x/3-8x speedup over `std::set` และ 3-7x/1.5-2x

ที่เรเรียก *B− tree*

-->

## B− Tree

แทนที่จะทำ small incremental improvements เหมือนใน case studies อื่น ๆ ในบทความนี้ เราจะ implement เพียงหนึ่ง data structure ที่เรเรียกว่า *B− tree* ซึ่ง based บน [B+ tree](../data-structures/s-tree/#b-tree-layout-1) โดยมีความแตกต่างเล็กน้อย:

- Nodes ใน B− tree ไม่เก็บ pointers หรือ metadata ใด ๆ ยกเว้น pointers ไป internal node children (ขณะ B+ tree leaf nodes เก็บ pointer ไป next leaf node) สิ่งนี้ lets เร place keys ใน leaf nodes บน cache lines ได้อย่างสมบูรณ์แบบ
- เร define key $i$ เป็น *maximum* key ใน subtree ของ child $i$ แทนที่จะ *minimum* key ใน subtree ของ child $(i + 1)$ สิ่งนี้ lets เรไม่ต้อง fetch nodes อื่นใดหลังจากถึง leaf (in the B+ tree, all keys ใน leaf node อาจน้อยกว่า search key ดังนั้นเรต้องไป next leaf node เพื่อ fetch first element ของมัน)

เรายังใช้ node size ของ $B=32$ ซึ่งเล็กกว่า typical เหตุผลที่ไม่ใช่ $16$ ซึ่ง [optimal สำหรับ S+ tree](../data-structures/s-tree/#modifications-and-further-optimizations) คือเพราะเรามี additional overhead ที่เกี่ยวข้องกับ fetching pointer และ benefit ของการลด tree height ประมาณ 20% outweighs cost ของการประมวลผล elements สองเท่าต่อ node และยังเพราะมันปรับปรุง running time ของ `insert` query ที่ต้องทำการ costly node split ทุก $\frac{B}{2}$ insertions โดยเฉลี่ย

<!--

เรจะพูดถึง node sizes อื่น ๆ ภายหลัง

นี้จำเป็น simd เพื่อให้ efficient

มี overhead บางอย่าง ดังนั้นจึงสมเหตุสมผลที่จะใช้มากกว่าหนึ่ง cache line

Analogous to the B+ tree

-->

### Memory Layout

แม้ว่านี่อาจไม่ใช่ best approach ใน terms ของ software engineering เรจะ simply store entire tree ใน large pre-allocated array โดยไม่ discriminate ระหว่าง leaves และ internal nodes:

```c++
const int R = 1e8;
alignas(64) int tree[R];
```

เรายัง pre-fill array นี้ด้วย infinities เพื่อ simplify implementation:

```c++
for (int i = 0; i < R; i++)
    tree[i] = INT_MAX;
```

(In general มัน technically cheating ที่จะ compare กับ `std::set` หรือ structures อื่นที่ใช้ `new` ภายใต้ แต่มemory allocation และ initialization ไม่ใช่ bottlenecks ที่นี่ ดังนั้นนี้จึงไม่ significantly affect evaluation)

ทั้งสอง nodes types เก็บ keys ของพวกมัน sequentially ใน sorted order และ identify โดย index ของ first key ของมันใน array:

- Leaf node มีได้ถึง $(B - 1)$ keys แต่ padded ไป $B$ elements ด้วย infinities
- Internal node มีได้ถึง $(B - 2)$ keys padded ไป $B$ elements และได้ถึง $(B - 1)$ indices ของ child nodes ของมัน ook padded ไป $B$ elements

design decisions เหล่านี้ไม่ arbitrary:

- การ padding ทำให้ leaf nodes occupy chínhข 2 cache lines และ internal nodes chínhข 4 cache lines
- เร specifically ใช้ [indices แทน pointers](/hpc/cpu-cache/pointers/) เพื่อ save cache space และทำให้ moving พวกมันด้วย SIMD เร็วขึ้น  
  (เรจะใช้ "pointer" และ "index" interchangeably ตั้งแต่ตอนนี้)
- เรเก็บ indices ทันทีหลัง keys แม้ว่าพวกมันจะเก็บใน separate cache lines เพราะ [เรมีเหตุผล](/hpc/cpu-cache/aos-soa/)
- เร intentionally "waste" หนึ่ง array cell ใน leaf nodes และ $2+1=3$ cells ใน internal nodes เพราะเรต้องการมันเพื่อเก็บ temporary results ระหว่าง node split

ตอนแรกเรมีเพียงหนึ่ง empty leaf node เป็น root:

```c++
const int B = 32;

int root = 0;   // where the keys of the root start
int n_tree = B; // number of allocated array cells
int H = 1;      // current tree height
```

เพื่อ "allocate" new node เรแค่ increase `n_tree` ด้วย $B$ หากเป็น leaf node หรือด้วย $2 B$ หากเป็น internal node 

เนื่องจาก new nodes สามารถสร้างได้เฉพาะโดย splitting full node nodes ทั้งหมด ยกเว้น root จะ at least half full สิ่งนี้ implies ว่าเรต้องการระหว่าง 4 และ 8 bytes per integer element (internal nodes จะ contribute $\frac{1}{16}$-th หรือประมาณนั้นให้ตัวเลขนั้น) กรณีก่อนคือเมื่อ inserts เป็น sequential และกรณีหลังคือเมื่อ input เป็น adversarial เมื่อ queries ถูก uniformly distributed nodes จะ ~75% full โดยเฉลี่ย projecting ไป ~5.2 bytes per element

B-trees มี memory-efficient มากเมื่อเทียบกับ pointer-based binary trees ตัวอย่างเช่น `std::set` ต้องการอย่างน้อยสาม pointers (left child, right child และ parent) ซึ่ง cost เพียงอย่างเดียว $3 \times 8 = 24$ bytes บวกอย่างน้อยอีก $8$ bytes เพื่อเก็บ key และ meta-information เนื่อง [structure padding](/hpc/cpu-cache/alignment/)

### Searching

นี่เป็น very common scenario เมื่อ >90% ของ operations เป็น lookups และแม้สิ่งนี้จะไม่ใช่ กรณี every other tree operation มักเริ่มด้วย locating key อยู่แล้ว ดังนั้นเรจะเริ่มด้วย implementing และ optimizing searches

เมื่อเร implement [S-trees](../data-structures/s-tree/#optimization) เรจบด้วยการเก็บ keys ใน permuted order เนื่อง intricacies ของ how blending/packs instructions ทำงาน สำหรับ *dynamic tree* problem การเก็บ keys ใน permuted order จะทำให้ inserts ยาก implement มากขึ้น ดังนั้นเรจะเปลี่ยน approach แทน

อีกวิธีหนึ่งในการคิด finding would-be position ของ element `x` ใน sorted array ไม่ใช่ "index ของ first element ที่ไม่น้อยกว่า `x`" แต่ "จำนวนของ elements ที่น้อยกว่า `x`." observation นี้ generate idea ต่อไปนี้: compare keys กับ `x` aggregate vector masks เข้า 32-bit mask (โดยที่แต่ละบิตสามารถ correspond ไป element ใดก็ได้ ตราบใดที่ mapping เป็น bijective) และจากนั้น call `popcnt` บนมัน returning จำนวนของ elements ที่น้อยกว่า `x`

trick นี้ lets เร perform local search อย่าง efficient และไม่จำเป็นต้อง shuffling:

```c++
typedef __m256i reg;

reg cmp(reg x, int *node) {
    reg y = _mm256_load_si256((reg*) node);
    return _mm256_cmpgt_epi32(x, y);
}

// returns how many keys are less than x
unsigned rank32(reg x, int *node) {
    reg m1 = cmp(x, node);
    reg m2 = cmp(x, node + 8);
    reg m3 = cmp(x, node + 16);
    reg m4 = cmp(x, node + 24);

    // take lower 16 bits from m1/m3 and higher 16 bits from m2/m4
    m1 = _mm256_blend_epi16(m1, m2, 0b01010101);
    m3 = _mm256_blend_epi16(m3, m4, 0b01010101);
    m1 = _mm256_packs_epi16(m1, m3); // can also use blendv here, but packs is simpler

    unsigned mask = _mm256_movemask_epi8(m1);
    return __builtin_popcount(mask);    
}
```

สังเกตว่า เนื่องจาก procedure นี้เรต้อง pad "key area" ด้วย infinities ซึ่งป้องกันเราไม่ให้เก็บ metadata ใน vacated cells (เว้นแต่เรจะยินดี spend ไม่กี่ cycles เพื่อ mask มันออกเมื่อ loading SIMD lane)

ตอนนี้ เพื่อ implement `lower_bound` เรสามารถ descend tree เหมือนที่เรทำใน S+ tree แต่ fetching pointer หลังจาก compute child number:

```c++
int lower_bound(int _x) {
    unsigned k = root;
    reg x = _mm256_set1_epi32(_x);
    
    for (int h = 0; h < H - 1; h++) {
        unsigned i = rank32(x, &tree[k]);
        k = tree[k + B + i];
    }

    unsigned i = rank32(x, &tree[k]);

    return tree[k + i];
}
```

Implementing search ง่าย และไม่ introduce overhead มากนัก ส่วนที่ยากคือ implementing insertion

### Insertion

ในด้านหนึ่ง correctly implementing insertion ใช้เวลามากโค้ด แต่ในอีกด้าน most ของ code นั้น executed very infrequently ดังนั้นเรไม่ต้อง care เกี่ยวกับ performance ของมันมากนัก Most often ทั้งหมดที่เรต้องทำคือ reaching leaf node (ซึ่งเรได้ figure out วิธีแล้ว) และจากนั้น insert new key ลงในมัน moving some suffix ของ keys หนึ่งตำแหน่งไปทางขวา Occasionally เรยังต้อง split node และ/หรือ update บาง ancestors แต่สิ่งนี้ relatively rare ดังนั้น let's focus บน most common execution path แรก

เพื่อ insert key ลงใน array ของ $(B - 1)$ sorted elements เรสามารถ load พวกมันใน vector registers แล้ว [mask-store](/hpc/simd/masking) พวกมันหนึ่งตำแหน่งไปทางขวาด้วย [precomputed](/hpc/compilation/precalc/) mask ที่บอกว่า elements ไหนต้องเขียนสำหรับ given `i`:

```c++
struct Precalc {
    alignas(64) int mask[B][B];

    constexpr Precalc() : mask{} {
        for (int i = 0; i < B; i++)
            for (int j = i; j < B - 1; j++)
                // everything from i to B - 2 inclusive needs to be moved
                mask[i][j] = -1;
    }
};

constexpr Precalc P;

void insert(int *node, int i, int x) {
    // need to iterate right-to-left to not overwrite the first element of the next lane
    for (int j = B - 8; j >= 0; j -= 8) {
        // load the keys
        reg t = _mm256_load_si256((reg*) &node[j]);
        // load the corresponding mask
        reg mask = _mm256_load_si256((reg*) &P.mask[i][j]);
        // mask-write them one position to the right
        _mm256_maskstore_epi32(&node[j + 1], mask, t);
    }
    node[i] = x; // finally, write the element itself
}
```

นี้ [constexpr magic](/hpc/compilation/precalc/) เป็นเพียง C++ feature ที่เราใช้

มีวิธีอื่น ๆ ที่จะทำ มัน some possibly more efficient แต่เรจะ stop ที่นี่ก่อน

เมื่อเร split node เรต้อง move ครึ่งหนึ่งของ keys ไป node อื่น ดังนั้น let's write อีก primitive ที่ทำสิ่งนี้:

```c++
// move the second half of a node and fill it with infinities
void move(int *from, int *to) {
    const reg infs = _mm256_set1_epi32(INT_MAX);
    for (int i = 0; i < B / 2; i += 8) {
        reg t = _mm256_load_si256((reg*) &from[B / 2 + i]);
        _mm256_store_si256((reg*) &to[i], t);
        _mm256_store_si256((reg*) &from[B / 2 + i], infs);
    }
}
```

ด้วยสอง vector functions เหล่านี้ implement แล้ว เรตอนนี้สามารถ very carefully implement insertion:

```c++
void insert(int _x) {
    // the beginning of the procedure is the same as in lower_bound,
    // except that we save the path in case we need to update some of our ancestors
    unsigned sk[10], si[10]; // k and i on each iteration
    //           ^------^ We assume that the tree height does not exceed 10
    //                    (which would require at least 16^10 elements)
    
    unsigned k = root;
    reg x = _mm256_set1_epi32(_x);

    for (int h = 0; h < H - 1; h++) {
        unsigned i = rank32(x, &tree[k]);

        // optionally update the key i right away
        tree[k + i] = (_x > tree[k + i] ? _x : tree[k + i]);
        sk[h] = k, si[h] = i; // and save the path
        
        k = tree[k + B + i];
    }

    unsigned i = rank32(x, &tree[k]);

    // we can start computing the is-full check before insertion completes
    bool filled  = (tree[k + B - 2] != INT_MAX);

    insert(tree + k, i, _x);

    if (filled) {
        // the node needs to be split, so we create a new leaf node
        move(tree + k, tree + n_tree);
        
        int v = tree[k + B / 2 - 1]; // new key to be inserted
        int p = n_tree;              // pointer to the newly created node
        
        n_tree += B;

        for (int h = H - 2; h >= 0; h--) {
            // ascend and repeat until we reach the root or find a the node is not split
            k = sk[h], i = si[h];

            filled = (tree[k + B - 3] != INT_MAX);

            // the node already has a correct key (the right one)
            //                  and a correct pointer (the left one)
            insert(tree + k,     i,     v);
            insert(tree + k + B, i + 1, p);
            
            if (!filled)
                return; // we're done

            // create a new internal node
            move(tree + k,     tree + n_tree);     // move keys
            move(tree + k + B, tree + n_tree + B); // move pointers

            v = tree[k + B / 2 - 1];
            tree[k + B / 2 - 1] = INT_MAX;

            p = n_tree;
            n_tree += 2 * B;
        }

        // if reach here, this means we've reached the root,
        // and it was split into two, so we need a new root
        tree[n_tree] = v;

        tree[n_tree + B] = root;
        tree[n_tree + B + 1] = p;

        root = n_tree;
        n_tree += 2 * B;
        H++;
    }
}
```

มี inefficiencies มากมาย แต่ luckily body ของ `if (filled)` executed very infrequently — ประมาณทุก $\frac{B}{2}$ insertions — และ insertion performance ไม่ really top priority ของเรา ดังนั้นเรจะ just leave มันที่นี่

## Evaluation

เรา implement เพียง `insert` และ `lower_bound` ดังนั้นนี่คือสิ่งที่เรจะวัด

เร want การ evaluate ใช้เวล reason time ดังนั้น benchmark ของเรเป็น loop ที่ alternates ระหว่างสอง steps:

- Increase structure size จาก $1.17^k$ ไป $1.17^{k+1}$ ด้วย individual `insert`s และวัดเวลาที่ใช้
- Perform $10^6$ random `lower_bound` queries และวัดเวลาที่ใช้

เร start ที่ขนาด $10^4$ และจบที่ $10^7$ สำหรับประมาณ $50$ data points รวมกัน เร generate data สำหรับทั้งสอง query types อย่าง uniformly ใน $[0, 2^{30})$ range และ independently ระหว่าง stages เนื่องจาก data generation process อนุญาต repeated keys เรเปรียบเทียบกับ `std::multiset` และ `absl::btree_multiset`[^absl] แม้เรยัง refer พวกมันเป็น `std::set` และ `absl::btree` เพื่อ brevity เรยัง enable [hugepages](/hpc/cpu-cache/paging) ใน system level สำหรับทุกสาม runs

[^absl]: หากคุณคิดด้วยว่าเพียงการเปรียบเทียบกับ Abseil's B-tree ไม่ convincing พอ [feel free](https://github.com/sslotin/amh-code/tree/main/b-tree) ที่จะ add favorite search tree ของคุณไป benchmark

<!--

Keys are uniform แต่เรไม่ควร rely บนข้อเท็จจริงนั้น (เช่น ใช้ interpolation search)

มัน common ที่ >90% ของ operations เป็น lookups การ optimize searches สำคัญเพราะทุก operation อื่นเริ่มด้วย locating key

ฉันขอโทษทุกคนอื่น ๆ แต่นี่คือ sort ของความผิดของคุณสำหรับการไม่ใช้ public benchmark

-->

performance ของ B− tree matches สิ่งที่เรา originally predicted — อย่างน้อยสำหรับ lookups:

relative speedup แปรผันกับ structure size — 7-18x/3-8x เหนือ STL และ 3-7x/1.5-2x เหนือ Abseil:

Insertions เร็วกว่าเพียง 1.5-2 เท่าสำหรับ `absl::btree` ซึ่งใช้ scalar code เพื่อทำทุกอย่าง best guess ของฉันว่าทำไม insertions *ที่* ช้าคือเนื่องจาก data dependency: เนื่องจาก tree nodes อาจเปลี่ยน CPU ไม่สามารถ start processing next query ก่อน previous one finishes (true latency ของทั้งสอง queries ไกล้เคียงกันและ ~3x ของ reciprocal throughput ของ `lower_bound`)

 ของ `lower_bound` increases ใน discrete steps: มันเริ่มที่ 3.5ns เมื่อมีเพียง root เพื่อ visit จากนั้น grows ไป 6.5ns (สอง nodes) แล้วไป 12ns (สาม nodes) แล้ว hits L2 cache (ไม่ shown บน graphs) และ starts increasing มากขึ้น smoothly แต่ยังคงมี noticeable spikes เมื่อ tree height เพิ่มขึ้น

Interestingly B− tree outperforms `absl::btree` แม้เมื่อมันเก็บเพียงหนึ่ง key: มันใช้เวลาประมาณ 5ns stalling บน [branch misprediction](/hpc/pipelining/branching/) ในขณะที่ (the search ใน) B− tree entirely branchless

### Possible Optimizations

ใน previous endeavors ของเราใน data structure optimization มัน helped มากที่จะทำให้จำนวน variables เป็น compile-time constants ได้: compiler สามารถ hardcode constants เหล่านี้เข้า machine code simplify arithmetic unroll all loops และทำสิ่งดี ๆ อื่น ๆ อีกมากสำหรับเรา

สิ่งนี้จะไม่เป็นปัญหาเลยหาก tree ของเรามี constant height แต่ไม่ มัน *largely* constant อย่างไรก็ตาม: height rarely เปลี่ยน และในความเป็นจริง ภายใต้ constraints ของ benchmark maximum height เพียง 6

สิ่งที่เรสามารถทำคือ pre-compile `insert` และ `lower_bound` functions สำหรับ several different compile-time constant heights และ switch ระหว่างพวกมันเมื่อ tree grows idiomatic C++ way คือใช้ virtual functions แต่ฉัน prefer explicit และใช้ raw function pointers ดังนี้:

```c++
void (*insert_ptr)(int);
int (*lower_bound_ptr)(int);

void insert(int x) {
    insert_ptr(x);
}

int lower_bound(int x) {
    return lower_bound_ptr(x);
}
```

เรา now define template functions ที่มี tree height เป็น parameter และใน grow-tree block ภายใน `insert` function เรเปลี่ยน pointers เมื่อ tree grows:

```c++
template <int H>
void insert_impl(int _x) {
    // ...
}

template <int H>
void insert_impl(int _x) {
    // ...
    if (/* tree grows */) {
        // ...
        insert_ptr = &insert_impl<H + 1>;
        lower_bound_ptr = &lower_bound_impl<H + 1>;
    }
}

template <>
void insert_impl<10>(int x) {
    std::cerr << "This depth was not supposed to be reached" << std::endl;
    exit(1);
}
```

<!--
insert_ptr = &insert_impl<1>;
lower_bound_ptr = &lower_bound_impl<1>;
-->

ฉัน tried แต่ไม่ได้ performance improvement ใด ๆ กับสิ่งนี้ แต่ฉันยังคงมี high hope สำหรับ approach นี้เพราะ compiler สามารถ (theoretically) remove `sk` และ `si` completely removing any temporary storage และเพียง reading และ computing ทุกอย่างครั้งเดียว greatly optimizing `insert` procedure

Insertion อาจ optimize เพิ่มเติมโดยใช้ larger block size เนื่องจาก node splits จะ rare แต่สิ่งนี้แลกกับ slower lookups เรยังสามารถ try different node sizes สำหรับ different layers: leaves ควร probably larger กว่า internal nodes

**Another idea** คือ move extra keys บน insert ไป sibling node delaying node split นานที่สุดเท่าที่เป็นไปได้

หนึ่ง modification เฉพาะเช่นนี้ known เป็น B* tree มัน moves last key ไป next node หาก current one full และเมื่อทั้งสอง nodes กลายเป็น full มัน jointly splits ทั้งสอง producing สาม nodes ที่ ⅔ full สิ่งนี้ reduces memory overhead (nodes จะ ⅚ full โดยเฉลี่ย) และ increases fanout factor ลด height ซึ่งช่วยทุก operations

เทคนิคนี้สามารถ even extended ไป say สามต่อสี่ splits แม้ว่า further generalization จะแลกกับ slower `insert`

**และ yet another idea** คือกำจัด (some) pointers ตัวอย่างเช่น สำหรับ large trees เร probably afford small [S+ tree](../data-structures/s-tree) สำหรับ $16 \cdot 17$ หรือ so elements เป็น root ซึ่งเร rebuild จาก scratch ในแต่ละ infrequent occasion เมื่อมันเปลี่ยน คุณไม่สามารถ extend มันไป whole tree น่าเสียดาย: ฉันเชื่อว่ามี paper somewhere ที่บอกว่าเรไม่สามารถ turn dynamic structure fully implicit โดยไม่ต้อง do $\Omega(\sqrt n)$ operations per query ด้วย

เรยังสามารถ try some non-tree data structures เช่น [skip list](https://en.wikipedia.org/wiki/Skip_list) มี even [successful attempt](https://doublequan.github.io/) ที่จะ vectorize มัน — แม้ speedup จะไม่ impressive มาก ฉันมี low hope ว่า skip-list โดยเฉพาะสามารถ improve แต่ก็อาจ achieve higher total throughput ใน concurrent setting

### Other Operations

เพื่อ *delete* key เรสามารถ similarly locate และ remove มันจาก node ด้วย sama mask-store trick หลังจากนั้น หาก node อย่างน้อย half-full เร done มิฉะนั้น เร try borrow key จาก next sibling หาก sibling มีมากกว่า $\frac{B}{2}$ keys เร append first key ของมันและ shift keys ของมันหนึ่งไปทางซ้าย มิฉะนั้นทั้ง current node และ next node มีน้อยกว่า $\frac{B}{2}$ keys ดังนั้นเรสามารถ merge พวกมัน หลังจากนั้นเราไป parent และ iteratively delete key ที่นั่น

อีกสิ่งที่เรอาจอยาก implement คือ *iteration* Bulk-loading แต่ละ key จาก `l` ไป `r` เป็น very common pattern — เช่น ใน `SELECT abc ORDER BY xyz` type ของ queries ใน databases — และ B+ trees มักเก็บ pointers ไป next node ใน data layer เพื่ออนุญาต iteration type นี้ ใน B− trees เนื่องจากเราใช้ much smaller node size เรอาจ experience [pointer chasing](/hpc/cpu-cache/latency/) problems หากเรทำเช่นนี้ การไป parent และ reading all its $B$ pointers probably เร็วกว่า เนื่องจากมัน negates ปัญหานี้ ดังนั้น stack of ancestors (the `sk` และ `si` arrays ที่เราใช้ใน `insert`) สามารถ serve เป็น iterator และอาจแม้แต่ดีกว่า separately storing pointers ใน nodes

เรสามารถ easily implement ประกอบ everything ที่ `std::set` ทำ แต่ B− tree เหมือน any other B-tree มีโอกาส unlikely ที่จะกลายเป็น drop-in replacement ให้ `std::set` เนื่อง requirement ของ pointer stability: pointer ไป element ควร remain valid เว้นแต่ element ถูก deleted ซึ่ง hard เพื่อ achieve เมื่อเร split และ merge nodes ตลอดเวลา นี่เป็น major problem ไม่เพียง search trees แต่ most data structures โดยทั่วไป: การมีทั้ง pointer stability และ high performance พร้อมกัน near δυνατό impossible

<!--
Maybe if the C++ standard adds something like `std::set_with_unstable_pointers`

We can't store junk in keys.
-->

## Acknowledgements

Thanks to [Danila Kutenin](https://danlark.org/) จาก Google สำหรับ meaningful discussions ของ applicability และการใช้ B-trees ใน Abseil

<!-- One interesting use case is *rope*, also known as *cord*, which is used for wrapping strings in a tree to support mass operations. For example, editing a very large text file. Which is the topic. -->

## ที่มาและใบอนุญาต
แปลจากบทความภาษาอังกฤษ “Search Trees” โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้สัญญาอนุญาต CC BY-NC 4.0 — ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/data-structures/b-tree.md

## ภาพประกอบต้นฉบับ

![](../img/btree-absolute.svg)

![](../img/btree-relative.svg)

![](../img/btree-absl.svg)
