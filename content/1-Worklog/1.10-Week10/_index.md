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
| At home | **Notebook workflow review (4.1–4.5):** went through the document-processing pipeline from selecting contract files to generating structured outputs. Ran different sample documents to check file identification, duplicate handling, text extraction, clause separation and JSON generation. Inspected records with missing content, unsupported formats or unclear contract structures, then noted cases that should be sent for manual review. **Offline testing and result inspection (4.5b-test):** executed test scenarios using prepared sample data to examine rule detection, missing-section checks, repeated clauses and risk-score calculations. Compared the outputs across test runs to identify unexpected changes and calculation inconsistencies. **Data validation and correction:** checked the generated JSON against the expected schemas, paying attention to field names, data types, clause references, evidence quotations and scoring boundaries. Compared the actual outputs with the prompt instructions to identify mismatches and cases where the available evidence was insufficient. **Example generation and project organization:** regenerated reference examples using the latest sample documents and reviewed whether their contract IDs, clause IDs and source information were retained correctly. Organized the updated datasets, clause index, policy definitions, schemas and four prompt documents into a consolidated ZIP package for easier team access and future integration. **Testing documentation:** summarized the number of processed contracts and clauses, validation results, cases requiring review and limitations observed during offline testing. Recorded outstanding issues for the next development stage. | 11/16/2026 | 11/22/2026 |

### Week 10 Achievements

* Completed the notebook data-processing run with 100 sample contracts and 3,234 extracted clauses. The results included 92 documents marked as needs_review and 8 marked as completed. Clarified that completed only indicates successful processing, not legal approval, and that the current labels still require further review before they can be used for model training.
* Recorded 55 passing regex test cases in the 4.5b-test results. The offline test suite also completed the simulated risk-scoring and report-generation checks successfully. These results demonstrate the behavior of the implemented test logic rather than the accuracy of an AI model.
* Prepared four prompt documents covering the Extraction and Risk roles, along with six automatically generated reference examples, three for each role. Organized the corresponding schemas and policy definitions to support team review and future handoff. Noted that generated examples still need manual verification and cannot be treated as approved ground-truth data.
* Generated a consolidated ZIP package from the notebook containing processed JSON files, the clause index, prompt documents, policy definitions, schemas and a file manifest. Documented the current development boundaries: no LLM API calls, actual embedding generation or end-to-end AWS environment validation had been performed.

### Relationship to the overall architecture

**Contribution to AI processing workflows (flows 5–6):** the notebook provides experimental components related to document preparation, contract classification and risk evaluation. It processes sample documents, organizes extracted information into structured records and prepares prompt configurations and schemas for the AI-related tasks. The resulting datasets, validation rules and supporting documents serve as technical references for the team to review and consider during future integration. However, these outputs should be regarded as independent research deliverables rather than evidence of a completed system connection. The notebook does not implement LangGraph-based agent coordination or establish communication with the team's Worker, S3 or SQS services described in flow 7. All experiments and validation activities are conducted separately in Google Colab using sample data, not against the team's deployed AWS application or production environment.
