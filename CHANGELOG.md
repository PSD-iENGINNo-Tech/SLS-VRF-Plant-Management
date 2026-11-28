# CHANGELOG · PSD_eNGINNo 3D-VRF SLS

## 1.3.0 — 2026-11-28 · ย้ายมาใช้ eNGINNo SecureCore v1.0 (โมดูลกลาง)
- Backend แยกเป็น `SecureCore.gs` (โมดูลกลาง ใช้ร่วมทุกแอป) + `VRF_App.gs` (เฉพาะ VRF) แทน `Code.gs` เดิม
- เข้ากันได้กับข้อมูลเดิม 100%: ชีต, PEPPER, ingest key, ผู้ใช้, ประวัติ SecEvents ใช้ต่อได้ · หน้าเว็บใช้โปรโตคอลเดิม
- ใหม่: ส่งเหตุการณ์ high/critical + heartbeat + posture เข้า **eNGINNo Security Hub** (ตั้ง `SC_HUB_URL` / `SC_HUB_KEY`)
- ใหม่: ผูกผู้ใช้กับอาคาร (คอลัมน์ `buildings`) · ลบ Trigger เก่าที่ไม่มีฟังก์ชันให้อัตโนมัติ · `SC_selfCheck` ตรวจ C01–C14
- ปลอดภัยไว้ก่อน: route ที่ไม่ได้ระบุสิทธิ์ = เฉพาะ Admin
- วิธีอัปเกรด: ลบ `Code.gs` → วาง `SecureCore.gs` + `VRF_App.gs` → รัน `SC_setup` → Deploy New version
ผลทดสอบ: Attack + IDS suite 61/61 ผ่านบน SecureCore · E2E หน้าเว็บเดิมทำงานได้ไม่ต้องแก้

## 1.2.0 — 2026-11-28 · ระบบตรวจจับภัยคุกคาม (IDS) + ป้องกันตัวเองอัตโนมัติ
- ชีตใหม่ `SecEvents` = ประวัติการโจมตี (เก็บ ≥ 12 เดือน · Protect)
- 12 กฎตรวจจับ: สแกน API / token ปลอม, คำขอผิดรูปแบบ, เดา OTP, ไล่เดาอีเมลพนักงาน, OTP flood (รายคน/ทั้งระบบ), ยกระดับสิทธิ์, XSS / Formula injection, API key อุปกรณ์ผิด, อุปกรณ์ใหม่, CSP violation จากเบราว์เซอร์, การเปลี่ยนแปลงสิทธิ์ Admin
- ตอบโต้อัตโนมัติ: ล็อกอีเมล 30 นาที · ตัด session ผู้ใช้ที่ยกระดับสิทธิ์/ส่งโค้ดอันตราย (พร้อมบอกเหตุผล) · Shield 30 นาที · ปฏิเสธข้อมูลอันตรายทั้งชุด
- แจ้งเตือน: อีเมลถึง Admin ทุกคนทันที (≤1 ฉบับ/ประเภท/15 นาที) + สรุปรายวัน 02:00 · แจ้งเจ้าของบัญชีเมื่อบัญชีถูกเล็ง · Google Chat / Teams ผ่าน Script Property `ALERT_WEBHOOK`
- Admin: Lockdown (ปิดรับผู้ใช้ทั่วไปทันที), ปลดล็อกอีเมล, ปิด Shield, รับทราบเหตุการณ์, chip 🛡 ระดับภัยบน topbar, ส่งออก Excel
- โหมดสาธิต: ปุ่ม “🧪 จำลองการโจมตี”
ผลทดสอบ: Attack + IDS suite 61/61 ผ่าน · E2E: server ปฏิเสธ payload ที่ยิงตรงข้ามหน้าเว็บ · ตัด session Viewer ที่ยกระดับสิทธิ์อัตโนมัติ

## 1.1.0 — 2026-11-28 · แอปนำร่อง eNGINNo Cyber-Security System (Checklist C01–C21)
- OTP อายุ 5 นาที (เดิม 10) · ขอได้ 3 ครั้ง/15 นาที/อีเมล · ทั้งระบบไม่เกิน 60 อีเมล/ชม. (C06)
- Session อายุสูงสุด 8 ชม. (เดิม 12) · idle สูงสุดที่ตั้งได้ 120 นาที (C07)
- PEPPER ใน Script Properties ใช้ hash session / OTP / API key · `rotatePepper()` สำหรับ Playbook ยกเลิกทุก session ทันที
- Audit การเปิดดูข้อมูล (`data.view`), backup, rate-limit (C13)
- Backup 14 เวอร์ชัน + รองรับ `BACKUP_FOLDER_ID` โฟลเดอร์แยก (C14)
- ไลบรารี (three.js r128, Chart.js 4.4.1, SheetJS 0.18.5) ย้ายมาไว้ใน `lib/` + SRI sha384 · CSP ไม่อนุญาต CDN (C12)
- บัญชีสาธิตเปลี่ยนเป็น `demo.*` ไม่มีชื่อ/เบอร์โทรจริงใน repo (C02, C17)
- หน้า Security & Audit แสดงผลตาม Checklist C01–C21
- คำขอ JSON เสียตอบ "คำขอไม่ถูกต้อง" แทน error ภายใน

ผลทดสอบ: Attack suite 30/30 ผ่าน · XSS injection ทุกฟิลด์ × 16 หน้า = ไม่ทำงาน · E2E ออนไลน์ (mock Apps Script) ผ่าน · สแกนเนอร์ eNGINNo: วิกฤต 0

## 1.0.0 — 2026-11-27
- เวอร์ชันแรก: 3D VRF บนผังอาคาร SLS, ประสิทธิภาพ (COP/EER/kW/TR/IEER/Part-load), VRF_ML, หลังบ้าน, Invite-only + OTP, Google Sheets + Apps Script
