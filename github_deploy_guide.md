# วิธี Deploy Quiz ขึ้น GitHub Pages (สำหรับมือใหม่)

> ใช้เวลาประมาณ 10–15 นาที ไม่ต้องเขียนโค้ด ทำผ่านหน้าเว็บได้เลย

---

## สิ่งที่ต้องมีก่อน

- บัญชี GitHub (ถ้ายังไม่มี → สมัครฟรีที่ github.com)
- ไฟล์ในโฟลเดอร์ `SisFest2026_Package/` บนเครื่อง ได้แก่:
  - `sisfest_quiz.html`
  - โฟลเดอร์ `Mascot/`
  - โฟลเดอร์ `Logo/`

---

## ขั้นตอนที่ 1 — สร้าง Repository ใหม่

1. เปิด [github.com](https://github.com) แล้ว Login
2. กดปุ่ม **"New"** (สีเขียว) มุมซ้ายบน หรือกดที่ไอคอน **+** แล้วเลือก "New repository"
3. ตั้งชื่อ Repository ว่า `sisfest2026-quiz` (หรืออะไรก็ได้ที่อยากได้)
4. ตั้งเป็น **Public** (สำคัญ — ถ้า Private จะใช้ Pages ไม่ได้ในแผนฟรี)
5. **ไม่ต้องติ๊ก** Add a README file
6. กด **"Create repository"**

---

## ขั้นตอนที่ 2 — อัปโหลดไฟล์

### วิธีที่ง่ายที่สุด: ลากไฟล์

1. หน้า Repository ที่เพิ่งสร้าง จะมีลิงก์เล็กๆ ว่า "uploading an existing file" — กดที่นั้น
2. เปิดโฟลเดอร์ `SisFest2026_Package/` บนเครื่อง
3. **เลือกทุกอย่าง** (Cmd+A บน Mac / Ctrl+A บน Windows) แล้วลากมาวางในหน้าต่างอัปโหลดของ GitHub

   > ⚠️ ต้องอัปโหลด **ทั้งโฟลเดอร์** `Mascot/` และ `Logo/` ด้วย ไม่งั้นรูปจะไม่ขึ้น

4. เลื่อนลงมา ใส่ commit message เช่น `"first upload"` แล้วกด **"Commit changes"**

> **หมายเหตุ:** ถ้า GitHub ไม่ยอมอัปโหลดโฟลเดอร์ผ่าน drag & drop ให้ใช้วิธีสำรองด้านล่าง

### วิธีสำรอง: GitHub Desktop (แนะนำถ้าไม่คุ้นกับ terminal)

1. ดาวน์โหลด [GitHub Desktop](https://desktop.github.com) และ Login
2. เลือก **File → Add Local Repository** แล้วเลือกโฟลเดอร์ `SisFest2026_Package/`
   (ถ้ามีแจ้ง "not a git repository" ให้กด "create a repository here")
3. กด **"Publish repository"** → ตั้งชื่อ → ติ๊ก "Public" → กด Publish
4. เสร็จ! โฟลเดอร์ทั้งหมดจะถูกอัปโหลดพร้อมกัน

---

## ขั้นตอนที่ 3 — เปิด GitHub Pages

1. ใน Repository กดที่แท็บ **"Settings"** (มุมขวาบน)
2. เมนูซ้าย เลือก **"Pages"**
3. ใต้หัวข้อ **"Branch"** เลือก **`main`** จาก dropdown แรก
4. Folder ให้เลือก **`/ (root)`**
5. กด **"Save"**
6. รอสักครู่ (1–3 นาที) GitHub จะสร้าง URL ให้อัตโนมัติ

---

## ขั้นตอนที่ 4 — เปิด URL

- หลังกด Save ให้ Refresh หน้า Settings → Pages
- จะเห็นกล่องสีเขียว บอกว่า **"Your site is live at..."**
- URL จะประมาณนี้:
  ```
  https://[ชื่อ GitHub ของคุณ].github.io/sisfest2026-quiz/sisfest_quiz.html
  ```
- กด URL นั้น ควิซจะเปิดบนเบราว์เซอร์เลย 🎉

---

## แชร์ให้คนอื่น

URL นั้นสาธารณะ — ใครก็เปิดได้จากมือถือหรือคอมพิวเตอร์  
ลอง copy ไปวางใน Line หรือ IG Story ได้เลย

---

## ถ้าแก้ไขไฟล์ในภายหลัง

- ถ้าใช้ GitHub Desktop: แก้ไฟล์บนเครื่อง → กด "Commit to main" → กด "Push origin"
- ถ้าอัปโหลดผ่านเว็บ: ไปที่ไฟล์ใน Repo → กดปุ่มดินสอ (Edit) หรืออัปโหลดไฟล์ใหม่ทับ
- GitHub Pages จะ update อัตโนมัติภายใน 1–2 นาที

---

## คำถามที่พบบ่อย

**Q: URL จะเปลี่ยนไหมถ้า rename repo?**  
A: เปลี่ยนครับ ควรตั้งชื่อให้แน่ใจก่อน

**Q: ใช้ custom domain เช่น sisfest.com ได้ไหม?**  
A: ได้ — ใน Settings → Pages มีช่อง "Custom domain" ใส่โดเมนที่มีได้เลย

**Q: ไฟล์ Mascot/Logo ต้องอัปโหลดด้วยไหม?**  
A: ต้องครับ — quiz ใช้ path `Mascot/SIS FEST Element-01-xx.png` และ `Logo/SIS FEST-Main Logo.png` โดยตรง
