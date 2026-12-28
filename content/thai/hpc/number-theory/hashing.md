---
title: Hashing
weight: 6
draft: true
---

## Hash Functions

ฟังก์ชันแฮชรับออบเจ็กต์ (ข้อความสั้น เอกสาร ภาพ หรือโดยพื้นฐานคือลำดับไบนารีใด ๆ) และแปลงมันเป็นลำดับที่ดูสุ่มและมีความยาวคงที่แบบกำหนดตายตัว

ฟังก์ชันแฮชใด ๆ ควรมีคุณสมบัติดังนี้:

* คำนวณเร็ว — อย่างน้อยในเวลาเชิงเส้น
* มีช่วงค่าจำกัด — เช่น ค่า 64 บิต
* “สุ่มแบบกำหนดตายตัว:” หากรับได้ $n$ ค่าที่ต่างกัน โอกาสชนกันของสองค่าแฮชสุ่มคือ $\frac{1}{n}$ และทำนายได้ยากโดยไม่รู้ฟังก์ชันแฮช

การทดสอบที่ดีอย่างหนึ่งคือ ไม่สามารถสร้างการชนกันได้เร็วกว่า birthday paradox — รากที่สองของช่องแฮช

การประยุกต์ใช้:

* ผลรวมตรวจสอบ
* ตารางแฮชและการจดจำผลลัพธ์
* การแฮชที่คำนึงถึงความใกล้ชิดเชิงพื้นที่

### Cryptographic

SHA-1, MD5

Passwords มี special hash functions ที่มี parameter ที่เกี่ยวข้อง

Salt and pepper, Dictionary attack คุณสามารถ precompute large table of hashes แล้ว join มันกับ large database

### Non-cryptographic

Identity, Polynomial, Chess

MurmurHash, CRC32

### Signatures

ตอนนี้เรารู้เพียงพอที่จะ implement digital signatures

JWT หลักการเดียวกันกับ certificates และ documents อื่น ๆ แทนที่จะ carrying อาจหรืออาจไม่ encrypted

JWT เป็นเทคโนโลยีใหม่ คุณสามารถ store whatever คุณต้องการเกี่ยวกับ user บนอุปกรณ์ของพวกเขา ตอนนี้แทนที่จะไป central database และเช็ค permissions ทุก request คุณยังสามารถ add “valid for 5 more minutes” ลงใน token nobody usually even encrypts มัน วิธีที่ง่ายที่สุดคือ add fixed random string ไปต้น message และคำนวณ hash ของมัน

### Blockchain

Proof-of-work มี smarter blockchains ที่จริง ๆ แล้วทำอะไรที่มีประโยชน์สำหรับ proof of work

## ที่มาและใบอนุญาต
แปลและขยายจากบทความภาษาอังกฤษ “Hashing” โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้สัญญาอนุญาต CC BY-NC 4.0 — ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/number-theory/hashing.md
