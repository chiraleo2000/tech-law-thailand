# บล็อกกฎหมายเทคโนโลยี (Tech-Law Thailand)

สรุปและเปรียบเทียบกฎหมาย กฎระเบียบ และมาตรฐานด้านเทคโนโลยีสารสนเทศ (IT & Digital Law) ของไทย
ฉบับใหม่ล่าสุด เป็นภาษาไทย เหมาะสำหรับฝ่ายเทคนิค (CTO/CISO/Dev) ฝ่ายกฎหมาย/DPO และฝ่ายสื่อสารองค์กร

## 🌐 เข้าชมเว็บไซต์ (GitHub Pages)

**<https://chiraleo2000.github.io/tech-law-thailand/>**

- ซอร์สโค้ด: <https://github.com/chiraleo2000/tech-law-thailand>
- เว็บเป็นไซต์สถิต (static) อ่านข้อมูลจาก `data/manifest.json` และ `data/{YYYY-MM-DD}/content.json`
- Deploy อัตโนมัติด้วย GitHub Actions (`.github/workflows/deploy.yml`) ทุกครั้งที่ push เข้า `main`

## เนื้อหาในแต่ละบทความ

หนึ่งกฎหมาย/กฎระเบียบ = หนึ่งบทความ ประกอบด้วย

- สรุปสาระสำคัญและตารางเปรียบเทียบ "เดิม vs ใหม่"
- ภาพอินโฟกราฟิก 9:16 และแผนผังความสัมพันธ์ (กฎหมาย ↔ บริษัทไอที ↔ ประชาชน)
- ข้อความโพสต์โซเชียล และแหล่งอ้างอิงทางการ
- ไฟล์ PDF รายหัวข้อและ PDF รวมรายรอบวันที่

## โครงสร้างโปรเจกต์

```
index.html, js/, assets/          เว็บ GitHub Pages
data/manifest.json                สารบัญ (เพิ่มอย่างเดียว ใหม่ → เก่า)
data/{YYYY-MM-DD}/
  content.json                    เนื้อหาบทความของรอบวันนั้น
  images/                         ภาพอินโฟกราฟิก / แผนผัง
  pdfs/{NN}-{ชื่อ}.pdf            PDF รายหัวข้อกฎหมาย
  {YYYY-MM-DD}_tech-law.pdf       PDF รวมทั้งรอบ
Documents/รอบวันที่_{YYYY-MM-DD}/  ชุดอ่านแยก (Word, draw.io, PNG, PDF, zip)
_ประวัติกฎหมายที่ประมวลผลแล้ว.json  ประวัติกันประมวลผลซ้ำ
claude_schedule_prompts.txt       prompt/skill ของ schedule อัตโนมัติ
```

## สคริปต์หลัก

| ไฟล์ | หน้าที่ |
| :--- | :--- |
| `ingestor.py` | แปลงโฟลเดอร์ `Documents/รอบวันที่_*` เป็น `data/{วันที่}/content.json` |
| `update-manifest.py` | เพิ่มรายการใน `manifest.json` แบบเพิ่มอย่างเดียว |
| `build-tech-law-pdfs.py` | สร้าง PDF รายหัวข้อและรายรอบลง `data/` |
| `stage-newest-for-push.py` | stage เฉพาะไฟล์ใหม่/ที่เปลี่ยน ไม่ stage การลบ |
| `PUSH.bat` | ingest → manifest → PDF → push (newest-only) → prune ท้องถิ่น |
| `prune-local-old-news.py` | ลบข้อมูลท้องถิ่นเก่ากว่า 180 วัน (ไม่กระทบ GitHub) |
| `DailyPush.ps1` / `Register-DailyPushSchedule.ps1` | งาน Task Scheduler ทุกวัน 14:30 น. |
| `check_pages_refs.py` | ตรวจไฟล์อ้างอิงของเว็บก่อน deploy |

## การใช้งานในเครื่อง

```powershell
pip install -r requirements.txt
npm install
npm test                                              # ทดสอบเว็บ (vitest)
python -m http.server 8000                            # เปิด http://localhost:8000
python build-tech-law-pdfs.py --date 2026-11-17       # สร้าง PDF ของรอบนั้น
python prune-local-old-news.py --days 180 --dry-run   # ดูว่าจะลบอะไรในเครื่อง
```

> การสร้าง PDF ใช้ `fpdf2` และฟอนต์ไทยของ Windows (Leelawadee UI / Tahoma)

## นโยบายข้อมูล

- **Push เฉพาะของใหม่/ที่แก้ไข** ข้อมูลเก่าที่ไม่เปลี่ยนไม่ต้อง push ซ้ำ
- **ในเครื่องเก็บ 180 วัน** ข้อมูลเก่ากว่านั้นถูกลบเฉพาะบนเครื่องเพื่อประหยัดพื้นที่ ใช้ `skip-worktree` ไม่ commit การลบ
- **บน GitHub / Pages เก็บประวัติครบถ้วนตลอด** เว็บแสดงเนื้อหาย้อนหลังได้เสมอ

## ข้อสงวนสิทธิ์

เนื้อหาเป็นการสรุปเพื่อให้ความรู้ ไม่ใช่คำปรึกษาทางกฎหมาย ควรตรวจสอบกับตัวบทฉบับทางการ
(ราชกิจจานุเบกษา / ระบบกลางทางกฎหมาย) ก่อนนำไปใช้ ร่างกฎหมายที่ระบุว่า "(ร่าง)" ยังไม่มีผลบังคับใช้
