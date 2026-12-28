---
title: Binary Search
weight: 1
published: true
---

<!-- mention interpolation search and radix trees? -->

ขณะที่การปรับปรุง speed ของ user-facing applications เป็น end goal ของ performance engineering people ไม่ really get excited มากกว่า 5-10% improvements ในบาง databases. Yes นี่คือสิ่งที่ software engineers ได้รับค่าจ้าง แต่ optimizations ประเภทนี้ tend เป็น too intricate และ system-specific เพื่อ readily generalized ไป software อื่น

แทนที่ most fascinating showcases ของ performance engineering คือ multifold optimizations ของ textbook algorithms: ประเภทที่ everybody รู้และ deemed ซับซ้อนน้อยจนจะไม่ even เกิดขึ้น try เพื่อ optimize พวกมันในแรกที่ สิ optimizations เหล่านี้ง่ายและ instructive และสามารถ adopted ที่อื่นมาก ท่วม surprisingly ไม่ rare เท่าที่คุณคิด

<!-- Yet with remarkable periodicity things can be optimized to ridiculous levels of performance. -->

ในส่วนนี้เร focus บนหนึ่ง algorithm พื้นฐานดังกล่าว — *binary search* — และ implement สอง variants ของมันที่ depending บน problem size เป็นขึ้นถึง 4x เร็วกว่า `std::lower_bound` xid ยังคง under เพียง 15 lines of code

first algorithm achieves สิ่งนี้โดยการ removing [branches](/hpc/pipelining/branching) และ second ยัง optimize memory layout เพื่อ achieve better [cache system](/hpc/cpu-cache) performance สิ่งนี้ technically disqualifies มันจาก being drop-in replacement สำหรับ `std::lower_bound` เนื่องจากมัน needs to permute elements ของ array ก่อนที่จะสามารถ start answering queries — แต่ฉันไม่สามารถจำได้ lots of scenarios ที่คุณได้ sorted array แต่ไม่สามารถ afford spend linear time บน preprocessing

<!--

- *Branchless binary search* ที่ขึ้นถึง 3x เร็วกว่าใน *small* arrays และสามารถ act เป็น drop-in replacement ให้ `std::lower_bound`.
- *Eytzinger binary search* ที่ rearranges elements ของ sorted array ใน cache-friendly way ก็ 3x เร็วกว่าใน small arrays และ 2x เร็วกว่าใน large arrays.

-->

the usual disclaimer: CPU เป็น [Zen 2](https://www.7-cpu.com/cpu/Zen2.html), RAM เป็น [DDR4-2666](/hpc/cpu-cache/) และ compiler ที่เรจะใช้โดย default เป็น Clang 10 performance บนเครื่องของคุณอาจแตกต่าง ดังนั้นฉัน highly encourage [ไปและทดสอบ](https://godbolt.org/z/14rd5Pnve) ด้วยตัวเอง

<!--

มัน performs สlightly worse บน array sizes ที่ fit lower layers ของ cache แต่ใน low-bandwidth environments มันสามารถเร็วขึ้นถึง 3x (หรือ 7x เร็วกว่า `std::lower_bound`). GCC sucked ในทุก benchmarks ดังนั้นเรจะ mostly ใช้ Clang (10.0). CPU เป็น Zen 2 แม้ results ควร transferable ไป platforms อื่น ๆ รวม most Arm-based chips.

CPU เป็น Zen 2 และ as always results เป็น bit architecture dependent แม้ results ควร transferable ไป platforms อื่น ๆ รวม most Arm-based chips.

นี่เป็น large article ซึ่งจะ turn เป็น multi-hour read. หากคุณ comfortable reading [intrinsic](/hpc/simd/intrinsics)-heavy code โดยไม่มี context ใด ๆ คุณสามารถ skim ผ่านแรกสี่ implementations และ jump ตรงไป last section.

Build up understanding gradually แต่คุณสามารถ skip พวกมัน.

-->

## Binary Search

<!--

For our benchmark, we create an array of random integers of size `n` and sort it. Then, each implementations can do some preprocessing:

```c++
void prepare(int *a, int n);
int lower_bound(int x);
```

Already sorted array `t` ของขนาด `n`.

เรกำลังจะ create array ที่ชื่อ `a` ไป array ที่ชื่อ `t`.

-->

นี่คือ standard way ของ searching สำหรับแรก element ที่ไม่น้อยกว่า `x` ใน sorted array `t` ของ `n` integers ที่คุณสามารถ find ในบาง introductory computer science textbook:

```c++
int lower_bound(int x) {
    int l = 0, r = n - 1;
    while (l < r) {
        int m = (l + r) / 2;
        if (t[m] >= x)
            r = m;
        else
            l = m + 1;
    }
    return t[l];
}
```

<!-- We maintain the indices of first and the last element that may be the answer, compare the element the middle he search interval by half depending how the comparison went. Beautiful in its simplicity. -->

Find middle element ของ search range, compare มันกับ `x`, shrink range ครึ่งหนึ่ง สวยในความเรียบง่ายของมัน

similar approach employed โดย `std::lower_bound` ยกเว้นว่ามันต้องการ generic มากขึ้นเพื่อ support containers ที่มี non-random-access iterators และดังนั้นใช้ first element และขนาดของ search interval แทนที่จะ two ของ ends ของมัน เพื่อจุดประสงค์นี้ implementations จากทั้ง [Clang](https://github.com/llvm-mirror/libcxx/blob/78d6a7767ed57b50122a161b91f59f19c9bd0d19/include/algorithm#L4169) และ [GCC](https://github.com/gcc-mirror/gcc/blob/d9375e490072d1aae73a93949aa158fcd2a27018/libstdc%2B%2B-v3/include/bits/stl_algobase.h#L1023) ใช้ metaprogramming monstrosity นี้:

```c++
template <class _Compare, class _ForwardIterator, class _Tp>
_LIBCPP_CONSTEXPR_AFTER_CXX17 _ForwardIterator
__lower_bound(_ForwardIterator __first, _ForwardIterator __last, const _Tp& __value_, _Compare __comp)
{
    typedef typename iterator_traits<_ForwardIterator>::difference_type difference_type;
    difference_type __len = _VSTD::distance(__first, __last);
    while (__len != 0)
    {
        difference_type __l2 = _VSTD::__half_positive(__len);
        _ForwardIterator __m = __first;
        _VSTD::advance(__m, __l2);
        if (__comp(*__m, __value_))
        {
            __first = ++__m;
            __len -= __l2 + 1;
        }
        else
            __len = __l2;
    }
    return __first;
}
```

Before jumping to the optimized implementations, let's briefly discuss why binary search is slow in the first place.

If you run `std::lower_bound` with [perf](/hpc/profiling/events), you'll see that it spends most of its time on a [conditional jump](/hpc/architecture/loops) instruction:

```nasm
       │35:   mov    %rax,%rdx
  0.52 │      sar    %rdx
  0.33 │      lea    (%rsi,%rdx,4),%rcx
  4.30 │      cmp    (%rcx),%edi
 65.39 │    ↓ jle    b0
  0.07 │      sub    %rdx,%rax
  9.32 │      lea    0x4(%rcx),%rsi
  0.06 │      dec    %rax
  1.37 │      test   %rax,%rax
  1.11 │    ↑ jg     35
```

This [pipeline stall](/hpc/) stops the search from progressing, and it is mainly caused by two [factors](/hpc/pipelining/hazards):

- We suffer a *control hazard* because we have a [branch](/hpc/pipelining/branching) that is impossible to predict (queries and keys are drawn independently at random), and the processor has to halt for 10-15 cycles to flush the pipeline and fill it back on each branch mispredict.
- We suffer a *data hazard* because we have to wait for the preceding comparison to complete, which in turn waits for one of its operands to be fetched from the memory — and it [may take](/hpc/cpu-cache/latency) anywhere between 0 and 300 cycles, depending on how it is located.

Now, let's try to get rid of these obstacles one by one.

## Removing Branches

We can replace branching with [predication](/hpc/pipelining/branchless). To make the task easier, we can adopt the STL approach and rewrite the loop using the first element and the size of the search interval (instead of its first and last element):

```c++
int lower_bound(int x) {
    int *base = t, len = n;
    while (len > 1) {
        int half = len / 2;
        if (base[half - 1] < x) {
            base += half;
            len = len - half;
        } else {
            len = half;
        }
    }
    return *base;
}
```

Note that, on each iteration, `len` is essentially just halved and then either floored or ceiled, depending on how the comparison went. This conditional update seems unnecessary; to avoid it, we can simply say that it's always ceiled:

```c++
int lower_bound(int x) {
    int *base = t, len = n;
    while (len > 1) {
        int half = len / 2;
        if (base[half - 1] < x)
            base += half;
        len -= half; // = ceil(len / 2)
    }
    return *base;
}
```

This way, we only need to update the first element of the search interval with a [conditional move](/hpc/pipelining/branchless/) and halve its size on each iteration:

```c++
int lower_bound(int x) {
    int *base = t, len = n;
    while (len > 1) {
        int half = len / 2;
        base += (base[half - 1] < x) * half; // will be replaced with a "cmov"
        len -= half;
    }
    return *base;
}
```

```c++
int lower_bound(int x) {
    int *base = t, len = n;
    while (len > 1) {
        int half = len / 2;
        if (base[half - 1] < x) {
            base += half;
            len = len - half;
        } else {
            len = half;
        }
    }
    return *base;
}
```

```c++
int lower_bound(int x) {
    int *base = t, len = n;
    while (len > 1) {
        int half = len / 2;
        if (base[half - 1] < x)
            base += half;
        len -= half; // = ceil(len / 2)
    }
    return *base;
}
```

<!-- pre-compute base pointer for next iteration? -->

สังเกตว่า loop นี้ไม่ always equivalent ให้ standard binary search เนื่องจากมัน always rounds *up* ขนาดของ search interval มัน accesses slightly different elements และอาจ pกว่าที่ต้องการ นอกจาก simplifying computations บนแต่ละ iteration มันยังทำให้จำนวน iterations constant หาก array size คงที่ removing branch mispredictions ทั้งหมด

As typical สำหรับ predication trick นี้ very fragile ไป compiler optimizations — Depending บน compiler และ how function ถูก invoked มันอาจ still leave branch หรือ generate suboptimal code มัน works ดีบน Clang 10 yielding 2.5odo: update numbers -->

one interesting detail คือ มัน performs แย่กว่าบน large arrays มัน seems weird: total delay ถูก dominated โดย RAM latency และเนื่องจากมัน does roughly same memory accesses เป็น standard binary search มันควร roughly same หรือแม้ slightly ดีกว่า

real question ที่คุณต้องถามไม่ใช่ทำไม branchless implementation แย่กว่า แต่ทำไม branchy version ดีกวave branching CPU สามารถ [speculate](/hpc/pipelining/branching/) บนหนึ่งของ branches และ start fetching หรือ left หรืd elements ด้วยกัน ตัวอย่างเช่น เร likely store element $\lfloor n/2 \rfloor$ ซึ่งเร request แรกสิ่งบนแต่ละ query ใน same cache line กับ $\lfloor n/2 \rfloor + 1$ ซึ่งเร almost never request

<!--  (sometimes literally never — if it is the first element in a search range of three, and it is indeed the lower bound, we just compare against the middle and deduce it has to be the first element without ever even fetching it) — this is not true -->

นี่คือ heatmap ที่ visualizing expected frequency ของ comparisons สำหรับ 31-element array:

น lists คน direct ancestors ใน fixed sequence ของ ascent แรก คนเอง list เป็นหมายเลข 1 และจากนั้น recursively สำหรับแต่ละคน numbered $k$ father ของพวกเข list เป็น $2k$ และ mother เป็น $(2k+1)$

นี่คือ example สำหรับ [Paul I](https://en.wikipedia.org/wiki/Paul_I_of_Russia) great-grandson ของ [Peter the Great](https://en.wikipedia.org/wiki/Peter_the_Great):

1. Paul I
4. Charles Frederick (Peter's father, Paul's paternal grandfather)
5. Anna Petrovna (Peter's mother, Paul's paternal grandmother)
6. Christian August (Catherine's father, Paul's maternal grandfather)
7. Johanna Elisabeth (Catherine's mother, Paul's maternal grandmother)

Apart จาก being compact มันมี nice properties บางอย่าง เช่น ว่า all even-numbered persons เป็น male และ all odd-numbered (possibly ยกเว้น 1) เป็น female นอกจากนี้ยังสามารถ find number ของ particular ancestor เพียง knowing genders ของ descendants ของพวกเข ตัวอย่างเช่น Peter the Great's bloodline เป็น Paul I → Peter III → Anna Petrovna → Peter the Great ดังนั้น number ของเขาควร $((1 \times 2) \times 2 + 1) \times 2 = 10$

**In computer science** enumeration นี้ widely used สำหรับ implicit (pointer-free) implementations ของ heaps, segment trees และ other binary tree structures — ที่แทนที่จะ names มัน stores underlying array items

นี่คือ how layout นี้ looks เมื่อ applied กับ binary search:

คุณสามารถ immediately see ว่าสิ่ง temporal locality ของมันดีกว่าl) เนื่องจาก elements ที่ closer ไป root ยิ่ง closer ไป beginning ของ array และดังนั้น more likely fetched จาก cache

อีกวิธีที่จะดูมันคือ เร write ทุก even-indexed element ไป end ของ ne-indexed element ของ remaining ones ทันทีก่อนพวกมัน แลป็นแรก element 

### Construction

เพื่อ construct Eytzinger array เรสามารถทำสิ่งนี้ even-odd [filtering](/hpc/simd/shuffling/#permutations-and-lookup-tables) $O(\log n)$ ครั้ง — และบางทีนี้อาจ fastest approach — แต่เพื่อ brevity เรจะแทนที่จะ build มันโดย traversing original search tree:

```c++
int a[n], t[n + 1]; // the original sorted array and the eytzinger array we build
//              ^ we need one element more because of one-based indexing

void eytzinger(int k = 1) {
    static int i = 0; // <- careful running it on multiple arrays
    if (k <= n) {
        eytzinger(2 * k);
        t[k] = a[i++];
        eytzinger(2 * k + 1);
    }
}
```

function นี้ takes current node number `k` recursively writes ออก elements ทั้งหมดไป left ของ middle ของ search interval writes out current element ที่เรจะ compare ด้วย และจากนั้น recursively writes out elements ทั้งหมดไป right มัน seems บิต compว่ามัน works คุณแค่ต้องการ three observations:

- มัน writes chínhข `n` elements เนื่องจากเรา enter body ของ `if` สำหรับแต่ละ `k` จาก `1` ไป `n` เพียงครั้งเดียว
- มัน writes out sequential elements จาก original array เนื่องจากมัน increments `i` pointer ทุกครั้ง
- เมื่อเรา write element ที่ node `k` เรจะ already writes elements ทั้งหมดไป left ของมัน (ช่อง `i` ต่อเนื่อง)

despite being recursive มัน actually ค่อนข้าง ential และ memory writes เป็นเพียงใน $O(\log n)$ different memory blocks ในแต่ละขณะ Maintaining permutation เป็น ทั้ง logically และ computationally harder เพื่อ maintain: adding element ไป sorted array เพียงต้อง shifting suffix ของ elements ของมันหนึ่งตำแหน่งไปทางขวา ในขณะที่ Eytzinger array practically ต้อง rebuild จาก scratch

สังเกตว่า traversal นี้และ resulting permutation ไม่ chínhข equivalence ให้ "tree" ของ vanilla binary search: ตัวอย่างเช่น left child subtree อาจ larger กว่า right child subtree — up to twice as largeงจาก both approaches ผลลัพธ์เป็น same $\lceil \log_2 n \rceil$ tree depth

นอกจากนี้ยังสังเกตว่า Eytzinger array เป็น one-indexed — สิ่งนี้จะ important สำหรับ performance ในภายหลัง คุณสามารถ put ใน zeroth element ค่า ที่คุณต้องการ return ในกรณีที่ lower bound ไม่ exists (similar กับ `a.end()` สำหรับ `std::lower_bound`)

### Search Implementation

ตอนนี้เรสามารถ descend array นี้โดย only indices: เรแค่ start กับ $k=1$ และ execute $k := 2k$ หากเรต้องไป left และ $k := 2k + 1$ หากเรต้องไป right เรไม่ even ต้อง store และ recalculate search boundaries อีกต่อไป ความ simplicity นี้ยัง lets เรหลีกเลี่ยง branching:

```c++
int k = 1;
while (k <= n)
    k = 2 * k + (t[k] < x);
```

only problem arises เมื่อเร need restore index ของ resulting element เนื่องจาก `k` ไม่ directly point ไปมัน พิจารณา example นี้ (its corresponding tree listed ข้างบน):

<!--
    array:  0 1 2 3 4 5 6 7 8 9                           
1st range:  -------------------  k := 1                    
2nd range:  -------------        k := 2*k     = 2   (6 ≥ 3)
3rd range:  -------              k := 2*k     = 4   (3 ≥ 3)
4th range:      ---              k := 2*k + 1 = 9   (1 < 3)
5th range:        -              k := 2*k + 1 = 19  (2 < 3)
-->

<pre class='center-pre'>
    array:  0 1 2 3 4 5 6 7 8 9                            
eytzinger:  <u>6</u> <u>3</u> 7 <u>1</u> 5 8 9 0 <u>2</u> 4                            
1st range:  ------------?------  k := 2*k     = 2   (6 ≥ 3)
2nd range:  ------?------        k := 2*k     = 4   (3 ≥ 3)
3rd range:  --?----              k := 2*k + 1 = 9   (1 < 3)
4th range:      ?--              k := 2*k + 1 = 19  (2 < 3)
5th range:        !                                        
</pre>

<!-- do we need the last comparison? -->

ที่นี่เร query array ของ $[0, …, 9]$ สำหรับ lower bound ของ $x=3$ เร compare มันกับ $6$, $3$, $1$ และ $2$ go left-left-right-right และ end up กับ $k = 19$ ซึ่งแม้แต่ไม่ valid array index

trick คือ notice ว่า เว้นแต่ answer เป็น last element ของ array เร compare `x` กับมันที่ some point และหลังจาก we've learned ว่ามันไม่ น้อยกว่า `x` เร go left เพียงครั้งเดียว และจากนั้น keep go (เนื่องจากเรจะ only be comparing `x` กับ lesser elements) ดังนั้นเพื่อ restore answer เรแค่ต้อง "cancel" some number ของ right turns และอีกหนึ่ง

นี้สามารถ done ใน elegant way โดย observing ว่า right turns ถูก recorded ใน binary representation ของ `k` เป็น 1-bits และดังนั้นเรแค่ต้อง find จำนวนของ trailing 1s ใน binary representation และ right-shift `k` โดย chínhข จำนวนบิตนั้น บวกหนึ่ง เพื่อทำสิ่งนี้เรสามารถ invert number (`~k`) และ call "find first set" instruction:

```c++
int lower_bound(int x) {
    int k = 1;
    while (k <= n)
        k = 2 * k + (t[k] < x);
    k >>= __builtin_ffs(~k);
    return t[k];
}
```

เร run มัน และ… well มัน doesn't look *that* ดี:

latency บน smaller arrays บน par กับ branchless binary search impleming เนื่องจากมันแค่สอง lines of code — แต่ starts taking off มาก sooner เหตุผลคือ Eytzinger binary search ไม่ได้รับประโยชน์ของ spatial locality: last 3-4 elements ที่เรา compare กับ ไม่ใน same cache line อีกต่อไป และเรต้อง fetch พวกมันแยกกัน

if you think เกี่ยวกับมันลึกคุณอาจ object ว่า improved temporal locality ควร compensate สำหรับสิ่งนั้น ก่อน เรใช้เพียงประมาณ $\frac{1}{16}$-th ของ cache line เพื่อเก็บหนึ่ง hot element และตอนนี้เราใช้ทั้งหมดของมัน ดังนั้น effective cache size มากขึ้นโดย factor ของ 16 ซึ่ง lets เร cover $\log_2 16 = 4$ more first requests

แต่ถ้าคุณคิดเกี่ยวกับมันมากขึ้น คุณเข้าใจว่าสิ่งนี้ไม่ enough compensation. Caching ของ other 15 elements ไม่ comrdware prefetcher สามารถ fetch neighboring cache lines ของ requests ของเรา หากสิ่งนี้เป็นหนึ่งของ last requests ของเรา rest ของสิ่งที่เรจะ reading จะ probably cached elements ดังนั้น actually last 6-7 accesses likely cached ไม่ 3-4

มัน seems เร did overall stupid thing switching ไป layout นี้ แต่มีวิธีที่จะ make มัน worthwhile

### Prefetching

เพื่อ hide memory latency เรสามารถใช้ software prefetching คล้ายกับ howissue สอง separate prefetch instructions สำหรับ left และ right child nodes เรสามารถ notice ว่าพวกมันเป็น neighbors ใน Eytzinger array: หนึ่งมี index $2 k$ และอีก $(2k + 1)$ ดังนั้น they likely ใน same cache line และเรสามารถใช้เพียงหนึ่ง instruction

 observation นี้ extends ไป grand-children ของ node `k` — พวกมันยังเก็บ sequentially: 

```
2 * 2 * k           = 4 * k
2 * 2 * k + 1       = 4 * k + 1
2 * (2 * k + 1)     = 4 * k + 2
2 * (2 * k + 1) + 1 = 4 * k + 3
```

<!--
\begin{aligned}
   2 \cdot 2 \cdot k       &= 4 \cdot k
\\ 2 \cdot 2 \cdot k + 1   &= 4 \cdot k + 1
\\ 2 \cdot (2 \cdot k) + 1 &= 4 \cdot k + 2
\\ 2 \cdot (2 \cdot k + 1) + 1 &= 4 \cdot k + 3
\end{aligned}
-->

Their cache line can also be fetched with one instruction. Interesting… อะไรถ้าเร continue สิ่งนี้ และแทนที่จะ fetching direct children เร fetch ahead เป็นจำนวน descendants ที่เรสามารถ cramp เข้า one cache line? นี่จะเป็น $\frac{64}{4} = 16$ elements ของเรา great-great-grandchildren ที่มี indices จาก $16k$ ไป $(16k + 15)$

ตอนนี้ หากเร prefetch เพียงหนึ่งใน 16 elements เหล่านั้น เรprobably เพียงได้ some แต่ไม่ all ของพวกมัน เนื่องจากพวกมันอาจ cross cache line boundary เรสามารถ prefetch แรก *and* last element แต่เพื่อ get away กับเพียงหนึ่ง memory request เรต้อง notice ว่า index ของแรก element $16k$ เป็นหารด้วย $16$ ลงตัว ดังนั้น memory address ของมันจะเป็น base address ของ array บวก something ที่หารด้วย $16 \cdot 4 = 64$ ลงตัว ซึ่งเป็น cache line size. หาก array จะ begin บน cache line แล้ว elements เหล่านี้ $16$ great-great-grandchildren จะ guaranteed อยู่บน single cache line ซึ่งเป็น just สิ่งที่เรต้องการ

ดังนั้นเรต้องการเพียง [align](/hpc/cpu-cache/alignment) array:

```c++
t = (int*) std::aligned_alloc(64, 4 * (n + 1));
```

And then prefetch the element indexed $16 k$ on each iteration:

```c++
int lower_bound(int x) {
    int k = 1;
    while (k <= n) {
        __builtin_prefetch(t + k * 16);
        k = 2 * k + (t[k] < x);
    }
    k >>= __builtin_ffs(~k);
    return t[k];
}
```

We can also try to prefetch further than that four steps ahead, and we don't even have to use more than one prefetch instruction for that: we can try to request only the first cache line and rely on the hardware to prefetch its neighbors. This trick may or may not improve actual performance — depends on the hardware:

```c++
__builtin_prefetch(t + k * 32);
```

Also, note that the last few prefetch requests are actually not needed, and in fact, they may even be outside the memory region allocated for the program. On most modern CPUs, invalid prefetch instructions get converted into no-ops, so it isn't a problem, but on some platforms, this may cause a slowdown, so it may make sense, for example, to split off the last ~4 iterations from the loop to try to remove them.

This prefetching technique allows us to read up to four elements ahead, but it doesn't really come for free — we are effectively trading off excess memory [bandwidth](/hpc/cpu-cache/bandwidth) for reduced [latency](/hpc/cpu-cache/latency). If you run more than one instance at a time on separate hardware threads or just any other memory-intensive computation in the background, it will significantly [affect](/hpc/cpu-cache/sharing) the benchmark performance.

But we can do better. Instead of fetching four cache lines at a time, we could fetch four times *fewer* cache lines. And in the [next section](../s-tree), we will explore the approach.

### Removing the Last Branch

Just one finishing touch: did you notice the bumpiness of the Eytzinger search? This isn't random noise — let's zoom in:

The latency is ~10ns higher for the array sizes in the form of $1.5 \\cdot 2^k$. These are mispredicted branches from the loop itself — the last branch, to be exact. When the array size is far from a power of two, it is hard to predict whether the loop will make $\\lfloor \\log_2 n \\rfloor$ or $\\lfloor \\log_2 n \\rfloor + 1$ iterations, so we have a 50% chance to suffer exactly one branch mispredict.

One way to address it is to pad the array with infinities to the closest power of two, but this wastes memory. Instead, we get rid of that last branch by always executing a constant minimum number of iterations and then using predication to optionally make the last comparison against some dummy element — that is guaranteed to be less than $x$ so that its comparison will be canceled:

```c++
__builtin_prefetch(t + k * 32);
```

```c++
t[0] = -1; // an element that is less than x
iters = std::__lg(n + 1);

int lower_bound(int x) {
    int k = 1;

    for (int i = 0; i < iters; i++)
        k = 2 * k + (t[k] < x);

    int *loc = (k <= n ? t + k : t);
    k = 2 * k + (*loc < x);

    k >>= __builtin_ffs(~k);

    return t[k];
}
```

## ที่มาและใบอนุญาต
แปลจากบทความภาษาอังกฤษ “Binary Search” โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้สัญญาอนุญาต CC BY-NC 4.0 — ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/data-structures/binary-search.md

## ภาพประกอบต้นฉบับ

![](../img/search-std.svg)

![](../img/search-branchless.svg)

![](../img/search-branchless-prefetch.svg)

![](../img/binary-search.png)

![](../img/search-random.svg)

![](../img/binary-heat.png)

![](../img/eytzinger.png)

![](../img/eytzinger-search.png)

![](../img/eytzinger-heat.png)

![](../img/search-eytzinger.svg)

![](../img/search-eytzinger-prefetch.svg)

![](../img/search-eytzinger-small.svg)

![](../img/search-eytzinger-branchless.svg)
