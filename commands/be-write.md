---
description: Phase 5 — เขียนบทวรรณกรรมปริทัศน์ตาม PRISMA/PRISMA-ScR/ENTREQ — ระบุ type (systematic/scoping/narrative/rapid) และ section (intro/methods/results/discussion/abstract/full)
argument-hint: [type: systematic|scoping|narrative|rapid] [section: intro|methods|results|discussion|abstract|full]
allowed-tools: ["WebSearch", "WebFetch"]
---

เขียนบทวรรณกรรมปริทัศน์: **$ARGUMENTS**

**การ parse arguments:**
```
/be-write                         → systematic review, full paper
/be-write scoping                 → scoping review, full paper
/be-write narrative discussion    → narrative review, discussion section only
/be-write rapid methods           → rapid review, methods section only
/be-write systematic abstract     → systematic review, structured abstract only
```

**Review types**: `systematic` (default) | `scoping` | `narrative` | `rapid` | `integrative`
**Sections**: `full` (default) | `intro` | `methods` | `results` | `discussion` | `abstract`

---

**ขั้นตอนการทำงาน:**

1. **ระบุ review type** จาก $ARGUMENTS (default: systematic)
2. **ระบุ section** จาก $ARGUMENTS (default: full)
3. **เลือก reporting standard** ตาม review type:
   - `systematic` → PRISMA 2020 (doi.org/10.1136/bmj.n71)
   - `scoping` → PRISMA-ScR (doi.org/10.7326/M18-0850)
   - `narrative` → SANRA (Scale for the Assessment of Narrative Review Articles)
   - `rapid` → WHO Rapid Review guidelines + Cochrane Rapid Review methods
4. **อ้างอิง skill ที่เหมาะสม**:
   - systematic → `systematic-review` skill
   - scoping → `scoping-review` skill
   - rapid → `rapid-review` skill
5. **ใช้ agent `be-review-writer`** เพื่อเขียน — โดยอิงกับ:
   - Evidence จาก `/be-synthesize` ใน context (ถ้ามี)
   - Extraction data จาก `/be-extract` ใน context (ถ้ามี)
   - Search results จาก `/be-search` ใน context (ถ้ามี)
6. **ตรวจสอบ checklist compliance** — PRISMA 2020 (27 items) / PRISMA-ScR (20 items)

**Writing standards ที่ `be-review-writer` ใช้:**
- Academic prose ระดับ peer-review journal
- Hedging calibrated ตาม GRADE certainty level
- Active voice preferred (except methods: passive acceptable)
- Citations ใน format ที่ขอ (default: APA 7th)
- Word count targets per section (intro 400–600w, methods 600–900w, results 800–1500w, discussion 700–1000w)

**ผลลัพธ์ที่คาดหวัง:**
- บทวรรณกรรมที่เขียนสมบูรณ์ตาม section/type ที่ขอ
- Academic prose พร้อม citations
- Reporting checklist compliance notes
- Word count per section
- List of required tables and figures (ถ้า `full`)

**ตัวอย่างการใช้งาน:**
- `/be-write systematic full` — เขียน full systematic review
- `/be-write scoping methods` — เขียน methods section สำหรับ scoping review
- `/be-write narrative discussion` — เขียน discussion สำหรับ narrative review
- `/be-write rapid abstract` — เขียน structured abstract สำหรับ rapid review
- `/be-write` — systematic review full (default)
