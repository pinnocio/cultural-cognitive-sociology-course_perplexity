# Real Datasets for Cultural and Cognitive Sociology Research: Access, Variables, and R Import Workflows

---

## Introduction

Empirical cultural sociology depends on access to high-quality survey and text data. This guide provides practical information for accessing, importing, and working with ten datasets commonly used in the field. For each dataset, information is provided on coverage, key cultural variables (with actual variable names where stable), access procedures, working R import code, the course modules for which the dataset is most relevant, and representative published studies that have used the dataset for cultural or cognitive sociology.

Students should verify variable names against the current codebook of the specific wave or year they use, as variable names can change across waves. All R code below is illustrative; exact syntax may require minor adjustment depending on the package version and dataset year selected.

---

## 1. General Social Survey (GSS)

### Full Name and Acronym
General Social Survey (GSS). Conducted by NORC at the University of Chicago.

### Coverage
United States. Annual or biennial cross-sections from 1972 to present (biennial since 1994, except 2020 which used a mail-based panel due to COVID-19). N approximately 1,500–4,000 per cross-section; cumulative N exceeds 64,000 respondents across all waves.

### Key Cultural Variables

**Moral and religious attitudes:**
- `postlife` — belief in life after death (1=yes, 2=no, 8=dk)
- `prayer` — frequency of prayer (1=several times a day through 6=never)
- `attend` — frequency of religious attendance (0=never through 8=more than once a week)
- `bible` — attitudes toward the Bible (1=word of God through 3=book of fables)
- `god` — belief in God (1=don't believe through 6=know God exists)
- `relig` — religious preference (1=Protestant, 2=Catholic, 3=Jewish, 4=None, etc.)
- `reliten` — strength of religious affiliation (1=strong through 4=no religion)
- `attend` — church attendance
- `pray` — how often prays
- `abany` — abortion for any reason (1=yes, 2=no) — part of the 6-item abortion battery
- `abdefect`, `abnomore`, `abhlth`, `abrape`, `absingle`, `abpoor` — other abortion items
- `homosex` — attitudes toward same-sex sexual relations (1=not wrong at all through 4=always wrong)
- `premarsx` — attitudes toward premarital sex (1=not wrong at all through 4=always wrong)
- `xmarsex` — extramarital sex attitudes
- `grass` — should marijuana be legal (1=legal, 2=not legal)
- `cappun` — capital punishment (1=favor, 2=oppose)
- `gunlaw` — require police permits for guns (1=favor, 2=oppose)

**Socioeconomic and status variables:**
- `sei10` — socioeconomic index score
- `prestg10` — occupational prestige score
- `educ` — years of education
- `income16` — family income category

**Music and cultural participation (selected years):**
The GSS administered a Music Tastes module in 1993 and 2004 asking about liking/disliking 18 musical genres, enabling omnivore research. Variables follow the pattern `muspref_[genre]`. Consult the 1993 and 2004 codebooks for exact variable names.

Cultural participation variables (selected years): `artmusem` (visited art museum), `concert` (attended classical music concert), `opera` (attended opera).

### Access Procedure

**Option 1 (Recommended): `gssr` R package**

The `gssr` package (Gregory Eirich) provides direct access to the GSS cumulative data file from within R, eliminating the need to register or download files separately.

**Option 2: Direct download**

1. Navigate to https://gss.norc.org/get-the-data/
2. Create a free account (email required)
3. Download the SPSS, Stata, or R data formats from the "Download the Data" page
4. Versions include cross-sectional cumulative file and panel supplements

### R Import Code

```r
# Option 1: gssr package (recommended for beginners)
install.packages("gssr")
library(gssr)

# Load the cumulative GSS data
data("gss_all")  # loads all waves into memory (~60k rows)

# Filter to a specific year
gss_2018 <- gss_all |> filter(year == 2018)

# Select key cultural variables
gss_moral <- gss_all |>
  filter(year >= 2000) |>
  select(year, id, attend, pray, bible, god, postlife,
         homosex, premarsx, abany, abdefect, abnomore,
         abhlth, abrape, absingle, abpoor,
         educ, income16, sei10, prestg10, race, sex, age)

# Check variable distributions
library(skimr)
skim(gss_moral)

# For the 1993 music module specifically:
gss_1993 <- gss_all |>
  filter(year == 1993) |>
  select(starts_with("mus"), sei10, educ, prestg10)

# Option 2: Reading downloaded SPSS file
library(haven)
gss <- read_sav("path/to/GSS7222_R3.sav")
gss_clean <- gss |>
  haven::zap_labels() |>
  mutate(across(where(is.numeric), ~na_if(., 0)))  # adjust as needed
```

### Relevant Course Modules
Weeks 1, 3–4 (cultural capital, distinction), Week 6 (data exploration lab), Week 7 (dual-process — moral attitudes), Week 9 (moral foundations), Week 12 (panel data — GSS 2006–2010–2014 panels available).

### Representative Published Studies

Vaisey, S., & Lizardo, O. (2010). "Can cultural worldviews influence network composition?" *Social Forces* 88(4):1595–1618. Uses GSS data to examine whether moral culture (measured via the abortion battery and attitudes toward homosexuality) predicts the composition of personal social networks.

Kiley, K., & Vaisey, S. (2020). "Measuring stability and change in personal culture using panel data." *ASR* 85(3):477–506. Uses GSS panel data (2006–2008–2010) to distinguish stable cultural dispositions from active updating over time.

Boutyline, A., & Vaisey, S. (2017). "Belief network analysis." *AJS* 122(5):1371–1447. Constructs belief networks from GSS political and moral attitude items.

---

## 2. European Social Survey (ESS)

### Full Name and Acronym
European Social Survey (ESS). A biennial cross-national survey covering Europe, coordinated by NatCen Social Research (UK).

### Coverage
30+ European countries. Rounds 1–11 (2002–2022/23). N approximately 1,500–2,000 per country per round; cumulative N across all rounds and countries exceeds 500,000 respondents.

### Key Cultural Variables

**Round-invariant core items:**
- `rlgblg` — belonging to a religion (1=yes, 2=no)
- `rlgdnm` — denomination
- `rlgatnd` — how often attend religious services (1=every day through 7=never)
- `rlgdgr` — how religious are you (0=not at all through 10=very religious)
- `pray` — how often do you pray (1=every day through 7=never)
- `rlgblge` — ever belonged to religion
- Trust items: `ppltrst`, `pplfair`, `pplhlp`
- Political attitudes: `lrscale` (left-right self-placement 0–10)
- Welfare state attitudes: `gvslvue`, `gvslvol`
- Schwartz Human Values (21 items, included in all rounds): `ipcrtiv`, `imprich`, `ipeqopt`, `ipshabt`, `impsafe`, `impdiff`, `ipfrule`, `ipudrst`, `ipmodst`, `ipgdtim`, `impfree`, `iphlppl`, `ipsuces`, `ipstrgv`, `ipadvnt`, `ipbhprp`, `iprspot`, `iplylfr`, `impenv`, `imptrad`, `impfun`
- Immigration attitudes: `imueclt`, `imwbcnt`, `imwbcrm`

**Round 5 (2010) — Cultural Participation Module:**
- `wrtatnd` — attended a live performance (writing, poetry)
- `clsprfm` — attended classical music performance
- `poprock` — attended pop/rock concert
- `artexhb` — visited art exhibition
- `bookreed` — read books in last 12 months
- `cntrbcs` — contributed to cultural organizations
- The full cultural engagement battery enables Bourdieusian analysis of cultural participation and omnivore consumption.

### Access Procedure

**Option 1 (Recommended): `essurvey` R package**

```r
install.packages("essurvey")
library(essurvey)
# Must register at https://www.europeansocialsurvey.org/user/register
# Set your registered email:
set_email("your.email@university.edu")
```

**Option 2: Direct download**
1. Register at https://www.europeansocialsurvey.org/user/register (free)
2. Navigate to Data → ESS Round [n] → Download
3. Available in SPSS, Stata, and SAS formats; CSV also available from Round 7 onward
4. Each round has a separate download file; integrated multi-round files are also available

### R Import Code

```r
library(essurvey)
library(tidyverse)

# Set registered email
set_email("your.email@example.com")

# Import Round 5 (cultural participation module)
ess5 <- import_rounds(5)

# Import specific countries from Round 8
ess8_de_fr <- import_country(country = c("Germany", "France"), rounds = 8)

# Import multiple rounds for a country
ess_uk <- import_country("United Kingdom", rounds = 1:10)

# Schwartz values: standard items are ipeqopt, ipcrtiv, imprich, etc.
schwartz_vars <- c("ipcrtiv", "imprich", "ipeqopt", "ipshabt", "impsafe",
                   "impdiff", "ipfrule", "ipudrst", "ipmodst", "ipgdtim",
                   "impfree", "iphlppl", "ipsuces", "ipstrgv", "ipadvnt",
                   "ipbhprp", "iprspot", "iplylfr", "impenv", "imptrad", "impfun")

ess_values <- ess5 |>
  select(cntry, idno, all_of(schwartz_vars), rlgblg, rlgatnd, lrscale, eduyrs)

# Cultural participation (Round 5):
cultural_vars <- c("wrtatnd", "clsprfm", "poprock", "artexhb", "bookreed")
ess5_culture <- ess5 |>
  select(cntry, idno, all_of(cultural_vars), eduyrs, eisced, hinctnt)

# Recode: ESS uses 6="Not applicable", 7="Refusal", 8="Don't know", 9="No answer"
ess_values <- ess_values |>
  mutate(across(all_of(schwartz_vars), ~na_if(., 6))) |>
  mutate(across(all_of(schwartz_vars), ~na_if(., 7))) |>
  mutate(across(all_of(schwartz_vars), ~na_if(., 8)))
```

### Relevant Course Modules
Week 5 (measurement invariance across countries), Week 6 (MCA lab), Week 9 (moral and values analysis — Schwartz values), Week 13 (computational/cross-national comparison).

### Representative Published Studies

Savage, M., et al. (2013). "A new model of social class?" *Sociology* 47(2):219–250. Uses ESS data in combination with the BBC survey to map the class structure of contemporary Britain using LCA.

Vaisey, S., & Lizardo, O. (2010). "Can cultural worldviews influence network composition?" *Social Forces* 88(4):1595–1618. Uses comparative European data to assess cultural worldview effects.

---

## 3. World Values Survey (WVS)

### Full Name and Acronym
World Values Survey (WVS). Conducted by the World Values Survey Association, headquartered at the Institute for Comparative Survey Research in Vienna.

### Coverage
80–100 countries globally. Waves 1–7 (1981–2022). N approximately 1,000–3,500 per country per wave. The Integrated Values Survey (IVS) merges WVS with European Values Study (EVS) for a larger European subsample.

### Key Cultural Variables

**Schwartz Portrait Values Questionnaire (Wave 7 — 21 items using PVQ-21):**
Items prefixed `Q1`–`Q21` in Wave 7; labeled with value descriptors (power, achievement, hedonism, stimulation, self-direction, universalism, benevolence, tradition, conformity, security).

**Inglehart postmaterialism scale:**
Wave 1–6: `y001` (4-item battery selecting top 2 priorities from: maintaining order, giving people more say, fighting rising prices, protecting freedom of speech)
Wave 7: Reconstructed from priority items.

**Religious items:**
- `q6` — how important is religion in your life (1=very important through 4=not at all)
- `q171` — how often attend religious services (1=more than once a week through 8=never)
- `q164` — are you a religious person (1=religious, 2=not religious, 3=atheist)
- `q6a` — believe in God (yes/no)
- `q175` — what is your religious denomination

**Trust and social capital:**
- `q57`–`q63` — institutional trust battery
- `q58` — most people can be trusted (1=yes, 2=no)

**Cultural attitudes:**
- `q118` — justifiability of homosexuality (1–10)
- `q119` — justifiability of prostitution
- `q106` — justifiability of abortion
- `q182` — justifiability of divorce
- `q182` through `q195` — values/justifiability battery

### Access Procedure

1. Navigate to https://www.worldvaluessurvey.org/WVSContents.jsp
2. Create a free account (academic institutional affiliation requested but not required)
3. Select "Wave 7 Data (2017–2022)" or integrated file
4. Download in SPSS, Stata, R, or Excel format
5. No cost; terms of use agreement required

### R Import Code

```r
library(haven)
library(tidyverse)

# Read WVS Wave 7 SPSS file (after download)
wvs7 <- read_sav("WVS_Cross-National_Wave_7_spss_v5_0.sav")

# Strip value labels for numeric analysis
wvs7_num <- wvs7 |> haven::zap_labels()

# Recode common missing values (-1 = Don't know, -2 = No answer, -4 = Not asked, -5 = Missing)
wvs7_clean <- wvs7_num |>
  mutate(across(where(is.numeric), ~ifelse(. < 0, NA_real_, .)))

# Select Schwartz values items (Wave 7 — Q1-Q21)
schwartz_items <- paste0("Q", 1:21)
wvs_schwartz <- wvs7_clean |>
  select(B_COUNTRY_ALPHA, A_YEAR, all_of(schwartz_items))

# Postmaterialism scale (reconstructed from priority items in Wave 7)
# Q155/Q156 in Wave 7: first and second priority from battery
# See WVS codebook for exact reconstruction

# Religion variables
wvs_religion <- wvs7_clean |>
  select(B_COUNTRY_ALPHA, Q6, Q171, Q164, Q175, Q57:Q63)

# EFA on Schwartz values within a country
library(psych)
germany <- wvs_schwartz |> filter(B_COUNTRY_ALPHA == "DEU")
fa_result <- fa(germany[, schwartz_items], nfactors = 4, rotate = "oblimin",
                fm = "ml", na.action = na.exclude)
print(fa_result$loadings, cutoff = 0.3)
```

### Relevant Course Modules
Week 3 (Bourdieu, cross-national capital), Week 5 (measurement invariance), Week 9 (values and moral foundations), Week 13 (computational cross-national).

### Representative Published Studies

Inglehart, R. F. (1997). *Modernization and Postmodernization.* Princeton University Press. Uses WVS to construct and validate the Materialist/Postmaterialist values index.

Haidt, J., & Graham, J. (2007). "When morality opposes justice." *Social Justice Research* 20(1):98–116. Draws on cross-cultural values data for the moral foundations framework.

---

## 4. ISSP (International Social Survey Programme)

### Full Name and Acronym
International Social Survey Programme (ISSP). A consortium of national survey organizations currently comprising 40+ member countries.

### Coverage
40–45 countries. Annual topical modules since 1985. The ISSP coordinates rotating topical modules on a fixed schedule; each module is fielded approximately every 8–10 years.

### Key Cultural Modules

**Religion modules:** 1991 (Religion I), 1998 (Religion II), 2008 (Religion III), 2018 (Religion IV)
- Variables (2008, prefix `V`): `V6` church attendance, `V7` prayer, `V14` Bible is the word of God, `V24` believe in God, `V25` life after death, `V30` religious vs. scientific worldview
- The four-wave religion module enables longitudinal comparison across countries

**Social Inequality modules:** 1987, 1992, 1999, 2009, 2019
- `v4`–`v26` perceptions of inequality, legitimacy of income differences, class identification

**National Identity modules:** 1995, 2003, 2013
- Boundary drawing, national pride, immigration attitudes, citizenship criteria

### Access Procedure

1. Navigate to https://www.gesis.org/issp/home (GESIS Data Archive)
2. Register for a free GESIS account
3. Search for "ISSP [year] [module name]"
4. Download data in SPSS, Stata, or SAS format (free for academic use)
5. The "ISSP cumulative file" integrates all waves of a single module across years

### R Import Code

```r
library(haven)
library(tidyverse)

# Read ISSP Religion 2008 (after downloading from GESIS)
issp_rel <- read_sav("ZA4950_v2-0-0.sav")

# Common recode: ISSP uses 8=DK, 9=NA, 0=NAP
issp_clean <- issp_rel |>
  haven::zap_labels() |>
  mutate(across(where(is.numeric), ~ifelse(. %in% c(0, 8, 9, 98, 99), NA_real_, .)))

# Country variable: V3 or COUNTRY depending on version
# Recode country variable to ISO codes using the GESIS codebook

# Religion module key variables (2008):
rel_vars <- c("V6", "V7", "V14", "V24", "V25", "V30", "V38", "V39")
issp_religion <- issp_clean |>
  select(COUNTRY, SEX, AGE, EDUCYRS, all_of(rel_vars))

# LCA on religious beliefs
library(poLCA)
# Dichotomize items for LCA
issp_binary <- issp_religion |>
  mutate(
    attend_hi = as.integer(V6 <= 3),        # weekly or more
    pray_hi   = as.integer(V7 <= 3),        # daily or several times
    bible_lit = as.integer(V14 == 1),        # literal interpretation
    god_yes   = as.integer(V24 %in% 1:2),   # definitely/probably yes
    afterlife = as.integer(V25 %in% 1:2)
  ) |>
  select(attend_hi, pray_hi, bible_lit, god_yes, afterlife) |>
  drop_na()

# Run LCA for 2 through 4 classes
f <- cbind(attend_hi, pray_hi, bible_lit, god_yes, afterlife) ~ 1
lca2 <- poLCA(f, data = issp_binary, nclass = 2, nrep = 10, maxiter = 3000)
lca3 <- poLCA(f, data = issp_binary, nclass = 3, nrep = 10, maxiter = 3000)
lca4 <- poLCA(f, data = issp_binary, nclass = 4, nrep = 10, maxiter = 3000)

# Compare BIC
data.frame(classes = 2:4, BIC = c(lca2$bic, lca3$bic, lca4$bic))
```

### Relevant Course Modules
Week 7 (dual-process and religious culture), Week 9 (moral culture), Week 10 (measurement and comparison).

### Representative Published Studies

Smith, C. (2022). "Beyond the God Gap: Toward a cognitive sociology of religion." *Social Forces* 101(1):1–27. Uses cross-national religion survey data analogous to ISSP modules to classify religious orientations.

Norris, P., & Inglehart, R. F. (2004). *Sacred and Secular: Religion and Politics Worldwide.* Cambridge University Press. Cross-national analysis using ISSP and WVS religion data.

---

## 5. ANES (American National Election Studies)

### Full Name and Acronym
American National Election Studies (ANES). Conducted by University of Michigan and Stanford University, funded by NSF.

### Coverage
United States. Cross-sectional surveys fielded in every national election year since 1948. Panel studies: 1992–1997 (3-wave), 2000–2004 (2-wave), 2008–2009 (2-wave). N approximately 2,000–4,000 per cross-section; panel samples 1,000–2,500.

### Key Cultural Variables

**Moral and political values:**
- `egal1`–`egal4` — egalitarianism scale
- `authoritarianism` (four child-rearing items: `authoritarianism_1`–`authoritarianism_4`): Ask which quality is more important in a child (obedience vs. self-reliance; religious vs. independent; respectful vs. curious; well-behaved vs. considerate). These four items are the standard operationalization of authoritarian dispositions.
- `tradlife` — traditional family values scale
- `moralrel` — importance of morality to political decisions
- `relig` — religious affiliation; `attend` — church attendance
- `pid7` — party identification (7-point)
- `libcon7` — liberal-conservative self-identification (7-point)

**Symbolic racism / racial resentment (4-item battery):**
- `resent1` through `resent4` — racial resentment scale items

**Feminist consciousness:**
- `women1`–`women4` — feminist consciousness scale

### Access Procedure

1. Navigate to https://electionstudies.org/data-tools/anes-guide/
2. Register for a free account
3. Select the desired study (time series, panel, or pilot)
4. Download in SPSS, Stata, SAS, or CSV format
5. Cumulative time series file (1948–2020) available for longitudinal analysis

### R Import Code

```r
library(haven)
library(tidyverse)

# Read ANES 2020 Time Series (after download)
anes2020 <- read_sav("anes_timeseries_2020_spss_20210324.sav")

# Strip labels and recode system missing
anes_clean <- anes2020 |>
  haven::zap_labels() |>
  mutate(across(where(is.numeric), ~ifelse(. < 0, NA_real_, .)))

# Authoritarianism battery (4 child-rearing items)
auth_items <- c("V201114", "V201115", "V201116", "V201117")  # verify in codebook
anes_auth <- anes_clean |>
  select(V200001, all_of(auth_items), V201200, V201201)  # ID + items + pid

# Racial resentment scale
resentment_items <- c("V202300", "V202301", "V202302", "V202303")

# LCA on moral/political attitudes
library(poLCA)
anes_moral <- anes_clean |>
  select(all_of(auth_items), all_of(resentment_items)) |>
  drop_na()
```

### Relevant Course Modules
Week 9 (moral culture — political morality), Week 11 (belief network analysis — political attitude structure), Week 12 (panel data methods).

### Representative Published Studies

Baldassarri, D., & Goldberg, A. (2014). "Neither ideologues nor agnostics." *AJS* 120(1):45–95. Uses ANES and GSS data to analyze the structure of political and moral attitudes.

Boutyline, A., & Vaisey, S. (2017). "Belief network analysis." *AJS* 122(5):1371–1447. Applies BNA to ANES attitude batteries.

---

## 6. Pew Research Center Datasets

### Full Name and Acronym
Pew Research Center — Global Attitudes Survey (GAS) and Religious Landscape Study (RLS). Conducted by Pew Research Center, Washington, D.C.

### Coverage

**Global Attitudes Survey:** 40–45 countries. Approximately annual since 2002. N approximately 1,000 per country per wave.

**Religious Landscape Study (RLS):** United States only. Waves: 2007 (N ≈ 35,000), 2014 (N ≈ 35,000). Extremely large N enables fine-grained religious subgroup analysis.

### Key Cultural Variables

**RLS (2014) Key Variables:**
- `reltrad` — religious tradition (Evangelical Protestant, Mainline Protestant, Catholic, Mormon, Orthodox, Jehovah's Witness, Jewish, Muslim, Buddhist, Hindu, unaffiliated, etc.)
- `attend` — church attendance frequency
- `pray` — prayer frequency
- `belief` — belief in God (absolutely certain, fairly certain, etc.)
- `afterlife` — believe in heaven, hell, afterlife
- `imprel` — importance of religion in your life
- `scripture` — how to interpret scripture
- `evolution` — human evolution (naturalistic vs. creationist)
- `hworship` — has ever attended a worship service of another religion

**Global Attitudes Survey:**
- Immigration attitudes, trust in government, views on democracy, religious observance, views of other religions

### Access Procedure

1. Navigate to https://www.pewresearch.org/our-methods/u-s-surveys/read-our-data/
2. Select "Datasets" in the menu
3. Browse by year and topic
4. Fill in the access form; data released 12 months after publication (free for academic use)
5. Files available in SPSS format

### R Import Code

```r
library(haven)
library(tidyverse)

# Read RLS 2014 (after download from Pew website)
rls2014 <- read_sav("religious-landscape-survey-2014.sav")

rls_clean <- rls2014 |>
  haven::zap_labels() |>
  mutate(across(where(is.numeric), ~ifelse(. %in% c(8, 9, 98, 99), NA_real_, .)))

# Religious type variables
rls_core <- rls_clean |>
  select(reltrad, attend, pray, belief, afterlife, imprel, 
         scripture, evolution, qage, sex, educ, racethn, income)

# LCA on religious beliefs and practices
library(poLCA)
# Binary/ordinal indicators
rls_lca <- rls_core |>
  mutate(
    attend_reg = as.integer(attend <= 3),      # weekly+
    pray_daily = as.integer(pray <= 2),         # daily
    certain_god = as.integer(belief == 1),      # absolutely certain
    believe_heaven = as.integer(afterlife == 1),
    literal_bible = as.integer(scripture == 1)
  ) |>
  select(attend_reg, pray_daily, certain_god, believe_heaven, literal_bible) |>
  drop_na()

f <- cbind(attend_reg, pray_daily, certain_god, believe_heaven, literal_bible) ~ 1
for(k in 2:5) {
  m <- poLCA(f, data = rls_lca, nclass = k, nrep = 10, verbose = FALSE)
  cat("k =", k, "| BIC =", m$bic, "| Entropy =", 
      round(-sum(m$posterior * log(m$posterior + 1e-10)) / (nrow(rls_lca) * log(k)), 3), "\n")
}
```

### Relevant Course Modules
Week 7 (dual-process and religious culture), Week 9 (moral foundations and religious morality), Week 14 (Smith 2022 reading).

### Representative Published Studies

Smith, C. (2022). "Beyond the God Gap." *Social Forces* 101(1):1–27. Uses data consistent with Pew RLS to construct a cognitive typology of religious Americans.

---

## 7. Understanding Society / UKHLS

### Full Name and Acronym
Understanding Society: the UK Household Longitudinal Study (UKHLS). Conducted by the Institute for Social and Economic Research (ISER), University of Essex.

### Coverage
United Kingdom. Annual longitudinal panel with refreshment samples. Wave 1: 2009–2011. Ongoing annual waves. N approximately 40,000 households (~100,000 individuals) at baseline; largest household panel survey in the world. Also includes an ethnic minority booster sample.

### Key Cultural Variables

**Cultural engagement (selected waves):**
- `a_art1`–`a_art6` — cultural participation items (attending concerts, museums, theatre, cinema, sport events, libraries) — prefix varies by wave
- `a_sclfrty` — social activities: whether respondent engaged in various social/cultural activities in past month
- `a_readbook` — whether respondent read books
- `a_volunty` — volunteering

**Values and attitudes (consistent across waves):**
- `a_vote6` — party affiliation
- `a_sclfsat1`–`a_sclfsat7` — life satisfaction domains
- `a_lkmove` — willingness to move for work
- `a_scopngbr` — neighborhood attachment

**Religion:**
- `a_oprlg2` — religious affiliation
- `a_rlgdg` — how important is religion

**Class indicators:**
- `a_jbisco08` — ISCO-08 occupation code
- `a_jbnssec8` — NS-SEC 8 class scheme
- `a_hiqual` — highest qualification

### Access Procedure

1. Navigate to https://www.understandingsociety.ac.uk/documentation/access-data
2. Register with the UK Data Service (UKDS): https://ukdataservice.ac.uk/
3. Register at https://ukdataservice.ac.uk/find-data/access-conditions/
4. Search the UKDS catalogue for "Understanding Society" (Study Number: 6614)
5. Apply for access (approved within 2–5 business days for academic researchers)
6. Download in SPSS, Stata, or tab-delimited format
7. Data organized by wave and person/household level files

### R Import Code

```r
library(haven)
library(tidyverse)

# Understanding Society data: multi-file structure
# Each wave has separate person-level and household-level files
# Files follow the convention: [wave_letter]_indresp.sav

wave_a <- read_sav("UKDA-6614-spss/spss/spss25/ukhls/a_indresp.sav")
wave_b <- read_sav("UKDA-6614-spss/spss/spss25/ukhls/b_indresp.sav")

# All variables in wave a begin with "a_"
wave_a_clean <- wave_a |>
  haven::zap_labels() |>
  mutate(across(where(is.numeric), ~ifelse(. < 0, NA_real_, .)))

# Cultural participation variables (adjust names per wave documentation)
culture_vars <- wave_a_clean |>
  select(pidp, a_jbisco08, a_jbnssec8, a_hiqual, 
         starts_with("a_art"), starts_with("a_sclf"))

# Merge waves for longitudinal analysis
panel_ab <- wave_a_clean |>
  select(pidp, a_jbnssec8, a_hiqual) |>
  left_join(
    wave_b |> haven::zap_labels() |>
      select(pidp, b_jbnssec8, b_hiqual),
    by = "pidp"
  )
```

### Relevant Course Modules
Week 4 (Bourdieusian analysis — cultural capital and class), Week 12 (panel methods), Week 6 (MCA and LCA on cultural participation).

### Representative Published Studies

Chan, T. W., & Goldthorpe, J. H. (2007). "Social stratification and cultural consumption: Music in England." *European Sociological Review* 23(1):1–19. Uses UKHLS predecessor data to test omnivore thesis in England.

Savage, M., et al. (2013). "A new model of social class?" *Sociology* 47(2):219–250. Uses UKHLS cultural engagement data in combination with the BBC Great British Class Survey.

---

## 8. Survey of Public Participation in the Arts (SPPA)

### Full Name and Acronym
Survey of Public Participation in the Arts (SPPA). Conducted by the National Endowment for the Arts (NEA), fielded as a supplement to the Current Population Survey (CPS).

### Coverage
United States only. Waves: 1982, 1985, 1992, 1997, 2002, 2008, 2012, 2017. N approximately 12,000–17,000 per wave. The SPPA is the dataset used in Peterson and Kern's (1996) original omnivore thesis paper.

### Key Cultural Variables

**Attendance at live performances:**
- `ATTCLX` — classical music concert attendance (yes/no, frequency)
- `ATTOPRA` — opera attendance
- `ATTPLYA` — musical play attendance
- `ATTPLYNB` — non-musical play attendance
- `ATTJAZ` — jazz concert attendance
- `ATTBAL` — ballet attendance
- `ATTART` — art museum/gallery visit
- `ATTLIT` — literature reading events

**Personal participation in arts:**
- `PERMUSIC` — plays musical instrument
- `PERVISART` — creates visual art
- `PERWRITE` — creative writing

**Media consumption:**
- `CLASSMEDIA` — classical music on radio/TV
- `JAZZMED` — jazz on radio/TV
- Music genre preferences (1992 and 2002 waves especially)

### Access Procedure

1. Navigate to https://www.arts.gov/impact/research/arts-data-profile-series
2. Click "SPPA Data" or search for SPPA at https://www.icpsr.umich.edu/ (ICPSR Study 36864 for 2012; other years have separate ICPSR study numbers)
3. ICPSR registration (free for academic institutions) required
4. Download available in SPSS, Stata, SAS, R, or ASCII formats
5. The NEA also provides a data analysis tool at https://www.arts.gov/sppa

### R Import Code

```r
library(haven)
library(tidyverse)

# Read SPPA 2012 (ICPSR Study 36864)
sppa2012 <- read_sav("ICPSR_36864/DS0001/36864-0001-Data.sav")

sppa_clean <- sppa2012 |>
  haven::zap_labels() |>
  mutate(across(where(is.numeric), ~ifelse(. %in% c(-1, -2, -3, 8, 9), NA_real_, .)))

# Key participation variables
sppa_culture <- sppa_clean |>
  select(CASEID, ATTCLX, ATTOPRA, ATTJAZ, ATTPLYA, ATTPLYNB, 
         ATTBAL, ATTART, ATTLIT, AGE, SEX, EDUC, INCOME)

# Recode attendance to binary for LCA
sppa_binary <- sppa_culture |>
  mutate(
    classical = as.integer(ATTCLX > 0),
    opera     = as.integer(ATTOPRA > 0),
    jazz      = as.integer(ATTJAZ > 0),
    theatre   = as.integer(ATTPLYNB > 0),
    ballet    = as.integer(ATTBAL > 0),
    museum    = as.integer(ATTART > 0)
  ) |>
  select(classical, opera, jazz, theatre, ballet, museum) |>
  drop_na()

# LCA to identify omnivore/univore patterns
library(poLCA)
f <- cbind(classical, opera, jazz, theatre, ballet, museum) ~ 1
lca3_sppa <- poLCA(f, data = sppa_binary, nclass = 3, nrep = 15, 
                   maxiter = 5000, verbose = TRUE)
```

### Relevant Course Modules
Week 4 (Peterson & Kern reading), Week 7 (LCA lab — omnivore analysis), Week 6 (data exploration assignment).

### Representative Published Studies

Peterson, R. A., & Kern, R. M. (1996). "Changing highbrow taste: From snob to omnivore." *ASR* 61(5):900–907. The original omnivore paper using 1982 and 1992 SPPA data.

Peterson, R. A. (2005). "Problems in comparative research: The example of omnivorousness." *Poetics* 33(5–6):257–282. Uses SPPA to refine the omnivore concept and address methodological critiques.

---

## 9. Google Books Ngrams

### Full Name and Acronym
Google Books Ngram Corpus. Maintained by Google, derived from the Google Books digitization project.

### Coverage
Books published in multiple languages (English, French, German, Spanish, Chinese, Russian, Hebrew) from approximately 1500 to 2019. The 2012 corpus contains approximately 5 million books (~5% of all books ever published). The 2019 corpus (Ngram Viewer v3) expands coverage.

### Key Cultural Variables

Ngrams are word or phrase frequency counts normalized by total words published in each year, not traditional survey variables. Cultural sociology applications typically treat the frequency of particular terms, concepts, or word combinations as indicators of cultural salience over time.

The `ngramr` R package provides a programmatic interface to the Google Ngram Viewer API, enabling queries without downloading the raw corpus files (which are very large). Key variables from analysis:
- `ngram` — the queried word or phrase
- `year` — year of publication
- `frequency` — proportion of all tokens in the corpus that are this ngram
- `corpus` — language/corpus identifier (English, American English, British English, etc.)

### Access Procedure

**Option 1 (Recommended): `ngramr` package in R**
No registration required. The package queries the Google Ngram Viewer API.

**Option 2: Direct corpus download**
Raw corpus files available at http://storage.googleapis.com/books/ngrams/books/datasetsv3.html. Files are in gzip-compressed tab-separated format, very large (hundreds of GB for unigrams). Not recommended for course use.

### R Import Code

```r
install.packages("ngramr")
library(ngramr)
library(tidyverse)
library(ggplot2)

# Query a single ngram
culture_trend <- ngram("culture", 
                        corpus = "en-2019",
                        year_start = 1850, 
                        year_end = 2019,
                        smoothing = 5)

# Query multiple ngrams for comparison
values_query <- ngram(c("moral values", "cultural capital", "social capital", 
                         "habitus", "symbolic boundary"),
                      corpus = "en-2019",
                      year_start = 1950,
                      year_end = 2019,
                      smoothing = 3)

# Visualize
ggplot(values_query, aes(x = Year, y = Frequency, color = Phrase)) +
  geom_line() +
  scale_y_continuous(labels = scales::percent_format(accuracy = 0.0001)) +
  labs(title = "Ngram frequencies, 1950–2019",
       x = "Year", y = "Frequency (% of all words)") +
  theme_minimal()

# Cross-linguistic comparison (American vs. British English)
dignity_comparison <- ngram("dignity",
                             corpus = c("en-US-2019", "en-GB-2019"),
                             year_start = 1900,
                             year_end = 2019,
                             smoothing = 5)
```

### Relevant Course Modules
Week 13 (computational culture — word embeddings and text), Week 14 (text as cultural data).

### Representative Published Studies

Kozlowski, A. C., Taddy, M., & Evans, J. A. (2019). "The geometry of culture." *ASR* 84(5):905–949. Uses word embedding models trained on Google Books to map the meanings of class over time.

DiMaggio, P., Nag, M., & Blei, D. (2013). "Exploiting affinities between topic modeling and the sociological perspective on culture." *Poetics* 41(6):570–606. Uses newspaper text corpus; methodologically relevant.

---

## 10. Moral Foundations Questionnaire (MFQ)

### Full Name and Acronym
Moral Foundations Questionnaire (MFQ). Developed by Jonathan Haidt, Jesse Graham, and colleagues. Public data available at moralfoundations.org.

### Coverage
Online convenience sample, primarily English-speaking. Data collected continuously since approximately 2008 through YourMorals.org. N exceeds 300,000 respondents (as of most recent data releases). Not a probability sample; demographic and selection biases should be carefully considered.

### Key Cultural Variables

**MFQ-30 (30-item version):**
Six foundations × 5 items each:
- `Care/Harm` items: harm, care, hurt, cruel, suffering (items Q1–Q5 or with `care_` prefix)
- `Fairness/Reciprocity` items: fair, reciprocity, equal, cheated, justice
- `Loyalty/Betrayal` items: loyal, betray, team, traitor, group
- `Authority/Subversion` items: obey, authority, traditional, chaos, rebel
- `Purity/Sanctity` items: pure, disgusting, body, sacred, degrading
- `Liberty/Oppression` items (MFQ-6): added later; items `liberty_` or `Q31`–`Q36`

**MFQ-20 (20-item short form):**
Two items per foundation from the relevance and judgment sub-scales.

**Demographic variables in public data:**
- `age`, `gender`, `education`, `political_party`, `political_ideology` (self-report)
- `country` (self-reported national origin)

### Access Procedure

1. Navigate to https://moralfoundations.org/questionnaires/
2. Public dataset available for download from the link provided on the Questionnaires page (no registration required)
3. Data are available in comma-separated value (CSV) format
4. The full dataset including all YourMorals.org items is available by contacting the MFQ team

### R Import Code

```r
library(tidyverse)
library(psych)
library(poLCA)

# Read public MFQ data (CSV from moralfoundations.org)
mfq <- read_csv("MFQ_public_data.csv")

# Standard variable names in public release (verify against current codebook)
# Relevance subscale: items ending in "_r" (or numbered 1-15 in some releases)
# Judgment subscale: items ending in "_j" (or numbered 16-30)

# MFQ foundations (typical naming convention):
harm_items    <- c("harm_r", "care_r", "hurt_r", "cruel_r", "suffer_r")
fair_items    <- c("fair_r", "recip_r", "equal_r", "cheat_r", "just_r")
loyal_items   <- c("loyal_r", "betray_r", "team_r", "trai_r", "band_r")
auth_items    <- c("obey_r", "auth_r", "trad_r", "chaos_r", "reb_r")
purity_items  <- c("pure_r", "disg_r", "body_r", "sacr_r", "deg_r")

all_mfq <- c(harm_items, fair_items, loyal_items, auth_items, purity_items)

# Compute foundation scores (mean of 6 items for each foundation)
mfq_scores <- mfq |>
  rowwise() |>
  mutate(
    harm_score   = mean(c_across(all_of(harm_items)), na.rm = TRUE),
    fair_score   = mean(c_across(all_of(fair_items)), na.rm = TRUE),
    loyal_score  = mean(c_across(all_of(loyal_items)), na.rm = TRUE),
    auth_score   = mean(c_across(all_of(auth_items)), na.rm = TRUE),
    purity_score = mean(c_across(all_of(purity_items)), na.rm = TRUE)
  ) |>
  ungroup()

# EFA on raw items
mfq_items <- mfq |> select(all_of(all_mfq)) |> drop_na()
fa_result <- fa(mfq_items, nfactors = 5, rotate = "oblimin", fm = "ml")
print(fa_result$loadings, cutoff = 0.3)
fa.diagram(fa_result)

# LCA on dichotomized MFQ items (high vs. low for each item)
# Dichotomize at the midpoint (items typically scored 0-5)
mfq_binary <- mfq |>
  select(all_of(all_mfq)) |>
  mutate(across(everything(), ~as.integer(. >= 3))) |>
  drop_na()

# Run LCA
f_mfq <- as.formula(
  paste("cbind(", paste(all_mfq, collapse = ","), ") ~ 1")
)
for(k in 2:5) {
  m <- poLCA(f_mfq, data = mfq_binary, nclass = k, nrep = 10, verbose = FALSE)
  cat("k =", k, "| BIC =", round(m$bic, 1), "\n")
}
```

### Relevant Course Modules
Week 9 (moral foundations — primary dataset), Week 3 (Assignment 1 — moral schema as exemplar construct), Week 10 (LCA lab — moral types).

### Representative Published Studies

Graham, J., Haidt, J., Koleva, S., Motyl, M., Iyer, R., Wojcik, S. P., & Ditto, P. H. (2011). "Mapping the moral domain." *JPSP* 101(2):366–385. The primary validation study of the MFQ using public YourMorals.org data.

Vaisey, S., & Miles, A. (2014). "Tools from moral psychology for measuring personal moral culture." *Theory and Society* 43(3–4):311–332. Demonstrates LCA analysis of MFQ items to recover moral types in sociological data.

Homan, P., Valentino, L., & Weed, E. (2017). "Being and becoming poor: How cultural schemas shape beliefs about poverty." *Social Forces* 95(3):1023–1048. Uses moral culture measures (drawn from the MFQ tradition) to analyze poverty attribution schemas.
