---
title: "Week 10 Worklog"
date: 2026-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Topic:** Notebook testing, schema normalization and prompt packaging  
**Period:** 11/16/2026 – 11/22/2026

### Week 10 Objectives

* Independently test and review the complete personal notebook from home.
* Check consistency among JSON, prompts, schemas, rules and formulas, and prepare deliverables for handoff.

### Tasks completed this week

*Worked from home during Week 10 (11/16–11/22).*

| Day | Task | Start date | Completion date |
| --- | --- | --- | --- |
| At home | **Full-pipeline testing (4.1–4.5):** reviewed file selection, identifiers, duplicate tracking, text extraction, segmentation, JSON and indexing. Checked missing data, multiple text formats, non-contract cases and records requiring review. **Rule and calculation tests (4.5b-test):** tested offline on simulated data, including regex indicators, missing-section rules, repeated clauses and score calculations; reviewed results for regressions. These tests do not measure language-model accuracy. **Schema and validator normalization:** reviewed Extraction, Risk verdict and Risk score outputs; checked keys, types, required fields, IDs, quotations, formulas, score limits and inadequate-evidence cases. Compared sample data against schemas and prompt constraints. **Examples and packaging:** ran example generation from the current sample set; bundled JSON, index, policy, schemas, four prompt files and a hash manifest into one ZIP for team reference or integration. **Notebook result summary:** recorded contract and clause counts, review statuses, test counts and experimental limitations for reporting. | 11/16/2026 | 11/22/2026 |

### Week 10 Achievements

* Saved outputs in `ContractGuard.ipynb` contain **100 sample contracts and 3,234 clauses**; 92 documents are needs_review and 8 completed. Completed is a processing status, not legal approval; labels are not yet training-ready.
* Saved 4.5b-test results report **55 passing regex cases**, together with successful scoring and report-building tests. These are simulated offline tests.
* Prepared **four prompt files** for Extraction and Risk and **six generated examples** (three per role), with schemas and policy for handoff. Automatically generated examples are not validated ground truth.
* The notebook exported a ZIP containing JSON, an index, prompts, policy, schemas and a manifest. It did not call an LLM API, generate real embeddings or establish AWS E2E validation.

### Relationship to the overall architecture

Supports **Document processing**, **Classification** and **Risk Scoring** in flows 5–6. Schemas, data and prompts are research deliverables for integration review, not proof of LangGraph or Worker/S3/SQS integration in flow 7. This is independent notebook testing, not testing of the deployed team system.
