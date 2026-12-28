---
title: Memory Hierarchy
weight: 1
---

Modern computer memory เป็น highly hierarchical มันประกอบด้วย multiple *cache layers* ของ speed และ size ต่างกัน โดย *higher* levels มักเก็บ most frequently accessed data จาก *lower* levels เพื่อลด latency: แต่ละ level ถัดไปมัก faster เป็น order of magnitude แต่ก็ smaller และ/หรือ expensive กว่า

ในเชิงนามธรรม various memory devices สามารถอธิบายเป็น modules ที่มี certain storage capacity $M$ และสามารถ read หรือ write data ใน blocks ของ $B$ (ไม่ individual bytes!) โดยใช้ fixed time เพื่อเสร็จสิ้น

from มุมมองนี้แต่ละ memory type มีไม่กี่ characteristics ที่สำคัญ:

- *total size* $M$;
- *block size* $B$;
- *latency* นั่นคือ ใช้เวลานานแค่ไหนในการ fetch เพียงหนึ่ง byte;
- *bandwidth* ซึ่งอาจสูงกว่าแค่ block size times latency หมายความว่า I/O operations สามารถ “overlap”;
- *cost* ใน amortized sense รวมถึงราคา chip, energy requirements, maintenance และอื่น ๆ

นี่คือ approximate comparison table สำหรับ commodity hardware ในปี 2021:

| Type | $M$      | $B$ | Latency | Bandwidth | $/GB/mo[^pricing] |
|:-----|:---------|-----|---------|-----------|:------------------|
| L1   | 10K      | 64B | 2ns     | 80G/s     | -                 |
| L2   | 100K     | 64B | 5ns     | 40G/s     | -                 |
| L3   | 1M/core  | 64B | 20ns    | 20G/s     | -                 |
| RAM  | GBs      | 64B | 100ns   | 10G/s     | 1.5               |
| SSD  | TBs      | 4K  | 0.1ms   | 5G/s      | 0.17              |
| HDD  | TBs      | -   | 10ms    | 1G/s      | 0.04              |
| S3   | $\infty$ | -   | 150ms   | $\infty$  | 0.02[^S3]         |

ในความเป็นจริง มี details มากมายเกี่ยวกับแต่ละ memory type ซึ่งเราจะผ่านไปตอนนี้

[^pricing]: Pricing information taken from [Google Cloud Platform](https://cloud.google.com/products/calculator?skip_cache=true).
[^S3]: Cloud storage typically has [multiple tiers](https://aws.amazon.com/s3/storage-classes/), becoming progressively cheaper if you access the data less frequently.

### Volatile Memory

ทุกอย่างจนถึง RAM level เรียกว่า *volatile memory* เพราะมันไม่ persist data ในกรณี power shortage และ disasters อื่น ๆ มัน fast ซึ่งเป็นเหตุผลที่ใช้เก็บ temporary data ขณะ computer powered

from fastest to slowest:

- **CPU registers** ซึ่งเป็น zero-time access data cells ที่ CPU ใช้เก็บ intermediate values ทั้งหมด สามารถคิดเป็น memory type หนึ่ง มีเพียงจำนวนจำกัด (เช่น เพียง 16 “general purpose” ones) และในบางกรณี คุณอาจอยากใช้ทั้งหมดเพื่อเหตุผล performance
- **CPU caches.** Modern CPUs มี multiple layers of cache (L1, L2, มัก L3 และ rarely even L4) lowest layer shared ระหว่าง cores และมัก scaled ตามจำนวนของพวกมัน (เช่น 10-core CPU ควรมี L3 cache ประมาณ 10M)
- **Random access memory,** ซึ่งเป็น first scalable type of memory วันนี้คุณสามารถ rent machines ที่มี half a terabyte of RAM บน public clouds นี่คือที่ most of your working data ควรเก็บ

CPU cache system มี important concept ของ *cache line* ซึ่งเป็น basic unit ของ data transfer ระหว่าง CPU และ RAM ขนาดของ cache line เป็น 64 bytes บน most architectures หมายความว่า all main memory แบ่งเป็น blocks ของ 64 bytes และทุกครั้งที่คุณ request (read หรือ write) เพียงหนึ่ง byte คุณก็ fetch all its 63 cache line neighbors ไม่ว่าคุณจะ want them หรือไม่

Caching บน CPU level เกิดขึ้นโดยอัตโนมัติตาม last access times ของ cache lines เมื่อ accessed contents ของ cache line จะถูก emplaced บน lowest cache layer แล้วค่อย ๆ evicted ไป higher levels เว้นแต่ accessed อีกครั้งในเวลา Programmer ไม่สามารถ control process นี้โดย explicit แต่คุ้มค่าที่จะศึกษา how มันทำงานใน detail ซึ่งเราจะทำ [ในบทถัดไป](/hpc/cpu-cache)

### Non-Volatile Memory

ขณะที่ data cells ใน CPU caches และ RAM เก็บแค่ไม่กี่ electrons (ที่ periodically leak และต้อง periodically refreshed) data cells ใน *non-volatile memory* types เก็บ hundreds ของพวกมัน สิ่งนี้ทำให้ data persist นานโดยไม่มี power แต่แลกกับ performance และ durability — เพราะเมื่อมี electrons มากขึ้น คุณก็มีโอกาสที่พวกมันจะ collide กับ silicon atoms มากขึ้น

มีหลาย ways ที่จะ store data อย่าง persistent แต่นี่คือ main ones จาก programmer's perspective:

- **Solid state drives.** พวกมันมี relatively low latency บน order ของ 0.1ms ($10^5$ ns) แต่ก็มี high cost ซึ่ง amplified โดยข้อเท็จจริงที่ว่าพวกมันมี limited lifespans เนื่องจากแต่ละ cell สามารถเขียนได้เพียงจำนวนจำกัดครั้ง นี่คือสิ่งที่ mobile devices และ most laptops ใช้เพราะ compact และไม่มี moving parts
- **Hard disk drives** unusual เพราะพวกมันจริง ๆ [rotating physical disks](https://www.youtube.com/watch?v=3owqvmMf6No&feature=emb_title) พร้อม read/write head ติดอยู่ เพื่อ read memory location คุณต้องรอจน disk rotates ไปตำแหน่งที่ถูกต้อง แล้ว move head ไปอย่าง precise สิ่งนี้ทำให้มี weird access patterns ที่ reading เพียงหนึ่ง byte randomly อาจใช้เวลาเท่ากับ reading ถัดไป 1MB of data — ซึ่งมักบน order ของ milliseconds เนื่องจากนี่เป็นเพียงส่วนเดียวของ computer ยกเว้น cooling system ที่มี mechanically moving parts hard disks จึง break บ่อย (with average lifespan ~3 ปีสำหรับ data center HDD)
- **Network-attached storage** ซึ่งเป็น practice ของการใช้ other networked devices เพื่อเก็บ data บน them มีสอง distinctive types ตัวแรกคือ Network File System (NFS) ซึ่งเป็น protocol สำหรับ mounting file system ของ computer อื่นผ่าน network อีกอย่างคือ API-based distributed storage systems ที่มีชื่อเสียงที่สุด [Amazon S3](https://aws.amazon.com/s3/) ซึ่ง backed โดย fleet ของ storage-optimized machines ของ public cloud มักใช้ cheap HDDs หรือ [more exotic](https://aws.amazon.com/storagegateway/vtl/) storage types ภายใน แม้ NFS อาจทำงานเร็วกว่า HDD หากอยู่ใน data center เดียวกัน object storage ใน public cloud มักมี latencies 50–100ms พวกมัน typical highly distributed และ replicated เพื่อ better availability

เนื่องจาก SDD/HDD noticeably ช้ากว่า RAM ทุกอย่างบนหรือต่ำกว่านี้ level มักเรียกว่า *external memory*

ต่างจาก CPU caches external memory สามารถ control โดย explicit สิ่งนี้มีประโยชน์ในหลายกรณี แต่ most programmers แค่ want abstract ออกจากมันและใช้เป็น extension ของ main memory และ operating systems มี capability ที่จะทำเช่นนั้นผ่าน [virtual memory](../external-memory/virtual)

## ที่มาและใบอนุญาต
แปลจากบทความภาษาอังกฤษ “Memory Hierarchy” โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้สัญญาอนุญาต CC BY-NC 4.0 — ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/external-memory/hierarchy.md

## ภาพประกอบต้นฉบับ

![](../img/hierarchy.png)
