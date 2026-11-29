# ai-log/

เก็บบทสนทนากับ AI **ทั้งหมด** ของงานนี้ไว้ในโฟลเดอร์นี้ แชตละ 1 ไฟล์ ข้อความแรกของทุกแชตต้องเป็น tutor prompt ของรายวิชา
tutor prompt และระดับคำถาม L0–L3: https://github.com/kasikrit/310-126-OOP-2-69-student/blob/main/AI-tutor-prompt.md

## วิธี export
วิธีที่ง่ายที่สุด: เมื่อคุยกับ AI เสร็จ ให้ **สั่ง AI ส่งบทสนทนาทั้งหมดกลับมาเป็น Markdown คำต่อคำ** แล้วคัดลอกไปบันทึกเป็นไฟล์ (ข้อความที่สั่ง export ไม่จัดระดับ ไม่มีผลต่อคะแนนระดับคำถาม)

### ขั้นที่ 1: วาง export prompt เป็นข้อความสุดท้ายของแชต (คัดลอกทั้งกล่อง)

```text
Export our whole conversation as ONE Markdown code block, word for word.
1. Start the code block with four backticks (````) so code inside it does not break it.
2. Start from my very first message (the tutor prompt) and end with the message just before this one.
3. Put "## Me" before each of my messages and "## AI" before each of your replies, in order.
4. Copy the text exactly: do not summarize, shorten, translate, fix, or skip anything,
   including code, error messages, and your refusals. Do not add comments of your own.
5. If it is too long for one reply, split it into Part 1, Part 2, ... and wait until I type "next".
```

### ขั้นที่ 2: คัดลอกและบันทึกเป็นไฟล์
1. กดปุ่ม **Copy** ที่มุมของ code block ที่ AI ตอบกลับมา (ถ้าแบ่งเป็นหลายส่วน ให้พิมพ์ `next` แล้วคัดลอกทุกส่วนต่อกันในไฟล์เดียว)
2. ใน VS Code คลิกขวาที่โฟลเดอร์ `ai-log` ของงานนั้น → **New File** → ตั้งชื่อ `<เครื่องมือ>-<ปี ค.ศ.>-<เดือน>-<วัน>.md` เช่น `gemini-2026-12-05.md` แล้ววาง (Ctrl+V / Cmd+V) และบันทึก (Ctrl+S / Cmd+S)
3. ไฟล์ต้องอยู่ใน `<งาน>/ai-log/` ตรง ๆ (เช่น `Assignment1/ai-log/gemini-2026-12-05.md`) **ห้ามสร้างโฟลเดอร์ซ้อน** เช่น `ai-log/ai-log/`
4. แชตละ 1 ไฟล์ ห้ามตัดหรือแก้ข้อความ

### ขั้นที่ 3: ตรวจไฟล์ก่อน commit (3 ข้อ)
1. ข้อความแรกต่อจาก `## Me` เป็น tutor prompt **ครบทั้งกล่อง** ("You are my tutor ..." ถึง "Reply \"Tutor mode on\" ...")
2. จำนวนหัวข้อ `## Me` เท่ากับจำนวนข้อความที่เราพิมพ์จริงในแชต (ไม่นับข้อความที่สั่ง export)
3. ข้อความ `## AI` สุดท้ายตรงกับคำตอบสุดท้ายในหน้าแชต และไม่มีคำว่า "สรุป" หรือ "summary" ที่ AI แต่งขึ้นเอง

ตัวอย่างไฟล์ที่ถูกต้อง (ย่อ):

```text
## Me
You are my tutor for the course 310-126 Object-Oriented Programming (Java).
... (tutor prompt ครบทั้งกล่อง)

## AI
Tutor mode on ...

## Me
super(name) ในคลาสลูกของฉันขึ้น error ... ควรเริ่มดูตรงไหน

## AI
...
```

### ถ้าไฟล์ไม่ผ่านการตรวจ 3 ข้อ (AI ตัดหรือสรุปเอง) ใช้วิธีสำรอง
- **ทุกเครื่องมือบนเว็บ:** คลิกในหน้าแชต กด Ctrl+A / Cmd+A แล้ว Ctrl+C / Cmd+C วางลงไฟล์ `.md` แล้วพิมพ์ `## Me` และ `## AI` คั่นหน้าข้อความแต่ละข้อเอง ลบเมนูของหน้าเว็บที่ติดมาได้ แต่ห้ามแก้ข้อความบทสนทนา
- **Gemini:** ใต้คำตอบ เลือก Share & export → **Export to Docs** แล้วใน Google Docs เลือก File → Download → **Markdown (.md)**
- **ใช้ ChatGPT Project / Gemini Gem / Claude Project:** หน้าแชตอาจแสดง tutor prompt แบบย่อ ต้อง **วาง tutor prompt ทั้งกล่องเป็นข้อความแรกของแชต** ทุกครั้ง ไม่ใช่แนบเป็นไฟล์ (ไฟล์แนบไม่ปรากฏใน log)

### ข้อกำหนด
- **ส่งได้เฉพาะไฟล์ข้อความ `.md` หรือ `.txt` เท่านั้น** ห้ามส่ง PDF, รูปภาพ (screenshot) และไฟล์ export ดิบ (zip จากเมนู Export data, JSONL, โฟลเดอร์ session) เหตุผล: PDF ที่สั่งพิมพ์จากหน้าแชต (เช่น Microsoft Print to PDF) มักออกมาเป็นหน้าว่างหรือเป็นรูปที่ค้นข้อความไม่ได้ และไฟล์ดิบมีข้อมูลส่วนตัว (อีเมล, การตั้งค่า, path ในเครื่อง) ติดมา ส่งรูปแบบอื่น = ข้อ tutor prompt / log (10 คะแนน) ได้ไม่เกินครึ่ง และถ้าเปิดอ่านบทสนทนาไม่ได้ จะถือว่าไม่มี log
- ไม่ใช้ AI เลย: สร้างไฟล์ `ai-log/NONE.md` เขียนว่า "งานนี้ไม่ได้ใช้ AI" แล้ว **TA เรียก viva ทุกคน** และใช้คะแนน viva เป็นคะแนนส่วนการเรียนรู้ 50 คะแนน (แทนการตรวจ `ai-log/`)
