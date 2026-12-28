---
title: Montgomery Multiplication
weight: 4
published: true
---

ไม่แปลกใจที่ส่วนใหญ่ของการคำนวณใน [modular arithmetic](../number-theory/modular) มักใช้ไปกับการคำนวณ modulo operation ซึ่งช้าเท่ากับ [general integer division](/hpc/arithmetic/division/) และมักใช้เวลา 15–20 cycles ขึ้นกับขนาดของ operand

วิธีที่ดีที่สุดในการจัดการเรื่องรบกวนนี้คือหลีกเลี่ยง modulo operation altogether โดยเลื่อนหรือแทนที่ด้วย [predication](/hpc/pipelining/branchless) ซึ่งทำได้ เช่น เมื่อคำนวณ modular sums:

```cpp
const int M = 1e9 + 7;

// input: array of n integers in the [0, M) range
// output: sum modulo M
int slow_sum(int *a, int n) {
    int s = 0;
    for (int i = 0; i < n; i++)
        s = (s + a[i]) % M;
    return s;
}

int fast_sum(int *a, int n) {
    int s = 0;
    for (int i = 0; i < n; i++) {
        s += a[i]; // s < 2 * M
        s = (s >= M ? s - M : s); // will be replaced with cmov
    }
    return s;
}

int faster_sum(int *a, int n) {
    long long s = 0; // 64-bit integer to handle overflow
    for (int i = 0; i < n; i++)
        s += a[i]; // will be vectorized
    return s % M;
}
```

อย่างไรก็ตาม บางครั้งมีเพียง chain ของ modular multiplications และไม่มีทางดีที่จะหลีกเลี่ยงการคำนวณ remainder ของการหาร นอกจาก [integer division tricks](../arithmetic/division/) ที่ต้องการ constant modulo และ precomputation บางอย่าง

แต่มีอีกเทคนิคหนึ่งที่ออกแบบมาเฉพาะสำหรับ modular arithmetic เรียกว่า *Montgomery multiplication*

### Montgomery Space

Montgomery multiplication ทำงานโดยแปลง multipliers เข้าสู่ *Montgomery space* ก่อน ซึ่งการคูณ modular ทำได้ถูกกว่า แล้วแปลงกลับเมื่อต้องการค่าจริง ต่างจาก general integer division methods Montgomery multiplication ไม่ efficient สำหรับการทำ modular reduction เพียงครั้งเดียว และจะคุ้มค่าเมื่อมี chain ของการดำเนินการ modular

space นิยามโดย modulo $n$ และ positive integer $r \ge n$ ที่ coprime กับ $n$ อัลกอริทึมเกี่ยวข้องกับ modulo และ division by $r$ ดังนั้นในทางปฏิบัติ $r$ มักเลือกเป็น $2^{32}$ หรือ $2^{64}$ เพื่อให้ operations เหล่านี้ทำด้วย right-shift และ bitwise AND

**คำนิยาม.** *representative* $\bar x$ ของจำนวน $x$ ใน Montgomery space นิยามเป็น

$$
\bar{x} = x \cdot r \bmod n
$$

การคำนวณ transformation นี้เกี่ยวข้องกับ multiplication และ modulo — operation แพงที่เราต้องการ optimize ออกไปตั้งแต่แรก นั่นคือเหตุผลว่าเราจะใช้วิธีนี้เฉพาะเมื่อ overhead ของการแปลง numbers ไปและกลับจาก Montgomery space คุ้มค่า และไม่ใช้กับ general modular multiplication

ภายใน Montgomery space addition, subtraction และ equality checks ทำตามปกติ:

$$
x \cdot r + y \cdot r \equiv (x + y) \cdot r \bmod n
$$

อย่างไรก็ตาม สิ่งนี้ไม่เป็นจริงสำหรับ multiplication สมมติ multiplication ใน Montgomery space เป็น $*$ และ “normal” multiplication เป็น $\cdot$ เราคาดว่าผลลัพธ์จะเป็น:

$$
\bar{x} * \bar{y} = \overline{x \cdot y} = (x \cdot y) \cdot r \bmod n
$$

แต่ normal multiplication ใน Montgomery space ให้:

$$
\bar{x} \cdot \bar{y} = (x \cdot y) \cdot r \cdot r \bmod n
$$

ดังนั้น multiplication ใน Montgomery space นิยามเป็น

$$
\bar{x} * \bar{y} = \bar{x} \cdot \bar{y} \cdot r^{-1} \bmod n
$$

ซึ่งหมายความว่า หลังจากคูณสอง numbers ใน Montgomery space ปกติแล้ว เราต้อง *reduce* ผลลัพธ์โดยการคูณด้วย $r^{-1}$ และ take modulo — และมีวิธี efficient สำหรับ operation เฉพาะนี้

### Montgomery reduction

สมมติ $r=2^{32}$, modulo $n$ เป็น 32-bit และจำนวน $x$ ที่ต้อง reduce เป็น 64-bit (ผลคูณของสอง 32-bit numbers) เป้าหมายคือคำนวณ $y = x \cdot r^{-1} \bmod n$

เนื่องจาก $r$ coprime กับ $n$ เรารู้ว่ามีสอง numbers $r^{-1}$ และ $n^\prime$ ในช่วง $[0, n)$ ที่ทำให้

$$
r \cdot r^{-1} + n \cdot n^\prime = 1
$$

และทั้ง $r^{-1}$ และ $n^\prime$ สามารถคำนวณได้ เช่น ด้วย [extended Euclidean algorithm](../number-theory/euclid-extended)

ใช้ identity นี้ เราสามารถเขียน $r \cdot r^{-1}$ เป็น $(1 - n \cdot n^\prime)$ และเขียน $x \cdot r^{-1}$ เป็น

$$
\begin{aligned}
x \cdot r^{-1} &= x \cdot r \cdot r^{-1} / r
\\ &= x \cdot (1 - n \cdot n^{\prime}) / r
\\ &= (x - x \cdot n \cdot n^{\prime}) / r
\\ &\equiv (x - x \cdot n \cdot n^{\prime} + k \cdot r \cdot n) / r \pmod n \quad \text{(for any integer $k$)}\\
&\equiv (x - (x \cdot n^{\prime} - k \cdot r) \cdot n) / r \pmod n
\end{aligned}
$$

ตอนนี้ หากเลือก $k$ เป็น $\lfloor x \cdot n^\prime / r \rfloor$ (upper 64 bits ของผลคูณ $x \cdot n^\prime$) มันจะตัดกัน และ $(k \cdot r - x \cdot n^{\prime})$ จะเท่ากับ $x \cdot n^\prime \bmod r$ (lower 32 bits ของ $x \cdot n^\prime$) ซึ่งหมายความว่า

$$
x \cdot r^{-1} \equiv (x - x \cdot n^{\prime} \bmod r \cdot n) / r
$$

อัลกอริทึมเองแค่ประเมิน formula นี้ โดยทำสอง multiplications เพื่อคำนวณ $q = x \cdot n^{\prime} \bmod r$ และ $m = q \cdot n$ แล้วลบออกจาก $x$ และ right-shift ผลลัพธ์เพื่อหารด้วย $r$

สิ่งที่เหลือคือจัดการว่า result อาจไม่อยู่ในช่วง $[0, n)$; แต่เนื่องจาก

$$
x < n \cdot n < r \cdot n \implies x / r < n
$$

และ

$$
m = q \cdot n < r \cdot n \implies m / r < n
$$

มันรับประกันว่า

$$
-n < (x - m) / r < n
$$

ดังนั้นเราสามารถตรวจง่าย ๆ ว่าผลลัพธ์เป็นลบหรือไม่ และในกรณีนั้นบวก $n$ เข้าไป ได้ดังนี้:

```c++
typedef __uint32_t u32;
typedef __uint64_t u64;

const u32 n = 1e9 + 7, nr = inverse(n, 1ull << 32);

u32 reduce(u64 x) {
    u32 q = u32(x) * nr;      // q = x * n' mod r
    u64 m = (u64) q * n;      // m = q * n
    u32 y = (x - m) >> 32;    // y = (x - m) / r
    return x < m ? y + n : y; // if y < 0, add n to make it be in the [0, n) range
}
```

check สุดท้ายค่อนข้างถูก แต่ก็ยังอยู่บน critical path หากเราพอใจกับผลลัพธ์ในช่วง $[0, 2 \cdot n - 2]$ แทน $[0, n)$ เราสามารถลบมันออกและบวก $n$ โดยไม่มีเงื่อนไข:

```c++
u32 reduce(u64 x) {
    u32 q = u32(x) * nr;
    u64 m = (u64) q * n;
    u32 y = (x - m) >> 32;
    return y + n
}
```

เรายังสามารถย้าย `>> 32` operation ไปก่อนหน้านั้นใน computation graph และคำนวณ $\lfloor x / r \rfloor - \lfloor m / r \rfloor$ แทน $(x - m) / r$ สิ่งนี้ถูกต้องเพราะ lower 32 bits ของ $x$ และ $m$ เท่ากันอยู่แล้ว เนื่องจาก

$$
m = x \cdot n^\prime \cdot n \equiv x \pmod r
$$

แต่ทำไมเราถึงเลือกทำสอง right-shifts แทนหนึ่ง? สิ่งนี้มีประโยชน์เพราะสำหรับ `((u64) q * n) >> 32` เราต้องทำ 32-by-32 multiplication และ take upper 32 bits ของผลลัพธ์ (ซึ่ง x86 `mul` instruction [เขียนอยู่แล้ว](../arithmetic/integer/#128-bit-integers) ใน register แยกต่างหาก จึงไม่เสียค่าใช้จ่าย) และ right-shift อีกตัว `x >> 32` ไม่อยู่บน critical path

```c++
u32 reduce(u64 x) {
    u32 q = u32(x) * nr;
    u32 m = ((u64) q * n) >> 32;
    return (x >> 32) + n - m;
}
```

ข้อได้เปรียบหลักอย่างหนึ่งของ Montgomery multiplication เหนือวิธี modular reduction อื่น ๆ คือไม่ต้องการ data types ที่ใหญ่มาก: ต้องการเพียง $r \times r$ multiplication ที่ดึง lower และ higher $r$ bits ของผลลัพธ์ ซึ่ง [มี support พิเศษ](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/) บนฮาร์ดแวร์ส่วนใหญ่ ทำให้ easily generalizable ไปยัง [SIMD](../simd/) และ data types ใหญ่ขึ้น:

```c++
typedef __uint128_t u128;

u64 reduce(u128 x) const {
    u64 q = u64(x) * nr;
    u64 m = ((u128) q * n) >> 64;
    return (x >> 64) + n - m;
}
```

สังเกตว่า 128-by-64 modulo ไม่ possible กับ general integer division tricks: compiler [falls back](https://godbolt.org/z/fbEE4v4qr) ไปเรียก slow [long arithmetic library function](https://github.com/llvm-mirror/compiler-rt/blob/69445f095c22aac2388f939bedebf224a6efcdaf/lib/builtins/udivmodti4.c#L22)

### Faster Inverse and Transform

Montgomery multiplication itself ช้า แต่ต้องการ precomputation บางอย่าง:

- inverting $n$ modulo $r$ เพื่อคำนวณ $n^\prime$,
- transforming a number *to* Montgomery space,
- transforming a number *from* Montgomery space.

operation สุดท้ายทำได้อย่าง efficient แล้วกับ `reduce` procedure ที่เราพึ่ง implement ไป แต่สองตัวแรกสามารถ optimize เล็กน้อย

**การคำนวณ inverse** $n^\prime = n^{-1} \bmod r$ ทำได้เร็วกว่า extended Euclidean algorithm โดยใช้ข้อเท็จจริงที่ว่า $r$ เป็น power of two และ identity:

$$
a \cdot x \equiv 1 \bmod 2^k
\implies
a \cdot x \cdot (2 - a \cdot x)
\equiv
1 \bmod 2^{2k}
$$

พิสูจน์:

$$
\begin{aligned}
a \cdot x \cdot (2 - a \cdot x)
&= 2 \cdot a \cdot x - (a \cdot x)^2
\\ &= 2 \cdot (1 + m \cdot 2^k) - (1 + m \cdot 2^k)^2
\\ &= 2 + 2 \cdot m \cdot 2^k - 1 - 2 \cdot m \cdot 2^k - m^2 \cdot 2^{2k}
\\ &= 1 - m^2 \cdot 2^{2k}
\\ &\equiv 1 \bmod 2^{2k}.
\end{aligned}
$$

เราสามารถเริ่มกับ $x = 1$ เป็น inverse ของ $a$ modulo $2^1$ และใช้ identity นี้ chínhข $\log_2 r$ ครั้ง แต่ละครั้งเพิ่มจำนวนบิตใน inverse เป็นสองเท่า — คล้าย [วิธีของนิวตัน](../arithmetic/newton/)

**การ transform** number เข้าสู่ Montgomery space ทำได้โดยคูณด้วย $r$ และ compute modulo [แบบปกติ](../arithmetic/division/) แต่เรายังใช้ความสัมพันธ์นี้ได้:

$$
\bar{x} = x \cdot r \bmod n = x * r^2
$$

Transforming a number เข้าสู่ space คือการคูณด้วย $r^2$ ดังนั้นเราสามารถ precompute $r^2 \bmod n$ และทำ multiplication และ reduction แทน — ซึ่งอาจหรืออาจไม่เร็วกว่าจริง เพราะการคูณ number ด้วย $r=2^{k}$ ทำได้ด้วย left-shift ในขณะที่ multiplication โดย $r^2 \bmod n$ ทำไม่ได้

### Complete Implementation

สะดวกที่จะ wrap ทุกอย่างเข้า single `constexpr` structure:

```c++
struct Montgomery {
    u32 n, nr;
    
    constexpr Montgomery(u32 n) : n(n), nr(1) {
        // log(2^32) = 5
        for (int i = 0; i < 5; i++)
            nr *= 2 - n * nr;
    }

    u32 reduce(u64 x) const {
        u32 q = u32(x) * nr;
        u32 m = ((u64) q * n) >> 32;
        return (x >> 32) + n - m;
        // returns a number in the [0, 2 * n - 2] range
        // (add a "x < n ? x : x - n" type of check if you need a proper modulo)
    }

    u32 multiply(u32 x, u32 y) const {
        return reduce((u64) x * y);
    }

    u32 transform(u32 x) const {
        return (u64(x) << 32) % n;
        // can also be implemented as multiply(x, r^2 mod n)
    }
};
```

เพื่อทดสอบประสิทธิภาพ เราสามารถเสียบ Montgomery multiplication เข้ากับ [binary exponentiation](../number-theory/exponentiation/):

```c++
constexpr Montgomery space(M);

int inverse(int _a) {
    u64 a = space.transform(_a);
    u64 r = space.transform(1);
    
    #pragma GCC unroll(30)
    for (int l = 0; l < 30; l++) {
        if ( (M - 2) >> l & 1 )
            r = space.multiply(r, a);
        a = space.multiply(a, a);
    }

    return space.reduce(r);
}
```

ขณะที่ vanilla binary exponentiation กับ compiler-generated fast modulo trick ใช้เวลา ~170ns ต่อ `inverse` call implementation นี้ใช้ ~166ns ลดลงถึง ~158ns เมื่อละ `transform` และ `reduce` (กรณีการใช้งานที่สมเหตุสมผลคือ `inverse` ถูกใช้เป็น subprocedure ใน bigger modular computation) นี่เป็นการปรับปรุงเล็กน้อย แต่ Montgomery multiplication กลายเป็น advantageous มากสำหรับ SIMD applications และ data types ใหญ่ขึ้น

**แบบฝึกหัด.** Implement efficient *modular* [matrix multiplication](/hpc/algorithms/matmul).

## ที่มาและใบอนุญาต
แปลจากบทความภาษาอังกฤษ “Montgomery Multiplication” โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้สัญญาอนุญาต CC BY-NC 4.0 — ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/number-theory/montgomery.md
