# 🛒 Retail & Marketing Analytics — End-to-End Customer Analytics Project

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-2.0-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3-F7931E?logo=scikitlearn&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-5.15-3F4F75?logo=plotly&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

An end-to-end analytics pipeline that takes 10,000 raw retail transactions all the way to
boardroom-ready insight: data cleaning → exploratory analysis → customer segmentation (two
methods) → cohort retention → market basket analysis → CLV modeling → KPI reporting &
executive summary. Five notebooks, one continuous analytical narrative.

> **Note on data:** This project uses a **synthetically generated retail transaction dataset**
> (10,000 orders, 1,986 customers, Jan 2022–Feb 2023), built to simulate realistic retail
> behavior for portfolio purposes — it is not real company data. The pipeline, methods, and
> code are what's being demonstrated, and apply directly to a real transactional dataset.

---

## Business Questions Answered
- Which customers drive the most revenue, and which are at risk of churn?
- What is each customer worth over their lifetime, and how does that compare to acquisition cost?
- Which product categories, regions, and product combinations perform best?
- How healthy is retention, month over month, cohort over cohort?
- What should leadership prioritize in the next 30 / 90 / 180 days?

## Headline Numbers

| Metric | Value |
|---|---|
| Total Revenue | $1,078,670.98 |
| Total Orders | 10,000 |
| Total Customers | 1,986 |
| Repeat Customer Rate | 96.3% |
| Customer Retention Rate | 89.1% |
| Average CLV | $7,521.29 |
| CLV : CAC Ratio | 150.4x |
| Avg Order Value | $107.87 |

---

## Sample Results

| Monthly Revenue Trend | RFM Customer Segments |
|---|---|
| ![Monthly Revenue Trend](outputs/figures/key_visuals/monthly_revenue_trend.png) | ![RFM Segments](outputs/figures/key_visuals/rfm_segments.png) |

| Revenue by Category | K-Means Customer Clusters |
|---|---|
| ![Revenue by Category](outputs/figures/key_visuals/revenue_by_category.png) | ![Customer Segments](outputs/figures/key_visuals/customer_segments.png) |

More charts — including 3D cluster visualizations and a segment revenue sunburst —
are in [`outputs/figures/interactive/`](outputs/figures/interactive/) (open the `.html`
files in a browser for full interactivity).

---

## Project Pipeline

Each notebook builds on the last — run them in order for the full story.

| # | Notebook | What it does | Key output |
|---|---|---|---|
| 01 | `data_acquisition_and_setup` | Generates/loads the transaction dataset, initial structure & quality inspection | `01_initial_inspection_report.txt` |
| 02 | `data_preprocessing` | Missing values, duplicates, IQR outlier treatment, 26 engineered features (time, revenue, delivery, customer) | `cleaned_retail_sales.csv`, `02_cleaning_report.txt` |
| 03 | `exploratory_data_analysis` | Univariate/bivariate/time-series analysis, category & regional performance, correlation analysis | `03_eda_key_findings.txt`, 6 charts |
| 04 | `customer_segmentation_and_advanced_analytics` | RFM scoring, K-Means clustering (elbow + silhouette validated), cohort retention, market basket analysis, CLV modeling | `rfm_analysis.csv`, `customer_segments.csv`, `customer_clv.csv`, `cohort_retention.csv` |
| 05 | `kpi_reporting_and_executive_summary` | KPI framework, monthly/category/regional KPI tables, executive summary with strategic recommendations | `executive_summary.txt`, `kpi_summary.csv` |

## Methodology Deep-Dive

**Data Cleaning** — missing values imputed, 0 duplicates found, outliers treated with
IQR-based winsorization on Sales/Quantity/Profit, memory footprint optimized to 6.48MB (11% reduction).

**Customer Segmentation — two approaches, cross-validated:**

1. **RFM Scoring** (Recency, Frequency, Monetary) → 7 classic marketing segments:

   | Segment | Customers |
   |---|---|
   | About to Sleep | 446 |
   | Loyal Customers | 401 |
   | Champions | 353 |
   | At Risk | 344 |
   | New Customers | 289 |
   | Promising | 93 |
   | Potential Loyalists | 60 |

2. **K-Means Clustering** on behavioral features, with the number of clusters (*k*) chosen
   using the elbow method, silhouette score, and Davies-Bouldin index together — silhouette
   score peaked at *k=2* (0.38), confirming two statistically distinct value tiers:

   ![Cluster Validation](outputs/figures/18_optimal_clusters.png)

   | Cluster | Customers | Revenue Share | Avg Purchase Frequency |
   |---|---|---|---|
   | VIP Customers | 924 (46.5%) | 66.2% | 6.89 orders |
   | At Risk | 1,062 (53.5%) | 33.8% | 3.42 orders |

**Cohort Retention** — month-by-month retention tracked for every acquisition cohort from
Jan 2022 onward, revealing a consistent ~25–35% steady-state retention after month 1:

![Cohort Retention](outputs/figures/23_cohort_retention.png)

**Market Basket Analysis** — association rule mining (Apriori, via `mlxtend`) on product
co-purchase patterns to surface cross-sell opportunities.

**CLV Modeling** — customer lifetime value estimated from historical purchase behavior
(revenue, frequency, lifespan), benchmarked against an assumed $50 CAC.

## Category & Regional Performance

| Category | Revenue | Revenue Share | Orders |
|---|---|---|---|
| Electronics | $328,422.71 | 30.5% | 3,029 |
| Office Supplies | $321,280.86 | 29.8% | 2,949 |
| Furniture | $214,958.03 | 19.9% | 2,011 |
| Clothing | $214,009.37 | 19.8% | 2,011 |

| Region | Revenue | Revenue Share | Customer Penetration |
|---|---|---|---|
| East | $318,581.37 | 29.5% | 78.2% |
| Central | $275,688.18 | 25.6% | 72.3% |
| West | $272,330.96 | 25.3% | 72.3% |
| South | $212,070.47 | 19.7% | 63.3% |

## Business Recommendations
*(from the generated executive summary — `outputs/reports/executive_summary.txt`)*

**Immediate (0–30 days):** launch a loyalty program for VIP customers; start a win-back
campaign targeting the At Risk segment (53.5% of customers, only 33.8% of revenue — the
single highest-leverage group in the dataset).

**Short-term (2–3 months):** personalized email campaigns by RFM segment; test dynamic
pricing; expand offerings in top-performing categories.

**Long-term (6–12 months):** predictive churn model; recommendation engine; formal customer
success program.

## Tech Stack

| Layer | Tools |
|---|---|
| Data manipulation | pandas, NumPy |
| Statistics | SciPy |
| Machine learning | scikit-learn (K-Means, PCA) |
| Market basket analysis | mlxtend (Apriori) |
| Visualization | Matplotlib, Seaborn, Plotly |
| Environment | Jupyter Notebook |

## Project Structure
```
Retail-Marketing-Analysis/
├── data/
│   ├── raw/                       # Source transaction data
│   └── processed/                 # Cleaned data + RFM, clusters, CLV, KPIs
├── notebooks/
│   ├── 01_data_acquisition_and_setup.ipynb
│   ├── 02_data_preprocessing.ipynb
│   ├── 03_exploratory_data_analysis.ipynb
│   ├── 04_customer_segmentation_and_advanced_analytics.ipynb
│   └── 05_kpi_reporting_and_executive_summary.ipynb
├── outputs/
│   ├── figures/
│   │   ├── key_visuals/           # Headline charts (embedded above)
│   │   └── interactive/           # Plotly HTML — open in browser
│   └── reports/                   # Text/CSV summary reports
├── docs/
│   └── data_dictionary.csv
├── requirements.txt
└── README.md
```

## How to Run
```bash
git clone https://github.com/<your-username>/Retail-Marketing-Analysis.git
cd Retail-Marketing-Analysis
pip install -r requirements.txt
jupyter notebook notebooks/01_data_acquisition_and_setup.ipynb
```
Run notebooks 01 → 05 in order; each one reads the previous notebook's output from `data/processed/`.

## Author
**Megha Kelvi** — aspiring data analyst, focused on turning raw data into decisions through analytics, visualization, and applied ML.
