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
| 2 | **Extraction Agent Design:** Focused on defining the responsibilities and expected behavior of the Extraction Agent within the ContractGuard workflow. Established its input requirements based on previously identified and categorized contract clauses. Explored how the agent could retrieve important contractual information, including monetary amounts, effective dates, obligations and applicable conditions, while ensuring that every extracted detail could be traced back to the original document. Clearly separated information extraction from other responsibilities, preventing the agent from independently changing clause classifications, assigning risk levels or filling in details that were not provided in the source. **Prompt Development and Output Control:** Worked on drafting prompt instructions to guide the agent toward producing consistent JSON responses. Emphasized preserving the original language of the contract and requiring supporting quotations for extracted facts. Considered how the system should respond when information is incomplete, unclear or unavailable, and added constraints to minimize repeated entries and unsupported outputs. **Data Structures and Validation:** Developed preliminary data models for extracted facts and implemented validation checks for mandatory fields, expected data types and the relationship between extracted values and their supporting text. Reviewed whether the evidence quotations accurately matched the corresponding contract clauses and documented cases that required additional verification. **Risk Evaluation Research:** Shifted attention to the Risk Assessment component by studying how potential contractual

### Week 6 Achievements

* Completed the initial design package for the Extraction Agent, including its instruction set, reference examples, structured output format and validation logic to ensure extracted information remains supported by the original contract.
* Developed a preliminary rule-based assessment framework covering clause-level warning signs and checks for potentially omitted contract sections. Organized the experimental indicators into six risk categories within the notebook.
* Implemented reference calculations in Python to provide a starting point for the Risk Agent's scoring logic and subsequent development. The proposed scoring parameters remain experimental and have not undergone legal calibration or professional validation.

### Relationship to the overall architecture

**3 AI agents – Classification and Risk Scoring:** the notebook Extraction Agent contributes to the fact/metadata extraction function of Classification, while the rule framework and formulas support Risk Scoring research. The notebook prepares prompts and performs offline validation; it is not a Gemini call or an EC2 agent deployment.
