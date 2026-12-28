---
title: GPU Programming
weight: 5
---

นี่คือ Jupyter notebook ที่แสดงผลเป็น HTML หากต้องการทำแบบฝึกหัดที่นี่ ให้เปิดใน [Colab]() หรือ [ดาวน์โหลด]() แล้วแก้ไขในเครื่อง สำหรับกรณีแรก คุณต้องทำภารกิจเล็กน้อยและติดตั้ง CUDA กับ PyCuda ซึ่งเป็น Python binding ของมัน บนเครื่องที่ใช้ Debian น่าจะเพียงพอ:
* `apt-get install nvidia-cuda-dev nvidia-cuda-toolkit`
* `pip install pycuda`

ความรู้พื้นฐานที่ต้องมี: Python และ C พื้นฐาน อัลกอริทึมพื้นฐาน และโดยทั่วไปคอมพิวเตอร์ทำงานอย่างไร

## ความซับซ้อนของกฎของมัวร์

นี่คือกราฟที่โดยประมาณแสดงสิ่งที่เกิดขึ้นในโลกของ CPU:

<img width='600px' src='https://www.karlrupp.net/wp-content/uploads/2015/06/35years.png'>

**กฎของมัวร์** คือข้อสังเกตว่าจำนวนทรานซิสเตอร์ในไมโครโปรเซสเซอร์เพิ่มเป็นสองเท่าประมาณทุกสองปี ซึ่งโดยประมาณหมายความว่าประสิทธิภาพเพิ่มเป็นสองเท่าด้วย

คุณจะเห็นว่าประมาณปี 2005 มีการเปลี่ยนทิศทางในการออกแบบ

คอร์มีความเป็นอิสระมากหรือน้อย

Modern GPUs ปรากฏในต้นปี 2000 และใช้ประโยชน์จากพื้นที่เฉพาะที่พวกมันทำงาน

มีข้อจำกัดทางกายภาพต่อความเร็วของคอร์

ข้อหนึ่งที่ชัดเจนคือความเร็วของแสง คุณอย่างน้อยต้องใช้เวลาสำหรับคลื่นแม่เหล็กไฟฟ้า (ซึ่งก็เป็นแสงด้วย) ในการเดินทางจากด้านหนึ่งของเมนบอร์ดไปอีกด้าน

บางส่วนมี

GPUs ฟรีเริ่มต้นที่ Google Colab มีให้ใช้งาน [ค่อนข้างทรงพลัง](https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/tesla-t4/t4-tensor-core-datasheet-951643.pdf) ผู้เขียนไม่ทราบว่าเหตุใด Google ทำเช่นนี้ แต่ยอดเยี่ยมมาก

## ทำไมต้อง multiprocessing?

ความถี่สัญญาณนาฬิกา — เช่น Intel Core i7 สามารถมีได้ สิ่งนี้ให้ขอบเขตบน

มีสองประเภทของ

## General-purpose GPU

เคยมีช่วงเวลาที่กองทุนเฮดจ์ฟันด์จ้างผู้เชี่ยวชาญกราฟิกคอมพิวเตอร์จากบริษัทเกมเพราะทักษะการคำนวณของพวกเขา

มีหลายอย่าง

สิ่งนี้เหมือนกับ Windows และ Linux

เราจะยึด CUDA เพราะแพร่หลายกว่า โดยเฉพาะในสาขาที่ไม่มีใครสนใจ เช่น deep learning

## Heterogeneous computing

การเขียนโปรแกรม CUDA เกี่ยวข้องกับการรันโค้ดบนสองแพลตฟอร์มต่างกันพร้อมกัน: Host system ที่มี CPU หนึ่งหรือมากกว่า และ GPU หนึ่งหรือมากกว่า

## ความแตกต่างจาก CPU

### Threads

Threads บน CPU โดยทั่วไปเป็น entitity ที่หนัก อ Operating ระบบต้องสลับ threads เข้าและออกจากช่องทางการทำงานของ CPU เพื่อให้รองรับ multithreading ดังนั้น context switches จึงช้าและมีราคาแพง

ในทางเปรียบเทียบ threads บน GPU มีน้ำหนักเบามากมาก ในระบบทั่วไปมี threads พันรายการรอคิวสำหรับงาน — เป็น warps ละ 32 เธรด หาก GPU ต้องรอ warp หนึ่ง มันจะเริ่มรันงานในอีก warp หนึ่งทันที เพราะมี registers แยกให้ทุก active threads ดังนั้นไม่จำเป็นต้องสลับ registers หรือสถานะอื่นเมื่อสลับระหว่าง GPU threads ทรัพยากรยังคงจัดสรรให้แต่ละเธรดจนกว่าจะทำงานเสร็จ

กล่าวโดยย่อ CPU cores ถูกออกแบบให้ลด latency สำหรับหนึ่งหรือสองเธรดในแต่ละครั้ง ในขณะที่ GPUs ถูกออกแบบให้จัดการเธรด lightweight จำนวนมากพร้อมกันเพื่อเพิ่ม throughput

### Memory

Host system และ device มี physical memories ที่แยกกันเฉพาะของตัวเอง เนื่องจาก host และ device memories ถูกแยกด้วย PCI Express (PCIe) bus รายการใน host memory จึงต้องสื่อสารข้าม bus ไปยัง device memory หรือในทางกลับกันตามที่อธิบายไว้ใน What Runs on a CUDA-Enabled Device?

คุณสามารถทิ้งประสิทธิภาพได้ 98% หากคิดแบบนี้

## การติดตั้ง PyCUDA

CUDA มีให้ใช้สำหรับหลายภาษา

เอกสารที่ดีสามารถพบได้ที่นี่: https://documen.tician.de/pycuda/index.html

หากคุณใช้ Colab ไปที่ Runtime -> Change runtime type -> Hardware accelerator แล้วตั้งค่าเป็น "GPU"

```python
# you may want to clear the output of this cell after installation
from IPython.display import clear_output
 
# this might take a while
!pip install pycuda

clear_output()
```

```python
import numpy as np

from pycuda.compiler import SourceModule
import pycuda.driver as drv
import pycuda.autoinit
```

## พื้นฐาน

เราจะเริ่มจากตัวอย่างง่าย ๆ แล้วลงลึกขึ้น

## Kernels

คล้ายกับ C หรือ C++ เว้นแต่ว่าคุณใช้ฟังก์ชันและ specifier ที่สร้างขึ้นเองบางอย่าง

CUDA คล้ายกับ C ปกติ เว้นแต่ว่าคุณสามารถระบุฟังก์ชันบางฟังก์ชันให้รันเป็น kernels ตาม implementation Workflow ไปดังนี้:

คุณต้องคิดว่าคอมพิวเตอร์ของคุณเป็นเครื่อง heterogeneous: มี host data และ device data

* คุณย้าย input data ไปยัง device memory
* คุณรันการคำนวณบางอย่างบน device
* คุณดึง data กลับมา

จริง ๆ แล้ว kernel runs เป็น concurrent — โปรแกรมของคุณไม่ blocked จนกว่า kernel run จะเสร็จ อุปกรณ์ใหม่สามารถรันหลาย kernels พร้อมกันและรอผลลัพธ์ได้

## ปัญหา $A + B$ ที่คุ้นเคย

เพื่อการทดสอบและประสานกับ host เราจะใช้ **NumPy** package หากยังไม่มี ให้ติดตั้ง: `pip install numpy`

NumPy เป็น package สำหรับ linear algebra และ array manipulation ใน Python เขียนด้วย C และมีประสิทธิภาพมาก แต่รันเฉพาะบน CPU ดังนั้นเราจะ benchmark กับมัน

```python
# lets generate our test data: two float arrays filled with something random
a = numpy.random.randn(100).astype('float32')
b = numpy.random.randn(100).astype('float32')
# the type needs to be specified in this case, because randn's default type is float64, but CUDA knows nothing about it

# we need to create space where kernel should write its answers to
dest = numpy.zeros_like(a)

# this is the kernel itself
mod = SourceModule("""
    __global__ void add(float *dest, float *a, float *b) {
        const int i = threadIdx.x;
        dest[i] = a[i] + b[i];
    }
""")

# you need to specify the source code, and PyCUDA will compile it
add_kernel = mod.get_function("add")

add_kernel(
    drv.Out(dest),  # specifies that this memory should be accessible for writing
    drv.In(a),  # specifies this should be accessible for reading
    drv.In(b),
    block=(100,1,1)  # we'll talk about it in a minute
)

assert np.allclose(dest, a + b), 'WA'  # checks that these are equal
print('OK')
```

```python
## Problem: dynamic programming
```

### การจัดการ memory

ใน CUDA C API คุณต้อง allocate memory อย่างชัดเจน ดังนั้นจริง ๆ แล้วดีมาก

นอกจากนี้ยังมีฟังก์ชัน `drv.InOut` ซึ่งทำให้ใช้ได้ทั้ง reading และ writing แต่เราจะไม่ใช้ใน tutorial นี้เพราะเราต้องทดสอบโค้ดด้วย

การดำเนินการส่วนใหญ่ที่นี่เป็น memory operations ดังนั้นการวัดประสิทธิภาพที่นี่จึงไม่มีประโยชน์ ไม่ต้องกังวล เราจะไปถึงตัวอย่างที่ซับซ้อนกว่าในไม่ช้า

GPUs มี operations ที่เฉพาะเจาะมาก อย่างไรก็ตาม กรณีของ NVIDIA GPUs การจัดการค่อนข้างง่าย: การ์ดมี *compute capabilities* (1.0, 1.1, 1.2, 1.3, 2.0 เป็นต้น) และทุก feature ที่เพิ่มที่ capability $x$ ก็มีในเวอร์ชันต่อ ๆ ไปด้วย สามารถตรวจสอบได้ที่ runtime หรือ compile time

คุณสามารถตรวจสอบความแตกต่างใน Wikipedia article นี้: https://en.wikipedia.org/wiki/CUDA#Version_features_and_specifications

## Synchronization

**Reduction** คือการดำเนินการใด ๆ บน array

สมมติว่ามีปัญหาต่อไปนี้:

## Dynamic programming

พิจารณา recurrence ต่อไปนี้:

```c++
float s = 0;
for (int i = 0; i < n; i++) {
     s += a[i]; 
}
```

## Work vs. Latency

จริง ๆ แล้วเราคิดถึงทั้ง work และ step complexity

บางงาน โดยเฉพาะใน cryptography ไม่สามารถ parallelize ได้ แต่บางงานทำได้

## การบวก arrays ในเวลา $O(\log n)$

สมมติว่าเราต้องการทำ operation แบบ associative (เช่น $A*(B*C) = (A*B)*C$) บน array ของ $n$ elements เช่น บวกมัน

ปกติเราจะทำด้วย simple loop:

```python
a = numpy.random.randn(2048).astype('float32')

mod = SourceModule("""
    __global__ void sum(float *dest, float *a, float *b) {
        const int i = threadIdx.x;
        // for l from 0 to logn:
        //   __sync_threads()
        //   if the thread is active
        //     sum two elements into where they belong
        // a[0] should containt the needed sum
    }
""")

sum_kernel = mod.get_function("sum")

add_kernel(
    drv.InOut(a),
    block=(1024,1,1)
)

assert np.allclose(dest, a + b), 'WA'  # checks that these are equal
print('OK')
```

 computation graph ของมันมีลักษณะนี้:

<img width='400px' src='https://www.elemarjr.com/wp-content/uploads/2018/03/sequential_sum.png'>

นี่ optimal ใน terms of work complexity แต่ไม่ optimal ใน terms of step complexity: มันคือ $O(n)$ เราอาจต้องการบางอย่างที่แย่กว่าใน terms of work complexity แต่สามารถ parallelize ได้

ลองใช้ divide-and-conquer approach นี้:

<img width='400px' src='https://www.elemarjr.com/wp-content/uploads/2018/03/parallel_sum.png'>

ตอนนี้ยังมี $O(n)$ work complexity (จริง ๆ ต้องการจำนวน additions เท่าเดิม) แต่มี $O(\log n)$ step complexity

เมื่อคุณ unroll recursion จากบนลงล่าง คุณจะเห็นว่าเพื่อให้ได้ค่าที่จำเป็นแต่ละค่า:

<img width='400px' src='http://i.stack.imgur.com/Uehc3.png'>

## การลด arrays ขนาดเล็ก

```python

```

## Warps และ thread blocks

Threads ถูกจัดกลุ่มเป็นกลุ่มละ 32 เธรด ทุกเธรดในกลุ่มต้องรอหรือทำ operation เดียวกัน นี่เกิดจากความยากลำบากทางสถาปัตยกรรม

<img width='300px' src='https://upload.wikimedia.org/wikipedia/commons/thumb/5/5b/Block-thread.svg/1920px-Block-thread.svg.png'>

จริง ๆ คุณสามารถทำสิ่งเดียวกันกับ 2d และ 3d indexing — แปลกใช่ไหม?

## Atomics

## การลด arrays ขนาดใหญ่

## การลด arrays ขนาดใหญ่มาก

ตอนนี้สิ่งต่าง ๆ ยากขึ้น ถึงเวลาบอกว่า GPU parallelism ทำงานอย่างไร

```python
# we'll use a deep learning library for benchmarking because I'm not familiar with anything else 
import torch

a = torch.randn(10**8)
b = a.cuda()
```

## Dense Matrix multiplication

เรามาถึงตัวอย่างแรกที่การใช้ GPUs มีความหมายจริง ๆ: matrix multiplication

## Sorting

งานสุดท้าย (และยากที่สุด) ของเราคือ implement sorting

คุณอาจสังเกตว่าเราสนับสนุน divide-and-conquer approaches ตลอดเวลา

จริง มันทำงาน แต่เราไม่สามารถได้อัลกอริทึมที่ทำงานแล้ว

```python
# this should run for ~15 secs
%time c = torch.sort(a)
%time c = torch.sort(b)
```

```python
b.sort()
```

    CPU times: user 15.2 s, sys: 177 µs, total: 15.2 s
    Wall time: 15.2 s
    CPU times: user 274 ms, sys: 237 ms, total: 511 ms
    Wall time: 511 ms

ดังนั้น เร็วขึ้น 30 เท่า ตอนนี้เรารู้แล้วว่าต้องแข่งขันกับอะไร

```python
def bitonic_sort(a, up=False):
    if len(a) <= 1:
        return a
    else: 
        l = bitonic_sort(x[:len(a) // 2], True)
        r = bitonic_sort(x[len(a) // 2:], False)
        return bitonic_merge(first + second, up)

def bitonic_merge(a, up): 
    # assume input a is bitonic, and sorted list is returned 
    if len(a) == 1:
        return a
    else:
        bitonic_compare(a, up)
        l = bitonic_merge(a[:len(a) // 2], up)
        r = bitonic_merge(a[len(a) // 2:], up)
        return l + r

def bitonic_compare(a, up):
    dist = len(a) // 2
    for i in range(dist):  
        if (a[i] > a[i + dist]) == up:
            a[i], a[i + dist] = a[i + dist], x[i]  # this is how swap is done in Python
```

```python
bitonic_sort([57, 179, 42, 17, 300, 111])
```

มีสองประเภทของ sorting algorithms: data-driven

อันที่สองสามารถ represent และ analyze ด้วย sorting networks นี่คืออันที่เราจะใช้ เรียกว่า bitonic sort

<img src='https://upload.wikimedia.org/wikipedia/commons/thumb/c/c6/BitonicSort.svg/1686px-BitonicSort.svg.png'>

มันมี $O(\log n)$ stages และทั้งหมดมี $1 + 2 + 3 + \ldots + \log n = O(\log^2 n$ blocks ของ comparisons ที่ไม่สามารถ parallelize และเกี่ยวข้องกับทุก element ของ array ดังนั้นทั้งหมดมี $O(n \log^ n)$ work complexity แต่ $O(\log^2 n)$ step complexity ซึ่งค่อนข้างดี

จริง ๆ แล้ว implement ไม่ยากมาก เพื่อทำให้ชัดเจน นี่คือ slow recursive Python implementation:

```python
a = np.random.randn(10**8).astype('float32')
```

undefined

undefined

undefined

undefined

## ทำไมต้อง CUDA

ส่วนใหญ่ยัง Applicable

อีกครั้ง GPU programming มีความเฉพาะเจาะมาก

SSE and tensor cores

## Kernels

คล้ายกับ C หรือ C++ เว้นแต่ว่าคุณใช้ custom built-in functions และ specifiers บางอย่าง

CUDA คล้ายกับ C ปกติ เว้นแต่ว่าคุณสามารถระบุฟังก์ชันบางฟังก์ชันให้รันเป็น kernels ตาม implementation Workflow ไปดังนี้:

คุณต้องคิดว่าคอมพิวเตอร์ของคุณเป็นเครื่อง heterogeneous: มี host data และ device data

* คุณย้าย input data ไปยัง device memory
* คุณรันการคำนวณบางอย่างบน device
* คุณดึง data กลับมา

จริง ๆ kernel runs เป็น concurrent — โปรแกรมของคุณไม่ block จนกว่า kernel run จะเสร็จ อุปกรณ์ใหม่สามารถรันหลาย kernels พร้อมกันและรอผลลัพธ์ได้

สิ่งที่คุณต้องเข้าใจเกี่ยวกับ GPUs คือพวกมัน specialized อย่างมากสำหรับ applications ของมัน

Intrinsics สำหรับเรื่องนั้น

ตอนนี้ มีค่าจำนวนมากมาจาก cryptocurrency และ deep learning อันหลังพึ่งพาสอง operations เฉพาะ: matrix multiplications สำหรับ linear layers และ convolutions สำหรับ convolutional layers ที่ใช้ใน computer vision

ก่อนอื่น พวกเขาแนะนำ "multiply-accumulate" operation (เช่น `x += y * z`) ต่อ 1 GPU clock cycle

Google ใช้ Tensor Processing Units ไม่มีใครรู้จริง ๆ ว่าพวกมันทำงานอย่างไร (proprietary hardware ที่พวกเขาเช่ా ไม่ขาย)

แต่ละ tensor core ทำการดำเนินการบน matrices ขนาดเล็ก 4x4 แต่ละ tensor core สามารถทำ 1 matrix multiply-accumulate operation ต่อ 1 GPU clock มันคูณ two fp16 matrices 4x4 และเพิ่ม multiplication product เป็น fp32 matrix (ขนาด 4x4) ให้ accumulator (ซึ่งก็เป็น fp32 4x4 matrix)

นี่เป็นงานมากต่อ

เอาจริง ๆ สำหรับ deep learning เลยไม่จำเป็นต้อง precise กว่านี้

มันถูกเรียกว่า mixed precision เพราะ input matrices เป็น fp16 แต่ multiplication result และ accumulator เป็น fp32 matrices

อาจชื่อที่ถูกต้องคือ "4x4 matrix cores" แต่ NVIDIA marketing team ตัดสินใจใช้ "tensor cores"

ดังนั้น ดูเหมือนว่านี่ไม่ใช่การเปรียบเทียบที่แฟร์

<img width='500px' src='https://static.seekingalpha.com/uploads/2018/8/11/275308-15340093003448672_origin.png'>

*<center>คุณต้องขยายกราฟนี้เล็กน้อย:ในเดือนพฤศจิกายนที่แล้ว หุ้นของ NVIDIA ลดลง 30% หลัง Bitcoin crash ดังนั้นฉันก็คงไม่ hopeful มาก</center>*

down to int4 (16-valued, คุณได้ยินถูกต้อง)

คุณต้องรู้ specialized stuff มากมายนี้เพื่อเขียนโค้ดที่มีประสิทธิภาพ ดังนั้นนี่เป็นความคิดที่ไม่ดีที่จะเขียน libraries จาก scratch

 anyway, ด้วยเหตุผลทาง pedagogy และ recreation วันนี้เราจะ reinvent the wheel และทำ matrix multiply

## การลด array

ดูเหมือนง่าย: คุณเพียงต้องการ

สิ่งที่เกิดขึ้นจริงเมื่อคุณทำ `s += x`? นี่ไม่ใช่ single operation จริง ๆ แล้วมีสี่สิ่งเกิดขึ้น:

1. อ่าน $x$ เข้าสู่ register
2. อ่าน $s$ เข้าสู่ register
3. คำนวณ $s + x$
4. เขียนกลับไปยังตำแหน่งเดิมของ $s$

สองเธรดอาจ execute มันแบบ interleaved ตัวอย่างเช่น thread A อาจได้ $s$ แต่หนึ่งนาโนวินาทีต่อมา thread B จะเขียนที่นี่ แต่ thread A ไม่รู้และจะเขียนค่าที่ไม่เปลี่ยนทับ

หมายเหตุ: Atomics เพื่อทำสิ่งนั้น

สำหรับ small data types พวกมัน implement ที่ hardware level และเร็วกว่านั้นมาก

std::atomic ถูกแนะนำเพื่อจัดการ atomic operations ใน multi-thread context ใน multi-thread environment เมื่อสองเธรด operate บน variable เดียวกัน คุณต้องระมัดระวังเป็นพิเศษเพื่อหลีกเลี่ยง race conditions

## Memory types

หาก device memory types ทั้งหมดแข่งกัน นี่คือผลลัพธ์ของการแข่ง:

Register size (= machine word width) คือ 32 bits แต่ยังมี 64bit capability (มิฉะนั้นการมี memory มากกว่า 4gb จะเป็นไปไม่ได้)

* อันดับ 1: **Register memory**  
  <br> นี่คือ data ที่มองเห็นเฉพาะเธรดที่เขียนมัน มันอยู่แค่ช่วง lifetime ของเธรดนั้น
* อันดับ 2: **Shared Memory**  
  <br> แชร์ให้ทุก threads ภายใน thread block อยู่แค่ช่วง lifetime ของ block นั้น memory type นี้ช่วยการสื่อสาร (data sharing) ระหว่าง threads นี่คือเหตุผลที่คุณควร
* อันดับ 3: **Constant Memory**  
  <br>
* อันดับ 4: Texture Memory
* Tie for last place: Local Memory และ Global Memory

สิ่งที่คุณต้องดูแลตอนนี้คือ register

สำหรับตอนนี้ คุณต้องดูแลความแตกต่าง

Accessing global memory ใช้เวลาหลายร้อย

## ปัญหา: dense matrix multiplication

หลายอย่างเหล่านี้จริง ๆ แล้ว sparse คุณสามารถทำ stuff กับ social network graphs หรือ web graphs

Cool แต่ปล่อยให้เราผิดหวังเล็กน้อย:

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [GPU Programming](https://en.algorithmica.org/hpc/parallel/gpu/) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/parallel/gpu/_index.en.md
