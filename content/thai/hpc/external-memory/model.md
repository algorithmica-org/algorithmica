---
title: External Memory Model
weight: 3
---

เพื่อ reason เกี่ยวกับ performance ของ memory-bound algorithms เราต้องพัฒนา cost model ที่ sensitive ต่อ expensive block I/O operations มากขึ้น แต่ไม่ rigorous จน useless

### Cache-Aware Model

ใน [standard RAM model](/hpc/complexity) เรา ignore ข้อเท็จจริงที่ว่า primitive operations ใช้เวลาไม่เท่ากันในการเสร็จสิ้น ที่สำคัญที่สุด มันไม่ differentiate ระหว่าง operations บน different types of memory เปรียบเทียบระหว่าง read จาก RAM ที่ใช้ ~50ns ใน real-time กับ read จาก HDD ที่ใช้ ~5ms หรือประมาณ $10^5$ เท่ามาก

คล้ายใน spirit ใน *external memory model* เราแค่ ignore ทุก operations ที่ไม่ใช่ I/O operations พูดเจาะจง เราพิจารณาหนึ่ง level ของ cache hierarchy และ assume เกี่ยวกับ hardware และ problem:

- ขนาดของ dataset เป็น $N$ และทั้งหมดเก็บใน *external* memory ซึ่งเราสามารถ read และ write ใน blocks ของ $B$ elements ใน unit time (reading whole block และเพียงหนึ่ง element ใช้เวลาเท่ากัน)
- เราสามารถเก็บ $M$ elements ใน *internal* memory หมายความว่าสามารถเก็บได้ถึง $\left \lfloor \frac{M}{B} \right \rfloor$ blocks
- เรา care เฉพาะ I/O operations: any computations ที่ทำระหว่าง reads และ writes เป็น free
- เรา additionally assume $N \gg M \gg B$

ใน model นี้เราวัด performance ของ algorithm ใน terms ของ high-level *I/O operations* หรือ *IOPS* — นั่นคือ.total number ของ blocks ที่ read หรือ write ไป external memory ระหว่าง execution

เราจะ focus ส่วนใหญ่กับกรณีที่ internal memory เป็น RAM และ external memory เป็น SSD หรือ HDD แม้ underlying analysis techniques ที่เราจะพัฒนา applicable กับทุก layer ใน cache hierarchy ภายใต้ settings เหล่านี้ reasonable block size $B$ ประมาณ 1MB internal memory size $M$ มัก few gigabytes และ $N$ up to few terabytes

### Array Scan

เป็น simple example เมื่อเราคำนวณ sum ของ array โดย iterating ผ่านมันทีละ element เรา implicitly load มันโดย chunks ของ $O(B)$ elements และใน terms ของ external memory model process chunks เหล่านี้ทีละตัว:

$$
\underbrace{a_1, a_2, a_3,} _ {B_1}
\underbrace{a_4, a_5, a_6,} _ {B_2}
\ldots
\underbrace{a_{n-3}, a_{n-2}, a_{n-1}} _ {B_{m-1}}
$$

ดังนั้น ใน external memory model complexity ของ summation และ other linear array scans คือ

$$
SCAN(N) \stackrel{\text{def}}{=} O\left(\left \lceil \frac{N}{B} \right \rceil \right) \; \text{IOPS}
$$

คุณสามารถ implement external array scan explicitly ดังนี้:

```c++
FILE *input = fopen("input.bin", "rb");

const int M = 1024;
int buffer[M], sum = 0;

// while the file is not fully processed
while (true) {
    // read up to M of 4-byte elements from the input stream
    int n = fread(buffer, 4, M, input);
    //  ^ the number of elements that were actually read

    // if we can't read any more elements, finish
    if (n == 0)
        break;
    
    // sum elements in-memory
    for (int i = 0; i < n; i++)
        sum += buffer[i];
}

fclose(input);
printf("%d\n", sum);
```

สังเกตว่า ใน most cases operating systems ทำ buffering นี้โดยอัตโนมัติ แม้ data จะ redirected ไป standard input จาก normal file operating system ก็ buffers stream ของมันและ reads มันใน blocks ของ ~4KB (โดย default)

## ที่มาและใบอนุญาต
แปลจากบทความภาษาอังกฤษ “External Memory Model” โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้สัญญาอนุญาต CC BY-NC 4.0 — ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/external-memory/model.md
