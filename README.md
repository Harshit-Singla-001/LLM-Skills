<div align="center" id="top">

<img src="assets/banner.png" alt="LLM Skills — Antigravity Documentation Suite" width="720" />

# LLM Skills — Antigravity Documentation Suite

**Codebase-driven skills for Google Antigravity that turn any software project into defense-ready Reports, Presentations, Synopses, and READMEs—without ever modifying your source code.**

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
  <img src="https://img.shields.io/badge/Skills-4%20Ready-14B8A6?style=for-the-badge" alt="4 Skills" />
  <img src="https://img.shields.io/badge/Outputs-DOCX%20%7C%20PPTX%20%7C%20MD-6366F1?style=for-the-badge" alt="Outputs" />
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
| **README Blueprint** (`readme-creation-guide`) | [`README_CREATION_GUIDE.md`](./README_CREATION_GUIDE.md) | `README.md` (+ `assets/demo.gif`) | **200–350 lines** synthesized from `EventualShop` & 100 `awesome-readme` repos |

---

## ✨ Key Capabilities

- **Strict Read-Only Source Protection:** Original application code, configs, and databases are **never modified**—even if running the app to capture screenshots hits an error or login gate (the agent pauses and offers MCQ solutions instead).
- **Cross-Workspace Resource Reuse:** Automatically checks `report_workspace/`, `ppt_workspace/`, `synopsis_workspace/`, and `assets/` so dossiers, diagrams, screenshots, and metadata created for one deliverable are reused in the next.
- **Interactive MCQ Intake:** Confirms title, scope, metadata, license, and screenshot preferences via structured multiple-choice prompts before drafting.
- **Optional Auto-Capture Screenshots & GIFs:** When permitted, runs your app read-only to capture genuine UI/CLI screenshots (or stitches `assets/demo.gif` for READMEs), or inserts single-click replaceable placeholders.
- **Automated Quality & Visual Gates:** Verifies Word TOC/field updates and page-fill thresholds (`>30%` trailing fill), checks PPT bounding-box overlaps + rendered slide PNGs, and blocks raw LaTeX/Markdown leaks.

---

## 🏛️ Architecture & Workflow

```mermaid
flowchart LR
    A[Paste Skill .md in Antigravity] --> B[Check Sibling Workspaces & Inspect Repo]
    B --> C[Confirm Scope & Preferences via MCQ]
    C --> D{Screenshots / GIF?}
    D -- Auto-Capture Read-Only --> E[Run App Without Editing Code]
    D -- Placeholders / Skip --> F[Build Verified Dossier & Diagrams]
    E --> F
    F --> G[Generate DOCX / PPTX / README.md]
    G --> H[Run Automated Layout & Visual QA]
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
py -m pip install python-docx python-pptx pillow matplotlib graphviz networkx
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
<summary><b>📄 README Creation Guide (<code>README_CREATION_GUIDE.md</code>) — Production README.md</b></summary>

1. **Auto-Run Directive:** Paste directly into any Antigravity chat (even without extra prompt text) to immediately inspect the codebase and sibling workspaces.
2. **MCQ Intake:** Confirms **GIF / Screenshot Auto-Capture** (read-only app run or custom banner), **License**, **Live Demo / Docs Links**, and **Tone / Length**.
3. **12-Section Blueprint:** Produces a scannable `README.md` with centered hero banner, purposeful Shields.io badges, demo visual, Mermaid architecture, tech stack table, quickstart, `tree` structure, and roadmap.

</details>

---

## 📂 Output Structure

Each skill isolates all generated artifacts inside its own workspace folder so your project root stays clean:

```text
your-project/
├── assets/                    # Captured screenshots, demo.gif, or hero banner
├── report_workspace/
│   ├── content/               # Front matter, chapters 1–6, references, appendices
│   ├── assets/                # Verified PNG diagrams & screenshots
│   ├── scripts/               # Diagram & DOCX build/check scripts
│   ├── working/               # REPORT_DOSSIER.md, outline, manifest, progress log
│   └── deliverables/          # <Project_Name>_Report.docx, REPORT_QA.md
├── ppt_workspace/
│   ├── working/               # PPT_DOSSIER.md & preview_slides/ PNGs
│   ├── content/               # SLIDE_DECK_CONTENT.md (slide text + speaker notes)
│   ├── scripts/               # build_ppt.py & verify_ppt.py
│   └── deliverables/          # <Project_Name>_Presentation.pptx & PPT_QA.md
└── synopsis_workspace/
    ├── working/               # SYNOPSIS_DOSSIER.md
    ├── content/               # synopsis.md
    ├── scripts/               # build_synopsis.py
    └── deliverables/          # <Project_Name>_Synopsis.docx & SYNOPSIS_QA.md
```

---

## 🗺️ Roadmap

- [x] Academic Project Report skill (`51–60` pages, smart pagination & QA)
- [x] Academic Project Presentation skill (`7–10` slides, 3-layer visual check)
- [x] Academic Project Synopsis skill (`4–6` pages, IEEE references)
- [x] Empirical README Creation Guide (`EventualShop` + `100` `awesome-readme` repos)
- [x] Cross-workspace resource reuse & strict read-only source protection
- [ ] One-command skill installer / CLI helper for Antigravity workspaces

---

## 📜 License & Commercial Use

Copyright © 2026 **Harshit Singla**. All rights reserved.

- **Personal, Academic & Non-Commercial Use:** You are free to view, clone, and use these skills for personal learning, academic submissions, and non-commercial projects.
- **Commercial Use:** If you wish to use, distribute, or integrate any part of this repository for **commercial purposes** (including paid products, client deliverables, or commercial training/services), **please contact the author first** via [GitHub (@Harshit-Singla-001)](https://github.com/Harshit-Singla-001) or [open an issue](https://github.com/Harshit-Singla-001/LLM-Skills/issues/new) to obtain written commercial permission.

<p align="right">(<a href="#top">⬆️ Back to top</a>)</p>
