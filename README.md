# FNCE 5352: AI in Finance

**University of Connecticut, Spring 2027**
Instructors: Matt McDonald (Part 1, R) and Ed Hayes (Part 2, Python)

> Taught by finance practitioners who use AI coding tools in their own work, this course prepares students for a field where AI coding tools take on more of the routine work of programming, and where finance professionals need to know what to ask for and how to check the answer. The course starts with hands-on practice in R and Python, such as data wrangling with dplyr and pandas and plotting with ggplot2 and matplotlib, then builds core machine learning concepts on top of it, including regression-based models, decision trees, random forests, and neural networks. Students put AI coding assistants such as Claude Code or GitHub Copilot to work on realistic finance problems, learning to direct the tools, review their output, and catch their mistakes. Students leave prepared to build, validate, and explain data-driven financial models using the tools now common in industry.

---

## Start here (students)

1. Work through [`setup/student-setup.md`](setup/student-setup.md) **before the first class**. GitHub student verification can take several days.
2. Read the syllabus in [`syllabus/`](syllabus/).
3. Lecture materials for each week appear in `part1-r/` and `part2-python/` as the semester goes.

You will not change this repository. Each of you gets your own private repository for your work; details are in the setup guide.

---

## Repository layout

```
fnce5352-2027/
├── README.md                  ← you are here
├── LICENSE.md
├── setup/                     ← student setup checklist (GitHub, Copilot, R, Python)
├── syllabus/                  ← syllabus, schedule, policies
├── part1-r/                   ← Part 1 (Matt): R, tidyverse, ISLR modeling
│   ├── lecture01-intro-workflow/
│   ├── lecture02-visualize-transform/
│   ├── lecture03-eda-wrangling/
│   ├── lecture04-linear-regression/
│   ├── lecture05-classification/
│   ├── lecture06-resampling/
│   └── lecture07-regularization-nonlinear/
├── part2-python/              ← Part 2 (Ed): Python, ML in finance
├── assignments/               ← assignment instructions (no solutions)
├── project/
│   └── credit-scoring/        ← semester credit-scoring project data
├── templates/                 ← AI_LOG.md and other student templates
├── tools/                     ← instructor scripts (e.g., render decks to PDF)
└── renv.lock                  ← R package versions used in Part 1
```

Rendered slides are committed as PDF. Rendered HTML is not tracked; run `quarto render <file>.qmd` to rebuild it locally.

---

## AI tools in this course

AI coding assistants are **expected**, not just allowed. The required tool is **GitHub Copilot**, which is free for verified students through GitHub Education. Claude (Claude Code) is optional.

The rule is transparency: every piece of submitted work includes an `AI_LOG.md` (template in [`templates/`](templates/)) recording what you asked the AI to do, what it got wrong, and what you changed. You are responsible for everything you submit, whoever or whatever wrote the first draft.

---

## For instructors: how we work in this repo

- **Ownership:** Matt owns `part1-r/`; Ed owns `part2-python/`. Shared files (`README.md`, `syllabus/`, `setup/`) need a quick look from the other person.
- **Workflow:** branch → commit → pull request → the other instructor reviews → merge. Nobody pushes straight to `main`. This is the same workflow students learn in Lecture 3.
- **What never goes here:** solutions, answer keys, rosters, grades, API keys. Those live in the private `fnce5352-2027-instructor` repo, or off GitHub entirely for anything with student names.

---

## License

Course materials: CC BY-NC-SA 4.0. Code: MIT. Third-party figures and texts remain the property of their authors. See [`LICENSE.md`](LICENSE.md).
