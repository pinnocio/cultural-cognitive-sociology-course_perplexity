# Methods Decision Tree: From Research Question to Analytic Strategy in Cultural and Cognitive Sociology

---

## Preamble: Method Selection as Theoretical Choice

The selection of a quantitative method in cultural and cognitive sociology is not a neutral technical decision made after the theoretical work is done. It is itself a theoretical commitment that determines what kind of entity the researcher treats as real, what counts as evidence, and what the results can and cannot mean. A researcher who applies EFA to a battery of attitude items is, whether or not they recognize it, committing to the claim that the latent structure of those attitudes is continuous — that people vary along dimensions, not that they sort into qualitatively distinct types. A researcher who applies LCA to the same items is committing to the opposite ontological assumption: that the population is heterogeneous in kind, and that understanding the structure of attitudes requires recovering the latent classes of which individuals are probabilistic members. These are not merely different estimation procedures applied to the same underlying reality. They are different theoretical claims about the nature of cultural organization, and they have different implications for how results are interpreted, what counts as replication, and what interventions or explanations follow from the findings.

This matters for an additional reason specific to the dual-process tradition in cultural sociology. Vaisey's (2009) influential argument about motivation and justification implies that the most causally powerful aspects of culture operate below the threshold of deliberate reflection. If that claim is correct, then methods that rely on verbal self-report — including survey items asking respondents to rate their agreement with propositions — are measuring something other than what they appear to measure. They are not measuring deep cultural schemas; they are measuring the post-hoc verbal justifications that people produce after acting from their schemas. The method selected must therefore be appropriate not only to the research question but to the theoretical account of how culture operates that the researcher endorses.

The decision tree that follows is organized around three fundamental questions that every researcher must answer before selecting a method. These questions are not independent: answering the first constrains the answer to the second, and so on. The goal is not to produce a mechanical algorithm but to make the sequence of theoretical commitments explicit, so that the researcher understands what they are claiming when they run a particular model.

---

## The Three Fundamental Questions

### Question (a): Is the Latent Construct Continuous or Categorical?

This is the most fundamental question in cultural measurement, and it is routinely under-discussed in empirical papers. A latent construct is continuous if it is theoretically sensible to say that a person can have "more" or "less" of it — if it is a dimension along which variation is graded. Cultural capital in the Bourdieusian sense might be treated as continuous: people vary in how much institutionalized, embodied, or objectified cultural capital they possess. A latent construct is categorical if the theoretically meaningful claim is that there are qualitatively distinct types, and that the relevant question is which type a person belongs to — not where on a dimension they fall. The moral foundations literature, following Haidt and Graham, often implies categorical structure: people are not merely more or less liberal or conservative; they deploy qualitatively different moral grammars.

In practice, the answer is frequently uncertain, and the choice between continuous (factor-analytic) and categorical (latent class) models should sometimes be treated as an empirical question: fit both, compare fit statistics, and let the data inform the theoretical interpretation. But the researcher must be prepared to defend the resulting choice theoretically, not merely statistically.

### Question (b): Is the Research Question Descriptive, Explanatory, or Causal?

Descriptive questions ask what the structure of cultural variation looks like in a population. What types of cultural consumers exist? How are attitudes about immigration organized? These questions call for methods that map structure — EFA, LCA, MCA, LPA, BNA — without presupposing the mechanism that produced it.

Explanatory questions ask what social positions, prior experiences, or cultural exposures are associated with occupying a particular cultural position. These questions require structural models — regression, SEM, multilevel models — in which cultural constructs are either outcomes or predictors. The measurement model (how the latent construct is operationalized) must be specified and evaluated separately from the structural model (how it relates to other variables). Conflating these two steps — using factor scores as if they were observed variables in a regression — introduces measurement error that attenuates estimates.

Causal questions ask whether cultural exposure or position produces downstream effects. These are the hardest questions because observational data — the vast majority of cultural sociology data — cannot identify causal effects without additional assumptions (instrumental variables, natural experiments, difference-in-differences designs). SEM is not a causal method simply because it uses path diagrams. Arrows in a path diagram represent theoretical claims; identifying those causal effects requires design, not estimation procedure.

### Question (c): Is the Goal Aggregate Structure or Individual-Level Cognition?

Cultural sociology has historically been more comfortable characterizing the structure of culture at the population or field level than at the level of individual cognitive representations. The sociological tradition treats culture as a collective phenomenon — systems of meaning that transcend any individual's possession of them. But dual-process theory and the cognitive sociology tradition insist that individual-level cognitive representations — schemas, scripts, frames — are distinct objects of inquiry from the population-level distributions of survey responses. Methods that are well-suited to recovering population structure (EFA, MCA) may be poorly suited to recovering individual schemas. Methods that rely on reaction time or implicit association tests capture something different again.

---

## Decision Matrix

| Question Type | Latent Structure | Primary Method | Key R Packages | Representative Study | When to Avoid |
|---|---|---|---|---|---|
| Descriptive: What types exist? | Categorical | Latent Class Analysis (LCA) | `poLCA` | Vaisey (2009) AJS | When class boundaries are theoretically implausible; when n < 500 |
| Descriptive: What dimensions? | Continuous | Exploratory Factor Analysis (EFA) | `psych` | DiMaggio (1982) ASR | When theoretical claim implies types, not dimensions |
| Descriptive: Field structure | Both/relational | Multiple Correspondence Analysis (MCA) | `FactoMineR` | Savage et al. (2013) Sociology | When field structure is not the unit of interest |
| Descriptive: Attitude structure | Relational | Belief Network Analysis (BNA) | `qgraph` | Boutyline & Vaisey (2017) AJS | When sample size is small (< 500); when items are few |
| Descriptive: Text | Probabilistic | Latent Dirichlet Allocation / STM | `stm`, `topicmodels` | DiMaggio, Nag & Blei (2013) Poetics | When topic structure is theoretically specified in advance |
| Descriptive: Continuous profiles | Continuous | Latent Profile Analysis (LPA) | `tidyLPA` | Kiley & Vaisey (2020) ASR | When indicators are binary or ordinal |
| Explanatory: Cultural predictors | Continuous | CFA + Structural SEM | `lavaan` | Hunzaker & Valentino (2019) ASR | When measurement model is untested; small samples |
| Explanatory: Class membership | Categorical | LCA + BCH correction | `poLCA`, `MplusAutomation` | Vaisey & Miles (2014) T&S | Without BCH; with modal class assignment only |
| Cross-national comparison | Both | CFA + invariance testing | `lavaan`, `semTools` | Lamont & Molnár (2002) ARS | Without invariance testing first |
| Panel: Bidirectional effects | Continuous | RI-CLPM | `lavaan` | Vaisey & Lizardo (2010) SF | With CLPM without random intercepts in long panels |
| Panel: Change between types | Categorical | Latent Transition Analysis (LTA) | `poLCA` | Kiley & Vaisey (2020) ASR | When transition probabilities are theoretically unmotivated |
| Causal: With exogenous variation | Various | Regression discontinuity, IV, DiD | Base R, `fixest` | [Design-dependent] | With observational data and no credible identification strategy |
| Multilevel: Cross-national | Continuous | Multilevel model | `lme4` | Vaisey & Lizardo (2010) SF | When between-group variance is negligible |

---

## Section-by-Section Method Guide

### Exploratory Factor Analysis (EFA)

EFA is appropriate when the researcher suspects that a set of observed indicators (survey items) reflect a smaller number of underlying continuous dimensions, but when the factor structure is not known in advance and should be recovered from the data. The key word is "exploratory": EFA makes no prior claim about which item loads on which factor, and the resulting solution is identified only up to rotation. The choice of rotation (orthogonal vs. oblique) is itself a theoretical choice: orthogonal rotation (varimax) assumes that the underlying factors are uncorrelated with each other, which is usually implausible in cultural data. Oblique rotation (promax, oblimin) allows factors to correlate, which typically produces a more interpretable and theoretically realistic solution.

What "factors" mean theoretically is contested. In the psychometric tradition, factors are latent variables that causally produce the item responses — a reflective measurement model in which the construct causes the indicators. But in much of cultural sociology, indicators are better understood as formative: attitudes, tastes, and behaviors form or constitute the cultural position rather than being caused by it. This distinction matters because reflective and formative measurement models have different identification requirements and different implications for what construct validity means.

Common mistakes in EFA: retaining factors with eigenvalue > 1 (the Kaiser criterion) without parallel analysis, which systematically over-extracts; reporting orthogonally rotated solutions for attitude batteries that are theoretically correlated; treating factor scores as if they were perfectly measured observed variables in subsequent regression (this ignores measurement error and attenuates downstream estimates).

EFA should not be used when the factor structure is theoretically specified in advance — that is a case for CFA. It should not be used when the theoretical claim is about types rather than dimensions. And it should not be used as a preliminary to SEM without cross-validating the factor structure on an independent sample.

---

### Confirmatory Factor Analysis (CFA)

CFA is appropriate when the researcher has a theoretically motivated prior about the factor structure — which items should load on which factors, and which cross-loadings should be constrained to zero. CFA imposes these constraints and evaluates model fit. A model that fits well confirms that the data are consistent with the theoretical structure; a model that fits poorly indicates misspecification and requires theoretical reconsideration.

The move from EFA to CFA is theoretically significant. An EFA-derived structure should be cross-validated in CFA on an independent sample before it is treated as confirmed. Using the same sample for EFA and CFA capitalizes on chance and produces over-optimistic fit statistics.

CFA is essential for cross-national or longitudinal comparisons. Comparing means across groups or time points is only interpretable if the measurement model is invariant: that the same items measure the same construct in the same way across groups. This requires testing a sequence of increasingly constrained models (configural → metric → scalar) and evaluating whether equality constraints hold. Researchers who compare latent means across countries without testing scalar invariance are making claims they have not evaluated and cannot support.

---

### Latent Class Analysis (LCA)

LCA is the primary method for recovering categorical latent structure in cultural sociology. It is appropriate when the theoretical claim is that the population consists of qualitatively distinct types — subpopulations that differ not in how much of some cultural dimension they possess, but in kind. Moral culture researchers, following Vaisey and Miles, have argued that moral orientations organize into distinct schemas rather than dimensional positions; LCA is the natural method for that claim.

The number of classes is selected using fit statistics (BIC, AIC, SABIC) and interpretability. Lower BIC indicates better fit. Entropy, ranging from 0 to 1, indicates how cleanly cases are sorted into classes: entropy near 1 indicates that nearly every case is assigned to a single class with high probability; entropy near 0.5 indicates substantial uncertainty. High entropy does not confirm that the theoretical typology is real; it confirms that the estimation is clean.

A critical but frequently violated practice: do not use modal class assignment (the "most likely class" for each person) as if it were an observed variable in downstream regression. Modal assignment discards uncertainty information and produces biased estimates. The BCH correction (Bolck, Croon & Hagenaars, 2004) properly propagates class uncertainty into distal outcome analysis. In practice, the BCH correction can be implemented in Mplus or through recent R packages, and any paper that regresses outcomes on modal class assignment without this correction is methodologically inadequate.

---

### Latent Profile Analysis (LPA)

LPA is structurally identical to LCA but applied to continuous indicators rather than binary or ordinal items. It is appropriate when the theoretical claim is that there are distinct types of people, but the indicators are scale scores, response time measurements, or other continuous variables. LPA is increasingly used in cultural sociology when researchers have continuous scale scores (e.g., scores on Schwartz value dimensions, or Big Five personality dimensions) and want to identify distinct profiles.

When both LCA and LPA are possible — when indicators could be treated as either continuous or categorical — the choice should be driven by the theoretical claim. If the theoretical argument concerns qualitative differences in the pattern across indicators, LPA (which captures profile shape) is often preferred. If the theoretical argument concerns presence or absence of dispositions, LCA (with binary indicators) is preferred. Running both and comparing results is a legitimate robustness check.

---

### Structural Equation Modeling (SEM)

SEM is appropriate when the researcher wants to simultaneously estimate a measurement model (the relationship between latent variables and their indicators) and a structural model (the relationship between latent variables and other variables — both latent and observed). The key advantage of SEM over regression with factor scores is that SEM properly accounts for measurement error in the predictors, which regression does not.

The identification requirement: a SEM is identified when it is possible, in principle, to recover unique values for all parameters from the data. The minimum condition is that each latent variable has at least three indicators; the practical condition is that the researcher carefully specify which parameters are free and which are constrained to zero or equality. An underidentified model cannot be estimated; an overidentified model is testable.

What SEM cannot do: SEM does not identify causal effects from observational data. The path coefficients in a structural SEM are regression coefficients — associations conditioned on the other variables in the model, not causal effects. Researchers who use SEM to "control for" confounders and interpret the result as causal are misunderstanding the method. Causality requires identification, which requires design.

---

### Belief Network Analysis (BNA)

BNA is appropriate when the researcher's theoretical claim is about the relational structure of attitudes — specifically, which attitudes are directly associated with each other after conditioning on others, and whether that structure clusters into modules or spans the belief space in a particular way. Unlike EFA, which assumes that the covariance structure of attitudes is produced by a small number of underlying dimensions, BNA makes no such dimensional assumption. It treats the partial correlations among attitude items as theoretically meaningful in themselves.

The key methodological debate is the "network vs. factor equivalence problem": as shown by Golino and Epskamp (2017), factor models and network models can be statistically equivalent representations of the same data. A network that looks like it has clusters may simply be a factor structure in disguise. The theoretical justification for preferring a network representation over a factor representation must therefore rest on theoretical grounds, not statistical ones: if the researcher's theory implies that attitudes directly cause each other (a network claim), BNA is appropriate; if the theory implies that a common latent variable causes the attitudes (a factor claim), EFA is appropriate.

---

### Cross-Lagged Panel Model (CLPM) and Random Intercept CLPM (RI-CLPM)

CLPM is appropriate when the researcher has panel data and wants to evaluate the bidirectional temporal relationships between two variables — does Variable A at Time 1 predict Variable B at Time 2, controlling for Variable B at Time 1, and vice versa? The key limitation of the standard CLPM is that it confounds between-person variation (stable individual differences) with within-person change over time. A person who is high on Variable A at every wave will generate a spurious cross-lagged effect unless stable trait-level variance is removed.

The RI-CLPM (Hamaker, Kuiper & Grasman, 2015) adds random intercepts that absorb between-person stable variance, isolating the within-person dynamics. Kiley and Vaisey's (2020) study of cultural stability and change uses a version of this logic: their model distinguishes between people who remain stable in their attitudes and those who update, using the dispersion of within-person change as the key quantity.

The RI-CLPM should be preferred whenever (a) the panel has three or more waves and (b) there is theoretical reason to believe that stable individual differences could confound the cross-lagged effects of interest.

---

### Latent Transition Analysis (LTA)

LTA is the longitudinal extension of LCA. It is appropriate when the researcher has panel data, believes the population consists of latent types (as in LCA), and wants to understand how individuals move between types over time — that is, when the research question is about change in categorical latent status rather than change in continuous latent position.

LTA produces a transition probability matrix: the probability of being in Class j at Time 2 given membership in Class i at Time 1. Stable types produce high diagonal probabilities (staying in the same class); volatile populations produce high off-diagonal probabilities.

LTA is underused in cultural sociology, partly because it requires panel data of sufficient length and quality, and partly because it is computationally demanding. It is most appropriate when the theoretical claim is explicitly about types — for example, studying whether cultural omnivores become univores as they age, or whether religiously disengaged individuals move toward re-engagement in specific life-course transitions.

---

### Mixed Methods Integration Designs

Mixed methods are not a single method but a family of designs that combine qualitative and quantitative data with different logics. In cultural sociology, the most productive integration designs are:

**Explanatory sequential design:** Quantitative analysis first, qualitative follow-up to explain surprising or counterintuitive findings. The qualitative component provides the mechanism that the quantitative model suggests but cannot identify.

**Exploratory sequential design:** Qualitative work first to develop theoretical categories or identify the range of cultural types, followed by quantitative operationalization and testing in a survey instrument.

**Concurrent triangulation:** Qualitative and quantitative strands run simultaneously and are compared at the interpretation stage. This is the most demanding design and requires that the two strands address genuinely commensurable questions.

---

### Topic Modeling (LDA and STM)

Topic modeling is appropriate when the data are textual and the research question concerns the substantive content of discourse — what topics appear in a corpus, how they co-occur, and how their prevalence varies across social or temporal categories. Latent Dirichlet Allocation (LDA) treats topics as probability distributions over words and documents as probability distributions over topics. The Structural Topic Model (STM) extends LDA to allow topic prevalence and content to vary as a function of document-level covariates — making it especially useful for culturally inflected analyses of how discourse varies by speaker social position, publication outlet, or time period.

Validity threats in topic modeling are severe: topics are estimated without any guarantee that they correspond to humanly recognizable semantic units; the number of topics is a researcher choice without a definitive optimization criterion; and the connection between estimated topics and theoretical constructs requires careful interpretive work that is often underspecified in published papers. Readers should treat topic model results as hypothesis-generating, not hypothesis-confirming.

---

## Common Mistakes and How to Avoid Them

**Using factor scores as observed variables in regression.** Factor scores carry measurement error. When used as predictors in OLS regression, this measurement error attenuates the coefficient estimates (attenuation bias). The solution is to estimate the measurement model and the structural model simultaneously using SEM with `lavaan`, which properly accounts for measurement error in both outcomes and predictors.

**Interpreting modal class assignment without BCH correction.** Modal assignment (assigning each person to their most likely class) discards the probabilistic uncertainty in class membership and treats the assignment as if it were certain. This produces biased estimates of distal outcome relationships. The BCH correction propagates uncertainty properly. Any study that regresses an outcome on modal class membership without this correction is reporting biased results.

**Reporting scalar invariance without testing it.** Cross-national comparison of latent means is only valid when the same items measure the same construct in the same metric across groups — scalar invariance. This requires explicitly testing the equality of item intercepts across groups. Many published papers compare latent means across countries without reporting this test; results reported in those papers may be artifacts of non-invariance rather than substantive differences.

**Over-interpreting modification indices.** Modification indices in CFA indicate how much model fit would improve if a particular constraint were relaxed. They are frequently used post-hoc to adjust models until fit is acceptable — a practice that capitalizes on chance and produces models that fit the current sample but do not replicate. Modifications should be made only when they are theoretically justifiable, and the modified model should be cross-validated on an independent sample.

**Treating BIC as definitive for class number selection.** BIC is the most commonly used fit statistic for selecting the number of classes in LCA, and lower BIC indicates better fit. But BIC is not definitive: it systematically favors more classes as sample size grows, and the "correct" number of classes is a theoretical question that must be informed by — but cannot be determined by — a fit statistic. Selection should combine BIC, entropy, interpretability, and theoretical coherence.

---

## Publication Norms by Journal Type

**American Sociological Review / American Journal of Sociology:** The flagship journals expect formal model specification, thorough reporting of fit statistics, tables presenting model comparisons (not just the selected model), and explicit discussion of how method selection follows from theoretical commitments. Latent variable models are well-established in these outlets. LCA and SEM are increasingly standard; computational methods are still somewhat contested but accepted when rigorously applied.

**Sociological Science:** Open-access, rapid turnaround, rigorous. Particularly receptive to quantitative and computational methods. Transparency norms (OSF pre-registration, code sharing) are encouraged.

**Poetics:** The natural home for computational and quantitative cultural sociology. Topic models, word embeddings, and network analysis have a strong record here. Methodological rigor is expected but methods are also expected to be interpretable culturally.

**Sociological Theory:** Purely theoretical contributions. Methods papers are appropriate only when they make a theoretical argument, not merely a technical contribution.

**American Journal of Cultural Sociology:** Receptive to qualitative, mixed-methods, and interpretive work. The journal has also published methodological debates (including exchanges on the interview problem).

**Social Forces:** Applied quantitative; a strong venue for LCA studies, Bourdieusian measurement, and moral attitudes research.
