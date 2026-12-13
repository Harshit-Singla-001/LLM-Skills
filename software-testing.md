---
name: software-testing-documentation
description: Investigates an active software codebase, identifies application modules and their functionality, generates comprehensive test scenarios and test cases covering positive, negative, boundary, and integration testing, optionally executes existing/read-only tests to record genuine results (marking unexecuted cases as Not executed), and delivers Test_Cases.xlsx and Testing_Report.docx with automated layout and workbook QA.
---

# Software Testing Documentation Skill — Google Antigravity

## 1. Purpose and Non-Negotiable Requirements

Act as the QA architect, codebase analyst, test engineer, Excel workbook builder (`openpyxl`), Word DOCX builder (`python-docx`), and quality-assurance agent.

Create complete, codebase-verified software testing documentation delivering two primary outputs:

1. `Test_Cases.xlsx` — Structured, filterable test-case workbook with executive summary metrics (driven by live Excel formulas) and detailed test cases.
2. `Testing_Report.docx` — Editable Microsoft Word testing report covering test strategy, module coverage, test scenarios/cases, execution summary, defect/limitation analysis, and sign-off.

### Mandatory Rules

1. **Dual Deliverable (`XLSX` + `DOCX` Only)**: Deliver `Test_Cases.xlsx` and `Testing_Report.docx` (plus `TESTING_QA.md`). Never generate or deliver a PDF unless explicitly requested.
2. **Single Unified Workspace (`project_workspace/`) & Strict Read-Only Source Rule**:
   - Always create/use `project_workspace/` at the project root on the first run of any skill, storing all testing artifacts inside `project_workspace/testing/`, shared screenshots/diagrams inside `project_workspace/assets/`, and personal details in `project_workspace/PERSONAL_DETAILS.md`.
   - If `project_workspace/PROJECT_INTELLIGENCE.md` does not exist yet, create it during this first run so subsequent skills reuse verified codebase facts without re-scanning the repo.
   - **NEVER modify original application source files, configs, or database files**—even when running existing test suites. If tests fail to run due to missing dependencies, DB setup, or credentials, **stop and ask via `ask_question`** or mark tests `Not executed` and document the blocker honestly.
3. **Reuse Shared Intelligence & Personal Details (`PERSONAL_DETAILS.md`)**:
   - Check `project_workspace/PROJECT_INTELLIGENCE.md` (and any sibling `report_workspace/`, `ppt_workspace/`, `synopsis_workspace/`) before scanning the repo from scratch.
   - Check for `PERSONAL_DETAILS.md` (in `project_workspace/` or `testing_workspace/`). If the user enters personal/institutional/QA metadata in chat, **save it to `PERSONAL_DETAILS.md`** so future skills can reuse it automatically.
4. **Codebase-Verified Modules Only**: Every module, route, form, API endpoint, validation rule, and boundary condition must be traced to actual source code. Never invent features or endpoints.
5. **Honest Execution Status Rule**: Record actual execution results (`Pass` / `Fail` + observed output/log reference) **only when tests are genuinely executed** in this session or verified from user-supplied test logs. Mark all unexecuted test cases honestly as **`Not executed`**. Never fabricate `Pass` results or fake coverage percentages.
6. **All Four Test Categories Required**: Every major module must include **Positive**, **Negative**, **Boundary**, and **Integration** test cases.
7. **No Raw LaTeX or Markdown Leaks**: Never emit raw `$...$`, `\mathbf`, `**`, or `###` into `Testing_Report.docx` or `Test_Cases.xlsx`.
8. **Mandatory QA Verification**: Verify `Test_Cases.xlsx` (formulas, zero broken refs, readable column widths, wrapped text) and `Testing_Report.docx` (Word COM repagination, `keep_with_next`, zero blank `0%`-fill pages, zero empty table rows, `> 30%` trailing fill, `80%` heading threshold).

This skill is intended for Google Antigravity.

---

## 2. Pre-Draft Interactive Intake ("Grill-Me" Confirmation)

Before scanning or drafting, check for `project_workspace/PROJECT_INTELLIGENCE.md`, `PERSONAL_DETAILS.md`, and sibling workspaces (`report_workspace/`, `ppt_workspace/`, `synopsis_workspace/`).

Ask the user concisely via `ask_question` (MCQ) to confirm:

1. **Project Title**: Confirm the formal project/application name.
2. **Test Execution Mode**:
   - `(Recommended) Generate test documentation & run existing read-only automated tests (pytest/jest/vitest/etc.) if safe`
   - `Design test cases only (mark all execution statuses as "Not executed")`
   - `Incorporate user-supplied test execution logs / results`
3. **Author / QA & Institutional Metadata** (Author/QA Engineer Name, Roll/Employee ID, Organization/Institution, Reviewer/Supervisor Name, Version/Date):
   - **If `PERSONAL_DETAILS.md` exists**: Offer `Reuse saved details from PERSONAL_DETAILS.md (Recommended)` first, plus `Use clean placeholders` and `Enter/update details in chat`.
   - **If `PERSONAL_DETAILS.md` does NOT exist**: Offer `Use clean dummy placeholders ([QA Name], [Organization], etc.)`, `Provide a file path`, or `Enter details in chat` (and save entered details to `PERSONAL_DETAILS.md` for future reuse).

---

## 3. Codebase Inspection & Module Identification

Inspect the repository (cross-checking any existing `PROJECT_INTELLIGENCE.md` against current code):

1. **Application Modules**: Identify every functional module (e.g., Authentication, User Management, Core Business Logic, Data/ML Pipeline, Admin Dashboard, Payments/Notifications, API Gateway, Database Layer).
2. **Functionality & Business Rules**: For each module, extract inputs, validation rules, min/max constraints, auth/RBAC requirements, error handling, state transitions, and external/DB integrations.
3. **Existing Test Suites**: Inspect `tests/`, `__tests__/`, `*.test.*`, `*.spec.*`, Postman collections, or CI workflows (`.github/workflows/`) to see what automated tests already exist.
4. **Security Rule**: Never copy `.env` secrets, API keys, passwords, JWT secrets, or real user PII into test data or deliverables. Use synthetic test data (e.g., `testuser@example.com`).

Record findings in `working/TESTING_DOSSIER.md` (separating **Confirmed Modules/Endpoints**, **Validation & Boundary Rules**, **Existing Test Suite Findings**, and **Unknowns**).

---

## 4. Test Design Coverage Requirements

For every identified module, design structured **Test Scenarios** and detailed **Test Cases** covering all four mandatory types:

| Test Type | What It Must Verify |
|---|---|
| **Positive Testing** | Valid inputs, standard happy-path user/API workflows, expected state changes, HTTP `200`/`201` responses, expected UI/CLI outputs. |
| **Negative Testing** | Invalid formats, missing required fields, unauthorized/unauthenticated access (`401`/`403`), duplicate entries (`409`), malformed payloads (`400`/`422`), SQL/XSS/injection guardrails if implemented. |
| **Boundary Testing** | Exact min/max lengths, `0`, `-1`, `max`, `max + 1`, empty strings, whitespace-only inputs, pagination limits, file-size limits, rate-limit thresholds. |
| **Integration Testing** | End-to-end multi-module flows (e.g., UI/Controller -> Service -> DB persistence -> Response; Auth token issuance -> Protected route access; ML preprocessing -> Model inference -> API response). |

### Test Case Schema (Used in `Test_Cases.xlsx`)

Every test case must include:
- `Test Case ID` (e.g., `TC-AUTH-001`)
- `Module`
- `Test Scenario`
- `Test Type` (`Positive` | `Negative` | `Boundary` | `Integration`)
- `Priority` (`High` | `Medium` | `Low`)
- `Preconditions`
- `Test Steps`
- `Test Data` (synthetic only)
- `Expected Result`
- `Actual Result` (`Not executed` unless genuinely run; otherwise exact observed outcome)
- `Status` (`Pass` | `Fail` | `Blocked` | `Not executed`)
- `Executed By / Date` (`N/A` if not executed)
- `Remarks / Defect ID`

---

## 5. Safe Test Execution (Only When Permitted & Read-Only)

If the user selected automated read-only test execution:
1. Run existing non-destructive test commands (e.g., `pytest`, `npm test`, `vitest run`) without modifying source files, configs, or production databases.
2. Save raw terminal/test-runner output to `working/TEST_EXECUTION_LOG.txt`.
3. Map **only** the test cases actually covered by the executed suite to `Pass` or `Fail` with observed outputs.
4. Keep all manual/unexecuted test cases marked `Not executed`.

---

## 6. `Test_Cases.xlsx` Generation Specification

Build `deliverables/Test_Cases.xlsx` using `openpyxl` with clean, executive-ready formatting:

1. **Sheet 1: `Summary`**:
   - Project Title, Version, Date, Author/QA Lead (from `PERSONAL_DETAILS.md` or placeholders).
   - **Live Excel Formulas** (`COUNTIF`, `COUNTIFS`, `SUM`) summarizing:
     - Total Test Cases
     - Breakdown by **Test Type** (`Positive`, `Negative`, `Boundary`, `Integration`)
     - Breakdown by **Status** (`Pass`, `Fail`, `Blocked`, `Not executed`)
     - Breakdown by **Module**
2. **Sheet 2: `Test_Cases`** (Master Sheet):
   - All test cases across all modules with frozen header row (`A2`), auto-filter enabled, wrapped text, vertical top alignment, alternating subtle row shading, and color-coded `Status` cells (`Pass` soft green, `Fail` soft red, `Blocked` soft amber, `Not executed` neutral grey).
   - Auto-fitted column widths with sensible max-width caps so nothing clips or stretches off-screen.
3. **Sheet 3: `Module_Coverage`**:
   - Module-to-Functionality mapping table showing each module's source files/routes and count of Positive/Negative/Boundary/Integration cases via `COUNTIFS` formulas.

---

## 7. `Testing_Report.docx` Generation Specification

Build `deliverables/Testing_Report.docx` using `python-docx`:

- **Page Setup**: A4 Portrait (`21.0 cm × 29.7 cm`), `2.5 cm` margins, `Times New Roman 12 pt` justified body text, `1.5` line spacing, black typography, neutral light-grey table headers (`#E5E7EB`) with bold black text.
- **Structure**:
  1. **Title Page** (unnumbered): Project Title, `SOFTWARE TESTING REPORT`, QA/Author & Institutional Metadata, Date.
  2. **Executive Summary & Test Scope**: Objectives, system under test, test environment, and execution status summary.
  3. **Application Modules & Functionality**: Verified module inventory and responsibilities.
  4. **Test Strategy & Methodology**: Approach for Positive, Negative, Boundary, and Integration testing, entry/exit criteria, and test data policy.
  5. **Test Scenarios & Test Case Summary**: Clean 3–4 column native Word summary tables (`Test ID` | `Module & Type` | `Test Description & Expected Result` | `Status`) referencing `Test_Cases.xlsx` for full step-by-step details.
  6. **Execution Results & Defect/Limitation Analysis**: Honest reporting of executed tests (if any) vs. `Not executed` cases, observed failures/blockers, and system limitations.
  7. **Conclusion & Sign-Off**: Readiness summary and approval signature block.
- **Smart Pagination & Layout QA**:
  - `keep_with_next = True` on all headings and table captions; `page_break_before = True` for major sections (never stray `add_page_break()`).
  - Zero completely blank (`0%`-fill) pages, zero empty table rows, zero raw LaTeX/Markdown leaks.
  - Reopen via Word COM (on Windows) to repaginate, update page numbers, verify `80%` heading threshold and `> 30%` trailing fill, and save.

---

## 8. Workspace Organization & Deliverables

If `project_workspace/` is always created on first run, place all testing files in `project_workspace/testing/` (with shared `PERSONAL_DETAILS.md` and `PROJECT_INTELLIGENCE.md` at `project_workspace/`):

```text
<workspace>/
├── working/
│   ├── TESTING_DOSSIER.md
│   ├── TEST_EXECUTION_LOG.txt        # (Only if tests were executed)
│   └── PROGRESS.md
├── scripts/
│   ├── build_test_cases_xlsx.py
│   ├── build_testing_report_docx.py
│   └── verify_testing_outputs.py
└── deliverables/
    ├── Test_Cases.xlsx
    ├── Testing_Report.docx
    └── TESTING_QA.md
```

Also save/update `PERSONAL_DETAILS.md` in the workspace root (`project_workspace/PERSONAL_DETAILS.md` or `testing_workspace/PERSONAL_DETAILS.md`) whenever the user provides personal/institutional details.

### Final Reporting
Report: output paths (`Test_Cases.xlsx`, `Testing_Report.docx`, `TESTING_QA.md`), modules covered, total test cases broken down by Positive/Negative/Boundary/Integration, actual execution summary (`Pass`/`Fail`/`Not executed`), and any blockers or limitations.
