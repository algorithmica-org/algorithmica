---
title: Fibers
weight: 3
---

*Fibers* คือเธรดแบบเบาที่ภาษาต่าง ๆ fatta ขึ้นเอง วิธีการทำงานคือพวกมันจะรับงานต่อจากจุดที่หยุดไว้ ภาษาจึงต้องดูแล runtime ของตัวเอง

```go
package main

import (
	"fmt"
	"time"
)

func say(s string) {
	for i := 0; i < 5; i++ {
		time.Sleep(100 * time.Millisecond)
		fmt.Println(s)
	}
}

func main() {
	go say("world")
	say("hello")
}
```

วิธีการทำงานคือภาษาจะดูแลกลุ่มเธรดที่พร้อมรับงานต่อจากจุดที่หยุดไว้ เรียกว่า N:M scheduling

Runtime ลักษณะเดียวกันนี้มีอยู่ในภาษาอื่น เช่น C++ และ Rust

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Fibers](https://en.algorithmica.org/hpc/parallel/concurrency/fibers) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/parallel/concurrency/fibers.md
