---
title: Mutual Exclusion
weight: 1
---

Mutual exclusion (mutex) เป็นกลไกที่อนุญาตให้มีเพียงหนึ่งเธรดเข้าถึงส่วนวิกฤตของโค้ดในเวลาเดียวกัน

เมื่อหลายเธรดแก้ไขข้อมูลร่วมกันโดยไม่มีการป้องกัน ผลลัพธ์อาจไม่แน่นอน mutex ช่วยเรียงลำดับการเข้าถึงและป้องกัน race condition แต่การล็อกมากเกินไปอาจทำให้ประสิทธิภาพลดลง

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Mutual Exclusion](https://en.algorithmica.org/hpc/parallel/synchronization/mutex) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/parallel/synchronization/mutex.md
