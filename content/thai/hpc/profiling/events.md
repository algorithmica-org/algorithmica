---
title: Statistical Profiling
weight: 2
---

[Instrumentation](../instrumentation) เป็นวิธี profiling ที่ค่อนข้างน่าเบื่อ โดยเฉพาะหากคุณสนใจหลายส่วนเล็ก ๆ ของโปรแกรม แม้เครื่องมือจะช่วยทำให้บางส่วนเป็นอัตโนมัติ แต่ก็ยังไม่ช่วยเก็บสถิติแบบละเอียดได้เพราะ overhead โดยธรรมชาติ

อีกแนวทางหนึ่งที่รบกวนน้อยกว่าคือหยุดการทำงานของโปรแกรมเป็นช่วงสุ่ม แล้วดูตำแหน่งของ instruction pointer จำนวนครั้งที่ pointer หยุดอยู่ในแต่ละฟังก์ชันจะแปรผันโดยประมาณกับเวลารวมที่ใช้ประมวลผลฟังก์ชันเหล่านั้น คุณยังได้ข้อมูลมีประโยชน์อื่น เช่น ฟังก์ชันใดเรียกฟังก์ชันใด จากการตรวจ [call stack](/hpc/architecture/functions)

ในหลักการอาจทำได้โดยรันโปรแกรมด้วย `gdb` และกด `ctrl+c` เป็นช่วงสุ่ม แต่ CPU และระบบปฏิบัติการสมัยใหม่มีเครื่องมือพิเศษสำหรับ profiling แบบนี้

### Hardware Events

Hardware *performance counters* เป็น registers พิเศษที่สร้างในไมโครโปรเซสเซอร์เพื่อเก็บจำนวนกิจกรรมที่เกี่ยวข้องกับฮาร์ดแวร์บางอย่าง พวกมันเพิ่มเข้าบนชิปได้ราคาถูก เพราะพื้นฐานคือ binary counters ที่มีสาย activation ต่ออยู่

แต่ละ performance counter ต่อกับวงจรส่วนใหญ่และตั้งค่าให้เพิ่มขึ้นเมื่อเกิด hardware event เฉพาะ เช่น branch mispredict หรือ cache miss คุณรีเซ็ต counter เมื่อเริ่มโปรแกรม รันโปรแกรม แล้วส่งค่าที่เก็บออกเมื่อจบ จะได้จำนวนครั้งที่ event นั้นถูกกระตุ้นตลอดการทำงานพอดี

คุณยังติดตามหลาย events โดย multiplexing ระหว่างพวกมัน หมายถึงหยุดโปรแกรมเป็นช่วงสม่ำเสมอและตั้งค่า counters ใหม่ ผลลัพธ์ในกรณีนี้จะไม่แน่นอนแต่เป็น statistical approximation ข้อสังเกตคือความแม่นยำไม่สามารถดีขึ้นเพียงเพิ่ม sampling frequency เพราะจะกระทบประสิทธิภาพมากและทำให้การแจกแจงเอียง ดังนั้นเพื่อเก็บหลายสถิติ คุณต้องรันโปรแกรมนานขึ้น

โดยรวม event-driven statistical profiling มักเป็นวิธีที่มีประสิทธิภาพและง่ายที่สุดในการวินิจฉัยปัญหาประสิทธิภาพ

### Profiling with perf

เครื่องมือวิเคราะห์ประสิทธิภาพที่พึ่งพา event sampling techniques ข้างต้นเรียกว่า *statistical profilers* มีหลายตัว แต่ตัวที่เราจะใช้หลักในหนังสือคือ [perf](https://perf.wiki.kernel.org/) ซึ่งเป็น statistical profiler ที่มากับ Linux kernel บนระบบที่ไม่ใช่ Linux คุณใช้ [VTune](https://software.intel.com/content/www/us/en/develop/tools/oneapi/components/vtune-profiler.html#gs.cuc0ks) จาก Intel ซึ่งให้ฟังก์ชันใกล้เคียงสำหรับวัตถุประสงค์ของเรา ใช้ฟรีแม้เป็น proprietary และต้องต่ออายุ community license ทุก 90 วัน ขณะที่ perf ฟรีในแง่เสรีภาพ

Perf เป็น command-line application ที่สร้างรายงานจากการรันโปรแกรมจริง ไม่จำเป็นต้องมีซอร์ส และ profile แอปพลิเคชันได้หลากหลาย รวมถึงแอปที่ involve หลาย processes และการโต้ตอบกับระบบปฏิบัติการ

เพื่ออธิบาย ฉันเขียนโปรแกรมเล็ก ๆ ที่สร้าง array ของล้าน random integers เรียงลำดับ แล้วทำ binary searches อีก ล้านครั้ง:

```c++
void setup() {
    for (int i = 0; i < n; i++)
        a[i] = rand();
    std::sort(a, a + n);
}

int query() {
    int checksum = 0;
    for (int i = 0; i < n; i++) {
        int idx = std::lower_bound(a, a + n, rand()) - a;
        checksum += idx;
    }
    return checksum;
}
```

หลังคอมไพล์ (`g++ -O3 -march=native example.cc -o run`) เราสามารถรันด้วย `perf stat ./run` ซึ่งแสดงจำนวนพื้นฐาน performance events ระหว่าง execution:

```yaml
 Performance counter stats for './run':

        646.07 msec task-clock:u               # 0.997 CPUs utilized          
             0      context-switches:u         # 0.000 K/sec                  
             0      cpu-migrations:u           # 0.000 K/sec                  
         1,096      page-faults:u              # 0.002 M/sec                  
   852,125,255      cycles:u                   # 1.319 GHz (83.35%)
    28,475,954      stalled-cycles-frontend:u  # 3.34% frontend cycles idle (83.30%)
    10,460,937      stalled-cycles-backend:u   # 1.23% backend cycles idle (83.28%)
   479,175,388      instructions:u             # 0.56  insn per cycle         
                                               # 0.06  stalled cycles per insn (83.28%)
   122,705,572      branches:u                 # 189.925 M/sec (83.32%)
    19,229,451      branch-misses:u            # 15.67% of all branches (83.47%)

   0.647801770 seconds time elapsed
   0.647278000 seconds user
   0.000000000 seconds sys
```

คุณเห็นว่า execution ใช้ 0.53 วินาทีหรือ 852M cycles ที่ effective clock rate 1.32 GHz ซึ่งประมวลผล 479M instructions นอกจากนี้ยังมี 122.7M branches และ 15.7% ถูก mispredicted

คุณได้รายการ events ทั้งหมดที่รองรับด้วย `perf list` แล้วระบุ events เฉพาะที่ต้องการด้วย option `-e` ตัวอย่างเช่นเพื่อวินิจฉัย binary search เราสนใจ cache misses เป็นหลัก:

```yaml
> perf stat -e cache-references,cache-misses ./run

91,002,054      cache-references:u                                          
44,991,746      cache-misses:u      # 49.440 % of all cache refs
```

`perf stat` เพียงตั้ง performance counters สำหรับทั้งโปรแกรม มันบอกจำนวน branch mispredictions รวมได้ แต่บอกไม่ได้ว่า *เกิดที่ไหน* และยิ่งไปกว่านั้น *ทำไม* จึงเกิด

เพื่อลอง stop-the-world approach ที่กล่าวก่อน เราต้องใช้ `perf record <cmd>` ซึ่งบันทึก profiling data และ dump เป็นไฟล์ `perf.data` แล้วเรียก `perf report` เพื่อตรวจ ฉันแนะนำอย่างยิ่งให้ลองเองเพราะคำสั่งสุดท้าย interactive และ colorful แต่สำหรับผู้ที่ทำยังไม่ได้ตอนนี้ ฉันจะพยายามอธิบายอย่างดีที่สุด

เมื่อเรียก `perf report` มันแสดง interactive report แบบ `top` ก่อน ซึ่งบอกฟังก์ชันใดใช้เวลามากเท่าใด:

```
Overhead  Command  Shared Object        Symbol
  63.08%  run      run                  [.] query
  24.98%  run      run                  [.] std::__introsort_loop<...>
   5.02%  run      libc-2.33.so         [.] __random
   3.43%  run      run                  [.] setup
   1.95%  run      libc-2.33.so         [.] __random_r
   0.80%  run      libc-2.33.so         [.] rand
```

สังเกตว่าแต่ละฟังก์ชันแสดงเพียง *overhead* ไม่ใช่ total running time (เช่น `setup` รวม `std::__introsort_loop` แต่มีเพียง overhead ของมันเองที่นับเป็น 3.43%) มีเครื่องมือสร้าง [flame graphs](https://www.brendangregg.com/flamegraphs.html) จาก perf reports เพื่อให้ชัดขึ้น คุณยังต้องคำนึง possible inlining ซึ่ง apparently เกิดกับ `std::lower_bound` ที่นี่ Perf ยังติดตาม shared libraries (เช่น `libc`) และ processes ที่สร้างอื่น ๆ โดยทั่วไป: หากต้องการคุณเปิดเว็บเบราว์เซอร์กับ perf แล้วดูสิ่งที่เกิดขึ้นได้

ถัดไปคุณ "zoom in" บนฟังก์ชันใดก็ได้ และนอกจากนั้นจะเสนอแสดง disassembly พร้อม associated heatmap ตัวอย่างเช่นนี่คือ assembly สำหรับ `query`:

```asm
       │20: → call   rand@plt
       │      mov    %r12,%rsi
       │      mov    %eax,%edi
       │      mov    $0xf4240,%eax
       │      nop    
       │30:   test   %rax,%rax
  4.57 │    ↓ jle    52
       │35:   mov    %rax,%rdx
  0.52 │      sar    %rdx
  0.33 │      lea    (%rsi,%rdx,4),%rcx
  4.30 │      cmp    (%rcx),%edi
 65.39 │    ↓ jle    b0
  0.07 │      sub    %rdx,%rax
  9.32 │      lea    0x4(%rcx),%rsi
  0.06 │      dec    %rax
  1.37 │      test   %rax,%rax
  1.11 │    ↑ jg     35
       │52:   sub    %r12,%rsi
  2.22 │      sar    $0x2,%rsi
  0.33 │      add    %esi,%ebp
  0.20 │      dec    %ebx
       │    ↑ jne    20
```

คอลัมน์ซ้ายคือเศษส่วนของครั้งที่ instruction pointer หยุดบนบรรทัดเฉพาะ คุณเห็นว่าเราใช้เวลาประมาณ 65% บน jump instruction เพราะมี comparison operator ก่อนหน้า ซึ่งบ่งชี้ว่า control flow รอที่นั่นเพื่อตัดสิน comparison

เนื่อง [pipelining](/hpc/pipelining) และ out-of-order execution มีความซับซ้อน "now" จึงไม่ใช่ concept ที่กำหนดได้ดีใน modern CPUs ข้อมูลจึงไม่แม่นยำเล็กน้อยเมื่อ instruction pointer เคลื่อนไปข้างหน้าหน่อย ข้อมูลระดับ instruction ยังมีประโยชน์ แต่ที่ระดับแต่ละ cycle เราต้องเปลี่ยนไปใช้ [b sesuatu ที่แม่นยำกว่า](../simulation)

<!-- flame graphs -->

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Statistical Profiling](https://en.algorithmica.org/hpc/profiling/events) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

ต้นฉบับ: https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/profiling/events.md
