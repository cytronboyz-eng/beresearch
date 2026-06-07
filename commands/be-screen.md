---
description: Phase 2 — คัดกรองงานวิจัยตาม inclusion/exclusion criteria สร้าง screening log และ IC/EC table
argument-hint: [criteria description, or list papers to screen]
allowed-tools: ["WebSearch", "WebFetch"]
---

คัดกรองงานวิจัยตาม criteria: **$ARGUMENTS**

ถ้าไม่มี $ARGUMENTS หรือยังไม่มี criteria ให้รวบรวมข้อมูลต่อไปนี้ก่อน:

```
Inclusion Criteria:
- Population (IC1): [ใคร — อายุ, การวินิจฉัย, ประชากร, ประเทศ]
- Intervention/Concept (IC2): [อะไร — ประเภท, dose, ระยะเวลา]
- Outcome (IC3): [ผลลัพธ์อะไร — validated measure?]
- Study design (IC4): [RCT only? observational included? qualitative?]
- Language (IC5): [ภาษาอะไรบ้าง]
- Date range (IC6): [ปีไหนถึงปีไหน]

Exclusion Criteria:
- EC1: [Case reports, editorials, letters — ถ้าไม่ต้องการ]
- EC2: [Animal studies — ถ้าต้องการเฉพาะ human]
- EC3: [Conference abstracts without full text]
- EC4: [Other specific exclusions]
```

---

**ขั้นตอนการทำงาน:**

1. **สร้าง screening form** — IC1–IC6 และ EC1–EC4 ที่ชัดเจน, measurable, และ non-overlapping

2. **Title/Abstract screening** — สำหรับแต่ละ paper:
   - ตรวจ title และ abstract ว่าตรง IC ทั้งหมดหรือไม่
   - ถ้าชัดเจนว่าไม่ผ่าน → EXCLUDE พร้อม reason
   - ถ้าไม่แน่ใจ → UNCERTAIN → ต้องดู full text

3. **Full-text screening** (สำหรับ papers ที่ผ่าน title/abstract หรือ UNCERTAIN):
   - ใช้ agent `be-paper-analyzer` เพื่อ retrieve และตรวจสอบ full text
   - ระบุเหตุผลการ exclude ที่ชัดเจนสำหรับทุก paper ที่ exclude ที่ขั้นตอนนี้

4. **สร้าง screening log** — ตารางแสดงผลการคัดกรองทุก paper

**ผลลัพธ์ที่คาดหวัง:**

```
## Screening Results

### Inclusion/Exclusion Criteria Applied
| Criterion | Description |
|-----------|-------------|
| IC1 | [description] |
| IC2 | [description] |
| EC1 | [description] |
...

### PRISMA Numbers
- Title/abstract screened: N
- Excluded at title/abstract: n (reason breakdown)
- Full texts retrieved: n
- Excluded at full text: n (reason breakdown)
- **Included**: n

### Screening Log
| # | Title (short) | IC met | EC triggered | Decision | Reason for exclusion |
|---|---------------|--------|-------------|----------|---------------------|
| 1 | [title]       | IC1-4  | —           | ✅ INCLUDE | — |
| 2 | [title]       | IC1,2  | EC2 (animal)| ❌ EXCLUDE | Animal study |
| 3 | [title]       | IC1-4  | —           | ⚠️ UNCERTAIN | Abstract only available |

### Papers for Full Inclusion
[List of DOIs/IDs ready for `/be-extract`]
```

**ตัวอย่างการใช้งาน:**
- `/be-screen RCT only, adults 18+, Thai population, last 10 years`
- `/be-screen` (ไม่มี argument → จะถาม criteria)
