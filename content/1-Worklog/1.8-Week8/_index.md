---
title: "Week 8 Worklog"
date: 2026-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**Topic:** Refining prompts and formulas  
**Period:** 11/02/2026 – 11/08/2026

**Shared completion milestone:** 11/10/2026 (Weeks 8–9).

### Week 8 Objectives

* Continue refining prompt organization and constraints for both roles.
* Align input/output instructions and examples with schemas and validators.

### Tasks completed this week

*Started on the 11/03 office day and continued to the shared completion milestone on 11/10.*

| Day | Task | Start date | Completion date |
| --- | --- | --- | --- |
| 3 | **Prompt organization (4.5d):** organized each agent’s documents into Procedure and Constraints, and Structure and Formula. Described roles, steps, inputs, outputs and prohibited behavior while separating fact extraction from risk assessment. **Structure alignment:** reviewed JSON and constraint descriptions to avoid discrepancies between prompts and schema/validator checks. Added verbatim-evidence, deduplication, non-inference and uncertainty requirements. **Examples (4.5e):** designed example extraction from contracts selected in the current run while retaining contract IDs, clause IDs and source information. Examples illustrate structure without inventing unverified verdicts or scores. **Content review:** compared Extraction/Risk instructions with sample-data situations and corrected inconsistent or ambiguous guidance. | 11/03/2026 | 11/10/2026 |

### Week 8 Achievements

* Established four prompt files (two per role) and a mechanism for examples from current samples.
* Aligned prompt constraints with schemas and validators for formula finalization in Week 9.
* This refinement phase shares the Week 9 completion milestone of 11/10/2026.

### Relationship to the overall architecture

Supports **Classification** and **Risk Scoring** through instructions for inputs, procedures, outputs and verification. Handoff-data design may support agent coordination, but the notebook does not implement **LangGraph orchestration**.
