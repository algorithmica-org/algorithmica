---
title: Benchmarking
weight: 6
---

แนวปฏิบัติด้านวิศวกรรมซอฟต์แวร์ที่ดีส่วนใหญ่จัดการกับปัญหาการทำให้ *development cycles* เร็วขึ้น: คุณต้องการคอมไพล์ซอฟต์แวร์เร็วขึ้น (build systems), จับบักเร็วที่สุด (static analysis, continuous integration), ปล่อยเวอร์ชันใหม่ทันทีที่พร้อม (continuous deployment) และตอบรับคำติชมจากผู้ใช้โดยไม่ล่าช้า (agile development)

Performance engineering ก็ไม่ต่างกัน หากทำอย่างถูกต้องควร resemble cycle:

1. รันโปรแกรมและเก็บ metric
2. หาว่าคอขวดอยู่ที่ใด
3. กำจัดคอขวดแล้วกลับไปข้อ 1

ในส่วนนี้เราจะกล่าวถึง benchmarking และเทคนิคเชิงปฏิบัติที่ทำให้ cycle นี้สั้นลงและช่วยให้คุณวนซ้ำได้เร็วขึ้น คำแนะนำส่วนใหญ่มาจากการทำหนังสือเล่มนี้ ดังนั้นคุณจึงพบตัวอย่างจริงของโครงสร้างที่อธิบายไว้ใน [code repository](https://github.com/sslotin/ahm-code)

### Benchmarking Inside C++

มีหลายแนวทางในการเขียน benchmarking code วิธีที่นิยมที่สุดคือรวม implementations หลายเวอร์ชันของภาษาเดียวกันที่ต้องการเปรียบเทียบไว้ในไฟล์เดียว เรียกแยกจากฟังก์ชัน `main` แล้วคำนวณ metric ทั้งหมดในซอร์สไฟล์เดียวกัน

ข้อเสียของวิธีนี้คือต้องเขียน boilerplate code มากและทำซ้ำสำหรับแต่ละ implementation แต่สามารถบรรเทาบางส่วนด้วย metaprogramming ตัวอย่างเช่นเมื่อ benchmark หลาย [gcd](/hpc/algorithms/gcd) implementations คุณสามารถลด benchmarking code ได้มากด้วย higher-order function:

```c++
const int N = 1e6, T = 1e9 / N;
int a[N], b[N];

void timeit(int (*f)(int, int)) {
    clock_t start = clock();

    int checksum = 0;

    for (int t = 0; t < T; t++)
        for (int i = 0; i < n; i++)
            checksum ^= f(a[i], b[i]);
    
    float seconds = float(clock() - start) / CLOCKS_PER_SEC;

    printf("checksum: %d\n", checksum);
    printf("%.2f ns per call\n", 1e9 * seconds / N / T);
}

int main() {
    for (int i = 0; i < N; i++)
        a[i] = rand(), b[i] = rand();
    
    timeit(std::gcd);
    timeit(my_gcd);
    timeit(my_another_gcd);
    // ...

    return 0;
}
```

วิธีนี้มี overhead ต่ำมาก ช่วยให้รันการทดลองได้มากและ [ได้ผลลัพธ์ที่แม่นยำกว่า](../noise) คุณยังต้องทำ actions ซ้ำ ๆ แต่ระบบส่วนใหญ่สามารถอัตโนมัติด้วยเฟรมเวิร์ก โดย [Google benchmark library](https://github.com/google/benchmark) เป็นตัวเลือกที่นิยมสำหรับ C++ บางภาษายังมีเครื่องมือ benchmark ในตัว เช่น [Python's timeit function](https://docs.python.org/3/library/timeit.html) และ [Julia's @benchmark macro](https://github.com/JuliaCI/BenchmarkTools.jl)

แม้ C และ C++ จะมีประสิทธิภาพด้าน execution speed แต่ไม่ใช่ภาษาที่ *productive* ที่สุด โดยเฉพาะเมื่อทำ analytics เมื่ออัลกอริทึมของคุณขึ้นกับ parameters เช่น input size และต้องเก็บมากกว่าหนึ่ง data point จากแต่ละ implementation คุณจริง ๆ ต้องการรวม benchmarking code กับสภาพแวดล้อมภายนอก แล้ววิเคราะห์ผลลัพธ์ด้วยเครื่องมืออื่น

### Splitting Up Implementations

วิธีหนึ่งในการเพิ่ม modularity และ reusability คือแยก testing และ analytics code ออกจาก actual implementation ของอัลกอริทึม และทำให้เวอร์ชันต่าง ๆ อยู่ในไฟล์แยกกันแต่มี interface เดียวกัน

ใน C/C++ คุณทำได้โดยสร้าง header file เดียว (เช่น `gcd.hh`) ที่มี function interface และ benchmarking code ทั้งหมดอยู่ใน `main`:

```c++
int gcd(int a, int b); // to be implemented

// for data structures, you also need to create a setup function
// (unless the same preprocessing step for all versions would suffice)

int main() {
    const int N = 1e6, T = 1e9 / N;
    int a[N], b[N];
    // careful: local arrays are allocated on the stack and may cause stack overflow
    // for large arrays, allocate with "new" or create a global array

    for (int i = 0; i < N; i++)
        a[i] = rand(), b[i] = rand();

    int checksum = 0;

    clock_t start = clock();

    for (int t = 0; t < T; t++)
        for (int i = 0; i < n; i++)
            checksum += gcd(a[i], b[i]);
    
    float seconds = float(clock() - start) / CLOCKS_PER_SEC;

    printf("%d\n", checksum);
    printf("%.2f ns per call\n", 1e9 * seconds / N / T);
    
    return 0;
}
```

จากนั้นคุณสร้าง implementation files หลายไฟล์สำหรับแต่ละเวอร์ชันของอัลกอริทึม (เช่น `v1.cc`, `v2.cc` หรือชื่อที่มีความหมายหากใช้ได้) ซึ่งทั้งหมด include header ไฟล์เดียว:

```c++
#include "gcd.hh"

int gcd(int a, int b) {
    if (b == 0)
        return a;
    else
        return gcd(b, a % b);
}
```

วัตถุประสงค์ทั้งหมดของการทำเช่นนี้คือให้คุณ benchmark เวอร์ชันเฉพาะของอัลกอริทึมจาก command line โดยไม่ต้องแตะซอร์สไฟล์ คุณอาจต้องการ expose parameters ของมันด้วย เช่น parse จาก command line arguments:

```c++
int main(int argc, char* argv[]) {
    int N = (argc > 1 ? atoi(argv[1]) : 1e6);
    const int T = 1e9 / N;

    // ...
}
```

อีกวิธีคือใช้ C-style global defines แล้วส่งค่าพร้อม flag `-D N=...` ขณะคอมไพล์:

```c++
#ifndef N
#define N 1000000
#endif

const int T = 1e9 / N;
```

วิธีนี้ช่วยให้ใช้ compile-time constants ซึ่งอาจมีประโยชน์ต่อประสิทธิภาพของบางอัลกอริทึม แต่ต้อง rebuild โปรแกรมทุกครั้งที่ต้องการเปลี่ยน parameter ซึ่งเพิ่มเวลาที่ต้องใช้เก็บ metric ข้ามช่วงค่าของ parameter อย่างมาก

### Makefiles

การแยกซอร์สไฟล์ช่วยให้คอมไพล์เร็วขึ้นด้วย caching build system เช่น [Make](https://en.wikipedia.org/wiki/Make_(software))

ฉันมักนำเวอร์ชันของ Makefile นี้ไปใช้ในโปรเจกต์ต่าง ๆ:

```c++
compile = g++ -std=c++17 -O3 -march=native -Wall

%: %.cc gcd.hh
	$(compile) $< -o $@ 

%.s: %.cc gcd.hh
	$(compile) -S -fverbose-asm $< -o $@

%.run: %
	@./$<

.PHONY: %.run
```

ตอนนี้คุณคอมไพล์ `example.cc` ด้วย `make example` และรันอัตโนมัติด้วย `make example.run` ได้ คุณยังเพิ่มสคริปต์คำนวณสถิติใน Makefile หรือรวมกับ `perf stat` เพื่อทำ profiling ให้อัตโนมัติได้

### Jupyter Notebooks

เพื่อเร่ง high-level analytics คุณสร้าง Jupyter notebook ที่เก็บ scripts และ plots ทั้งหมดได้ สะดวกที่จะเพิ่ม wrapper สำหรับ benchmark implementation ซึ่งส่งคืน scalar result:

```python
def bench(source, n=2**20):
    !make -s {source}
    if _exit_code != 0:
        raise Exception("Compilation failed")
    res = !./{source} {n} {q}
    duration = float(res[0].split()[0])
    return duration
```

จากนั้นคุณใช้เพื่อเขียน analytics code ที่สะอาด:

```python
ns = list(int(1.17**k) for k in range(30, 60))
baseline = [bench('std_lower_bound', n=n) for n in ns]
results = [bench('my_binary_search', n=n) for n in ns]

# plotting relative speedup for different array sizes
import matplotlib.pyplot as plt

plt.plot(ns, [x / y for x, y in zip(baseline, results)])
plt.show()
```

เมื่อโฟลว์นี้ถูกตั้งค่าแล้ว คุณจะวนซ้ำได้เร็วขึ้นและโฟกัสที่การปรับแต่งอัลกอริทึมเอง

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Benchmarking](https://en.algorithmica.org/hpc/profiling/benchmarking) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/profiling/benchmarking.md
