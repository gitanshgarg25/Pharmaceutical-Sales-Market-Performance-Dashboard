# Pharmaceutical Sales & Market Performance Dashboard

A commercial analytics portfolio project analyzing **36 months (`2022–2024`) of modeled Medicare Part D-style gross drug spending, prescription claims, and dosage units** across 8 flagship drugs, 4 major manufacturers (**Amgen, Merck, Bristol Myers Squibb, AbbVie**), 4 therapeutic categories, and 10 U.S. states. Engineered with a **SQLite star schema** and visualized in an interactive **Tableau packaged workbook (`.twbx`)**.

![Tableau](https://img.shields.io/badge/BI-Tableau%20(.twbx)-E97627?logo=tableau&logoColor=white)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Star%20Schema%20%26%20Window%20Functions-336791)
![Excel](https://img.shields.io/badge/Data-Excel%20(.xlsx)-217346?logo=microsoftexcel&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

> **Data Scope & Transparency Note**
> - The source dataset ([Pharma_Market_Dataset_Tableau.xlsx](Pharma_Market_Dataset_Tableau.xlsx)) contains **modeled/simulated Medicare Part D-style gross spending data** (`2022-01-01` to `2024-12-01`, `2,880` rows, `0` nulls). Note that the header comment in `queries.sql` references `2022`, whereas the workbook itself spans **2022–2024 (36 months)**.
> - All dollar values represent **gross spending** (`Total_Spending`). The dataset does **not** include rebates, chargebacks, co-pay assistance, or net-payout / Gross-to-Net (GTN) tables.
> - **Interactive Tableau Workbook:** Download and open [Pharmaceutical Sales & Market Performance Dashboard.twbx](Pharmaceutical%20Sales%20%26%20Market%20Performance%20Dashboard.twbx) in Tableau Desktop or Tableau Public Desktop.

---

## Table of Contents

- [Business Problem](#business-problem)
- [Project Objectives](#project-objectives)
- [Dataset Overview](#dataset-overview)
- [SQL Database Architecture & Star Schema](#sql-database-architecture--star-schema)
- [SQL Techniques & Analytical Queries](#sql-techniques--analytical-queries)
- [Key Metrics & Verified Findings](#key-metrics--verified-findings)
- [Tableau Dashboard & Visualizations](#tableau-dashboard--visualizations)
- [Commercial Recommendations](#commercial-recommendations)
- [Repository Structure](#repository-structure)
- [Reproduction Instructions](#reproduction-instructions)
- [Limitations, Data Notes & Future Improvements](#limitations-data-notes--future-improvements)

---

## Business Problem

Commercial Analytics and Market Access teams need a consistent view of **gross spending, claim volume, unit economics (`Cost per Claim`), therapeutic mix, and geographic concentration** across competing pharmaceutical portfolios. Fragmented spreadsheets make it difficult to reconcile executive KPIs against underlying drug- and state-level trends.

This project addresses that gap by building a single **SQL-validated star schema** reconciled directly to a **Tableau commercial dashboard** — verifying, for example, that SQL totals match Tableau's **`$27.32B`** gross spending and **`$1,243`** average cost-per-claim KPI cards.

---

## Project Objectives

1. **Standardize pharmaceutical spend data** into a normalized star schema (`Fact_Spending`, `Dim_Drug`, `Dim_Manufacturer`).
2. **Benchmark unit economics** (`Cost per Claim` and `Cost per Dosage Unit`) across all 8 flagship therapies.
3. **Measure therapeutic-category and manufacturer concentration** using SQL aggregations and ranking functions.
4. **Identify top-spending states per drug** to inform field sales and market access focus.
5. **Track monthly (`MoM`) and annual (`YoY`) spending trends** across `2022–2024`.
6. **Provide an interactive Tableau workbook** combining KPI cards, drug-level bars, and a U.S. state choropleth map with cross-filtering.

---

## Dataset Overview

Source file: [Pharma_Market_Dataset_Tableau.xlsx](Pharma_Market_Dataset_Tableau.xlsx) — 3 sheets (`Fact_Spending`, `Dim_Drug`, `Dim_Manufacturer`), **`0` missing values**:

| Dimension | Coverage in Dataset |
| :--- | :--- |
| **Date Range** | `2022-01-01` to `2024-12-01` (`36` monthly periods) |
| **Fact Granularity** | `1` row per `Month × Drug × State` (`36 × 8 × 10 = 2,880` rows) |
| **Flagship Drugs (`8`)** | `Enbrel`, `Humira`, `Otezla` *(Immunology)*; `Prolia` *(Bone Health)*; `Eliquis`, `Repatha` *(Cardiovascular)*; `Keytruda`, `Xgeva` *(Oncology)* |
| **Manufacturers (`4`)** | `Amgen` (`5` drugs), `AbbVie` (`1`), `Bristol Myers Squibb` (`1`), `Merck` (`1`) |
| **States (`10`)** | `CA`, `FL`, `GA`, `IL`, `MI`, `NC`, `NY`, `OH`, `PA`, `TX` |
| **Measures** | `Total_Spending` (USD gross), `Total_Claims`, `Dosage_Units` |

See [Data_dictionary.md](Data_dictionary.md) for column-level definitions and sample records.

---

## SQL Database Architecture & Star Schema

Defined in [schema.sql](schema.sql):

```mermaid
erDiagram
    Dim_Drug ||--o{ Fact_Spending : "Drug_ID"
    Dim_Manufacturer ||--o{ Fact_Spending : "Manufacturer_ID"

    Dim_Drug {
        INTEGER Drug_ID PK
        TEXT Brand_Name
        TEXT Generic_Name
        TEXT Therapeutic_Category
    }

    Dim_Manufacturer {
        INTEGER Manufacturer_ID PK
        TEXT Manufacturer
    }

    Fact_Spending {
        TEXT Date
        INTEGER Drug_ID FK
        INTEGER Manufacturer_ID FK
        TEXT State
        REAL Total_Spending
        INTEGER Total_Claims
        INTEGER Dosage_Units
    }
```

---

## SQL Techniques & Analytical Queries

Implemented in [queries.sql](queries.sql) (SQLite dialect). Every query below was executed directly against the 3 Excel sheets loaded into SQLite to verify all numbers in this README:

| Query # | Business Question | Actual SQL Techniques Used |
| :---: | :--- | :--- |
| **1** | Cost per Claim by drug | `JOIN`, `GROUP BY`, `SUM()`, `ROUND()`, floating-point ratio (`* 1.0`) |
| **2** | Market share by therapeutic category | `JOIN`, `GROUP BY`, scalar subquery percentage denominator |
| **3** | Top-spending state per drug | `JOIN`, `GROUP BY`, subquery, `RANK() OVER (PARTITION BY Brand_Name ORDER BY SUM(...) DESC)` |
| **4** | Month-over-month spending trend | `strftime('%Y-%m', Date)`, `GROUP BY`, `LAG() OVER (ORDER BY Month)` |
| **5** | Manufacturer market share & rank | `JOIN`, `GROUP BY`, scalar subquery, `RANK() OVER (ORDER BY SUM(...) DESC)` |

*(Note: `queries.sql` uses subqueries and window functions rather than `WITH` CTEs.)*

---

## Key Metrics & Verified Findings

### Portfolio Totals (SQLite = Tableau Reconciliation)

| Metric | SQLite Verified Value | Tableau KPI Card |
| :--- | ---: | ---: |
| **Total Gross Spending** | `$27,322,070,270` (`$27.32B`) | `27,322,070,270` |
| **Total Prescription Claims** | `21,983,587` (`21.98M`) | `21,983,587` |
| **Total Dosage Units** | `1,128,068,668` (`1.13B`) | — |
| **Overall Cost per Claim** | `$1,242.84` | `1,243` |
| **Overall Cost per Dosage Unit** | `$24.22` | — |

### 1. Drug-Level Performance & Unit Economics (`queries.sql` Q1 & Q3)

| Brand | Generic | Therapeutic Category | Manufacturer | Gross Spending | Claims | Cost / Claim | Top State |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | :---: |
| **Keytruda** | Pembrolizumab | Oncology | Merck | `$3.57B` | `2.77M` | `$1,289.49` | `TX` (`$513.9M`) |
| **Otezla** | Apremilast | Immunology | Amgen | `$3.56B` | `2.84M` | `$1,252.86` | `CA` (`$484.0M`) |
| **Eliquis** | Apixaban | Cardiovascular | Bristol Myers Squibb | `$3.56B` | `2.90M` | `$1,228.41` | `FL` (`$481.8M`) |
| **Xgeva** | Denosumab | Oncology | Amgen | `$3.42B` | `2.80M` | `$1,223.84` | `FL` (`$430.2M`) |
| **Enbrel** | Etanercept | Immunology | Amgen | `$3.41B` | `2.76M` | `$1,237.15` | `NY` (`$479.1M`) |
| **Prolia** | Denosumab | Bone Health | Amgen | `$3.31B` | `2.58M` | `$1,281.68` | `CA` (`$436.3M`) |
| **Repatha** | Evolocumab | Cardiovascular | Amgen | `$3.28B` | `2.74M` | `$1,196.14` | `NY` (`$415.8M`) |
| **Humira** | Adalimumab | Immunology | AbbVie | `$3.20B` | `2.59M` | `$1,235.33` | `NY` (`$406.5M`) |

> **Key Finding:** Gross spending (`$3.20B–$3.57B`) and cost per claim (`$1,196–$1,289`) are tightly distributed across all 8 assets in this dataset. *Eliquis* leads claim volume (`2.90M`), while *Keytruda* leads both total gross spend (`$3.57B`) and cost per claim (`$1,289.49`).

### 2. Therapeutic Category Share (`queries.sql` Q2)

| Therapeutic Category | Drugs Included | Gross Spending | Share of Spend |
| :--- | :--- | ---: | ---: |
| **Immunology** | Enbrel, Humira, Otezla | `$10.18B` | **`37.25%`** |
| **Oncology** | Keytruda, Xgeva | `$6.99B` | **`25.60%`** |
| **Cardiovascular** | Eliquis, Repatha | `$6.84B` | **`25.03%`** |
| **Bone Health** | Prolia | `$3.31B` | **`12.12%`** |

Together, **Immunology + Cardiovascular** represent **`62.28%`** of gross portfolio spend.

### 3. Manufacturer Benchmarking (`queries.sql` Q5)

| Rank | Manufacturer | Drugs in Dataset | Gross Spending | Share of Sample |
| :---: | :--- | :---: | ---: | ---: |
| **1** | **Amgen** | `5` (`Otezla`, `Xgeva`, `Enbrel`, `Prolia`, `Repatha`) | `$16.98B` | **`62.16%`** |
| **2** | **Merck** | `1` (`Keytruda`) | `$3.57B` | **`13.08%`** |
| **3** | **Bristol Myers Squibb** | `1` (`Eliquis`) | `$3.56B` | **`13.04%`** |
| **4** | **AbbVie** | `1` (`Humira`) | `$3.20B` | **`11.72%`** |

> **Portfolio-Scope Caveat:** Amgen holds `62.16%` of the sample largely because **5 of the 8 modeled drugs** belong to Amgen, whereas each peer manufacturer is represented by 1 flagship asset. On a *per-drug* average basis, Merck (`$3.57B/drug`) and BMS (`$3.56B/drug`) slightly exceed Amgen (`$3.40B/drug`).

### 4. State-Wise Spending & Cost Efficiency

| State | Gross Spending | Claims | Cost / Claim | Share of Total |
| :---: | ---: | ---: | ---: | ---: |
| **NY** | `$3.42B` | `2.63M` | `$1,299.43` | **`12.50%`** |
| **FL** | `$3.39B` | `2.87M` | `$1,182.98` | **`12.42%`** |
| **CA** | `$3.37B` | `2.83M` | `$1,189.90` | **`12.34%`** |
| **TX** | `$3.34B` | `2.63M` | `$1,269.81` | **`12.22%`** |
| **GA** | `$2.35B` | `1.93M` | `$1,215.78` | `8.59%` |
| **OH** | `$2.34B` | `1.84M` | `$1,268.50` | `8.55%` |
| **MI** | `$2.33B` | `1.84M` | `$1,268.12` | `8.53%` |
| **PA** | `$2.32B` | `1.87M` | `$1,243.21` | `8.51%` |
| **NC** | `$2.31B` | `1.82M` | `$1,266.88` | `8.44%` |
| **IL** | `$2.16B` | `1.73M` | `$1,252.20` | `7.91%` |

The **top 4 states (`NY`, `FL`, `CA`, `TX`)** generate **`49.48%`** of total gross spending. Regional cost-per-claim variance is modest (`$1,182.98` in FL to `$1,299.43` in NY).

### 5. Annual & Month-over-Month Trends (`queries.sql` Q4)

| Year | Gross Spending | Claims | Dosage Units | Cost / Claim | YoY Spend Δ |
| :---: | ---: | ---: | ---: | ---: | ---: |
| **2022** | `$9.25B` | `7.44M` | `379.53M` | `$1,244.35` | — |
| **2023** | `$8.85B` | `7.23M` | `375.16M` | `$1,223.47` | **`-4.39%`** |
| **2024** | `$9.22B` | `7.32M` | `373.38M` | `$1,260.45` | **`+4.25%`** |

- **Monthly range:** Lowest month was **`2024-10`** (`$582.1M`); highest month was **`2024-04`** (`$887.4M`).
- **Largest MoM swings:** Sharpest decline in **`2024-08`** (`-20.47%` MoM); sharpest rebound in **`2024-11`** (`+32.28%` MoM).

---

## Tableau Dashboard & Visualizations

Packaged workbook: [Pharmaceutical Sales & Market Performance Dashboard.twbx](Pharmaceutical%20Sales%20%26%20Market%20Performance%20Dashboard.twbx) (contains `pharma.twb` + embedded Excel source). Calculated field references are documented in [scripts/Calculated_fields](scripts/Calculated_fields), including `Cost per Claim`, `Cost per Dosage Unit`, Fixed-LOD market share (`{FIXED [Date], [State] : SUM([Total_Spending])}`), and `YoY Spending Growth %`.

### Dashboard Overview (`Dashboard 1`)
![Dashboard Overview](assets/dashboard_overview.png)

### Drug Performance & State Map Views
| Drug Performance | State Map (Cross-Filtered) |
| :---: | :---: |
| ![Drug Performance View](assets/Drug_performance_view.png) | ![State View](assets/State_view.png) |

---

## Commercial Recommendations

Further commercial context is captured in [Insights.md](Insights.md).

1. **Prioritize High-Volume Core States:** Focus specialty field-force coverage and market-access resources on **`NY`, `FL`, `CA`, and `TX`**, which contribute nearly half (`49.48%`) of total gross spend — while assigning drug-specific account plans using Q3 top-state rankings (e.g., `TX` for *Keytruda*, `CA` for *Otezla* & *Prolia*, `FL` for *Eliquis* & *Xgeva*, `NY` for *Enbrel*, *Repatha*, & *Humira*).
2. **Track Per-Drug Benchmarks Alongside Portfolio Totals:** Evaluate manufacturer competitiveness on **both** total spend and average spend/claims *per product* to avoid sample-composition bias.
3. **Monitor Cost-per-Claim & Mix Shifts Quarterly:** Track unit-economics movements for payers and Medicare negotiation exposure, flagging any sudden divergence from the `$1,196–$1,289` baseline.
4. **Add Gross-to-Net (GTN) Data Before Commercial Decisions:** Integrate internal rebates, chargebacks, and co-pay assistance feeds in a production setting before treating Medicare Part D gross spend as net manufacturer revenue.

---

## Repository Structure

```text
├── assets/
│   ├── dashboard_overview.png
│   ├── Drug_performance_view.png
│   └── State_view.png
├── scripts/
│   └── Calculated_fields                                   # Tableau calculated fields & LOD formulas
├── Data_dictionary.md                                      # Star schema & field definitions
├── Insights.md                                             # Commercial takeaways & recommendations
├── LICENSE                                                 # MIT License
├── Pharma_Market_Dataset_Tableau.xlsx                      # Source Excel workbook (3 sheets, 2,880 fact rows)
├── Pharmaceutical Sales & Market Performance Dashboard.twbx # Packaged Tableau workbook
├── queries.sql                                             # 5 analytical SQL queries (JOIN, RANK, LAG)
├── schema.sql                                              # SQLite star-schema DDL
└── README.md
```

---

## Reproduction Instructions

### 1. Open the Interactive Tableau Dashboard
1. Clone or download this repository.
2. Open [Pharmaceutical Sales & Market Performance Dashboard.twbx](Pharmaceutical%20Sales%20%26%20Market%20Performance%20Dashboard.twbx) in **Tableau Desktop** or **Tableau Public Desktop**. *(Data is already packaged inside the `.twbx`.)*

### 2. Rebuild & Validate the SQL Layer (SQLite + Python)
```bash
pip install pandas openpyxl
python -c "
import sqlite3, pathlib, pandas as pd
conn = sqlite3.connect('pharma_market.db')
conn.executescript(pathlib.Path('schema.sql').read_text())
for sheet in ['Dim_Manufacturer', 'Dim_Drug', 'Fact_Spending']:
    df = pd.read_excel('Pharma_Market_Dataset_Tableau.xlsx', sheet_name=sheet)
    if 'Date' in df.columns:
        df['Date'] = pd.to_datetime(df['Date']).dt.strftime('%Y-%m-%d')
    df.to_sql(sheet, conn, if_exists='append', index=False)
conn.close()
print('Built pharma_market.db successfully!')
"
sqlite3 -header -column pharma_market.db < queries.sql
```

---

## Limitations, Data Notes & Future Improvements

- **Simulated / modeled dataset:** Reflects Medicare Part D-style gross spending (`2022–2024`) rather than live CMS payout files or net manufacturer revenue.
- **No net payout / rebate fields:** Only gross `Total_Spending`, `Total_Claims`, and `Dosage_Units` exist; GTN waterfalls cannot be computed from this file alone.
- **Existing documentation discrepancies noted during audit:** `Insights.md` previously quoted `$2,000–$3,500/claim` for specialty assets and `queries.sql` header comments mention `2022` only; actual data verifies **`$1,196–$1,289/claim`** across **`2022–2024`**. All figures in this README reflect the verified source workbook and SQLite query outputs.
- **Live Tableau Public link pending:** Publish `Pharmaceutical Sales & Market Performance Dashboard.twbx` via **Tableau Desktop → Server → Tableau Public → Save to Tableau Public** to restore a live public URL.
- **Future improvements:** Add a `Dim_Date` table to the SQL schema, expand to all 50 U.S. states using live CMS Medicare Part D public API extracts, add a monthly trend visual directly inside the Tableau dashboard, and incorporate mock rebate/GTN tiers clearly tagged as synthetic.
