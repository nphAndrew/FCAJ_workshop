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
| 3 | **Finalize verify_clause:** reviewed candidate rules, confirmation/rejection conditions and additional indicators; ensured verdicts are associated with the correct clause, rule and verbatim evidence. **Finalize score_contract:** designed instructions for aggregating verified verdicts, applying policy to group and overall scores, and distinguishing confirmed points from uncertainty. In the notebook, Python performs reference calculation and post-validation to detect errors; preliminary regex scores are not verified conclusions. **Normalize formulas and examples:** reviewed repeated rules, missing-section rules, clauses needing review and score bounds; revised examples so agents are not taught to conclude beyond evidence. **Finalize prompts:** completed two Extraction and two Risk files, aligning roles, constraints, schemas and formula requirements before offline testing. | 11/10/2026 | 11/10/2026 |

### Week 9 Achievements

* Finalized four prompt files and an experimental risk-assessment approach for both roles.
* Established independent Python score validation and uncertainty handling.
* Completed the shared Week 8–9 prompt/formula milestone on 11/10/2026.

### Relationship to the overall architecture

**Risk Scoring** is the primary function supported. The experiment differs from the team architecture: the notebook asks the Risk Agent to calculate scores with Python post-validation; the system described in the team Summary calculates deterministic scores in code after verifying rules. Personal research does not establish that the notebook mechanism was integrated unchanged.