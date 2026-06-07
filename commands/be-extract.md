---
description: Phase 3 — สกัดข้อมูลสำคัญจากงานวิจัยหลายชิ้นพร้อมกัน สร้าง data extraction table และ quality assessment summary
argument-hint: [comma-separated DOIs, URLs, or arXiv IDs]
allowed-tools: ["WebSearch", "WebFetch"]
---

สกัดข้อมูลจากงานวิจัยต่อไปนี้: **$ARGUMENTS**

รับ DOIs, URLs, arXiv IDs, หรือ PMIDs คั่นด้วยคอมมา
ถ้าไม่มี $ARGUMENTS ให้ถามรายการ papers ที่ผ่านการคัดกรอง (จาก `/be-screen`) ก่อน

---

**ขั้นตอนการทำงาน:**

1. **แยก identifiers** จาก $ARGUMENTS (split by comma, trim whitespace)

2. **Launch `be-paper-analyzer` สำหรับแต่ละ paper** — ทำงานพร้อมกัน (parallel) เพื่อความเร็ว

3. **สกัด fields ครบทั้งหมด** ต่อไปนี้สำหรับแต่ละ paper:
   - Study ID (Author Year)
   - Author(s), Year, Country, Journal
   - Study design (RCT, cohort, cross-sectional, qualitative, mixed-methods)
   - Sample size (N total, intervention n, control n)
   - Population characteristics (age, gender, diagnosis, setting)
   - Intervention details (type, dose, frequency, duration, delivery mode)
   - Comparator details
   - Outcome measures (instrument name, validated? primary/secondary)
   - Key results (effect sizes, 95% CIs, p-values, for each outcome)
   - Follow-up duration
   - Quality appraisal score/rating
   - Risk of bias per domain (Low/High/Unclear)
   - Funding source
   - Conflict of interest declaration
   - Notes (limitations, missing data, anomalies)

4. **รวบรวมใน master extraction table** — ready สำหรับใช้ใน systematic review

5. **สร้าง quality appraisal summary** — visual traffic-light table across all papers

**ผลลัพธ์ที่คาดหวัง:**

```
## Data Extraction Table
**N papers extracted**: [N] | **Date**: [date]

### Master Extraction Table
| Study | Design | N | Country | Population | Intervention | Comparator | Outcome | Results | Quality | RoB |
|-------|--------|---|---------|------------|-------------|------------|---------|---------|---------|-----|
| [Auth Year] | RCT | n | [country] | [pop] | [intv] | [comp] | [outcome] | ES=[x], CI=[x-x] | High | Low |
| ... | ... | ..| ... | ... | ... | ... | ... | ... | ... | ...|

### Quality Appraisal Summary (Traffic Light)
| Study | Domain 1 | Domain 2 | Domain 3 | Domain 4 | Overall |
|-------|----------|----------|----------|----------|---------|
| [Auth Year] | 🟢 Low | 🟡 Unclear | 🟢 Low | 🟢 Low | **Moderate** |
| ... | ... | ... | ... | ... | ... |

### Missing Data Flags
[List any papers where critical fields could not be extracted, with what's missing]

### Ready for Synthesis
[Confirm all papers extracted; list DOIs ready for `/be-synthesize`]
```

**ตัวอย่างการใช้งาน:**
- `/be-extract 10.1056/NEJMoa2306425, 10.1016/j.cell.2023.05.040, 2305.14314`
- `/be-extract https://pubmed.ncbi.nlm.nih.gov/35738962/, 10.1001/jama.2023.14292`
