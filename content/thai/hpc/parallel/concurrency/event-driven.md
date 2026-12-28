---
title: Event-driven Concurrency
weight: 4
---

คุณอาจเคยเห็นแนวคิดนี้ใน JavaScript ภาษadaan มี event loop ที่ทำงานอย่างต่อเนื่อง พวกเขาใช้เธรดเดียว เพราะทุกการดำเนินการที่บล็อกส่วนใหญ่เป็นการทำ I/O

```js
var callback = function() {
    console.log("Button clicked")
}

document.getElementById('someButton').addEventListener("click", callback)
```

สภาพแวดล้อมแบบ Event-driven มักเป็นแบบเธรดเดียว และบรรลุ multi-threading ด้วยการ “แบ่งส่วน” คำขอ

## Actor Model

แนวทางที่ทั่วไปกว่าถูกเรียกว่า *actor model*

โมเดลนี้เป็นที่นิยมมากในโลก JVM

```scala
import akka.actor.Actor
import akka.actor.ActorSystem
import akka.actor.Props

class HelloActor extends Actor {
  def receive = {
    case "hello" => println("hello back at you")
    case _       => println("huh?")
  }
}

object Main extends App {
  val system = ActorSystem("HelloSystem")
  // default Actor constructor
  val helloActor = system.actorOf(Props[HelloActor], name = "helloactor")
  helloActor ! "hello"
  helloActor ! "buenos dias"
}
```

ข้อได้เปรียบที่สำคัญมากอย่างหนึ่งของการใช้ message broker คือคุณสามารถแยกการสื่อสารออกจากกัน และย้าย actor ไปยังเครือข่ายโหนดอื่น ทำให้การประมวลผลแบบกระจายเป็นไปได้

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Event-driven Concurrency](https://en.algorithmica.org/hpc/parallel/concurrency/event-driven) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/parallel/concurrency/event-driven.md
