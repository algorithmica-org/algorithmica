---
title: การขัดจังหวะและการเรียกระบบ
weight: 9
draft: true
---

```asm
global _start

section .text

_start:
  mov rax, 1        ; write(
  mov rdi, 1        ;   STDOUT_FILENO,
  mov rsi, msg      ;   "Hello, world!\n",
  mov rdx, msglen   ;   sizeof("Hello, world!\n")
  syscall           ; );

  mov rax, 60       ; exit(
  mov rdi, 0        ;   EXIT_SUCCESS
  syscall           ; );

section .rodata
  msg: db "Hello, world!", 10
  msglen: equ $ - msg
```

การขัดจังหวะมีค่าใช้จ่ายสูง พวกมันไม่ควรเกิดขึ้นบนเส้นทางการทำงานปกติ ข้อยกเว้น.

มีค่าใช้จ่ายเพิ่มเติมที่เกี่ยวข้องกับการทำ system calls ดังนั้นจึงมักหลีกเลี่ยง. ตัวอย่างเช่น โดยทั่วไปการทำ I/O ทั้งหมดจะถูกบัฟเฟอร์ เพื่อให้คุณส่งข้อมูลไปยัง OS เพียงครั้งละหนึ่งชิ้น เช่น ขนาด 4KB.

## ที่มาของเนื้อหา

ที่มาของเนื้อหา: บทความต้นฉบับภาษาอังกฤษ [Interrupts and System Calls](https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/architecture/interaction.md) — Sergey Slotin / Algorithmica เผยแพร่ภายใต้ [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)
