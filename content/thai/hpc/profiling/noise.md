---
title: Getting Accurate Results
weight: 10
published: true
---

ไม่ใช่เรื่องแปลกที่จะมี implementations ของ library algorithms สองชุด แต่ละชุดมี benchmarking code ของตัวเอง และแต่ละชุดอ้างว่าตัวเองเร็วกว่า อีกฝ่าย สิ่งนี้ทำให้ทุกคนที่เกี่ยวข้องสับสน โดยเฉพาะผู้ใช้ที่ต้องเลือกอย่างใดอย่างหนึ่ง

สถานการณ์เช่นนี้มักไม่ได้เกิดจากการกระทำที่ไม่สุจริตของผู้เขียน แต่พวกเขามีนิยามของคำว่า "เร็วกว่า" ต่างกัน และจริง ๆ การกำหนดและใช้เพียง metric เดียวสำหรับประสิทธิภาพมักมีปัญหามาก

### Measuring the Right Thing

มีหลายสิ่งที่สามารถทำให้ benchmarks เกิด bias

**Differing datasets.** มีอัลกอริทึมจำนวนมากที่ประสิทธิภาพขึ้นกับการแจกแจงของ dataset บางส่วน ในการกำหนด เช่น อัลกอริทึม sorting ที่เร็วที่สุด path ที่สั้นที่สุด หรือ binary search ที่ดีที่สุด คุณต้องกำหนด dataset ที่ใช้รันอัลกอริทึม

บางครั้งสิ่งนี้ใช้แม้กับอัลกอริทึมที่ประมวลผล input เพียงชิ้นเดียว ตัวอย่างเช่นไม่ควรใส่ sequential numbers ให้ GCD implementations เพราะทำให้ branches คาดเดาได้ง่าย:

```c++
// don't do this
int checksum = 0;

for (int a = 0; a < 1000; a++)
    for (int b = 0; b < 1000; b++)
        checksum ^= gcd(a, b);
```

อย่างไรก็ตาม หากสุ่มตัวเลขเหล่านี้แบบสุ่ม branch prediction จะยากขึ้นมาก และ benchmark ใช้เวลานานขึ้น แม้ประมวลผล input เดียวกันแต่ลำดับเปลี่ยน:

```c++
int a[1000], b[1000];

for (int i = 0; i < 1000; i++)
    a[i] = rand() % 1000, b[i] = rand() % 1000;

int checksum = 0;

for (int t = 0; t < 1000; t++)
    for (int i = 0; i < 1000; i++)
        checksum += gcd(a[i], b[i]);
```

แม้ตัวเลือกที่สมเหตุสมผลที่สุดสำหรับส่วนใหญ่คือสุ่มข้อมูลแบบ uniform อย่างง่าย แต่หลายแอปพลิเคชันจริงมี distributions ที่ห่างจาก uniform มาก จึงเลือกเพียงหนึ่งไม่ได้ โดยทั่วไป benchmark ที่ดีต้องเฉพาะแอปพลิเคชัน และใช้ dataset ที่เป็นตัวแทนของการใช้งานจริงได้มากที่สุด

**Multiple objectives.** ปัญหาการออกแบบอัลกอริทึมบางอย่างมีเป้าหมายสำคัญมากกว่าหนึ่ง ตัวอย่างเช่น hash tables นอกจาก highly dependant บนการแจกแจงของ keys แล้ว ยังต้อง balance อย่างระมัดระวัง:

- การใช้ memory,
- latency ของ add query,
- latency ของ positive membership query,
- latency ของ negative membership query.

วิธีเดียวที่จะเลือกระหว่าง hash table implementations คือลองใส่หลาย variants ลงในแอปพลิเคชัน

**Latency vs Throughput.** อีก aspect ที่คนมักมองข้ามคือ execution time สามารถนิยามได้มากกว่าหนึ่งวิธี แม้สำหรับ single query

เมื่อคุณเขียนโค้ดแบบนี้:

```c++
for (int i = 0; i < N; i++)
    q[i] = rand();

int checksum = 0;

for (int i = 0; i < N; i++)
    checksum ^= lower_bound(q[i]);
```

แล้วจับเวลาทั้งหมดและหารด้วยจำนวน iteration คุณจริง ๆ กำลังวัด *throughput* ของ query — จำนวน operations ที่ประมวลผลต่อหน่วยเวลา ซึ่งมักน้อยกว่เวลาที่ใช้ประมวลผลหนึ่ง operation แยกจริง ๆ เพราะ interleaving

เพื่อวัด actual *latency* คุณต้องสร้าง dependency ระหว่าง invocations:

```c++
for (int i = 0; i < N; i++)
    checksum ^= lower_bound(checksum ^ q[i]);
```

มันมักสร้างความแตกต่างมากที่สุดใน algorithms ที่มีปัญหา pipeline stall เช่น เมื่อเปรียบเทียบ branchy และ branch-free algorithms

**Cold cache.** อีกแหล่ง bias คือ *cold cache effect* เมื่อ memory reads แรก ๆ ใช้เวลานานกว่าเพราะข้อมูลที่ต้องการยังไม่มีใน cache

แก้ด้วยการทำ *warm-up run* ก่อนเริ่มวัด:

```c++
// warm-up run

volatile checksum = 0;

for (int i = 0; i < N; i++)
    checksum ^= lower_bound(q[i]);

// actual run

clock_t start = clock();
checksum = 0;

for (int i = 0; i < N; i++)
    checksum ^= lower_bound(q[i]);
```

บางครั้งสะดวกที่จะรวม warm-up run กับ answer validation หากซับซ้อนกว่าการคำนวณ checksum บางอย่าง

**Over-optimization.** บางครั้ง benchmark ผิดพลาดโดยตรงเพราะคอมไพเลอร์เพียง optimized โค้ดที่benchmark ออกไป เพื่อป้องกันไม่ให้ compiler ตัดมุม คุณต้องเพิ่ม checksums และพิมพ์พวกมันที่ไหนสักแห่งหรือเพิ่ม qualifier `volatile` ซึ่งยังป้องกัน interleaving ของ loop iterations ด้วย

สำหรับ algorithms ที่เขียน data เพียงอย่างเดียว คุณใช้ `__sync_synchronize()` intrinsic เพื่อเพิ่ม memory fence และป้องกันไม่ให้ compiler สะสม updates

### Reducing Noise

ปัญหาที่เรากล่าวมาผลิต *bias* ใน measurements: พวกมันให้ advantage แก่อัลกอริทึมหนึ่งอย่างสม่ำเสมอกว่าอีกฝ่าย มีปัญหาประเภทอื่นกับ benchmarking ที่ทำให้เกิด skews ที่ unpredictable หรือ noise ที่สุ่มอย่างสิ้นเชิง ดังนั้นเพิ่ม *variance*

ปัญหาเหล่านี้เกิดจาก side effects และ external noise บางอย่าง ส่วนใหญ่เนื่องจาก noisy neighbors และ CPU frequency scaling:

- หาก benchmark compute-bound algorithm ให้วัดประสิทธิภาพเป็น cycles ด้วย `perf stat`: วิธีนี้จะ independent ของ clock frequency ซึ่ง fluctuations ของมันมักเป็นแหล่ง noise หลัก
- มิฉะนั้น ตั้ง core frequency เป็นค่าที่คาดว่าจะเป็นและแน่ใจว่าไม่มีอะไรก้าวก่าย บน Linux คุณทำได้ด้วย `cpupower` (เช่น `sudo cpupower frequency-set -g powersave` เพื่อตั้งค่าต่ำสุดหรือ `sudo cpupower frequency-set -g ondemand` เพื่อเปิด turbo boost) ฉันใช้ [convenient GNOME shell extension](https://extensions.gnome.org/extension/1082/cpufreq/) ที่มีปุ่มแยกเพื่อทำสิ่งนี้
- หากใช้ได้ ปิด hyper-threading และ attach jobs กับ cores เฉพาะ แน่ใจว่าไม่มี jobs อื่นรันบนระบบ ปิด networking และพยายามไม่ขยับเมาส์

คุณไม่สามารถลบ noises และ biases ทั้งหมด แม้ชื่อของโปรแกรมก็อาจมีผลต่อความเร็ว: ชื่อ executable จบลงใน environment variable environment variables จบลงบน call stack และดังนั้นความยาวของชื่อมีผลต่อ stack alignment ซึ่งอาจทำให้ data accesses ช้าลงเพราะ cross cache line หรือ memory page boundaries

สิ่งสำคัญคือคำนึงถึง noise เมื่อ guide optimizations และโดยเฉพาะเมื่อรายงานผลให้คนอื่น หากไม่ได้คาด improvement แบบ 2x ให้ treat microbenchmarks ทั้งหมดเหมือน A/B testing

เมื่อคุณรันโปรแกรมบนแล็ปท็อปภายใต้หนึ่งวินาที ±5% fluctuation ในประสิทธิภาพเป็นเรื่องปกติ ดังนั้นหากต้องการตัดสินใจว่าจะ revert หรือ keep potential +1% improvement ให้รันจนกว่าจะถึง statistical significance ซึ่งคุณกำหนดได้โดยคำนวณ variances และ p-values

### Further Reading

ผู้อ่านที่สนใจสามารถสำรวจ [รายการทรัพยากรคอมพิวเตอร์เชิงทดลองที่ครอบคลุม](https://www.cs.huji.ac.il/w~feit/exp/related.html) ของ Dror Feitelson อาจเริ่มจาก "[Producing Wrong Data Without Doing Anything Obviously Wrong](http://eecs.northwestern.edu/~robby/courses/322-2013-spring/mytkowicz-wrong-data.pdf)" โดย Todd Mytkowicz et al.

คุณยังดู [talk ที่ยอดเยี่ยมนี้](https://www.youtube.com/watch?v=r-TLSBdHe1A) โดย Emery Berger เกี่ยวกับวิธีทำ statistically sound performance evaluation

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Getting Accurate Results](https://en.algorithmica.org/hpc/profiling/noise) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/profiling/noise.md
