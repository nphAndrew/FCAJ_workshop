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
| 5 | **Agent documentation development (4.5d):** worked on organizing the working documents for Extraction Agent and Risk Agent into clearly defined sections covering execution procedures, operating restrictions, output formats and assessment logic. Reviewed each agent's responsibilities and processing sequence to maintain a clear boundary between extracting contract information and evaluating potential risks. **Prompt refinement:** revised instructions to make input requirements, expected responses and handling conditions easier to follow. Cross-checked the descriptions against the JSON structures and validation logic to identify inconsistencies. Added more explicit guidance on preserving original contract wording, avoiding duplicate information, preventing unsupported assumptions and handling unclear cases appropriately. **Sample preparation (4.5e):** explored ways to generate reference examples from the contract documents selected during each notebook run. Ensured that the examples retained relevant contract identifiers, clause references and source details for traceability. **Testing and review:** compared the sample outputs with the instructions given to both agents, identified confusing scenarios and adjusted the guidance to improve consistency. Also organized the updated materials and recorded points that needed further verification in subsequent development sessions. | 11/03/2026 | 11/10/2026 |

### Week 8 Achievements

* Completed the initial documentation structure with four separate prompt files, including two dedicated files for each agent role, and prepared a workflow for generating examples from the contract samples selected during each notebook run.
* Reviewed and synchronized prompt instructions, output requirements, JSON schemas and validation rules to reduce inconsistencies and prepare the system for finalizing the risk-scoring formulas in Week 9.
* Consolidated the revisions and documented the remaining items for follow-up, aligning this refinement stage with the Week 9 milestone scheduled for 11/10/2026.

### Relationship to the overall architecture

**Agent workflow preparation – Classification and Risk Scoring:** developed structured instructions to define how contract information is received, processed and returned by the AI components. Specified the expected input fields, processing steps, output formats and verification conditions to support consistent clause classification and risk assessment. Also organized the intermediate data and references needed to transfer results between agent-related tasks, helping establish a clearer interaction flow within the three-agent architecture. This work provides preparation for future agent coordination, but the actual LangGraph workflow and orchestration mechanism have not been implemented in the notebook.
