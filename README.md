# Student Academic Performance Analysis

An exploratory analysis in R of 1,000 student records from four majors. It asks whether test scores and
GPA tell the same story, and whether students at risk are concentrated in one major or year.

**[Open the interactive report](https://duythuccao.github.io/student-performance-analysis/)**

## Findings

| Question | Answer |
|---|---|
| Do score and GPA move together? | Only in Economics (Spearman rho = 0.37, p < 0.001). In Computer Science, Psychology and Statistics rho is between -0.04 and 0.01. The overall figure of 0.07 comes from Economics alone |
| Who scores highest? | Computer Science, with a mean score of 64.3. Economics is lowest at 50.1 |
| Who has the highest GPA? | Psychology, with a mean of 3.04, although its mean score is only 50.5 |
| Who is at risk? | 108 students (10.8%) score below 50 with a GPA under 2.0 |
| Is risk concentrated? | Not significantly. Rates run from 6% to 17% across the 16 major and year groups, which chance can explain (chi-square p = 0.53) |
| Does GPA change with seniority? | Slightly, from 2.69 (sophomores) to 2.90 (seniors). The difference is not significant (ANOVA p = 0.17) |

**What this means for advising:** a test score alone says little about GPA outside Economics, and this
sample gives no reason to target one major or year for support.

> **Correction, December 2026.** An earlier version described a clear link between score and GPA in all
> majors, two-peaked score distributions and concentrated risk. The data support none of these, so the
> report and this page were revised.

## Data

`data/moody2022.csv` is a classroom data set with 1,000 rows, no missing values and five columns:

| Column | Meaning |
|---|---|
| `Major` | CS, Economics, Psychology or Statistics |
| `Score` | Test score from 0 to 100 |
| `Seniority` | Freshman to senior |
| `GPA` | 0.0 to 4.0 |
| `Grade` | Letter grade, A to F |

## Method

1. Standardized column names, typed the categories and checked for missing values.
2. Built two features: `at_risk` (score below 50 and GPA under 2.0) and a four-level GPA tier.
3. Compared score, GPA, grades and risk by major and year with summary tables and interactive plots.
4. Tested the link between score and GPA with Spearman correlation, overall and within each major.

## Limitations

- The source of the records is not documented, so the results should not be generalized to a real school.
- There are 89 repeated rows. With no student ID, they cannot be told apart from true coincidences.
- The at-risk cut-offs are a judgement, not an institutional rule.

## Run it

```bash
git clone https://github.com/DuyThucCao/student-performance-analysis.git
cd student-performance-analysis
```

```r
install.packages(c("tidyverse", "knitr", "DT", "plotly", "janitor", "rmarkdown"))
rmarkdown::render("analysis/Student-Academic-Performance.Rmd",
                  output_file = "index.html", output_dir = "docs")
```

## Repository

```text
analysis/Student-Academic-Performance.Rmd    full analysis
data/moody2022.csv                           records
docs/index.html                              rendered report
```

## License

MIT
