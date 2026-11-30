---
title: "Week 6 Worklog"
date: 2026-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

**Topic:** Extraction Agent prompt and risk-assessment framework  
**Period:** 10/19/2026 – 10/25/2026

### Week 6 Objectives

* Design prompts that extract structured facts from each clause.
* Build an experimental risk-rule framework and Python reference calculations.

### Tasks completed this week

| Day | Task | Start date | Completion date |
| --- | --- | --- | --- |
| 6 | **Role and inputs (4.5a):** defined the Extraction Agent to receive identified, categorized clauses and extract facts such as values, dates, obligations and conditions actually present in the source. The agent must not reclassify, score risks or invent missing information. **Prompt constraints:** required structured JSON; facts and evidence quotations must originate in the clause and retain the source language. Designed uncertain-information handling and constraints to reduce duplicate or invalid results. **Schemas and validators:** built fact structures and checks for required fields, types, verbatim evidence and consistency between extracted values and quotations. **Risk-assessment framework (4.5b):** constructed rules for clause-level risk indicators and missing sections, grouped risks, defined experimental weights/thresholds and Python reference formulas. Preliminary regex matches are merely signals requiring verification. | 10/23/2026 | 10/23/2026 |

### Week 6 Achievements

* Prepared an Extraction Agent prompt, examples, schema and validator for grounded fact extraction.
* Established a rule/policy framework for clause indicators and missing-section checks; the notebook uses six experimental risk groups.
* Prepared Python reference calculations for Risk Agent development. Weights and thresholds are not legally calibrated.

### Relationship to the overall architecture

**3 AI agents – Classification and Risk Scoring:** the notebook Extraction Agent contributes to the fact/metadata extraction function of Classification, while the rule framework and formulas support Risk Scoring research. The notebook prepares prompts and performs offline validation; it is not a Gemini call or an EC2 agent deployment.
