# When Performance is Not Learning: Evidence from GenAI in Operating Systems Education

This repository contains the anonymized research data and supplementary materials for the poster presented at **ITiCSE 2026**.

## Project Overview

As Generative AI (GenAI) tools become ubiquitous in computer science education, a critical question emerges: does increased productivity translate to conceptual mastery?. This study investigates this tension within a second-year **Operating Systems (OS)** course at **Universidade Lusófona**.

Students were tasked with implementing a **virtual memory paging simulator** supporting FIFO, LRU, and Clock algorithms while being allowed free use of GenAI tools.

## Dataset Description

The dataset included in this repository (`.xlsx` / `.csv`) contains:

* **Survey Responses ($n=33$):** Anonymous student feedback regarding their usage of ChatGPT (63.6%), Gemini (15.2%), and Claude (9.1%).

* **Perceived Productivity Metrics:** Self-reported scores on how AI accelerated work and aided understanding.

* **Validation Patterns:** Data on how students verified AI-generated code (manual analysis vs. simple test cases vs. no verification).



## Key Findings: The "Calibration Gap"

Our analysis reveals a significant mismatch between perceived and actual learning:

1. **High Perceived Productivity:** Students reported a mean of **4.18/5** for work acceleration.

2.  **Conceptual Failure:** Despite "working" code, persistent algorithmic misunderstandings remained, particularly in complex replacement logic (Clock algorithm).

3.  **The Trap:** GenAI provides enough syntactic correctness to mask deep conceptual gaps, leading to an "illusion of competence".



## Repository Contents

* `data/`: Anonymized survey responses and error categorization.
* `analysis/`: (Optional) Scripts used for mean calculations and data visualization.
* `poster/`: The final version of the ITiCSE 2026 poster abstract.


## Affiliation

This study is part of the **DEISI AI Learning Hub** at Universidade Lusófona, Lisbon, Portugal.

## How to Cite

If you use this data or reference the findings, please cite:

```bibtex
@inproceedings{Silveira2026,
  author = {Silveira, Daniel},
  title = {When Performance is Not Learning: Evidence from Generative AI Use in Operating Systems Education},
  booktitle = {Proceedings of the 2026 ACM Conference on Innovation and Technology in Computer Science Education (ITiCSE '26)},
  year = {2026},
  location = {Turku, Finland}
}

```
