ROYAL GOLD KITCHEN — ติดตั้งระบบออนไลน์ด้วย Supabase + GitHub Pages

ไฟล์ในชุดนี้
1) index-online.html       หน้าเว็บที่เชื่อม Supabase แล้ว
2) supabase-config.js      จุดใส่ Project URL และ Publishable/anon key
3) supabase-schema.sql     SQL สร้างตาราง, RLS, RPC, Storage และ Realtime

ส่วนที่ต้องมี
- บัญชี Supabase
- บัญชี GitHub
- เบราว์เซอร์ที่เชื่อมอินเทอร์เน็ต

ขั้นตอนที่ 1: สร้างโปรเจกต์ Supabase
1. เข้า https://supabase.com/ แล้วสมัคร/เข้าสู่ระบบ
2. กด New project
3. ตั้งชื่อ Royal Gold Kitchen และตั้ง Database Password เก็บไว้ให้ดี
4. เลือก Region ที่ใกล้ประเทศไทย เช่น Singapore (ถ้ามีให้เลือก)
5. รอให้โปรเจกต์สร้างเสร็จ

ขั้นตอนที่ 2: สร้างฐานข้อมูล
1. เข้าโปรเจกต์ Supabase
2. เปิดเมนู SQL Editor
3. กด New query
4. เปิดไฟล์ supabase-schema.sql ในชุดนี้ แล้วคัดลอกทั้งหมดไปวาง
5. กด Run และตรวจว่าไม่มี Error สีแดง
   - SQL นี้สร้าง profiles, store_state, orders, order_items
   - สร้างสิทธิ์ RLS เพื่อแยกข้อมูลลูกค้า/แอดมิน
   - สร้าง RPC ตัดสต็อกและบันทึกออเดอร์แบบ transaction
   - สร้าง Storage bucket สำหรับรูปสินค้า/แบนเนอร์
   - เปิด Realtime สำหรับออเดอร์ใหม่และสต็อก

ขั้นตอนที่ 3: ใส่กุญแจเชื่อมต่อ Supabase
1. ใน Supabase ไปที่ Project Settings > API (หรือ Data API / API Keys ตามหน้าตา Dashboard)
2. คัดลอก Project URL
3. คัดลอก Publishable key (ขึ้นต้น sb_publishable_) หรือ anon public key แบบเก่า
4. เปิด supabase-config.js
5. แทนค่า YOUR_PROJECT_REF และ YOUR_SUPABASE_PUBLISHABLE_OR_ANON_KEY ด้วยค่าจริง
6. ห้ามใช้ service_role หรือ secret key ในไฟล์เว็บไซต์เด็ดขาด

ตัวอย่างรูปแบบ (ห้ามใช้ค่าตัวอย่างนี้จริง):
window.RGK_CONFIG = {
  url: 'https://xxxxxxxx.supabase.co',
  anonKey: 'sb_publishable_xxxxxxxxx'
};

ขั้นตอนที่ 4: ตั้งค่าอีเมลยืนยันและ URL ของเว็บไซต์
1. Supabase > Authentication > URL Configuration
2. Site URL ใส่ URL GitHub Pages ของคุณ เช่น https://ชื่อผู้ใช้.github.io/ชื่อ-repository/
3. Redirect URLs เพิ่ม URL เดียวกัน และถ้าจำเป็นเพิ่ม https://ชื่อผู้ใช้.github.io/ชื่อ-repository/**
4. Authentication > Providers > Email เปิดใช้งาน Email
5. แนะนำให้เปิด Confirm email สำหรับเว็บจริง ผู้สมัครจะต้องกดยืนยันอีเมลก่อนล็อกอิน
6. หากกำลังทดสอบและยังไม่ได้ตั้งค่า SMTP อาจปิด Confirm email ชั่วคราวใน Authentication settings ได้ แต่ก่อนเปิดให้ลูกค้าใช้จริงควรตั้งค่าอีเมลให้เรียบร้อย

ขั้นตอนที่ 5: อัปโหลดเว็บไซต์ขึ้น GitHub Pages
1. เข้า GitHub แล้วสร้าง repository ใหม่ เช่น royal-gold-kitchen
2. อัปโหลดไฟล์ index-online.html และ supabase-config.js ไปไว้ที่ root ของ repository
3. เปลี่ยนชื่อ index-online.html เป็น index.html (GitHub Pages จะเปิดไฟล์นี้เป็นหน้าแรก)
4. กด Settings > Pages
5. ที่ Build and deployment เลือก Deploy from a branch
6. เลือก branch main และ folder /(root) แล้วกด Save
7. รอ GitHub แสดง URL เว็บไซต์ แล้วเปิดทดสอบ
8. นำ URL ที่ได้กลับไปใส่ใน Supabase Authentication > URL Configuration ตามขั้นตอนที่ 4

ขั้นตอนที่ 6: สร้างบัญชีแอดมิน
1. เปิดเว็บไซต์ GitHub Pages ของตัวเอง
2. กดเข้าสู่ระบบ > สมัครสมาชิก
3. สมัครด้วยอีเมลที่คุณต้องการใช้เป็นแอดมิน
4. ถ้าเปิด Confirm email ให้กดยืนยันอีเมลก่อน แล้วล็อกอินเข้าระบบหนึ่งครั้ง
5. กลับไป Supabase > SQL Editor > New query
6. รันคำสั่งนี้ โดยแทน email ให้เป็นอีเมลของคุณ:

update public.profiles
set role = 'admin'
where email = 'อีเมลของคุณ@example.com';

7. กลับหน้าเว็บ ออกจากระบบแล้วล็อกอินใหม่
8. จะเห็นเมนูแอดมิน และสามารถจัดการสินค้า/สต็อก/ออเดอร์ได้

ขั้นตอนที่ 7: นำข้อมูลเก่าจากเว็บเดิมเข้า Supabase
1. ต้องเปิดเว็บบน browser และเครื่องที่มี localStorage ของเว็บเดิมอยู่
2. ล็อกอินเป็นแอดมินบนเว็บใหม่
3. ไปเมนูแอดมิน > ตั้งค่าร้าน
4. กด “นำเข้าข้อมูลเก่าจากเครื่องนี้”
5. ระบบจะนำเข้าสินค้า หมวดหมู่ แบนเนอร์ และค่าร้าน (ไม่ได้นำเข้าออเดอร์เก่าหรือบัญชีลูกค้าเก่า)
6. ถ้าไม่พบข้อมูลเก่า ให้เพิ่มสินค้าใหม่ผ่านหลังบ้าน หรือเปิดเว็บเดิมใน browser/profile เดิมก่อน

การทดสอบ
- สมัครบัญชีลูกค้าทดสอบ 1 บัญชี แล้วล็อกอิน
- เพิ่มสินค้าใส่ตะกร้าและสั่งซื้อ
- ล็อกอินบัญชีแอดมินอีก browser/profile หรืออีกเครื่อง
- เปิดเมนูออเดอร์ ตรวจว่ามีออเดอร์ใหม่และยอดถูกต้อง
- ตรวจสต็อกว่าลดลงหลังสั่งซื้อ
- ปรับสถานะสินค้าเป็นปิดขายหรือจำนวนคงเหลือเป็น 0 แล้วตรวจว่าลูกค้ากดสั่งไม่ได้

ข้อควรทราบด้านความปลอดภัยและการใช้งาน
- Publishable/anon key เปิดเผยในหน้าเว็บได้ตามการออกแบบของ Supabase แต่ต้องใช้ RLS และ policy ใน SQL นี้เสมอ
- ห้ามใส่ service_role/secret key ลง HTML, JavaScript, GitHub หรือส่งให้ผู้อื่น
- ระบบตัดสต็อกทำใน PostgreSQL RPC พร้อมล็อกแถวฐานข้อมูล เพื่อลดปัญหาสองคนซื้อสินค้าชิ้นสุดท้ายพร้อมกัน
- การแจ้งเตือนออเดอร์ใหม่แบบทันทีจะแสดงเมื่อแอดมินล็อกอินและเปิดหน้าเว็บค้างไว้ การแจ้งเตือน browser ต้องกดอนุญาต และเว็บต้องเปิดผ่าน HTTPS (GitHub Pages ใช้ HTTPS)
- รูปสินค้าและแบนเนอร์ถูกอัปโหลดไป Supabase Storage bucket rgk-images ไม่ได้เก็บเป็น base64 ในตาราง
- โปรเจกต์นี้เป็นเว็บหน้าร้านพื้นฐาน ยังไม่มีระบบชำระเงินออนไลน์อัตโนมัติ/ตรวจสลิป/ขนส่ง API
- ควรตั้งค่า SMTP และทดสอบระบบยืนยันอีเมลก่อนเปิดใช้งานจริง
