---
name: rapid-review
description: |
  This skill should be used when the user asks for a "rapid review", "quick evidence synthesis",
  "evidence brief", "fast literature review", "time-limited review", "accelerated review",
  "rapid evidence synthesis", "policy brief", "rapid systematic review", "abbreviated review",
  "WHO rapid review", "Cochrane rapid review", needs systematic evidence quickly (days to weeks),
  or explicitly mentions time constraints on a literature review task.
version: 1.0.0
---

# Rapid Review Methodology

This skill provides WHO Rapid Review compliant guidance for time-constrained evidence synthesis. Rapid reviews intentionally simplify systematic review steps — every simplification must be documented transparently as a limitation.

## When This Skill Applies

- User has a short deadline (days to weeks, not months)
- User asks for "quick" or "rapid" systematic evidence synthesis
- Context is policy decision, grant application, clinical decision, or preliminary research planning
- User says "rapid review", "evidence brief", "accelerated review", "policy brief"
- Comprehensive systematic review is not feasible given time constraints

---

## Core Principle

> **Speed is achieved by narrowing scope, not by skipping validity checks.**

Every simplification must be:
1. Explicitly documented in the methods section
2. Listed as a study limitation
3. Evaluated for its likely impact on conclusions

---

## Permitted Simplifications (WHO 2017 Rapid Review Guidance)

| Review Step | Full Systematic Review | Rapid Review Approach | Limitation to Report |
|------------|----------------------|----------------------|---------------------|
| **Databases** | ≥4–6 databases | 2–3 databases + 1 grey source | May miss studies in less-indexed journals |
| **Languages** | All languages | English + local language (e.g., Thai) | Language bias possible; non-English studies excluded |
| **Title/Abstract screening** | Dual independent reviewers | Single reviewer + 20% verification (κ ≥ 0.7) | Increased risk of missed inclusions |
| **Full-text screening** | Dual independent reviewers | Single reviewer with verification of borderline cases | Potential screener errors |
| **Data extraction** | Dual independent extractors | Single extractor with standardised form | Risk of extraction errors |
| **Quality appraisal** | Full validated tool | Abbreviated 3-item checklist per design | Less precise bias assessment |
| **Synthesis** | GRADE with meta-analysis if feasible | Narrative with confidence statement (not full GRADE) | Lower precision in certainty estimates |
| **Timeline** | 6–18 months | 2–12 weeks | — |
| **Scope** | Broad PICO | Highly specific, narrow PICO | Findings may not generalise beyond narrow question |

---

## Rapid Review Timeline (4-Week Model)

### Week 1 — Protocol and Search
- Define narrow, specific PICO question (must be more specific than for a full SR)
- Search PubMed + Scopus (primary); add 1 relevant grey source (ClinicalTrials.gov, WHO ICTRP, or institutional reports)
- Limit: last 10 years (adjust per topic maturity); English + Thai (or adjust per context)
- Import to reference manager; automated deduplication via Rayyan or Zotero
- Use `be-literature-searcher` agent

### Week 1–2 — Screening
- One reviewer screens all titles/abstracts using pre-specified criteria
- Second reviewer independently screens a random 20% sample; calculate κ ≥ 0.7 required
- If κ < 0.7: recalibrate criteria and re-screen the contested portion
- Full-text review: primary reviewer; second reviewer verifies borderline cases

### Week 2–3 — Extraction and Quality Appraisal
- Single extractor with standardised form (same fields as systematic review but streamlined)
- **Abbreviated quality rating** — 3-item overall assessment per study design:

  | Design | Item 1 | Item 2 | Item 3 |
  |--------|--------|--------|--------|
  | RCT | Adequate randomisation? | Allocation concealment? | Blinded outcome assessment? |
  | Cohort | Comparable groups at baseline? | Adequate follow-up (>80%)? | Outcome ascertainment objective? |
  | Cross-sectional | Representative sampling? | Validated exposure measure? | Appropriate analysis? |

  Overall rating per study: **Low risk / High risk / Unclear risk**
- Use `be-paper-analyzer` agent for individual paper assessment

### Week 3–4 — Synthesis and Writing
- Narrative synthesis; **no meta-analysis** unless pre-specified and clearly feasible
- Present findings in structured evidence tables
- **Confidence statement** (abbreviated GRADE substitute):
  - **High confidence**: Multiple studies, low risk of bias, consistent findings, direct evidence
  - **Moderate confidence**: Some concerns about bias or consistency; direct evidence
  - **Low confidence**: Serious concerns about bias, inconsistency, or indirectness
- Use `be-synthesis-expert` and `be-review-writer` agents

---

## Rapid Review Output Template

```
## Rapid Review Evidence Brief: [Question]
**PICO**: P=[population] | I=[intervention] | C=[comparator] | O=[outcome]
**Conducted**: [date range] | **Databases**: PubMed, Scopus, [grey source]
**Language**: English [+ other] | **Date limit**: [years]

**⚠️ Limitations of this rapid review**:
- Single-reviewer screening (20% verified, κ=[value])
- Restricted date range (>[year])
- Language restriction (English + [language] only)
- No meta-analysis conducted
- Abbreviated quality assessment (not full GRADE)

---

### Bottom Line Answer
[2–3 sentences directly answering the PICO question]
**Confidence**: High / Moderate / Low

---

### Evidence Summary
| Study (Author, Year) | Design | N | Key Finding | Effect Size | Quality |
|----------------------|--------|---|-------------|------------|---------|
| [Author Year]        | RCT    | n | [finding]   | [ES, 95%CI] | Low risk|
| ...                  | ...    | ..| ...         | ...        | ...     |

### Narrative Synthesis
[Theme-based narrative, 1–3 paragraphs]

### Confidence in Findings
**High confidence findings**: [...]
**Moderate confidence findings**: [...]
**Low confidence findings**: [...]

---

### What This Review Cannot Tell You
1. [Specific limitation relevant to decision-maker — e.g., "Cannot determine effectiveness in paediatric populations as all studies were in adults"]
2. [Another specific limitation]

### Is a Full Systematic Review Warranted?
**Recommendation**: Yes / No / Conditional
**Rationale**: [If yes: which gaps make it necessary; if no: why the rapid review is sufficient]
```

---

## Key Resources

- **WHO Rapid Reviews guide**: who.int/publications/i/item/9789240011854
- **Cochrane Rapid Reviews (2021)**: doi.org/10.1002/14651858.ED000131
- **Garritty et al. (2021) Cochrane guidance**: doi.org/10.1371/journal.pmed.1003398
- **Interagency rapid review guidance**: Tricco et al. (2017) Systematic Reviews 6:224
