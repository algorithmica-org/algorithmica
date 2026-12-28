---
title: Message Passing Interface
weight: 1
---

Message Passing Interface (MPI) เป็นมาตรฐานสำหรับโปรแกรมแบบ distributed และ parallel memory โดยโหนดสื่อสารด้วย explicit messages แทนการแชร์ memory โดยตรง

MPI มี point-to-point communication เช่น `send` และ `receive` รวมถึง collective operations เช่น `broadcast`, `reduce` และ `allreduce` การสื่อสารแบบ non-blocking ช่วยให้ computation และ communication ซ้อนทับกันได้

MPI นิยมใช้บน High-performance computing clusters เพราะควบคุมการแลกเปลี่ยนข้อมูลได้ละเอียดและมีประสิทธิภาพสูง แต่ programmer ต้องจัดการ decomposition, load balancing และ deadlock เอง

## ที่มาและใบอนุญาต
แปลและขยายจากบทความภาษาอังกฤษ “Message Passing Interface” โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้สัญญาอนุญาต CC BY-NC 4.0 — ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/distributed/mpi/_index.md
