---
title: Virtual Memory
weight: 2
---

Early operating systems ให้ freedom ทุก process ที่จะ read และ modify memory region ใด ๆ ที่พวกมัน want รวมถึง those allocated สำหรับ processes อื่น ๆ แม้สิ่งนี้ keeps things simple มันก็ poses ปัญหาบางอย่าง:

- หาก process หนึ่ง buggy หรือ outright malicious? วิธีป้องกันมันจาก modifying memory ที่ allocate สำหรับ processes อื่น ๆ ขณะยัง keeping inter-process communication ผ่าน memory เป็นไปได้?
- วิธีจัดการ memory fragmentation? สมมติเรามี 4MB ของ memory process A allocate แรก 1MB ให้ตัวเอง แล้ว process B claims ถัดไป 2MB แล้ว A terminates และ releases memory ของมัน แล้ว process C มาถึงและ ask สำหรับ contiguous 2MB region — และไม่ได้มันเพราะเรามีเพียงสอง separate 1MB slices การ restart process B หรือ somehow stopping มันและ shifting all its data และ pointers โดยหนึ่ง megabyte ดูเหมือนไม่ดี solution
- วิธี access non-RAM memory types? วิธี plug flash drive และ read specific file จากมัน?

ปัญหาเหล่านี้ไม่ critical สำหรับ specialized computer systems บางประเภท เช่น GPUs ที่คุณ typical solve เพียงงานเดียว และ have full control ผ่าน computation แต่ absolutely essential สำหรับ modern multitasking operating systems — และพวกมัน solve ปัญหาทั้งหมดด้วย technique เรียกว่า *virtual memory*

### Memory Paging

Virtual memory ให้ impression แต่ละ process ว่าควบคุม contiguous region ของ memory อย่างเต็มที่ ซึ่งในความเป็นจริงอาจ mapped ไป multiple smaller blocks ของ physical memory — ซึ่งรวมทั้ง main memory (RAM) และ external memory (HDD, SSD)

เพื่อให้บรรลุสิ่งนี้ memory address space แบ่งเป็น *pages* (typically 4KB ใน size) ซึ่งเป็น base units ของ memory ที่ programs สามารถ request จาก operating system memory system maintains special hardware data structure เรียกว่า *page table* ซึ่ง contain mappings ของ virtual page addresses ไป physical ones เมื่อ process access data โดยใช้ virtual memory address memory system คำนวณ page number ของมัน (โดย right-shifting มันด้วย $12$ หาก $4096=2^{12}$ เป็น page size) looks up ใน page table ว่า physical address เป็นอะไร และ forwards read หรือ write request ไปที่ data ถูกเก็บจริง

เนื่องจาก address translation ต้อง done สำหรับทุก memory request และจำนวน memory pages เองอาจมาก (เช่น 16G RAM / 4K page size = 4M pages) address translation จึง poses difficult problem ในตัวเอง วิธีหนึ่ง speed up มันคือใช้ special cache สำหรับ page table เองเรียกว่า *translation lookaside buffer* (TLB) และอีกวิธีคือ [increase the page size](/hpc/cpu-cache/paging) เพื่อทำให้ total number ของ memory pages น้อยลงแลกกับ reduced granularity

### Mapping External Memory

กลไกของ virtual memory ยังอนุญาตใช้ external memory types ค่อนข้าง transparently Modern operating systems support [memory mapping](https://en.wikipedia.org/wiki/Mmap) ซึ่ง lets คุณ open file และใช้ contents ของมันเหมือนอยู่ใน main memory:

```c++
// open a file containing 1024 random integers for reading and writing
int fd = open("input.bin", O_RDWR);
// map it into memory      size  allow reads and writes  write changes back to the file
int* data = (int*) mmap(0, 4096, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
// sort it like if it was a normal integer array
std::sort(data, data + 1024);
// changes are eventually propagated to the file
```

ที่นี่เรามap 4K file ซึ่งสามารถ fit ทั้งหมดบน single memory page แต่เมื่อเปิด larger files reads ของมันจะ done lazily เมื่อเร request certain page และ writes ของมันจะ buffered และ committed ไป file system เมื่อ operating decisions (usually on program termination หรือเมื่อ system runs out of RAM)

เทคนิคที่มี operating principle เดียวกัน แต่ reverse intention คือ *swap file* ซึ่ง lets operating system ใช้ parts ของ SSD หรือ HDD โดยอัตโนมัติเป็น extension ของ main memory เมื่อไม่มี real RAM เพียงพอ สิ่งนี้ lets systems ที่ run out of memory แค่ experience terrible slowdown แทนที่จะ crash

integration ที่ seamless นี้ของ main และ external memory essentially turns RAM เป็น “L4 cache” สำหรับ external memory ซึ่งเป็น convenient way ที่จะคิดเกี่ยวกับมันจาก algorithm design perspective

## ที่มาและใบอนุญาต
แปลจากบทความภาษาอังกฤษ “Virtual Memory” โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้สัญญาอนุญาต CC BY-NC 4.0 — ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/external-memory/virtual.md

## ภาพประกอบต้นฉบับ

![](../img/virtual-memory.jpg)
