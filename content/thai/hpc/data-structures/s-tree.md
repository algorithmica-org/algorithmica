---
title: Static B-Trees
weight: 2
---

ส่วนนี้เป็น follow-up ต่อ [ส่วนก่อนหน้า](../data-structures/binary-search) ซึ่งเรา optimize binary search โดยการ removing branching และปรับปรุง memory layout ที่นี่เรจะยัง searching ใน sorted arrays แต่คราวนี้เราไม่จำกัดแค่ fetching และ comparing เพียงหนึ่ง element ในแต่ละครั้ง

ในส่วนนี้เร generalize techniques ที่เรพัฒนาสำหรับ binary search ไป *static B-trees* และ accelerate พวกมันเพิ่มเติมด้วย [SIMD instructions](/hpc/simd) โดยเฉพาะเรพัฒนา two new implicit data structures:

- The [first](#b-tree-layout) based บน memory layout ของ B-tree และขึ้นกับ array size เป็นขึ้นถึง 8x เร็วกว่า `std::lower_bound` ขณะที่ใช้ space เดียวกับ array และเพียงต้องการ permutation ของ elements ของมัน
- The [second](#b-tree-layout-1) based บน memory layout ของ B+ tree และเป็นขึ้นถึง 15x เร็วกว่า `std::lower_bound` ขณะที่ใช้เพียง 6-7% มากกว่ามemory — หรือ 6-7% **ของ** memory หากเรสามารถ keep original sorted array

เพื่อ distinguish พวกมันจาก B-trees — structures ที่มี pointers, hundreds to thousands of keys ต่อ node และ empty spaces ใน them — เรจะใช้ names *S-tree* และ *S+ tree* เพื่อ refer ถึง particular memory layouts เหล่านี้[^name]

[^name]: [Similar to B-trees](https://en.wikipedia.org/wiki/B-tree#Origin) "the more you think about what the S in S-trees means, the better you understand S-trees."

To the best of my knowledge นี่เป็น significant improvement เหนือ existing [approaches](http://kaldewey.com/pubs/FAST__SIGMOD10.pdf) As before เรใช้ Clang 10 targeting Zen 2 CPU แต่ performance improvements ควร approximately transfer ไป most other platforms รวม Arm-based chips ใช้ [this single-source benchmark](https://github.com/sslotin/amh-code/blob/main/binsearch/standalone.cc) ของ final implementation หากคุณ want test มันบนเครื่องของคุณ

นี่เป็น long article และเนื่องจากมันยัง serves เป็น [textbook](/hpc/) case study เรจะ improve algorithm ใน incremental way สำหรับ pedagogical goals หากคุณ already expert และ comfortable reading [intrinsic](/hpc/simd/intrinsics)-heavy code กับ little to no context คุณสามารถ jump ตรงไป [final implementation](#implicit-b-tree-1)

## B-Tree Layout

B-trees generalize concept ของ binary search trees โดยอนุญาต nodes มีมากกว่าสอง children แทนที่จะ single key node ของ B-tree ของ order $k$ สามารถ contain up to $B = (k - 1)$ keys เก็บใน sorted order และ up to $k$ pointers ไป child nodes แต่ละ child $i$ satisfies property ที่ all keys ใน subtree ของมันอยู่ระหว่าง keys $(i - 1)$ และ $i$ ของ parent node (หาก exist)

main advantage ของ approach นี้คือมัน reduces tree height โดย $\frac{\log_2 n}{\log_k n} = \frac{\log k}{\log 2} = \log_2 k$ times ขณะที่ fetching แต่ละ node ยัง takes roughly same time — ตราบใดที่มัน fits ใน single [memory block](/hpc/external-memory/hierarchy/)

B-trees ส่วนใหญ่พัฒนาเพื่อ managing on-disk databases ที่ latency ของ randomly fetching เพียงหนึ่ง byte เทียบเท่ากับเวลาที่ take เพื่อ read ถัดไป 1MB of data sequentially สำหรับ use case ของเราเรจะใช้ block size ของ $B = 16$ elements — หรือ $64$ bytes ซึ่งเป็น cache line size — ซึ่งทำให้ tree height และ total number ของ cache line fetches per query $\log_2 17 \approx 4$ times น้อยกว่าเมื่อเทียบกับ binary search

### Implicit B-Tree

Storing และ fetching pointers ใน B-tree node wastes precious cache space และ decreases performance แต่พวกมัน essential สำหรับ changing tree structure บน inserts และ deletions แต่เมื่อไม่มี updates และ structure ของ tree เป็น *static* เรสามารถกำจัด pointers ซึ่งทำให้ structure *implicit*

หนึ่งใน ways ที่จะ achieve สิ่งนี้คือ generalizing the [Eytzinger numeration](../data-structures/binary-search#eytzinger-layout) ไป $(B + 1)$-ary trees:

- root node numbered $0$.
- Node $k$ มี $(B + 1)$ child nodes numbered $\\{k \cdot (B + 1) + i + 1\\}$ สำหรับ $i \in [0, B]$.

d้วยวิธีนี้เรสามารถใช้เพียง $O(1)$ additional memory โดย allocating หนึ่ง large two-dimensional array ของ keys และ relying บน index arithmetic เพื่อ locate children nodes ใน tree:

```c++
const int B = 16;

int nblocks = (n + B - 1) / B;
int btree[nblocks][B];

int go(int k, int i) { return k * (B + 1) + i + 1; }
```

numeration นี้ automatically makes B-tree complete หรือ almost complete กับ height ของ $\Theta(\log_{B + 1} n)$ หาก length ของ initial array ไม่เป็น multiple ของ $B$ last block จะ padded ด้วย largest value ของ data type ของมัน

### Construction

เรสามารถ construct B-tree เหมือน how เร constructed Eytzinger array — โดย traversing search tree:

```c++
void build(int k = 0) {
    static int t = 0;
    if (k < nblocks) {
        for (int i = 0; i < B; i++) {
            build(go(k, i));
            btree[k][i] = (t < n ? a[t++] : INT_MAX);
        }
        build(go(k, B));
    }
}
```

มันถูกต้องเพราะแต่ละ value ของ initial array จะ copied ไป unique position ใน resulting array และ tree height เป็น $\Theta(\log_{B+1} n)$ เนื่องจาก $k$ multiplied ด้วย $(B + 1)$ ทุกครั้งที่เร descend เข้า child node

สังเกตว่า numeration นี้ causes slight imbalance: left-er children อาจมี larger subtrees แม้สิ่งนี้เป็นจริงเฉพาะสำหรับ $O(\log_{B+1} n)$ parent nodes

### Searches

เพื่อ find lower bound เรต้อง fetch $B$ keys ใน node find first key $a_i$ ที่ $i$-th child — และ continue จนกว่า reach leaf node มี some variability ใน how จะ find first key ตัวอย่างเช่น เร could do tiny internal binary search ที่ makes $O(\log B)$ iterations หรือ maybe just compare แต่ละ key sequentially ใน $O(B)$ เวลา จนกว่า find local lower bound hopefully exiting จาก loop บิต early

แต่เรไม่ going to ทำเช่นนั้น — เพราะเรสามd) มัน doesn't work ดีกับ branching ดังนั้น essentially สิ่งที่เร want ทำคือ compare กับ all $B$ elements ไม่ว่า will compute bitmask ออกจาก comparisons เหล่านั้น และจากนั้นใช้ `ffs` instruction เพื่อ find บิตที่ correspond กับ first non-lesser element:

```cpp
int mask = (1 << B);

for (int i = 0; i < B; i++)
    mask |= (btree[k][i] >= x) << i;

int i = __builtin_ffs(mask) - 1;
// now i is the number of the correct child node
```

น่าเสียดาย คอมไพเลอร์ยังไม่ฉลาดพอที่จะ [เวกเตอร์อัตโนมัติ](/hpc/simd/auto-vectorization/) ให้โค้ดนี้ ดังนั้นเรจึงต้องปรับโค้ดด้วยตนเอง ใน AVX2 เรสามารถ load 8 elements compare พวกมันกับ search key producing a [vector mask](/hpc/simd/masking/) และจากนั้น extract scalar mask จากมันด้วย `movemask` นี่เป็น minimized illustrated example ของสิ่งที่เร want ทำ:

```center
       y = 4        17       65       103     
       x = 42       42       42       42      
   y ≥ x = 00000000 00000000 11111111 11111111
           ├┬┬┬─────┴────────┴────────┘       
movemask = 0011                               
           ┌─┘                                
     ffs = 3                                  
```

เนื่องจากเราถูกจำกัด process เพียง 8 elements ในแต่ละครั้ง (half ขนาด block / cache line ของเรา) เรต้อง split elements เป็นสอง groups และจากนั้น combine สอง 8-bit masks เพื่อทำสิ่งนี้มัน slightly easier ที่จะ swap condition สำหรับ `x > y` และ compute inverted mask แทน:

```c++
typedef __m256i reg;

int cmp(reg x_vec, int* y_ptr) {
    reg y_vec = _mm256_load_si256((reg*) y_ptr); // load 8 sorted elements
    reg mask = _mm256_cmpgt_epi32(x_vec, y_vec); // compare against the key
    return _mm256_movemask_ps((__m256) mask);    // extract the 8-bit mask
}
```

ตอนนี้เพื่อ process entire block เรต้อง call มันสองครั้ง และ combine masks:

```c++
int mask = ~(
    cmp(x, &btree[k][0]) +
    (cmp(x, &btree[k][8]) << 8)
);
```

เพื่อ descend ลง tree เรใช้ `ffs` บน mask นั้นเพื่อ get correct child number และ just call `go` function ที่เร define ก่อนหน้า:

```c++
int i = __builtin_ffs(mask) - 1;
k = go(k, i);
```

เพื่อ actually return result ในที่สุด เร'd want just fetch `btree[k][i]` ใน last node ที่เรา visited แต่ problem คือบางครั้ง local lower boเอิญมากกว่าทุก keys ใน node เร could ในทางทฤษฎี do same thing ที่เรทำสำหรับ [Eytzinger binary search](../data-structures/binary-search/#search-implementation) และ restore correct element *หลังจาก* เรคำนวณ last index แต่เรไม่ have nice bit trick คราวนี้ และต้องทำ lots ของ [divisions by 17](/hpc/arithmetic/division) เพื่อ compute มัน ซึ่งจะช้าและ almost certainly ไม่ worth มัน

แทนเรแค่สามารถ remember และ return last local lower bound ที่เรา encountered เมื่อ descend tree:

```c++
int lower_bound(int _x) {
    int k = 0, res = INT_MAX;
    reg x = _mm256_set1_epi32(_x);
    while (k < nblocks) {
        int mask = ~(
            cmp(x, &btree[k][0]) +
            (cmp(x, &btree[k][8]) << 8)
        );
        int i = __builtin_ffs(mask) - 1;
        if (i < B)
            res = btree[k][i];
        k = go(k, i);
    }
    return res;
}
```

implementation นี้ outperforms all previous binary search implementations และโดย /b-tree.jpg)

สิ่งนี้ suggests ว่าเร pr่อ improve บน *dynamic* search trees ด้วย large margin เช่นกัน

เพื่อ validate hypothesis นี้ฉัน added array ของ 17 indices สำหรับแต่ละ node ที่ point ไป where children ของพวกมันควร และใช้ array นี้เพื่อ descend tree แทน usual implicit numbering array นี้ separate จาก tree ไม่ aligned และแม้แต่ไม่ on hugepage — เพียง optimization ที่เร do คือ prefetch first และ last pointer ของ node

ฉันยัง added [B-tree จาก Abseil](https://abseil.io/blog/20190812-btree) ไป comparison ซึ่งเป็นเพียง widely-used B-tree implementation ที่ฉันรู้จัก มัน performs เพียง slightly ดีกว่า `std::lower_bound` ขณะที่ S+ tree กับ pointers เป็น ~15x เร็วกว่า สำหรelative.svg)all.svg)

ของ course comparison นnamic search tree เป็น more high-dimensional problem

เร'd also need implement update operation ซึ่งจะไม่ efficient มากนัก และสำหรับมันเร'd need sacrifice fanout factor แต่ยัง seems เป็นไปได้ที่จะ implement 10-20x เร็วกว่า `std::set` และ 3-5x เร็วกว่า `absl::btree_set` ขึ้นกับ how คุณ define "faster" — และนี่เป็น one ของสิ่งที่เร'll [attempt to do next](../data-structures/b-tree)

### Acknowledgements

นี้ [StackOverflow answer](https://stackoverflow.com/questions/20616605/using-simd-avx-sse-for-tree-traversal) โดย Cory Nelson เป็นที่ที่ฉัน took permuted 16-element search trick

```c++
const int P = 1 << 21;                        // page size in bytes (2MB)
const int T = (64 * nblocks + P - 1) / P * P; // can only allocate whole number of pages
btree = (int(*)[16]) std::aligned_alloc(P, T);
madvise(btree, T, MADV_HUGEPAGE);
```

```c++
constexpr int height(int n) {
    // grow the tree until its size exceeds n elements
    int s = 0, // total size so far
        l = B, // size of the next layer
        h = 0; // height so far
    while (s + l - B < n) {
        s += l;
        l *= (B + 1);
        h++;
    }
    return h;
}

const int H = height(N);
```

```c++
constexpr std::pair<int, int> precalc(int n) {
    int s = 0, // total size
        l = B, // size of next layer
        h = 0; // height so far
    while (s + l - B < n) {
        s += l;
        l *= (B + 1);
        h++;
    }
    int r = (n - s + B - 1) / B; // remaining blocks on the last layer
    return {h, s / B + (r + B) / (B + 1) * (B + 1)};
}

const int [height, nblocks] = precalc(N);
```

```c++
unsigned rank(reg x, int* y) {
    reg a = _mm256_load_si256((reg*) y);
    reg b = _mm256_load_si256((reg*) (y + 8));

    reg ca = _mm256_cmpgt_epi32(a, x);
    reg cb = _mm256_cmpgt_epi32(b, x);

    reg c = _mm256_packs_epi32(ca, cb);
    int mask = _mm256_movemask_epi8(c);

    // we need to divide the result by two because we call movemask_epi8 on 16-bit masks:
    return __tzcnt_u32(mask) >> 1;
}
```

```c++
void permute(int *node) {
    const reg perm = _mm256_setr_epi32(4, 5, 6, 7, 0, 1, 2, 3);
    reg* middle = (reg*) (node + 4);
    reg x = _mm256_loadu_si256(middle);
    x = _mm256_permutevar8x32_epi32(x, perm);
    _mm256_storeu_si256(middle, x);
}
```

```c++
const int translate[17] = {
    0, 1, 2, 3,
    8, 9, 10, 11,
    4, 5, 6, 7,
    12, 13, 14, 15,
    0
};

void update(int &res, int* node, unsigned i) {
    int val = node[translate[i]];
    res = (i < B ? val : res);
}
```

```c++
int lower_bound(int _x) {
    int k = 0, res = INT_MAX;
    reg x = _mm256_set1_epi32(_x - 1);
    for (int h = 0; h < H - 1; h++) {
        unsigned i = rank(x, &btree[k]);
        update(res, &btree[k], i);
        k = go(k, i);
    }
    // the last branch:
    if (k < nblocks) {
        unsigned i = rank(x, btree[k]);
        update(res, &btree[k], i);
    }
    return res;
}
```

```c++
// number of B-element blocks in a layer with n keys
constexpr int blocks(int n) {
    return (n + B - 1) / B;
}

// number of keys on the layer previous to one with n keys
constexpr int prev_keys(int n) {
    return (blocks(n) + B) / (B + 1) * B;
}

// height of a balanced n-key B+ tree
constexpr int height(int n) {
    return (n <= B ? 1 : height(prev_keys(n)) + 1);
}

// where the layer h starts (layer 0 is the largest)
constexpr int offset(int h) {
    int k = 0, n = N;
    while (h--) {
        k += blocks(n) * B;
        n = prev_keys(n);
    }
    return k;
}

const int H = height(N);
const int S = offset(H); // the tree size is the offset of the (non-existent) layer H

int *btree; // the tree itself is stored in a single hugepage-aligned array of size S
```

```c++
memcpy(btree, a, 4 * N);

for (int i = N; i < S; i++)
    btree[i] = INT_MAX;
```

```c++
for (int h = 1; h < H; h++) {
    for (int i = 0; i < offset(h + 1) - offset(h); i++) {
        // i = k * B + j
        int k = i / B,
            j = i - k * B;
        k = k * (B + 1) + j + 1; // compare to the right of the key
        // and then always to the left
        for (int l = 0; l < h - 1; l++)
            k *= (B + 1);
        // pad the rest with infinities if the key doesn't exist 
        btree[offset(h) + i] = (k * B < N ? btree[k * B] : INT_MAX);
    }
}
```

```c++
for (int i = offset(1); i < S; i += B)
    permute(btree + i);
```

```c++
int lower_bound(int _x) {
    unsigned k = 0; // we assume k already multiplied by B to optimize pointer arithmetic
    reg x = _mm256_set1_epi32(_x - 1);
    for (int h = H - 1; h > 0; h--) {
        unsigned i = permuted_rank(x, btree + offset(h) + k);
        k = k * (B + 1) + i * B;
    }
    unsigned i = direct_rank(x, btree + k);
    return btree[k + i];
}
```

```c++
clock_t start = clock();

for (int i = 0; i < m; i++)
    checksum ^= lower_bound(q[i]);

float seconds = float(clock() - start) / CLOCKS_PER_SEC;
printf("%.2f ns per query\n", 1e9 * seconds / m);
```

```c++
int last = 0;

for (int i = 0; i < m; i++) {
    last = lower_bound(q[i] ^ last);
    checksum ^= last;
}
```

```c++
void permute32(int *node) {
    // a b c d 1 2 3 4 -> (a c) (b d) (1 3) (2 4) -> (a c) (1 3) (b d) (2 4)
    reg x = _mm256_load_si256((reg*) (node + 8));
    reg y = _mm256_load_si256((reg*) (node + 16));
    _mm256_storeu_si256((reg*) (node + 8), y);
    _mm256_storeu_si256((reg*) (node + 16), x);
    permute16(node);
    permute16(node + 16);
}

unsigned permuted_rank32(reg x, int *node) {
    reg a = _mm256_load_si256((reg*) node);
    reg b = _mm256_load_si256((reg*) (node + 8));
    reg c = _mm256_load_si256((reg*) (node + 16));
    reg d = _mm256_load_si256((reg*) (node + 24));

    reg ca = _mm256_cmpgt_epi32(a, x);
    reg cb = _mm256_cmpgt_epi32(b, x);
    reg cc = _mm256_cmpgt_epi32(c, x);
    reg cd = _mm256_cmpgt_epi32(d, x);

    reg cab = _mm256_packs_epi32(ca, cb);
    reg ccd = _mm256_packs_epi32(cc, cd);
    reg cabcd = _mm256_packs_epi16(cab, ccd);
    unsigned mask = _mm256_movemask_epi8(cabcd);

    return __tzcnt_u32(mask);
}
```

```c++
unsigned rank32(reg x, int *node) {
    unsigned mask = cmp(x, node)
                  | (cmp(x, node + 8) << 8)
                  | (cmp(x, node + 16) << 16)
                  | (cmp(x, node + 24) << 24);
```

## ที่มาและใบอนุญาต
แปลจากบทความภาษาอังกฤษ “Static B-Trees” โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้สัญญาอนุญาต CC BY-NC 4.0 — ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/data-structures/s-tree.md

## ภาพประกอบต้นฉบับ

![](../img/b-tree.jpg)

![](../img/search-btree.svg)

![](../img/search-btree-hugepages.svg)

![](../img/search-btree-optimized.svg)

![](../img/bplus.png)

![](../img/search-bplus.svg)

![](../img/search-all.svg)

![](../img/search-relative.svg)

![](../img/search-relative-latency.svg)

![](../img/search-bplus-other.svg)

![](../img/search-latency-bplus.svg)

![](../img/search-set-relative.svg)

![](../img/search-set-relative-all.svg)
