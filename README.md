# Hey, I'm Fauzan 👋

**Data Engineer & AI Builder** — I turn messy data and interesting problems into working systems.

I work mostly in Python, building pipelines, ML tools, and AI-powered solutions. When I'm not in the terminal I'm probably playing guitar, rewatching Dragon Ball Z, or running a tactical op in Generals Zero Hour.

---

## 🚀 Things I've Built

### 🎯 AI Word Game Solver
**Problem** — A daily NLP word-ranking game where the only feedback is a similarity rank. No direct clues.

**Solution** — Built a full data platform: ingested 1,200+ historical games with an idempotent, multithreaded pipeline, producing structured datasets for training an embedding-based guessing strategy.

**Impact** — 5.2× ingestion speedup with parallel workers (46s vs 3m 57s for 100 games). Embedding-based solver in active development.

`Python` `NLP` `multithreading` `JSONL`

---

### 🗂️ File Recovery & Organisation Pipeline
**Problem** — 500,000+ files on a recovered drive: unnamed, unstructured, full of duplicates.

**Solution** — CV-powered classification pipeline using CLIP and InsightFace to identify and cluster images by content; DuckDB for fast deduplication and querying across half a million records.

**Impact** — Entire recovered drive automatically organised into a clean `YEAR / MONTH / theme` folder structure.

`Python` `CLIP` `InsightFace` `DuckDB` `Computer Vision`

---

### 📊 Business Margin Analysis Pipeline
**Problem** — Invoice-level financial data spread across 5+ business units with inconsistent quality and no unified view.

**Solution** — End-to-end analysis pipeline: automated data quality audit (8 documented findings with remediation steps), interactive Streamlit dashboard, and auto-generated PDF reports.

**Impact** — Surfaced hidden margin issues across business units. Stakeholders got both an interactive dashboard and a printable report from the same run.

`Python` `pandas` `Streamlit` `openpyxl` `data quality`

---

### 🤖 Conversational Financial QA
**Problem** — Answering multi-turn financial questions requires reading numerical data across long documents and maintaining conversational context.

**Solution** — LLM-based pipeline built on the ConvFinQA benchmark — prompt engineering, structured evaluation, and a full written report of findings.

**Impact** — End-to-end working solution with evaluation metrics and documented performance analysis.

`Python` `LLMs` `NLP` `prompt engineering`

---

### 🧾 Australian Tax Return Calculator
**Problem** — The ATO offers two WFH deduction methods (fixed rate vs actual cost). Most people don't know which gives them a better outcome.

**Solution** — Jupyter-based calculator that takes your bills, hours, and equipment depreciation, computes both methods in parallel, and tells you which one saves more.

**Impact** — Clear, side-by-side comparison — no spreadsheet wrestling needed.

`Python` `pandas` `Jupyter`

---

## 🧰 Tech Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)

**Data & ML**

![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat&logo=duckdb&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat&logo=huggingface&logoColor=black)

**Cloud & Infra**

![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat&logo=googlecloud&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

---

## ⚡ Off the Clock

🎸 Gibson Les Paul &nbsp;|&nbsp; 📺 Dragon Ball Z &nbsp;|&nbsp; 🎮 Ghost Recon · CoD · C&C Generals Zero Hour &nbsp;|&nbsp; 🎬 War films
