# Cultural and Cognitive Sociology: Theory, Methods, and Research Design
## MA Graduate Seminar — Complete Course Package

---

## What Is This Course?

A 15-week MA-level seminar that integrates cultural sociology theory, quantitative and qualitative methods, and progressive thesis development into a single coherent curriculum. The central question: *How do cultural structures get inside people's heads, and how do we study both simultaneously?*

The course is built on three interlocking tracks running simultaneously:

- **Track A — Theory:** The conceptual architecture of cultural and cognitive sociology
- **Track B — Methods:** Operationalizing cultural and cognitive constructs in R
- **Track C — Research Development:** Progressive scaffolding toward a thesis-quality research design

---

## Directory Structure

```
cult-cog-course/
│
├── README.md                          ← This file
│
├── modules/                           ← 15 complete .Rmd course modules
│   ├── 01_foundations.Rmd             ← Weeks 1–2: What Is Cultural/Cognitive Sociology?
│   ├── 02_bourdieu.Rmd                ← Weeks 3–4: Habitus, Field, Capital
│   ├── 03_schemas_frames_logics.Rmd   ← Weeks 5–6: Schemas, Frames, Cultural Logics
│   ├── 04_EFA_CFA_LCA.Rmd             ← Weeks 7–8: EFA, CFA, LCA — core latent models
│   ├── 05_SEM_regression.Rmd          ← Weeks 9–10: SEM, Mediation, Multilevel, Panels
│   ├── 06_qualitative_methods.Rmd     ← Weeks 11–12: Interviews, Ethnography, Discourse
│   ├── 07_belief_networks.Rmd         ← Weeks 11–12: Belief Network Analysis (BNA)
│   ├── 08_LPA_typologies.Rmd          ← Weeks 13–14: LPA, LTA, Cultural Typologies
│   ├── 09_cultural_change_panels.Rmd  ← Weeks 13–14: Panel Models, APC, Kiley-Vaisey
│   ├── 10_computational_culture.Rmd   ← Weeks 13–14: Topic Modeling, Embeddings, Text
│   ├── 11_moral_boundaries.Rmd        ← Weeks 13–14: Moral Culture, MFQ, Boundary Work
│   ├── 12_taste_stratification.Rmd    ← Weeks 13–14: Taste, Distinction, Omnivore Thesis
│   ├── 13_dual_process_empirical.Rmd  ← Weeks 13–14: Dual-Process — Empirical Tests
│   ├── 14_research_design_integration.Rmd ← Week 14: Design Integration + Pre-registration
│   └── 15_capstone_thesis_workshop.Rmd    ← Week 15: Capstone + Paths Forward
│
├── supplements/                       ← Student reference documents
│   ├── syllabus.md                    ← Full academic syllabus (40+ readings with DOIs)
│   ├── theoretical_glossary.md        ← 43 concept entries (150–300 words each)
│   ├── methods_decision_tree.md       ← When to use which method (prose + table)
│   ├── methods_comparison_table.md    ← 15-method side-by-side reference table
│   ├── dataset_guide.md               ← Access procedures for 10 real datasets
│   ├── thesis_scaffold.md             ← MA → PhD research development guide
│   └── assessment_rubrics.md          ← Full rubrics for all 4 assignments
│
├── scripts/
│   ├── install_packages.R             ← Install all 45+ course packages
│   ├── generate_datasets.R            ← Generates all 9 synthetic datasets
│   ├── course_utilities.R             ← 12 helper functions (LCA plots, fit tables, etc.)
│   ├── get_real_data.R                ← Access guide for GSS, ESS, WVS, ANES, ISSP, etc.
│   └── replication_template.Rmd       ← Template for the replication assignment
│
└── datasets/                          ← 9 pre-generated synthetic datasets (.rds)
    ├── gss_moral_attitudes.rds        ← N=800, 3 moral classes (Vaisey 2009 template)
    ├── wvs_values.rds                 ← N=600, 4-factor Schwartz values (3 countries)
    ├── ess_cultural.rds               ← N=500, 6 Bourdieusian cultural engagement classes
    ├── mfq_data.rds                   ← N=500, 5-factor MFQ structure
    ├── music_taste.rds                ← N=400, 5 LPA profiles (omnivore thesis)
    ├── gss_panel.rds                  ← N=600×3 waves, SDM + AUM items
    ├── political_beliefs.rds          ← N=300, belief network structure (BNA)
    ├── corpus_synthetic.rds           ← N=200 documents, 3 latent topics (LDA)
    └── panel_cultural_change.rds      ← N=400×3 waves, cohort + period effects
```

---

## Getting Started

### Step 1: Install packages
```r
source("scripts/install_packages.R")
```

### Step 2: Generate datasets (or use pre-generated ones)
```r
source("scripts/generate_datasets.R")
```

### Step 3: Load utilities
```r
source("scripts/course_utilities.R")
```

### Step 4: Open any module in RStudio and knit

---

## Course Schedule at a Glance

| Week | Module | Theory | Methods Lab |
|------|--------|--------|-------------|
| 1–2 | 01 | Strong program, Swidler, DiMaggio, Vaisey dual-process | Concept mapping, tidytext |
| 3–4 | 02 | Bourdieu: habitus, field, capital, distinction | MCA with FactoMineR |
| 5–6 | 03 | Schemas, frames, scripts, cultural logics | Survey design, vignette methods |
| 7–8 | 04 | EFA, CFA, LCA — full workflows | psych, lavaan, poLCA |
| 9–10 | 05 | SEM, mediation, multilevel, panel models | lavaan, lme4 |
| 11–12 | 06+07 | Qualitative methods + Belief network analysis | irr, qgraph |
| 13–14 | 08–13 | LPA/LTA, cultural change, computation, moral culture, taste | tidyLPA, stm, depmixS4 |
| 14 | 14 | Research design integration | Full pipeline, robustness |
| 15 | 15 | Capstone workshop + thesis launch | Full publication pipeline |

---

## Key Empirical Anchors

Each module is built around a published empirical study that students replicate or engage with directly:

- **Vaisey (2009) AJS** — LCA of moral schemas predicting behavior (GSS)
- **Kiley & Vaisey (2020) ASR** — Settled dispositions vs. active updating (GSS panels)
- **Boutyline & Vaisey (2017) AJS** — Belief network analysis (ANES)
- **Savage et al. (2013) Sociology** — Great British Class Survey (MCA + LCA)
- **Kozlowski, Taddy & Evans (2019) ASR** — Geometry of culture (Google Books)
- **Smith (2022) Social Forces** — Religiopolitical typologies (LCA, ANES 2016)
- **Winkler et al. (2023) Sociology of Education** — Academic habitus (LCA, Luxembourg)
- **Hunzaker & Valentino (2019) ASR** — Mapping cultural schemas (concept association)
- **Lamont (1992)** — Money, Morals, Manners (comparative interview + boundary analysis)

---

## Real Datasets (Freely Available)

| Dataset | Access |
|---------|--------|
| General Social Survey (GSS) | `install.packages("gssr")` |
| European Social Survey (ESS) | `install.packages("essurvey")` |
| World Values Survey (WVS) | worldvaluessurvey.org |
| ISSP | issp.org |
| ANES | electionstudies.org |
| MFQ data | moralfoundations.org |
| Google Books Ngrams | `install.packages("ngramr")` |

See `scripts/get_real_data.R` for complete access procedures.

---

## Software Requirements

- R ≥ 4.2.0
- RStudio ≥ 2023.06
- All packages installed via `scripts/install_packages.R`

Optional (institutional access): Mplus 8+ for mixture SEM and complex multilevel models.

---

## Assessment

| Assignment | Due | Weight | Description |
|-----------|-----|--------|-------------|
| A1: Conceptual Map | Week 3 | 15% | Trace one construct across 5+ empirical studies |
| A2: Data Exploration | Week 6 | 15% | EFA or MCA on real dataset + research question |
| A3: Pre-Registration | Week 10 | 20% | OSF-format research design with R notation |
| A4: Research Design Paper | Week 15 | 50% | 7,000–10,000 word thesis-quality paper |

Full rubrics in `supplements/assessment_rubrics.md`.
