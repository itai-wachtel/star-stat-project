# STAR Project – Do Small Class Benefits Last?

## Research question

**Do the benefits of small classes in the early grades (K–3) last after students go back to regular classes?**

| # | Sub-question | Role | Notebook |
|---|---|---|---|
| 1 | How big was the small class effect on math **during** the experiment (K–3)? | Descriptive | 03, 04 |
| 2 | **Does the math advantage last after the experiment, through grade 8?** | **Primary** – corrected for multiple comparisons (Holm) | 03 |
| 3 | Is the answer robust to **loss to follow-up**? | Robustness check for 2 | 05 |
| 4 | Do we see the same pattern in **reading**? | Secondary | 03 |
| 5 | Is there a difference in **high school graduation**? | Secondary (later) | – |

Also checked throughout (descriptive): does the teacher aide make a difference?

## Data

Project STAR (Tennessee, 1985–1989): 11,601 students randomly assigned in K–3 to a small class (13–17),
a regular class (22–25), or a regular class with a teacher aide, and followed through grade 8.
Source: [Harvard Dataverse, hdl:1902.1/10766](https://dataverse.harvard.edu/dataset.xhtml?persistentId=hdl:1902.1/10766).

## Notebooks

| Notebook | What it does |
|---|---|
| `01_explore_data` | First look: who is in the data, randomization check, class sizes, scores, dropout, switching |
| `02_grade5_drop` | Why grade 5 has so few scores, and whether we can use it |
| `03_class_type_effects` | Effects by grade with 95% CI; Holm correction for the primary comparisons |
| `04_anova` | ANOVA in every grade, with visualization |
| `05_loss_to_followup` | *(in progress)* Weighting for students who left, and sensitivity of the results |

## Main decisions

- **Groups** = `first_classtype`: the class type at entry to the study (intention to treat).
- **Outcome** = `tmathss` (total math scaled score). Reading (`treadss`) is secondary.
- **Grade 5 is not used** in the main analysis – the sample may be biased (see `02_grade5_drop`).
- **Effects are in SD units** (z-scores within each grade), because the test changed after grade 3.
- **Multiple comparisons:** we correct (Holm) only the 4 primary tests – small vs regular in grades 4, 6, 7, 8.
  All other comparisons are descriptive.

## Setup

1. Clone the repo
2. Create a virtual environment and install: `pip install -r requirements.txt`
3. Download `STAR_Students.sav` and `STAR_Users_Guide.pdf` from Dataverse into `data/raw/`
4. Run the notebooks in order