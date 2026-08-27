# AI-For-Engineers

A single Jupyter notebook (`AI_LAB.ipynb`) of introductory Python exercises, written as employee/HR-style word problems. Despite the repo name, it doesn't use any AI/ML libraries — it's core Python fundamentals: variables and types, arithmetic, and conditional logic.

## What's in the notebook

Four short questions, each a separate cell:

- **Q1** — Declares variables of different types (`int`, `str`, `bool`) and prints their types with `type()`.
- **Q2** — Computes total project cost from number of developers, cost-per-day, and days worked, plus a 10% performance-bonus variant.
- **Q3** — Reads code-quality and timely-delivery scores via `input()` and prints a pass/fail verdict based on threshold conditions.
- **Q4** — Reads permanent-employee status, years of experience, and team-lead status via `input()`, then grants/denies "ACCESS" based on combined conditions.

## Tech stack

Plain Python 3, standard library only (`input`, `print`, `type`). No external dependencies.

## Running it

**Locally with Jupyter:**
```bash
pip install notebook
jupyter notebook AI_LAB.ipynb
```

**Or open directly in Colab** using the badge link at the top of the notebook.

Cells for Q3 and Q4 prompt for input via `input()`, so run them interactively rather than with "Run All".
