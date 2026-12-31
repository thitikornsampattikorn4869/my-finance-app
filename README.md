# คู่มืออัปเกรดเป็น V1.0.3 (แก้ Safari/iPhone ซิงก์ไม่สำเร็จหลังกดบันทึก)

## สิ่งที่แก้ไขใน V1.0.3
- เปลี่ยนการบันทึก/ลบ/อัปเดตงบจาก `POST` เป็น `GET` ที่รองรับ 302 Redirect ของ Google Apps Script ได้สมบูรณ์ 100% บน **iPhone Safari PWA, Mac Safari และ Chrome** แก้อาการขึ้น `ซิงก์ไม่สำเร็จ (เก็บในเครื่องไว้ให้แล้ว)`

## ขั้นตอนอัปเดต (ต้องอัปเดตทั้ง 2 จุด)
1. **อัปเดต `Code.gs` ใน Google Sheets:**
   - เปิด Google Sheets → **Extensions → Apps Script**
   - ก๊อปโค้ดจาก `00_LATEST/backend/Code.gs` วางทับทั้งหมด → กด **Save**
   - กด **Deploy → Manage deployments → กดรูปดินสอ (Edit)** → เลือก **New version** → กด **Deploy** *(ใช้ URL เดิมได้ทันที)*
2. **อัปเดต `index.html` และ `sw.js` บน GitHub Pages:**
   - อัปโหลด `index.html` และ `sw.js` จากโฟลเดอร์ `00_LATEST` บนเดสก์ท็อป Mac ทับของเดิมใน GitHub Repository → กด **Commit changes**
