Goal:
- Create a beginner-friendly Python mini-project repo (ETL + KPIs + 2 tests) using Windsurf and GitHub.

Scope (DO / DO NOT):
- DO: create repo + folder structure + README + requirements.txt
- DO: generate a small synthetic CSV (so no real data is needed)
- DO: write ETL that cleans data and outputs KPIs
- DO: add 2 pytest tests
- DO NOT: commit real customer data, API keys, passwords, or tokens
- DO NOT: push directly to main (use a branch + PR)

Environment:
- Local machine: Python 3.10+ installed
- Tools: Windsurf IDE, Git, GitHub account

Definition of Done:
- Repo exists on GitHub and is cloned locally
- Folder structure matches README
- These commands run successfully:
  - python -m venv .venv
  - pip install -r requirements.txt
  - pytest -q
  - python src/etl.py
- Script prints 3 KPIs (total orders, total revenue, top product)
- No secrets in repo (spot-check: search for "key", "token", ".env")
- PR includes: summary, files changed, how to run, and short risk notes
