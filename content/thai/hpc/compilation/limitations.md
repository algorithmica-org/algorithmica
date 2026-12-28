---
title: สิ่งที่คอมไพเลอร์ทำได้และทำไม่ได้
weight: 10
draft: true
---

สรุปบทนี้ด้วยคำแนะนำทั่วไปกันก่อน

การเขียน optimizing compilers เป็นเรื่องยากมาก และรางวัล Turing Award ครั้งล่าสุดตกเป็นของ Alfred Aho และ Jeffrey Ullman สำหรับ[หนังสือความยาว 1,000 หน้า](https://www.amazon.com/Compilers-Principles-Techniques-Tools-2nd/dp/0321486811/ref=pd_sbs_2?pd_rd_w=UZXK6&pf_rd_p=2419a049-62bf-452e-b0d0-ca5b7e35a7b4&pf_rd_r=AR7FPK4XQJD91HGS4PA3&pd_rd_r=2c8dc8d5-d0b8-40f3-b413-dbc23caaff70&pd_rd_wg=HsK5g&pd_rd_i=0321486811&psc=1) ที่พวกเขาเขียนเกี่ยวกับ compilers ซึ่งได้รับการจัดว่าเป็นตำราเรียนระดับ *เบื้องต้น*

GCC มี optimizations อยู่ประมาณ 120 แบบที่รวมอยู่ใน `-O3` และประมาณ 60 แบบในจำนวนนั้นยังมี[หน้า Wikipedia](https://en.wikipedia.org/wiki/Category:Compiler_optimizations) เป็นของตัวเองอีกด้วย ในภาพรวมอย่างกว้างๆ การทำ optimizations เหล่านี้ช่วย cải thiện performance ได้โดย:

- ทำงานได้ดีกับ algorithms พื้นฐาน เช่น register allocation, scheduling, dead code elimination เป็นต้น;
- กำจัด abstractions ที่ไม่จำเป็นได้ดี (inlining functions, eliminating temporary objects เป็นต้น);
- รู้จัก CPU architecture เป็นอย่างดี (แทนที่ divisions ด้วย 2 ด้วย binary shifts, แทนที่ multiply-and-add ด้วย `lea` เมื่อทำได้ และโดยทั่วไปต้องเลือก instructions ที่เหมาะสม);
- รู้จัก "tricks" เป็นจำนวนมาก (เฉพาะ [peephole optimizations](https://en.wikipedia.org/wiki/Peephole_optimization) และ loop transformations) และนำไปใช้ทุกครั้งที่ได้ประโยชน์

เว้นแต่คุณจะสนใจงาน compiler engineering อย่าง *จริงจัง* ฉันจะไม่แนะนำให้คุณไล่ดูราย لیستทั้งหมดและเรียนรู้ optimizations ทุกแบบ แทนที่จะเป็นเช่นนั้น ให้ค่อยๆ สร้างความเข้าใจที่กว้างขึ้นเกี่ยวกับสิ่งที่ compilers สามารถทำได้ Trial and error มักได้ผลดีในจุดนี้: ให้สันนิษฐานว่าสิ่งที่เป็นทั่วไปและเรียบง่ายเพียงพอทุกอย่างถูก implement แล้ว แต่ควรตรวจสอบ assembly output เสมอ เผื่อว่าคุณเข้าใจผิด

โดยทั่วไป เมื่อ optimization ไม่เกิดขึ้น มักเป็นเพราะหนึ่งในสามสาเหตุเหล่านี้:

- คอมไพเลอร์ไม่มีข้อมูลเพียงพอที่จะรู้ว่าการปรับให้เหมาะสมนี้จะเป็นประโยชน์
- การปรับให้เหมาะสมนี้ไม่ได้ถูกต้องเสมอไป: มี input ที่ผลลัพธ์ไม่เป็นไปตาม spec แม้ว่าจะถูกต้องสำหรับทุก input ที่ programmer คาดหวัง
- ยังไม่ได้ implement ในคอมไพเลอร์เช่นกัน ไม่ว่าจะเพราะโดยทั่วไปแล้วทำได้ยากเกินไป มีต้นทุนในการคำนวณสูงเกินไป หรือเกิดขึ้นน้อยมากจนไม่คุ้มกับความพยายาม (เช่น โดยทั่วไปการเขียน library เล็ก ๆ สำหรับอัลกอริทึมเฉพาะอย่างดีกว่าการ hardcode เข้าไปในคอมไพเลอร์)

นอกจากนี้ optimization บางครั้งก็อาจล้มเหลวเพียงเพราะ source code มีความซับซ้อนเกินไป

### รายการตรวจสอบ

แนวทางที่มักถูกต้องในการเพิ่มประสิทธิภาพคือคิดว่า main hot spots ของ implementation ควรเป็นอย่างไรใน assembly เขียน high-level code ให้คล้ายกับสิ่งนั้นมากที่สุด แล้วถามตัวเองซ้ำด้วยคำถามต่อไปนี้จนกว่าจะพอใจกับประสิทธิภาพของโค้ด:

0. คอมไพเลอร์รู้หรือไม่ว่ามันได้รับอนุญาตให้ทำ optimizations เหล่านี้ (`-O3`, `-march=native`, `-ffast-math`)
1. มี edge cases ใดบ้างที่ optimized version จะทำงานไม่ถูกต้อง? (ใช้ `__restrict__` และ `const` keywords ลองใช้ `assume` trick)
2. มีชุดข้อมูลในโลกแห่งความเป็นจริงใดบ้างที่ optimization อาจไม่เป็นประโยชน์? (hints, pragmas, PGO)
3. มีอย่างน้อย 1000 ที่อื่นอีกหรือไม่ที่ optimization นี้สมเหตุสมผล? (remove abstractions และ implement เอง เพิ่ม feature request สำหรับ GCC และ Clang)

ในกรณีส่วนใหญ่ อย่างน้อยหนึ่งคำตอบจะเป็น “no” และคุณจะรู้ว่าต้องทำอะไร

## ที่มาของเนื้อหา

ที่มาของเนื้อหา: บทความต้นฉบับภาษาอังกฤษ [What Compilers Can and Can't Do](https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/compilation/limitations.md) — Sergey Slotin / Algorithmica เผยแพร่ภายใต้ [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)
