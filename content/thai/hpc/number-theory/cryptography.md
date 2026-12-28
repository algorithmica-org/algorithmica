---
title: Cryptography
weight: 7
draft: true
---

บทความนี้เป็น overview ของทุกหัวข้อที่เกี่ยวข้องกับ modern internet-era cryptography

Cryptography (จาก greek *kryptos* “secret” และ *graphein* “to write”) ศึกษาเทคนิคของ secure communication ใน present ของ third parties called adversaries

## Asymmetric Cryptography

Cryptography ส่วนใหญ่ based บน notion ที่บางอย่าง easy ทำในทางหนึ่ง และ very hard ทำใน reverse หนึ่งคือ integer factoring: easy ที่จะ pick สอง large primes $p$ และ $q$ และ multiply พวกมันเพื่อ produce number $n = pq$ แต่ very hard ทำใน reverse

1. Pick สอง primes $p$ และ $q$ และ exponent $e$ coprime กับ $\phi(n) = (p - 1) \cdot (q - 1)$ การ pick small exponents ทำให้ computational sense มากขึ้นแต่ slightly less secure โดยปกติ people don't care และ pick $e = 3$
2. Calculate multiplicative inverse ของ $e$ modulo $\phi(n)$, นั่นคือ $d \cdot e \equiv 1 \pmod \phi(n)$
3. Set $(e, n)$ เป็น public key และ send มันให้ everyone who wants to communicate กับเรา $(d, n)$ เป็น information ที่จำเป็นต้อง decode messages

ตอนนี้ actual encoding คือคำนวณ $c = m^e$ และ decoding คือคำนวณ $c^e = {m^e}^d = m^{ed} = m$

เพื่อคำนวณ $d$ และ restore the message attacker จะต้อง repeat step 2 นั่นคือ restore inverse ของ $e$ คุณต้องใช้ extended Euclid's algorithm แต่คุณต้อง feed ค่า $\phi(n)$ เข้าไป ซึ่ง hard ทำเว้นแต่คุณรู้ factorization ของ $n$

เมื่อ doing actual communication people แรก exchange public keys (ใน any, possibly unsecure way) แล้วใช้มัน encrypt messages

นี่คือสิ่งที่ web browsers ทำเมื่อ establishing connection “https” คุณยังสามารถทำด้วยมือกับ GPG

### Man-in-the-middle

มี issue เมื่อ establishing initial communication ที่ attacker อาจ replace มันและ control the communication

ระหว่าง browser ของคุณและ bank “Hey this is a message from a bank.”

Trust networks เช่น everyone สามารถ trust Google หรือ whoever ทำ device หรือ operating system

## Symmetric Cryptography

Disadvantage ของ RSA คือ hard คำนวณ คุณ really don't want execute 512 modulo-$2^{512}$ multiplications เพื่อ decode แต่ละ 64 bytes ของ video ที่คุณ stream จาก YouTube

Schemes เช่นนี้มีอยู่ แต่ require secure key นี่คือที่ RSA comes in แต่หลังจากนั้นพวกเขา switch ไป AES

confusion and diffusion

Confusion หมายความว่าแต่ละ binary digit (bit) ของ ciphertext ควร depend on หลาย parts ของ key ปกปิด connections ระหว่างสอง

Diffusion หมายความว่า หากเรา change เพียง bit เดียวของ plaintext แล้ว (statistically) half ของ bits ใน ciphertext ควร change และคล้ายกัน หาก change bit เดียวของ ciphertext แล้ว approximately one half ของ plaintext bits ควร change[3] เนื่องจาก bit สามารถมีเพียงสอง states เมื่อพวกมันถูก re-evaluated และเปลี่ยนจาก seemingly random position หนึ่งไปอีก half ของ bits จะเปลี่ยน state

property of confusion ปกปิด relationship ระหว่าง ciphertext และ key idea of diffusion คือปกปิด relationship ระหว่าง ciphertext และ plain text

AES implement ใน hardware

## Perfect Security

Almost all practical cryptography relies on certain assumptions พวกมัน inevitably leak อย่างน้อยบาง information เกี่ยวกับ message

การออกแบบ cryptographic functions มัก relies on hardware implementation efficiency แทนที่จะ math

One-time pads can't be cracked หากมีใครจาก Russia ต้องการสื่อสารกับใครจาก United States พวกเขาส่ง representative พวกเขาส่ง suitcase full of entropy

Relying on not RSA not being feasibly solvable

AES approved by NSA สำหรับใช้กับ 196 และ 256-bit keys มันไม่ได้ 128-bit keys ไม่ secure มันแค่

Quantum computing เป็นหนึ่งในนั้น

[อัลกอริทึมของชอร์](https://en.wikipedia.org/wiki/Shor%27s_algorithm) สามารถแยกตัวประกอบจำนวนในเวลาโพลิโนเมียลบนคอมพิวเตอร์ควอนตัม แต่ ณ ปี 2019 การคำนวณควอนตัมทุกแบบยังง่ายกว่าเมื่อจำลองบนคอมพิวเตอร์ทั่วไป จำนวนที่ใหญ่ที่สุดที่แยกตัวประกอบบนคอมพิวเตอร์ควอนตัมจริงคือ 4,088,459

### RSA

RSA ใช้หลักการ asymmetric cryptography ที่กล่าวถึงข้างต้น แต่ต้องกำหนดพารามิเตอร์อย่างถูกต้องเพื่อให้คีย์สาธารณะและคีย์ส่วนตัวทำงานร่วมกันได้อย่างปลอดภัย ระบบเข้ารหัสจะสร้างจำนวนเฉพาะสองจำนวน $p$ และ $q$ คูณกันเป็น $n=pq$ เลือกเอกซ์โพเนนต์ $e$ ที่เท่ากับ 1 กับฟังก์ชันออยเลอร์ $\varphi(n)$ แล้วคำนวณอินเวอร์สเชิงคูณ $d$ modulo $\varphi(n)$

คีย์สาธารณะคือ $(e,n)$ ส่วนคีย์ส่วนตัวคือ $(d,n)$ ผู้รับสามารถถอดรหัสข้อความได้โดยคำนวณ $m=c^d\bmod n$ เนื่องจาก $ed\equiv1\pmod{\varphi(n)}$ จึงได้ $c^d=m^{ed}=m$ ตามทฤษฎีบทของเฟอร์มาต เมื่อผู้ร้ายไม่ทราบการแยกตัวประกอบของ $n$ การหาค่า $\varphi(n)$ หรืออินเวอร์ส $d$ จึงเป็นเรื่องยากในทางคำนวณ

## Cryptographic protocols

ในบทความนี้เราได้เรียนรู้ว่าเราได้:

* Transfer สอง messages given ที่คุณสามารถมี random information บางอย่างระหว่าง people
* Transfer สอง messages without any common information
* Sign a message verifying its truthfulness
* Performing any action แม้จะ computationally inefficient และ non-private way

หากคุณรู้สึก curious นี่มีอีกไม่กี่สิ่งที่คิดถึง:

* วิธี compare สอง numbers โดยไม่ leak อะไร? เช่น คุณอาจ want compare salaries กับ colleagues โดยไม่ถูก fired
* วิธี shuffle a card deck และเล่นรอบ poker โดยไม่ reveal อะไร?
* Private stable matching หรือ multi-party computations อื่น ๆ?
* Private set intersection?
* วิธีทำให้ทั้งหมด secure เมื่อไม่มี adversary เพียงตัว แต่ 49%?

ยังมีหัวข้ออื่น ๆ อีกมากในด้านการเข้ารหัส เช่น การลงลายมือแบบโฮโมมอร์ฟิก การพิสูจน์ความรู้เป็นศูนย์ และการคำนวณแบบหลายฝ่ายที่ปลอดภัย

Timing information, power consumption, electromagnetic leaks หรือแม้แต่เสียง สามารถ provide extra source of information

## ที่มาและใบอนุญาต
แปลและขยายจากบทความภาษาอังกฤษ “Cryptography” โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้สัญญาอนุญาต CC BY-NC 4.0 — ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/number-theory/cryptography.md

## ภาพประกอบต้นฉบับ

![](../img/aes.png)
