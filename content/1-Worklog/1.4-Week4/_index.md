---
title: "Week 4 Worklog"
date: 2026-01-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

**Topic:** Text extraction and clause segmentation in Google Colab  
**Period:** 10/05/2026 – 10/11/2026

### Week 4 Objectives

* Build the experimental environment and prepare contract samples.
* Extract text, segment clauses and preserve traceability to the source.

### Tasks completed this week

| Day | Task | Start date | Completion date |
| --- | --- | --- | --- |
| 4 | **Data preparation (4.1):** developed the personal notebook `ContractGuard.ipynb` in Google Colab; designed target and random selection for 10–100 files. Assigned HD-xxx identifiers, saved file lists and hashes for reproducibility, tracked previously used samples and reduced duplicate content. **Text extraction (4.2):** researched reading TXT, PDF, DOCX and supported text formats; normalized extracted content and preserved line and character positions for traceability. Identified cases requiring review when input quality was insufficient. **Clause segmentation (4.3):** recognized headings, sections, Vietnamese and English clause markers; divided text into clauses, assigned unique identifiers and preliminary categories based on heading/content heuristics. Retained other for ambiguous clauses rather than forcing labels. **Output review:** checked continuity and verbatim-source traceability to reduce missing content; flagged labels or positions requiring further review. | 10/07/2026 | 10/07/2026 |

### Week 4 Achievements

* Developed a notebook workflow for data intake, text extraction and clause segmentation.
* Each clause has an identifier, content, a preliminary category and source information for downstream processing.
* Recognized extraction and heuristic-label limitations; preliminary labels are not approved ground truth.

### Relationship to the overall architecture

**Document processing – flow 5:** this notebook functionality corresponds to reading and chunking documents before sending content to AI agents. The experimental Colab version processes sample files; it does not receive SQS jobs or implement the team OCR service. Preliminary classification also supports **Classification** input preparation.

