---
title: นามธรรมที่ไม่สิ้นเปลืองต้นทุน
weight: 7
draft: true
---

โดยทั่วไปแล้ว นามธรรม (abstraction) นั้นยอดเยี่ยม เมื่อใช้อย่างถูกต้อง จะช่วยลดทั้งจำนวนโค้ดและภาระทางความคิดของโปรแกรมเมอร์

แต่ abstraction มักมีต้นทุนด้านประสิทธิภาพ เมื่อคุณใช้ shared library คุณต้องเสีย cycle เพิ่มเติมในการย้ายข้อมูลเพื่อเรียกใช้ฟังก์ชันของมันอย่างถูกต้อง และเมื่อคุณเรียกใช้ virtual method คุณไม่สามารถทำนายได้อย่างแม่นยำว่าโค้ดใดจะถูก executed ต่อไป และโดยเปรียบเทียบแล้วก็ต้องรับผลจาก branch mispredict

ภาษาอย่าง C++ และ Rust ส่งเสริมแนวคิดเรื่อง *zero-cost* abstraction ที่ไม่มี runtime overhead เพิ่มเติม และสามารถถูกคอมไพเลอร์กำจัดออกไปได้โดยสิ้นเชิง โดยอย่างน้อยก็ในทางหลักการ แต่ในทางปฏิบัติแล้ว ไม่มี abstraction ใดที่ zero-cost อย่างแท้จริง — เทคโนโลยีของคอมไพเลอร์ยังไปไม่ถึงจุดนั้น

**Virtual functions.** รูปแบบหนึ่ง ๆ ของ runtime polymorphism

**Bounds checking.** อย่างไรก็ตาม คอมไพเลอร์มีความสามารถดีในการกำจัดสิ่งเหล่านี้ออก

**โค้ดที่ซับซ้อนโดยทั่วไป.** นี่คือตัวอย่างหนึ่งที่สร้างความรำคาญใจให้ผมเป็นการส่วนตัว นั่นคือ `std::min` จาก C++ standard library ซึ่งทำงานช้ากว่าการหาค่าต่ำสุดด้วยมืออยู่หลายครั้ง สาเหตุคือไม่ได้ implement เพียงแค่ `return (a < b ? a : b)` แต่กลับใช้ variadic initializer lists และ iterators เพื่อความ generic:

```cpp
template<typename _Tp> GLIBCXX14_CONSTEXPR inline _Tp min(initializer_list<_Tp> __l) {
    return *std::min_element(__l.begin(), __l.end());
}
```

โดยปกติแล้วไม่ยากเลยที่จะเขียนโปรแกรมขนาดเล็กใหม่ให้ตรงไปตรงมาและเข้าถึงฮาร์ดแวร์ได้โดยตรงมากขึ้น หากคุณเริ่มตัดชั้นของ abstraction ออก ในที่สุดคอมไพเลอร์ก็จะต้องยอม

ภาษา object-oriented และโดยเฉพาะ functional language มี abstraction แบบนี้ที่ทะลายได้ยากมาก สำหรับเหตุผลนี้ ผู้คนจึงมักนิยมเขียนซอฟต์แวร์ที่สำคัญต่อประสิทธิภาพ (interpreters, runtimes, databases) ในรูปแบบที่ใกล้กับ C มากกว่า เมื่อเทียบกับภาษาระดับสูง

นักเขียนโปรแกรม C/assembly ที่มีหนวดยาวหนา

### Memory

Pointer chasing

```c++
typedef vector< vector<int> > matrix;
matrix a(n, vector<int>(n, 0));

int val = a[i][j];
```

วิธีนี้ช้ากว่าถึงเกือบสองเท่า: ก่อนอื่นคุณต้อง fetch

```c++
int a = new int[n * n];
memset(a, 0, 4 * n* n);

int val = a[i * n + j];
```

หากคุณต้องการ abstraction จริง ๆ คุณก็สามารถเขียน wrapper ได้:

```c++
template<typename T>
struct Matrix {
    int x, y, n, N;
    T* data;
    T* operator[](int i) { return data + (x + i) * N + y; }
};
```

ตัวอย่างเช่น [cache-oblivious transposition](/hpc/external-memory/oblivious) ก็จะเขียนได้แบบนี้:

```c++
Matrix<T> subset(int _x, int _y, int _n) { return {_n, _x, _y, N, data}; }

Matrix<T> transpose() {
    if (n <= 32) {
        for (int i = 0; i < n; i++)
            for (int j = 0; j < i; j++)
                swap((*this)[j][i], (*this)[i][j]);
    } else {
        auto A = subset(x, y, n / 2).transpose();
        auto B = subset(x + n / 2, y, n / 2).transpose();
        auto C = subset(x, y + n / 2, n / 2).transpose();
        auto D = subset(x + n / 2, y + n / 2, n / 2).transpose();
        for (int i = 0; i < n; i++)
            for (int j = 0; j < n; j++)
                swap(B[i][j], C[i][j]);
    }

    return *this;
}
```

ส่วนตัวแล้วฉันชอบเขียนโค้ดระดับต่ำมากกว่า เพราะปรับแต่งประสิทธิภาพได้ง่ายกว่า

มันดูเรียบร้อยกว่าหรือไม่? ฉันไม่คิดอย่างนั้น

## ที่มาของเนื้อหา

ที่มาของเนื้อหา: บทความต้นฉบับภาษาอังกฤษ [Non-Zero-Cost Abstractions](https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/compilation/abstractions.md) — Sergey Slotin / Algorithmica เผยแพร่ภายใต้ [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)
