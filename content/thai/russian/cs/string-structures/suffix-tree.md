---
title: ต้นไม้ซัฟฟิกซ์
draft: true
---
บทความนี้เป็นบทความชั่วคราวและยังไม่มีคำอธิบายใด ๆ

สามารถดูคำอธิบายอัลกอริทึมของอูคคอนเนนได้ในหนังสือของกัสฟิลด์ที่ชื่อ «Strings, Trees, and Sequences in Algorithms» เป็นต้น

การนำอัลกอริทึมของอูคคอนเนนไปใช้
อัลกอริทึมนี้สร้างซัฟฟิกซ์ทรีของสตริงความยาว n ได้ในเวลา O (n \log k) โดย k คือขนาดของอัลฟาเบต (หากถือว่าคงที่แล้ว จะได้ความซับซ้อนเป็น O (n))

ข้อมูลนำเข้าของอัลกอริทึม ได้แก่ สตริง s และความยาว n ซึ่งส่งผ่านในรูปของตัวแปรโลก

ฟังก์ชันหลักคือ \rm build\_tree ซึ่งทำหน้าที่สร้างซัฟฟิกซ์ทรี ซัฟฟิกซ์ทรีเก็บอยู่ในรูปของอาร์เรย์ของโครงสร้าง \rm node โดย {\rm node}[0] คือรากของซัฟฟิกซ์ทรี

เพื่อให้โค้ดเรียบง่ายขึ้น ขอบจะเก็บในโครงสร้างเดียวกัน โดยสำหรับแต่ละโหนด ข้อมูลเกี่ยวกับขอบที่เชื่อมจากโหนดบรรพบุรุษจะถูกบันทึกไว้ในโครงสร้าง \rm node ของโหนดนั้น ดังนั้น ในแต่ละ \rm node จะเก็บค่า (l,r) ซึ่งกำหนดป้าย s[l..r-1] ของขอบจากบรรพบุรุษ, \rm par หรือโหนดบรรพบุรุษ, \rm link หรือซัฟฟิกซ์ลิงก์ และ \rm next หรือรายการขอบที่ออกไป
string s;
int n;
 
struct node {
	int l, r, par, link;
	map<char,int> next;
 
	node (int l=0, int r=0, int par=-1)
		: l(l), r(r), par(par), link(-1) {}
	int len()  {  return r - l;  }
	int &get (char c) {
		if (!next.count(c))  next[c] = -1;
		return next[c];
	}
};
node t[MAXN];
int sz;
 
struct state {
	int v, pos;
	state (int v, int pos) : v(v), pos(pos)  {}
};
state ptr (0, 0);
 
state go (state st, int l, int r) {
	while (l < r)
		if (st.pos == t[st.v].len()) {
			st = state (t[st.v].get( s[l] ), 0);
			if (st.v == -1)  return st;
		}
		else {
			if (s[ t[st.v].l + st.pos ] != s[l])
				return state (-1, -1);
			if (r-l < t[st.v].len() - st.pos)
				return state (st.v, st.pos + r-l);
			l += t[st.v].len() - st.pos;
			st.pos = t[st.v].len();
		}
	return st;
}
 
int split (state st) {
	if (st.pos == t[st.v].len())
		return st.v;
	if (st.pos == 0)
		return t[st.v].par;
	node v = t[st.v];
	int id = sz++;
	t[id] = node (v.l, v.l+st.pos, v.par);
	t[v.par].get( s[v.l] ) = id;
	t[id].get( s[v.l+st.pos] ) = st.v;
	t[st.v].par = id;
	t[st.v].l += st.pos;
	return id;
}
การนำไปใช้แบบกะทัดรัด
นอกจากนี้ เราขอนำเสนอการนำไปใช้อัลกอริทึมของอักโคเนนในรูปแบบกะทัดรัดอีกแบบหนึ่ง ซึ่งเสนอโดย freopen:

const int N=1000000,INF=1000000000;
string a;
int t[N][26],l[N],r[N],p[N],s[N],tv,tp,ts,la;
 
void ukkadd (int c) {
	suff:;
	if (r[tv]<tp) {
		if (t[tv][c]==-1) { t[tv][c]=ts;  l[ts]=la;
			p[ts++]=tv;  tv=s[tv];  tp=r[tv]+1;  goto suff; }
		tv=t[tv][c]; tp=l[tv];
	}
	if (tp==-1 || c==a[tp]-'a') tp++; else {
		l[ts+1]=la;  p[ts+1]=ts;
		l[ts]=l[tv];  r[ts]=tp-1;  p[ts]=p[tv];  t[ts][c]=ts+1;  t[ts][a[tp]-'a']=tv;
		l[tv]=tp;  p[tv]=ts;  t[p[ts]][a[l[ts]]-'a']=ts;  ts+=2;
		tv=s[p[ts-2]];  tp=l[ts-2];
		while (tp<=r[ts-2]) {  tv=t[tv][a[tp]-'a'];  tp+=r[tv]-l[tv]+1;}
		if (tp==r[ts-2]+1)  s[ts-2]=tv;  else s[ts-2]=ts; 
		tp=r[tv]-(tp-r[ts-2])+2;  goto suff;
	}
}
void build() {
	ts=2;
	tv=0;
	tp=0;
	fill(r,r+N,(int)a.size()-1);
	s[0]=1;
	l[0]=-1;
	r[0]=-1;
	l[1]=-1;
	r[1]=-1;
	memset (t, -1, sizeof t);
	fill(t[1],t[1]+26,0);
	for (la=0; la<(int)a.size(); ++la)
		ukkadd (a[la]-'a');
}

โค้ดเดียวกันนี้อีกครั้ง แต่มีคำอธิบายประกอบ:

const int N=1000000,    // จำนวนจุดยอดสูงสุดในต้นไม้ซับฟิกซ์
	INF=1000000000; // ค่าคงที่แทนคำว่า “อนันต์”
string a;       // สตริงอินพุตที่ต้องสร้างต้นไม้
int t[N][26],   // อาร์เรย์การเปลี่ยนสถานะ (สถานะ, ตัวอักษร)
	l[N],   // ขอบซ้าย
	r[N],   // และขอบขวาของสตริงย่อยจาก a ที่สอดคล้องกับขอบซึ่งเข้าสู่จุดยอด
	p[N],   // บรรพบุรุษของจุดยอด
	s[N],   // ลิงก์ซับฟิกซ์
	tv,     // จุดยอดของซับฟิกซ์ปัจจุบัน (หากอยู่ตรงกลางขอบ จะเป็นจุดยอดด้านล่างของขอบ)
	tp,     // ตำแหน่งในสตริงที่สอดคล้องกับตำแหน่งบนขอบ (ตั้งแต่ l[tv] ถึง r[tv] รวมทั้งสองข้าง)
	ts,     // จำนวนจุดยอด
	la;     // อักขระปัจจุบันของสตริง
void ukkadd(int c) { // เพิ่มอักขระ c ต่อท้ายในต้นไม้
	suff:;      // เราจะกลับมาที่นี่หลังจากย้ายไปยังซัฟฟิกซ์แต่ละครั้ง แล้วเพิ่มอักขระใหม่อีกครั้ง
	if (r[tv]<tp) { // ตรวจสอบว่าเราเดินออกนอกขอบปัจจุบันหรือไม่
		// หากเดินออกนอกขอบ ให้หาเส้นถัดไป หากไม่มี ให้สร้างใบแล้วต่อเข้ากับต้นไม้
		if (t[tv][c]==-1) {t[tv][c]=ts;l[ts]=la;p[ts++]=tv;tv=s[tv];tp=r[tv]+1;goto suff;}
		tv=t[tv][c];tp=l[tv]; // มิฉะนั้น ให้ย้ายไปยังขอบถัดไปเท่านั้น
	}
	if (tp==-1 || c==a[tp]-'a') tp++; else { // หากตัวอักษรบนขอบตรงกับ c ให้เดินตามขอบ แต่ถ้าไม่ตรง หมายถึง
		// ให้แบ่งขอบออกเป็นสองส่วน โดยมีโหนด ts อยู่ตรงกลาง
		l[ts]=l[tv];r[ts]=tp-1;p[ts]=p[tv];t[ts][a[tp]-'a']=tv;
		// วางใบ ts+1 ซึ่งสอดคล้องกับการเปลี่ยนผ่านด้วย c
		t[ts][c]=ts+1;l[ts+1]=la;p[ts+1]=ts;
		// อัปเดตพารามิเตอร์ของโหนดปัจจุบัน อย่าลืมอัปเดตการเปลี่ยนผ่านจากบรรพบุรุษ tv ไปยัง ts
		l[tv]=tp;p[tv]=ts;t[p[ts]][a[l[ts]]-'a']=ts;ts+=2;
		// เตรียมตัวสำหรับการลง: เราไต่ขึ้นตามขอบแล้วย้ายผ่านลิงก์ซัฟฟิกซ์
		// tp จะใช้ระบุตำแหน่งที่เราอยู่ในซัฟฟิกซ์ปัจจุบัน
		tv=s[p[ts-2]];tp=l[ts-2];
		// ขณะที่ซัฟฟิกซ์ปัจจุบันยังไม่สิ้นสุด ให้เดินลงต่อไป
		while (tp<=r[ts-2]) {tv=t[tv][a[tp]-'a'];tp+=r[tv]-l[tv]+1;}
		// หากมาถึงโหนด ให้ตั้งลิงก์ซัฟฟิกซ์ที่โหนดนั้น มิฉะนั้นให้ตั้งที่ ts
		// (เพราะในการวนรอบถัดไปเราจะสร้าง ts)
		if (tp==r[ts-2]+1) s[ts-2]=tv; else s[ts-2]=ts; 
		// ตั้งค่า tp ให้ชี้ยังขอบใหม่ แล้วไปเพิ่มตัวอักษรให้กับซัฟฟิกซ์
		tp=r[tv]-(tp-r[ts-2])+2;goto suff;
	}
}
void build() {
	ts=2;
	tv=0;
	tp=0;
	fill(r,r+N,(int)a.size()-1);
	// เริ่มต้นข้อมูลสำหรับรากของต้นไม้
	s[0]=1;
	l[0]=-1;
	r[0]=-1;
	l[1]=-1;
	r[1]=-1;
	memset (t, -1, sizeof t);
	fill(t[1],t[1]+26,0);
	// เพิ่มข้อความลงในต้นไม้ทีละตัวอักษร
	for (la=0; la<(int)a.size(); ++la)
		ukkadd (a[la]-'a');
}

ที่มา: [Algorithmica ฉบับรัสเซีย](https://github.com/algorithmica-org/algorithmica/blob/master/content/russian/cs/string-structures/suffix-tree.md) โดย Sergey Slotin / Algorithmica เผยแพร่ภายใต้ [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
