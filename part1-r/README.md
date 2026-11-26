# Part 1: R (Matt McDonald)

Textbooks: *R for Data Science* 2e (https://r4ds.hadley.nz) and *An Introduction to Statistical Learning* (https://www.statlearning.com, R edition).

Status: **carried over from Spring 2026.** Each lecture keeps its existing slides and adds one AI segment (marked "NEW 2027" below). Slides still show 2026 dates and the old course title until updated.

| # | Folder | Topic | NEW 2027 AI segment | Status |
|---|--------|-------|---------------------|--------|
| 1 | `lecture01-intro-workflow/` | Intro to R, RStudio, data science workflow | Toolchain setup: GitHub, private student repo, Copilot in the editor, `AI_LOG.md` | ☐ update |
| 2 | `lecture02-visualize-transform/` | ggplot2, dplyr, loan amortization | Spec, generate, verify: write a plot spec in English, let Copilot write the ggplot, critique it | ☐ update |
| 3 | `lecture03-eda-wrangling/` | EDA, tidy data, wrangling | **Git workflow lesson** (issues, branches, PRs, review, merge) + AI-built amortization function checked with `testthat` | ☐ new section |
| 4 | `lecture04-linear-regression/` | Simple and multiple regression (AAPL/SPY) | AI as interpreter: have Copilot explain `lm()` output, then find what it got wrong | ☐ update |
| 5 | `lecture05-classification/` | Logistic regression, thresholds, ROC | Credit-scoring project kickoff as an agent workflow | ☐ update |
| 6 | `lecture06-resampling/` | Cross-validation, bootstrap, KNN scaling | Leakage hunt: find look-ahead bias in AI-generated code | ☐ update |
| 7 | `lecture07-regularization-nonlinear/` | Ridge/lasso, splines, project | AI-drafted model card, fact-checked by the student | ☐ update |

## Rendering slides

```bash
cd part1-r/lecture04-linear-regression
quarto render lecture4_part1.qmd            # HTML (not committed)
../../tools/folder_to_pdf.sh .              # PDFs via decktape (committed)
```
