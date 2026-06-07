---
name: scoping-review
description: |
  This skill should be used when the user asks to "do a scoping review", "map the literature",
  "PRISMA-ScR", "Arksey and O'Malley", "JBI scoping review", "scope the evidence",
  "what types of studies exist", "evidence mapping", "landscape review", "breadth of literature",
  "before systematic review", "PCC framework", "scoping methodology", "Levac", "Peters JBI",
  needs to understand the range of evidence on a topic, or wants to describe types of available evidence
  before planning a more targeted systematic review.
version: 1.0.0
---

# Scoping Review Methodology

This skill provides JBI/PRISMA-ScR compliant guidance for scoping reviews and evidence mapping. Activate when the goal is breadth — understanding the landscape of evidence — rather than answering a specific clinical or policy question.

## When This Skill Applies

- User uses terms "scoping review", "evidence map", "landscape review", "evidence mapping"
- User wants to understand what types of studies exist on a topic before planning a systematic review
- User mentions PRISMA-ScR, Arksey and O'Malley (2005), Levac et al. (2010), or JBI scoping review manual
- Research question is exploratory: "What is known about X?" rather than "Does X work?"
- User needs to describe the breadth/range of available evidence without quality assessment

---

## Scoping Review vs. Systematic Review

| Feature | Systematic Review | Scoping Review |
|---------|-----------------|---------------|
| **Purpose** | Answer specific focused question | Map evidence landscape |
| **Research question** | Narrow, PICO-based | Broad, PCC-based |
| **Quality appraisal** | Mandatory | Optional (JBI: recommended with caveats) |
| **Synthesis** | Quantitative or narrative with GRADE | Descriptive/narrative — no GRADE |
| **PROSPERO registration** | Required | Recommended |
| **Protocol** | PROSPERO | OSF or PROSPERO |
| **Inclusion criteria** | Strict (by design) | Broad (all study designs) |
| **Meta-analysis** | Yes, if appropriate | No |
| **Conclusion type** | Evidence-based recommendation | Description of evidence landscape |

---

## PCC Framework (Scoping Review Equivalent of PICO)

- **P**opulation: Who is the population of interest? (age, diagnosis, profession, community)
- **C**oncept: What is the key concept being mapped? (behaviour, intervention, phenomenon)
- **C**ontext: What is the context? (setting, culture, geographic location, service type)

No comparator or outcome filter is required — the goal is breadth, not specificity.

---

## JBI/PRISMA-ScR Six-Step Workflow (Arksey & O'Malley refined by Levac et al.)

### Step 1 — Research Question
- Frame as: "What is known about [Concept] in [Population] within [Context]?"
- Questions are intentionally broad and exploratory
- Refine iteratively as you discover the evidence landscape (unlike SR where the question is fixed)
- Register protocol on OSF or PROSPERO before searching

### Step 2 — Relevant Studies Identification
- **Broader search than systematic review** — include all study designs (quantitative, qualitative, mixed-methods, grey literature, policy documents, reports, editorials)
- Iterative searching is acceptable: update search strings as new terms emerge from initial results
- Minimum databases: 2 electronic + 1 grey literature source
- Document: database name, date, full search string, hits per database
- Use `be-literature-searcher` agent

### Step 3 — Study Selection (Two-Stage Screening)
- Apply PRISMA-ScR flow diagram (parallel to PRISMA 2020 but adapted)
- Stage 1 (title/abstract): at least 2 reviewers; calibrate using 25 records before independent screening
- Stage 2 (full-text): apply PCC-based eligibility criteria
- **Err toward inclusion** when borderline — scoping reviews privilege breadth
- Document PRISMA-ScR flow numbers

### Step 4 — Data Charting
- Extract: source type (study design, report, policy doc), year, country, population, concept, context, key findings/messages
- **Charting form is iterative** — update fields as new evidence types emerge (unlike SR extraction forms which are fixed)
- Quality assessment is **optional** in original Arksey & O'Malley framework
  - JBI (2020) recommends optional quality commentary without formal GRADE
  - If quality assessment is conducted, clearly label it as supplementary information
- Use `be-extract` command

### Step 5 — Collating, Summarising, Reporting
- **Descriptive statistics**: frequency tables by year, country, study design, sub-topic, population type
- **Thematic mapping**: organise findings by concept categories derived from the data (inductive)
- Summarise:
  1. What is known (convergent findings)
  2. What is contested or mixed
  3. What is absent (gaps)
- Report per **PRISMA-ScR 2018 checklist** (20 items): doi.org/10.7326/M18-0850
- No GRADE certainty ratings — describe the evidence without confidence judgements

### Step 6 — Consultation (Optional but Recommended for Policy Reviews)
- Involve knowledge users (clinicians, policy-makers, community members) to validate relevance and gaps
- Particularly valuable for health policy and social care reviews
- Document consultation process in methods section

---

## Scoping Review Output Template

```
## Scoping Review: [Title]
**Review Question**: [PCC-framed question]
**Date**: [search date] | **Sources included**: N | **Registered**: [OSF/PROSPERO DOI or "Not registered"]

### Overview of Included Sources
| Characteristic | Distribution |
|----------------|-------------|
| Study design   | RCT (n), Cohort (n), Cross-sectional (n), Qualitative (n), Grey literature (n) |
| Year range     | [earliest]–[latest]; majority published [decade] |
| Countries      | [top 5 countries with counts] |
| Population     | [breakdown] |

### Conceptual Map
| Theme/Concept | Sub-concept | N Sources | Key Authors |
|---------------|------------|-----------|-------------|
| [Theme 1]     | [sub]      | n         | [Author Year] |
| ...           | ...        | ...       | ...         |

### What the Evidence Shows (by theme)
**Theme 1: [Name]**
[Descriptive narrative — what the sources show, citing specific included papers]

**Theme 2: [Name]**
[Narrative...]

### Evidence Gaps
1. [Type of gap]: [description]
2. ...

### Implications
**For research**: [What systematic reviews or primary studies are now warranted]
**For policy/practice**: [If applicable — what the evidence landscape suggests for decision-makers]

### Limitations
[Language bias, date restrictions, grey literature coverage, charting reliability]
```

---

## Key Resources

- **PRISMA-ScR checklist**: doi.org/10.7326/M18-0850
- **Arksey & O'Malley (2005) original framework**: doi.org/10.1080/1364557032000119616
- **Levac et al. (2010) refinements**: doi.org/10.1186/1748-5908-5-69
- **JBI Scoping Review Manual (2020)**: jbi.global/scoping-reviews
- **Peters et al. (2020) JBI guidance**: doi.org/10.7326/M19-1360
