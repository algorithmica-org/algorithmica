---
title: การกระโดดแบบอ้อม
weight: 4
---

ระหว่างการประกอบโปรแกรม ป้ายกำกับทั้งหมดจะถูกแปลงเป็นที่อยู่ (ค่าสัมบูรณ์หรือค่าเทียบ) จากนั้นจึงถูกเข้ารหัสลงในคำสั่งกระโดด

คุณยังสามารถกระโดดโดยใช้ค่าที่ไม่ใช่ค่าคงที่ซึ่งเก็บอยู่ในรีจิสเตอร์ได้ด้วย ซึ่งเรียกว่า *computed jump*:

```nasm
jmp rax
```

สิ่งนี้มีการประยุกต์ใช้ที่น่าสนใจหลายประการที่เกี่ยวข้องกับ dynamic languages และการสร้าง control flow ที่ซับซ้อนยิ่งขึ้น

### การแยกสาขาหลายทาง

หากคุณลืมไปแล้วว่า `switch` statement ทำงานอย่างไร นี่คือส่วนของโค้ดขนาดเล็กสำหรับคำนวณค่า GPA ตามระบบการให้เกรดแบบอเมริกัน:

```cpp
switch (grade) {
    case 'A':
        return 4.0;
        break;
    case 'B':
        return 3.0;
        break;
    case 'C':
        return 2.0;
        break;
    case 'D':
        return 1.0;
        break;
    case 'E':
    case 'F':
        return 0.0;
        break;
    default:
        return NAN;
}
```

ผมจำไม่ได้เลยว่าครั้งล่าสุดที่ใช้ switch ในบริบทที่ไม่ใช่ด้านการศึกษาเป็นเมื่อไหร่ โดยทั่วไป switch statement เทียบเท่ากับลำดับของ "if, else if, else if, else if…" และอื่น ๆ และด้วยเหตุนี้ ภาษาจำนวนมากจึงไม่มี statement ลักษณะนี้เลย อย่างไรก็ตาม โครงสร้าง control flow ลักษณะนี้มีความสำคัญสำหรับการสร้าง parsers, interpreters และ state machines อื่น ๆ ซึ่งมักประกอบด้วย `while (true)` loop เพียงหนึ่ง loop และ `switch (state)` statement ภายใน loop นั้น

เมื่อเราสามารถควบคุมช่วงของค่าที่ตัวแปรรับได้ เราสามารถใช้เทคนิคต่อไปนี้ร่วมกับ computed jumps แทนที่จะสร้างเงื่อนไขกระโดด $n$ ครั้ง เราสามารถสร้าง *branch table* ที่เก็บพอยน์เตอร์หรือออฟเซ็ตไปยังตำแหน่งที่อาจกระโดดไป แล้วเพียงแค่ใช้ตัวแปร `state` ซึ่งมีค่าอยู่ในช่วง $[0, n)$ เป็นดัชนี

คอมไพเลอร์ใช้เทคนิคนี้เมื่อค่าต่าง ๆ ถูกจัดเรียงอยู่ใกล้กันอย่างหนาแน่น (ไม่จำเป็นต้องเรียงต่อกันทีละค่าตรง ๆ แต่การมีช่องว่างในตารางก็ยังมีความคุ้มค่า) และยังสามารถ implement แบบชัดเจนได้ด้วย *computed goto*:

```cpp
void weather_in_russia(int season) {
    static const void* table[] = {&&winter, &&spring, &&summer, &&fall};
    goto *table[season];

    winter:
        printf("Freezing\n");
        return;
    spring:
        printf("Dirty\n");
        return;
    summer:
        printf("Dry\n");
        return;
    fall:
        printf("Windy\n");
        return;
}
```

โค้ดที่ใช้ switch ไม่ได้ทำให้คอมไพเลอร์เพิ่มประสิทธิภาพได้ง่ายเสมอไป ดังนั้นในบริบทของ state machines จึงมักใช้คำสั่ง `goto` โดยตรงเลย ส่วนที่เกี่ยวข้องกับ I/O ของ `glibc` ก็มีตัวอย่างมากมาย

### การกระจายแบบไดนามิก

indirect branching ก็มีบทบาทสำคัญในการนำ runtime polymorphism ไปใช้งานเช่นกัน

พิจารณาตัวอย่างคลาสสิกเมื่อเรามี abstract class `Animal` ที่มีเม็ททอดเสมือน `.speak()` และมีการนำไปใช้งานแบบ concrete สองแบบ: `Dog` ที่เห่า และ `Cat` ที่ส่งเสียงเมี้ยว:

```cpp
struct Animal {
    virtual void speak() { printf("<abstract animal sound>\n");}
};

struct Dog {
    void speak() override { printf("Bark\n"); }
};

struct Cat {
    void speak() override { printf("Meow\n"); }
};
```

เราต้องการสร้าง animal ขึ้นมา แล้วเรียกเม็ททอด `.speak()` ของมันโดยไม่รู้ชนิดของมันล่วงหน้า โดยควรจะเรียกใช้ implementation ที่ถูกต้องในทางใดทางหนึ่ง:

```c++
Dog sparkles;
Cat mittens;

Animal *catdog = (rand() & 1) ? &sparkles : &mittens;
catdog->speak();
```

มีหลายวิธีในการนำพฤติกรรมนี้ไปใช้งาน แต่ C++ ใช้ *virtual method table* ในการทำเช่นนั้น

สำหรับ implementation แบบ concrete ของ `Animal` ทั้งหมด คอมไพเลอร์จะเพิ่ม padding ให้เม็ททอดทั้งหมด (นั่นคือ sequence ของคำสั่ง) เพื่อให้มีความยาวเท่ากันพอดีสำหรับทุกคลาส (โดยแทรก [filler instructions](../layout) หลัง `ret`) แล้วเขียนเรียงกันไปตามลำดับใน instruction memory จากนั้นจะเพิ่มฟิลด์ *run-time type information* ให้กับโครงสร้าง (นั่นคือเพิ่มให้กับทุก instance ของมัน) ซึ่งในทางปฏิบัติคือ offset ใน memory region ที่ชี้ไปยัง implementation ที่ถูกต้องของเม็ททอดเสมือนของคลาส

ด้วยการเรียก virtual method ช่อง offset field จะถูกดึงจาก instance ของโครงสร้าง จากนั้นจึงมีการเรียกฟังก์ชันแบบปกติด้วยค่านั้น โดยอาศัยข้อเท็จจริงที่ว่า methods และฟิลด์อื่นๆ ของคลาสที่สืบทอดทุกคลาสมี offset เดียวกันอย่างแน่นอน.

แน่นอนว่า สิ่งนี้เพิ่มภาระการประมวลผลบางส่วน:

- คุณอาจต้องใช้เวลาเพิ่มอีกประมาณ 15 cycles เนื่องจากต้องล้างไปป์ไลน์ด้วยเหตุผลเดียวกับ [branch misprediction](/hpc/pipelining).
- คอมไพเลอร์อาจไม่สามารถ inline การเรียกฟังก์ชันนั้นได้ด้วยตัวมันเอง.
- ขนาดของคลาสเพิ่มขึ้นประมาณหนึ่งหรือสองไบต์ (ขึ้นอยู่กับ implementation).
- ขนาดของไฟล์ไบนารีเองก็เพิ่มขึ้นเล็กน้อย.

ด้วยเหตุผลเหล่านี้ runtime polymorphism จึงมักถูกหลีกเลี่ยงในแอปพลิเคชันที่ต้องการประสิทธิภาพสูง.

## ที่มาของเนื้อหา

ที่มาของเนื้อหา: บทความต้นฉบับภาษาอังกฤษ [Indirect Branching](https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/architecture/indirect.md) — Sergey Slotin / Algorithmica เผยแพร่ภายใต้ [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)
