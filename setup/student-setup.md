# Student Setup Checklist

Complete this **before the first class**. Steps 1 to 3 can take several days because GitHub has to verify you are a student, so start now.

Estimated time: 45 to 60 minutes of actual work.

---

## Part A: Accounts (do these first)

### ☐ 1. Create a GitHub account
- Go to https://github.com/signup.
- Use any email you like, but pick a professional username. Employers will see it.
- Turn on two-factor authentication when prompted, and save your recovery codes in a password manager.

### ☐ 2. Add your UConn email to GitHub
- GitHub → **Settings → Emails** → add your `@uconn.edu` address and verify it.

### ☐ 3. Apply for GitHub Education (student)
- Go to https://github.com/settings/education/benefits → **Start an application**.
- Choose **Student** and select your UConn email.
- You may be asked for proof of enrollment (a screenshot of your class schedule from Student Admin works).
- Approval can take several days. Benefits can take a few more days to activate after approval.

### ☐ 4. Activate GitHub Copilot (free once verified)
- After approval, go to https://github.com/settings/copilot and activate **Copilot Student**.
- If you only see paid options, wait a few days and check again. **Do not pay for Copilot.**

### ☐ 5. Send us your GitHub username
- Reply to the welcome email (or post in HuskyCT, per instructions there) with your GitHub username.
- We will create your private course repository and invite you to the `uconn-fnce5352` organization. Accept the email invitation when it arrives.

---

## Part B: Software

### ☐ 6. Install R
- https://cloud.r-project.org → download for your OS. Any version 4.4 or newer.

### ☐ 7. Install an editor
Pick **one** (both are free):
- **RStudio Desktop**: https://posit.co/download/rstudio-desktop/ (used in Part 1 lectures)
- **Positron**: https://positron.posit.co (handles R and Python in one place)

Also install **VS Code** (https://code.visualstudio.com) if you want the best GitHub Copilot experience, especially for Part 2.

### ☐ 8. Install Git
- **Mac:** open Terminal and run `git --version`. If it is missing, macOS offers to install it; accept.
- **Windows:** https://git-scm.com/download/win (accept the defaults).

### ☐ 9. Install the GitHub CLI and log in
- **Mac (Homebrew):** `brew install gh`
- **Windows:** `winget install --id GitHub.cli`
- Then run: `gh auth login` → GitHub.com → HTTPS → log in with a web browser.

### ☐ 10. Install Quarto
- https://quarto.org/docs/get-started/ (lets you render the `.qmd` lecture files)

### ☐ 11. Install Python (for Part 2)
- Ed will send specific instructions before Part 2 begins. PLACEHOLDER: Part 2 Python setup.

---

## Part C: Connect Copilot to your editor

### ☐ 12. Turn on Copilot
- **RStudio:** Tools → Global Options → Copilot → Sign in.
- **Positron / VS Code:** sign in to GitHub from the Accounts icon (bottom left), then enable Copilot.
- Test it: open a new R script, type a comment like `# load the tidyverse and read a csv called returns.csv`, and see whether Copilot suggests code.

---

## Part D: Check that everything works

Run these in a terminal. Each should print a version or your username, not an error.

```bash
git --version
gh auth status
R --version
quarto --version
```

Then in R:

```r
install.packages("tidyverse")
library(tidyverse)
```

If anything fails, bring a screenshot of the error to the first class or post it in HuskyCT.

---

## Done?

☐ GitHub account with 2FA
☐ Student verification approved (or applied)
☐ Copilot activated (or waiting on verification)
☐ GitHub username sent to instructors
☐ R, editor, Git, gh, Quarto installed
☐ Copilot working in your editor
