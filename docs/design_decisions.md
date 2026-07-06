# Design decisions log

A running, dated log of architectural and algorithmic choices, with reasoning.

---

## 2026-07-03 - Project scaffolding started

**Decisions:** `src/`-layout package, instrument-config abstraction layer, pipeline stages as pure functions operating on a shared object, small sample of data meant to showcase capabilities, tests for verification

**Alternatives considered:** flat package layout, hardcoding instrument specifics directly into each reduction function

**Why:** `src/`-layout avoids accidental imports of the uninstalled package during development, instrument-config abstraction keeps reduction logic generic so new instrument support means "add a config class" not "modify every stage", sample data and quickstart intended to showcase the tool, tests are to verify the tool's correctness

## 2026-07-06 - Project Setup

**Decisions:** add .gitignore, pyproject.toml + setuptools, BSD-3-Clause license

**Alternatives considered:** MIT License, setup.py + requirements.txt

**Why:** pyproject.toml + setuptools (no execution) instead of setup.py + requirements.txt (execution) for security and reproducibility while matching astronomy Python ecosystem conventions, BSD-3-Clause license to match general conventions in astronomy Python ecosystem, .gitignore should've been in first commit 