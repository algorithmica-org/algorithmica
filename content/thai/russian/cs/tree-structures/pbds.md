---
title: ไลบรารี GNU C++ PBDS
draft: true
---
สำหรับโครงสร้างต่อไปนี้ จำเป็นต้องใช้ไลบรารีดังต่อไปนี้

``` C++
#include <ext/pb_ds/assoc_container.hpp> // Общий файл.
#include <ext/pb_ds/tree_policy.hpp> // Содержит класс tree_order_statistics_node_update
```

และ

``` C++
using namespace __gnu_pbds;
```

บางครั้งเราต้องการให้ เซ็ต ทำงานได้มากกว่าฟังก์ชันพื้นฐาน เช่น เราอาจต้องการสอบถามว่ามีจำนวนใดบ้างที่น้อยกว่าค่าของเรา ซึ่ง `tree` สามารถช่วยในส่วนนี้ได้

รูปแบบของเทมเพลต `tree` เป็นดังนี้:

``` C++
template<
typename Key, // Тип ключа
typename Mapped, // Тип ассоциированных с ключём данных
typename Cmp_Fn = std::less<Key>, // Функтор сравнения, должен соответствовать оператору <
typename Tag = rb_tree_tag, // Метка, обозначающая тип дерева
template<
typename Const_Node_Iterator,
typename Node_Iterator,
typename Cmp_Fn_,
typename Allocator_>
class Node_Update = null_node_update, // Метка обновления вершин
typename Allocator = std::allocator<char> > // Аллокатор
class tree;
```
`Tag` และ `Node_Update` ไม่มีอยู่ใน `map` มาตรฐาน
`Tag` เป็นคลาสที่ใช้ระบุโครงสร้างของต้นไม้ มีอยู่ด้วยกันสามคลาส ได้แก่
`rb_tree_tag`, `splay_tree_tag` และ `ov_tree_tag` ในตอนนี้คุณยังไม่จำเป็นต้องรู้ว่าแต่ละคลาสทำหน้าที่อย่างไร เพราะคลาสที่คุณต้องใช้มีเพียง `rb_tree_tag`

`Node_Update` เป็นคลาสที่ระบุข้อมูลที่เราต้องเก็บไว้ในแต่ละโหนด ในตอนแรกคือ
`null_node_update` ซึ่งเป็นคลาสที่ไม่เก็บข้อมูลใด ๆ เลย แต่ใน C++ ก็มี
`tree_order_statistics_node_update` ซึ่งเก็บข้อมูลเกี่ยวกับลำดับเชิงสถิติ

``` C++
typedef tree<
int,
null_type,
less<int>,
rb_tree_tag,
tree_order_statistics_node_update>
ordered_set;
```

คอนเทนเนอร์นี้มีคุณสมบัติทั้งหมดของเซต และยังมี `find_by_order()` และ
`order_of_key()` เพิ่มเติม ฟังก์ชันแรกคืนค่า iterator ไปยัง
$k$ องค์ประกอบตามอันดับเชิงสถิตินั้น ส่วนฟังก์ชันที่สองแสดงจำนวนองค์ประกอบใน
เซตที่มีค่าน้อยกว่า element ของเราอย่างเคร่งครัด

ที่มา: [Algorithmica ฉบับรัสเซีย](https://github.com/algorithmica-org/algorithmica/blob/master/content/thai/russian/cs/tree-structures/pbds.md) โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้ [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/cs/tree-structures/pbds.md
