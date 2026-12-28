---
title: Cache-Oblivious Algorithms
weight: 7
---

ในบริบทของ [external memory model](../external-memory/model) มีสอง types ของ efficient algorithms:

- *Cache-aware* algorithms ที่ efficient สำหรับ *known* $B$ และ $M$.
- *Cache-oblivious* algorithms ที่ efficient สำหรับ *any* $B$ และ $M$.

สำหรับตัวอย่าง [external merge sorting](../external-memory/sorting) เป็น cache-aware แต่ไม่ cache-oblivious algorithm: เราต้องรู้ memory characteristics ของ system นั่นคือ ratio ของ available memory ไป block size เพื่อ find right $k$ เพื่อ perform $k$-way merge sort

Cache-oblivious algorithms มีความน่าสนใจเพราะพวกมัน automatically กลายเป็น optimal สำหรับทุก memory levels ใน cache hierarchy และไม่เพียงหนึ่งที่พวกมันถูก tuned เฉพาะ ในบทความนี้เราพิจารณา some of their applications ใน matrix calculations

## Matrix Transposition

สมมติว่าเรามี square matrix $A$ ของขนาด $N \times N$ และเราต้อง transpose มัน naive by-definition approach จะ goes something like this:

```cpp
for (int i = 0; i < n; i++)
    for (int j = 0; j < i; j++)
        swap(a[j * N + i], a[i * N + j]);
```

ที่นี่เราใช้ single pointer ไป beginning ของ memory region แทนที่จะ 2d array เพื่อ more explicit เกี่ยวกับ memory operations ของมัน

I/O complexity ของ code นี้เป็น $O(N^2)$ เพราะ writes ไม่ sequential หากคุณ try swap iteration variables มันจะเป็นอีกทางหนึ่ง แต่ผลลัพธ์จะเหมือนเดิม

### Algorithm

*The cache-oblivious* algorithm relies บน following block matrix identity:

$$
\begin{pmatrix}
A & B \\
C & D
\end{pmatrix}^T=
\begin{pmatrix}
A^T & C^T \\
B^T & D^T
\end{pmatrix}
$$

มัน lets เร solve ปัญหาอย่าง recursive โดยใช้ divide-and-conquer approach:

1. Divide input matrix เป็น 4 smaller matrices
2. Transpose แต่ละอย่างอย่าง recursive
3. Combine results โดย swapping corner result matrices

Implementing D&C บน matrices ค่อนข้างซับซ้อนกว่า บน arrays แต่ main idea เดียวกัน Instead of copying submatrices explicitly เร want ใช้ “views” เข้าไปพวกมัน และยัง switch ไป naive method เมื่อ data เริ่ม fit ใน L1 cache (หรือ pick บางอย่างเล็ก ๆ เช่น $32 \times 32$ หากคุณไม่รู้ล่วงหน้า) เรยังต้อง carefully handle case เมื่อเร have odd $n$ และดังนั้นไม่สามารถ split matrix เป็น 4 equal submatrices

```cpp
void transpose(int *a, int n, int N) {
    if (n <= 32) {
        for (int i = 0; i < n; i++)
            for (int j = 0; j < i; j++)
                swap(a[i * N + j], a[j * N + i]);
    } else {
        int k = n / 2;

        transpose(a, k, N);
        transpose(a + k, k, N);
        transpose(a + k * N, k, N);
        transpose(a + k * N + k, k, N);
        
        for (int i = 0; i < k; i++)
            for (int j = 0; j < k; j++)
                swap(a[i * N + (j + k)], a[(i + k) * N + j]);
        
        if (n & 1)
            for (int i = 0; i < n - 1; i++)
                swap(a[i * N + n - 1], a[(n - 1) * N + i]);
    }
}
```

I/O complexity ของอัลกอริทึมเป็น $O(\frac{N^2}{B})$ เนื่องจากเรต้องการเพียง roughly half memory blocks ระหว่างแต่ละ merge stage หมายความว่าบนแต่ละ stage ปัญหาของเรากลายเป็น smaller

Adapting code นี้สำหรับ general case ของ non-square matrices เหลือเป็นแบบฝึกหัดสำหรับผู้อ่าน

## Matrix Multiplication

ต่อไป ให้พิจารณาบางสิ่งที่ซับซ้อนกว่าเล็กน้อย: matrix multiplication

$$
C_{ij} = \sum_k A_{ik} B_{kj}
$$

naive algorithm เพียง translates definition ของมันเข้าสู่ code:

```cpp
// don't forget to initialize c[][] with zeroes
for (int i = 0; i < n; i++)
    for (int j = 0; j < n; j++)
        for (int k = 0; k < n; k++)
            c[i * n + j] += a[i * n + k] * b[k * n + j];
```

มันต้อง access $O(N^3)$ blocks รวม เนื่องจากแต่ละ scalar multiplication ต้องการ separate block read

one well-known optimization คือ transpose $B$ ก่อน:

```cpp
for (int i = 0; i < n; i++)
    for (int j = 0; j < i; j++)
        swap(b[j][i], b[i][j])
// ^ or use our faster transpose from before

for (int i = 0; i < n; i++)
    for (int j = 0; j < n; j++)
        for (int k = 0; k < n; k++)
            c[i * n + j] += a[i * n + k] * b[j * n + k]; // <- note the indices
```

ไม่ว่า transpose จะ done โดย naive หรือ cache-oblivious method เรา previously developed matrix multiplication กับหนึ่งใน matrices transposed จะ work ใน $O(N^3/B + N^2)$ เนื่องจาก all memory accesses ตอนนี้ sequential

มัน seems เรไม่สามารถทำได้ดีกว่า แต่ปรากฏว่าเราสามารถ

### Algorithm

Cache-oblivious matrix multiplication relies บน essentially same trick เป็น transposition เราต้อง divide data จนกว่า fit ใน lowest cache (นั่นคือ $N^2 \leq M$) สำหรับ matrix multiplication นี่ equates ไปใช้ formula นี้:

$$
\begin{pmatrix}
A_{11} & A_{12} \\
A_{21} & A_{22} \\
\end{pmatrix} \begin{pmatrix}
B_{11} & B_{12} \\
B_{21} & B_{22} \\
\end{pmatrix} = \begin{pmatrix}
A_{11} B_{11} + A_{12} B_{21} & A_{11} B_{12} + A_{12} B_{22}\\
A_{21} B_{11} + A_{22} B_{21} & A_{21} B_{12} + A_{22} B_{22}\\
\end{pmatrix}
$$

มัน slightly harder implement แม้ว่าเพราะเราตอนนี้มี total ของ 8 recursive matrix multiplications:

```cpp
void matmul(const float *a, const float *b, float *c, int n, int N) {
    if (n <= 32) {
        for (int i = 0; i < n; i++)
            for (int j = 0; j < n; j++)
                for (int k = 0; k < n; k++)
                    c[i * N + j] += a[i * N + k] * b[k * N + j];
    } else {
        int k = n / 2;

        // c11 = a11 b11 + a12 b21
        matmul(a,     b,         c, k, N);
        matmul(a + k, b + k * N, c, k, N);
        
        // c12 = a11 b12 + a12 b22
        matmul(a,     b + k,         c + k, k, N);
        matmul(a + k, b + k * N + k, c + k, k, N);
        
        // c21 = a21 b11 + a22 b21
        matmul(a + k * N,     b,         c + k * N, k, N);
        matmul(a + k * N + k, b + k * N, c + k * N, k, N);
        
        // c22 = a21 b12 + a22 b22
        mul(a + k * N,     b + k,         c + k * N + k, k, N);
        mul(a + k * N + k, b + k * N + k, c + k * N + k, k, N);

        if (n & 1) {
            for (int i = 0; i < n; i++)
                for (int j = 0; j < n; j++)
                    for (int k = (i < n - 1 && j < n - 1) ? n - 1 : 0; k < n; k++)
                        c[i * N + j] += a[i * N + k] * b[k * N + j];
        }
    }
}
```

เนื่องจากมี factors อื่น ๆ มากมายที่ play อยู่ที่นี่ เราไม่ going to benchmark implementation นี้ และแทนที่จะ do its theoretical performance analysis ใน external memory model

### Analysis

Arithmetic complexity ของอัลกอริทึมยังคงเหมือนเดิม เพราะ recurrence

$$
T(N) = 8 \cdot T(N/2) + \Theta(N^2)
$$

is solved โดย $T(N) = \Theta(N^3)$

มัน doesn't seem เร “conquered” อะไร yet แต่ให้คิดเกี่ยวกับ I/O complexity ของมัน:

$$
T(N) = \begin{cases}
O(\frac{N^2}{B}) & N \leq \sqrt M & \text{(we only need to read it)} \\
8 \cdot T(N/2) + O(\frac{N^2}{B}) & \text{otherwise}
\end{cases}
$$

recurrence ถูก dominated โดย $O((\frac{N}{\sqrt M})^3)$ base cases หมายความว่า total complexity เป็น

$$
T(N) = O\left(\frac{(\sqrt{M})^2}{B} \cdot \left(\frac{N}{\sqrt M}\right)^3\right) = O\left(\frac{N^3}{B\sqrt{M}}\right)
$$

นี่ดีกว่าแค่ $O(\frac{N^3}{B})$ และโดย quite a lot

### Strassen Algorithm

ใน spirit คล้าย Karatsuba algorithm มัน matrix multiplication สามารถ decomposed ใน way ที่ involves 7 matrix multiplications ของขนาด $\frac{n}{2}$ และ master theorem บอกเราว่า such divide-and-conquer algorithm จะ work ใน $O(n^{\log_2 7}) \approx O(n^{2.81})$ เวลาและ similar asymptotic ใน external memory model

เทคนิคนี้ known เป็น Strassen algorithm เช่นกัน splits แต่ละ matrix เป็น 4:

$$
\begin{pmatrix}
C_{11} & C_{12} \\
C_{21} & C_{22} \\
\end{pmatrix}
=\begin{pmatrix}
A_{11} & A_{12} \\
A_{21} & A_{22} \\
\end{pmatrix}
\begin{pmatrix}
B_{11} & B_{12} \\
B_{21} & B_{22} \\
\end{pmatrix}
$$

แต่จากนั้นมัน computes intermediate products ของ $\frac{N}{2} \times \frac{N}{2}$ matrices และ combines พวกมันเพื่อได้ matrix $C$:

$$
\begin{aligned}
   M_1 &= (A_{11} + A_{22})(B_{11} + B_{22})   & C_{11} &= M_1 + M_4 - M_5 + M_7
\\ M_2 &= (A_{21} + A_{22}) B_{11}             & C_{12} &= M_3 + M_5
\\ M_3 &= A_{11} (B_{21} - B_{22})             & C_{21} &= M_2 + M_4
\\ M_4 &= A_{22} (B_{21} - B_{11})             & C_{22} &= M_1 - M_2 + M_3 + M_6
\\ M_5 &= (A_{11} + A_{12}) B_{22}
\\ M_6 &= (A_{21} - A_{11}) (B_{11} + B_{12})
\\ M_7 &= (A_{12} - A_{22}) (B_{21} + B_{22})
\end{aligned}
$$

คุณสามารถ verify formulas เหล่านี้ด้วย simple substitution หากคุณรู้สึกอยาก

เท่าที่ฉันรู้ none ของ mainstream optimized linear algebra libraries ใช้ Strassen algorithm แม้จะมี [some prototype implementations](https://arxiv.org/pdf/1605.01078.pdf) ที่ efficient สำหรับ matrices ใหญ่กว่า 2000 หรือประมาณ

เทคนิคนี้สามารถและ actually has been extended หลายครั้งเพื่อ reduce asymptotic แม้ยิ่ง additional โดยพิจารณา more submatrix products ณ ปี 2020 current world record เป็น $O(n^{2.3728596})$ ว่าคุณสามารถ multiply matrices ใน $O(n^2)$ หรืออย่างน้อย $O(n^2 \log^k n)$ เวลาเป็น open problem

## Further Reading

สำหรับ solid theoretical viewpoint พิจารณาอ่าน [Cache-Oblivious Algorithms and Data Structures](https://erikdemaine.org/papers/BRICS2002/paper.pdf) โดย Erik Demaine

## ที่มาและใบอนุญาต
แปลจากบทความภาษาอังกฤษ “Cache-Oblivious Algorithms” โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้สัญญาอนุญาต CC BY-NC 4.0 — ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/external-memory/oblivious.md
