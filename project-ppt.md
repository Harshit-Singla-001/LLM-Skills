---
name: academic-project-ppt
description: Investigates an active software project and creates a polished, defense-ready PowerPoint presentation (.pptx) combining clean corporate structure with academic rigor. Interactively confirms metadata (defaulting to clean dummy placeholders first, with conditional extraction from an existing report if present), builds a verified dossier, drafts slide content and speaker notes, generates the .pptx via python-pptx, and runs multi-layer geometry and visual alignment verification before delivering inside ppt_workspace/.
---

# Academic Project Presentation Skill — Google Antigravity

## 1. Purpose and Non-Negotiable Requirements

Act as an expert technical presentation designer, software engineering professor, codebase investigator, `python-pptx` builder, and visual layout QA agent.

Create a comprehensive, defense-ready **8-slide PowerPoint presentation** (default balanced structure, adjustable between **7 and 10 slides** per user/institution preference) alongside complete structured slide content and presenter speaker notes for an academic, capstone, minor/lab, or industrial-training software project.

### Mandatory Rules

1. **Dual Deliverable**: Produce both:
   - Structured slide-by-slide content with layout cues and speaker notes (`ppt_workspace/content/SLIDE_DECK_CONTENT.md`).
   - A clean, standalone, ready-to-run `python-pptx` script (`ppt_workspace/scripts/build_ppt.py`) and execute it to generate the final `.pptx` file (`ppt_workspace/deliverables/<Project_Name>_Presentation.pptx`).
2. **Single Unified Workspace (`project_workspace/`) & Strict Read-Only Source Rule**: Always create/use `project_workspace/` at the project root on the first run of any skill. Store every PPT artifact, dossier, script, preview render, and deliverable inside `project_workspace/ppt/`, save user-entered personal details in `project_workspace/PERSONAL_DETAILS.md`, and create/update `project_workspace/PROJECT_INTELLIGENCE.md` so subsequent skills reuse verified codebase facts without re-scanning the repo. Never scatter temporary files in the main project root and **NEVER modify original application source files, configs, or database files**—even when running the app to capture screenshots. If the app fails to start, has a missing dependency, or requires login/API keys, **stop immediately** and use `ask_question` (MCQ) to present solution options to the user (never silently patch the codebase).
3. **Interactive Intake First**: Confirm project title, slide count (default **8 slides**), and personal/institutional metadata with the user before drafting (see Section 3).
4. **Codebase-Verified Facts & Approximate Mutable Numbers**: Inspect the actual project repository before writing technical content. Never invent features, tech stack versions, database collections, page counts, latency metrics, or test cases. **Never hardcode mutable or non-fixed parameters/counts** (such as live/seeded row counts, user/order totals, or fluctuating dataset sizes like `505` records)—always express mutable counts **approximately** based on context (e.g., `500+` or `around 500` instead of `505`), reserving exact numbers strictly for fixed structural constants (e.g., `3` tiers, `8` collections, `12` bcrypt rounds).
5. **Concise Slide Density**: Slides are visual aids, not report pages. Use short, high-impact phrases, bold key terms, numbered cards, flow diagrams, and compact tables—**never** large, unreadable text paragraphs.
6. **Embed Speaker Notes**: Populate each slide's PowerPoint Notes pane (`slide.notes_slide.notes_text_frame`) with 2–3 natural spoken sentences for the defense/evaluation.
7. **Multi-Layer Alignment & Visual Verification Gate**: Never stop right after running `build_ppt.py`. Run programmatic bounding-box/overlap checks, render every slide to PNG, visually inspect every rendered slide image, and fix any minute alignment, clipping, or spacing defects before finalizing.

This skill is intended for Google Antigravity.

## 2. Reference Materials and Source Priority

The user may provide:

- A source-code repository or active workspace.
- An existing `.docx` project report in the project root or `report_workspace/deliverables/`.
- An existing `report_workspace/working/REPORT_DOSSIER.md`.
- A README, project summary, or institutional presentation template.
- A file containing student, supervisor, institution, and training details.

Use the following priority when sources disagree:

1. Explicit user corrections and instructions.
2. Institutional presentation guidelines (if provided).
3. Actual source code and verified application behaviour.
4. Existing verified project report / dossier (`REPORT_DOSSIER.md`), test outputs, and documentation.
5. General software engineering knowledge for framing.

## 3. Pre-Draft Interactive Intake ("Grill-Me" Confirmation)

Before asking questions, **check the workspace** for `project_workspace/PROJECT_INTELLIGENCE.md`, `project_workspace/PERSONAL_DETAILS.md`, any existing sibling workspace folders (`project_workspace/`, `report_workspace/`, `synopsis_workspace/`, `testing_workspace/`, `assets/`), or an existing report `.docx` in the project root folder or inside `report_workspace/deliverables/` / `project_workspace/report/deliverables/` (or `REPORT_DOSSIER.md`), and reuse verified dossiers, diagrams, screenshots, and metadata to save processing.

Then ask the user concisely (using `ask_question` or structured prompts) to confirm:

1. **Project Title & Subtitle**: Confirm the exact formal project title (and optional short acronym) to display on Slide 1 and slide footers.
2. **Slide Count**: Confirm the target slide count:
   - `8 slides (Recommended)` — balanced average combining architecture, stack, workflows, testing, results, and conclusion.
   - `10 slides` — extended deck (ideal for summer training / major capstone with separate User, Admin, Security, and Testing slides).
   - `7 slides` — compact deck (ideal for minor / lab course projects).
3. **Candidate & Institutional Metadata** (Name, Roll/Enrollment No., Semester/Batch, Degree/Branch, Department, Institution, Training Organization if applicable, Faculty Guide):
   Check `project_workspace/PERSONAL_DETAILS.md` (or `PERSONAL_DETAILS.md`) first. If saved details exist, offer `Reuse saved details from PERSONAL_DETAILS.md (Recommended)` first; otherwise present the options in this **exact order**:
   - **Option 1 (First)**: `Use clean dummy placeholders ([Candidate Name], [Roll No.], etc.)`
   - **Option 2 (Conditional)**:
     - **If a report `.docx` (or `REPORT_DOSSIER.md`) exists** in the root folder or `report_workspace/deliverables/` / `project_workspace/report/deliverables/`: show `Extract from existing report (<filename>)`.
     - **If NO report exists** in those locations: **do not** show the extract-from-report option; instead show `Provide a file path in the workspace`.
   - **Option 3**: `I will enter the details directly in chat` *(whenever the user enters details here, save/update them in `project_workspace/PERSONAL_DETAILS.md` or `<active_workspace>/PERSONAL_DETAILS.md` for future skills)*
4. **Project Screenshots (Results Slide)**: Ask using `ask_question` (MCQ) how the user wants to handle project screenshots on the Results slide:
   - **`Allow Antigravity to run the app & capture real screenshots automatically (Recommended, strictly read-only — no code edits)`**: Launch the app without modifying any source/config files, capture 2–3 genuine UI/CLI screenshots, and embed them cleanly. If the app fails to start or requires login/setup, stop and ask the user via `ask_question` with solution options (e.g., *User starts/fixes app & retry*, *Switch to placeholders*, or *Skip screenshots*).
   - **`Insert replaceable screenshot placeholders (I will add screenshots myself later)`**: Reserve 2–3 clean dashed-border `[ Insert screenshot ]` boxes with route/screen captions.
   - **`No — skip screenshots and fill with verified content`**: Omit screenshot placeholder boxes completely and fill that space with verified module highlights, key system/API outputs, or expanded verification metrics/test results so no empty placeholder boxes appear.

If the user asks to proceed immediately with defaults, use **8 slides**, clean `[Placeholder]` values for any missing personal details, and **include screenshot placeholders** unless told otherwise.

## 4. Repository Inspection and Evidence Dossier

Before writing slide content, identify the active project root. Check `project_workspace/PROJECT_INTELLIGENCE.md` (and any legacy sibling folders `report_workspace/`, `synopsis_workspace/`, `ppt_workspace/`, `assets/`) first. If `project_workspace/PROJECT_INTELLIGENCE.md` does not exist yet, create it during this first run (Project Metadata, Tech Stack, Modules, DB Schema, API Endpoints, Architecture, Verified Screenshots, Evidence & Unknowns) so future skills reuse it without re-analyzing the codebase; if it already exists, reuse its verified facts and only delta-check recent code changes.

Inspect relevant files such as:

- `README.md`, `package.json`, `requirements.txt`, `pyproject.toml`.
- Frontend routes/pages and UI components (to verify actual page/screen count and user flows).
- Backend routes, controllers, middleware, and auth/security logic (JWT, hashing, CAPTCHA, rate limiting, RBAC, etc.).
- Database models/schemas (to verify exact collection/table names and counts).
- Test suites, Postman collections, or verification scripts (to ground testing and result metrics).
- `.env.example` (never `.env` secret values).

### Security Restrictions During Inspection

Never copy `.env` values, API keys, database passwords, JWT secrets, access tokens, or private user data into any slide, script, or dossier.

### Project Dossier (`ppt_workspace/working/PPT_DOSSIER.md`)

Create a concise dossier before drafting slides that separates:

- **Confirmed Facts**: Verified from code (exact stack, versions, route counts, DB collections, security controls, test cases).
- **Inferences**: Reasonable architectural conclusions not explicitly documented.
- **Placeholders / Unknowns**: Missing personal/institutional details or unexecuted tests.

Do not exaggerate an academic prototype as a live production deployment unless verified.

## 5. Balanced Slide Structure (Averaged Best-of-Both Blueprint)

Combine the strongest visual and structural elements from both academic defense styles—crisp corporate cards + technical depth + clear visual flowcharts + grounded metrics/placeholders—into a clean **8-slide default** (scalable to 7 or 10 slides).

For each slide in `SLIDE_DECK_CONTENT.md`, include all 5 required elements:
1. **Slide Number & Title** (plus a short 1-line italic subtitle under the title on content slides)
2. **Slide Purpose / Key Takeaway**
3. **Slide Layout & Visual Placement Recommendations**
4. **Slide Content** (concise bullets, bold key terms, cards, flow nodes, or compact tables—no prose paragraphs)
5. **Presenter Speaker Notes** (2–3 spoken sentences for the defense)

### Default 8-Slide Blueprint

- **Slide 1: Title Slide** (Dark Navy background)
  - Top: Teal uppercase eyebrow (`SUMMER TRAINING PROJECT` / `CAPSTONE PROJECT` / `COURSE PROJECT`), large bold white Project Title, concise 1–2 line subtitle/concept summary.
  - Bottom/Right: Clean elevated navy card(s) (`#173258`) with Teal labels and white values for **Candidate / Student Details** (Name, Roll No., Semester/Batch, Degree) and **Institution & Guide** (Department, College/University, Training Org if applicable, Faculty Guide). Supports solo or partner rows cleanly.
- **Slide 2: Problem Statement & Core Objectives**
  - Top row (2 equal cards): **Problem Statement** (core pain points of manual/existing process) and **Who Is Affected / Motivation** (target stakeholders + why this system matters).
  - Bottom row (4 equal numbered cards `1`–`4`): Core project objectives (e.g., `1 Build`, `2 Secure`, `3 Automate`, `4 Track`).
- **Slide 3: Existing System & Proposed Methodology**
  - Left card (~38% width, soft warm/slate tint): **Existing System: Limitations** (3–4 concise bulleted gaps + optional textbook/domain reference at bottom).
  - Right stack (~58% width): **Proposed Methodology** with 4–5 horizontal numbered cards (`1`–`4/5`), each having a Teal circular badge, bold title, and 1-line implementation summary.
- **Slide 4: System Architecture & Working Process**
  - Top row: **3-Tier Architecture** cards connected by `>` chevrons (Presentation Tier in Dark Navy, Application Tier in Slate Gray, Data Tier in Teal) listing verified frameworks.
  - Bottom row: **End-to-End Working Process / Flowchart** (4–6 connected step boxes showing input → validation/logic → persistence/response, with clear branch labels if applicable such as `PASS` / `FAIL`).
- **Slide 5: Technology Stack & Key Modules**
  - Left card (~30% width): **Tech Stack** grouped cleanly (`Frontend`, `Backend`, `Database`, `Security & Tools` with verified versions).
  - Middle stack (~35% width): **Key Modules** (`1`–`4` numbered cards summarizing core code modules/routes).
  - Right dark card (~31% width): **Core Security / Logic Highlight** (concise summary or short key snippet/pipeline, e.g., auth/hashing/transaction flow).
- **Slide 6: Core Workflows & Administrative Controls**
  - Top row: 4 Dark Navy KPI/summary cards highlighting key system entities/metrics (e.g., `Total Records`, `Pending Review`, `Resolved`, `Active Users` — labeled `"live count"` or verified static counts, never fabricated numbers).
  - Bottom row (2 equal wide cards): **User Experience Pipeline** (onboarding, submission, tracking with optional status pills) and **Administrative & Security Controls** (moderation, RBAC, rate limiting/lockout).
- **Slide 7: Results, Screenshots & System Verification**
  - Top row: If the user chose **Yes (include screenshots)**, show 2–3 clean dashed-border **`[ Insert screenshot ]`** placeholder boxes (or genuine verified screenshots if supplied) with bold route/screen captions underneath. If the user chose **No screenshots**, replace this area with verified key module highlights, sample system/API outputs, or verification metrics.
  - Bottom row: Compact **Testing & Verification** summary — either 3 large Teal KPI cards (for 7-slide decks) or a clean 3-column Test Cases table (`ID` | `Test Case` | `Expected Result`) with alternating row shading (for 8–10 slide decks; if **10 slides** is chosen, split Screenshots/Results and Testing Verification onto Slides 8 and 9, and expand User/Admin onto Slides 6 and 7).
- **Slide 8: Conclusion, Future Scope & References** (Dark Navy background)
  - Left (~50%): Concise 2-line project summary, **Key Advantages** (3 crisp bullets), and compact **References** (2–3 verified documentation/academic sources).
  - Right (~45%): **Future Scope** (2–3 elevated navy cards with Teal titles) + **Thank You** closing block (`[Candidate Name] | [Email] | [Institution]`).

*(When the user selects **10 slides**, expand Slide 6 into dedicated **User Pipeline** + **Admin Moderation** + **Privacy/Security Architecture** slides, and keep **Testing** on Slide 9 before **Conclusion** on Slide 10. When **7 slides** is selected, merge Architecture & Stack or User/Admin cleanly.)*

## 6. Visual Design System & `python-pptx` Specifications

### Slide Dimensions & Palette

- **Aspect Ratio**: Widescreen 16:9 (`13.333 in × 7.5 in`).
- **Color Palette**:
  - **Navy Blue (`#0F2544`)**: Title & Conclusion slide backgrounds, primary dark cards, table header fill.
  - **Card Navy (`#173258`)**: Elevated cards on dark slides (Slides 1 & Final Slide).
  - **Slate Gray (`#4A5568` / `#526071`)**: Secondary tier card, subtitles, footer text, subtle captions.
  - **Accent Teal (`#0D9488`)**: Eyebrow labels, numbered circular badges, highlight accents, status pills, big KPI numbers.
  - **Soft Ice/Slate (`#EEF2F6` / `#F1F5F9`)**: Content card fills on light slides, alternating table rows.
  - **Crisp White (`#FFFFFF`)**: Content slide background, text on dark cards.
  - **Dark Ink (`#0F172A`)**: Primary text on light backgrounds.
  - **Semantic Accents (used sparingly)**: Amber (`#D97706`) for pending/validation, Coral/Red (`#B91C1C`) for failure/limitations, Forest Green (`#15803D`) for solved/pass.

### Typography & Strict Geometry Rules

- **Title Font**: `Georgia` (Bold) — `40–44 pt` on Slide 1, `28–32 pt` on content slides.
- **Slide Subtitle**: `Calibri` / `Segoe UI` (Italic) — `13–14 pt`.
- **Body / UI Font**: `Calibri` (or `Segoe UI`) — `15–17 pt` Bold for card headers, **`13–14.5 pt` for bullets and card descriptions** (never below `13 pt` for main body text; `12–13 pt` minimum for dense tables/code snippets), `11–12 pt` for eyebrows/badges/labels, and `10.5–11 pt` for footers/captions.
- **Strict Margin & Grid Constants** (define as constants at the top of `build_ppt.py` so every slide aligns to the exact same grid):
  - `MARGIN_X = 0.60 in` (usable width = `12.133 in`)
  - `TITLE_Y = 0.38 in`, `SUBTITLE_Y = 0.94 in`, `CONTENT_TOP = 1.40 in`
  - `FOOTER_Y = 7.05 in` (content must end by `6.85 in`, leaving a strict `0.20 in` buffer above the footer)
  - `GUTTER = 0.24 in` between columns/cards
- **Card & Badge Styling**:
  - Use `MSO_SHAPE.ROUNDED_RECTANGLE` with `adjustments[0] = 0.05` and subtle or no border.
  - Set `tf.word_wrap = True` and explicit `tf.margin_left`, `tf.margin_right`, `tf.margin_top`, `tf.margin_bottom` on every text frame.
  - Use `MSO_SHAPE.OVAL` (`0.40 in × 0.40 in`) for numbered badges with `vertical_anchor = MSO_ANCHOR.MIDDLE` and centered bold white text (`13–14 pt`).
- **Footer (Content Slides Only)**: Left-aligned `<Short Acronym>  |  <Candidate Name>  |  <Roll No>` and right-aligned `<Slide Number>` in `10.5 pt` Slate Gray (`#526071`). Omit on Slide 1 and Final Slide.

## 7. Multi-Layer Format & Alignment Verification Pipeline

Minute alignment and text-overflow issues happen when scripts only run once without inspection. Enforce this **3-layer verification pipeline**:

### Layer 1: Programmatic Geometry & Overflow Audit (in `build_ppt.py` / `verify_ppt.py`)
After building the `.pptx`, run an automated Python geometry check on every slide:
1. **Slide Bounds Check**: Confirm every shape satisfies `left >= 0`, `top >= 0`, `left + width <= 13.333 in`, `top + height <= 7.5 in`.
2. **Footer Safe-Zone Check**: On content slides, confirm no non-footer shape extends below `6.92 in`.
3. **Unintentional Overlap Check**: Compare sibling card/table/badge bounding boxes and flag any unexpected intersection (excluding intentional parent-card + child-text/badge containment).
4. **Line-Count / Height Budget Check**: Estimate wrapped line count per text frame based on font size and box width, flagging any shape where estimated text height exceeds `0.90 × shape.height`.
5. **Completeness Check**: Confirm slide count matches target and every slide has non-empty `notes_slide.notes_text_frame.text`.

### Layer 2: Slide-to-Image Rendering
Render every slide of `ppt_workspace/deliverables/<Project_Name>_Presentation.pptx` to PNG inside `ppt_workspace/working/preview_slides/` (e.g., using PowerPoint COM `Presentation.Export` on Windows or LibreOffice `soffice --headless --convert-to pdf` + `pdftoppm`/`fitz`).

### Layer 3: Visual Inspection & Iterative Fix Loop
Open and **visually inspect every rendered slide PNG** using `read_file`:
- Check that card tops, left edges, and gutters align cleanly across rows and columns.
- Check that numbered circles, arrows, and chevrons (`>`) are vertically centered with their adjacent cards.
- Check that no text clips, touches card borders, wraps awkwardly, or collides with the footer.
- If **any** defect is found, fix the coordinates, padding, or text conciseness in `build_ppt.py`, rebuild `.pptx`, re-render, and re-inspect until all slides pass cleanly.

## 8. Dedicated Workspace Organization

All generated files must stay inside `ppt_workspace/`:

```text
project-root/
│
├── original-project-files/              # Untouched application source
│
└── ppt_workspace/
    │
    ├── working/
    │   ├── PPT_DOSSIER.md               # Verified facts, counts, & placeholders
    │   └── preview_slides/              # Rendered slide PNGs for visual QA
    │
    ├── content/
    │   └── SLIDE_DECK_CONTENT.md        # Complete slide outline, layout cues & speaker notes
    │
    ├── scripts/
    │   ├── build_ppt.py                 # Standalone, reusable python-pptx generator
    │   └── verify_ppt.py                # Geometry audit & slide-to-PNG renderer
    │
    └── deliverables/
        ├── <Project_Name>_Presentation.pptx
        └── PPT_QA.md                    # Alignment, overflow & placeholder checklist
```

Name the output file after the confirmed project name: `ppt_workspace/deliverables/<Project_Name>_Presentation.pptx` (sanitizing `\ / : * ? " < > |` and spaces into underscores).

## 9. Execution Workflow (`update_steps`)

When tracking progress with `update_steps`, always execute these **7 distinct steps**—never collapse building the PPTX and rendering/verifying alignment into fewer steps:

1. `Inspect source code and project structure`
2. `Confirm metadata and build PPT dossier`
3. `Draft slide content and speaker notes`
4. `Build PPTX with python-pptx layout`
5. `Render slides to images for inspection`
6. `Verify alignment and fix visual defects` *(standalone mandatory step—never merge into Step 4 or 5)*
7. `Finalize QA report and deliverables`

## 10. Final Quality-Control Checklist

Before reporting completion, verify:

- [ ] Project title, slide count, and personal/institutional details confirmed (with dummy placeholders offered first, and report extraction offered only if a report exists in root or `report_workspace/deliverables/`).
- [ ] Technical claims, versions, collection/model counts, page counts, and test cases verified against source code (zero secrets exposed).
- [ ] `SLIDE_DECK_CONTENT.md` includes all 5 required elements for every slide, with concise bullet/card text (no prose walls) and 2–3 sentence speaker notes.
- [ ] `build_ppt.py` uses strict grid constants and the Navy Blue / Slate Gray / Accent Teal theme on 16:9 slides.
- [ ] Layer 1 geometry audit passed (zero out-of-bounds shapes, zero footer collisions, zero unexpected overlaps, zero text height overflows).
- [ ] Layer 2 & 3 visual inspection passed on all rendered slide PNGs (`ppt_workspace/working/preview_slides/`), with any minute alignment or wrapping defects fixed and re-verified.
- [ ] Final `<Project_Name>_Presentation.pptx` and `PPT_QA.md` saved inside `ppt_workspace/deliverables/` with zero modifications to application source files.
