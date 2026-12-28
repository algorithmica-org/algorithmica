---
title: Algorithms for Modern Hardware
menuTitle: HPC
weight: 5
#authors:
#- Sergey Slotin
#created: "Feb 2021"
#date: 2021-09-16
noToc: true
---

นี่คือหนังสือ high performance computing ที่จะมาถึงชื่อ "Algorithms for Modern Hardware" โดย [Sergey Slotin](http://sereja.me/)

กลุ่มเป้าหมายคือทุกคนตั้งแต่ performance engineers และผู้วิจัยอัลกอริทึมเชิงปฏิบัติ ไปจนถึงนักศึกษาวิทยาการคอมพิวเตอร์ระดับปริญญาตรีที่เพิ่งเรียน advanced algorithms course จบ และต้องการเรียนรู้วิธีปฏิบัติเพิ่มเติมในการเร่งโปรแกรมมากกว่าการเปลี่ยนจาก $O(n \log n)$ เป็น $O(n \log \log n)$

All book materials ถูก [host บน GitHub](https://github.com/algorithmica-org/algorithmica) โดยมี code ใน [ separate repository](https://github.com/sslotin/scmm-code) นี่ไม่ใช่ collaborative project แต่ contributions และ feedback ทุกอย่างยินดีต้อนรับ

### FAQ

**Bug/typo fixes.** หากคุณพบข้อผิดพลาดในหน้าใด โปรดทำอย่างใดอย่างหนึ่งต่อไปนี้ ตามลำดับความนิยม:

- แก้ทันทีโดยคลิกไอคอนดินสอที่มุมขวาบนของหน้าใดก็ได้ (เปิด [Prose](https://prose.io/) editor) หรือแบบดั้งเดิมโดย modifying หน้าโดยตรงบน GitHub (มีลิงก์ไปยัง source ที่มุมขวาบนด้วย);
- สร้าง [issue บน GitHub](https://github.com/algorithmica-org/algorithmica/issues);
- [บอกฉัน](http://sereja.me/) โดยตรง;

หรือปล่อย comment บนเว็บไซต์อื่นที่มีการอภิปราย — ฉันอ่านส่วนใหญ่ของ [HackerNews](https://news.ycombinator.com/from?site=algorithmica.org), [CodeForces](https://codeforces.com/profile/sslotin) และ [Twitter](https://twitter.com/sergey_slotin) threads ที่ฉันถูก tagged

**Release date.** หนังสือถูกแบ่งเป็นหลาย parts ที่ฉันวางแผนจะทำให้เสร็จตามลำดับพร้อมช่วงพักยาวระหว่างกัน Part I, Performance Engineering, เสร็จประมาณ 75% ณ มีนาคม 2022 และหวังว่าจะเสร็จมากกว่า 95% ภายในฤดูร้อนนี้

A "release" สำหรับ open-source book แบบนี้โดยพื้นฐานหมายถึง:

- ทำทุก sections ที่จำเป็นให้เสร็จและเติมทุกรายการที่ค้าง,
- เกือบ freeze table of contents (เว้น case studies),
- ทำ final round ของ heavy copyediting (หวังว่าจะมีความช่วยเหลือจาก professional editor — ฉันยังไม่เข้าใจวิธีใช้ commas ในภาษาอังกฤษ),
- วาด illustrations (ฉันยืมจำนวนมากที่แสดงอยู่ปัจจุบัน),
- ทำ print-optimized PDF และคิดหาวิธีแจกจ่ายที่ดีที่สุด

หลังจากนั้นฉันจะส่วนใหญ่แก้ errors และ ทำ minor edits ที่สะท้อนการเปลี่ยนแปลงของเทคโนโลยีหรือ algorithm advancements ใหม่เท่านั้น Éditions e-book/printed จะน่าจะ sold บน "pay what you want" basis และในทุกกรณี web version จะ always fully available ออนไลน์

**Pre-ordering / financially supporting the book.** เนื่องจาก citizenship และ place of birth ที่โชคร้ายของฉัน คุณไม่สามารถจ่ายล่วงหน้าได้ — จนกว่าฉันจะหาวิธีที่ทั้ง comply กับ international sanctions ไม่ sponsor [สงคราม](https://en.wikipedia.org/wiki/2022_Russian_invasion_of_Ukraine) และไม่ทำให้ฉันติดคุกเพราะ tax evasion

ดังนั้นไม่ต้องกังวล หากคุณต้องการสนับสนุนหนังสือเล่มนี้ เพียงแชร์และช่วยแก้ typos ก็เพียงพอแล้ว

**Translations.** เว็บไซต์มี functionality แยกสำหรับสร้างและจัดการ translations — และฉันได้ถูกติดต่อโดยคนดีหลายคนที่ยินดี translate หนังสือเป็น Italian และ Chinese (และฉันจะส่วนตัว translate อย่างน้อยบางส่วนเป็น native Russian ของฉัน)

อย่างไรก็ตาม เนื่องจากหนังสือยัง evolving อาจไม่ best idea ที่จะเริ่ม translate จนกว่า Part I จะเสร็จ ถึงกระนั้นคุณถูก strongly encouraged ให้ทำ translations ของ articles ใดก็ได้และ publish ใน blogs ของคุณ — เพียงส่งลิงก์มาเพื่อให้เราสามารถ merge กลับเมื่อ centralized translation เริ่ม

**"Translating" the Russian version.** Articles ที่ host ที่ [ru.algorithmica.org/cs/](https://ru.algorithmica.org/cs/) ไม่ใช่เรื่อง advanced performance engineering แต่ส่วนใหญ่ classical computer science algorithms — โดยไม่กล่าวถึงวิธี speed them ขึ้นเหนือ asymptotic complexity ข้อมูลส่วนใหญ่ที่นั่นไม่ unique และมีอยู่แล้วในภาษาอังกฤษที่อื่นบนอินเทอร์เน็ต ตัวอย่างเช่น [cp-algorithms.com](https://cp-algorithms.com/) ที่มีจิตวิญญาณคล้ายกัน

**Teaching performance engineering in colleges.** เป้าหมายหนึ่งของฉันในการเขียนหนังสือเล่มนี้คือเปลี่ยนวิธีที่ computer science — การออกแบบอัลกอริทึมให้แม่นยำ — ถูกสอนในมหาวิทยาลัย ให้ฉัน elaborate ในเรื่องนี้

มี highly impactful textbooks สองเล่มที่ courses วิทยาการคอมพิวเตอร์ส่วนใหญ่สร้างขึ้น ทั้งสอง undoubtedly outstanding แต่ [หนึ่ง](https://en.wikipedia.org/wiki/The_Art_of_Computer_Programming) อายุ 50 ปี และ [อีกเล่ม](https://en.wikipedia.org/wiki/Introduction_to_Algorithms) อายุ 30 ปี และ [คอมพิวเตอร์เปลี่ยนไปมาก](/hpc/complexity/hardware) นับตั้งแต่นั้น Asymptotic complexity ไม่ใช่ปัจจัยตัดสินเดียวอีกต่อไป ใน modern practical algorithm design คุณเลือกแนวทางที่ใช้ different types of parallelism ในฮาร์ดแวร์ได้ดีกว่าอีกทางหนึ่งที่ theoretically ทำ raw operations น้อยกว่าใน galaxy-scale inputs

และยัง computer science curricula ในมหาวิทยาลัยส่วนใหญ่ completely ignore การเปลี่ยนแปลงนี้ แม้จะมี great courses ที่มุ่งแก้ไข — เช่น "[Performance Engineering of Software Systems](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-172-performance-engineering-of-software-systems-fall-2018/) จาก MIT, "[Programming Parallel Computers](https://ppc.cs.aalto.fi/) จาก Aalto University และ non-academic ones บางอย่าง เช่น Denis Bakhvalov's "[Performance Ninja](https://github.com/dendibakh/perf-ninja) — แต่ graduates วิทยาการคอมพิวเตอร์ส่วนใหญ่ยัง treat modern hardware เหมือนมาจากปี 1990s

สิ่งที่ฉันจริง ๆ ต้องการบรรลุคือ performance engineering จะถูกสอนทันทีหลัง introduction to algorithms การเขียน comprehensive textbook แรกของเรื่องนี้เป็นส่วนสำคัญของมัน และนี่คือเหตุผลที่ฉันรีบทำให้เสร็จภายในฤดูร้อน เพื่อให้มหาวิทยาลัยสามารถนำไปใช้ในปีการศึกษา إذاดไป แต่การสร้าง course ใหม่ต้องการมากกว่านั้น: คุณต้อง balanced curriculum, course infrastructure, lecture slides, lab assignments… ดังนั้นสำหรับบางเวลาหลังทำ main book เสร็จ ฉันจะทำงานกับ course materials และ tools สำหรับ *teaching* performance engineering — และฉันตั้งตารอที่จะร่วมงานกับคนอื่นที่ต้องการทำให้มันเป็นจริงเช่นกัน

<!--

Back then, you lived on the promise that Moore's law do the rest — and you'd mostly be right — but today we've hit the capacity of what a single CPU core can do.

The next thing is to create infrastructure, which .

I want it to be a book that CS students read after they've read 
TAOCP and CLRS.

There are good endeavors, such as,, and also, but these are more of an exception, and are also not deep enough to get people to the edge.

I've created courses from scratch in the past. I've already received, and I'm looking forward to collaborating more. Which is one of the reasons I rush to finish it by summer — so that colleges can pick up on the idea.

Competitive programming is, in my opinion, misguided. They are doing useless things, but they are good at doing wrong things, and the performance engineering community should learn from them.

-->

### Part I: Performance Engineering

ส่วนแรกนี้ครอบคลุม basics ของ computer architecture และการ optimization ของ single-threaded algorithms

มัน walk ผ่าน main CPU optimization topics เช่น caching, SIMD และ pipelining พร้อม brief examples ใน C++ ตามด้วย large case studies ที่เราโดยทั่วไปบรรลุ significant speedup เหนือ STL algorithm หรือ data structure บางอย่าง

นี่คือ planned table of contents:

```
0. Preface
1. Complexity Models
 1.1. Modern Hardware
 1.2. Programming Languages
 1.3. Models of Computation
 1.4. When to Optimize
2. Computer Architecture
 1.1. Instruction Set Architectures
 1.2. Assembly Language
 1.3. Loops and Conditionals
 1.4. Functions and Recursion
 1.5. Indirect Branching
 1.6. Machine Code Layout
 1.7. System Calls
 1.8. Virtualization
3. Instruction-Level Parallelism
 3.1. Pipeline Hazards
 3.2. The Cost of Branching
 3.3. Branchless Programming
 3.4. Instruction Tables
 3.5. Instruction Scheduling
 3.6. Throughput Computing
 3.7. Theoretical Performance Limits
4. Compilation
 4.1. Stages of Compilation
 4.2. Flags and Targets
 4.3. Situational Optimizations
 4.4. Contract Programming
 4.5. Non-Zero-Cost Abstractions
 4.6. Compile-Time Computation
 4.7. Arithmetic Optimizations
 4.8. What Compilers Can and Can't Do
5. Profiling
 5.1. Instrumentation
 5.2. Statistical Profiling
 5.3. Program Simulation
 5.4. Machine Code Analyzers
 5.5. Benchmarking
 5.6. Getting Accurate Results
6. Arithmetic
 6.1. Floating-Point Numbers
 6.2. Interval Arithmetic
 6.3. Newton's Method
 6.4. Fast Inverse Square Root
 6.5. Integers
 6.6. Integer Division
 6.7. Bit Manipulation
(6.8. Data Compression)
7. Number Theory
 7.1. Modular Inverse
 7.2. Montgomery Multiplication
(7.3. Finite Fields)
(7.4. Error Correction)
 7.5. Cryptography
 7.6. Hashing
 7.7. Random Number Generation
8. External Memory
 8.1. Memory Hierarchy
 8.2. Virtual Memory
 8.3. External Memory Model
 8.4. External Sorting
 8.5. List Ranking
 8.6. Eviction Policies
 8.7. Cache-Oblivious Algorithms
 8.8. Spacial and Temporal Locality
(8.9. B-Trees)
(8.10. Sublinear Algorithms)
(9.13. Memory Management)
9. RAM & CPU Caches
 9.1. Memory Bandwidth
 9.2. Memory Latency
 9.3. Cache Lines
 9.4. Memory Sharing
 9.5. Memory-Level Parallelism
 9.6. Prefetching
 9.7. Alignment and Packing
 9.8. Pointer Alternatives
 9.9. Cache Associativity
 9.10. Memory Paging
 9.11. AoS and SoA
10. SIMD Parallelism
 10.1. Intrinsics and Vector Types
 10.2. Moving Data
 10.3. Reductions
 10.4. Masking and Blending
 10.5. In-Register Shuffles
 10.6. Auto-Vectorization and SPMD
11. Algorithm Case Studies
 11.1. Binary GCD
(11.2. Prime Number Sieves)
 11.3. Integer Factorization
 11.4. Logistic Regression
 11.5. Big Integers & Karatsuba Algorithm
 11.6. Fast Fourier Transform
 11.7. Number-Theoretic Transform
 11.8. Argmin with SIMD
 11.9. Prefix Sum with SIMD
 11.10. Reading Decimal Integers
 11.11. Writing Decimal Integers
(11.12. Reading and Writing Floats)
(11.13. String Searching)
 11.14. Sorting
 11.15. Matrix Multiplication
12. Data Structure Case Studies
 12.1. Binary Search
 12.2. Static B-Trees
(12.3. Search Trees)
 12.4. Segment Trees
(12.5. Tries)
(12.6. Range Minimum Query)
 12.7. Hash Tables
(12.8. Bitmaps)
(12.9. Probabilistic Filters)
```

Among cool things ที่เราจะ speed up:

- 2x เร็วกว่า GCD (เทียบกับ `std::gcd`)
- 8-15x เร็วกว่า binary search (เทียบกับ `std::lower_bound`)
- 5-10x เร็วกว่า segment trees (เทียบกับ Fenwick trees)
- 5x เร็วกว่า hash tables (เทียบกับ `std::unordered_map`)
- 2x เร็วกว่า popcount (เทียบกับ repeatedly calling `popcnt`)
- 35x เร็วกว่า parsing series of integers (เทียบกับ `scanf`)
- ?x เร็วกว่า sorting (เทียบกับ `std::sort`)
- 2x เร็วกว่า sum (เทียบกับ `std::accumulate`)
- 2-3x เร็วกว่า prefix sum (เทียบกับ naive implementation)
- 10x เร็วกว่า argmin (เทียบกับ naive implementation)
- 10x เร็วกว่า array searching (เทียบกับ `std::find`)
- 15x เร็วกว่า search tree (เทียบกับ `std::set`)
- 100x เร็วกว่า matrix multiplication (เทียบกับ "for-for-for")
- optimal word-size integer factorization (~0.4ms ต่อ 60-bit integer)
- optimal Karatsuba Algorithm
- optimal FFT

Volume: 450-600 pages  
Release date: Q3 2022

### Part II: Parallel Algorithms

Concurrency, models of parallelism, context switching, green threads, concurrent runtimes, cache coherence, synchronization primitives, OpenMP, reductions, scans, list ranking, graph algorithms, lock-free data structures, heterogeneous computing, CUDA, kernels, warps, blocks, matrix multiplication, sorting

Volume: 150-200 pages  
Release date: 2023-2024?

### Part III: Distributed Computing

<!-- (I might need some help from here on.) -->

Metworking, message passing, actor model, communication-constrained algorithms, distributed primitives, all-reduce, MapReduce, stream processing, query planning, storage, sharding, compression, distributed databases, consistency, reliability, scheduling, workflow engines, cloud computing

Release date: ยังไม่แน่นอน (มีโอกาสเสร็จมากกว่าไม่เสร็จ)

### Part IV: Software & Hardware

<!-- (TODO: หาชื่อส่วนที่สื่อถึงขอบเขตระหว่างซอฟต์แวร์กับฮาร์ดแวร์ได้ชัดเจนกว่า) -->

LLVM IR, compiler optimizations & back-end, interpreters, JIT-compilation, Cython, JAX, Numba, Julia, OpenCL, DPC++, oneAPI, XLA, (basic) Verilog, FPGAs, ASICs, TPUs และ other AI accelerators

Release date: ยังไม่แน่นอน (มีโอกาสไม่เสร็จมากกว่าเสร็จ)

### Acknowledgements

หนังสือนี้ largely based บน blog posts, research papers, conference talks และ other work ที่เขียนโดยคนจำนวนมาก:

- [Agner Fog](https://agner.org/optimize/)
- [Daniel Lemire](https://lemire.me/en/#publications)
- [Andrei Alexandrescu](https://erdani.com/index.php/about/)
- [Chandler Carruth](https://twitter.com/chandlerc1024)
- [Wojciech Muła](http://0x80.pl/articles/index.html)
- [Malte Skarupke](https://probablydance.com/)
- [Travis Downs](https://travisdowns.github.io/)
- [Brendan Gregg](https://www.brendangregg.com/blog/index.html)
- [Andreas Abel](http://embedded.cs.uni-saarland.de/abel.php)
- [Jakob Kogler](https://cp-algorithms.com/)
- [Igor Ostrovsky](http://igoro.com/)
- [Steven Pigeon](https://hbfs.wordpress.com/)
- [Denis Bakhvalov](https://easyperf.net/notes/)
- [Paul Khuong](https://pvk.ca/)
- [Pat Morin](https://cglab.ca/~morin/)
- [Victor Eijkhout](https://www.tacc.utexas.edu/about/directory/victor-eijkhout)
- [Robert van de Geijn](https://www.cs.utexas.edu/~rvdg/)
- [Edmond Chow](https://www.cc.gatech.edu/~echow/)
- [Peter Cordes](https://stackoverflow.com/users/224132/peter-cordes)
- [Geoff Langdale](https://branchfree.org/)
- [Matt Kulukundis](https://twitter.com/JuvHarlequinKFM)
- [Georg Sauthoff](https://gms.tf/)
- [Danila Kutenin](https://danlark.org/author/kutdanila/)
- [Ivica Bogosavljević](https://johnysswlab.com/author/ibogi/)
- [Matt Pharr](https://pharr.org/matt/)
- [Jan Wassenberg](https://research.google/people/JanWassenberg/)
- [Marshall Lochbaum](https://mlochbaum.github.io/publications.html)
- [Pavel Zemtsov](https://pzemtsov.github.io/)
- [Gustavo Duarte](https://manybutfinite.com/)
- [Nyaan](https://nyaannyaan.github.io/library/)
- [Nayuki](https://www.nayuki.io/category/programming)
- [Konstantin](http://const.me/)
- [InstLatX64](https://twitter.com/InstLatX64)
- [ridiculous_fish](https://ridiculousfish.com/blog/)
- [Z boson](https://stackoverflow.com/users/2542702/z-boson)
- [Creel](https://www.youtube.com/c/WhatsACreel)

### Disclaimer: Technology Choices

ตัวอย่างในหนังสือนี้ใช้ C++, GCC, x86-64, CUDA และ Spark แม้ underlying principles ที่ถ่ายทอดจะไม่ specific กับพวกเขา

เพื่อ clear conscience ฉันไม่ happy กับ choices เหล่านี้เลย: technologies เหล่านี้เพียงบังเอิญ widespread และ stable มากที่สุดในขณะนั้น และดังนั้นมีประโยชน์ต่อผู้อ่านมากที่สุด ฉันจะเลือก C / Rust / [Carbon?](https://github.com/carbon-language/carbon-lang), LLVM, arm, OpenCL และ Dask ตามลำดับ อาจมี 2nd edition ที่ tech stack บางส่วนเปลี่ยน

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Algorithms for Modern Hardware](https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/_index.md) — Sergey Slotin / Algorithmica, CC BY-NC 4.0
