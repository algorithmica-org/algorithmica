---
title: คู่มือร่วมเขียน Algorithmica ภาษาไทย
hideSidebar: true
published: true
---

ขอบคุณที่สนใจร่วมเขียน Algorithmica ภาษาไทย บทความสามารถเขียนเป็น Markdown และใช้สูตรคณิตศาสตร์แบบ LaTeX ได้

## เริ่มต้นใช้งาน

1. ติดตั้ง [Hugo Extended](https://gohugo.io/getting-started/installing/) เวอร์ชัน 0.96.0 เพื่อให้ build เว็บไซต์ตรงกับ Netlify
2. โคลน repository:

   ```sh
   git clone https://github.com/algorithmica-org/algorithmica.git
   cd algorithmica
   git submodule update --init --recursive
   ```

3. เริ่มเว็บไซต์ท้องถิ่น:

   ```sh
   hugo server
   ```

   เปิด URL ที่ Hugo แสดงใน terminal สำหรับเวอร์ชันไทย

## เขียนบทความใหม่

สร้างไฟล์ Markdown ใน `content/thai/` และใส่ metadata ที่ส่วนเริ่มไฟล์:

```yaml
---
title: ชื่อบทความ
---
```

ใช้ส่วนหัวระดับ `##` และ `###` ตามลำดับ ลิงก์ภายในเว็บไซต์ควรเป็น relative link หรือ absolute link จาก root ของเว็บไซต์

ก่อนสร้าง pull request ให้รัน `hugo --gc --minify` เพื่อตรวจว่าเว็บไซต์ build ได้ครบ

## Loop สำหรับแปลทั้งเล่ม

 repository root มีสคริปต์ `scripts/thai-translation.mjs` สำหรับสร้าง mapping, คัดลอก assets และตรวจ completeness ใช้คำสั่งต่อไปนี้:

```sh
node scripts/thai-translation.mjs inventory
node scripts/thai-translation.mjs sync-assets
node scripts/thai-translation.mjs missing
node scripts/thai-translation.mjs verify
```

หรือ run `node scripts/thai-translation.mjs loop` เพื่อทำ inventory, sync assets และ verify ในรอบเดียว การ verify จะรายงานบทที่ขาดหาย credit ที่ไม่มี source URL หรือใบอนุญาต ภาพที่ไม่มีไฟล์ และอักษรจีน/Cyrillic ที่หลุดมา
