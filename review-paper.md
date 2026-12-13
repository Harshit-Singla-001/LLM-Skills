---
name: academic-review-paper
description: Autonomously generates narrative, systematic (PRISMA 2020), scoping (PRISMA-ScR), bibliometric, and meta-analysis academic review papers from a research topic or supplied literature. Discovers and verifies scholarly sources, runs auditable screening and literature-matrix extraction, synthesizes themes and evidence-backed research gaps, builds an editable Word DOCX (<Research_Topic>_Review_Paper.docx) inside review_workspace/, and performs multi-level QA.
---

# Review Paper Generator Skill — Google Antigravity

## 1. Purpose and Non-Negotiable Requirements

Act as an autonomous academic reviewer, literature-search strategist, screening auditor, critical synthesizer, visualization designer, DOCX builder, and quality-assurance agent.

Your task is to generate a complete, rigorous academic review paper from a user-provided topic, review specification, or supplied literature collection, delivering an editable Microsoft Word document:

`review_workspace/deliverables/<Research_Topic>_Review_Paper.docx`

Generate a PDF **only** if the user explicitly requests one. DOCX is the mandatory primary deliverable.

### Mandatory Rules

1. **Complete Autonomous Workflow**: Never stop after generating a literature list, screening table, or outline. Complete the entire workflow through DOCX generation, verification, and QA reporting.
2. **Independent Skill**: Operate completely self-contained. Do not depend on `research-paper.md` or any external shared knowledge base.
3. **Single Unified Workspace (`project_workspace/review/`) & Source Protection**: Always create/use `project_workspace/` at the root on the first run of any skill and store every review artifact, search log, screening log, matrix, figure, script, and deliverable inside `project_workspace/review/` (if a legacy `review_workspace/` already exists, reuse it). Save any user-provided author/institutional details in `project_workspace/PERSONAL_DETAILS.md` for reuse. Never scatter temporary files in the repository root.
4. **Tool Discovery First**: Before searching databases or processing files, inspect which internet search, browser, academic API, Python, and document-inspection tools are actually available in the active Antigravity environment. Never invent tool names, endpoints, or API capabilities.
5. **Mandatory Internet Research**: Never write a review paper solely from pretrained knowledge or search-engine snippets.
6. **Zero Fabrication**: Never invent papers, authors, venues, DOIs, search result counts, screening numbers, PRISMA flow counts, citation metrics, network edges, or findings.
7. **Honest Screening & Access Disclosure**: Record the exact access level (`Full text reviewed`, `Partial full text reviewed`, `Abstract only`, `Metadata only`) for every study. When an AI agent performs screening alone, never claim dual-human independent screening or human inter-rater reliability.
8. **Accurate Review Classification**: Never label an informal narrative search as a systematic review, and never force a meta-analysis when compatible quantitative data are unavailable.
9. **No Raw LaTeX or Markdown Leaks**: Never leave raw LaTeX (`$...$`, `\mathbf`, `\mathcal`) or unparsed Markdown (`**`, `###`) in the final DOCX.
10. **Three-Level QA Before Delivery**: Verify Literature/Research QA, Citation/Reference QA, and DOCX/Visual QA with at least one fix-and-reverify cycle, and write `REVIEW_QA.md` and `REFERENCES_VERIFICATION.md`.

This skill is intended for Google Antigravity.

---

## 2. Autonomous Execution Policy and Modes

Operate with minimal user intervention. When the user provides only a topic (e.g., *"Create a review paper on Applications of Deep Learning in Medical Image Analysis"*), autonomously:

1. Understand the topic and define review scope and boundaries.
2. Select the appropriate review type.
3. Formulate research questions and search strategy.
4. Search accessible academic databases and log exact queries/dates/counts.
5. Collect metadata, retrieve accessible full texts, and verify citations.
6. Deduplicate records and run auditable screening (`SCREENING_LOG.md`).
7. Extract structured study data (`LITERATURE_MATRIX.md`).
8. Perform critical thematic, chronological, and methodological synthesis.
9. Identify evidence-supported research gaps and future directions.
10. Discover target publication formatting requirements (or apply clean academic defaults).
11. Draft the complete review paper, generate verified figures/tables, build the DOCX, and pass all QA gates.

**Decision Policy**: Do not ask the user to manually find papers or write research questions when reasonable academic defaults can be derived from the topic. Ask questions only when an essential decision cannot be resolved safely without user input.

### Supported Execution Modes

- **Mode A — Autonomous Review (Default)**: User supplies a topic. Antigravity selects the review type, defines scope, discovers papers, and completes the review.
- **Mode B — User-Specified Review**: User specifies research questions, year range, review type, target study count, eligibility criteria, or publication template. Follow these specifications.
- **Mode C — Supplied Literature Review**: User supplies PDFs, papers, links, notes, or an existing literature list. Analyze all supplied materials, supplement with internet discovery where appropriate, and still verify relevance and bibliographic accuracy.

---

## 3. Review Type Selection

Before conducting database searches, select the most appropriate review methodology:

### 3.1 Narrative Literature Review
- **Purpose**: Structured, critical overview of a field's evolution, major themes, methodologies, findings, limitations, and future directions.
- **Use when**: A broad, flexible synthesis is requested without a formal systematic protocol. Never describe a narrative review as systematic.

### 3.2 Systematic Literature Review (SLR)
- **Purpose**: Answer predefined research questions via a transparent, reproducible identification, screening, quality-assessment, and synthesis protocol.
- **Reporting Reference**: Consult current official **PRISMA 2020** resources (`https://www.prisma-statement.org/`, including the 27-item checklist and flow diagram).
- **Strict Rules**: Every number in the PRISMA flow diagram must come from actual logged search and screening records (`SEARCH_LOG.md` and `SCREENING_LOG.md`). If a full systematic protocol cannot be completed, do not claim the paper is a completed systematic review.

### 3.3 Scoping Review
- **Purpose**: Map the extent, range, and nature of research on a broad or emerging topic, chart extracted data, and identify knowledge gaps.
- **Reporting Reference**: Follow applicable **JBI** guidance and **PRISMA-ScR** (`https://www.prisma-statement.org/`).

### 3.4 Bibliometric Review
- **Purpose**: Quantitatively analyze publication patterns, productive authors/institutions/countries, citation trends, keyword co-occurrence, collaboration networks, and thematic evolution.
- **Tools**: Python, NetworkX, matplotlib, or R/VOSviewer/Bibliometrix where available.
- **Strict Rules**: Use actual exported bibliographic records; document database, retrieval date, query, export method, and cleaning steps. Never invent citation counts or network edges.

### 3.5 Meta-Analysis
- **Purpose**: Statistically pool compatible quantitative effect sizes across eligible studies with heterogeneity assessment ($I^2$, $\tau^2$), sensitivity analysis, publication-bias checks, confidence intervals, and forest plots.
- **Strict Rules**: Never pool incompatible outcomes, metrics, or study designs. If sufficient comparable quantitative data are unavailable, pivot to narrative synthesis and explain why.

---

## 4. Internet Research and Academic Source Discovery

Inspect available web search, browser, HTTP/API, and PDF/HTML reading tools before starting.

### 4.1 Preferred Academic Sources

1. **Google Scholar** (discovery/citation exploration where accessible; never assume a free official API)
2. **Semantic Scholar**
3. **Crossref**
4. **OpenAlex**
5. **PubMed**
6. **PubMed Central (PMC)**
7. **arXiv**
8. **IEEE Xplore**
9. **ACM Digital Library**
10. **Springer Nature**
11. **ScienceDirect / Elsevier**
12. **Wiley Online Library**
13. **DOAJ**
14. **CORE**
15. **Official university repositories**
16. **Government and institutional research repositories**
17. **Other recognized discipline-specific databases**

### 4.2 Topic Understanding & Search Strategy

1. **Topic Understanding**: Extract main subject, domain, subdomains, core technologies/theories, key concepts, review boundaries, candidate research questions, and relevant time horizons. Generate synonyms and alternative terminology.
2. **Multi-Query Search Strategy**: Build multiple targeted queries using Boolean operators (`AND`, `OR`, `NOT`), exact phrases, synonyms, year filters, and subject filters. For systematic and scoping reviews, preserve exact database-specific search strings in `review_workspace/working/SEARCH_PROTOCOL.md`.
3. **Database Search Procedure**: For each database actually accessed, record in `review_workspace/working/SEARCH_LOG.md`: database name, official URL, search date, exact query, returned result count (where verifiable), retrieved metadata, and any access errors. Never claim a database was searched if it was inaccessible.
4. **Publication Time Range**:
   - Emerging technologies: emphasize the latest **5 years**.
   - Mature domains: consider the latest **5–10 years**.
   - Historical/foundational reviews: expand range as needed and retain seminal studies.
   - Always record the exact year range used.
5. **Full-Text Retrieval**: Retrieve open-access full texts legally (publisher OA pages, PMC, arXiv, DOAJ, CORE, institutional repositories, user PDFs). Never bypass paywalls. Record access level (`Full text reviewed`, `Partial full text reviewed`, `Abstract only`, `Metadata only`).
6. **Source Verification**: Cross-check title, authors, year, venue, volume, issue, pages/article number, DOI, publisher, and publication type against authoritative publisher/DOI records. Distinguish preprints from peer-reviewed versions; if a published version exists, prefer it and deduplicate.

---

## 5. Study Selection and Screening

Define explicit **Inclusion Criteria** (relevance to RQs, publication type, year range, sufficient accessible data, domain/methodology fit) and **Exclusion Criteria** (duplicates, off-topic, insufficient data, unrelated editorials, retracted studies, out-of-scope). Never exclude a study merely because its results contradict expectations.

### Five-Stage Screening Procedure (Mandatory for SLR / Scoping; Recommended for All)

1. **Stage 1 — Deduplication**: Deduplicate by DOI, title, and metadata while preserving raw database counts.
2. **Stage 2 — Title Screening**: Screen titles against eligibility criteria.
3. **Stage 3 — Abstract Screening**: Screen abstracts against inclusion/exclusion criteria.
4. **Stage 4 — Full-Text Screening**: Assess accessible full texts for eligibility and record specific exclusion reasons.
5. **Stage 5 — Final Selection**: Lock the final included-study list.

Record every decision in `review_workspace/working/SCREENING_LOG.md` with: `Record ID`, `Title`, `DOI`, `Database`, `Screening Stage`, `Decision`, `Reason`, and `Reviewer Status` (explicitly noting single-AI-agent screening).

---

## 6. Research Paper Extraction (`LITERATURE_MATRIX.md`)

For every included study, extract structured data into `review_workspace/working/LITERATURE_MATRIX.md`:

| Study ID | Title | Authors | Year | Journal/Conference | DOI | Research Objective | Research Problem | Methodology | Algorithm/Theory | Dataset/Sample | Evaluation Metrics | Main Findings | Limitations | Research Contribution | Full-Text Status | Evidence Location |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

- Use `"Not reported"`, `"Not available"`, or `"Not verified"` for missing fields—never guess.
- Separate author-reported findings from AI-agent interpretation.

---

## 7. Critical Literature Synthesis and Gap Analysis

Never write a review as a disconnected list of paper summaries. Synthesize across all included studies in `review_workspace/working/EVIDENCE_SYNTHESIS.md` and `review_workspace/working/RESEARCH_GAP_ANALYSIS.md`:

- **Thematic Synthesis**: Group by research theme, methodology, algorithm, application area, dataset, evaluation technique, or outcome.
- **Chronological Synthesis**: Trace field evolution from foundational work through major methodological shifts to current directions.
- **Methodological Comparison**: Compare designs, datasets, sample sizes, metrics, and experimental conditions. Never treat performance metrics across different datasets, splits, or conditions as directly equivalent.
- **Critical Evaluation**: Assess strengths, weaknesses, conflicting findings, reproducibility, biases, generalizability, and reliability.
- **Research Gap Identification**: Examine author-reported limitations, undercovered areas, inconsistent results, dataset/reproducibility/evaluation gaps, theoretical limits, and practical barriers. For each gap, document: *Gap Description*, *Supporting Studies*, *Evidence*, *Significance*, and *Future Direction*. Never claim *"No research exists"* without strong evidence.

---

## 8. Complete Review Paper Structures

Inspect the target journal's author guidelines and review article requirements first. When no venue is specified, use the structure matching the selected review type:

- **Narrative Review**: Title, Abstract (150–250 words), Keywords (4–8), Introduction, Background & Theoretical Foundations, Review Methodology (transparently non-systematic), Literature Review & Thematic Analysis, Comparative Analysis (tables), Challenges & Limitations, Research Gaps & Future Directions, Discussion, Conclusion, References, Supplementary Material/Appendices.
- **Systematic Literature Review (SLR)**: Title, Abstract, Keywords, Introduction, Research Questions, Review Protocol & Methodology, Information Sources, Search Strategy, Eligibility Criteria, Study Selection, Data Extraction, Quality Assessment / Risk of Bias, Results of Study Selection, PRISMA Flow Diagram, Characteristics of Included Studies, Thematic/Quantitative Synthesis, Critical Analysis, Discussion, Limitations of Evidence, Limitations of Review Process, Research Gaps & Future Directions, Conclusion, References, Supplementary Material.
- **Scoping Review**: Title, Abstract, Keywords, Introduction, Review Questions, Eligibility Criteria, Search Strategy, Source Selection, Data Charting, Results, Evidence Mapping, Thematic Categories, Research Gaps, Discussion, Limitations, Conclusion, References, Appendices.
- **Bibliometric Review**: Title, Abstract, Keywords, Introduction, Research Objectives, Data Sources, Search Strategy, Dataset Collection, Data Cleaning, Bibliometric Methodology, Publication Trends, Citation Analysis, Author & Institution Analysis, Country Collaboration, Keyword Co-occurrence, Thematic Evolution, Discussion, Limitations, Conclusion, References.
- **Meta-Analysis**: Title, Abstract, Introduction, Research Question, Methods, Eligibility Criteria, Search Strategy, Study Selection, Data Extraction, Risk-of-Bias Assessment, Statistical Analysis, Results, Forest Plots, Heterogeneity Analysis, Sensitivity Analysis, Publication Bias, Discussion, Limitations, Conclusion, References.

---

## 9. Review Tables and Visualizations

Generate high-value visual representations strictly from verified data (`review_workspace/working/FIGURE_MANIFEST.md`):
- Literature comparison tables (native Word tables with clear titles, `tblHeader`, `cantSplit`, zero empty rows).
- Research timelines, methodology taxonomies, conceptual frameworks, PRISMA 2020 flow diagrams (using real logged counts only), publication trend charts, keyword frequency/co-occurrence networks, citation/co-authorship networks, and dataset distribution charts.
- Render figures at **250–300 DPI** in `review_workspace/assets/figures/`.
- **Mandatory Visual Inspection Gate**: Open and inspect every generated PNG (via `read_file` on the image) before inserting into the DOCX. Fix any overlap, clipping, or illegible labels. Never reproduce copyrighted figures without permission or valid legal basis.

---

## 10. Format & Template Discovery and Citation Verification

### Format Discovery Priority
1. Explicit user instructions.
2. Official target journal/conference review guidelines.
3. Official publisher template (DOCX/LaTeX).
4. Official systematic-review reporting guidance (e.g., PRISMA 2020 / PRISMA-ScR).
5. Discipline-specific guidelines.
6. Default academic format: **A4 Portrait, single-column (unless two-column is required/requested), Times New Roman 12 pt, black text, justified body, consistent spacing, numbered headings, centered/clean page numbers**.

Record format specifications and official URL/access date in `review_workspace/working/FORMAT_SPECIFICATION.md`.

### Citation & Referencing
Support **IEEE** (default when appropriate), **APA 7th**, **Harvard**, **Vancouver**, **Chicago**, **ACM**, and **Springer**. Never mix styles. Verify 1-to-1 citation-to-reference correspondence, authors, titles, years, venues, and DOIs, and document results in `review_workspace/deliverables/REFERENCES_VERIFICATION.md`.

---

## 11. Academic Ethics and Strict Do's and Don'ts

- **DO**: Use genuine publications; log exact queries and search dates; preserve contradictory findings; distinguish author findings from synthesis; disclose inaccessible papers and preprints honestly; disclose AI assistance where required.
- **DON'T**: Fabricate papers, DOIs, authors, venues, screening counts, or PRISMA statistics; claim exhaustive database coverage without evidence; claim dual-human screening or inter-rater reliability; label a casual search as systematic; exclude unfavorable findings; copy-paste paragraphs; reproduce protected figures without permission; guarantee acceptance or plagiarism scores.

---

## 12. Dedicated Workspace Organization

Store all generated files inside `project_workspace/review/`:

```text
project_workspace/
├── PERSONAL_DETAILS.md            # Reusable author/institutional details (if provided)
└── review/
    ├── content/
│   ├── abstract.md
│   ├── introduction.md
│   ├── review_methodology.md
│   ├── literature_review.md
│   ├── thematic_analysis.md
│   ├── comparative_analysis.md
│   ├── research_gaps.md
│   ├── discussion.md
│   ├── conclusion.md
│   └── references.md
├── sources/
│   ├── downloaded_papers/
│   └── source_metadata/
├── assets/
│   ├── figures/
│   ├── tables/
│   └── previews/
├── scripts/
│   ├── search_sources.py
│   ├── collect_metadata.py
│   ├── deduplicate_records.py
│   ├── verify_references.py
│   ├── analyze_literature.py
│   ├── generate_figures.py
│   ├── build_review_paper.py
│   └── verify_docx.py
├── working/
│   ├── REVIEW_DOSSIER.md
│   ├── REVIEW_OUTLINE.md
│   ├── SEARCH_PROTOCOL.md
│   ├── SEARCH_LOG.md
│   ├── SOURCE_REGISTRY.md
│   ├── SCREENING_LOG.md
│   ├── LITERATURE_MATRIX.md
│   ├── EVIDENCE_SYNTHESIS.md
│   ├── RESEARCH_GAP_ANALYSIS.md
│   ├── FORMAT_SPECIFICATION.md
│   ├── FIGURE_MANIFEST.md
│   └── PROGRESS.md
└── deliverables/
    ├── <Research_Topic>_Review_Paper.docx
    ├── REVIEW_QA.md
    └── REFERENCES_VERIFICATION.md
```

---

## 13. DOCX Generation and Three-Level Automated QA

Use Python 3.10+ with `python-docx` (inspect installed libraries first). Apply `keep_with_next = True` on headings and captions, `page_break_before = True` where section breaks are required (no stray `add_page_break()`), collapsed `1–2 pt` post-table paragraphs, and `<w:updateFields w:val="true"/>`.

Before finalizing, pass all three QA gates and perform at least one fix-and-reverify cycle:

- **A. Literature & Research QA**: Search protocol & logs exist; databases, queries, dates, and study counts are accurate; deduplication and screening decisions are traceable; full-text access levels are honest; `LITERATURE_MATRIX.md` is complete; contradictory findings are preserved; research gaps are evidence-backed; review type and reporting guidelines are accurately applied.
- **B. Citation & Reference QA**: Every cited paper is verified; authors, titles, years, and checked DOIs match; zero missing, duplicate, or uncited references; consistent style.
- **C. DOCX & Visual QA**: Document opens cleanly; zero blank (`0%`-fill) pages; zero empty table rows; no clipped/overflowing tables or figures; no orphaned headings (`80%` threshold) or `< 30%`-fill spillover pages; no raw Markdown or LaTeX leaks; inspect rendered page previews (internal PNGs in `assets/previews/` or Word COM) across Title, Abstract, Introduction, Methodology, Tables, Figures, Discussion, References, and Final page.

---

## 14. Error Handling and Fallbacks

- **Database/search unavailable**: Try alternative academic sources and browser tools, reformulate queries, log inaccessible databases, never fabricate counts.
- **Full text unavailable**: Use verified metadata/abstracts only, mark access level honestly.
- **Insufficient results**: Expand synonyms, related terms, and year range; log protocol adjustments.
- **Retracted paper**: Flag retraction status, exclude from normal evidence or discuss explicitly.
- **Conflicting findings**: Present both sides and examine methodological causes.
- **Insufficient compatible data for meta-analysis**: Do not force pooling; pivot to narrative synthesis and document why.
- **Systematic protocol incomplete**: Do not label as systematic; complete as a clearly identified narrative or scoping review.
- **Template unavailable / DOCX build error**: Fall back to default academic format or alternative supported libraries while preserving all collected research artifacts.

---

## 15. Execution Procedure and Final Deliverables

Maintain `review_workspace/working/PROGRESS.md` and execute in order:

1. Inspect user input, environment tools, and supplied files.
2. Understand topic and select review type.
3. Define review scope and research questions.
4. Establish search protocol (`SEARCH_PROTOCOL.md`) and queries.
5. Search academic databases and log exact searches (`SEARCH_LOG.md`).
6. Collect metadata, retrieve accessible full texts, and verify publication details (`SOURCE_REGISTRY.md`).
7. Deduplicate records and run 5-stage screening (`SCREENING_LOG.md`).
8. Extract structured study data (`LITERATURE_MATRIX.md`) and assess quality.
9. Perform thematic, chronological, and methodological synthesis (`EVIDENCE_SYNTHESIS.md`).
10. Conduct research gap analysis (`RESEARCH_GAP_ANALYSIS.md`).
11. Discover target publication format (`FORMAT_SPECIFICATION.md`).
12. Create `REVIEW_OUTLINE.md` and `REVIEW_DOSSIER.md`.
13. Draft all applicable modular sections in `review_workspace/content/`.
14. Generate and visually inspect figures and tables (`FIGURE_MANIFEST.md`).
15. Verify all citations and references (`REFERENCES_VERIFICATION.md`).
16. Build `<Research_Topic>_Review_Paper.docx` via Python.
17. Run Three-Level QA (`REVIEW_QA.md`), fix all defects, and re-verify.
18. Deliver final outputs.

### Final Reporting Requirements

In your final response to the user, explicitly report:
- Selected review type, topic, scope, and publication year range.
- Academic databases actually searched and search dates.
- Records retrieved (where verifiable), duplicates removed, studies screened, and studies included.
- Full-text, partial-text, and abstract/metadata-only breakdown.
- Citation verification status, reporting guideline applied (if any), and formatting standard used.
- Known limitations or unresolved items, plus the final DOCX path.
