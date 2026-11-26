# Credit-Scoring Project

Predict the probability that a borrower experiences serious delinquency within two years
(`SeriousDlqin2yrs`), using consumer credit data. Submissions are scored by **AUC** on a
held-out set, and results go on a class leaderboard.

## Files

| File | What it is |
|------|------------|
| `ConsumerCred-development.csv` | Training data, with the target |
| `ConsumerCred-newdata.csv` | Scoring data, without the target. You predict these. |
| `data-dictionary.xls` | Variable definitions |
| `SampleSubmission.csv` | Required submission format (`id`, probability) |
| `Instructions.pdf` | Spring 2026 instructions (PLACEHOLDER: replace with 2027 version) |
| `logistic-regression-example.R` | Baseline logistic model from class |

## 2027 workflow (draft)

PLACEHOLDER: finalize once the project template repo is built.

1. You get a private repo created from the project template, with issues already written:
   data import, EDA, baseline logistic model, improved model, evaluation and ROC, write-up.
2. For each issue, an AI agent (Copilot cloud agent, Copilot agent mode, or Claude Code) does the work
   on a branch and opens a pull request.
3. **You** review every PR, leave at least one substantive review comment, and decide whether to merge.
4. Keep `AI_LOG.md` up to date.

**Graded on:** leaderboard AUC, quality of PR reviews and commit history, `AI_LOG.md`, and a short
write-up on what the AI got wrong and how you caught it.
