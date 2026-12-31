# STAR Project – Do Small Class Benefits Last?

## Research question

**Do the benefits of small classes in the early grades (K–3) last after students go back to regular classes?**

| # | Sub-question | Role | Notebook |
|---|---|---|---|
| 1 | How big was the small class effect **during** the experiment (K–3)? | Descriptive | 03, 04 |
| 2 | **Does the advantage last after the experiment, through grade 8 – in math and in reading?** | **Primary** – 6 tests, Holm correction | 03, 09 |
| 3 | Is the answer robust to **loss to follow-up**? | Robustness check for 2 (weights, truncation, variance estimators, schools) | 05, 08 |
| 4 | Is there a difference in **high school graduation**? | Secondary – 2 tests, Holm correction | 06 |
| 5 | **Who gains more** from a small class? (interactions) | Secondary – 18 tests, Holm correction | 07 |

Also checked throughout (descriptive): does the teacher aide make a difference?

## Main results

- **Sub-question 2:** yes. Small vs regular is significant after Holm in **all 6 primary tests** (math and reading, grades 6, 7, 8).
  After the experiment the effect is 0.08–0.15 SD, about **half** of the effect during the experiment (0.16–0.27 SD).
- **Sub-question 3:** the result is **robust**. With loss-to-follow-up weights the effects change very little (a bit larger),
  and all 6 tests stay significant – also with bootstrap standard errors.
  The weights are not extreme (smallest $\hat p$ = 7%, largest weight ≈ 14), capping $\hat p$ at 1%, 2%, 5% or 10% changes nothing,
  and all 6 tests stay significant with every variance estimator (model-based, sandwich, cluster by school, bootstrap, bootstrap by school).
  School fixed effects, with or without weights, give the same answer: 6 of 6 significant (largest Holm p = 0.026).
- **Sub-question 4:** small classes graduate 2–5 percentage points more. After Holm, both tests are significant
  **only** with school fixed effects **and** weights (p = 0.024), not in the other versions. A positive trend, not a firm claim.
- **Sub-question 5:** the long-term benefit is larger for **low-income students** (free lunch): in grade 8 reading,
  0.24 SD vs 0.03 SD – the only interaction significant after Holm (1 of 18). It holds with weights and with school fixed effects,
  but not when we add standard errors by school to both (Holm p = 0.10). Suggestive, not a firm claim.
- The teacher aide makes no difference.

## Data

Project STAR (Tennessee, 1985–1989): 11,601 students randomly assigned in K–3 to a small class (13–17),
a regular class (22–25), or a regular class with a teacher aide, and followed through grade 8 and high school.
Source: [Harvard Dataverse, hdl:1902.1/10766](https://dataverse.harvard.edu/dataset.xhtml?persistentId=hdl:1902.1/10766).

## Notebooks

| Notebook | What it does |
|---|---|
| `01_explore_data` | First look: who is in the data, randomization check, class sizes, scores, dropout, switching |
| `02_grade5_drop` | Why grade 5 has so few scores, and whether we can use it |
| `03_class_type_effects` | Effects by grade (math and reading) with 95% CI; Holm correction on the 6 primary tests; school fixed effects |
| `04_anova` | ANOVA in every grade, with visualization (descriptive) |
| `05_loss_to_follow_up` | Weights for students who left, sensitivity of the results, bootstrap by students and by school |
| `06_graduation` | High school graduation by class type, with weights and school fixed effects |
| `07_interactions` | Which students gain more or less from a small class, with weights and school fixed effects |
| `08_weights_and_variance` | Are the weights extreme? Truncation of $\hat p$ (1%, 2%, 5%, 10%), and five variance estimators with weights |
| `09_report_figures` | Table and figures made for the report: background, follow-up by grade, the 6 primary tests in five versions |

## Main decisions

- **Groups** = `first_classtype`: the class type at entry to the study (intention to treat).
- **Outcomes** = `tmathss` (math) and `treadss` (reading), total scaled scores.
- **Grades 4 and 5 are not used** in the main analysis: many scores are missing for technical reasons
  (grade 4: 17 schools did not take part in the new state test; grade 5: records were not matched – see `02_grade5_drop`).
- **Effects are in SD units** (z-scores within each grade), because the test changed after grade 3.
- **Multiple comparisons:** we correct (Holm) only the tests that support a concrete claim –
  the 6 primary tests (small vs regular, math and reading, grades 6, 7, 8), and separately the tests in 06 and 07.
  All other comparisons are descriptive.
- **Loss to follow-up:** inverse probability weights from a logistic regression on information from study entry;
  bootstrap (1,000 resamples, by students and by school) for the standard errors of the primary tests.
  Large weights are **capped, not dropped** ($\hat p$ floor), as a sensitivity check.
- **School:** the school at entry to the study (80 schools), used for school fixed effects (linear regression with a dummy per school)
  and for cluster standard errors.

## Limitations

- The weights only fix dropout that is explained by the variables in the model.
- Only 43% of the students have graduation data.
- Free lunch is a rough measure of family income.

## Setup

1. Clone the repo
2. Create a virtual environment and install: `pip install -r requirements.txt`
3. Download `STAR_Students.sav` and `STAR_Users_Guide.pdf` from Dataverse into `data/raw/`
4. Run the notebooks in order (the bootstraps in `05` and `08` take a few minutes)
