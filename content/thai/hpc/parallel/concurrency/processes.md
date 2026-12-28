---
title: Processes
weight: 1
---

วิธีนี้ใช้ได้ดีเมื่อคุณต้องการกระบวนการแยกกัน

ระบบเรียก `fork` ใช้สำหรับสร้าง process ใหม่ ซึ่งเรียกว่า child process และทำงานพร้อมกันกับ process ที่เรียก `fork()` (parent process) หลังสร้าง child process แล้ว ทั้งสอง process จะทำงานคำสั่งถัดจากระบบเรียก `fork()` Child process ใช้ค่า pc (program counter), CPU registers และไฟล์ที่เปิดอยู่ชุดเดียวกับ parent process

มันไม่รับพารามิเตอร์และส่งคืนค่าเป็นจำนวนเต็ม ด้านล่างคือค่าต่าง ๆ ที่ `fork()` ส่งคืน

```cpp
#include <stdio.h> 
#include <sys/types.h> 
#include <unistd.h> 
int main() { 
    // make two process which run same 
    // program after this instruction 
    fork(); 
  
    printf("Hello world!\n"); 
    return 0; 
} 
```

ข้อเสียหลักคือต้นทุนเพิ่มเติม มันถูกจัดการโดยระบบปฏิบัติการ ข้อมูลแยก process ถูกใช้เมื่อคุณต้องการ granularity ในระดับนั้น

Forked processes ไม่สามารถมองเห็นหรือเปลี่ยน memory space ของกันและกันได้

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Processes](https://en.algorithmica.org/hpc/parallel/concurrency/processes) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/parallel/concurrency/processes.md
