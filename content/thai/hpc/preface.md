---
title: Preface
weight: -1
ignoreIndexing: true
draft: true
---

มีตำราวิทยาการคอมพิวเตอร์ที่มีอิทธิพลสองเล่ม เล่มหนึ่งเขียนเมื่อ 30 ปีก่อน และอีกเล่มเมื่อ 50 ปีก่อน คอมพิวเตอร์ในขณะนั้นแตกต่างจากปัจจุบันมาก

หนังสือเล่มนี้กล่าวถึงฮาร์ดแวร์จำนวนมาก ฉันเป็น software developer ที่ไม่มีการฝึกอบรมด้านฮาร์ดแวร์อย่างเป็นทางการ ดังนั้นในบางโอกาสฉันอาจ misleading หรือผิด สิ่งทั้งหมดที่ฉันพยายามทำคือช่วยให้คุณสร้าง mental model ที่มีประโยชน์

## Prerequisites

กลุ่มเป้าหมายคือทุกคนตั้งแต่ performance engineers และผู้วิจัยอัลกอริทึมเชิงปฏิบัติ ไปจนถึงนักศึกษาวิทยาการคอมพิวเตอร์ระดับปริญญาตรีที่เพิ่งเรียน advanced algorithms course จบ และต้องการเรียนรู้วิธีปฏิบัติเพิ่มเติมในการเร่งโปรแกรมมากกว่าการเปลี่ยนจาก $O(n \log n)$ เป็น $O(n \log \log n)$

### How to Read This Book

มี forward references จำนวนมากที่ฉันกำจัดไม่ได้

ให้อ่านบางส่วนของบท SIMD และ memory ก่อน

บทที่ 1 เป็นการอ่านแบบ "why you should care"

บทที่ 2 เป็นการแนะนำ computer architectures จากมุมมองประสิทธิภาพ มีโอกาสสูงที่คุณจะเคยรู้จาก college course แล้ว แต่ฉันยังแนะนำให้อ่านเพื่อเข้า context เพราะเราจะกล่าวถึง assembly-level optimization techniques ที่นั่น

บทที่ 3 คือจุดที่ experienced programmers ควรเริ่ม

บทที่ 4 กล่าวถึง compilation โดยใช้ C++ และ GCC/Clang เป็นตัวอย่าง บทที่ 5 กล่าวถึง language-agnostic profiling methods คุณอิสระที่จะข้ามทั้งสองบท

บทที่ 6 กล่าวถึง arithmetic และบทที่ 7 กล่าวถึง modular arithmetic และ applications ของมัน พวกเขายังทำหน้าที่เป็น reference สำหรับอัลกอริทึมใน case studies ด้วย

บทที่ 8 แนะนำ external memory model และวิธีทำงานของ memory system บทที่ 9 FOLLOW กับ experimental studies ของวิธีที่มันสามารถส่งผลต่อประสิทธิภาพ

บทที่ 10 กล่าวถึง SIMD programming ซึ่งเป็นส่วนสำคัญมาก มันไม่ * intertwined* กับบทก่อนหน้าเท่าใด และหากคุณรู้สึกสบาย ฉันแนะนำให้เริ่มอ่านจากบทนี้เพราะมันจะสอน powerful techniques ให้คุณทันที

บทที่ 11-12 มี case studies ของ complex algorithms Performance engineering เป็น practical field ดังนั้นคุณควรเรียนจาก examples หลัก

ห้าบทแรกสร้างความเข้าใจทั่วไปเกี่ยวกับประสิทธิภาพ

บทที่ 6-10 ลงลึก features สมัยใหม่มากขึ้น Arithmetic, number theory (techniques ที่เกี่ยวข้องนอกเหนือจากนั้นด้วย) บางส่วนเป็น theoretic แล้วนำไปใช้ในทางปฏิบัติ

บทที่ 11 และ 12 มี case studies ของ complex algorithms และ data structures นี่คือส่วนที่เป็น scientifically novel ของหนังสือ

## Scope

ในส่วนแรก เราส่วนใหญ่สนใจ single-core CPU programming

## Acknowledgements

Illustrations จำนวนมากถูกยืมจากที่อื่นบนอินเทอร์เน็ต พวกมันมีไว้เป็น temporary placeholders

## How to Support

All materials ถูก host บน GitHub โดยมี code ใน [ Separate repository](https://github.com/sslotin/scmm-code) นี่ไม่ใช่ collaborative project แต่ contributions และ feedback ทุกอย่างยินดีต้อนรับ

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Preface](https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/preface.md) — Sergey Slotin / Algorithmica, CC BY-NC 4.0
