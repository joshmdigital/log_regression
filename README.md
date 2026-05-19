# Predicting Tumor Penetration of the Prostatic Capsule using Logistic Regression

A logistic regression analysis to predict capsular penetration in prostate cancer patients using clinical predictors (digital rectal exam findings, PSA level, and Gleason score).

## Overview

Capsular penetration signals more advanced prostate cancer and influences treatment intensity. The goal of this analysis is to (1) build a model that predicts tumor penetration from routine clinical measurements, and (2) interpret how changes in the significant predictors affect the odds of penetration — laying groundwork for a pre-surgical risk calculator.

## Key Findings

- **Final model predictors:** digital rectal exam result (`dpros`), PSA, and Gleason score — all positively associated with the log-odds of tumor penetration.
- **Strongest effect:** each one-unit increase in Gleason score is associated with a ~171% increase in the odds of penetration (OR ≈ 2.71).
- **Discrimination:** AUC = 0.82 on the full data, 0.84 on a held-out test set.
- **Calibration:** Hosmer–Lemeshow goodness-of-fit *p* = 0.26 (no evidence of poor fit).
- **No multicollinearity** (all scaled GVIFs < 2).
- **Test-set accuracy:** 75.2% at a 0.5 classification threshold.

## Repository Contents

| File | Description |
|------|-------------|
| `DAR2_final.pdf` | Final written report (12 pages + appendix). |
| `DAR2_v0_1.Rmd` | R Markdown source containing all analysis code. |
| `README.md` | This file. |
| `LICENSE` | License terms (see below). |

> **Not included:** the `prostate.txt` dataset and the helper scripts `examine.logistic.reg.R` and `HLtest.R` are not redistributed here. See [Data](#data) and [Acknowledgements](#acknowledgements) for sources.

## Data

The dataset comes from the Ohio State University Comprehensive Cancer Center and contains 380 observations on white and Black men aged 47–79. It is widely available in textbook companion materials (Hosmer, Lemeshow, & Sturdivant, *Applied Logistic Regression*).

**Variables used:**
- `capsule` — response: 0 = no penetration, 1 = penetration
- `dpros` — digital rectal exam (1 = no nodule, 2 = left unilobar, 3 = right unilobar, 4 = bilobar)
- `dcaps` — detection of capsular involvement (1 = no, 2 = yes)
- `psa` — Prostatic Specific Antigen value
- `gleason` — total Gleason score (2–10)
- `age`, `race` — demographics

**Preprocessing:** 3 rows missing `race` and 2 rows with an invalid Gleason score of 0 were removed, leaving 375 observations.

## Methods

- **Exploratory analysis:** conditional density plots, box plots, frequency tables, and Cohen's *d* to assess predictor strength.
- **Model selection:** compared stepwise AIC selection (via `MASS::stepAIC`) against p-value-based backward elimination (via `olsrr::ols_step_backward_p`). The simpler p-value model was preferred for lower BIC (417 vs. 442) and interpretability.
- **Diagnostics:** standardized Pearson residuals, Cook's distance, leverage, Hosmer–Lemeshow test, ROC/AUC, and GVIF.
- **Validation:** 70/30 train–test split with accuracy and AUC reported on the test set.
- **Demonstration:** predicted probabilities for three hypothetical low/medium/high-risk patient profiles.

## Reproducing the Analysis

1. Clone the repo.
2. Obtain `prostate.txt` (see [Data](#data)) and place it in the project root.
3. Obtain `examine.logistic.reg.R` and `HLtest.R` from the Bilder & Loughin companion materials and place them in the project root.
4. Open `DAR2_v0_1.Rmd` in RStudio and knit. The analysis was run under R 4.4.2.

### R package dependencies

```
corrplot, MASS, rJava, glmulti, effsize, ggplot2,
dplyr, olsrr, pROC, car
```

Install missing packages with:

```r
install.packages(c("corrplot", "MASS", "rJava", "glmulti", "effsize",
                   "ggplot2", "dplyr", "olsrr", "pROC", "car"))
```

## Author

**Joshua Moffat** — San Diego State University (April 2025).

## Acknowledgements

- Data: Ohio State University Comprehensive Cancer Center, as distributed with Hosmer, Lemeshow, & Sturdivant, *Applied Logistic Regression*.
- Diagnostic helper scripts (`examine.logistic.reg.R`, `HLtest.R`): Bilder & Loughin, *Analysis of Categorical Data with R*.
- ChatGPT was used to revise written passages of the report; all content was reviewed and edited by the author, who takes full responsibility for it.

## License

See [`LICENSE`](LICENSE) for details.
