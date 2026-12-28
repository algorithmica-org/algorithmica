---
title: The Cost of Branching
weight: 2
published: true
---

เมื่อ CPU encountered conditional jump หรือ [any other type of branching](/hpc/architecture/indirect) มันไม่ได้ sit idle จนกว่า condition จะถูกคำนวณ — แทนที่มันเริ่ม *speculatively executing* branch ที่ seem more likely to be taken ทันที ระหว่าง execution CPU computes statistics about branches taken บนแต่ละ instruction และหลังจากสักระยะพวกเขาเริ่ม predict พวกมันโดยการ recognize common patterns

ด้วยเหตุนี้ true "cost" ของ branch จึงขึ้นอยู่กับว่า CPU predict ได้ดีเพียงใด หากมันเป็น pure 50/50 coin toss คุณต้อง suffer a [control hazard](../hazards) และ discard entire pipeline โดยใช้เวลาอีก 15-20 cycles เพื่อสร้างใหม่ และหาก branch ถูก taken หรือไม่ถูก taken เสมอ คุณจ่ายเกือบไม่มีอะไรนอกจาก checking the condition

## An Experiment

เป็น case study เราจะสร้าง array ของ random integers ระหว่าง 0 และ 99 inclusive:

```c++
for (int i = 0; i < N; i++)
    a[i] = rand() % 100;
```

จากนั้นเราสร้าง loop ที่บวก elements ทั้งหมดภายใต้ 50:

```c++
volatile int s;

for (int i = 0; i < N; i++)
    if (a[i] < 50)
        s += a[i];
```

เราตั้ง $N = 10^6$ และ run loop ซ้ำ ๆ เพื่อให้ [cold cache](/hpc/cpu-cache/bandwidth) effect ไม่ทำให้ results ของเราเสีย เราทำ accumulator variable เป็น `volatile` เพื่อให้ compiler ไม่ต้อง vectorize loop, interleave iterations หรือ "cheat" ในทางอื่น

บน Clang มันผลิต assembly ที่ดูแบบนี้:

```nasm
    mov  rcx, -4000000
    jmp  body
counter:
    add  rcx, 4
    jz   finished   ; "jump if rcx became zero"
body:
    mov  edx, dword ptr [rcx + a + 4000000]
    cmp  edx, 49
    jg   counter
    add  dword ptr [rsp + 12], edx
    jmp  counter
```

เป้าหมายของเราคือ simulate completely unpredictable branch และเราบรรลุสำเร็จ: code ใช้ ~14 CPU cycles ต่อ element สำหรับ very rough estimate ของสิ่งที่ supposed to be เราสามารถสมมติว่า branches สลับระหว่าง `<` และ `>=` และ pipeline mispredicted ทุก iteration อื่น ดังนั้นทุกสอง iterations:

- We discard the pipeline ซึ่งลึก 19 cycles บน Zen 2 (หมายถึงมี 19 stages แต่ละ stage ใช้หนึ่ง cycle)
- เราต้องการ memory fetch และ comparison ซึ่ง cost ~5 cycles เราสามารถตรวจสอบ conditions ของ even และ odd iterations พร้อมกัน ดังนั้นสมมติว่าเราจ่ายเพียงครั้งต่อ 2 iterat้องการอีก ~4 cycles เพื่อเพิ่ม `a[i]` ให้ volatile (memory-stored) variable `s`

ดังนั้นโดยเฉลี่ยเราต้องใช้ $(4 + 5 + 19) / 2 = 14$ cycles ต่อ element ตรงกับที่เราวัด

### Branch Prediction

เราสามารถแทน hardcoded `50` ด้วย tweakable parameter `P` ที่ effectively sets probability ของ `<` branch:

```c++
for (int i = 0; i < N; i++)
    if (a[i] < P)
        s += a[i];
```

ตอนนี้หากเรา benchmark สำหรับค่าต่าง ๆ ของ `P` เราจะได้ interesting-looking graph:

จุดสูงสุดอยู่ที่ 50-55% ตามที่คาด: branch misprediction เป็นสิ่งที่มีราคาแพงที่สุดที่นี่ กราฟ asymmetrical: ใช้เพียง ~1 cycle เพื่อเพียง check conditions ที่ never satisfied (`P = 0`) และ ~7 cycles สำหรับ sum หาก branch ถูก taken เสมอ (`P = 100`)

กราฟนี้ไม่ unimodal: มีอีก local minimum ที่ประมาณ 85-90% เราใช้ ~6.15 cycles ต่อ element ที่นั่นหรือเร็วกว่า 10-15% เมื่อนำ always take branch มาคำนวณ โดยคำนึงถึงว่าเราต้องทำการ additions น้อยกว่า Branch misprediction หยุดส่งผลต่อ performance ที่จุดนี้เพราะเมื่อเกิดขึ้น ไม่ใช่ whole instruction buffer ที่ถูก discard แต่เฉพาะ operations ที่ speculatively scheduled Essentially 10-15% mispredict rate คือ equilibrium point ที่เราสามารถเห็น far enough ใน pipeline โดยไม่ stall แต่ยังประหยัด 10-15% จาก taking cheaper `>=` branch

สังเกตว่าการตรวจสอบ condition ที่ไม่เกิดหรือเกิดน้อยแทบไม่เสียค่าใช้จ่าย นี่คือเหตุผลที่โปรแกรมเมอร์ใช้ runtime exceptions และ base case checks อย่าง profusely: หากพวกเขา rare จริง ๆ พวกเขาแทบไม่เสียอะไร

### Pattern Detection

ในตัวอย่างของเรา สิ่งที่จำเป็นสำหรับ efficient branch prediction คือ hardware statistics counter หากเรามี Historically took branch A บ่อยกว่า branch B แล้วสมเหตุสมผลที่จะ speculatively execute branch A แต่ branch predictors บน modern CPUs advanced กว่ามาก และสามารถ detect patterns ที่ซับซ้อนกว่า

เราจะ fix `P` กลับที่ 50 แล้ว sort array ก่อน main summation loop:

```c++
for (int i = 0; i < N; i++)
    a[i] = rand() % 100;

std::sort(a, a + n);
```

เรายัง process elements เดิม แต่ในลำดับต่างกัน และแทน 14 cycles ตอนนี้รันในเวลานิดหน่อยกว่า 4 ซึ่งเป็น average ของ cost ของ pure `<` และ `>=` branches

Branch predictor สามารถ pick up patterns ที่ซับซ้อนกว่าเพียง "always left, then always right" หรือ "left-right-left-right" หากเราเพียงลดขนาด array $N$ เป็น 1000 (โดยไม่ sort) แล้ว branch predictor memorizes entire sequence of comparisons และ benchmark วัดได้อีกครั้งประมาณ 4 cycles — จริง ๆ แม้กระทั่งน้อยกว่ากรณี sorted array เพราะในกรณีนั้น branch predictor ต้องใช้เวลาบ้างในการ flicking ระหว่าง "always yes" และ "always no" states

### Hinting Likeliness of Branches

หากคุณรู้ beforehand ว่า branch ใดมากกว่า อาจ beneficial ที่ [pass information](/hpc/compilation/situational) ให้ compiler:

```c++
for (int i = 0; i < N; i++)
    if (a[i] < P) [[likely]]
        s += a[i];
```

เมื่อ `P = 75` มันวัดได้ประมาณ ~7.3 cycles ต่อ element ในขณะที่ original version 없이 hint ต้องการ ~8.3

This hint ไม่ได้ eliminate branch หรือ communicate อะไรให้ branch predictor แต่เปลี่ยน [machine code layout](/hpc/architecture/layout) ในลักษณะที่ให้ CPU front-end process more likely branch เร็วกว่าเล็กน้อย (แม้ว่าปกติจะไม่เกินหนึ่ง cycle)

This optimization มีประโยชน์เฉพาะเมื่อคุณรู้ก่อน compilation stage ว่า branch ใดน่าจะถูก taken มากที่สุด เมื่อ branch fundamentally unpredictable เราสามารถลอง remove มัน completely ด้วย *predication* — technique ที่สำคัญมากที่เราจะ explore ใน [section ถัดไป](../branchless)

### Acknowledgements

Case study นี้ได้รับแรงบันดาลใจจาก [most upvoted Stack Overflow question ever](https://stackoverflow.com/questions/11227809/why-is-processing-a-sorted-array-faster-than-processing-an-unsorted-array)

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [The Cost of Branching](https://en.algorithmica.org/hpc/pipelining/branching) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

## ภาพประกอบต้นฉบับ

![](../img/probabilities.svg)

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/pipelining/branching.md
