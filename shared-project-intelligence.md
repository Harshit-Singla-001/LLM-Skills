---
name: shared-project-intelligence
description: Inspects an active software repository once in strict read-only mode and builds a standardized, reusable project dossier (PROJECT_INTELLIGENCE.md) and personal/institutional metadata store (PERSONAL_DETAILS.md) inside a single unified project_workspace/ folder. Eliminates repeated codebase analysis across Report, PPT, Synopsis, Testing, and README skills while maintaining verified screenshots, architecture, DB schema, API endpoints, and evidence/unknowns tracking.
---

# Shared Project Intelligence Skill — Google Antigravity

## 1. Purpose and Non-Negotiable Requirements

Act as the central codebase analyst, architecture mapper, screenshot archivist, and metadata steward.

Instead of re-scanning the entire repository from scratch for every document (Project Report, Presentation, Synopsis, Software Testing, README), build and maintain **one standardized, verified project dossier** inside **one unified workspace folder (`project_workspace/`)** that encloses all skill-generated artifacts.

### Mandatory Rules

1. **Single Unified Workspace (`project_workspace/`)**:
   - Create and maintain `project_workspace/` at the repository root and enclose all skill artifacts, dossiers, diagrams, screenshots, scripts, and deliverables inside it so the user's source repository stays clean.
   - If legacy sibling workspaces already exist (`report_workspace/`, `ppt_workspace/`, `synopsis_workspace/`, `testing_workspace/`, `assets/`), ingest and reconcile their verified facts, screenshots, and diagrams into `project_workspace/` without deleting the user's existing files unless explicitly asked.
2. **Strict Read-Only Source Rule**: Never modify application source code, configs, or databases—even when running the app to capture screenshots. If the app fails to start or requires login/credentials, stop and ask via `ask_question` (MCQ).
3. **Zero Secret Leakage**: Never copy `.env` values, API keys, database passwords, JWT/session secrets, access tokens, or real user PII into `PROJECT_INTELLIGENCE.md`, `PERSONAL_DETAILS.md`, or screenshots.
4. **Evidence-First Honesty**: Separate **Confirmed Facts** (verified from code/runtime), **Inferences**, **Unknown Information**, and **Conflicts**. Never invent endpoints, schemas, versions, or metrics.
5. **Reusable Personal Details (`PERSONAL_DETAILS.md`)**: Whenever the user provides personal, academic, or institutional details while creating any DOCX, PPTX, or testing document (or directly in this skill), save them to `project_workspace/PERSONAL_DETAILS.md` so every downstream skill can gather them automatically without re-asking.

This skill is intended for Google Antigravity.

---

## 2. Unified Workspace Structure

Enclose all skill outputs inside `project_workspace/`:

```text
project-root/
├── <original-application-source>/          # Untouched source code
└── project_workspace/
    ├── PROJECT_INTELLIGENCE.md             # Standardized master dossier (all skills consume)
    ├── PERSONAL_DETAILS.md                 # Reusable candidate/supervisor/institution details
    ├── assets/
    │   ├── screenshots/                    # Verified application screenshots + manifest
    │   └── diagrams/                       # Shared verified architecture/ER/DFD PNGs
    ├── report/                             # Project Report drafts, scripts, deliverables
    ├── ppt/                                # Presentation drafts, scripts, deliverables
    ├── synopsis/                           # Synopsis drafts, scripts, deliverables
    ├── testing/                            # Test_Cases.xlsx, Testing_Report.docx, logs
    └── readme/                             # README assets (e.g. demo.gif, banner.png)
```

---

## 3. Standardized `PROJECT_INTELLIGENCE.md` Schema

Every section below is mandatory. Use `"Not present in codebase"` or `"Unknown — requires user confirmation"` where applicable—never guess.

### 3.1 Freshness & Verification Header
- **Last Verified Timestamp**: ISO date/time of inspection.
- **Git Commit / State**: Current `HEAD` commit hash (or `"Non-git workspace"`).
- **Primary Source Files Inspected**: List of key manifests/entry points checked.

### 3.2 Project Metadata
- **Project Name / Formal Title**: Confirmed or repo-derived name.
- **Short Description / Domain**: Concise 2–3 sentence summary.
- **Project Category**: e.g., Full-Stack Web App, AI/ML Pipeline, CLI Tool, Mobile App, Microservices.
- **Repository & License**: License type (from `LICENSE` / `package.json`), entry points, run commands.
- **Scope & Target Users**: Primary actors/roles verified from auth/routes/UI.

### 3.3 Technology Stack
Structured table covering **Layer**, **Technology / Library**, **Verified Version** (from manifest/lockfile), and **Purpose**:
- Frontend, Backend, Database/Storage, AI/ML & Data, Auth & Security, Testing & CI/CD, DevOps/Runtime.

### 3.4 Module Descriptions
For each verified application module:
- **Module Name & Directory/Files**
- **Responsibilities & Features**
- **Inputs / Outputs & Validation Rules**
- **Dependencies on Other Modules**

### 3.5 Database Schema
For each verified table, collection, or model:
- **Model / Table / Collection Name** (plus ORM/ODM file path)
- **Fields / Columns, Data Types, Constraints** (`PK`, `FK`, `unique`, `required`, `default`)
- **Relationships** (`1:1`, `1:N`, `M:N`) and **Indexes**
- **Mutable Count Rule**: Express live/seeded row counts approximately (e.g., `500+`), never as hardcoded volatile totals.

### 3.6 API Endpoints
For every verified route/endpoint (or CLI command / RPC method if non-HTTP):
- **Method & Path** (e.g., `POST /api/v1/auth/login`)
- **Controller / Handler File**
- **Auth / Role Requirement** (e.g., `Public`, `JWT Bearer`, `Admin`)
- **Request Schema / Parameters & Validation**
- **Response Codes & Payload Summary**

### 3.7 Architecture
- **Architectural Pattern**: e.g., MVC, Modular Monolith, 3-Tier, Microservices, Event-Driven, ML Inference Pipeline.
- **End-to-End Data & Control Flow**: Concise step-by-step walkthrough from client/input to storage and response.
- **Mermaid Architecture Diagram** + paths to any verified PNG diagrams in `project_workspace/assets/diagrams/`.

### 3.8 Verified Screenshots
Maintain a **Screenshot Registry Table**:
| Screenshot ID | Filename (`assets/screenshots/...`) | Route / Screen / CLI Command | Capture Method | Capture Date | Verification Status |
|---|---|---|---|---|---|
- Only record genuine screenshots captured read-only or supplied by the user.
- Visually inspect each screenshot (`read_file`) to confirm zero exposed secrets/PII and clean rendering.

### 3.9 Evidence and Unknown Information
Maintain four explicit subsections:
- **Confirmed Facts**: Claims directly backed by inspected source files, test outputs, or runtime behavior (with file paths).
- **Inferences**: Reasonable architectural/domain conclusions not explicitly documented in code comments.
- **Unknown Information**: Missing details requiring user input (e.g., deployment URL, institutional metadata, unexecuted test outcomes, unpublished performance benchmarks).
- **Conflicts**: Any contradictions between `README.md`, comments, docs, and actual code (always prioritize actual code and flag the discrepancy).

---

## 4. Reusable `PERSONAL_DETAILS.md` Specification

Store user-supplied personal, academic, and organizational details in `project_workspace/PERSONAL_DETAILS.md` using a clean key-value Markdown format:

```markdown
# Personal & Institutional Details

- **Candidate / Author Name(s)**:
- **Roll / Registration / Employee No.**:
- **Degree & Branch / Role**:
- **Semester & Batch**:
- **Department**:
- **Institution / College / Organization Name**:
- **City & Pin Code**:
- **Supervisor / Faculty Guide (Name & Designation)**:
- **Course Coordinator / HOD**:
- **Training Organization & Dates (if applicable)**:
- **Default Submission / Document Date**:
```

### Capture & Reuse Protocol
1. **Before Asking**: Every downstream skill (`project-report`, `project-ppt`, `project-synopsis`, `software-testing`, etc.) checks `project_workspace/PERSONAL_DETAILS.md` first. If populated, offer **`Reuse saved details from PERSONAL_DETAILS.md (Recommended)`** as the primary MCQ option.
2. **When User Adds Details**: Whenever a user types personal or institutional details in chat during *any* document creation workflow (DOCX, PPTX, XLSX, etc.), immediately save/update those fields in `project_workspace/PERSONAL_DETAILS.md` (with user-confirmed values only—never invent or store sensitive credentials).

---

## 5. Execution Workflow

1. **Check Existing Workspace**: Inspect `project_workspace/` and any legacy sibling workspaces (`report_workspace/`, `ppt_workspace/`, `synopsis_workspace/`, `testing_workspace/`).
2. **Read-Only Codebase Scan**: Inspect manifests, entry points, routes/controllers, models/schemas, UI components, auth/security middleware, `.env.example`, and test suites.
3. **Optional Read-Only Screenshot Capture**: If requested or permitted via `ask_question`, run the app read-only to capture verified UI/CLI screenshots into `project_workspace/assets/screenshots/` and inspect them.
4. **Write `PROJECT_INTELLIGENCE.md`**: Populate all 9 sections cleanly with file-path citations.
5. **Create/Update `PERSONAL_DETAILS.md`**: Populate with any user-provided details (or leave clean empty fields ready for future capture).
6. **Verify Completeness**: Confirm zero secrets leaked, all endpoints/models match source files, and all unknowns are explicitly flagged.

---

## 6. Final Deliverables

1. `project_workspace/PROJECT_INTELLIGENCE.md`
2. `project_workspace/PERSONAL_DETAILS.md`
3. `project_workspace/assets/screenshots/` (if screenshots were captured or supplied)

Report to the user: workspace path, verified modules/endpoints/models count, screenshot status, `PERSONAL_DETAILS.md` status, and any flagged unknowns or conflicts.
