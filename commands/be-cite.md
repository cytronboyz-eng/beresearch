---
description: Phase 6 — จัดการ citations และ reference list ในรูปแบบ APA 7th, Vancouver, BibTeX หรือ RIS
argument-hint: [style: apa|vancouver|bibtex|ris] [DOIs, PMIDs, or arXiv IDs comma-separated]
allowed-tools: ["WebSearch", "WebFetch"]
---

จัดการ citations: **$ARGUMENTS**

**การ parse arguments:**
```
/be-cite apa 10.1038/s41586-023-06792-0, 35738962
/be-cite vancouver [doi list]
/be-cite bibtex [doi list]
/be-cite ris [doi list]
/be-cite [doi list]       → APA 7th (default style)
```

**Supported styles**: `apa` (default, APA 7th Edition) | `vancouver` (ICMJE) | `bibtex` | `ris`

---

**ขั้นตอนการทำงาน:**

1. **Parse style** (default: APA 7th ถ้าไม่ระบุ)
2. **แยก identifiers** จาก $ARGUMENTS (DOI, PMID, arXiv ID, URL)
3. **Fetch metadata** สำหรับแต่ละ paper จาก:
   - CrossRef API: `https://api.crossref.org/works/[DOI]` — สำหรับ journals/books
   - PubMed E-utils: `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esummary.fcgi?db=pubmed&id=[PMID]&retmode=json` — สำหรับ biomedical
   - arXiv API: `https://export.arxiv.org/api/query?id_list=[ID]` — สำหรับ preprints
   - Semantic Scholar: `https://api.semanticscholar.org/graph/v1/paper/[ID]?fields=title,authors,year,venue,externalIds`
4. **ตรวจสอบความครบถ้วน**: ชื่อผู้แต่งครบ, ปีถูกต้อง, volume/issue/page มีครบ, DOI active
5. **Format** ตาม style ที่ขอ
6. **จัดเรียง**: alphabetical (APA) หรือ order of appearance (Vancouver)

---

**Format Templates:**

**APA 7th:**
```
Lastname, F. M., & Lastname2, F. M. (Year). Title of article in sentence case. *Journal Name in Italics*, *Volume*(Issue), first–last page. https://doi.org/[DOI]
```

**Vancouver (ICMJE):**
```
1. Lastname FM, Lastname2 FM. Title of article. J Abbrev. Year Mon;Vol(Issue):pp-pp. doi:[DOI].
```

**BibTeX:**
```bibtex
@article{AuthorYearKeyword,
  author  = {Lastname, Firstname and Lastname2, Firstname},
  title   = {Title of Article},
  journal = {Journal Name},
  year    = {2024},
  volume  = {10},
  number  = {2},
  pages   = {100--120},
  doi     = {10.xxxx/xxxxx}
}
```

**RIS (for Zotero/Mendeley import):**
```
TY  - JOUR
AU  - Lastname, Firstname
AU  - Lastname2, Firstname
TI  - Title of Article
JO  - Journal Name
PY  - 2024
VL  - 10
IS  - 2
SP  - 100
EP  - 120
DO  - 10.xxxx/xxxxx
ER  -
```

**ถ้าพบข้อมูลไม่ครบ:**
แจ้งชัดเจนว่า field ใด missing สำหรับ paper ใด และแนะนำแหล่งค้นหาเพิ่มเติม (CrossRef, PubMed, journal website)

**ตัวอย่างการใช้งาน:**
- `/be-cite apa 10.1056/NEJMoa2306425, 10.1001/jama.2023.14292`
- `/be-cite bibtex 2305.14314, 2310.01848`
- `/be-cite vancouver 35738962, 36543678`
- `/be-cite 10.1038/s41586-023-06792-0` (APA default)
