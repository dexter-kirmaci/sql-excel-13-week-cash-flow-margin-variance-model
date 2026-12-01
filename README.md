[13-Week-Cash-Flow-and-Margin-Variance-Model.xlsx.xlsx](https://github.com/user-attachments/files/35656343/13-Week-Cash-Flow-and-Margin-Variance-Model.xlsx.xlsx)

# SQL & Excel 13-Week Cash-Flow & Margin Variance Model

An end-to-end SQL data aggregation, monthly budget-vs-actual margin variance analysis, and 13-week rolling direct cash-flow forecast built for a Metro Vancouver strata and exterior maintenance firm (**Pacific Coast Exterior Care Ltd.** — *illustrative sample case study*).

> **Disclaimer:** All company names, job logs, and financial figures in this repository are fictional and created strictly for portfolio demonstration and financial modeling illustration.

---

## Executive Summary & Key Findings

* **SQL-to-Ledger Tie-Out (`$0.00` Variance):** Reconciled **63 October jobs** totaling **$68,500.00 in revenue** via SQL `GROUP BY` service-line aggregation directly into a 285-formula Excel financial model with built-in automated `PASS` checks.
* **Margin Leak Diagnosis (`-11.8 pts`):** Pinpointed an **11.8-percentage-point gross margin drop** in *Residential Roof & Gutter* (**36.2% actual vs. 48.0% budget**) driven by subcontractor overtime and chemical waste, while *Commercial Strata* expanded to a **54.5% gross margin**.
* **Profit Recovery Simulation (`+$41,400/yr`):** Built an interactive What-If scenario lever (+8% residential quote floor, overtime cap, and bulk chemical rebate) modeling **+$3,450.00/mo (+$41,400.00/yr)** in recovered gross profit and lifting overall company gross margin from **46.8% to 51.8%**.
* **13-Week Cash Runway (`$42,000` → `$98,450`):** Modeled weekly cash inflows and outflows incorporating bi-weekly payroll/WorkSafeBC (WCB), monthly fixed overhead, 4-week CRA GST tax-vault transfers, and a 50% emergency-job deposit policy that unlocks **$5,900.00 in immediate working capital**.

---

## Technical Architecture & Stack

* **SQL (PostgreSQL / Standard SQL):** Raw job-level table aggregation, service-line revenue/COGS grouping, and variance tie-out checks.
* **Microsoft Excel (285 Live Formulas):** Dynamic `SUMIFS`, `INDEX/MATCH`, variance bridges, interactive What-If sensitivity toggles, and automated `$0.00` reconciliation audit flags (`PASS` / `FAIL`).

---

## Repository Contents

* `model/` — Formula-linked Excel workbook (`.xlsx`) containing Executive Summary, Budget vs. Actuals, Service-Line Variance Bridge, What-If Recovery Model, and 13-Week Cash Forecast tabs.
* `sql/` — SQL aggregation and reconciliation scripts (`.sql`) used to validate job-level totals against the general ledger.
* `assets/` — High-resolution dashboard and model screenshots.

---

## Author

**Dexter Kirmaci**  
Founder, [Kirmaci Advisory](https://netlify.app) | QuickBooks Online ProAdvisor (Level 1 & 2) | BCIT BITMAN  
*Burnaby, BC, Canada*
