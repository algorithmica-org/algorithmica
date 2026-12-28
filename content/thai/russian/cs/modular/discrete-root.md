---
title: การถอดรากแบบไม่ต่อเนื่อง
authors:
- มักซิม อีวาโนฟ
draft: true
---
ปัญหาการถอดรากแบบดิสครีต (อาจเทียบเคียงกับปัญหาลอการิทึมแบบดิสครีต) มีลักษณะดังนี้ เมื่อกำหนด n (โดยที่ n เป็นจำนวนเฉพาะ), a และ k ให้หาค่า x ทั้งหมดที่สอดคล้องกับเงื่อนไข:

 x^k \equiv a \pmod{n} 

อัลกอริทึมสำหรับแก้ปัญหา

เราจะแก้ปัญหานี้โดยลดรูปให้กลายเป็นปัญหาลอการิทึมแบบดิสครีต

ในการนี้ เราจะใช้แนวคิดรากฐาน (primitive root) ตามโมดูลัส n ให้ g เป็นรากฐานตามโมดูลัส n (เนื่องจาก n เป็นจำนวนเฉพาะ รากนี้จึงมีอยู่) เราสามารถหา g ได้ตามที่อธิบายไว้ในบทความที่เกี่ยวข้อง ภายในเวลา O( {\rm Ans} \cdot \log \phi(n) \cdot \log n) = O( {\rm Ans} \cdot \log^2 n) โดยรวมเวลาที่จำเป็นสำหรับการแยกตัวประกอบของ \phi(n) ด้วย

ก่อนอื่น ให้ตัดกรณี a=0 ออกไปก่อน ในกรณีนี้คำตอบคือ x=0 ทันที

เนื่องจากในกรณีนี้ (เมื่อ n เป็นจำนวนเฉพาะ) ทุกจำนวนตั้งแต่ 1 ถึง n-1 สามารถเขียนให้อยู่ในรูปกำลังของรากฐานได้ ดังนั้นเราจึงสามารถเขียนปัญหาการถอดรากแบบดิสครีตให้อยู่ในรูปดังนี้:

 {\left( g^y \right)}^k \equiv a \pmod{n}
โดยที่
 x \equiv g^y \pmod{n} 

ด้วยการแปลงอย่างง่ายตรงไปตรงมา จะได้:
 {\left( g^k \right)}^y \equiv a \pmod{n} 

ค่า y ซึ่งเป็นตัวแปรที่เราต้องการหาทำให้เรามาถึงปัญหาลอการิทึมไม่ต่อเนื่องในรูปพื้นฐาน ปัญหานี้สามารถแก้ได้ด้วยอัลกอริทึม baby-step-giant-step ของแชงก์ในเวลา O( \sqrt{n} \log n ) นั่นคือค้นหาคำตอบ y_0 หนึ่งค่าของสมการนี้ หรือตรวจพบว่าสมการนี้ไม่มีคำตอบ
สมมติว่าเราพบคำตอบบางค่าคือ y_0 แล้ว คำตอบหนึ่งของปัญหารากไม่ต่อเนื่องจะเท่ากับ x_0 = g^{y_0} \pmod{n}.

การหาคำตอบทั้งหมดเมื่อทราบคำตอบหนึ่งแล้ว
เพื่อแก้ปัญหาที่กำหนดได้อย่างสมบูรณ์ เราต้องหาวิธีใช้คำตอบหนึ่งที่พบแล้วคือ x_0 = g^{y_0} \pmod{n} เพื่อหา คำตอบที่เหลือทั้งหมด

เพื่อสิ่งนี้ เราขอนึกถึงข้อเท็จจริงที่ว่ารากกำเนิดมีลำดับ \phi(n) เสมอ (ดูบทความเรื่องรากกำเนิด) นั่นคือกำลังที่น้อยที่สุดของ g ที่ให้ผลลัพธ์เป็น 1 คือ \phi(n) ดังนั้นการเพิ่มพจน์ที่มี \phi(n) เข้าไปในเลขชี้กำลังจึงไม่ทำให้เกิดการเปลี่ยนแปลงใด ๆ:
x^k \equiv g^{ y_0 \cdot k + l \cdot \phi(n) } \e[...]

จากสิ่งนี้ คำตอบทั้งหมดมีรูปดังนี้:
 x = g^{ y_0 + \frac{ l \cdot \phi(n) }{ k } } \pm[...]

โดยเลือก l ให้เศษส่วน \frac{ l \cdot \phi(n) }{ k } เป็นจำนวนเต็ม เพื่อให้เศษส่วนนี้เป็นจำนวนเต็ม ตัวเศษต้องเป็นพหุคูณของค่าคูณร่วมน้อยของ \phi(n) และ k โดยใช้ความจริงที่ว่า ค่าคูณร่วมน้อยของสองจำนวนคือ {\rm lcm}(a,b) = \frac{ a \cdot b }{ {\rm gcd}(a,b) } ได้ผลดังนี้:
 x = g^{ y_0 + i \frac{ \phi(n) }{ {\rm gcd}(k,\ph[...]

นี่คือสูตรขั้นสุดท้ายที่สะดวก ซึ่งให้รูปแบบทั่วไปของคำตอบทั้งหมดของปัญหารากดิสครีต
การนำไปใช้งาน
เราจะแสดงการนำไปใช้อย่างสมบูรณ์ ซึ่งรวมถึงการหา primitive root การคำนวณลอการิทึมดิสครีต และการหาและแสดงคำตอบทั้งหมด

int gcd (int a, int b) {
	return a ? gcd (b%a, a) : b;
}
 
int powmod (int a, int b, int p) {
	int res = 1;
	while (b)
		if (b & 1)
			res = int (res * 1ll * a % p),  --b;
		else
			a = int (a * 1ll * a % p),  b >>= 1;
	return res;
}
int generator (int p) {
	vector<int> fact;
	int phi = p-1,  n = phi;
	for (int i=2; i*i<=n; ++i)
		if (n % i == 0) {
			fact.push_back (i);
			while (n % i == 0)
				n /= i;
		}
	if (n > 1)
		fact.push_back (n);
 
	for (int res=2; res<=p; ++res) {
		bool ok = true;
		for (size_t i=0; i<fact.size() && ok; ++i)
			ok &= powmod (res, phi / fact[i], p) != 1;
		if (ok)  return res;
	}
	return -1;
}
 
int main() {
 
	int n, k, a;
	cin >> n >> k >> a;
	if (a == 0) {
		puts ("1\n0");
		return 0;
	}
 
	int g = generator (n);
 
	int sq = (int) sqrt (n + .0) + 1;
	vector < pair<int,int> > dec (sq);
	for (int i=1; i<=sq; ++i)
		dec[i-1] = make_pair (powmod (g, int (i * sq * 1ll * k % (n - 1)), n), i);
	sort (dec.begin(), dec.end());
	int any_ans = -1;
	for (int i=0; i<sq; ++i) {
		int my = int (powmod (g, int (i * 1ll * k % (n - 1)), n) * 1ll * a % n);
		vector < pair<int,int> >::iterator it =
			lower_bound (dec.begin(), dec.end(), make_pair (my, 0));
		if (it != dec.end() && it->first == my) {
			any_ans = it->second * sq - i;
			break;
		}
	}
	if (any_ans == -1) {
		puts ("0");
		return 0;
	}
int delta = (n-1) / gcd (k, n-1);
	vector<int> ans;
	for (int cur=any_ans%delta; cur<n-1; cur+=delta)
		ans.push_back (powmod (g, cur, n));
	sort (ans.begin(), ans.end());
	printf ("%d\n", ans.size());
	for (size_t i=0; i<ans.size(); ++i)
		printf ("%d ", ans[i]);
 
}

ที่มา: [Algorithmica ฉบับรัสเซีย](https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/cs/modular/discrete-root.md) โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้ [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
