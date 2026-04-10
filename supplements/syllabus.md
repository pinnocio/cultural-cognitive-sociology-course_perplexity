# Cultural and Cognitive Sociology: Theory, Methods, and Research Design

**Course Level:** MA Graduate Seminar  
**Credit Hours:** 3  
**Meeting Pattern:** Weekly, 3 hours  
**Instructor:** [TBD]  
**Office Hours:** By appointment  

---

## Course Description

This seminar sits at the intersection of two of the most generative developments in contemporary sociology: the cultural turn, which restored meaning, interpretation, and symbolic structure to the center of sociological analysis, and the cognitive turn, which insisted that the causal mechanisms through which culture operates are largely non-conscious, embodied, and resistant to introspective report. Together these moves have produced a field that is simultaneously richer and more methodologically demanding than either strand was alone.

The course is organized around a single epistemological problem: the tension between meaning and mechanism. The interpretive tradition — from Weber through Geertz, Bourdieu, and Alexander — insists that social life is constituted by meaning, that actors orient themselves toward symbolically structured worlds, and that any adequate explanation must recover the semantic logic through which action becomes intelligible. The cognitive tradition — drawing on dual-process psychology, connectionism, and computational linguistics — insists that the most causally potent aspects of culture operate below the threshold of deliberate reflection, that people routinely cannot report why they do what they do, and that interview-based or interpretive methods systematically miss the most important cultural processes. Reconciling these two traditions — or deciding when to lean into one and when to draw on the other — is the central intellectual problem the course addresses.

The seminar is structured across three interlocking tracks. Track A, the theoretical core, proceeds through four modules: the foundations of cultural sociology, the Bourdieusian and practice-theoretic tradition, the cognitive revolution in culture, and the frontiers of measurement and computational culture. Track B, the methods laboratory, runs in parallel, building a cumulative toolkit that progresses from exploratory factor analysis through confirmatory models, latent class and latent profile analysis, structural equation modeling, belief network analysis, panel methods, and computational text analysis. Track C, the research development track, consists of four cumulative assignments that move students from a conceptual mapping exercise through data exploration, pre-registration, and ultimately a full research design paper or partial empirical study.

Students should expect to leave this seminar with a sophisticated theoretical vocabulary, a working command of the quantitative and computational methods most relevant to cultural sociology, and a draft research design that could, with further development, serve as the foundation of an MA thesis or doctoral research proposal.

---

## Prerequisites

Graduate-level statistical methods (including regression), sociological theory at the graduate level, or instructor permission. Familiarity with R is expected; students with limited R experience should work through a self-paced R tutorial before the first class meeting.

---

## Learning Outcomes

By the end of this seminar, students will be able to:

1. Articulate the central epistemological tension between meaning-based and mechanism-based approaches to culture, and evaluate arguments for integrating or maintaining their distinctness.
2. Compare and evaluate the theoretical claims embedded in major frameworks — strong program, practice theory, dual-process model, institutional logics — specifying what each framework predicts, what it explains, and what it cannot account for.
3. Specify and run an Exploratory Factor Analysis (EFA) in R using the `psych` package, evaluate factor retention using parallel analysis and scree plots, and interpret factor loadings theoretically.
4. Specify and run a Latent Class Analysis (LCA) model in R using the `poLCA` package, select the optimal solution using BIC and entropy criteria, apply the BCH correction for distal outcome analysis, and interpret the resulting class profiles.
5. Construct and interpret a belief network analysis using the `qgraph` package, evaluate the network vs. factor equivalence problem, and situate results within the broader literature on constraint in attitude systems.
6. Design and execute a structural topic model (STM) using the `stm` package, assess topic coherence and exclusivity, and connect computational results to theoretically motivated interpretations.
7. Evaluate measurement instruments for construct validity, reliability, and — in cross-national or longitudinal data — scalar and metric invariance using CFA in `lavaan`.
8. Develop a pre-registered research design in OSF format that specifies a research question, theoretical mechanism, hypotheses, data source, operationalization decisions, and analytic plan at the level of R code notation.
9. Critically evaluate published empirical studies in cultural and cognitive sociology for their theoretical-methodological alignment: whether the method selected is capable of testing the theoretical claim being made.
10. Synthesize theoretical and empirical literatures to produce an original research design paper of 7,000–10,000 words that makes a clear, falsifiable theoretical contribution and operationalizes it rigorously.

---

## Course Structure: Three Simultaneous Tracks

### Track A — Theory Seminar
Each week's core meeting is organized around the theoretical readings. Students are expected to have completed all readings before class and to come prepared with written notes (not summaries — analytical engagements: what claim is the author making? What evidence supports it? What does it assume? What would falsify it?).

### Track B — Methods Laboratory
The methods lab meets in a designated two-hour block each week (scheduling TBD). Lab sessions are hands-on: students run code during the session, troubleshoot with peers, and leave with working scripts. All lab materials, datasets, and annotated code will be posted to the course repository. The lab sequence is cumulative: each session builds on the previous one.

### Track C — Research Development
Four cumulative assignments move students progressively toward a complete research design. Each assignment is scaffolded by the preceding one. Track C assignments are due at the beginning of class on the specified week. Late work is penalized 5 percentage points per day.

---

## Assessment Structure

| Assignment | Due | Weight | Description |
|---|---|---|---|
| Assignment 1: Conceptual Map | Week 3 | 15% | Theoretical genealogy and operationalization mapping |
| Assignment 2: Data Exploration | Week 6 | 15% | EFA/MCA on real dataset, research question formulation |
| Assignment 3: Pre-Registration | Week 10 | 20% | OSF-format pre-registration |
| Assignment 4: Full Paper | Week 15 | 50% | 7,000–10,000 word research design or partial empirical study |

**Participation:** The seminar depends on genuine intellectual engagement. Students are expected to contribute substantive analytical observations each week, not simply summarize readings. Quality over quantity.

### Assignment 1: Conceptual Map (Week 3, 15%)

Select one cultural or cognitive construct that appears prominently in the course (e.g., habitus, schema, moral foundation, cultural capital, symbolic boundary). In 1,500–2,000 words, trace: (a) the construct's theoretical origins and definitional variants across at least three theoretical sources; (b) the specific operationalization used in at least five published empirical studies, noting how the operationalization relates to (or diverges from) the theoretical definition; (c) any definitional slippage, conflation with adjacent concepts, or measurement inconsistency across studies; (d) your own assessment of which operationalization best captures the theoretical core of the concept and why. Full rubric in the course assessment rubrics document.

### Assignment 2: Data Exploration (Week 6, 15%)

Select one of the datasets covered in the course datasets guide (GSS, ESS, WVS, ISSP, or similar). In 2,000 words: (a) write a "data biography" — where the data comes from, who collected it, on what population, with what response rate and sampling design; (b) identify and justify a set of variables relevant to a cultural or cognitive research question; (c) run an Exploratory Factor Analysis or Multiple Correspondence Analysis in R and interpret the results; (d) formulate a specific, falsifiable research question that the data could address. Appendix with commented R code required.

### Assignment 3: Pre-Registration (Week 10, 20%)

Produce a pre-registration document in OSF format for your planned research. The document must specify: research question (operationalized, not merely theoretical); theoretical framework (mechanism stated explicitly); hypotheses (falsifiable, with direction specified); data source (with variable names); operationalization decisions (with justification); analytic plan (including R code notation: e.g., "We will run `poLCA(formula=cbind(v1,v2,v3,v4,v5)~1, nclass=k, nrep=10, data=df)` for k=2 through k=6 and select the solution with lowest BIC and entropy ≥ 0.80"); at least three robustness checks; at least three limitations. Length: 2,000–3,000 words. Full rubric in assessment rubrics document.

### Assignment 4: Full Research Design Paper (Week 15, 50%)

A 7,000–10,000 word research design paper or partial empirical study. Students who have access to appropriate data may produce a partial empirical analysis. Students without suitable data produce a full research design paper that is ready for pre-registration. The paper must follow standard social science structure (introduction, literature review, theory and hypotheses, data and methods, results or expected results, discussion). A complete rubric is provided in the assessment rubrics document.

---

## Methods Laboratory Component

The methods lab is not a statistics course — it is a translation course. The goal is to develop the ability to move between theoretical constructs and their quantitative operationalizations, and to critically evaluate whether a given method can test a given theoretical claim. Lab sessions assume a working knowledge of R. Students who need to build their R skills should work through Chapters 1–8 of Hadley Wickham and Garrett Grolemund's *R for Data Science* (freely available at r4ds.had.co.nz) before Week 1.

**Required R packages:** `poLCA`, `lavaan`, `psych`, `tidyLPA`, `FactoMineR`, `lme4`, `qgraph`, `stm`, `tidytext`, `tidySEM`, `tidyverse`, `semTools`, `ggplot2`

All packages can be installed via:
```r
install.packages(c("poLCA", "lavaan", "psych", "tidyLPA", "FactoMineR",
                   "lme4", "qgraph", "stm", "tidytext", "tidySEM",
                   "tidyverse", "semTools", "ggplot2"))
```

---

## Academic Integrity Policy

This course has a specific policy on AI tool use that reflects the epistemological commitments of the field. Cultural and cognitive sociology is a discipline in which reading — close, repeated, argumentative reading — is a primary method of inquiry. The goal of reading assignments is not to acquire information about what an author said; it is to practice the specific form of intellectual engagement that the discipline requires.

**Prohibited:** Using AI tools (including ChatGPT, Claude, Perplexity, or similar) to summarize or substitute for assigned readings. All written work must demonstrate engagement with original sources. Submitting AI-generated text as your own work is academic misconduct.

**Permitted with disclosure:** Using AI tools for coding assistance in the methods lab. If you use an AI tool to help write or debug R code, you must (a) disclose this in your methods appendix; (b) demonstrate that you understand the code by commenting it line by line; (c) be able to explain any output in office hours. AI-generated code you cannot explain is not permitted.

**Required:** All citations must be verified against the original source. AI tools frequently hallucinate citations. Every citation you submit must be one you have personally verified exists, that the author wrote it, and that the quoted or paraphrased content appears in the work.

---

## Weekly Schedule

---

### WEEK 1 — Introduction: The Problem of Culture in Sociology

**Module 1: What Is Cultural Sociology and Why Does Cognition Matter?**

**Track A — Core Readings:**

Alexander, J. C., & Smith, P. (2003). "The strong program in cultural sociology: Elements of a structural hermeneutics." In J. C. Alexander (Ed.), *The Meanings of Social Life: A Cultural Sociology*. Oxford University Press, pp. 11–26. [No DOI; book chapter — consult library.]

Swidler, A. (1986). "Culture in action: Symbols and strategies." *American Sociological Review* 51(2):273–286. DOI: 10.2307/2095521

DiMaggio, P. (1997). "Culture and cognition." *Annual Review of Sociology* 23:263–287. DOI: 10.1146/annurev.soc.23.1.263

**Track B — Methods Lab:** R environment setup. Loading packages. Importing GSS data via the `gssr` package. Introduction to the `tidyverse`. Exploratory data summary with `skimr`.

**Track C:** No assignment due. In class: introduce Track C, discuss Assignment 1 expectations.

---

### WEEK 2 — The Sociology of Knowledge and the Cultural Turn

**Module 2: Meaning, Classification, and the Social Mind**

**Track A — Core Readings:**

Zerubavel, E. (1997). *Social Mindscapes: An Invitation to Cognitive Sociology*. Harvard University Press. Chapters 1–3 (pp. 1–54). [No DOI; book — consult library.]

Goffman, E. (1974). *Frame Analysis: An Essay on the Organization of Experience*. Harvard University Press. Chapters 1–2 (pp. 1–82). [No DOI; book — consult library.]

Sewell, W. H. (1992). "A theory of structure: Duality, agency, and transformation." *American Journal of Sociology* 98(1):1–29. DOI: 10.1086/229967

**Track B — Methods Lab:** Data wrangling in `tidyverse`: filter, select, mutate, group_by, summarize. Creating analysis-ready datasets from raw survey files. Recoding and labeling variables.

**Track C:** No assignment due. Begin selecting construct for Assignment 1.

---

### WEEK 3 — Bourdieu I: Habitus, Field, Capital

**Module 3: Practice Theory and Its Sociological Foundations**

**Track A — Core Readings:**

Bourdieu, P. (1977). *Outline of a Theory of Practice*. Cambridge University Press. Chapter 2: "Structures and the Habitus" (pp. 72–95). [No DOI; book — consult library.]

Bourdieu, P. (1984). *Distinction: A Social Critique of the Judgement of Taste*. Harvard University Press. Introduction + Part I (pp. 1–96). [No DOI; book — consult library.]

Bourdieu, P. (1986). "The forms of capital." In J. G. Richardson (Ed.), *Handbook of Theory and Research for the Sociology of Education*. Greenwood Press, pp. 241–258. [No DOI; book chapter — consult library.]

**Track B — Methods Lab:** Introduction to factor analysis. Polychoric vs. Pearson correlations. Running EFA in R with `psych::fa()`. Scree plots and parallel analysis for factor retention.

**Track C — ASSIGNMENT 1 DUE (15%): Conceptual Map**

---

### WEEK 4 — Bourdieu II: Cultural Capital, Distinction, and Homology

**Module 4: The Empirical Bourdieu**

**Track A — Core Readings:**

DiMaggio, P. J. (1982). "Cultural capital and school success: The impact of status culture participation on the grades of U.S. high school students." *American Sociological Review* 47(2):189–201. DOI: 10.2307/2094962

Lamont, M. (1992). *Money, Morals, and Manners: The Culture of the French and the American Upper-Middle Class*. University of Chicago Press. Chapters 1–3 (pp. 1–88). [No DOI; book — consult library.]

Peterson, R. A., & Kern, R. M. (1996). "Changing highbrow taste: From snob to omnivore." *American Sociological Review* 61(5):900–907. DOI: 10.2307/2096460

Winkler, I., Bradley, S., & Sherrat, F. (2023). "Students' academic habitus and the transition to higher education: A Bourdieusian analysis." *British Journal of Sociology of Education* 44(2):215–231. DOI: 10.1080/01425692.2022.2145261

**Track B — Methods Lab:** Confirmatory Factor Analysis with `lavaan`. Specifying models with `cfa()`. Model fit indices: CFI, RMSEA, SRMR. Interpreting modification indices cautiously.

**Track C:** Conceptual map feedback returned. Begin data exploration for Assignment 2.

---

### WEEK 5 — Culture Beyond Bourdieu: Boundaries, Repertoires, Toolkits

**Module 5: Post-Bourdieusian Cultural Sociology**

**Track A — Core Readings:**

Lamont, M., & Molnár, V. (2002). "The study of boundaries in the social sciences." *Annual Review of Sociology* 28:167–195. DOI: 10.1146/annurev.soc.28.110601.141102

Savage, M., Devine, F., Cunningham, N., Taylor, M., Li, Y., Hjellbrekke, J., Le Roux, B., Friedman, S., & Miles, A. (2013). "A new model of social class? Findings from the BBC Great British Class Survey experiment." *Sociology* 47(2):219–250. DOI: 10.1177/0038038513481128

Friedland, R., & Alford, R. R. (1991). "Bringing society back in: Symbols, practices, and institutional contradictions." In W. W. Powell & P. J. DiMaggio (Eds.), *The New Institutionalism in Organizational Analysis*. University of Chicago Press, pp. 232–263. [No DOI; book chapter — consult library.]

**Track B — Methods Lab:** Measurement invariance testing with `lavaan` and `semTools`. Configural, metric, and scalar invariance. `measurementInvariance()` function. When cross-national comparisons are and are not justified.

**Track C:** Dataset selected for Assignment 2. Draft research question submitted for brief instructor feedback.

---

### WEEK 6 — Institutional Logics and Symbolic Boundaries

**Module 6: Macro-Cultural Structures**

**Track A — Core Readings:**

Thornton, P. H., Ocasio, W., & Lounsbury, M. (2012). *The Institutional Logics Perspective: A New Approach to Culture, Structure, and Process*. Oxford University Press. Chapters 1–3 (pp. 1–80). [No DOI; book — consult library.]

Wood, M. L., Stoltz, D. S., Van Ness, J., & Taylor, K. (2018). "Schemas and frames." *Sociological Theory* 36(3):244–261. DOI: 10.1177/0735275118794981

Lamont, M. (2000). *The Dignity of Working Men: Morality and the Boundaries of Race, Class, and Immigration*. Harvard University Press. Chapters 1–3 (pp. 1–76). [No DOI; book — consult library.]

**Track B — Methods Lab:** Multiple Correspondence Analysis (MCA) with `FactoMineR`. Visualizing the field structure. Interpreting MCA biplots. When MCA is preferred over EFA.

**Track C — ASSIGNMENT 2 DUE (15%): Data Exploration**

---

### WEEK 7 — The Cognitive Revolution in Cultural Sociology

**Module 7: Dual Process Models and Non-Declarative Culture**

**Track A — Core Readings:**

Vaisey, S. (2009). "Motivation and justification: A dual-process model of culture in action." *American Journal of Sociology* 114(6):1675–1715. DOI: 10.1086/597179

Lizardo, O. (2017). "Improving cultural analysis: Considering personal culture in its declarative and nondeclarative modes." *American Sociological Review* 82(1):88–115. DOI: 10.1177/0003122416675175

Nisbett, R. E., & Wilson, T. D. (1977). "Telling more than we can know: Verbal reports on mental processes." *Psychological Review* 84(3):231–259. DOI: 10.1037/0033-295X.84.3.231

Lizardo, O., Mowry, R., Sepulvado, B., Stoltz, D. S., Taylor, M. A., Van Ness, J., & Wood, M. (2016). "What are dual process models? Implications for cultural analysis in sociology." *Sociological Theory* 34(4):287–310. DOI: 10.1177/0735275116675900

**Track B — Methods Lab:** Introduction to Latent Class Analysis (LCA) with `poLCA`. Model specification syntax. Running models for k=2 through k=6. BIC and entropy for class number selection.

**Track C:** Pre-registration topic selected and discussed in class workshop.

---

### WEEK 8 — Schemas, Scripts, and Cognitive Templates

**Module 8: The Cognitive Micro-Foundations of Culture**

**Track A — Core Readings:**

Lizardo, O., & Strand, M. (2010). "Skills, toolkits, contexts and institutions: Clarifying the relationship between different approaches to cognition in cultural sociology." *Poetics* 38(2):204–227. DOI: 10.1016/j.poetic.2009.11.003

Hunzaker, M. B. F., & Valentino, L. (2019). "Mapping cultural schemas: From theory to method." *American Sociological Review* 84(5):950–981. DOI: 10.1177/0003122419875638

Wood, M. L., Stoltz, D. S., Van Ness, J., & Taylor, K. (2018). "Schemas and frames." *Sociological Theory* 36(3):244–261. DOI: 10.1177/0735275118794981

**Track B — Methods Lab:** Advanced LCA: interpreting conditional probabilities. Latent class profiles. The BCH correction for distal outcome analysis. Visualizing class profiles with `ggplot2`.

**Track C:** Pre-registration draft outline submitted for workshop peer review.

---

### WEEK 9 — Moral Culture and Moral Foundations

**Module 9: Moral Sociology and the Mapping of Values**

**Track A — Core Readings:**

Haidt, J., & Graham, J. (2007). "When morality opposes justice: Conservatives have moral intuitions that liberals may not recognize." *Social Justice Research* 20(1):98–116. DOI: 10.1007/s11211-007-0034-z

Graham, J., Haidt, J., Koleva, S., Motyl, M., Iyer, R., Wojcik, S. P., & Ditto, P. H. (2011). "Mapping the moral domain." *Journal of Personality and Social Psychology* 101(2):366–385. DOI: 10.1037/a0021847

Graham, J., Haidt, J., Koleva, S., Motyl, M., Iyer, R., Wojcik, S., & Ditto, P. H. (2013). "Moral foundations theory: The pragmatic validity of moral pluralism." In P. Devine & A. Plant (Eds.), *Advances in Experimental Social Psychology*, Vol. 47. Academic Press, pp. 55–130. DOI: 10.1016/B978-0-12-407236-7.00002-4

Vaisey, S., & Miles, A. (2014). "Tools from moral psychology for measuring personal moral culture." *Theory and Society* 43(3–4):311–332. DOI: 10.1007/s11186-014-9219-6

**Track B — Methods Lab:** Latent Profile Analysis (LPA) with `tidyLPA`. Continuous vs. categorical indicators. When to prefer LPA over LCA. Comparing LPA and EFA solutions.

**Track C:** Research question and hypotheses drafted for pre-registration.

---

### WEEK 10 — The Interview Problem: Talk, Action, and Method

**Module 10: Qualitative Methods and Their Epistemological Status**

**Track A — Core Readings:**

Pugh, A. J. (2013). "What good are interviews for thinking about culture? Demystifying interpretive analysis." *American Journal of Cultural Sociology* 1(1):42–68. DOI: 10.1057/ajcs.2012.4

Jerolmack, C., & Khan, S. (2014). "Talk is cheap: Ethnography and the attitudinal fallacy." *Sociological Methods and Research* 43(2):178–209. DOI: 10.1177/0049124114523396

Vaisey, S. (2014). "Is interviewing compatible with the dual-process model of culture?" *American Journal of Cultural Sociology* 2(1):150–158. DOI: 10.1057/ajcs.2013.8

**Track B — Methods Lab:** Introduction to Structural Equation Modeling with `lavaan`. Full SEM specification: measurement model + structural model. The identification requirement. What SEM cannot do.

**Track C — ASSIGNMENT 3 DUE (20%): Pre-Registration**

---

### WEEK 11 — Belief Networks and Attitude Structure

**Module 11: Networks of Meaning**

**Track A — Core Readings:**

Boutyline, A., & Vaisey, S. (2017). "Belief network analysis: A relational approach to understanding the structure of attitudes." *American Journal of Sociology* 122(5):1371–1447. DOI: 10.1086/690937

Baldassarri, D., & Goldberg, A. (2014). "Neither ideologues nor agnostics: Alternative voters' belief system in an age of partisan politics." *American Journal of Sociology* 120(1):45–95. DOI: 10.1086/676042

Homan, P., Valentino, L., & Weed, E. (2017). "Being and becoming poor: How cultural schemas shape beliefs about poverty." *Social Forces* 95(3):1023–1048. DOI: 10.1093/sf/sow068

**Track B — Methods Lab:** Belief Network Analysis with `qgraph`. Estimating partial correlation networks. EBICglasso regularization. Comparing network and factor structures of the same attitude battery.

**Track C:** Full paper outline submitted. Section-by-section plan with word count allocations.

---

### WEEK 12 — Panel Data, Stability, and Change in Culture

**Module 12: Cultural Dynamics**

**Track A — Core Readings:**

Kiley, K., & Vaisey, S. (2020). "Measuring stability and change in personal culture using panel data." *American Sociological Review* 85(3):477–506. DOI: 10.1177/0003122420921538

Vaisey, S., & Kiley, K. (2021). "A model-based method for detecting persistent cultural change using panel data." *Sociological Science* 8:83–95. DOI: 10.15195/v8.a5

Vaisey, S., & Lizardo, O. (2010). "Can cultural worldviews influence network composition?" *Social Forces* 88(4):1595–1618. DOI: 10.1353/sof.2010.0009

Miles, A., Charron-Chénier, R., & Schleifer, C. (2019). "Measuring automatic cognition: Advancing dual-process research in sociology." *American Sociological Review* 84(2):308–333. DOI: 10.1177/0003122419832497

**Track B — Methods Lab:** Panel methods. Cross-Lagged Panel Model (CLPM) in `lavaan`. Random Intercept CLPM (RI-CLPM). When to add random intercepts and what they buy you. Latent Transition Analysis (LTA) introduction with `poLCA`.

**Track C:** Full paper introduction and literature review section drafted (bring to class).

---

### WEEK 13 — Computational Culture I: Word Embeddings and the Geometry of Meaning

**Module 13: Text as Cultural Data**

**Track A — Core Readings:**

Kozlowski, A. C., Taddy, M., & Evans, J. A. (2019). "The geometry of culture: Analyzing the meanings of class through word embeddings." *American Sociological Review* 84(5):905–949. DOI: 10.1177/0003122419877135

DiMaggio, P., Nag, M., & Blei, D. (2013). "Exploiting affinities between topic modeling and the sociological perspective on culture: Application to newspaper coverage of U.S. government arts funding." *Poetics* 41(6):570–606. DOI: 10.1016/j.poetic.2013.08.004

Edelmann, A., Wolff, T., Montagne, D., & Bail, C. A. (2020). "Computational social science and sociology." *Annual Review of Sociology* 46:61–81. DOI: 10.1146/annurev-soc-121919-054621

**Track B — Methods Lab:** Topic modeling with `stm`. Specification and estimation of Structural Topic Models. Assessing topic coherence and exclusivity. Connecting topic metadata to social variables.

**Track C:** Full paper theory section and hypotheses drafted.

---

### WEEK 14 — Computational Culture II: Scaling Up Culture

**Module 14: From Survey to Corpus**

**Track A — Core Readings:**

Roberts, M. E., Stewart, B. M., Tingley, D., Lucas, C., Leder-Luis, J., Gadarian, S. K., Albertson, B., & Rand, D. G. (2014). "Structural topic models for open-ended survey responses." *American Journal of Political Science* 58(4):1064–1082. DOI: 10.1111/ajps.12103

Smith, C. (2022). "Beyond the God Gap: Toward a Cognitive Sociology of Religion." *Social Forces* 101(1):1–27. DOI: 10.1093/sf/soab150

Mohr, J. W., Wagner-Pacifici, R., Breiger, R. L., & Bogdanov, P. (2020). *Measuring Culture*. Columbia University Press. [Chapters 1–3; no DOI — consult library.]

**Track B — Methods Lab:** Text analysis workflows with `tidytext`. Sentiment analysis, tf-idf weighting, bigram networks. Bridging computational output and sociological interpretation.

**Track C:** Data and methods section drafted. R code appendix in progress.

---

### WEEK 15 — Synthesis: Integration, Replication, and the Future of Cultural Sociology

**Module 15: Frontiers and Foundations**

**Track A — Core Readings:**

Vaisey, S., & Lizardo, O. (2010). "Can cultural worldviews influence network composition?" *Social Forces* 88(4):1595–1618. DOI: 10.1353/sof.2010.0009

Collins, L. M., & Lanza, S. T. (2010). *Latent Class and Latent Transition Analysis: With Applications in the Social, Behavioral, and Health Sciences*. John Wiley & Sons. Chapters 1–3. [No DOI; book — consult library.]

Lizardo, O. (2017). "Improving cultural analysis: Considering personal culture in its declarative and nondeclarative modes." *American Sociological Review* 82(1):88–115. DOI: 10.1177/0003122416675175

**Track B — Methods Lab:** Open lab / final project consultation. Students work on Assignment 4 with instructor and TA support.

**Track C — ASSIGNMENT 4 DUE (50%): Full Research Design Paper or Partial Empirical Analysis**

---

## Participation Expectations

Participation in a graduate seminar is an intellectual practice, not a performance metric. The goal is the collaborative development of ideas through sustained, rigorous engagement with texts. Students are expected to: arrive having read all assigned materials; contribute at least two substantive observations per session (distinguishable from summary); push back on other students' interpretations with evidence; connect readings across weeks; and help build an atmosphere in which intellectual risk-taking is normative.

Students who find verbal participation difficult are encouraged to speak with the instructor about alternative modes of engagement (written pre-class responses, discussion facilitation rotation).

---

## Recommended Software

R (≥ 4.3.0), RStudio (≥ 2024.x), and the following packages:

| Package | Purpose |
|---|---|
| `poLCA` | Latent Class Analysis |
| `lavaan` | CFA, SEM, CLPM, RI-CLPM |
| `psych` | EFA, reliability, parallel analysis |
| `tidyLPA` | Latent Profile Analysis |
| `FactoMineR` | MCA, PCA |
| `lme4` | Multilevel models |
| `qgraph` | Belief network analysis |
| `stm` | Structural Topic Models |
| `tidytext` | Text mining |
| `tidySEM` | SEM visualization |
| `semTools` | Measurement invariance |
| `gssr` | GSS data import |
| `essurvey` | ESS data import |
| `tidyverse` | Data manipulation and visualization |
| `ggplot2` | Figures |
