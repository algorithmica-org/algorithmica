---
title: Instrumentation
weight: 1
published: true
---

*Instrumentation* เป็นศัพท์ที่ซับซ้อนเกินไปและหมายถึงการใส่ตัวจับเวลาและโค้ดติดตามอื่น ๆ ลงในโปรแกรม ตัวอย่างง่ายที่สุดคือการใช้ยูทิลิตี `time` ในระบบ Unix-like เพื่อวัดระยะเวลาการทำงานของทั้งโปรแกรม

โดยทั่วไปเราต้องการรู้ว่าโปรแกรมส่วนใดควรได้รับการปรับแต่ง มีเครื่องมือที่มาพร้อมคอมไพเลอร์และ IDE ซึ่งจับเวลาฟังก์ชันที่กำหนดได้โดยอัตโนมัติ แต่การทำด้วยตนเองโดยใช้วิธีเข้าถึงเวลาที่ภาษาจัดเตรียมให้มักเชื่อถือได้มากกว่า:

```cpp
clock_t start = clock();
do_something();
float seconds = float(clock() - start) / CLOCKS_PER_SEC;
printf("do_something() took %.4f", seconds);
```

มีข้อสังเกตอย่างหนึ่งคือเราไม่สามารถวัดเวลาทำงานของฟังก์ชันที่รวดเร็วมากด้วยวิธีนี้ เพราะฟังก์ชัน `clock` ส่งคืน timestamp ปัจจุบันด้วยความละเอียดไมโครวินาที ($10^{-6}$) และตัวมันเองก็ใช้เวลาสูงถึงหลายร้อยนาโนวินาที ยูทิลิตีเกี่ยวกับเวลาอื่น ๆ ก็มีความละเอียดอย่างน้อยระดับไมโครวินาที ซึ่งยาวนานมากในโลกของการปรับแต่งระดับต่ำ

เพื่อให้ได้ความละเอียดสูงขึ้น เราสามารถเรียกฟังก์ชันซ้ำในลูป จับเวลาทั้งหมดครั้งเดียว แล้วหารเวลารวมด้วยจำนวนรอบ:

```cpp
#include <stdio.h>
#include <time.h>

const int N = 1e6;

int main() {
    clock_t start = clock();

    for (int i = 0; i < N; i++)
        clock(); // benchmarking the clock function itself

    float duration = float(clock() - start) / CLOCKS_PER_SEC;
    printf("%.2fns per iteration\n", 1e9 * duration / N);

    return 0;
}
```

เรายังต้องแน่ใจว่าสิ่งต่าง ๆ ไม่ได้ถูก cache, ถูกคอมไพเลอร์ตัดออก หรือได้รับผลจาก side effects ในลักษณะเดียวกัน หัวข้อนี้แยกต่างหากและซับซ้อนมาก เราจะกล่าวละเอียดขึ้นที่ [ท้ายบท](../benchmarking)

## การสุ่มตัวอย่างเหตุการณ์

Instrumentation ยังใช้เก็บข้อมูลประเภทอื่นที่ให้ข้อมูลเชิงลึกเกี่ยวกับประสิทธิภาพของอัลกอริทึมเฉพาะได้ เช่น:

- สำหรับ hash function เราสนใจความยาวเฉลี่ยของ input
- สำหรับ binary tree เราสนใจขนาดและความสูง
- สำหรับ sorting algorithm เราต้องการรู้ว่ามันทำการเปรียบเทียบกี่ครั้ง

ในลักษณะเดียวกันเราสามารถแทรกตัวนับลงในโค้ดเพื่อคำนวณสถิติเฉพาะอัลกอริทึมเหล่านั้น

การเพิ่มตัวนับมีข้อเสียคือสร้าง overhead แม้เราจะลดได้เกือบทั้งหมดโดยเพิ่มเฉพาะในส่วนเล็กน้อยแบบสุ่ม:

```c++
void query() {
    if (rand() % 100 == 0) {
        // update statistics
    }
    // main logic
}
```

หากอัตราการสุ่มตัวอย่างต่ำเพียงพอ overhead ที่เหลือต่อการเรียกใช้จะมีเพียงการสร้างเลขสุ่มและการตรวจเงื่อนไขเท่านั้น และจริง ๆ แล้วเราสามารถปรับให้ดีขึ้นอีกด้วยเทคนิคทางสถิติ

ในทางคณิตศาสตร์ สิ่งที่เราทำคือการสุ่มซ้ำจาก [Bernoulli distribution](https://en.wikipedia.org/wiki/Bernoulli_distribution) (โดย $p$ เท่ากับอัตราการสุ่มตัวอย่าง) จนกว่าจะได้ผลลัพธ์สำเร็จ มีอีกการแจกแจงที่บอกจำนวนรอบของ Bernoulli sampling ที่เราต้องการจนกว่าจะได้ค่าบวกเรียกว่า [geometric distribution](https://en.wikipedia.org/wiki/Geometric_distribution) เราสามารถสุ่มจากการแจกแจงนี้แทนแล้วใช้ค่าเป็นตัวนับที่ลดลง:

```c++
void query() {
    static next_sample = geometric_distribution(sample_rate);
    if (next_sample--) {
        next_sample = geometric_distribution(sample_rate);
        // ...
    }
    // ...
}
```

วิธีนี้ช่วยขจัดความจำเป็นต้องสร้างเลขสุ่มใหม่ทุกครั้งที่เรียกใช้ และรีเซ็ตตัวนับเฉพาะเมื่อเราเลือกคำนวณสถิติ

นักพัฒนาอัลกอริทึมของไลบรารีมักใช้เทคนิคเช่นนี้ในโปรเจกต์ขนาดใหญ่เพื่อเก็บ profiling data โดยไม่ทำให้ประสิทธิภาพของโปรแกรมปลายทางลดลงมากนัก

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Instrumentation](https://en.algorithmica.org/hpc/profiling/instrumentation) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/profiling/instrumentation.md
