# PSD_eNGINNo 3D-VRF SLS · Ver 1.0

ระบบบริหารจัดการและวิเคราะห์ประสิทธิภาพ VRF ของอาคาร Summer LaSalle (SLS) — **แยกจาก 3D-iFM SLS** (ชื่อชีต/คอลัมน์ออกแบบให้รวมเข้า iFM ได้ภายหลัง)

| ไฟล์ | หน้าที่ |
|---|---|
| `index.html` | Frontend ไฟล์เดียว (GitHub Pages หรือ Server ของ IT) |
| `SecureCore.gs` | โมดูลความปลอดภัยกลาง eNGINNo SecureCore v1.0 (Login OTP, Session, RBAC, IDS, Audit, Backup, Hub) — ห้ามแก้ |
| `VRF_App.gs` | ส่วนเฉพาะ VRF: ชีตข้อมูล, บทบาท, load / save / readings / ingest |
| `lib/` | three.js · Chart.js · SheetJS (โหลดจาก repo เอง + SRI) — **ต้อง push โฟลเดอร์นี้ด้วย** |
| `CHANGELOG.md` | ประวัติเวอร์ชัน (Checklist C16) |

> v1.1 = แอปนำร่อง **eNGINNo Cyber-Security System** · ผลประเมิน C01–C21 อยู่ในหน้า Security & Audit (ส่งออก Excel ได้)

**ก่อน Deploy (ข้อที่ต้องทำเอง):** repo เปิด Secret scanning + Push protection (C01) · ใช้บัญชีบริษัท + Passkey/MFA (C03) · Sheet = Restricted (C09) · (แนะนำ) ตั้ง Script Property `BACKUP_FOLDER_ID` เป็นโฟลเดอร์แยก (C14)
**v1.3 (SecureCore):** ลบ `Code.gs` → วาง `SecureCore.gs` + `VRF_App.gs` → รัน `SC_setup` (แทน `setup`) → Deploy › Manage deployments › Edit › New version → ลงทะเบียนใน Security Hub แล้วใส่ `SC_HUB_URL` / `SC_HUB_KEY` → รัน `SC_hubTest` · รายละเอียดใน `INTEGRATION_GUIDE.md`

**v1.2 ระบบตรวจจับภัยคุกคาม (IDS):** อัปเดตจาก v1.1 → วาง Code.gs ใหม่ → รัน `setup()` อีกครั้ง (สร้างชีต SecEvents + อนุญาตสิทธิ์ UrlFetch) → Deploy › Manage deployments › Edit › New version · (ไม่บังคับ) Script Property `ALERT_WEBHOOK` = Incoming webhook ของ Google Chat / Teams
**เหตุฉุกเฉิน (Playbook):** หน้า Security › 🔒 Lockdown (ปิดรับผู้ใช้ทั่วไปทันที) หรือ Apps Script Editor → รัน `SC_rotatePepper()` = ทุก session / OTP / API key ใช้ไม่ได้ทันที

## ติดตั้ง (ประมาณ 10 นาที)
1. สร้าง Apps Script ใหม่ **ด้วยบัญชีบริษัท** แล้ววาง `SecureCore.gs` + `VRF_App.gs`
2. Project Settings › Time zone = **(GMT+07:00) Bangkok**
3. แก้ `adminEmail` และ `appUrl` ใน `SC_CONFIG()` ของ `VRF_App.gs` → Run ฟังก์ชัน **`SC_setup`** (สร้าง Spreadsheet `VRF_DB` (ถ้า script ไม่ได้ผูกกับชีต) + ชีตทั้งหมด + Admin คนแรก + trigger รายวัน/รายชั่วโมง)
4. Deploy › New deployment › **Web app** · Execute as: **Me** · Who has access: **Anyone** (แอปตรวจสิทธิ์เองทุกคำขอ)
5. ใส่ Web App URL (…/exec) ในบรรทัด `const GAS_URL = '';` ของ `index.html` → push ขึ้น GitHub
   *ใส่แล้วโหมดสาธิตปิดอัตโนมัติ*
6. เข้าเว็บ → ล็อกอินด้วย `ADMIN_EMAIL` (รับ OTP ทางอีเมล) → หลังบ้าน › ผู้ใช้ & สิทธิ์ › เพิ่มอีเมลทีม
7. หลังบ้าน › นำเข้า / ส่งออก › ดาวน์โหลดแม่แบบ Excel → กรอก Systems / IDU / Readings → นำเข้า
8. (ถ้ามี BMS / IoT) Security & Audit › สร้าง API key → ตั้ง Gateway ส่ง `{"action":"ingest","key":…,"rows":[…]}`

> ถ้ายังไม่ได้ใส่ `GAS_URL` จะเป็น **โหมดสาธิต**: ข้อมูลตัวอย่าง 18 ระบบ × 12 เดือน (มีระบบที่จำลองการเสื่อม 3 แบบ: คอยล์ร้อนสกปรก / น้ำยารั่ว / ฟิลเตอร์ IDU ตัน) · รหัส OTP แสดงบนจอ

## ชีตใน Google Sheets
`Users` · `Sessions`* · `OTP`* · `Audit` · `Settings` · `Systems` · `IDU` · `Alarms` · `PM` · `Readings`  (*ซ่อน + เก็บเป็น hash)
Readings: `ts, sys, kw, cap, oat, rh, hz, hp, lp, td, sh, ra, sa, sp, on, err, tms` — ต้องมีอย่างน้อย ts, sys, kw (cap = kW ความเย็น จำเป็นสำหรับ COP)

## สูตรประสิทธิภาพ
- COP = kW ความเย็น ÷ kW ไฟฟ้า (ทั้งช่วงคิดแบบ Σความเย็น ÷ Σไฟฟ้า) · EER = COP × 3.412 · kW/TR = 3.517 ÷ COP
- Part-load = kW ความเย็น ÷ ความจุพิกัด · Connection ratio = ΣIDU kW ÷ ODU kW
- IEER ภาคสนาม = COP เฉลี่ยในช่วงภาระ 100/75/50/25% ถ่วง AHRI 1230 (2 / 61.7 / 23.8 / 12.5%)
- kWh = kW × ช่วงห่างของบันทึก (ตั้งในหน้าเกณฑ์ ค่าเริ่มต้น 2 ชม.)

## VRF_ML
Linear Regression · Random Forest · Gradient Boosting (คำนวณในเบราว์เซอร์) — ทดสอบกับ 2 เดือนล่าสุดที่ไม่ได้ใช้ฝึก ·
Health Trend (เทียบตัวเอง หักผลอากาศ/ภาระ/ฤดูกาล) · ค่าผิดปกติ 14 วัน · จำลองปรับ Setpoint · ตัวจำลองเลือกเครื่อง

## ความปลอดภัย (ส่ง IT ตรวจเทียบ GP-002-2026)
ตารางการควบคุมทั้งหมดอยู่ในหน้า **Security & Audit** (ส่งออก Excel ได้) — ทำแล้วในระบบ: Invite-only @bhirajburi.co.th, OTP (hash+pepper, 5 นาที, 5 ครั้ง, 3 ครั้ง/15 นาที, lockout), Session hash + idle/absolute timeout + revoke, RBAC ที่ Server, Audit log, ตรวจค่า/กัน formula injection, CSP/no-referrer/anti-clickjacking, API key อุปกรณ์, Secrets ใน Script Properties, backup รายวัน 14 เวอร์ชัน, rotatePepper()
ยืนยันกับ IT: host ไลบรารีเอง/ใส่ SRI, HTTP security headers บน Server ของ IT, ระยะเก็บข้อมูล (PDPA)
