---
title: External Sorting
weight: 4
published: true
---

ตอนนี้ ลองออกแบบ algorithms ที่ useful จริง ๆ สำหรับใหม่ [external memory model](../external-memory/model) เป้าหมายในส่วนนี้คือค่อย ๆ สร้าง things ที่ซับซ้อนขึ้น และในที่สุดไปถึง *external sorting* และ interesting applications ของมัน

อัลกอริทึมจะ based บน standard merge sorting algorithm ดังนั้นเราต้อง derive main primitive ของมันก่อน

### Merge

**ปัญหา.** ให้สอง sorted arrays $a$ และ $b$ ที่มี lengths $N$ และ $M$ produce single sorted array $c$ ที่มี length $N + M$ บรรจุ elements ทั้งหมดของพวกมัน

standard two-pointer technique สำหรับ merging sorted arrays ดูเหมือนนี้:

```cpp
void merge(int *a, int *b, int *c, int n, int m) {
    int i = 0, j = 0;
    for (int k = 0; k < n + m; k++) {
        if (i < n && (j == m || a[i] < b[j]))
            c[k] = a[i++];
        else
            c[k] = b[j++];
    }
}
```

ใน terms ของ memory operations เราแค่ linearly read elements ทั้งหมดของ $a$ และ $b$ และ linearly write elements ทั้งหมดของ $c$ เนื่องจาก reads และ writes เหล่านี้สามารถ buffered มันทำงานใน $SCAN(N+M)$ I/O operations

จนถึงตอนนี้ examples ง่าย ๆ และ analysis ของพวกมันไม่แตกต่างจาก RAM model มากนัก ยกเว้นที่เราหาร final answer ด้วย block size $B$ แต่ที่นี่มีกรณีที่ไม่เป็นเช่นนั้น

**$k$-way merging.** พิจารณาการปรับอัลกอริทึมนี้ที่เราต้อง merge ไม่ใช่เพียงสอง arrays แต่ $k$ arrays ที่มี total size $N$ — โดย likewise looking ที่ $k$ values เลือก minimum ระหว่างพวกมัน write มันลงใน $c$ และ increment หนึ่งใน iterators

ใน standard RAM model asymptotic complexity จะคูณด้วย $k$ เนื่องจากเราต้อง perform $O(k)$ comparisons เพื่อ fill แต่ละ next element แต่ใน external memory model เนื่องจากทุกอย่างที่เราทำใน-memory ไม่ cost เราความ asymptotic complexity ของมันจะไม่เปลี่ยน ตราบใดที่เราสามารถ fit $(k+1)$ full blocks ใน memory นั่นคือ หาก $k = O(\frac{M}{B})$

จำ [สมมติฐาน $M \gg B$](../external-memory/model) เมื่อเรา introduce computational model? หากเรามี $M \geq B^{1+ε}$ สำหรับ $\epsilon > 0$ เราสามารถ fit any sub-polynomial number ของ blocks ใน memory แน่นอนรวม $O(\frac{M}{B})$ ด้วย เงื่อนไขนี้เรียกว่า *tall cache assumption* และมัก required ใน many other external memory algorithms

### Merge Sorting

“normal” complexity ของ standard mergesort algorithm เป็น $O(N \log_2 N)$: ในแต่ละของ $O(\log_2 N)$ “layers” ของมัน algorithms ต้องผ่าน elements ทั้งหมด $N$ และ merge them ใน linear time

ใน external memory model เมื่อเร read block ที่มี size $M$ เราสามารถ sort elements ของมัน “for free” เนื่องจากพวกมัน already ใน memory ด้วยวิธีนี้เราสามารถ split arrays เป็น $O(\frac{N}{M})$ blocks ของ consecutive elements และ sort พวกมันแยกกันเป็น base step และ-only แล้ว merge them

สิ่งนี้ effectively หมายความว่า ใน terms ของ I/O operations สำหรับ $O(\log M)$ layers แรกของ mergesort เป็น free และมีเพียง $O(\log_2 \frac{N}{M})$ non-zero-cost layers แต่ละ mergeable ใน $O(\frac{N}{B})$ IOPS รวม นำ total I/O complexity เป็น

$$
O\left(\frac{N}{B} \log_2 \frac{N}{M}\right)
$$

นี่ค่อนข้าง fast หากเรามี 1GB ของ memory และ 10GB ของ data สิ่งนี้ essentially หมายความว่าเราต้อง effort มากขึ้นเล็กน้อยกว่า 3 เท่าแค่ reading data เพื่อ sort มัน Interestingly enough เราสามารถทำได้ดีกว่า

### $k$-way Mergesort

ครึ่งหน้า previous เราได้เรียนรู้ว่าใน external memory model เราสามารถ merge $k$ arrays ได้ง่ายเหมือนสอง arrays — แลกกับ reading them แล้วทำไมไม่ apply ข้อเท็จจริงนี้ที่นี่?

Let's sort แต่ละ block ที่มี size $M$ in-memory เหมือนที่เราทำก่อน แต่ระหว่างแต่ละ merge stage เราจะ split sorted blocks ไม่ใช่แค่ pairs เพื่อ merge แต่ take as many blocks ที่เราสามารถ fit ใน memory ของเราใน $k$-way merge ด้วยวิธีนี้ height ของ merge tree จะ greatly reduced ขณะที่แต่ละ layer ยังคง done ใน $O(\frac{N}{B})$ IOPS

เราสามารถรวมอาร์เรย์ที่เรียงลำดับแล้วได้กี่อาร์เรย์พร้อมกัน? chínhข $k = \frac{M}{B}$ เนื่องจากเราต้องการหน่วยความจำสำหรับหนึ่งบล็อกสำหรับแต่ละอาร์เรย์ เนื่องจากจำนวนเลเยอร์ทั้งหมดจะลดลงเป็น $\log_{\frac{M}{B}} \frac{N}{M}$ ความซับซ้อนรวมจะลดลงเป็น

$$
SORT(N) \stackrel{\text{def}}{=} O\left(\frac{N}{B} \log_{\frac{M}{B}} \frac{N}{M} \right)
$$

สังเกตว่าใน example ของเราเรามี 10GB ของ data 1GB ของ memory และ block size ประมาณ 1MB สำหรับ HDD สิ่งนี้ทำให้ $\frac{M}{B} = 1000$ และ $\frac{N}{M} = 10$ และดังนั้น logarithm น้อยกว่า one (นั่นคือ $\log_{1000} 10 = \frac{1}{3}$) ของ course เราไม่สามารถ sort array เร็วกว่า reading มัน ดังนั้น analysis นี้ applies ต่อ cases ที่เรามี very large dataset small memory และ/หรือ large block sizes ซึ่ง rarely happens ใน real life วันนี้

### Practical Implementation

ภายใต้ more realistic constraints แทนที่จะใช้ $\log_{\frac{M}{B}} \frac{N}{M}$ layers เราสามารถใช้เพียงสอง: หนึ่งสำหรับ sorting data ใน blocks ของ $M$ elements และอีกหนึ่งสำหรับ merging ทั้งหมดพร้อมกัน ด้วยวิธีนี้ จาก I/O operations perspective เราแค่ loop รอบ dataset ของเราสองครั้ง และด้วย gigabyte of RAM และ block size 1MB วิธีนี้สามารถ sort arrays ถึง terabyte ใน size

นี่คือ how first phase ดูเหมือนใน C++. โปรแกรมนี้ opens multi-gigabyte binary file ที่มี unsorted integers reads มันใน blocks ของ 256MB sorts พวกมัน in-memory จากนั้นเขียนกลับใน files ชื่อ `part-000.bin`, `part-001.bin`, `part-002.bin` และอื่น ๆ:

```cpp
const int B = (1<<20) / 4; // 1 MB blocks of integers
const int M = (1<<28) / 4; // available memory

FILE *input = fopen("input.bin", "rb");
std::vector<FILE*> parts;

while (true) {
    static int part[M]; // better delete it right after
    int n = fread(part, 4, M, input);

    if (n == 0)
        break;
    
    // sort a block in-memory
    std::sort(part, part + n);
    
    char fpart[sizeof "part-999.bin"];
    sprintf(fpart, "part-%03d.bin", parts.size());

    printf("Writing %d elements into %s...\n", n, fpart);

    FILE *file = fopen(fpart, "wb");
    fwrite(part, 4, n, file);
    fclose(file);
    
    file = fopen(fpart, "rb");
    parts.push_back(file);
}

fclose(input);
```

สิ่งที่เหลือคือ merge พวกมันเข้าด้วยกัน Bandwidth ของ modern HDDs อาจ quite high และอาจมี lots of parts to merge ดังนั้น I/O efficiency ของ stage นี้ไม่ใช่ concern เพียงอย่างเดียวของเรา เรายังต้องการ faster way ที่จะ merge $k$ arrays กว่าการหา minima ด้วย $O(k)$ comparisons เราสามารถทำสิ่งนี้ใน $O(\log k)$ เวลา per element หาก maintain min-heap สำหรับ elements $k$ เหล่านั้น ใน manner เกือบ identical กับ heapsort

นี่คือ how implement มัน แรกเราจะต้อง heap (`priority_queue` ใน C++):

```c++
struct Pointer {
    int key, part; // the element itself and the number of its part

    bool operator<(const Pointer& other) const {
        return key > other.key; // std::priority_queue is a max-heap by default
    }
};

std::priority_queue<Pointer> q;
```

จากนั้นเราต้อง allocate และ fill buffers:

```c++
const int nparts = parts.size();

auto buffers = new int[nparts][B]; // buffers for each part
int *l = new int[nparts],          // # of already processed buffer elements
    *r = new int[nparts];          // buffer size (in case it isn't full)

// now we add fill the buffer for each part and add their elements to the heap
for (int part = 0; part < nparts; part++) {
    l[part] = 1; // if the element is in the heap, we also consider it "processed"
    r[part] = fread(buffers[part], 4, B, parts[part]);
    q.push({buffers[part][0], part});
}
```

ตอนนี้เราแค่ต้อง pop elements จาก heap ไป result file จนกว่า empty ระมัดระวัง writing และ reading elements ใน batches:

```cpp
FILE *output = fopen("output.bin", "w");

int outbuffer[B]; // the output buffer
int buffered = 0; // number of elements in it

while (!q.empty()) {
    auto [key, part] = q.top();
    q.pop();

    // write the minimum to the output buffer
    outbuffer[buffered++] = key;
    // check if it needs to be committed to the file
    if (buffered == B) {
        fwrite(outbuffer, 4, B, output);
        buffered = 0;
    }

    // fetch a new block of that part if needed
    if (l[part] == r[part]) {
        r[part] = fread(buffers[part], 4, B, parts[part]);
        l[part] = 0;
    }

    // read a new element from that part unless we've already processed all of it
    if (l[part] < r[part]) {
        q.push({buffers[part][l[part]], part});
        l[part]++;
    }
}

// write what's left of the output buffer
fwrite(outbuffer, 4, buffered, output);

//clean up
delete[] buffers;
for (FILE *file : parts)
    fclose(file);
fclose(output);
```

Implementation นี้ไม่ particularly effective หรือ safe-looking (well นี่ basically plain C) แต่เป็น good educational example ของ how จะ work กับ low-level memory APIs

### Joining

Sorting ส่วนใหญ่ไม่ used โดยตัวมันเอง แต่เป็น intermediate step สำหรับ operations อื่น ๆ หนึ่ง important real-world use case ของ external sorting คือ joining (เป็น “SQL join”) ใช้ใน databases และ other data processing applications

**ปัญหา.** ให้สอง lists ของ tuples $(x_i, a_{x_i})$ และ $(y_i, b_{y_i})$ output list $(k, a_{x_k}, b_{y_k})$ ซึ่ง $x_k = y_k$

optimal solution จะ sort สอง lists แล้วใช้ standard two-pointer technique เพื่อ merge พวกมัน I/O complexity ที่นี่จะเหมือน sorting และเพียง $O(\frac{N}{B})$ หาก arrays already sorted นี่คือเหตุผลที่ most data processing applications (databases, MapReduce systems) ชอบ keep tables ของพวกมันอย่างน้อย partially sorted

**Other approaches.** สังเกตว่า analysis นี้ applicable เฉพาะใน external memory setting — นั่นคือ หากคุณไม่มี memory ที่จะ read entire dataset ใน real world alternative methods อาจ faster

simplest ของพวกมันอาจ *hash join* ซึ่ง goes something like this:

```python
def join(a, b):
    d = dict(a)
    for x, y in b:
        if x in d:
            yield d[x]
```

ใน external memory การ joining สอง lists กับ hash table จะ unfeasible เพราะมัน involve doing $O(M)$ block reads แม้ว่าเพียงหนึ่ง element ถูกใช้ในแต่ละของพวกมัน

อีก method คือใช้ alternative sorting algorithms เช่น radix sort โดยเฉพาะ radix sort จะทำงานใน $O(\frac{N}{B} \cdot w)$ block reads หากมี enough memory เพื่อ maintain buffers สำหรับทุก possible keys และมัน could faster ในกรณีของ small keys และ large datasets

## ที่มาและใบอนุญาต
แปลจากบทความภาษาอังกฤษ “External Sorting” โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้สัญญาอนุญาต CC BY-NC 4.0 — ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/external-memory/sorting.md

## ภาพประกอบต้นฉบับ

![](../img/k-way.png)
