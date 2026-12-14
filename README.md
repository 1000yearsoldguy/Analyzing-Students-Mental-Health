# Analyzing Student's Mental Health

An exploratory data analysis of depression, social connectedness, and acculturative stress among international and domestic university students in Japan.

![Illustration of students](mentalhealth.jpg)

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![DuckDB](https://img.shields.io/badge/DuckDB-SQL-FFF000?logo=duckdb&logoColor=black)](https://duckdb.org/)
[![pandas](https://img.shields.io/badge/pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)

## Overview

This project explores whether studying in a different country is associated with differences in student mental health. It uses a survey of students at a Japanese international university, collected in 2018, and analyzes the data with SQL in a Jupyter notebook powered by DuckDB. The original study reported that international students face a higher risk of mental-health difficulties and that social connectedness and acculturative stress predict depression; this analysis tests whether those patterns appear in the provided sample.

The analysis focuses on three validated instruments:

| Measure | Abbreviation | What a higher score means |
| --- | --- | --- |
| Patient Health Questionnaire-9 | PHQ-9 (`todep`) | More depressive symptoms |
| Social Connectedness Scale | SCS (`tosc`) | Greater social connectedness |
| Acculturative Stress Scale for International Students | ASISS (`toas`) | Greater acculturative stress |

## Research Questions

1. Do international students report different levels of depression, social connectedness, and acculturative stress than domestic students?
2. Is length of stay associated with depression, social connectedness, or acculturative stress among international students?
3. Are social connectedness and acculturative stress associated with depression in this sample?
4. How severe are depressive symptoms, and how common are suicidal thoughts across student groups?

## Dataset

The dataset is stored in [`students.csv`](students.csv) and contains **286 rows and 50 columns**.

| Field | Description |
| --- | --- |
| `inter_dom` | Student type: international (`Inter`) or domestic (`Dom`) |
| `region` | Home region of international students |
| `gender` | Student gender |
| `academic` | Academic level: undergraduate (`Under`) or graduate (`Grad`) |
| `age` | Student age |
| `stay` | Length of stay in Japan, in years |
| `stay_cate` | Length-of-stay category: `Short`, `Medium`, `Long` |
| `japanese` / `japanese_cate` | Japanese language proficiency and category |
| `english` / `english_cate` | English language proficiency and category |
| `todep` | Total PHQ-9 depression score |
| `tosc` | Total SCS social connectedness score |
| `toas` | Total ASISS acculturative stress score |
| `dep` / `deptype` / `depsev` | Depression indicator, type, and severity band |
| `suicide` | Reported suicidal thoughts |
| `*_bi` | Binary/categorical versions of support and connectedness fields |

### Data profile

| Group | Records |
| --- | ---: |
| International students | 201 |
| Domestic students | 67 |
| Rows with missing group information | 18 |
| **Total rows in CSV** | **286** |

The 18 rows without an `inter_dom` value contain no usable demographic or survey scores. A few retain stray values in fields such as `dep`, `depsev`, and `*_bi`, which suggests malformed or trailing records. They inflate the raw row count but do not affect the international-student analysis, which filters on `inter_dom = 'Inter'`.

## Methodology

- Loaded `students.csv` into an in-memory **DuckDB** database using the Jupyter SQL magic.
- Inspected the schema and data types with `information_schema.columns`.
- Profiled the data with `SUMMARIZE Students`.
- Filtered to `inter_dom = 'Inter'` and grouped by `stay` to compare average PHQ-9, SCS, and ASISS scores across lengths of stay.
- Compared international and domestic students using group means.
- Supplemented the notebook's descriptive results with Welch's t-tests, Kruskal-Wallis tests, and Pearson/Spearman correlations for this README.

All analysis is exploratory. The study is cross-sectional and observational, so no causal conclusions are drawn.

## Results

### 1. International vs domestic students

| Group | n | Mean PHQ-9 | Mean SCS | Mean ASISS |
| --- | ---: | ---: | ---: | ---: |
| International | 201 | 8.04 | 37.42 | 75.56 |
| Domestic | 67 | 8.61 | 37.64 | 62.84 |

- **Depression:** International students did not report higher depressive symptoms than domestic students. The difference was small and not statistically significant (Welch's *t*-test, *p* = 0.43, Cohen's *d* = -0.11).
- **Social connectedness:** The two groups had nearly identical average social connectedness scores (*p* = 0.87, *d* = -0.02).
- **Acculturative stress:** International students reported substantially higher acculturative stress than domestic students (75.56 vs 62.84; *p* < 0.001, *d* = 0.59).

This is only partially consistent with the original study's conclusion that international students are at higher risk of mental-health difficulties. In this sample, the clearest difference is elevated acculturative stress, not elevated depression.

### 2. Length of stay among international students

| Length of stay (years) | International students (n) | Mean PHQ-9 | Mean SCS | Mean ASISS |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 95 | 7.48 | 38.11 | 72.80 |
| 2 | 39 | 8.28 | 37.08 | 77.67 |
| 3 | 46 | 9.09 | 37.13 | 78.00 |
| 4 | 14 | 8.57 | 33.93 | 87.71 |
| 5 | 1 | 0.00 | 34.00 | 91.00 |
| 6 | 3 | 6.00 | 38.00 | 58.67 |
| 7 | 1 | 4.00 | 48.00 | 45.00 |
| 8 | 1 | 10.00 | 44.00 | 65.00 |
| 10 | 1 | 13.00 | 32.00 | 50.00 |

- Depression scores across years 1-4 ranged from 7.48 to 9.09, with no monotonic increase or decrease. Length of stay was not significantly associated with depression (Pearson *r* = 0.07, *p* = 0.30; Kruskal-Wallis across years 1-4, *p* = 0.32).
- Social connectedness was also stable across years 1-3 (about 37-38) and somewhat lower at year 4. The association with stay was not significant (Pearson *r* = -0.05, *p* = 0.46).
- Acculturative stress point estimates increased from 72.80 at year 1 to 87.71 at year 4, but the trend was not statistically significant (Pearson *r* = 0.02, *p* = 0.75; Kruskal-Wallis across years 1-4, *p* = 0.09). The number of students beyond year 4 is too small for reliable inference.

**Interpretation:** This dataset does not provide evidence that length of stay is a meaningful contributing factor to depression or social connectedness among international students. The apparent rise in acculturative stress over the first four years is suggestive but inconclusive.

### 3. Depression severity and suicidal thoughts

| Severity (`depsev`) | International | Domestic |
| --- | ---: | ---: |
| Minimal | 25.4% | 20.9% |
| Mild | 40.3% | 38.8% |
| Moderate | 26.4% | 29.9% |
| Moderately severe | 5.5% | 6.0% |
| Severe | 2.5% | 4.5% |

- Most students in both groups fell in the minimal-to-mild range.
- **23.4% of international students** and **20.9% of domestic students** reported suicidal thoughts. The difference is small and was not formally tested here.

### 4. Associations with depression

Among international students:

| Pair | Pearson *r* | *p*-value | Interpretation |
| --- | ---: | ---: | --- |
| Depression vs social connectedness | -0.54 | < 0.001 | Moderate negative association |
| Depression vs acculturative stress | 0.41 | < 0.001 | Moderate positive association |
| Social connectedness vs acculturative stress | -0.58 | < 0.001 | Moderate negative association |

These patterns are consistent with the original study's finding that social connectedness and acculturative stress are relevant to depression. They do not establish causality.

## Key Findings

1. **International students in this sample did not report more depression than domestic students.** Mean PHQ-9 scores were similar (8.04 vs 8.61).
2. **Acculturative stress was significantly higher among international students** (75.56 vs 62.84), with a moderate effect size.
3. **Length of stay showed no statistically significant relationship** with depression, social connectedness, or acculturative stress.
4. **Social connectedness and acculturative stress were moderately correlated with depression**, supporting the study's broader conceptual model.
5. **Suicidal thoughts were reported by roughly one in five students**, regardless of student type, which highlights the importance of accessible mental-health support.

## Limitations

- **Single institution and single time point:** The data come from one Japanese university in 2018, limiting generalizability and preventing causal inference.
- **Small and unbalanced groups:** Only 67 domestic students were available, and some length-of-stay groups contained one student.
- **Data quality:** 18 rows lack core fields and contain stray values in `depsev` and `*_bi` columns. The notebook does not clean these rows, although the main international-student query is unaffected.
- **No control for confounders:** Age, gender, academic level, language proficiency, region, and baseline mental health were not adjusted for in the notebook analysis.
- **Self-reported measures:** PHQ-9, SCS, and ASISS are screening instruments, not clinical diagnoses.
- **Exploratory tests:** The significance tests reported here were added for the README and are not part of the notebook. They were not adjusted for multiple comparisons.
- **Descriptive notebook:** The notebook's only analysis query groups international students by length of stay; the broader comparisons and tests in this README are supplementary.

## Repository Structure

```
.
├── notebook.ipynb        # Jupyter notebook: DuckDB setup, schema checks, and stay analysis
├── students.csv          # Raw survey data (286 rows, 50 columns)
├── mentalhealth.jpg      # README illustration
└── README.md             # Project documentation
```

## Getting Started

### Prerequisites

- Python 3.x
- Jupyter Notebook or JupyterLab

### Install dependencies

```bash
pip install jupyter pandas duckdb duckdb-engine ipython-sql
```

### Run the analysis

```bash
jupyter notebook notebook.ipynb
```

Run the cells from top to bottom. The notebook creates an in-memory DuckDB database and reads `students.csv` from the repository root, so no separate database setup is required.

> **Note:** The notebook uses `%load_ext sql` and `%sql duckdb:///:memory:` from the Jupyter SQL magic. If the extension is unavailable, install `ipython-sql` (or `jupysql`) and restart the kernel.

## Tech Stack

- **Python 3** — analysis environment
- **Jupyter Notebook** — interactive reporting
- **DuckDB** — in-memory analytical SQL engine
- **pandas** — DataFrame output and data inspection
- **JupySQL / ipython-sql** — SQL magic integration

## Acknowledgements

The dataset and project prompt are based on a 2018 survey of students at a Japanese international university. The original study was approved by university ethical and regulatory boards; this repository is an independent exploratory analysis of the publicly provided data.

## Ethics and Disclaimer

This repository analyzes a publicly provided survey dataset for educational and exploratory purposes. It is not a clinical tool and must not be used to diagnose or triage individuals. If you or someone you know is in crisis, contact local emergency services or a mental-health helpline.

## License

No license file is included in this repository. Contact the repository owner before reusing the data or analysis.
