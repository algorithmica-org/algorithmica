---
title: Probabilistic Filters
weight: 10
draft: true
---

Bloom filter มีพฤติกรรมตรงข้ามกับ cache:

- Bloom filter: miss == แน่นอนว่าไม่มี, hit == น่าจะมี
- cache: miss == น่าจะไม่มี, hit == แน่นอนว่ามี

Bloom filter เก็บเฉพาะลายนิ้วมือของสมาชิกโดยใช้หลาย hash function และบิตใน bitmap เมื่อค้นค่า $x$ เราจะตรวจบิตหลายตำแหน่ง หากมีบิตใดเป็นศูนย์ ตอบได้ทันทีว่า *ไม่มี* $x$ แต่หากบิตทั้งหมดเป็นหนึ่ง ค่าอาจเป็น true positive ดังนั้นจึงไม่มี false negative

หลังใส่ค่า $n$ รายการลงในตัวกรองที่มี $m$ บิตและ $k$ hash function โอกาสของ false positive โดยประมาณคือ

$$
\left(1-e^{-kn/m}\right)^k.
$$

สามารถลดโอกาสนี้ได้ด้วยการเพิ่ม $m$ หรือ $k$ แต่ต้องแลกกับหน่วยความจำและเวลาในการคำนวณ hash Counting Bloom filter เก็บตัวนับแทนบิตเพื่อรองรับการลบ ส่วน Quotient filter และ Cuckoo filter พยายามลดหน่วยความจำหรือเพิ่มความเร็วในการค้นหา

## ที่มาและใบอนุญาต
แปลและขยายจากบทความภาษาอังกฤษ “Probabilistic Filters” โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้สัญญาอนุญาต CC BY-NC 4.0 — ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/data-structures/filters.md
