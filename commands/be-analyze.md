---
description: Phase 2 — วิเคราะห์งานวิจัยเดี่ยวจาก DOI, URL, หรือ arXiv ID อย่างละเอียด พร้อม PICO, quality appraisal และ inclusion decision
argument-hint: [DOI, URL, arXiv ID, or PMID]
allowed-tools: ["WebSearch", "WebFetch"]
---

วิเคราะห์งานวิจัยต่อไปนี้อย่างละเอียด: **$ARGUMENTS**

**การแปลง identifier:**
- ถ้า $ARGUMENTS เป็น arXiv ID (เช่น `2310.01848`) → ใช้ `https://arxiv.org/abs/2310.01848`
- ถ้าเป็น PMID (ตัวเลขล้วน เช่น `35738962`) → ใช้ PubMed: `https://pubmed.ncbi.nlm.nih.gov/35738962/`
- ถ้าเป็น DOI (เช่น `10.1038/s41586-023-06792-0`) → ใช้ `https://doi.org/10.1038/...`
- ถ้าเป็น URL ให้ใช้ตามที่ให้มาเลย
- ถ้าเป็นชื่อ paper ให้ค้นหา DOI ก่อนผ่าน Semantic Scholar

---

**ขั้นตอนการทำงาน:**

ใช้ agent `be-paper-analyzer` เพื่อ:

1. ดึงเนื้อหา paper จาก identifier ที่ให้
2. วิเคราะห์ครอบคลุม 10 มิติ:
   - **PICO Framework** — Population, Intervention, Comparator, Outcomes, Setting
   - **Methods** — Study design, sample size & calculation, instruments, analysis method
   - **Results** — Key findings, effect sizes, CIs, p-values, clinical significance
   - **Quality Appraisal** — เลือก checklist ตาม study design (Cochrane RoB 2 / Newcastle-Ottawa / CASP / QUADAS-2)
   - **Risk of Bias** — แต่ละ domain พร้อม justification
3. ให้คะแนนคุณภาพโดยรวมตาม GRADE (High / Moderate / Low / Critically Low)
4. สรุป Extraction Summary — ข้อมูลที่พร้อมใส่ใน data extraction form
5. ให้ Inclusion Decision — Include / Exclude / Conditional พร้อมเหตุผลชัดเจน

**ผลลัพธ์ที่คาดหวัง:**
- Full structured analysis ตาม output template ของ `be-paper-analyzer`
- PICO table
- Quality appraisal table พร้อม domain ratings
- Risk of bias summary
- Extraction-ready data summary
- Inclusion decision พร้อมเหตุผล

**ตัวอย่างการใช้งาน:**
- `/be-analyze 10.1038/s41586-023-06792-0`
- `/be-analyze https://arxiv.org/abs/2310.01848`
- `/be-analyze 35738962`
- `/be-analyze https://www.thelancet.com/journals/lancet/article/...`
