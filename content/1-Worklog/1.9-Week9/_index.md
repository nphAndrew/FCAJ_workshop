---
title: "Week 9 Worklog"
date: 2026-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

**Topic:** Refining prompts and formulas  
**Period:** 11/09/2026 – 11/15/2026

**Shared completion milestone:** 11/10/2026 (Weeks 8–9).

### Week 9 Objectives

* Finalize both Risk Agent modes and contract-level scoring methodology.
* Review and finalize all four prompts, formulas and output constraints.

### Tasks completed this week

| Day | Task | Start date | Completion date |
| --- | --- | --- | --- |
| 4 | **Clause verification refinement (verify_clause):** revisited the rule-matching process and refined the conditions for accepting, rejecting or flagging potential violations for further review. Checked the relationship between each assessment result, its corresponding clause and rule reference, ensuring that supporting evidence is quoted accurately from the source contract. **Contract scoring development (score_contract):** refined the instructions for combining verified clause-level results into category-level and overall contract scores. Clarified how confirmed risk points should be calculated separately from uncertain findings. Reviewed the Python calculation and post-processing steps in the notebook to identify invalid values or inconsistent results, while keeping preliminary regex matches as detection signals rather than confirmed risk conclusions. **Formula and example review:** examined duplicate rule handling, missing-section detection, review-required clauses and scoring boundaries. Updated sample cases to prevent the agents from making conclusions that exceed the available evidence. **Prompt completion:** finalized the four prompt documents, consisting of two files for Extraction Agent and two for Risk Agent. Cross-checked their responsibilities, restrictions, output schemas and scoring requirements to prepare for the upcoming offline testing stage. | 11/10/2026 | 11/10/2026 |

### Week 9 Achievements

* Completed the four prompt documents for Extraction Agent and Risk Agent, together with an initial risk-evaluation framework covering clause-level findings and overall contract assessment.
* Developed a separate Python-based scoring verification process to cross-check calculated results, handle uncertain cases and prevent unverified findings from affecting confirmed risk scores.
* Consolidated the prompt and scoring logic updates, marking the completion of the shared Week 8–9 development milestone on 11/10/2026.

### Relationship to the overall architecture

**Risk Scoring implementation research:** concentrated on exploring how verified contractual findings can be converted into meaningful risk scores. In the personal notebook, the Risk Agent is instructed to assess the available findings and produce scoring results, which are subsequently checked and recalculated through Python validation logic to identify inconsistencies or invalid values. This experimental approach is different from the architecture documented in the team's project Summary, where the AI component verifies applicable rules first and deterministic scoring is then performed separately by the application code. The notebook therefore serves as an independent research and testing environment for risk-assessment methods. Its scoring mechanism should not be considered part of the team's integrated implementation or assumed to have been transferred directly into the production workflow.