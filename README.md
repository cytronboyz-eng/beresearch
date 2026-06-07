# BeResearch — Claude Code Plugin for Literature Review

> Research tools plugin สำหรับการ**ทบทวนวรรณกรรมงานวิจัย** ด้วย AI — ค้นหา วิเคราะห์ คัดกรอง สกัดข้อมูล สังเคราะห์ เขียน และจัด citations อย่างเป็นระบบ

---

## การติดตั้ง

```bash
# ติดตั้งจาก GitHub
/plugin install beresearch@cytronboyz-eng

# หรือจาก URL โดยตรง
/plugin install beresearch@https://github.com/cytronboyz-eng/beresearch.git
```

---

## ภาพรวม Workflow (6 Phases)

```
Phase 1: /be-search [topic]            → ค้นหา multi-database (PubMed, Scopus, arXiv, IEEE, Scholar)
Phase 2: /be-analyze [doi/url]         → วิเคราะห์ paper เดี่ยว + quality appraisal
         /be-screen [criteria]         → คัดกรอง inclusion/exclusion criteria
Phase 3: /be-extract [dois]            → สกัดข้อมูล + quality assessment (parallel)
Phase 4: /be-synthesize [topic]        → สังเคราะห์ evidence + research gaps + GRADE
Phase 5: /be-write [type] [section]    → เขียนบทวรรณกรรม (systematic/scoping/narrative/rapid)
Phase 6: /be-cite [style] [dois]       → จัด references (APA 7th/Vancouver/BibTeX/RIS)
```

---

## Agents

| Agent | Model | หน้าที่ | Framework |
|-------|-------|---------|-----------|
| `be-literature-searcher` | Opus | ค้นหา multi-database | PICO, Boolean search, PRISMA yield |
| `be-paper-analyzer` | Opus | วิเคราะห์ paper เดี่ยว | RoB 2, Newcastle-Ottawa, CASP, GRADE |
| `be-synthesis-expert` | Opus | สังเคราะห์งานวิจัย | SWiM, Thomas & Harden, CERQual |
| `be-citation-mapper` | Sonnet | Citation network analysis | Semantic Scholar API, bibliometrics |
| `be-review-writer` | Opus | เขียนบทวรรณกรรม | PRISMA 2020, PRISMA-ScR, ENTREQ |

---

## Commands

### `/be-search [topic]`
ค้นหาวรรณกรรมจากหลายฐานข้อมูลพร้อมกัน

```bash
/be-search deep learning for Thai language processing
/be-search mindfulness intervention anxiety disorder RCT
/be-search CRISPR gene editing cancer therapy 2020-2024
```

**Output**: Search string, PRISMA yield table, top 15–20 papers with abstracts

---

### `/be-analyze [doi/url/arxiv-id/pmid]`
วิเคราะห์งานวิจัยเดี่ยวอย่างละเอียด

```bash
/be-analyze 10.1038/s41586-023-06792-0
/be-analyze https://arxiv.org/abs/2310.01848
/be-analyze 35738962
```

**Output**: PICO table, methods summary, results, quality appraisal, risk of bias, inclusion decision

---

### `/be-screen [criteria]`
คัดกรองรายการ papers ตาม inclusion/exclusion criteria

```bash
/be-screen RCT only, adults 18+, English or Thai, 2015-2024
/be-screen           # → จะถาม criteria ก่อน
```

**Output**: Screening log, PRISMA numbers, IC/EC table

---

### `/be-extract [dois]`
สกัดข้อมูลจาก papers หลายชิ้นพร้อมกัน

```bash
/be-extract 10.1056/NEJMoa2306425, 10.1001/jama.2023.14292, 2305.14314
```

**Output**: Master data extraction table, quality summary (traffic light), missing data flags

---

### `/be-synthesize [topic]`
สังเคราะห์หลักฐานและระบุ research gaps

```bash
/be-synthesize AI-assisted chest X-ray diagnosis
/be-synthesize mindfulness for depression use extraction data
```

**Output**: Evidence map, thematic synthesis, research gap map, GRADE summary, citation intelligence

---

### `/be-write [type] [section]`
เขียนบทวรรณกรรมปริทัศน์

```bash
/be-write systematic full          # Full systematic review
/be-write scoping methods          # Methods section สำหรับ scoping review
/be-write narrative discussion     # Discussion section
/be-write rapid abstract           # Structured abstract
/be-write                          # Systematic review full (default)
```

**Review types**: `systematic` (default) | `scoping` | `narrative` | `rapid` | `integrative`
**Sections**: `full` (default) | `intro` | `methods` | `results` | `discussion` | `abstract`

**Output**: Academic prose ระดับ peer-review, PRISMA checklist compliance, word counts

---

### `/be-cite [style] [dois]`
จัดการ citations และ reference list

```bash
/be-cite apa 10.1038/s41586-023-06792-0, 35738962
/be-cite bibtex 2305.14314, 2310.01848
/be-cite vancouver 10.1056/NEJMoa2306425
/be-cite 10.1016/j.cell.2023.05.040     # APA default
```

**Styles**: `apa` (APA 7th, default) | `vancouver` (ICMJE) | `bibtex` | `ris`
**Sources**: CrossRef API + PubMed E-utils + arXiv API

---

## Skills (Auto-activated)

| Skill | Triggers | Methodology |
|-------|---------|-------------|
| `systematic-review` | "systematic review", "PRISMA", "SLR", "PROSPERO" | PRISMA 2020 — 8 phases |
| `scoping-review` | "scoping review", "evidence map", "PRISMA-ScR" | JBI/Arksey & O'Malley — 6 steps |
| `rapid-review` | "rapid review", "evidence brief", "quick synthesis" | WHO Rapid Review — 4 weeks |

---

## ตัวอย่าง Full Workflow

### Systematic Review จาก ศูนย์เริ่ม

```bash
# 1. ค้นหา
/be-search deep learning ECG arrhythmia classification 2018-2024

# 2. คัดกรอง
/be-screen RCT and observational, humans only, English or Thai

# 3. วิเคราะห์ paper ที่น่าสนใจ
/be-analyze 10.1038/s41591-019-0869-3

# 4. สกัดข้อมูลทุก paper ที่ผ่าน
/be-extract 10.1038/s41591-019-0869-3, 10.1016/j.jelectrocard.2022.07.014, 2205.12345

# 5. สังเคราะห์
/be-synthesize deep learning ECG classification

# 6. เขียน
/be-write systematic full

# 7. จัด references
/be-cite apa 10.1038/s41591-019-0869-3, 10.1016/j.jelectrocard.2022.07.014
```

---

## Supported Databases

| Database | Access Method |
|----------|--------------|
| PubMed / MEDLINE | E-utilities API (free) |
| arXiv | arXiv API (free) |
| Semantic Scholar | S2 Graph API (free) |
| Google Scholar | WebSearch |
| IEEE Xplore | WebSearch |
| ERIC | WebSearch |
| CrossRef | CrossRef API (free, for metadata) |

---

## Supported Citation Styles

| Style | Use Case |
|-------|---------|
| APA 7th Edition | Social sciences, education, psychology |
| Vancouver / ICMJE | Biomedical, clinical, health sciences |
| BibTeX | LaTeX documents, Overleaf |
| RIS | Zotero, Mendeley, EndNote import |

---

## License

MIT License — see [LICENSE](LICENSE)

---

## Author

**cytronboyz-eng** — [github.com/cytronboyz-eng](https://github.com/cytronboyz-eng)

Feedback and contributions welcome via [GitHub Issues](https://github.com/cytronboyz-eng/beresearch/issues).
