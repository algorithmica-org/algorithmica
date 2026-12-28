---
title: Probability Theory Refresher
weight: 1000
part: Appendix
draft: true
ignoreIndexing: true
---

ตลอดหนังสือเล่มนี้ เราจะใชทฤษฎีความน่าจะเป็นอย่าง extensive ทั้งเพื่อออกแบบอัลกอริทึมที่เร็วขึ้นและประเมินพวกมัน ส่วนนี้เป็นการทบทวนสถิติสั้น ๆ สำหรับวิทยาศาสตร์คอมพิวเตอร์

ถูกออกแบบเพื่อพาคุณจากคำนิยามของ random variables ไปถึง statistical significance และการ modelling โดยไม่ทิ้ง proofs ใด ๆ ไว้ใช้เวลาประมาณ 40 นาที

## Basics

**Random variable** คือตัวแปรใด ๆ ที่ค่า depend บน outcome ของ random event มันถูกอธิบายด้วยชุด $S$ ของ possible values (เรียกว่า *sample space*) และฟังก์ชัน $P$ ที่ map พวกมันไปยัง probabilities ที่สอดคล้อง ฟังก์ชันใดที่ satisfy properties ต่อไปนี้อาจเป็น probability function:

1. Domain ของ $P$ คือ sample space ของ $X$
2. $\forall x \in X, 0 \leq P \leq 1$
3. $\sum_{x \in X} P(x) = 1$

ตัวอย่างเช่น พิจารณา random variable $X$ ที่มี $k$ discrete states (เช่น result ของการทอยลูกเต๋า) เราสามารถวาง *uniform distribution* บน $X$ — กล่าวคือ ทำให้ states แต่ละรัฐมีโอกาสเท่ากัน — โดยตั้ง probability distribution เป็น:

$$
P(x=x_i) = \frac{1}{k}
$$

Random variables สามารถใช้เพื่อ derive random variables อื่นได้ **Event** คือ subset ของ sample space และตัวมันเองเป็น random variable ที่มีสอง states บอกว่า event เกิดหรือไม่ โดย former มี probability เท่ากับ cumulative probabilities ของ events ใน subset ของมัน

ตัวอย่างเช่น probability ของการได้ 4 หรือมากกว่าบนลูกเต๋า 6 หน้า:

$$
P(x \geq 4) = \frac{|\\{ 4, 5, 6 \\}|}{|X|} = \frac{3}{6} = \frac{1}{2}
$$

**Joint probability** ของสองเหตุการณ์หรือมากกว่า คือ probability ของการเกิดพร้อมกัน สอง random variables $X$ และ $Y$ เรียกว่า **independent** หาก $p(x, y) = p(x) p(y)$ สำหรับทุก $x \in X$ และ $y \in Y$ และ **correlated** มิฉะนั้น

ตัวอย่างเช่นผลลัพธ์ของการทอยลูกเต๋าหนึ่งลูกแล้วทอยอีกครั้งถือว่า independent ขณะที่ความสูงและน้ำหนักตัวของมนุษย์เป็น correlated สังเกตว่า correlation ไม่ได้หมายถึง causation ในทั้งสองทาง

**Observation** คือค่าของ random variable ที่ถูก observed (เกิดขึ้นจริง) **Sample** คือ collection ของ independent observations ของ random variable **Statistic** คือ quantity ใด ๆ ที่คำนวณจาก sample เช่น mean หรือ median

Sample space ของตัวแปรไม่จำเป็นต้อง finite หรือแม้ discrete แต่ในกรณีนี้เราต้องปรับ definition ของ probability distribution ตัวอย่างเช่นเมื่อเราพick หมายเลข uniformly ระหว่าง $0$ และ $1$ แต่ละ real-valued outcome มี probability $0$ ที่จะถูกเลือก (จาก infinite set ของตัวเลข) ดังนั้นแทน probability function เรา define *probability density* ซึ่งใช้คำนวณ probability ของตัวเลขที่อยู่ใน range เฉพาะ:

Probability density function ควรมี requirements คล้ายกัน แต่ใน continuous case:

$$
p(a \leq x \leq b) = \int_{a}{b} p(x) \\; dx
$$

เพื่อ simplicity เราจะพิจารณาเฉพาะ finite sample spaces แต่ most statements สามารถ extend ไป general case

## Expectation

**Expected value** ของ random variable คือ intuitively mean ของ independent observations จำนวนมาก และใน simple finite case define เป็น weighted average:

$$
E[X] = \sum_{i=1}^n x_i \cdot p_i = \mu
$$

ตัวอย่างเช่น expected value ของการทอยลูกเต๋าคือ $E[X] = \sum_{i=1}^k i \cdot \frac{1}{k} = \frac{k \cdot (k + 1)}{2} \frac{1}{k} = \frac{k+1}{2} = 3.5$ ซึ่งจะใกล้เคียงกับตัวเลขที่เห็นจาก sample ที่เพียงพอ

Expectation มี linearity หมายความว่า $E[X+Y] = E[X] + E[Y]$ และ $E[aX] = a E[X]$ หาก $a$ เป็น constant คุณสมบัติหลัง trivial เพราะ $E[aX] = \sum a x_i p_i = a \sum a x_i p_i = a E[X]$ ขณะที่ former น้อยกว่า obvious:

$$
\begin{aligned}
E[X+Y]  & = \sum_{x, y} (x+y) p(x, y)
\\\     & = \sum_{x, y} x p(x, y) + \sum_{x, y} y p(x, y)
\\\     & = \sum_x x p(x) \sum_y p(y) + \sum_y y p(y) \sum_x p(x)
\\\     & = \sum_x x p(x) + \sum_y y p(y)
\\\     & =  E[X] + E[Y] 
\end{aligned}
$$

นี่สำคัญเพราะช่วยให้คุณคำนวณ means ของ values ที่ अन्यथा very convoluted to derive

### Stable Points of a Permutation

ตัวอย่างเช่นพิจารณา random permutation ของ length $n$ ที่ draw uniformally จาก all $n!$ possible permutations จำนวนที่คาดหวังของ *stable points* คือเท่าใด กล่าวคือ indices $i$ ที่ $p_i = i$

แทนที่จะไปทาง combinatorics เมื่อนับจำนวน permutations ที่มี $0$, $1$, $2$… $n$ stable points และคำนวณ weighted sum เราทำแบบนี้ สร้าง $n$ *indicators* $I_k$ ที่สอดคล้อง stable points บนแต่ละ possible position กล่าวคือ $n$ random variables ที่เท่ากับ $1$ หาก $p_i=i$ และ $0$ มิฉะนั้น จากนั้น expected number ของ stable points อาจ express เป็น:

$$
E[X]
= E[\sum_k^n I_k]
= \sum_k^n E[I_k]
= \sum_k^n P(p_i=i)
= \sum_k^n \frac{1}{n}
= \frac{n}{n}
= 1
$$

แม้ค่า indications จะ highly correlated (พิจารณา $n=2$ ที่ทั้งสอง indicators เป็น $1$ หรือไม่มีเลย) Expected value ของแต่ละมันคำนวณง่ายเพราะเท่ากับ probability ของ single corresponding event ($E[I_k] = 1 \cdot P(p_i=i) + 0 \cdot P(p_i \neq i) = P(p_i=i) = \frac{1}{n}$) และเราสามารถบวกทั้งหมดด้วย linearity of expectation

### Running Time of Quicksort

Quicksort เป็น popular algorithm สำหรับ sorting sequence of elements ที่ทำงานดังนี้:

1. เลือก random element $p$ จาก array (เรียกว่า *pivot*)
2. Partition array เป็นสองโดยใช้ predicate $a_i > p$: array แรกจะมี all elements not exceeding $p$ และ array ที่สองจะมี all element larger than $p$
3. Sort แต่ละ partitioned array recursively
4. Combine results เป็น single array โดย concatinating sorted arrays

เพื่อ simplicity เราสมมติว่า all elements distinct

Total running time คือ $O(n \log n)$ แต่ไม่ชัดเจนโดยตรงว่าเหตุใด argument ว่า "array length divides on average by two each time thus total number of steps is $O(\log n$" ไม่ strong พอ สังเกตว่า all 4 steps ทำได้ในเวลาสัดส่วนกับ length ของ array แทนที่จะ analyze recursion functions จะเป็นอย่างไร เราสามารถประมาณ total number ของ comparisons ระหว่าง step 2 ซึ่งจะ serve เป็น proxy สำหรับ running time

โดยเฉพาะให้เรา introduce $n^2$ indicators $I_{ij}$ ที่เท่ากับ $1$ หากเรามี compared $i$ และ $j$ ที่บางเวลา โดย $i$ เป็น pivot ในการเปรียบเทียบ ที่บางเวลาระหว่าง execution $i$ และ $j$ จะถูก separated ซึ่งเกิดขึ้นพอดีเมื่อ element ใน $[i, j]$ ถูกเลือก และในแต่ละ step ก่อนหน้านั้น any element ใน range นี้มี probability เดียวกันที่จะถูกเลือก ดังนั้น probability ของการเปรียบเทียบ $i$ และ $j$ คือ probability ของ $i$ ถูกเลือกก่อนใน range $[i, j]$:

$$
p(i, j) = \frac{1}{|i - j| + 1}
$$

ตอนนี้เพื่อได้ total running time เราต้องบวก indicators ทั้งหมดข้ามทุก pairs:

$$
\sum_{i,j} I_{ij} = \sum_{i,j} p(i, j) = \sum_{i,j} \frac{1}{|i - j| + 1} \leq n \sum_{k=1}^n \frac{2}{k} = \Theta(n \log n)
$$

Transition สุดท้ายเป็นจริงเพราะเป็น sum ของ harmonic series

### Order Statistics

มี slight modification ของ quicksort เรียกว่า quickselect ที่ช่วยหา $k$-th smallest element ในเวลา $O(n)$ ซึ่งมีประโยชน์เมื่อต้องคำนวณ order statistics เร็ว เช่น medians หรือ 75-th quantiles:

1. เลือก random element $p$ จาก array
2. Partition array เป็นสอง arrays $L$ และ $R$ ด้วย predicate $a_i > p$
3. *If there are at least $k$ elemets ใน first array ให้ recursively search สำหรับ $k$-th element ในนั้น มิฉะนั้น recursively search ใน right array สำหรับ $(k-|L|)$-th element*

เหตุใดจึงทำงานใน linear time?

### Markov's Inequality

มี inequalities สำคัญจำนวนหนึ่งที่มีประโยชน์ในการได้ loose แต่ยัง useful upper bounds สำหรับ quantities บางอย่างในทฤษฎีความน่าจะเป็น — ใช้ใน proofs อันหนึ่งคือ Markov's inequality และมันระบุว่าสำหรับ nonnegative random variable $X$ และ constant $a > 0$ probability ที่ $X$ อย่างน้อย $a$ ไม่เกิน expectation หารด้วย $a$:

$$
P(X \geq a) \leq \frac{E[X]}{a}
$$

เพื่อพิสูจน์ พิจารณา indicator $I_{X \geq a}$ ซึ่งเท่ากับ $1$ หาก event $X \geq a$ เกิด และ $0$ หาก $X < a$ จากนั้นสำหรับ $a > 0$:

$$
a I_{X \geq a} \leq X
$$

ง่ายที่เห็นหากพิจารณาสอง possible outcomes ของ $X \geq a$ หาก holds แล้ว $a \cdot 1 \leq X$ ซึ่งเป็น assumption และมิฉะนั้น $a \cdot 0 \leq X$ ซึ่งเป็นจริงเพราะ $X$ nonnegative

เนื่องจาก inequality นี้ holds สำหรับทุก values ของ $X$ เราสามารถ take expectation ของทั้งสองด้านและจะไม่ break มัน:

$$
E[a I_{X \geq a}] \leq E[X]
$$

Left side เหมือนกับ:

$$
E[a I_{X \geq a}] = a E[I_{X \geq a}] = a P(X \geq a)
$$

ดังนั้นเรามี:

$$
a P(X \geq a) \leq E[X]  \iff  P(X \geq a) \leq \frac{E[X]}{a}
$$

Markov's inequality ให้ some useful upper bounds สำหรับ conditions แบบ $P(X < a)$ คุณสามารถได้ lower bound โดยใช้ fact ว่า $P(X < a) = 1 - P(X \geq a) \geq 1 - \frac{E[X]}{a}$

### Birthday Problem

Pigeonhole principle ระบุว่าหาก $n$ items ถูก distributed ลง $m < n$ groups แล้วอย่างน้อยหนึ่ง group ต้องมีมากกว่าหนึ่ง item

Birthday problem considers case เมื่อมี groups เพียงพอสำหรับทุก items ($m \geq n$) แต่ items ถูก distributed randomly ระหว่าง groups และ concerned กับ probability ว่าบาง pair จะถูก assign ให้ group เดียวกัน

Concrete example คือ probability ว่าในกลุ่มของ $n$ randomly chosen people บาง pair จะมี same birthday ในกลุ่มของ $23$ people มีมากกว่า 50% chance ที่อย่างน้อยสองคนจะ share birthday และในกลุ่มของ $70$ มีอย่างน้อย 99.9% chance ผลลัพธ์นี้ seemingly counterintuitive เมื่อมีเพียง 23 individuals และ 366 days ให้คิด แต่คุณจริง ๆ ต้องพิจารณาว่า birthday comparisons ทำระหว่าง every possible pair ของ individuals ดังนั้นมี $23 \times 22 / 2 = 253$ pairs ให้พิจารณาซึ่งมากกว่าครึ่งหนึ่งของจำนวนวันในปี

$ เป็น probability ของ *not* having birthday collision กล่าวคือ $f(n, m) = 1 - g(n, m)$ โดย $g(n, m)$ เป็น probability of collision ที่เราจริง ๆ want ตอนนี้พิจารณากลุ่มของ $n-1$ random people ที่มี distinct birthdays และ probability ที่การเพิ่ม $n$-th person ให้ group จะไม่ cause collision ซึ่งเหมือนกับไม่ pick any ของ $(n-1)$ birthdays ที่ถูก take แล้ว:

$$
f(n, m) = f(n-1,m) \cdot (1 - \frac{n-1}{m})
$$

ซึ่งสามารถ unroll ดังนี้:

$$
\begin{aligned}
f(n, m) &= 1 \times (1-\frac{1}{m}) \times (1-\frac{2}{m}) \times ... \times (1-\frac{n-1}{m})
\\\     &= \frac{m \times (m-1) \times (m-2) \times \ldots \times (m-n+1)}{m^n}
\\\     &= \frac{m!}{m^n (m-n)!}
\end{aligned}
$$

This product shrinks pretty quickly กับ $n$ แต่ไม่ชัดว่า $m$ ควรเป็นค่าใดเพื่อ "safe" ปรากฏว่าหาก $n = O(\sqrt m)$ probability of collision tends to zero และ anything asymptotically larger guarantees a collision หนึ่งแสดงสิ่งนี้ด้วย calculus แต่เราจะเลือก probability theory way

เราจะกลับไปแนวคิดการนับ pairs ของ birthdays และ introduce $\frac{n \cdot (n-1)}{2}$ indicators $I_{ij}$ — หนึ่งสำหรับแต่ละ pair $(i, j)$ ของ persons — แต่ละเท่ากับ $1$ หาก birthdays match Probability และ expectation ของแต่ละ indicator คือ $\frac{1}{m}$

ตอนนี้พิจารณา random variable $X$ ที่เท่ากับจำนวน pairs ของ shared birthdays มันเท่ากับ sum ของ these indicators และดังนั้น expected value คือ:

$$
E[X] = E[\sum_{i < j} I_{ij}] = \sum_{i < j} E[I_{ij}] = \sum_{i < j} \frac{1}{m} = \frac{n \cdot (n-1)}{2} \cdot \frac{1}{m} = \Theta(\frac{n^2}{m})
$$

นี่หมายความว่าเว้นแต่ $m = \Theta(n^2)$ จำนวน collisions จะ tends to either zero หรือ infinity

โดยนัยนี้ไม่ได้หมายความว่า probability ของ having อย่างน้อยหนึ่ง collision tends to $0$ หรือ $1$ เพราะอาจเป็นกรณีที่เรามี $0$ collisions แทบ always หรือจำนวนมากแทบ never เหลือ average ข้างบนหนึ่ง เพื่อสรุป proof เรา invoke Markov's inequality:

$$
g(n, m) = P(X \geq 1) \leq \frac{E[X]}{1} = \Theta(\frac{n^2}{m})
$$

ในอีกด้าน เนื่องจาก $P(X = 0) \leq E[X]$ (ซึ่ง holds สำหรับ any $X \geq 0$; ลองแทนที่ all $x \geq 1$ ด้วย $1$):

$$
g(n, m) = P(X \geq 1) = 1 - P(X = 0) \geq 1 - \Theta(\frac{n^2}{m})
$$

เมื่อรวมกันสิ่งนี้หมายความว่า $g(n, m) \to 1$ หาก $m \ll n^2$ และ $g(n, m) \to 0$ หาก $m \gg n^2$

## Variance

**Dispersion** คือขอบเขตของ distribution ที่ "noisy" มีหลายวิธีวัด โดย popular ที่สุดคือ **variance** ซึ่งเป็น expectation ของ squared deviation ของ random variable:

$$
Var[X] = E[(X - E[X])^2] = \sigma^2
$$

**Standard deviation** ซึ่ง denoted $\sigma$ และเท่ากับ square root ของ variance ถูกใชบ่อยกว่าเป็น practical statistic — อย่างน้อยเพราะมี units of measurement เดียวกัน — ขณะที่ variance มี useful mathematical properties

ด้วย algebra เล็กน้อย เราสามารถ derive formula สำหรับ variance ที่ computable กว่าเล็กน้อย:

$$
\begin{aligned}
Var(X) &= E[ (X - E[ X ])^2 ]
\\\    &= E[ X^2 - 2X E[ X ] + E[ X ]^2 ]
\\\    &= E[ X^2 ] - 2 E[ X ] E[ X ] + E[ X ]^2
\\\    &= E[ X^2 ] - E[ X ]^2
\end{aligned}
$$

สิ่งที่ nice เกี่ยวกับ means และ variances คือพวกมันสามารถบวกและคูณด้วย simple rules ซึ่งช่วยให้คุณได้ useful properties ของ derived random variables อย่างง่าย

โดยเฉพาะหาก $Var(X) = \sigma^2$ แล้วหากเราคูณ $X$ ด้วย constant $a$:

$$
Var(aX) = E[(aX - E[ aX ])^2] = a^2 E[ (X - E[ X ])^2] = a^2 Var(X)
$$

หากเราบวกสอง *independent* random variables $X$ และ $Y$:

$$
\begin{aligned}
Var(X + Y) &= E[ (X+Y)^2 ] - E[X+Y]^2
\\\        &= E[ X^2 + 2XY + Y^2] - (E[X] + E[Y])^2 
\\\        &= E[X^2] + 2 E[XY] + E[Y^2] - (E[X]^2 + 2 E[X] E[Y] + E[Y]^2) 
\\\        &= E[X^2] - E[X]^2 + E[Y^2] - E[Y^2]
\\\        &= Var(X) + Var(Y)
\end{aligned}
$$

ที่นี่เราพึ่ง fact ว่า $E[XY] = E[X] E[Y]$ สำหรับ independent $X$ และ $Y$ ดังนั้น $2 E[XY]$ และ $2 E[X] E[Y]$ จึง cancel กัน ใน general ไม่เป็นจริง: ตัวอย่างเช่นอาจเกิดที่ $Y = -X$ และ any deviation ของ $X$ จาก mean จะ cancel deviation ของ $Y$ ทำให้ variance ของ $X+Y$ เป็น zero

สำหรับ correlated variables variance ของ sum คือ:

$$
Var(X + Y) = Var(X) + Var(Y) + 2 \cdot cov(X, Y)
$$

โดย $cov(X, Y)$ คือ **covariance**:

$$
\begin{aligned}
cov(X, Y) &= E[(X-E[X])(Y-E[Y])]
\\\       &= E[XY] - E[X] E[Y] - E[Y] E[X] + E[X] E[Y]
\\\       &= E[XY] - E[X]E[Y]
\end{aligned}
$$

หากเราคำนวณ average ของ $n$ independent และ identically distributed random variables ที่มี variance $\sigma^2$ variance ของมันจะเป็นอย่างไร ก่อนอื่นเราต้องบวก $n$ variables เข้าด้วยกัน และหลัง variance ของ sum จะเป็น:

$$
Var(\sum_{i=1}^n X_i) = \sum_{i=1}^n Var(X_i) = n \sigma^2
$$

จากนั้นเมื่อเราหารด้วย $n$ เพื่อได้ mean:

$$
Var(\frac{1}{n} \sum_{i=1}^n X_i) = \frac{1}{n^2} Var(\sum_{i=1}^n X_i) = \frac{n\sigma^2}{n^2} = \frac{\sigma^2}{n}
$$

นี่เรียกว่า *the law of large numbers*: variance tends to zero เมื่อ $n$ เติบโต หมายความว่า mean ของ results จากจำนวน trials มากจะ converge ไป expected value เมื่อมี trials มากขึ้น เราจะกล่าวถึงความหมายที่แน่นอนต่อไป

### Chebyshev's Inequality

ให้ $X$ เป็น random variable ที่มี expected value $\mu$ และ variance $\sigma^2 > 0$ จากนั้นสำหรับ any $k > 0$:

$$
P(|X-\mu| \geq k \sigma) \leq \frac{1}{k^2}
$$

นี่เรียกว่า Chebyshev's inequality และให้ upper bound บน probability ของค่า random variable ที่ deviate จาก mean มากกว่ $k$ standard deviations เพียง case $k > 1$ มีประโยชน์ และตัวอย่างเช่นรับประกันว่าไม่ว่าการแจกแจงจะเป็นอย่างไร:

- 50% ของ results จะอยู่ภายใน $\sqrt 2 \cdot \sigma$ จาก mean,
- 75% ของ results จะอยู่ภายใน $2 \cdot \sigma$,
- 99% ของ results จะอยู่ภายใน $10 \cdot \sigma$ และต่อ ๆ ไป

สิ่งนี้ follows โดยตรงจาก Markov's inequality เมื่อApplied กับ random variable $(X-\mu)^2$ และ $a=(k\sigma)^2$:

$$
P(|X-\mu| \geq k \sigma) = P((X-\mu)^2 \geq (k\sigma)^2) \leq \frac{E((X-\mu)^2)}{(k \sigma)^2} = \frac{\sigma^2}{k^2\sigma^2} = \frac{1}{k^2}
$$

Bound ค่อนข้าง loose: มักเป็นกรณีที่ results มีโอกาส distributed ใกล้ mean มากขึ้น แต่ยังมีประโยชน์มากสำหรับ proofs

### Monte Carlo Methods

พิจารณาปัญหาต่อไปนี้ คุณได้แผนที่เมือง (เพื่อ simplicity สมมติว่าเป็น unit square) และรายการ coordinates ของ cell towers และ ranges ของพวกมัน คุณต้องคำนวณ coverage กล่าวคือ share ของ points ของเมืองที่มีอย่างน้อยหนึ่ง tower ภายใน range

เราสามารถ rephrase ปัญหานี้ให้ concise กว่านี้: คำนวณ area ของ intersection ของ unit square และ union of circles ปัญหานี้มี exact แต่ยากมาก solution ที่เกี่ยวข้องกับการคำนวณ all "points of interest" ที่สอง shapes ใด ๆ intersect และ sweeping แผนที่จากซ้ายไปขวาและทำ complicated integration บนแต่ละ intersection-free segment Solution นี้เป็น precise เท่าที่ floating-point arithmetic สามารถเป็น แต่ช้าและ very painful ที่จะ implement เว้นแต่คุณจะเป็น expert ใน computational geometry

แทนสิ่งนี้เราสามารถ pick สองสาม points ของ square แบบสุ่มและตรวจแต่ละว่า covered โดย circle ใดด้วย simple $(x-x_i)^2 + (y-y_i)^2 \leq r_i^2$ predicate จากนั้น ratio ของ covered points จะเป็น estimate ของ real answer และ result จะค่อนข้างใกล้เคียงเมื่อมี points เพียงพอ

สำหรับข้อมูลที่มี "bell-shaped" graph ประมาณ 68% ของ values อยู่ภายในหนึ่ง standard deviation ของ standard deviations และมากกว่า 99% อยู่ภายในสาม standard deviations ของ mean

$$
f(x) = \frac{1}{\sigma \sqrt{2\pi} } e^{-\frac{1}{2}\left(\frac{x-\mu}{\sigma}\right)^2}
$$

สิ่งที่เราต้องรู้ที่นี่

### A/B Testing

Exit polls

## ที่มา

บทความต้นฉบับภาษาอังกฤษ: [Probability Theory Refresher](https://github.com/algorithmica-org/algorithmica/blob/master/content/english/hpc/stats.md) — Sergey Slotin / Algorithmica, CC BY-NC 4.0

## ภาพประกอบต้นฉบับ

![](../architecture/img/pdf.png)

![](../architecture/img/birthday.png)

![](../architecture/img/monte-carlo.gif)

![](../architecture/img/clt.png)
