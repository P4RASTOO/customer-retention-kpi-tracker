# Monthly P&L Variance Analyzer

> 📊 **[Launch Interactive P&L Variance Analyzer](https://p4rastoo.github.io/monthly_p_l_variance_analyzer_executive_report/monthly_p_l_variance_analyzer_executive_report.html#analyzer)** — Click to open the live interactive report in your browser (view charts, test sample or custom CSV data, edit numbers, and export a summary).

## 💡 Project Snapshot (For Non-Technical Readers)
* **The Challenge:** Reviewing multi-year monthly profit-and-loss records by hand to spot trends, big swings, and overall totals is slow and easy to miscalculate.
* **The Solution:** A lightweight Python script (`src/analyze_pnl.py`) and an interactive web report that read monthly financial rows, calculate key totals and month-to-month changes automatically, and produce a clean summary.
* **The Value:** Faster, more consistent financial reporting with clear visibility into growth milestones and sharp downturns.

## 🎯 Skills & Capabilities Demonstrated
* **Financial & Data Accuracy:** Tracks total months analyzed, cumulative net profit/loss, average monthly change, largest monthly gain, and steepest monthly drop.
* **Workflow Automation:** Replaces repetitive manual checking with a repeatable single-pass process using Python's built-in `csv` and `pathlib` modules (no extra packages needed).
* **Executive Communication:** Turns raw row-by-row records into a concise text summary (`reports/pnl_executive_summary.txt`) and an easy-to-explore visual dashboard.

## 📖 How It Works: From Raw Ledger Chaos to Executive Clarity

### 1. The Ordinary World
Every month, financial performance sits locked inside a static CSV ledger (`monthly_pnl.csv`)—row after row of dates and net profit/loss figures. On the surface, the numbers exist, yet leadership has no immediate view of cumulative trajectory, monthly volatility, or the exact turning points that shaped the fiscal period.

### 2. The Call to Adventure
Manually scrolling through multi-year profit and loss records to calculate month-over-month swings is slow, repetitive, and prone to human error. The mission was clear: build a lightweight, automated Python pipeline capable of reading raw ledger rows once and turning them into decision-ready financial insights.

### 3. Crossing the Threshold
Using Python's standard library (`csv` and `pathlib`), the script opens the ledger stream without external dependencies or heavy memory overhead. It skips the header row, anchors on the opening period as its baseline (`previous_pnl`), and steps into the chronological loop.

### 4. Trials, Volatility & Turning Points
As the pipeline traverses each reporting period, it tracks the shifting financial terrain in a single pass:
* **Cumulative Performance (`cumulative_net_pnl`):** Aggregates net profit and loss across all months.
* **Month-over-Month Momentum (`mom_variances`):** Measures the exact dollar delta between consecutive periods.
* **Peak Inflection Points:** Captures both the strongest single-month surge (`peak_monthly_gain`) and the sharpest downturn (`steepest_monthly_drop`).

### 5. The Return with the Elixir
At the end of the run, raw rows resolve into a concise executive summary (`reports/pnl_executive_summary.txt`) highlighting total months analyzed, cumulative net P&L, average monthly variance, and the exact months of peak gain and loss—turning raw accounting records into actionable clarity.

---

## 📁 Project Structure

```text
pnl-variance-analyzer/
├── data/
│   └── raw/
│       └── monthly_pnl.csv
├── reports/
│   └── pnl_executive_summary.txt
├── src/
│   └── analyze_pnl.py
└── README.md
