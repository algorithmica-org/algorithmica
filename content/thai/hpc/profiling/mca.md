---
title: Machine Code Analyzers
weight: 4
---

*Machine code analyzer* คือโปรแกรมที่รับ assembly snippet เล็ก ๆ และ [จำลอง](../simulation) การทำงานบน microarchitecture เฉพาะโดยใช้ข้อมูลที่คอมไพเลอร์มี แล้วส่งออก latency และ throughput ของทั้ง block รวมถึงการใช้ทรัพยากรต่าง ๆ ภายใน CPU อย่างละเอียดถึงทุก cycle

## การใช้ `llvm-mca`

Machine code analyzer มีหลายตัว แต่ส่วนตัวฉันชอบ `llvm-mca` ซึ่งน่าจะติดตั้งผ่าน package manager พร้อมกับ `clang` ได้ คุณยังเข้าใช้ผ่านเว็บทูล [UICA](https://uica.uops.info) หรือใน [Compiler Explorer](https://godbolt.org/) โดยเลือก "Analysis" เป็นภาษาได้ด้วย

สิ่งที่ `llvm-mca` ทำคือรันจำนวน iteration ที่กำหนดของ assembly snippet ที่ให้มา แล้วคำนวณสถิติการใช้ทรัพยากรของแต่ละคำสั่ง ซึ่งมีประโยชน์ในการหาจุดคอขวด

เราจะใช้การบวก array เป็นตัวอย่างง่าย:

```asm
loop:
    addl (%rax), %edx
    addq $4, %rax
    cmpq %rcx, %rax
    jne	 loop
````

นี่คือผลวิเคราะห์ด้วย `llvm-mca` สำหรับ microarchitecture Skylake:

```yaml
Iterations:        100
Instructions:      400
Total Cycles:      108
Total uOps:        500

Dispatch Width:    6
uOps Per Cycle:    4.63
IPC:               3.70
Block RThroughput: 0.8
```

ก่อนอื่นมันส่งออกข้อมูลทั่วไปเกี่ยวกับลูปและฮาร์ดแวร์:

- มัน "รัน" ลูป 100 รอบ โดยประมวลผลคำสั่งรวม 400 คำสั่งใน 108 cycles ซึ่งเท่ากับประมวลผล $\frac{400}{108} \approx 3.7$ [คำสั่งต่อ cycle](/hpc/complexity/hardware) โดยเฉลี่ย (IPC)
- CPU สามารถประมวลผลคำสั่งได้สูงสุด 6 คำสั่งต่อ cycle ในทางทฤษฎี ([dispatch width](/hpc/architecture/layout))
- แต่ละ cycle ในทางทฤษฎีใช้เวลาเฉลี่ย 0.8 cycles ([block reciprocal throughput](/hpc/pipelining/tables))
- "uOps" ที่นี่คือ micro-operations ที่ CPU แบ่งคำสั่งแต่ละคำสั่งออกเป็น (เช่น fused load-add ประกอบด้วยสอง uOps)

จากนั้นมันให้ข้อมูลเกี่ยวกับแต่ละคำสั่ง:

```yaml
Instruction Info:
[1]: uOps
[2]: Latency
[3]: RThroughput
[4]: MayLoad
[5]: MayStore
[6]: HasSideEffects (U)

[1]    [2]    [3]    [4]    [5]    [6]    Instructions:
 2      6     0.50    *                   addl	(%rax), %edx
 1      1     0.25                        addq	$4, %rax
 1      1     0.25                        cmpq	%rcx, %rax
 1      1     0.50                        jne	-11
```

ไม่มีอะไรที่ไม่มีใน [instruction tables](/hpc/pipelining/tables):

- แต่ละคำสั่งถูกแบ่งเป็นกี่ uOps
- แต่ละคำสั่งใช้กี่ cycles ในการทำงานให้เสร็จ (latency)
- แต่ละคำสั่งใช้กี่ cycles ในการทำงานให้เสร็จเมื่อเฉลี่ย (reciprocal throughput) โดยคำนึงว่าสามารถรันหลายชุดพร้อมกันได้

จากนั้นมันส่งออกส่วนที่น่าจะสำคัญที่สุด — คำสั่งใดทำงานเมื่อใดและที่ไหน:

```yaml
Resource pressure by instruction:
[0]    [1]    [2]    [3]    [4]    [5]    [6]    [7]    [8]    [9]    Instructions:
 -      -     0.01   0.98   0.50   0.50    -      -     0.01    -     addl (%rax), %edx
 -      -      -      -      -      -      -     0.01   0.99    -     addq $4, %rax
 -      -      -     0.01    -      -      -     0.99    -      -     cmpq %rcx, %rax
 -      -     0.99    -      -      -      -      -     0.01    -     jne  -11
```

เนื่องจากการแข่งขันแย่ง execution ports ก่อให้เกิด [structural hazards](/hpc/pipelining/hazards) ports จึงมักเป็นคอขวดของลูปที่เน้น throughput และกราฟนี้ช่วยวินิจฉัยว่าเพราะเหตุใด มันไม่ได้ให้ Gantt chart ที่แม่นยำถึงทุก cycle แต่ให้สถิติรวมของ execution ports ที่แต่ละคำสั่งใช้ ช่วยให้เราพบ port ที่รับภาระเกิน

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Machine Code Analyzers](https://en.algorithmica.org/hpc/profiling/mca) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/profiling/mca.md
