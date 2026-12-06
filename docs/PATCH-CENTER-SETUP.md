# Retro Translate TH — Patch Center V1.0

## เปิดเว็บไซต์
1. GitHub Repository → Settings → Pages → Build and deployment → Deploy from a branch.
2. เลือก branch `patch-center-v1` และ folder `/docs` แล้ว Save. อย่าเปลี่ยนการตั้งค่าหากมีเว็บไซต์เดิมที่ต้องการเก็บไว้.
3. เมื่อ GitHub รายงานว่า deploy สำเร็จ เปิด URL ที่แสดงใน Settings → Pages.

## เชื่อม Google Sheets
1. ดาวน์โหลด games-template.csv และ Import เข้า Google Sheets ใหม่ (เฉพาะข้อมูลที่เผยแพร่สาธารณะได้).
2. ใช้หัวตารางเดิมทั้งหมด ตั้งค่า CRC32 เป็นข้อความ (Plain text) และวันที่ YYYY-MM-DD.
3. สถานะ Release/Beta เปิดปุ่มดาวน์โหลดเมื่อมี URL Drive; Testing/Demo ไม่เปิดดาวน์โหลด.
4. จัดเก็บเฉพาะแพตช์ที่มีสิทธิ์เผยแพร่ใน Drive ตั้ง Anyone with the link / Viewer รายไฟล์ และนำลิงก์แชร์ใส่ download_url. ทดสอบจากหน้าต่างไม่ระบุตัวตน.
5. File → Share → Publish to web → เลือกชีตเดียว → CSV → Publish. ข้อมูลในชีตนี้จะเป็นสาธารณะ.
6. นำ URL CSV ไปใส่ค่า sheetCsvUrl ใน CONFIG ใน docs/index.html บน branch patch-center-v1. ใส่ URL Google Forms ใน bugReportUrl ได้ตามต้องการ.
7. บันทึก commit แล้วทดสอบโหลดข้อมูลจริงผ่าน URL เว็บไซต์. หาก CSV ถูกบล็อกโดย CORS หรือสิทธิ์เข้าถึง หน้าเว็บจะแจ้งข้อผิดพลาดและแสดงตัวอย่างโดยไม่เปิดดาวน์โหลด. ทางเลือกถัดไปคือ Apps Script JSON endpoint ที่ตรวจสอบ CORS แล้ว.
8. cover_url ต้องเป็น HTTPS URL ที่เปิดภาพได้โดยตรง ไม่ใช่ลิงก์หน้า preview ของ Drive. ใช้ภาพที่มีสิทธิ์เผยแพร่.

## ขอบเขต
- Responsive dark UI, ค้นหา/กรอง/เรียง, รายละเอียด/Changelog, Google Drive links, Google Sheets CSV reader, CRC32 local checker.
- ข้อมูลตัวอย่างไม่ได้ยืนยันสถานะการเผยแพร่จริง ปุ่มดาวน์โหลดปิดทั้งหมดจนกว่าจะเชื่อมฐานข้อมูล.
- ยังไม่รวม online BPS/IPS patcher, admin login และระบบนับดาวน์โหลด.
- ไม่ต้องเก็บ token หรือรหัสผ่านใน repository สาธารณะ.
- ทดสอบ CSV จริง, ลิงก์ Drive และการ deploy หลังตั้งค่า; ยังไม่ได้ยืนยันด้วยเบราว์เซอร์จริง.
