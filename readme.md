# Smartphone pupillometry for stress monitoring

A final-year research project that asks whether a smartphone camera can detect stress from pupil size. Volunteers played Tetris at easy and hard levels while a phone app measured their pupil-to-iris ratio and an armband recorded heart rate variability (HRV), which served as the comparison. This repository holds the data, the R analysis scripts, the report and the slides.

![Bar charts for experiment 2. The mean pupil-to-iris ratio rises from 0.404 at baseline to 0.476 at Tetris level 15, and the mean HRV score falls from 67.9 to 60.1](images/experiment2-means.png)

*Group means from experiment 2, drawn from `test 2.xlsx`.*

**Main result.** In the second experiment, Tetris level 15 went together with larger pupils and lower HRV than the resting baseline. Compared with baseline, 16 of 17 participants had a larger pupil-to-iris ratio and 16 of 17 had a lower HRV score. The first experiment, with a lower difficulty (level 10), found no significant difference.

## Contents

- [Study design](#study-design)
- [Results](#results)
- [Repository contents](#repository-contents)
- [Run the analysis](#run-the-analysis)
- [What the scripts do](#what-the-scripts-do)
- [Notes on the statistics](#notes-on-the-statistics)
- [Limitations and future work](#limitations-and-future-work)
- [References](#references)

## Study design

### What was measured

```mermaid
flowchart LR
  person["Participant<br/>plays Tetris in a dim room"]
  phone["Smartphone on a holder<br/>Google Pixel 4"]
  idetect["IDetect app<br/>YOLOv5 finds pupil and iris"]
  band["Scosche Rhythm 24<br/>armband"]
  elite["Elite HRV app"]
  ratio["Average pupil-to-iris ratio"]
  hrv["HRV score"]
  xlsx[("Excel files")]
  r["R scripts"]

  person -->|"front camera"| phone --> idetect --> ratio --> xlsx
  person -->|"optical heart rate"| band -->|"Bluetooth"| elite --> hrv --> xlsx
  xlsx --> r
```

- **Pupil-to-iris ratio:** pupil diameter divided by iris diameter. Dividing by the iris makes the value less dependent on the distance between the eye and the phone. Pupils tend to widen under stress.
- **HRV:** variation in the time between heartbeats. It tends to fall under stress.
- IDetect was written by a former graduate and is not part of this repository.

![Three drawn eyes. At rest the pupil is 0.40 of the iris width, at the hard Tetris level 0.48. With the phone further away both circles are smaller and the ratio is still 0.40](images/pupil-ratio.svg)

*Drawn to scale from the group means of experiment 2. The eye on the right shows why the pupil is divided by the iris.*

### Three studies

| Study | Participants | Conditions | Question |
| --- | --- | --- | --- |
| Pre-study | 6 | Screen, no screen | Does light from the dimmed screen change pupil size? |
| Experiment 1 | 18 | Tetris level 1, level 10 | Do pupil size and HRV differ between easy and hard play? |
| Experiment 2 | 17 | Baseline (R1), level 1, break (R2), level 15 | The same question, with resting measurements and a harder level |

All participants were college students. They were told about the procedure and signed a consent form.

### Procedure

```mermaid
flowchart TD
  start["Baseline R1<br/>(experiment 2 only)"]
  order{"Random starting level"}
  easy1["Easy level, 5 min"]
  hard1["Hard level, 5 min"]
  rest["5 min break<br/>measured as R2 in experiment 2"]
  second["The other level, 5 min"]
  analysis["Compare conditions"]

  start --> order
  order --> easy1 --> rest
  order --> hard1 --> rest
  rest --> second --> analysis
```

Experiment 2 changed four things after the first one gave no clear result:

1. The hard level went from 10 to 15.
2. Participants could keep their glasses on.
3. The armband was worn on the hand that was not used to play.
4. A baseline and a measurement during the break were added.

## Results

### Pre-study: screen light

No significant effect was found (sign test p = 1, Wilcoxon signed-rank test p = 0.44). With 6 participants this test could only detect a large effect.

### Experiment 1: level 1 and level 10

![Bar charts for experiment 1. The mean pupil-to-iris ratio is 0.400 at level 1 and 0.424 at level 10. The mean HRV score is 65.4 and 63.2](images/experiment1-means.png)

| Measure | Change in the expected direction | Sign test p | Wilcoxon p |
| --- | --- | --- | --- |
| Pupil-to-iris ratio larger at level 10 | 11 of 18 | 0.24 | 0.20 |
| HRV lower at level 10 | 11 of 18 | 0.24 | 0.17 |

These tests are one-sided. Neither measure differed significantly.

### Experiment 2: baseline, level 1, break and level 15

A repeated-measures ANOVA found an effect of condition on both measures:

| Measure | F(3, 48) | p |
| --- | --- | --- |
| Pupil-to-iris ratio | 24.62 | 8.6 × 10⁻¹⁰ |
| HRV | 13.91 | 1.2 × 10⁻⁶ |

Pairwise comparisons, p-values as reported. Values below 0.05 are in bold:

| Pair | Pupil, sign test | Pupil, rank-sum | HRV, sign test | HRV, rank-sum |
| --- | --- | --- | --- | --- |
| R1 and R2 | 1 | 1 | 0.85 | 0.32 |
| R1 and level 1 | 0.29 | 0.21 | **0.043** | 0.21 |
| R1 and level 15 | **0.0005** | **0.005** | **0.0005** | **0.002** |
| R2 and level 1 | 0.66 | 0.31 | 0.36 | 0.65 |
| R2 and level 15 | **0.00003** | **0.014** | **0.0005** | **0.037** |
| Level 1 and level 15 | **0.025** | 0.11 | **0.0005** | 0.067 |

Level 15 differs from both resting conditions on both measures and with both tests. Level 1 and level 15 differ on the sign test only.

The scripts also sort each participant's change in HRV and in pupil size into "increase" or "decrease" and compare the two with McNemar's test. From baseline to level 15 the two measures moved in opposite directions for most participants (p = 0.0003).

### Conclusion of the report

Pupil size measured with a smartphone changed in the expected direction at the hardest level, together with HRV. The report concludes that smartphone pupillometry is a feasible, non-invasive way to monitor stress in controlled conditions.

## Repository contents

```text
├── Fyp Test1 Data with code/       Pre-study and experiment 1
│   ├── fyp.R                       Analysis script
│   ├── Fyp Data.xlsx               Ratios and HRV for level 1 and 10, screen and no screen
│   ├── screen/, No screen/         App screenshots from the pre-study
│   └── level 5/                    App screenshots of HRV and pupil readings
├── FypTest2 Data with code/        Experiment 2
│   ├── test2.R                     Analysis script and plots
│   ├── test 2.xlsx                 Ratios and HRV for R1, level 1, R2 and level 15
│   ├── HRV/                        Elite HRV screenshots (R1, G1 = level 1, G2 = level 15)
│   └── pupil size/                 IDetect screenshots (r1, g1, r2, g2)
├── FYP_Report.doc                  Full report
├── 2024-Fyp-Steven-Tang.pptx       Presentation slides
└── images/                         Images for this README
```

### Data columns

| File | Columns |
| --- | --- |
| `Fyp Data.xlsx` | Participant, `Level1Ratio`, `Level1HRV`, `Level10Ratio`, `Level10HRV`, `Screen`, `NoScreen`, `start level`, `Remark` |
| `test 2.xlsx` | `participants`, then `...Ratio` and `...HRV` for `R1`, `Level1`, `R2` and `Level15`, `start level` |

`start level` is the Tetris level a participant played first.

## Run the analysis

You need [R](https://www.r-project.org/) 4.0 or newer. RStudio is optional.

```bash
git clone https://github.com/Sintsun/Smart-health-monitoring-by-detecting-human-eyes-irises-and-pupils.git
```

Install the packages the scripts use:

```r
install.packages(c("readxl", "ggpubr", "ez", "reshape2"))
```

Both scripts contain paths and lines that must be changed before they run on another computer.

**In `fyp.R`:**

| Line | Change |
| --- | --- |
| 1 to 6 | Keep `library("readxl")`. The `install.packages()` calls and the other two packages are not needed |
| 8 and 9 | Set the working directory to `Fyp Test1 Data with code` and the path to `Fyp Data.xlsx` |
| 56 | Replace `:=` with `<-`. Base R has no `:=` operator, so the script stops here |

**In `test2.R`:**

| Line | Change |
| --- | --- |
| 2 | Use `packages <- c("readxl", "ggpubr", "ez", "reshape2")`. The original list includes `nparld`, which is not on CRAN under that spelling (the package is `nparLD`), and the script does not call it |
| 6 and 9 | Set the working directory to `FypTest2 Data with code` and the path to `test 2.xlsx` |
| 98 | Replace `ratio_tests` with `hrv_tests`. The original prints the pupil p-values in the HRV sign test table |

Then run each script from its own folder:

```bash
Rscript fyp.R
Rscript test2.R
```

`Rscript` saves the plots of `test2.R` in `Rplots.pdf`. In RStudio, run the script line by line to see them in the plot pane. If you use `source("test2.R")`, wrap each `ggplot(...)` call in `print()`, or no plot is drawn.

## What the scripts do

```mermaid
flowchart TD
  x1[("Fyp Data.xlsx")]
  x2[("test 2.xlsx")]
  a1["fyp.R<br/>screen and no screen:<br/>sign test, signed-rank test"]
  a2["fyp.R<br/>level 1 and level 10:<br/>sign test, Wilcoxon test"]
  b1["test2.R<br/>long format, then<br/>repeated-measures ANOVA"]
  b2["test2.R<br/>6 pairs of conditions:<br/>sign test, rank-sum test"]
  b3["test2.R<br/>bar plots of means,<br/>violin plots with boxplots"]
  c["Both scripts<br/>2 x 2 tables of increase and decrease,<br/>McNemar's test"]

  x1 --> a1
  x1 --> a2 --> c
  x2 --> b1 --> b2 --> c
  x2 --> b3
```

## Notes on the statistics

Keep these points in mind when you read or reuse the numbers:

- **The Wilcoxon tests are unpaired.** Apart from the pre-study, `wilcox.test()` is called without `paired = TRUE`, so it runs a rank-sum test for independent groups. The same people were measured in every condition, so the paired version is the usual choice and gives other p-values.
- **The sign test p-values in `test2.R` are doubled.** `run_sign_test()` multiplies a p-value that is already two-sided by 2. The values in the table above are therefore twice as large as the exact test gives, which makes them conservative.
- **There is no correction for multiple comparisons.** Six pairs are tested for each measure.
- **"Increase" is reversed in the tables from `test2.R`.** Changes are calculated as first condition minus second, so "Increase" in the R1 and level 15 table means the value was higher at R1.
- **McNemar's test does not measure correlation.** It checks whether the two measures went up equally often. No correlation between pupil size and HRV is calculated.

The charts on this page were drawn from the Excel files with Python. The ANOVA, sign test, rank-sum and McNemar values were recalculated the same way and agree with the report, apart from small rounding differences.

## Limitations and future work

- **Light:** all tests took place in a dim room with a dimmed screen. Everyday light changes pupil size too.
- **Phone:** camera quality and processing speed differ between phones. Only one model was used.
- **Sample:** 18 and 17 students are a small and similar group.

The report suggests a larger sample, and machine learning models that learn each person's pupil response for continuous monitoring.

## References

The full list is in `FYP_Report.doc`. Key sources:

- Hess and Polt (1964) on pupil size and mental effort
- Pedrotti et al. (2014) on pupil diameter for stress detection
- Yelamanchili et al. (2017) on Tetris as a way to induce stress

Questions are welcome in the [issues](https://github.com/Sintsun/Smart-health-monitoring-by-detecting-human-eyes-irises-and-pupils/issues) of this repository.
