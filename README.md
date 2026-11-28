# DATASCI 151 — Fall 2026 Final Project

Analysis of the **U.S. Election 2020** dataset using Python and Pandas.

## Repository Structure

```text
.
├── data/                  # U.S. Election 2020 CSV files
├── final_project.ipynb    # Main project Jupyter notebook (submit as .ipynb and .html)
├── .gitignore
└── README.md
```

## Team Workflow (Branches & Pull Requests)

`main` is **protected**: direct pushes and force pushes to `main` are blocked. All changes must go through a **Pull Request (PR)** from a teammate branch.

### Branches
- `main` — stable, reviewed work only
- `member-1`
- `member-2`
- `member-3`
- `member-4`

*(You can rename these branches or create feature branches off them as needed.)*

### Daily Git Workflow

1. **Clone the repo (first time only):**
   ```bash
   git clone https://github.com/RileyK05/dsci151-final-project.git
   cd dsci151-final-project
   ```

2. **Switch to your branch and sync with `main`:**
   ```bash
   git checkout member-1
   git fetch origin
   git merge origin/main
   ```

3. **Do your work, then stage and commit:**
   ```bash
   git status
   git add <files>
   git commit -m "Describe your change"
   ```

4. **Push your branch to GitHub:**
   ```bash
   git push origin member-1
   ```

5. **Open a Pull Request on GitHub:**
   - Go to https://github.com/RileyK05/dsci151-final-project/pulls
   - Click **New pull request**
   - Set **base:** `main` ← **compare:** `member-1`
   - Request a review from a teammate, then merge once approved.

> **Tip for Jupyter Notebooks:** Before committing, make sure the notebook runs cleanly top-to-bottom (`Restart & Run All`) to avoid merge conflicts and broken outputs.
