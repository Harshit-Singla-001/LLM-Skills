---
name: academic-project-synopsis
description: Investigates an active software project and creates a clean, concise, defense-ready academic Project Synopsis as an editable Word DOCX (4–6 pages by default). Interactively confirms project title and metadata (defaulting to clean dummy placeholders first, with conditional extraction from an existing report if present), inspects source code for verified facts, builds the DOCX inside synopsis_workspace/, and verifies layout, page count, and formatting. DOCX output only; never generate or deliver PDF files.
---

# Academic Project Synopsis Skill — Google Antigravity

## 1. Purpose and Non-Negotiable Requirements

Act as the project investigator, technical analyst, synopsis writer, DOCX builder, and quality-assurance agent.

Create a concise, professionally formatted **Project Synopsis** as an editable Microsoft Word `.docx` file following standard academic synopsis structure (**4–6 pages** by default, including the unnumbered Title Page).

### Mandatory Rules

1. **DOCX Only**: Final deliverable format is editable Word `.docx`. Never generate, export, or deliver a PDF.
2. **Single Unified Workspace (`project_workspace/`) & Strict Read-Only Source Rule**: Always create/use `project_workspace/` at the project root on the first run of any skill. Store every synopsis artifact, dossier, script, and deliverable inside `project_workspace/synopsis/`, save user-entered personal details in `project_workspace/PERSONAL_DETAILS.md`, and create/update `project_workspace/PROJECT_INTELLIGENCE.md` so subsequent skills reuse verified codebase facts without re-scanning the repo. Never scatter temporary files in the main project root and **NEVER modify original application source files, configs, or database files**—even when running the app to capture screenshots. If the app fails to start, has a missing dependency, or requires login/API keys, **stop immediately** and use `ask_question` (MCQ) to present solution options to the user (never silently patch the codebase).
3. **Interactive Intake First**: Confirm project title, target length, and personal/institutional metadata with the user before drafting (see Section 3).
4. **Codebase-Verified Facts Only**: Inspect the actual project repository before writing technical content. Never invent features, frameworks, libraries, algorithms, or outcomes.
5. **Approximate Mutable Numbers**: Never hardcode mutable or non-fixed runtime/dataset counts (such as `505` records or exact live row totals). Always express mutable counts **approximately** based on context (e.g., `500+` or `around 500`), reserving exact numbers strictly for fixed architectural constants.
6. **No Raw LaTeX or Markdown Leaks**: Never emit raw `$...$`, `\mathbf`, `\mathcal`, `\text{`, `**`, or `###` into Word paragraphs or tables. Render any math with clean Unicode symbols (`xᵢ`, `∈`, `∑`, `≤`, `→`) or formatted Word runs.
7. **Verify Before Finishing**: Reopen the generated `.docx` (via Word COM on Windows or `python-docx`), verify page count (`4–6` pages), zero completely blank pages, zero raw syntax leaks, and clean typography/margins before delivering `SYNOPSIS_QA.md`.

This skill is intended for Google Antigravity.

## 2. Reference Materials and Source Priority

The user may provide:

- A source-code repository or active workspace.
- An existing `.docx` project report in the project root or `report_workspace/deliverables/`.
- An existing `report_workspace/working/REPORT_DOSSIER.md`.
- A README or institutional synopsis template.
- A file containing student, faculty guide, and institutional details.

Use the following priority when sources disagree:

1. Explicit user corrections and instructions.
2. Institutional synopsis guidelines (if provided).
3. Actual source code and verified application behaviour.
4. Existing verified project dossier (`REPORT_DOSSIER.md`) and documentation.
5. General software engineering knowledge for framing.

## 3. Pre-Draft Interactive Intake ("Grill-Me" Confirmation)

Before asking questions, **check the workspace** for `project_workspace/PROJECT_INTELLIGENCE.md`, `project_workspace/PERSONAL_DETAILS.md`, any existing sibling workspace folders (`project_workspace/`, `report_workspace/`, `ppt_workspace/`, `testing_workspace/`, `assets/`), or an existing report `.docx` in the project root folder or inside `report_workspace/deliverables/` / `project_workspace/report/deliverables/` (or `REPORT_DOSSIER.md`), and reuse verified dossiers, diagrams, screenshots, and metadata to save processing.

Then ask the user concisely to confirm:

1. **Project Name / Title**: Confirm the exact formal title of the project to display on the Title Page.
2. **Synopsis Length**: Confirm target length—default **`4–6 pages (Recommended)`** (or accept a custom target).
3. **Personal & Institutional Metadata** (Candidate Name(s), Roll No.(s), Semester & Batch, Degree & Branch, Department, Institution/College Name, Faculty Guide Name):
   Check `project_workspace/PERSONAL_DETAILS.md` (or `PERSONAL_DETAILS.md`) first. If saved details exist, offer `Reuse saved details from PERSONAL_DETAILS.md (Recommended)` first; otherwise present the options in this **exact order**:
   - **Option 1 (First)**: `Use clean dummy placeholders ([Candidate Name], [Roll No.], etc.)`
   - **Option 2 (Conditional)**:
     - **If a report `.docx` (or `REPORT_DOSSIER.md`) exists** in the root folder or `report_workspace/deliverables/` / `project_workspace/report/deliverables/`: show `Extract from existing report (<filename>)`.
     - **If NO report exists** in those locations: **do not** show the extract-from-report option; instead show `Provide a file path in the workspace`.
   - **Option 3**: `I will enter the details directly in chat` *(whenever the user enters details here, save/update them in `project_workspace/PERSONAL_DETAILS.md` or `<active_workspace>/PERSONAL_DETAILS.md` for future skills)*
4. **Project Screenshots**: Ask using `ask_question` (MCQ) how the user wants to handle project screenshots (keeping any inclusion compact—max 1–2 key screens—so the synopsis stays within `4–6` pages):
   - **`Allow Antigravity to run the app & capture real screenshots automatically (strictly read-only — no code edits)`**: Launch the app without modifying any source/config files and embed 1–2 genuine UI/CLI screenshots. If the app fails to start or requires login/setup, stop and ask the user via `ask_question` with solution options (e.g., *User starts/fixes app & retry*, *Switch to placeholders*, or *Skip screenshots*).
   - **`Insert replaceable screenshot placeholders (I will add screenshots myself later)`**: Reserve 1–2 clean single-click replaceable screenshot boxes.
   - **`No — skip screenshots (Recommended for concise 4–6 page synopsis)`**: Omit screenshots and cover the expected outcome with verified system capabilities and metrics.

If the user explicitly asks to proceed immediately with defaults/placeholders, use **4–6 pages** and clean `[Placeholder]` values for any missing personal details.

## 4. Repository Inspection and Evidence Dossier

Before writing the synopsis, identify the active project root. Check `project_workspace/PROJECT_INTELLIGENCE.md` (and any legacy sibling folders `report_workspace/`, `ppt_workspace/`, `synopsis_workspace/`, `assets/`) first. If `project_workspace/PROJECT_INTELLIGENCE.md` does not exist yet, create it during this first run (Project Metadata, Tech Stack, Modules, DB Schema, API Endpoints, Architecture, Verified Screenshots, Evidence & Unknowns) so future skills reuse it without re-scanning the codebase; if it already exists, reuse its verified facts and only delta-check recent code changes.

Inspect relevant files such as:

- `README.md`, `package.json`, `requirements.txt`, `pyproject.toml`.
- Entry points, routes, core algorithms/modules, and database models/schemas.
- `.env.example` (never `.env` secret values).

### Security Restrictions

Never copy `.env` values, API keys, database passwords, JWT secrets, access tokens, or private user data into the synopsis or dossier.

### Project Dossier (`synopsis_workspace/working/SYNOPSIS_DOSSIER.md`)

Record **Confirmed Facts** (verified stack, libraries, algorithms, modules, system requirements), **Inferences**, and **Placeholders / Unknowns**.

## 5. Synopsis Structure (Standard Academic Format)

Follow this exact structure unless an institutional template specifies otherwise:

### Title Page (Page 1, Unnumbered)
- **Department Header**: e.g., `Department of Computer Science & Engineering` (centered).
- **Document Header**: `PROJECT SYNOPSIS` (or `PROJECT FILE` if specified, centered, bold).
- **Project Title Block**: `TITLE OF PROJECT:` followed by the bold Project Title.
- **Metadata Block**: Clean 2-column layout or structured block showing:
  - `Faculty Guide:` `<Guide Name>`
  - `Students:` `<Student Name(s) - Roll No.(s)>`
  - `Degree & Branch:` e.g., `B.Tech – <Branch> (<Section/Batch>)`
- **Institution Footer Block**: `<College / Institution Name, City - Pin Code>` (centered, bold).

### Main Sections (Pages 2–6)

1. **INTRODUCTION**
   - Concise overview of the problem domain, why the topic matters, what the proposed project is, core technologies/algorithms/architecture applied, and practical value.
   - **Rationale (Justification – Why Needed?)**: 2 focused paragraphs explaining the limitations of manual/existing workflows and how the proposed system solves them.

2. **OBJECTIVE**
   - Brief lead-in (`The main objectives of the proposed project are:`) followed by 4–6 crisp, action-oriented bullet points (`To develop...`, `To automate...`, `To implement...`, etc.) grounded in verified code.

3. **METHODOLOGY / PLANNING OF WORK**
   - Brief overview of the structured development approach (SDLC model).
   - **Research Type**: e.g., Applied Research / Full-Stack Engineering (1–2 sentences).
   - **Unit of Study**: System scope and runtime environment (1–2 sentences).
   - **Methods Used**: Concise stage-by-stage breakdown:
     - *Requirement Analysis*
     - *System Design*
     - *Core Algorithm / Architecture Development*
     - *Coding Implementation* (mentioning actual verified libraries/frameworks)
     - *Testing and Debugging*
     - *Analysis and Documentation*
   - **Tools for Data Collection / Analysis**: Verified datasets, console/API/UI verification, and logical validation.

4. **FACILITIES REQUIRED FOR PROPOSED WORK**
   - Brief paragraph on local/cloud environment needs.
   - **Software / Hardware Requirements**:
     - *Software Requirements*: Bulleted list of verified languages, frameworks, compilers/runtimes, database, IDE/tools, and OS.
     - *Hardware Requirements*: Bulleted list of processor/RAM/storage/peripherals.

5. **EXPECTED OUTCOMES**
   - 2 concise paragraphs summarizing the functional system deliverables, verified capabilities, and technical/academic learning outcomes.

6. **REFERENCES (IEEE Format)**
   - Numbered `[1], [2], [3]...` genuine, traceable IEEE-formatted references (official technology documentation, standard textbooks, or verified papers). Never invent authors, URLs, or DOIs.

## 6. Formatting & Typography Specifications

- **Paper Size**: A4 (`21.0 cm × 29.7 cm`), Portrait.
- **Margins**: `1.75–2.5 cm` left/right and `1.8–2.0 cm` top/bottom (clean, balanced academic layout; consistent across all sections).
- **Body Font & Paragraph Spacing**: `Times New Roman`, `12 pt`, Regular, Black (`#000000`), Justified, **`1.5` line spacing**, **`10 pt` after body paragraphs** (`space_after = Pt(10)`), and **`6–8 pt` after bullet items** (`12 pt` after the final bullet in a list).
- **Headings**:
  - Title Page headers: `16–20 pt` Bold.
  - Major Section Headings (`INTRODUCTION`, `OBJECTIVE`, `METHODOLOGY / PLANNING OF WORK`, `FACILITIES REQUIRED FOR PROPOSED WORK`, `EXPECTED OUTCOMES`, `REFERENCES (IEEE Format)`): `14–16 pt` Bold, `space_before = Pt(16)`, `space_after = Pt(8)`, `keep_with_next = True`.
  - Subheadings (`Rationale`, `Research Type`, `Methods Used`, `Software Requirements`, etc.): `12–13 pt` Bold, `space_before = Pt(12)`, `space_after = Pt(6)`, `keep_with_next = True`.
- **Page Numbering**: Title Page unnumbered (`different_first_page_header_footer = True`); remaining pages numbered `1, 2, 3, ...` (or `2, 3, ...`) centered in the footer in `Times New Roman 10 pt`.
- **Tables (if used)**: Initialize `doc.add_table(rows=1, cols=N)` and append rows via `table.add_row()`—never leave blank rows.

### Smart Pagination & Layout Thresholds (Same Rules as `project-report.md`)

1. **80% Page Threshold (No Orphaned Headings at Bottom of Page)**:
   - Never start a major section (`1. INTRODUCTION`, `2. OBJECTIVE`, etc.) or subheading **below 80% of the page height** (in the bottom 20% of the page), and never leave a heading + 1 lead-in line (e.g., `"The main objectives of the proposed project are:"`) stranded at the bottom of a page while its bullet points or paragraphs jump to the next page.
   - Set `keep_with_next = True` on **all headings** AND on **short lead-in paragraphs** immediately preceding a bullet list, and verify via Word COM vertical position (`wdVerticalPositionRelativeToPage`) that no heading starts below 80% of printable page height.
2. **Zero Completely Empty Pages (`0%`-fill) & No Standalone `add_page_break()`**:
   - Use `page_break_before = True` on the first section heading after the Title Page rather than standalone empty `add_page_break()` paragraphs. Every physical page (`1..total_pages`) must have visible content (`Fill > 0%`).
3. **30% Minimum Page Fill on Trailing Pages**:
   - No page (including the final page) may have **less than 30% vertical content fill** (`(last_element_bottom - top_margin) / printable_height > 0.30`). If a few trailing lines spill onto an extra page, tighten preceding paragraph spacing or condense slightly so the `< 30%` spillover page is eliminated cleanly.
4. **Never Convert to PDF for Inspection**: Do not generate or export temporary PDFs. Use Microsoft Word COM (`Word.Application`, `doc.Repaginate()`) + `python-docx` to verify layout, page count (`4–6` pages), zero empty table rows, and zero raw LaTeX/Markdown leaks.

## 7. Dedicated Workspace Organization

All generated files must stay inside `synopsis_workspace/`:

```text
project-root/
│
├── original-project-files/              # Untouched application source
│
└── synopsis_workspace/
    │
    ├── working/
    │   └── SYNOPSIS_DOSSIER.md          # Verified facts, stack & placeholders
    │
    ├── content/
    │   └── synopsis.md                  # Structured synopsis draft
    │
    ├── scripts/
    │   └── build_synopsis.py            # python-docx builder & verifier
    │
    └── deliverables/
        ├── <Project_Name>_Synopsis.docx
        └── SYNOPSIS_QA.md               # Page count, content & placeholder check
```

Name the output file after the confirmed project name: `synopsis_workspace/deliverables/<Project_Name>_Synopsis.docx` (sanitizing `\ / : * ? " < > |` and spaces into underscores).

## 8. Execution Workflow (`update_steps`)

When tracking progress with `update_steps`, execute these **5 steps**:

1. `Inspect source code and confirm metadata`
2. `Create synopsis dossier` (`synopsis_workspace/working/SYNOPSIS_DOSSIER.md`)
3. `Draft synopsis content` (`synopsis_workspace/content/synopsis.md`)
4. `Build Synopsis DOCX` (`synopsis_workspace/scripts/build_synopsis.py` → `deliverables/<Project_Name>_Synopsis.docx`)
5. `Verify DOCX layout and finalize QA` (reopen `.docx` via Word COM `Word.Application`, run `doc.Repaginate()`, verify `4–6` page count, zero `0%` blank pages, no heading starting below `80%` of page height, no `< 30%` trailing spillover page, zero empty table rows, zero raw LaTeX/Markdown leaks, and write `SYNOPSIS_QA.md`).

## 9. Final Quality-Control Checklist

Before reporting completion, verify:

- [ ] Project title, target length (`4–6` pages), and personal/institutional details confirmed (with dummy placeholders offered first, and report extraction offered only if a report exists in root or `report_workspace/deliverables/`).
- [ ] Technical claims, languages, libraries, and requirements verified against source code (zero secrets exposed, mutable counts expressed approximately).
- [ ] All 6 standard synopsis sections (`INTRODUCTION` + Rationale, `OBJECTIVE`, `METHODOLOGY / PLANNING OF WORK`, `FACILITIES REQUIRED FOR PROPOSED WORK`, `EXPECTED OUTCOMES`, `REFERENCES (IEEE Format)`) are complete and concise.
- [ ] Zero raw LaTeX (`$...$`) or unparsed Markdown (`**`, `###`) leaks; zero blank `0%`-fill pages; zero empty table rows.
- [ ] Smart pagination verified via Word COM: no heading or lead-in line starts below `80%` of page height (no orphaned section headers like `2. OBJECTIVE` at the bottom of a page), and no page has `< 30%` vertical content fill.
- [ ] Final `<Project_Name>_Synopsis.docx` and `SYNOPSIS_QA.md` saved inside `synopsis_workspace/deliverables/` with zero PDFs generated.
