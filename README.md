<div align="center" id="top">

<img src="assets/banner.png" alt="LLM Skills — Antigravity Documentation Suite" width="720" />

# LLM Skills — Antigravity Documentation Suite

**Codebase-driven & autonomous research skills for Google Antigravity that turn any software project or research topic into defense-ready Reports, Presentations, Synopses, Testing Suites, Research/Review Papers, and READMEs—without ever modifying your source code.**

<p>
  <a href="#-available-skills">Available Skills</a> &nbsp;&bull;&nbsp;
  <a href="#-architecture--workflow">Architecture</a> &nbsp;&bull;&nbsp;
  <a href="#-quickstart">Quickstart</a> &nbsp;&bull;&nbsp;
  <a href="#-skill-walkthroughs">Walkthroughs</a> &nbsp;&bull;&nbsp;
  <a href="#-output-structure">Output Structure</a> &nbsp;&bull;&nbsp;
  <a href="#-license--commercial-use">License</a>
</p>

<p>
  <img src="https://img.shields.io/badge/Platform-Google%20Antigravity-4F9CF9?style=for-the-badge" alt="Google Antigravity" />
  <img src="https://img.shields.io/badge/Skills-8%20Ready-14B8A6?style=for-the-badge" alt="8 Skills" />
  <img src="https://img.shields.io/badge/Outputs-DOCX%20%7C%20PPTX%20%7C%20XLSX%20%7C%20MD-6366F1?style=for-the-badge" alt="Outputs" />
  <img src="https://img.shields.io/badge/Source%20Code-Read--Only%20Safe-10B981?style=for-the-badge" alt="Read-Only Safe" />
  <img src="https://img.shields.io/badge/License-Non--Commercial-F59E0B?style=for-the-badge" alt="Non-Commercial License" />
</p>

</div>

---

## 📑 Table of Contents

- [Problem & Solution](#-problem--solution)
- [Available Skills](#-available-skills)
- [Key Capabilities](#-key-capabilities)
- [Architecture & Workflow](#-architecture--workflow)
- [Prerequisites & Quickstart](#-quickstart)
- [Skill Walkthroughs](#-skill-walkthroughs)
- [Output Structure](#-output-structure)
- [Roadmap](#-roadmap)
- [License & Commercial Use](#-license--commercial-use)

---

## 💡 Problem & Solution

<table width="100%">
  <tr>
    <td width="33%" valign="top" align="center">
      <h4>⚠️ Generic AI Docs Drift</h4>
      <p>Standard prompts invent features, hallucinate metrics, or hardcode stale counts instead of verifying the actual codebase.</p>
    </td>
    <td width="33%" valign="top" align="center">
      <h4>🧩 Broken Layout & Rework</h4>
      <p>Manual Word/PPT formatting breaks TOC pagination, clips diagrams, and forces you to re-explain the same project across every deliverable.</p>
    </td>
    <td width="33%" valign="top" align="center">
      <h4>✅ Verified, Reusable Skills</h4>
      <p>Each skill inspects your repo read-only, reuses sibling workspaces, asks targeted MCQs, and runs automated layout/QA verification before delivery.</p>
    </td>
  </tr>
</table>

---

## 🧰 Available Skills

| Skill | File | Deliverable | Default Scope |
| :--- | :--- | :--- | :--- |
| **Project Report** (`academic-project-report`) | [`project-report.md`](./project-report.md) | `<Project_Name>_Report.docx` | **51–60 main-body pages** (6 chapters, Roman `i, ii...` front matter, Arabic `1+` from Chapter 1) |
| **Project Presentation** (`academic-project-ppt`) | [`project-ppt.md`](./project-ppt.md) | `<Project_Name>_Presentation.pptx` | **8 slides** (configurable 7 or 10) with speaker notes & 3-layer alignment checks |
| **Project Synopsis** (`academic-project-synopsis`) | [`project-synopsis.md`](./project-synopsis.md) | `<Project_Name>_Synopsis.docx` | **4–6 pages** (Title Page + 6 standard academic sections + IEEE References) |
| **Software Testing** (`software-testing-documentation`) | [`software-testing.md`](./software-testing.md) | `Test_Cases.xlsx` + `Testing_Report.docx` | **Positive, Negative, Boundary & Integration** test suites + honest execution logs |
| **Shared Project Intelligence** (`shared-project-intelligence`) | [`shared-project-intelligence.md`](./shared-project-intelligence.md) | `PROJECT_INTELLIGENCE.md` + `PERSONAL_DETAILS.md` | **Single unified `project_workspace/`** storing stack, modules, DB, APIs, screenshots & personal info |
| **Research Paper Generator** (`academic-research-paper`) | [`research-paper.md`](./research-paper.md) | `<Research_Topic>_Research_Paper.docx` | **Autonomous literature discovery**, source registry, feasible experiments & multi-style citations |
| **Review Paper Generator** (`academic-review-paper`) | [`review-paper.md`](./review-paper.md) | `<Research_Topic>_Review_Paper.docx` | **Narrative, Systematic (PRISMA 2020), Scoping, Bibliometric & Meta-Analysis** reviews |
| **README Blueprint** (`readme-creation-guide`) | [`README_CREATION_GUIDE.md`](./README_CREATION_GUIDE.md) | `README.md` (+ `assets/demo.gif`) | **200–350 lines** synthesized from `EventualShop` & 100 `awesome-readme` repos |

---

## ✨ Key Capabilities

- **Strict Read-Only Source Protection:** Original application code, configs, and databases are **never modified**—even if running the app to capture screenshots hits an error or login gate (the agent pauses and offers MCQ solutions instead).
- **Single Unified Workspace (`project_workspace/`):** On the first run of any skill, creates `project_workspace/` with `PROJECT_INTELLIGENCE.md` (stack, modules, DB schema, APIs, architecture, verified screenshots, evidence/unknowns) and `PERSONAL_DETAILS.md` (reusable author/institutional metadata), so subsequent skills reuse verified facts without re-scanning your repo.
- **Interactive MCQ Intake:** Confirms title, scope, metadata, license, and screenshot preferences via structured multiple-choice prompts before drafting.
- **Optional Auto-Capture Screenshots & GIFs:** When permitted, runs your app read-only to capture genuine UI/CLI screenshots (or stitches `assets/demo.gif` for READMEs), or inserts single-click replaceable placeholders.
- **Automated Quality & Visual Gates:** Verifies Word TOC/field updates and page-fill thresholds (`>30%` trailing fill), checks PPT bounding-box overlaps + rendered slide PNGs, and blocks raw LaTeX/Markdown leaks.

---

## 🏛️ Architecture & Workflow

```mermaid
flowchart LR
    A[Paste Skill .md in Antigravity] --> B[Check/Init project_workspace & PROJECT_INTELLIGENCE.md]
    B --> C[Confirm Scope & Reuse PERSONAL_DETAILS.md]
    C --> D{Screenshots / Experiments / Search?}
    D -- Read-Only Run / Academic Search --> E[Gather Verified Evidence Without Editing Code]
    D -- Placeholders / Skip --> F[Build Verified Dossier & Diagrams]
    E --> F
    F --> G[Generate DOCX / PPTX / XLSX / README.md]
    G --> H[Run Automated Layout, Citation & Visual QA]
```

---

## 🚀 Quickstart

### Prerequisites
- **Google Antigravity**
- **Microsoft Word** *(Windows, for DOCX TOC & field checks)* and **Microsoft PowerPoint** *(or LibreOffice, for PPT slide-to-PNG alignment checks)*
- **Python 3.10+** with the document & diagram libraries:

```powershell
# On macOS/Linux, replace `py` with `python3`
py --version
py -m ensurepip --upgrade
py -m pip install python-docx python-pptx openpyxl pillow matplotlib graphviz networkx
```

### Use Any Skill in 3 Steps

```bash
# 1. Clone this skills repository
git clone https://github.com/Harshit-Singla-001/LLM-Skills.git

# 2. Open your target software project in Google Antigravity
# 3. Copy the contents of any skill file (e.g., project-report.md or README_CREATION_GUIDE.md)
#    and paste it into the Antigravity chat, then answer the MCQ prompts.
```

---

## 📖 Skill Walkthroughs

<details>
<summary><b>📘 Project Report (<code>project-report.md</code>) — 51–60 Page Academic DOCX</b></summary>

1. **Optional Prep:** Prepare student/supervisor/institution details or university formatting guidelines (or use clean placeholders).
2. **4 MCQ Prompts:** Project Title, Target Page Count (`51–60` default), Front-Matter Source, and Chapter 5 Screenshots (*Auto-capture read-only*, *Replaceable placeholders*, or *Skip & fill with verified content*).
3. **Automated Build (`report_workspace/`):** Reuses sibling workspaces if present, builds `working/REPORT_DOSSIER.md`, generates & visually checks diagrams in `assets/figures/`, drafts Roman front matter + Arabic Chapters 1–6 (`DOCX` only, never `PDF`), and verifies Word fields/layout.
4. **Finish in Word:** Replace any screenshot boxes (if placeholders were chosen), press `Ctrl + A` then `F9` to refresh TOC page numbers, and save (`Ctrl + S`).

</details>

<details>
<summary><b>📊 Project Presentation (<code>project-ppt.md</code>) — 7–10 Slide Defense PPTX</b></summary>

1. **4 MCQ Prompts:** Project Title & Subtitle, Slide Count (`8` recommended, `7`, or `10`), Candidate/Institutional Metadata (auto-detects existing report/dossier if present), and Results Slide Screenshots (*Auto-capture read-only*, *Placeholders*, or *Verified highlights*).
2. **Automated Build (`ppt_workspace/`):** Writes `working/PPT_DOSSIER.md` (approximate counts for mutable data), drafts `content/SLIDE_DECK_CONTENT.md` with 2–3 sentence defense speaker notes, and runs `scripts/build_ppt.py`.
3. **3-Layer QA Gate:** Runs `verify_ppt.py` bounding-box/overlap checks, renders every slide to PNG in `working/preview_slides/`, and visually inspects each image before delivery.

</details>

<details>
<summary><b>📝 Project Synopsis (<code>project-synopsis.md</code>) — 4–6 Page Academic DOCX</b></summary>

1. **4 MCQ Prompts:** Project Title, Synopsis Length (`4–6 pages` recommended), Personal/Institutional Metadata (with conditional extraction from an existing report), and Project Screenshots (*Auto-capture*, *Placeholders*, or *Skip — recommended for 4–6 pages*).
2. **Automated Build (`synopsis_workspace/`):** Writes `working/SYNOPSIS_DOSSIER.md`, drafts all 6 standard sections (`Introduction`, `Objective`, `Methodology`, `Facilities Required`, `Expected Outcomes`, `IEEE References`), builds `<Project_Name>_Synopsis.docx` (`DOCX` only), and audits page count and formatting.

</details>

<details>
<summary><b>🧪 Software Testing Documentation (<code>software-testing.md</code>) — Test_Cases.xlsx + Testing_Report.docx</b></summary>

1. **Module & Rule Extraction:** Identifies every application module, route, validation rule, and boundary condition from the codebase (reusing `PROJECT_INTELLIGENCE.md` if present).
2. **4-Category Test Suite:** Generates **Positive**, **Negative**, **Boundary**, and **Integration** test cases with synthetic test data and expected results.
3. **Honest Execution & Dual Output:** Optionally runs existing read-only automated tests (`Pass`/`Fail` logged; unexecuted cases marked `Not executed`), builds `Test_Cases.xlsx` (live `COUNTIF`/`COUNTIFS` dashboard + master suite) and `Testing_Report.docx`.

</details>

<details>
<summary><b>🧠 Shared Project Intelligence (<code>shared-project-intelligence.md</code>) — Unified project_workspace/</b></summary>

1. **Single-Scan Master Dossier:** Inspects the codebase once (read-only) and maintains `project_workspace/PROJECT_INTELLIGENCE.md` (metadata, tech stack, modules, DB schema, API endpoints, architecture, verified screenshots, confirmed/unknown evidence).
2. **Reusable Personal Details:** Saves user-entered author/candidate/supervisor/institution details to `project_workspace/PERSONAL_DETAILS.md` so all subsequent skills auto-populate them without re-asking.

</details>

<details>
<summary><b>🔬 Research Paper Generator (<code>research-paper.md</code>) — Autonomous Research Paper DOCX</b></summary>

1. **Self-Contained Academic Workflow:** Selects the research approach (empirical, experimental, comparative, theoretical, qualitative, or design-science) and discovers/verifies scholarly sources across academic databases (`SOURCE_REGISTRY.md`, `RESEARCH_EVIDENCE.md`).
2. **Experiments & Formatting:** Runs feasible dataset experiments (`EXPERIMENT_LOG.md`), discovers target journal/conference formatting rules, verifies all citations (`REFERENCES_VERIFICATION.md`), and builds `<Research_Topic>_Research_Paper.docx` with multi-layer QA (`RESEARCH_QA.md`).

</details>

<details>
<summary><b>📚 Review Paper Generator (<code>review-paper.md</code>) — Narrative / SLR / Scoping / Bibliometric / Meta-Analysis DOCX</b></summary>

1. **Protocol-Driven Literature Synthesis:** Selects the review type (Narrative, Systematic PRISMA 2020, Scoping PRISMA-ScR, Bibliometric, or Meta-Analysis), logs database queries (`SEARCH_LOG.md`), and runs auditable 5-stage screening (`SCREENING_LOG.md`).
2. **Matrix, Gaps & DOCX:** Extracts structured study data (`LITERATURE_MATRIX.md`), synthesizes themes and evidence-backed research gaps, verifies citations (`REFERENCES_VERIFICATION.md`), and builds `<Research_Topic>_Review_Paper.docx` (`REVIEW_QA.md`).

</details>

<details>
<summary><b>📄 README Creation Guide (<code>README_CREATION_GUIDE.md</code>) — Production README.md</b></summary>

1. **Auto-Run Directive:** Paste directly into any Antigravity chat (even without extra prompt text) to immediately inspect the codebase and sibling workspaces.
2. **MCQ Intake:** Confirms **GIF / Screenshot Auto-Capture** (read-only app run or custom banner), **License**, **Live Demo / Docs Links**, and **Tone / Length**.
3. **12-Section Blueprint:** Produces a scannable `README.md` with centered hero banner, purposeful Shields.io badges, demo visual, Mermaid architecture, tech stack table, quickstart, `tree` structure, and roadmap.

</details>

---

## 📂 Output Structure

All skills enclose their generated artifacts inside a single unified `project_workspace/` folder (initialized on the first run of any skill) so your project root stays clean:

```text
your-project/
└── project_workspace/
    ├── PROJECT_INTELLIGENCE.md    # Shared codebase dossier (metadata, stack, modules, DB, APIs, evidence)
    ├── PERSONAL_DETAILS.md        # Reusable candidate/author/supervisor/institution metadata
    ├── assets/
    │   ├── screenshots/           # Verified UI/CLI screenshots
    │   └── diagrams/              # Shared architecture, ER & DFD PNGs
    ├── report/                    # Project Report content, scripts & <Project_Name>_Report.docx
    ├── ppt/                       # Presentation content, scripts, slide PNGs & <Project_Name>_Presentation.pptx
    ├── synopsis/                  # Synopsis dossier, script & <Project_Name>_Synopsis.docx
    ├── testing/                   # TESTING_DOSSIER.md, Test_Cases.xlsx & Testing_Report.docx
    ├── research/                  # SOURCE_REGISTRY.md, RESEARCH_EVIDENCE.md & <Topic>_Research_Paper.docx
    ├── review/                    # SEARCH_LOG.md, SCREENING_LOG.md, LITERATURE_MATRIX.md & <Topic>_Review_Paper.docx
    └── readme/                    # README visual assets (demo.gif, banner.png)
```

---

## 🗺️ Roadmap

- [x] Academic Project Report skill (`51–60` pages, smart pagination & QA)
- [x] Academic Project Presentation skill (`7–10` slides, 3-layer visual check)
- [x] Academic Project Synopsis skill (`4–6` pages, IEEE references)
- [x] Software Testing Documentation skill (`Test_Cases.xlsx` + `Testing_Report.docx`)
- [x] Shared Project Intelligence & reusable `PERSONAL_DETAILS.md` (`project_workspace/`)
- [x] Autonomous Research Paper & Review Paper Generator skills (`DOCX` + verified citations)
- [x] Empirical README Creation Guide (`EventualShop` + `100` `awesome-readme` repos)
- [ ] One-command skill installer / CLI helper for Antigravity workspaces

---

## 📜 License & Commercial Use

Copyright © 2026 **Harshit Singla**. All rights reserved.

- **Personal, Academic & Non-Commercial Use:** You are free to view, clone, and use these skills for personal learning, academic submissions, and non-commercial projects.
- **Commercial Use:** If you wish to use, distribute, or integrate any part of this repository for **commercial purposes** (including paid products, client deliverables, or commercial training/services), **please contact the author first** via [GitHub (@Harshit-Singla-001)](https://github.com/Harshit-Singla-001) or [open an issue](https://github.com/Harshit-Singla-001/LLM-Skills/issues/new) to obtain written commercial permission.

<p align="right">(<a href="#top">⬆️ Back to top</a>)</p>
