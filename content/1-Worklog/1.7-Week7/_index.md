---
title: "Week 7 Worklog"
date: 2026-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**Topic:** Risk Agent prompt development and rule verification  
**Period:** 10/26/2026 – 11/01/2026

### Week 7 Objectives

* Develop a prompt to verify risk indicators using the rule framework.
* Define verification outputs, evidence and insufficient-information handling.

### Tasks completed this week

| Day | Task | Start date | Completion date |
| --- | --- | --- | --- |
| 3 | **Risk Agent inputs (4.5c):** designed a prompt receiving a clause, category and candidate rules proposed by preliminary detection. Required semantic and contextual assessment rather than keyword-only decisions. **Rule verification:** defined confirmed, rejected and needs_review outcomes. Required relevant verbatim clause evidence and prohibited fabricated grounds or presenting uncertainty as an established violation. **Output validation:** normalized verdicts and additional indicators using schemas, and checked rule identifiers, compatible categories, clause identifiers and evidence. Kept insufficiently supported items separate for review. **Contract-level scoring:** designed verdict consolidation by contract, separating per-clause verification from contract-level scoring in preparation for formula refinement during Weeks 8–9. | 10/27/2026 | 10/27/2026 |

### Week 7 Achievements

* Prepared a prompt and output structure that distinguish verified risks from items requiring review.
* Defined evidence-verification and invalid-output handling principles.
* Established the verify_clause and score_contract modes for continued notebook development.

### Relationship to the overall architecture

**Risk Scoring (flow 6):** this directly relates to identifying and verifying risks in the three-agent block. Verification research uses contract text and existing rules; it does not establish MCP integration, legal retrieval, Qdrant connectivity or LLM execution.
