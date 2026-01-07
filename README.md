# PROYECTO_BI_TR

Data cleaning and resolution time analysis for customer support tickets.

---

## Overview

This project analyzes customer support tickets to understand resolution time patterns and operational bottlenecks. It includes reproducible Python cleaning steps, exploratory analysis, and a plan for Power BI dashboards to deliver stakeholder-ready insights.

- **Objective:** Quantify and explain resolution times to improve service efficiency and prioritization.
- **Scope:** Data cleaning, feature enhancement, EDA, and visualization hand-off to Power BI.
- **Artifacts:** Cleaned dataset, Python notebook, requirements, and integration plan.

---

## Data sources and cleaning

Raw and enhanced datasets are versioned in the repository to ensure transparency and reproducibility.

- **Raw file:** `customer_support_tickets.csv`
- **Enhanced file:** `enhanced_customer_support_data.csv`
- **Notebook:** `Practicar_Limpieza.ipynb` (documented cleaning steps and checks)

#### Cleaning highlights

- **Standardization:** Normalized datetime formats, ticket status labels, and agent identifiers.
- **Missing values:** Imputed or flagged based on business logic (e.g., missing close dates).
- **Derived features:** Calculated resolution time, aging buckets, SLA flags, and escalation indicators.
- **Quality checks:** Duplicates removal, outlier review, and schema validation before export.

---

## Resolution time analysis

The analysis focuses on understanding time-to-resolution and the drivers behind variability.

- **Primary metric:** Resolution time (close time minus creation time).
- **Breakdowns:** By priority, channel, agent/team, and issue category.
- **KPIs:** Median resolution time, SLA compliance rate, backlog aging distribution.
- **Insights targets:** Identify quick wins (process changes), high-impact categories, and staffing effects.

---

## Repository structure

- **.venv:** Local virtual environment (excluded from Git).
- **.gitignore:** Tracks files/folders to ignore (e.g., `.venv`).
- **customer_support_tickets.csv:** Raw dataset.
- **enhanced_customer_support_data.csv:** Cleaned and feature-enriched dataset.
- **Practicar_Limpieza.ipynb:** Python notebook for cleaning and exploratory steps.
- **requirements.txt:** Reproducible Python dependencies.
- **README.md:** Project overview and instructions.

---

## Environment setup and reproducibility

Use a virtual environment and the pinned requirements for consistent results.

#### Windows (PowerShell)

1. **Create environment:**
   - `python -m venv .venv`
2. **Activate:**
   - `.venv\Scripts\Activate.ps1`
3. **Install dependencies:**
   - `pip install --upgrade pip`
   - `pip install -r requirements.txt`
4. **Launch Jupyter:**
   - `jupyter notebook` and open `Practicar_Limpieza.ipynb`

#### macOS/Linux (Bash)

1. **Create environment:**
   - `python3 -m venv .venv`
2. **Activate:**
   - `source .venv/bin/activate`
3. **Install dependencies:**
   - `pip install --upgrade pip`
   - `pip install -r requirements.txt`
4. **Launch Jupyter:**
   - `jupyter notebook` and open `Practicar_Limpieza.ipynb`

#### Reproducibility notes

- **Interpreter:** Ensure VS Code uses the `.venv` interpreter for the notebook and scripts.
- **Version pinning:** `requirements.txt` locks versions for consistent runs.
- **Data paths:** Files are relative to repo root; keep names unchanged for seamless execution.

---

## Next steps: Power BI integration

- **Data hand-off:** Use `enhanced_customer_support_data.csv` as the Power BI source.
- **Modeling:** Create measures for median resolution time, SLA compliance, and backlog aging.
- **Dashboards:** 
  - Resolution time trends by priority and channel
  - Agent/team performance distribution
  - Category-level insights with drill-through to ticket lists
- **Governance:** Document refresh cadence, data dictionary, and KPI definitions for stakeholders.

