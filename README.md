
# STLC Lifecycle Agent Repository

This repository provides a progressively disclosed **`stlc-lifecycle`** skill for guiding QA engineers and testing teams through the six phases of the Software Testing Life Cycle (STLC) using **Colab Enterprise** and **BigQuery Studio**.
<img width="2816" height="1536" alt="image" src="https://github.com/user-attachments/assets/48faaf2c-3031-4a23-aff0-bbd26dbb9cf5" />


## Project Overview

The project structures end-to-end quality assurance workflows so an AI agent loads `SKILL.md` only when needed, reducing context window bloat and preventing invented test artifacts or unverified SQL. Teams use **Colab Enterprise** notebooks to run interactive checks and **BigQuery Studio** tables to store traceability data, test execution records, and defect logs.

<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/788c414f-68b5-4cac-998d-7cca583f2ee3" />



## Tech Stack Architecture

The architecture connects the user in **Colab Enterprise** and **BigQuery Studio** to the progressively disclosed `stlc-lifecycle` skill and BigQuery QA tables.

![STLC Tech Stack Architecture](./assets/stlc-tech-stack-architecture.jpg)

| Layer | Component | Role in Workflow |
|---|---|---|
| **Interaction & Notebooks** | **Colab Enterprise** | Runs interactive prompts, test assertions, and Python/SQL execution steps |
| **Data & Analytics Store** | **BigQuery Studio** | Stores QA tracking tables (RTMs, test cases, execution logs, defects) |
| **Agent Skill Layer** | **`skills/stlc-lifecycle/SKILL.md`** | Supplies STLC phase rules, entry/exit criteria, and deliverable templates |
| **Workflow Playbook** | **`prompts.md`** | Provides ordered prompts and verification checkpoints for agent interaction |

## Repository Structure

```text
stlc-repo/
├── README.md
├── prompts.md
├── assets/
│   └── stlc-tech-stack-architecture.jpg
└── skills/
    └── stlc-lifecycle/
        └── SKILL.md
