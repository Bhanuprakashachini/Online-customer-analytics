# Online Retail II — Customer Analytics Pipeline

An end-to-end analytics project on the [UCI Online Retail II dataset](https://archive.ics.uci.edu/dataset/502/online-retail-ii) covering Dec 2009–Dec 2011. Built a full data cleaning pipeline, RFM segmentation, cohort retention analysis, MRR decomposition, and an interactive Power BI executive dashboard.

---

## Project Highlights

| Metric | Value |
|---|---|
| Total Revenue | £16.36M |
| Unique Customers | 5,864 |
| Churn Rate | 40.7% |
| Avg Revenue / Customer | £2,787 |
| Month-1 Retention | 35.3% |

---

## Key Findings

**Retention is the critical problem.** Month-1 retention was only 35.3% — nearly two-thirds of first-time buyers never returned. Monthly churn among active customers ran 60–64%.

**Revenue is highly concentrated.** The top 10% of customers drove ~63% of revenue. Champions (21.4% of base) were the dominant revenue engine.

**High-ROI segments identified:**
- **At Risk (581 customers)** — strong history, declining recency → win-back campaign
- **Potential Loyalists (715)** — recent buyers trending upward → second-purchase incentives
- **Lost + Hibernating (1,748)** → one final win-back, then suppress

---

## Pipeline

```
Raw Data (1.07M rows)
    ↓ Data_Cleaning.ipynb   → online_retail_clean.csv (797K rows)
    ↓ EDA.ipynb             → MRR tables, cohort retention, customer monthly
    ↓ EDA_1.ipynb           → RFM scores, customer_table.csv
    ↓ month_fact.ipynb      → monthly_fact.csv (validated for Power BI)
    ↓ Power BI              → Executive Dashboard
```

---

## Data Cleaning Summary

Started with 1,067,371 raw rows. Key transformations:

- Dropped 34,335 exact duplicates and 235,151 rows with missing Customer IDs (22%)
- Flagged (not dropped) cancellations, free items, and non-product transactions for flexible downstream filtering
- Standardized country names (EIRE → Ireland, RSA → South Africa, etc.)
- Excluded non-product stock codes: POST, DOT, M, D, S, C2, BANK CHARGES, AMAZONFEE, PADS

**Final clean dataset:** 797,885 rows, 12 columns

---

## RFM Segmentation

Scored all customers on Recency, Frequency, and Monetary (1–5 scale each). Mapped to 8 segments:

| Segment | Count | % of Base |
|---|---|---|
| Champions | 1,254 | 21.4% |
| Potential Loyalists | 715 | 12.2% |
| Loyal | 604 | 10.3% |
| At Risk | 581 | 9.9% |
| New Customers | 240 | 4.1% |
| Hibernating | 795 | 13.6% |
| Lost | 953 | 16.3% |
| Other | 722 | 12.3% |

Churn threshold: no purchase within **180 days** of dataset end (Dec 9, 2011), reflecting the wholesale purchase cycle.

---

## Power BI Dashboard

Single 16×9 canvas with four KPI cards and four charts:

- **Customer Status Donut** — Active vs. Churned split
- **Segment Value Map** — Bubble scatter: customer count vs. avg revenue per customer
- **Revenue Concentration (Pareto)** — Top 10% = ~63% of revenue
- **Revenue Trend** — Monthly revenue across 24 months (partial final month trimmed)

Two slicers: **Segment** (multi-select) and **Country** (filter rail).

---

## Tech Stack

`Python 3.12` · `pandas` · `numpy` · `Jupyter Notebook` · `Power BI Desktop` · `Git` · `CSV`

---

## How to Run

```bash
pip install pandas numpy jupyter
```

Run notebooks in order:
1. `Data_Cleaning.ipynb`
2. `EDA.ipynb`
3. `EDA_1.ipynb`
4. `month_fact.ipynb`

Then open `Visualization/power_bi_viz.pbix` in Power BI Desktop and refresh data sources pointing to `/cleaned data/`.

---

## Caveats

- 22% of raw rows had no Customer ID and were excluded → reported £16.36M understates total company revenue
- Predicted LTV is an annualized run-rate estimate, not a probabilistic CLV model
- The 180-day churn threshold should be validated with the business before operationalizing

---
