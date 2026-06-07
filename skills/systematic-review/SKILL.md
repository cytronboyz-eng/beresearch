---
name: systematic-review
description: |
  This skill should be used when the user asks to "do a systematic review", "conduct a PRISMA review",
  "systematic literature review", "SLR", "follow PRISMA guidelines", "PROSPERO registration",
  "Cochrane review", "Cochrane methodology", "RoB 2", "GRADE evidence", "meta-analysis",
  "PRISMA flow diagram", "inclusion exclusion criteria", "data extraction form", "two reviewer screening",
  "risk of bias assessment", "evidence certainty", "quality appraisal systematic", "forest plot",
  mentions "systematic" in context of a literature review, or needs complete PRISMA 2020-compliant workflow.
version: 1.0.0
---

# Systematic Review Methodology

This skill provides complete PRISMA 2020-compliant guidance for systematic literature reviews. Apply it throughout all phases when the user is conducting a systematic review.

## When This Skill Applies

- User explicitly mentions "systematic review" or "SLR"
- User asks about PRISMA flow diagram or PRISMA checklist
- User needs protocol registration on PROSPERO
- User asks about inclusion/exclusion criteria design for a formal review
- User needs risk of bias assessment (Cochrane RoB 2, Newcastle-Ottawa, QUADAS-2)
- User wants to calculate pooled effect sizes or create a forest plot

---

## PRISMA 2020 Eight-Phase Workflow

### Phase 1 — Protocol Development (Before Searching)
- Register protocol on PROSPERO (`prospero.york.ac.uk`) before starting the search
- Define research question using **PICO(S)** framework:
  - **P**opulation: who (age, diagnosis, setting, country)
  - **I**ntervention/Exposure: what (type, dose, duration, delivery)
  - **C**omparator: against what (placebo, standard care, no intervention)
  - **O**utcomes: what measured (primary and secondary, timepoints)
  - **S**tudy designs: which designs will be included
- Pre-specify in the protocol: eligibility criteria, databases, search strategy, data items, synthesis method, subgroup analyses

### Phase 2 — Identification (Literature Search)
- Search **minimum 2 databases** (mandate: PubMed + Scopus); ideally 4–6
- Include grey literature: WHO ICTRP, ClinicalTrials.gov, OpenGrey, PROSPERO (for registered reviews)
- Document for each database: name, date searched, full search string, number of hits
- Export all results to reference manager (Zotero/Mendeley/Rayyan); run automated deduplication
- Use `be-literature-searcher` agent for execution

### Phase 3 — Screening
- **Title/abstract screening**: 2 independent reviewers; resolve disagreements by discussion, then third reviewer if needed
- **Full-text screening**: Apply pre-specified inclusion/exclusion criteria; document reason for exclusion for every excluded full-text
- Track all numbers for the PRISMA flow diagram
- Use `be-paper-analyzer` agent for full-text assessment

### Phase 4 — PRISMA 2020 Flow Diagram (Required)
Report these numbers exactly:
```
Records identified via databases (n = )
Records identified via other methods (n = )
Records after duplicates removed (n = )
Records screened (title/abstract) (n = )
Records excluded at title/abstract (n = )
Full-text articles assessed for eligibility (n = )
Full-text articles excluded:
  - [Reason 1] (n = )
  - [Reason 2] (n = )
Studies included in review (n = )
Studies included in meta-analysis (n = ) [if applicable]
```

### Phase 5 — Data Extraction
- Use standardised extraction form (pilot on 2–3 papers before full extraction)
- Extract minimum fields: study ID, author, year, country, design, sample size, population characteristics, intervention details, comparator, outcomes measured, results (effect sizes, CIs), follow-up duration, funding source, COI declaration
- Double-extraction recommended (one extractor + verification is acceptable for rapid reviews with explicit notation)
- Use `be-extract` command

### Phase 6 — Quality Appraisal
Select tool by study design:

| Study Design | Tool | Key Domains |
|-------------|------|------------|
| RCT | Cochrane RoB 2 | Randomisation, allocation concealment, blinding, missing data, outcome reporting |
| Non-randomised (cohort/case-control) | ROBINS-I or Newcastle-Ottawa Scale | Confounding, selection, classification of interventions, missing data, outcomes |
| Qualitative | CASP Qualitative Checklist | Rigour, credibility, reflexivity, ethical issues |
| Diagnostic accuracy | QUADAS-2 | Patient selection, index test, reference standard, flow and timing |
| Systematic review | AMSTAR 2 | Protocol registration, search strategy, critical appraisal, meta-analysis methods |

**Important**: Assess quality at the **outcome level**, not just the study level (per GRADE guidance).

### Phase 7 — Synthesis
**If meta-analysis is feasible** (sufficient clinical and methodological homogeneity):
- Report pooled effect size (OR, RR, MD, SMD) with 95% CI
- Report heterogeneity: I² (low <25%, moderate 25–75%, high >75%), τ², Cochran's Q
- Sensitivity analyses: remove high-risk-of-bias studies; re-run
- Subgroup analyses: pre-specified only
- Publication bias: funnel plot asymmetry (if ≥10 studies), Egger's test

**If meta-analysis is not feasible** (heterogeneous populations/interventions):
- Use narrative synthesis following **SWiM (Synthesis Without Meta-analysis)** reporting guidelines
- Tabulate and describe evidence by theme
- Vote-counting by direction of effect is acceptable but must acknowledge limitations

**Apply GRADE** to rate certainty of evidence for each outcome:
- Start at High for RCTs; start at Low for observational studies
- Downgrade for: risk of bias, inconsistency, indirectness, imprecision, publication bias
- Upgrade for: large effect, dose-response, residual confounding opposes effect

### Phase 8 — Reporting
- Follow PRISMA 2020 checklist (27 items): `prisma-statement.org`
- Required tables: Study characteristics, Quality appraisal summary, GRADE evidence profile
- Required figures: PRISMA 2020 flow diagram
- Consider registering completed review on OSF before submission
- Report any deviations from the registered protocol with justification

---

## Evidence Certainty Language (GRADE-calibrated)

| Certainty | Language |
|-----------|---------|
| High | "The evidence demonstrates...", "Studies consistently show...", "The evidence establishes..." |
| Moderate | "The evidence suggests...", "Studies indicate...", "Findings appear to show..." |
| Low | "There is some evidence that...", "Results may indicate...", "Limited evidence suggests..." |
| Very Low | "It is unclear whether...", "The evidence is insufficient to determine...", "No firm conclusions can be drawn..." |

---

## Key Resources

- **PRISMA 2020 statement**: doi.org/10.1136/bmj.n71
- **GRADE handbook**: gdt.gradepro.org/app/handbook
- **Cochrane RoB 2**: doi.org/10.1136/bmj.l4898
- **PROSPERO registration**: prospero.york.ac.uk
- **SWiM reporting**: doi.org/10.1136/bmj.l6473
- **robvis (visualise RoB)**: mcguinlu.shinyapps.io/robvis
