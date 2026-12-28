---
title: List Ranking
weight: 5
---

ในส่วนนี้ เราจะ apply [external sorting](../external-memory/sorting) และ [joining](../external-memory/sorting#joining) เพื่อ solve ปัญหาที่ seems useless บน surface แต่จริง ๆ แล้วเป็น key primitive ใช้ใน large number ของ external memory และ parallel algorithms

**ปัญหา.** ให้ singly-linked list คำนวณ *rank* ของแต่ละ element ซึ่งเท่ากับระยะห่างจาก *last* element

ปัญหานี้สามารถ solve trivially ใน RAM model: คุณแค่ traverse entire list ด้วย counter แต่ pointer jumping นี้ยังคงไม่ work ดีใน external memory setting เพราะ list nodes ถูกเก็บ arbitrarily และใน worst case การอ่านแต่ละ new node อาจ require reading new block

### Algorithm

พิจารณา slightly more general version ของปัญหา ตอนนี้แต่ละ element มี *weight* $w_i$ และสำหรับแต่ละ element เราต้องคำนวณ sum ของ weights ของ elements ทั้งหมดที่ preceding มัน แทนที่จะแค่ rank ของมัน เพื่อ solve initial problem เราแค่ set all weights เท่ากับ 1

main idea ของอัลกอริทึมคือ remove some fraction ของ elements solve ปัญหาอย่าง recursive แล้วใช้ weight-ranks เหล่านี้เพื่อ reconstruct answer สำหรับ initial problem — ซึ่งเป็น tricky part

พิจารณาบาง three consecutive elements $x$, $y$ และ $z$ สมมติว่าเร deleted $y$ และ solve ปัญหาสำหรับ remaining list ซึ่งรวม $x$ และ $z$ และตอนนี้เร need restore answer สำหรับ original triplet Weight ของ $x$ จะ correct อย่างที่เป็น แต่เราต้อง calculate answer สำหรับ $y$ และ adjust มันสำหรับ $z$ นั่นคือ:

- $w_y' = w_y + w_x$
- $w_z' = w_z + w_y + w_x$

ตอนนี้เรแค่ต้อง delete สมมติ first element solve ปัญหาอย่าง recursive และ recalculate weights สำหรับ original array แต่น่าเสียดาย มันจะ work ใน quadratic time เพราะเพื่อ make update เราต้องรู้ where ขั้น neighbors ของมันอยู่ และเนื่องจากเราไม่สามารถ hold entire array ใน memory เราจะต้อง scan มันทุกครั้ง

ดังนั้น ในแต่ละ step เร want remove as many elements เป็นไปได้ แต่เรยังมี constraint: เรไม่สามารถ remove สอง consecutive elements เพราะจากนั้น merging results จะไม่ simple

ideally เร want split list ของเราเป็น even และ odd elements แต่การทำเช่นนี้ไม่ simpler กว่าปัญหาเริ่มต้น หนึ่ง workaround คือเลือก elements แบบสุ่ม: toss a coin สำหรับแต่ละ element จากนั้น remove all “heads” หลังจาก “tail” ไม่มีสอง consecutive elements จะถูกเลือกเสมอ และโดยเฉลี่ยเรกำจัด ¼ ของ current list arithmetic complexity ของ solution นี้ยังคง linear เพราะ

$$
T(N) = T\left(\frac{3}{4} N\right) = O(N)
$$

ส่วนเดียวที่ tricky ที่นี่คือ how จะ implement merge step ใน external memory เพื่อทำอย่าง efficient เราต้อง maintain list ของเราใน form ต่อไปนี้:

- List ของ tuples $(i, j)$ ที่บ่งบอกว่า element $j$ follows หลัง element $i$
- List ของ tuples $(i, w_i)$ ที่บ่งบอกว่า element $i$ currently มี weight $w_i$
- A list of deleted elements

ตอนนี้ เพื่อ restore answer หลัง randomly deleting บาง elements และ solve smaller problem อย่าง recursive เราต้อง iterate ผ่าน lists ทั้งหมดด้วย three pointers มองหา deleted elements และสำหรับแต่ละ element เหล่านั้น เรจะ write $(j, w_i)$ ไป separate table ซึ่งจะบ่งบอกว่า ก่อน recursive step เรต้อง add $w_i$ ไป $j$ เรสามารถ join new table นี้กับ initial weights เพิ่ม these additional weights ไปพวกมัน

หลังจาก coming back จาก recursion เรต้อง update weights สำหรับ deleted elements ซึ่งเราสามารถทำด้วยเทคนิคเดียวกัน โดยวนผ่าน reversed connections แทน direct ones

I/O complexity ของอัลกอริทึมนี้กับ therefore จะเหมือน joining นั่นคือ $SORT(N) = O\left(\frac{N}{B} \log_{\frac{M}{B}} \frac{N}{M} \right)$

### Applications

List ranking เป็น especially useful ใน graph algorithms

สำหรับตัวอย่าง เราสามารถได้ Euler tour ของ tree ใน external memory โดย constructing linked list จาก tree ที่ correspond กับ Euler tour ของมัน แล้ว apply list ranking algorithm — ranks ของแต่ละ node จะเหมือน index $tin_v$ ของมันใน Euler tour เพื่อ construct list นี้ เราต้อง:

- split butละ undirected edge เป็นสอง directed ones;
- duplicate parent node สำหรับแต่ละ up-edge (เพราะ list nodes สามารถมีเพียงหนึ่ง incoming edge แต่เร visit บาง vertices หลายครั้ง);
- route แต่ละ node เหล่านี้ไป “next sibling” หากมันมี หรือ otherwise ไป parent ของมันเอง;
- และในที่สุด break resulting cycle ที่ root

general technique นี้เรียกว่า *tree contraction* และ serves เป็น basis สำหรับ large number ของ tree algorithms

same approach สามารถ apply กับ parallel algorithms และเรจะ cover ตัวนั้นมากลึกขึ้นใน part II

## ที่มาและใบอนุญาต
แปลจากบทความภาษาอังกฤษ “List Ranking” โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้สัญญาอนุญาต CC BY-NC 4.0 — ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/external-memory/list-ranking.md

## ภาพประกอบต้นฉบับ

![](../img/list-ranking.png)
