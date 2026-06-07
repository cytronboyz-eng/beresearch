---
description: Phase 4 — สังเคราะห์หลักฐานจากหลายงานวิจัย ระบุธีม research gaps และ GRADE evidence summary
argument-hint: [topic + optional: list of included papers or "use extraction data"]
allowed-tools: ["WebSearch", "WebFetch"]
---

สังเคราะห์หลักฐานวิจัยในหัวข้อ: **$ARGUMENTS**

ถ้า $ARGUMENTS ระบุ topic → สังเคราะห์จาก extraction data ที่มีอยู่ใน context นี้
ถ้าไม่มี papers ใน context → ถามผู้ใช้ว่ามีผลจาก `/be-extract` แล้วหรือยัง หรือต้องการทำ search สั้นๆ ก่อน

---

**ขั้นตอนการทำงาน:**

**ส่วนที่ 1 — Evidence Synthesis** (ใช้ agent `be-synthesis-expert`):

1. จัดกลุ่มงานวิจัยตาม study design hierarchy, population subgroups, intervention type
2. Within-group analysis — dominant finding, contradicting evidence, effect size range
3. Across-group analysis — moderating variables, context factors
4. สำหรับ qualitative evidence — thematic synthesis (Thomas & Harden): generate descriptive themes → analytic themes
5. ประเมิน consistency: Consistent / Mostly Consistent / Inconsistent / Mixed
6. สร้าง research gap map — population gaps, methodological gaps, outcome gaps, context gaps, temporal gaps
7. ให้ evidence statements พร้อม confidence ratings (GRADE / CERQual)

**ส่วนที่ 2 — Citation Intelligence** (ใช้ agent `be-citation-mapper`):

8. ยืนยัน influential papers ที่ไม่ควรพลาดจาก Semantic Scholar
9. ระบุ emerging evidence (papers ≤3 ปี ที่ citation กำลังเพิ่ม)
10. ตรวจสอบว่ามี foundational papers ที่ขาดหายจาก reading list

**ผลลัพธ์ที่คาดหวัง:**

```
## Evidence Synthesis: [Topic]

### Evidence Map
[Table: theme, n studies, design types, consistency, confidence]

### Theme-by-Theme Analysis
[For each theme: supporting studies, core finding, effect range, contradictions, confidence rating with reasoning]

### Cross-Cutting Observations
[Moderating factors, context dependencies, population subgroup differences]

### Research Gap Map
| # | Gap Type | Description | Priority |
|---|----------|-------------|----------|
| 1 | Population gap | [description] | High |
| 2 | Methodological gap | [description] | Medium |
...

### Evidence Quality Summary (GRADE)
[Table: outcome, certainty, reason for rating]

### Strongest vs. Weakest Evidence
- Strongest (High/Moderate): [what is well-established]
- Contested (Low): [what is debated]
- Absent (Very Low/None): [critical gaps]

### Papers You Might Be Missing
[From citation mapper — influential papers not yet in the review]

### Recommendations for Future Research
[Specific, actionable, gap-anchored suggestions]
```

**ตัวอย่างการใช้งาน:**
- `/be-synthesize AI-assisted diagnosis in chest X-ray`
- `/be-synthesize mindfulness for depression use extraction data`
- `/be-synthesize CRISPR cancer therapy` (จะ search สั้นๆ ถ้าไม่มี extraction data)
