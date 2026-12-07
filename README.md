# Customer Retention & KPI Variance Tracker

📊 **[Launch Interactive Retention & KPI Dashboard](https://p4rastoo.github.io/customer-retention-kpi-tracker/)** — View monthly net retention trends, inspect month-over-month swings, edit or upload CSV data, and export a text executive summary.

## 💡 Executive Summary
* **The Challenge:** Reviewing multi-year monthly subscription and retention records manually makes it slow to spot churn dips, measure net expansion momentum, or pinpoint turning points across reporting periods.
* **The Solution:** A single-pass Python analyzer (`src/analyze_retention.py`) using Python's built-in `csv` and `pathlib` modules alongside an interactive browser dashboard (`index.html`) that processes monthly retention deltas and outputs an executive summary (`reports/retention_executive_summary.txt`).
* **The Value:** Faster, repeatable KPI reporting that highlights cumulative net retention growth, average month-over-month movement, peak expansion months, and sharpest contraction months for account health and retention reviews.

## 🎯 Key Metrics & Capabilities
* **72-Month Sample Ledger (`2021-01` to `2026-12`):** Uses simulated monthly subscription net retention change data (`Month,Net_Retention_Change`) to demonstrate KPI tracking across six full years:
  * **Cumulative Net Retention:** `$174,031.45`
  * **Average Monthly Net Change:** `$2,417.10` (average month-over-month swing: `+$48.27`)
  * **Peak Expansion Month:** `2026-03` (`+$5,365.13`)
  * **Steepest Contraction Month:** `2023-05` (`-$1,834.08`)
* **Zero External Dependencies for Python CLI:** Runs cleanly with standard-library `csv` and `pathlib`.
* **Interactive Browser Exploration:** Supports live row edits, adding/removing months, uploading a custom CSV (`Month,Net_Retention_Change`), resetting sample data, and exporting a `.txt` summary.

## 📁 Repository Structure
```text
customer-retention-kpi-tracker/
├── .github/workflows/static.yml          # GitHub Pages deployment workflow
├── data/raw/monthly_retention_kpis.csv  # 72-month sample retention delta dataset
├── reports/retention_executive_summary.txt
├── src/analyze_retention.py              # Single-pass Python KPI summary generator
├── index.html                          # Interactive browser dashboard
└── README.md
