---
description: Phase 1 — ค้นหาวรรณกรรมเชิงวิชาการจากหลายฐานข้อมูลพร้อมกัน สร้าง search strategy และ PRISMA yield table
argument-hint: [topic or research question]
allowed-tools: ["WebSearch", "WebFetch"]
---

ค้นหาวรรณกรรมเชิงวิชาการในหัวข้อ: **$ARGUMENTS**

ถ้าไม่มี $ARGUMENTS ให้ถามผู้ใช้ก่อนว่า:
1. หัวข้อวิจัยคืออะไร
2. Population / กลุ่มเป้าหมายคือใคร (PICO: P)
3. Intervention หรือ Concept หลักคืออะไร (PICO: I/C)
4. ผลลัพธ์ที่สนใจคืออะไร (PICO: O)
5. ต้องการ study design ประเภทใด (RCT, observational, qualitative, ทุกประเภท)

---

**ขั้นตอนการทำงาน:**

ใช้ agent `be-literature-searcher` เพื่อดำเนินการต่อไปนี้:

1. วิเคราะห์หัวข้อและสร้าง PICO/SPIDER framework
2. ออกแบบ Boolean search string พร้อม MeSH terms และ synonyms
3. ค้นหาจากฐานข้อมูลต่อไปนี้พร้อมกัน:
   - PubMed (via E-utilities API)
   - arXiv (via arXiv API)
   - Semantic Scholar (via API)
   - Google Scholar (via WebSearch)
   - IEEE Xplore (via WebSearch)
   - ERIC — ถ้า topic เกี่ยวกับ education หรือ learning
4. รายงาน yield ต่อฐานข้อมูลในรูปแบบ PRISMA table
5. Deduplicate ผลลัพธ์โดยใช้ DOI และ title similarity
6. จัดอันดับ papers ตาม relevance และ citation count

**ผลลัพธ์ที่คาดหวัง:**
- Search string ที่ reproducible (คัดลอกได้)
- PRISMA-compatible yield table (records per database, duplicates removed, for screening)
- รายการ top 15–20 papers ที่ relevant พร้อม abstract สั้น, DOI, citation count
- MeSH terms และ synonyms แนะนำสำหรับ search เพิ่มเติม
- คำแนะนำสำหรับ manual search (journals, conference proceedings)

**ตัวอย่างการใช้งาน:**
- `/be-search deep learning for ECG classification`
- `/be-search AI tools in Thai secondary education`
- `/be-search mindfulness intervention anxiety disorder`
- `/be-search CRISPR gene editing cancer therapy`
