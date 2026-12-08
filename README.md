# Academic Project Report Skill for Google Antigravity

Uses [`project-report.md`](./project-report.md) (`academic-project-report`) to inspect your codebase and build an editable Word report (`Final_Project_Report.docx`, ~40 pages by default).

## Before You Start

1. Install **Google Antigravity** and **Microsoft Word** (Windows, for TOC/layout checks).
2. Verify Python, ensure `pip` is available, and install the required libraries directly via Python *(on macOS/Linux, replace `py` with `python3`)*:
   ```powershell
   py --version
   py -m ensurepip --upgrade
   py -m pip install python-docx pillow matplotlib graphviz networkx
   ```

## 1. Prepare Optional Files

- **Details note** *(optional)*: Project title, student name/roll no., degree, department, college, supervisor, HOD, training org/dates, and submission date.
- **Extras** *(optional)*: University formatting guidelines, sample report, or real app screenshots.

## 2. Paste the Skill in Antigravity

Copy the content of the skill ([`project-report.md`](./project-report.md)), then paste it in the project folder window in Antigravity.

## 3. Answer 3 Quick Questions

Before drafting, Antigravity will ask you to confirm:
1. **Project Title** for the cover page.
2. **Page Count** (`40` by default, or your target).
3. **Front-Matter Source**: a file path, pasted chat details, or clean dummy placeholders.

## 4. Automated Build & Checks

Antigravity leaves your source files untouched and works inside `report_workspace/`:
1. Inspects code safely (never copies `.env` secrets) and writes `working/REPORT_DOSSIER.md`.
2. Generates diagrams in `assets/figures/` and visually checks each PNG for clipping or overlap.
3. Drafts Front Matter, Chapters 1–7, References, and essential Appendices (`DOCX` only—never `PDF`).
4. Builds `deliverables/Final_Project_Report.docx`, updates Word fields, and checks page breaks.

## 5. Finish in Microsoft Word

1. Open `report_workspace/deliverables/Final_Project_Report.docx` and check `SCREENSHOT_INSERTION_GUIDE.md` + `REPORT_QA.md`.
2. Replace Chapter 5 screenshot boxes: **Right-click → Change Picture → This Device...** *(or click once, press `Delete`, and paste)*.
3. Fill any remaining cover/declaration placeholders.
4. Update page numbers (entries at/after Chapter 5 stay blank until screenshots are added): press **`Ctrl + A`**, then **`F9`** → **Update entire table** → **OK**.
5. Save with **`Ctrl + S`**.

## Output Structure

```text
your-project/report_workspace/
├── content/       # Front matter, chapters 1–7, references, appendices
├── assets/        # Verified PNG diagrams & screenshots
├── scripts/       # Diagram & DOCX build/check scripts
├── working/       # Dossier, outline, figure manifest, progress log
└── deliverables/  # Final_Project_Report.docx, SCREENSHOT_INSERTION_GUIDE.md, REPORT_QA.md
```
