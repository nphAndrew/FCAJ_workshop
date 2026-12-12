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
| 4 | **Building the Data Preparation Notebook:** Set up an individual working environment in Google Colab and created the `ContractGuard.ipynb` notebook to organize the initial experiments. Worked on a file-selection mechanism that allowed documents to be sampled either randomly or from a predefined list, with different sample sizes ranging from 10 to 100 files. Introduced unique codes in the format HD-xxx for document identification and recorded file names and hashes to keep track of the datasets used during testing. Also reviewed previous selections to avoid repeatedly processing identical documents. **Document Reading and Content Processing:** Explored ways to retrieve text from different contract formats, including TXT, PDF and DOCX. Worked on standardizing the extracted text while retaining its original line and character references so that processed content could be compared against the source documents. Took note of files with unreadable or incomplete content for additional inspection. **Organizing Contract Clauses:** Investigated common patterns used in Vietnamese and English contracts, particularly section titles, numbering systems and clause headings. Used these patterns to separate documents into smaller sections, assign individual IDs and suggest preliminary categories based on their titles and content. For sections that could not be classified confidently, kept them under an unassigned category for later examination. **Testing and Refinement:** Ran initial checks on the processed documents to identify missing passages, inconsistent section boundaries and incorrect references. Compared selected outputs with their original files, adjusted the processing logic where necessary and documented issues that would need further attention in subsequent experiments. | 10/07/2026 | 10/07/2026 |

### Week 4 Achievements

* Established an initial document-processing pipeline in Google Colab, covering the transition from raw contract files to structured and organized text suitable for further analysis.
* Organized the extracted contract sections into individual records, making it easier to identify, retrieve and transfer relevant information to subsequent stages of the ContractGuard system.
* Identified several challenges involving document readability, content preservation and automatic clause classification. Recognized that the current categorization approach still requires manual verification and further refinement before being used for formal evaluation.
### Relationship to the overall architecture

**Document preparation – flow 5:** developed an independent document-processing workflow to extract text from PDF and DOCX files, organize the content into smaller sections and prepare the resulting data for downstream AI processing. The current implementation runs on sample documents in Google Colab and is intended for experimentation. It is not connected to the SQS message queue and does not replace or implement the team's OCR service. The initial clause categorization also provides structured information that can be used as input for the Classification stage.

