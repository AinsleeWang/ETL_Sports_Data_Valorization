# Sports Activity Data Valorization Pipeline

> A sole-engineer-owned ETL system that transforms raw fitness-activity exports into business-usable insight, across two production tracks and one exploratory research branch.

## 1. System Overview

At a sports-tech startup, I served as the sole technical owner of a data pipeline that transforms raw participant activity exports — collected through a third-party fitness-community app used by enterprise activity cohorts — into two distinct categories of decision-ready output: cross-cohort participation analytics (who's engaging, retention, growth across program rounds) and individual health-outcome reporting (longitudinal training-load trends benchmarked against population norms).

The pipeline ingests batch Excel exports across multiple concurrent cohorts, applies a versioned data-quality correction layer to fix flawed upstream metric formulas, and branches into two downstream tracks: one producing cross-cohort participation reports, the other producing individual trend analysis rendered as interactive charts. As sole owner, I was responsible for identifying data-quality issues, designing the correction methodology, and deciding what to fix, suspend, or flag for future validation.

## 2. Architecture

```mermaid
flowchart TD
    A["Source<br/>Excel exports from third-party<br/>fitness-community app<br/>(multi-cohort, multi-batch)"] --> B["Extract<br/>Python + pandas<br/>per-file batch/cohort tagging"]
    B --> C["Quality Correction Layer (v2)<br/>versioned metric fixes ·<br/>outlier clipping ·<br/>stable cross-batch ID"]

    C --> D1["Track A — Transform<br/>dedup · email-based ID normalize"]
    D1 --> D2["Aggregate: retention & growth<br/>across cohorts"]
    D2 --> F["Load<br/>styled multi-sheet Excel report"]
    F --> H[("Consumer:<br/>program ops review meetings")]

    C --> E1["Track B — Transform<br/>category mapping · validity filter"]
    E1 --> E2["Benchmark calc + featured-subject selection"]
    E2 --> E3["Daily weighted aggregation ·<br/>7-day rolling smoothing"]
    E3 --> G["Load<br/>JSON + self-contained<br/>interactive HTML chart"]
    G --> I[("Consumer:<br/>individual health report<br/>(planned subscription product)")]

    C -.-> J["Exploratory: training-load<br/>modeling (TRIMP) × cross-source<br/>correlation (sleep) ·<br/>threshold backtesting"]
    J -.-> K[("Never formalized into production")]
```

**Stage notes**

| Stage | Technology | Notes |
|---|---|---|
| Source | Manual Excel export from a third-party fitness-community SaaS admin console | No API or scraping access — export is a manual, human-triggered step |
| Extract | Python + pandas (`openpyxl` for I/O) | Per-file batch/cohort tagging applied at load time |
| Quality Correction Layer | pandas, versioned correction functions | Re-derives flawed metrics, stabilizes identity, clips outliers |
| Track A | pandas groupby/set operations | Cross-cohort dedup, retention, and growth metrics |
| Track B | pandas + numpy | Category normalization, population benchmarking, weighted daily aggregation, rolling smoothing |
| Load (A) | `openpyxl` styled multi-sheet Excel | Internal reporting artifact |
| Load (B) | JSON + Chart.js (self-contained static HTML) | Zero-infrastructure, shareable report |
| Trigger | Manual execution by a single operator | No CI/scheduler — constrained by manual-export-only source |

## 3. Technical Decisions and Trade-offs

**1. Suspend-and-flag over silent correction.**
When a domain expert flagged that a derived metric's output didn't match expected real-world values, I chose to disable the entire column and mark it `pending review` rather than patch the formula or delete the field outright. This preserved the column's presence in the schema (avoiding downstream breakage for anything referencing it) while making the data-quality issue explicit and visible, rather than silently shipping a guessed fix.

**2. Email as the cross-batch identity key.**
Each program round could run several concurrent activity groups, and the same participant could join multiple groups within a round, or return across multiple rounds. Member IDs and display names were inconsistent across these contexts, but the platform's account email was the one stable identifier available — so I normalized and used it as the canonical join key for any cross-batch or cross-round analysis.

**3. Percentile clipping instead of row deletion for outliers.**
Clipping (vs. dropping) preserves every participant's full record count, which mattered downstream: the longitudinal "complete case" filter for trend analysis required a minimum activity span and category coverage per person — dropping outlier rows could break that continuity and silently shrink the eligible sample. Clipping neutralizes extreme-value distortion in the statistics while keeping the dataset structurally intact.

**4. Sample-size-driven completeness threshold.**
The minimum span and category-coverage criteria for inclusion in trend analysis were set primarily to protect sample size — loosening them would have let in users with too little longitudinal data to support a meaningful trend, while tightening them further would have shrunk the eligible population to the point of being statistically thin.

**5. Fully manual execution, no scheduling or CI.**
The source platform exposed no API and could not be scraped, so every run depended on a human manually exporting Excel files from the platform's admin console. This constraint shaped the whole pipeline toward being run on-demand by a single operator rather than automated — and is also why the project never reached the stage of formal code review or refactoring before I left.

**6. Static, self-contained HTML output instead of a BI tool.**
The team had no licensed BI platform, so dashboards and reports were built as standalone Chart.js-powered HTML files — easy to email or hand off with zero infrastructure dependency, at the cost of the cross-filtering and ad-hoc querying power a real BI tool would offer.

**7. AI-assisted execution as a deliberate orchestration choice.**
I don't have formal training in statistics or data science — my core strength is system design and execution. Rather than treating that as a gap, I used Claude as an AI coding partner to implement the statistical logic (formulas, filtering criteria, chart rendering) under my direction: I defined the business questions, designed the pipeline architecture, set the data-quality rules, and validated the outputs; the AI assistant accelerated the implementation. This let a single non-specialist technical owner ship a working analytics pipeline end-to-end.

**8. Exploratory branch: training-load modeling × cross-source correlation.**
Beyond the two production tracks, I explored a third direction combining a heart-rate-based training-load metric (TRIMP) with sleep data joined from a separate source, plus backtesting of each program round's completion threshold (e.g., a cumulative distance target) against actual participant performance — to check whether the bar set for one round was realistic before carrying it into the next, balancing challenge against participant drop-off. This branch stayed exploratory and was never formalized into the production pipeline.

## 4. What This Project Demonstrates

I was the only engineer in the entire company. There was no team to delegate to, no senior engineer to review my decisions, and no prior documentation to inherit — every part of this system, from architecture to data-quality judgment calls to delivery, was my sole responsibility end to end. This project shows my ability to take ownership of an undocumented, ambiguous problem — "make sense of raw fitness data for the business" — and turn it into a working data system entirely on my own. Concretely, it demonstrates:

- **Single point of technical ownership.** As the company's only engineer, I owned the full lifecycle: requirements (translating a vague business need into a concrete pipeline), design, implementation, data-quality validation, and delivery to non-technical stakeholders — with no one else to catch my mistakes or share the load.
- **System design over implementation depth.** I don't come from a statistics background; my contribution was identifying what questions the business needed answered, designing a pipeline architecture that could answer them, and defining the data-quality rules and validation criteria a non-specialist needed to trust the output. I treated AI-assisted coding as a force multiplier for implementation, not a replacement for design judgment.
- **Turning raw data into business-usable signal ("data valorization").** The same upstream export was shaped into two distinct outputs for two distinct audiences — operational reporting for internal stakeholders, and individual-level insight for an end-user-facing product concept — showing I think about data pipelines in terms of who consumes the output and why, not just "transform A into B."
- **Judgment under ambiguity and resource constraints.** No API access, no BI tooling, no prior documentation, and sole ownership — every architectural choice (manual execution, static HTML output, suspend-vs-patch data corrections) was a deliberate trade-off made under real constraints, not a textbook setup.

## 5. Suggested Repository Structure

```
ETL_Sports_Data_Valorization/
├── README.md                  # System overview + architecture diagram + link to this file
├── ARCHITECTURE.md            # This document
├── docs/
│   └── decisions.md           # Optional: Section 3 decisions rewritten as individual ADRs
├── src/
│   ├── cleaning_pipeline.py    # Rewritten example version — no real paths/columns
│   ├── participation_analysis.py
│   └── trend_analysis.py
└── sample_data/
    └── schema_example.csv      # Structural shell only — no real values
```

**Notes:**

- Keep `README.md` short: overview + diagram + one capability-summary paragraph + a link to this file. Most recruiters skim a README for under a minute.
- Do not publish the original scripts as-is. Rewrite them with relative paths, placeholder schemas, and comments stripped of any business-specific assumptions before adding them to `src/`.
- Never include real data files, even "anonymized" ones — only empty/structural schema examples.
- An ADR-style `decisions.md` (Context / Decision / Trade-off per entry) is optional but signals structured engineering thinking to reviewers.

---

## Confidentiality Self-Check

- No company name, vendor name, product name, or platform name appears anywhere in this document.
- No real person's name, email, username, or account identifier appears anywhere in this document.
- No real monetary figures, billing data, headcounts, participant counts, or business KPIs appear anywhere in this document.
- No real file paths, database schema names, table names, internal IPs, ports, or credentials appear anywhere in this document.
- All technical details describe **methodology and architecture** ("how the pipes connect"), not **real data or business outcomes** ("what's in the pipes").
