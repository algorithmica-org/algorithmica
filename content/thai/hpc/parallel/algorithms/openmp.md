---
title: OpenMP
---

OpenMP เป็น API สำหรับเขียนโปรแกรมแบบขนานใน C, C++ และ Fortran โดยใช้คำสั่งชี้นำ (directive) เช่น `#pragma omp parallel for` เพื่อให้ลูปทำงานในหลายเธรด

แนวคิดสำคัญคือต้องแบ่งงานอย่างสมดุลและจัดการข้อมูลที่ใช้ร่วมกันอย่างระมัดระวัง โดยเฉพาะเมื่อหลายเธรดอัปเดตตัวแปรเดียวกัน

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [OpenMP](https://en.algorithmica.org/hpc/parallel/algorithms/openmp) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/parallel/algorithms/openmp.md
