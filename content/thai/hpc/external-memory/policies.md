---
title: Eviction Policies
weight: 6
---

คุณสามารถ control I/O operations ของ program ของคุณ manually แต่ most of the time people แค่ rely บน automatic bufferization และ caching ไม่ว่าเพราะ laziness หรือเพราะ computing environment limitations

แต่ automatic caching ก็มี challenges ของตัวเอง เมื่อ program run out of working memory เพื่อ store intermediate data ของมัน มันต้องการกำจัดหนึ่ง block เพื่อทำ space สำหรับใหม่หนึ่ง A concrete rule สำหรับ deciding ว่า data ไหนควร retain ใน cache ในกรณี conflicts เรียกว่า *eviction policy*

rule นี้ อาจ arbitrary แต่มีไม่กี่ popular choices:

- First in first out (FIFO): simply evict earliest added block โดยไม่มี regard ว่า accessed บ่อยแค่ไหนก่อน (same way as FIFO queue)
- Least recently used (LRU): evict block ที่ไม่ถูก accessed นานที่สุด
- Last in first out (LIFO) และ most recently used (MRU): opposite ของสองก่อนหน้านี้ มัน seems harmful ที่จะ delete hottest blocks แต่มี scenarios ที่ policies เหล่านี้ optimal เช่น repeatedly looping รอบ file ใน cycle
- Least-frequently used (LFU): counts ว่าแต่ละ block ถูก request บ่อยแค่ไหนและ discards หนึ่งที่ใช้น้อยที่สุด Some variations ยัง account สำหรับ changing access patterns ผ่านเวลา เช่น การใช้ time window เพื่อพิจารณาเฉพาะ last $n$ accesses หรือใช้ exponential averaging เพื่อให้ recent accesses more weight
- Random replacement (RR): discard block แบบสุ่ม ข้อดีคือ มันไม่ต้อง maintain data structures กับ block information ใด ๆ

มี natural trade-off ระหว่าง accuracy ของ eviction policies และ additional overhead เนื่องจาก complexity ของ implementations ของพวกมัน สำหรับ CPU cache คุณต้อง simple policy ที่ง่าย implement ใน hardware ด้วย next-to-zero latency ในขณะที่ใน more slow-paced และ plannable settings เช่น Netflix deciding ว่า data centers ไหนจะเก็บ movies ของพวกเขา หรือ Google Drive optimizing ว่า user data จะเก็บที่ไหน มันสมเหตุสมผลที่ใช้ more complex policies อาจ involving บาง machine learning เพื่อ predict ว่า data จะ accessed เมื่อไหร่

### Optimal Caching

นอกจาก aforementioned strategies ยังมี theoretical *optimal policy* ซึ่ง denote เป็น $OPT$ หรือ $MIN$ ซึ่ง determines สำหรับ given sequence ของ queries ว่า blocks ไหนควร retain เพื่อ minimize total number ของ cache misses

decisions เหล่านี้สามารถทำด้วย simple greedy approach เรียกว่า *Bélády algorithm*: เราแค่ keep *latest-to-be-used* block และสามารถแสดงโดย contradiction ว่าการทำเช่นนี้ always หนึ่งใน optimal solutions ข้อเสียของวิธีนี้คือ คุณต้องมี queries เหล่านี้ล่วงหน้าหรือ somehow สามารถ predict future

good thing คือ ใน terms ของ asymptotic complexity มัน really ไม่ต้องสำคัญว่า method เฉพาะไหนใช้ [Sleator & Tarjan ได้แสดง](https://www.cs.cmu.edu/~sleator/papers/amortized-efficiency.pdf) ว่าใน most cases performance ของ popular policies เช่น $LRU$ แตกต่างจาก $OPT$ เพียง constant factor

**ทฤษฎีบท.** ให้ $LRU_M$ และ $OPT_M$ denote จำนวน blocks ที่ computer ที่มี $M$ internal memory จะต้อง access ขณะ executing อัลกอริทึมเดียวกัน โดยใช้ least recently used cache replacement policy และ theoretical minimum ตามลำดับ แล้ว:

$$
LRU_M \leq 2 \cdot OPT_{M/2}
$$

main idea ของ proof คือพิจารณา worst case scenario สำหรับ LRU มันจะ repeating series ของ $\frac{M}{B}$ distinct blocks: แต่ละ block เป็น new และดังนั้น LRU มี 100% cache misses ในขณะที่ $OPT_{M/2}$ สามารถ cache ครึ่งหนึ่งของพวกมัน (แต่ไม่ more เพราะมันมีเพียง half memory) ดังนั้น $LRU_M$ ต้อง fetch double จำนวน blocks ที่ $OPT_{M/2}$ does ซึ่ง basically สิ่งที่ inequality express และ anything better สำหรับ LRU จะ only weaken มัน

นี่เป็น very relieving result มันหมายความว่า อย่างน้อยใน terms ของ asymptotic I/O complexity คุณแค่ assume ว่า eviction policy เป็น either LRU หรือ OPT — แล้วแต่สิ่งที่ easy สำหรับคุณ — do complexity analysis กับมัน และ result ที่คุณได้โดยปกติ transfer ไปทุก other reasonable cache replacement policy

### Implementing Caching

นี่ไม่ always trivial task ที่จะ find right block to evict ใน reasonable time ในขณะที่ CPU caches implement ใน hardware (usually เป็น some variation ของ LRU) higher-level eviction policies ต้อง rely บน software เพื่อ store certain statistics เกี่ยวกับ blocks และ maintain data structures บนพวกมันเพื่อ speed up process

ให้เราคิดเกี่ยวกับสิ่งที่เราต้องการ implement LRU cache สมมติเรากำลังเก็บ moderately large objects — กล่าวคือเราต้อง develop cache สำหรับ database มีทั้ง requests และ replies เป็น medium-sized strings ในบาง SQL dialect ดังนั้น overhead ของ structure ของเราน้อยแต่ non-negligible

แรกสุด เราต้องการ hash table เพื่อ find data เอง เนื่องจากเรากำลังทำงานกับ large variable-length strings มันสมเหตุสมผลที่จะใช้ hash ของ query เป็น key และ pointer ไป heap-allocated result string เป็น value

เพื่อ implement LRU logic simplest approach จะ create queue ที่เร put current time และ IDs/keys ของ objects เมื่อเร access พวกมัน และยัง store ว่าแต่ละ object ถูก accessed ล่าสุดเมื่อไหร่ (ไม่จำเป็นต้องเป็น timestamp — any increasing counter จะ suffice)

ตอนนี้ เมื่อเร need free up space เราสามารถ find least recently used object โดย popping elements จาก front ของ queue เราไม่สามารถ just delete พวกมัน เพราะอาจเป็นพวกมันถูก accessed อีกครั้งตั้งแต่ record ของพวกมัน added ไป queue ดังนั้นเราต้องตรวจว่าตอนที่พวกมัน put ใน queue matches ตอนที่พวกมันถูก accessed ล่าสุด และเฉพาะแล้ว free up memory

ความ issue เดียวที่เหลือที่นี่คือเร add entry ไป queue ทุกครั้งที่ block ถูก accessed และเพียง remove entries เมื่อเร have cache miss และ start popping พวกมันออกจาก front จนกว่า match สิ่งนี้ may lead ไป queue overflowing และเพื่อ mitigate มัน แทนที่จะ add entry และ forget เกี่ยวกับมัน เราสามารถ move มันไป end ของ queue บน cache hit ทันที

เพื่อ support สิ่งนี้ เราต้อง implement queue ผ่าน doubly-linked list และ store pointer ไป block's node ใน queue ใน hash table แล้ว เมื่อเร have cache hit เร follow pointer และ remove node จาก linked list ใน constant time และ add newer node ไป end ของ queue ด้วยวิธีนี้ ณ เวลาใดก็ตาม จะมีเพียงจำนวน nodes ใน queue เท่ากับ objects ที่เร have และ memory overhead จะ guaranteed constant per cache entry

เป็นแบบฝึกหัด ลองคิดเกี่ยวกับ ways เพื่อ implement other caching strategies

## ที่มาและใบอนุญาต
แปลจากบทความภาษาอังกฤษ “Eviction Policies” โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้สัญญาอนุญาต CC BY-NC 4.0 — ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/external-memory/policies.md

## ภาพประกอบต้นฉบับ

![](../img/opt.png)
