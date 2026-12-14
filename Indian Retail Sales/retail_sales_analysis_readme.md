# Retail Sales Performance & Customer Analytics (2020–2024)

An end-to-end data analytics project evaluating **4,310 retail transactions** across product categories, regions, payment methods, and customer segments using **Python (Pandas, Matplotlib, Seaborn)**, **SQL (`sqlite3`)**, and **Tableau**.

* **Dataset Source:** [Kaggle — Retail Sales Dataset](https://www.kaggle.com/datasets/satyakidas07/retail-sales-dataset)
* **Tools & Stack:** Python 3, Pandas, NumPy, Matplotlib/Seaborn, SQLite (`sqlite3`), Tableau Desktop/Public, PowerPoint

---

## 1. Business Objectives

This analysis addresses four core commercial questions:
1. **Category Economics:** Which product categories drive top-line revenue versus bottom-line profit margin, and where are return rates highest?
2. **Regional Performance:** How do sales, profit, and fulfillment speed (`days_to_ship`) compare across regions?
3. **Payment & Ticket Size Behavior:** Which payment methods generate the highest transaction frequency versus the highest Average Order Value (AOV)?
4. **Order Lifecycle & Trends:** How has annual revenue evolved from 2020 to 2024, and what share of orders are lost to returns and cancellations?

---

## 2. Dataset Overview & Data Cleaning Summary

The raw dataset (`retail_sales_dataset.csv`) contains **4,310 rows and 21 columns** spanning **2020–2024**. Before running SQL queries or building visuals, the Python EDA pipeline resolved several data quality issues:

| Data Quality Check | Raw Finding | Remediation Applied |
| :--- | :--- | :--- |
| **Blank Records** | 30 rows completely missing `order_id` and core fields | Dropped rows where `order_id` is null |
| **Duplicate Rows** | 109 exact duplicate records | Removed exact duplicates, leaving **4,200 unique orders** |
| **Inconsistent Casing** | `gender` (`Male`, `male`, `m`, `F`, etc.) & `order_status` (`Delivered`/`delivered`) | Standardized `gender` into `Male`/`Female`/`Other` and title-cased `order_status` |
| **Outliers & Invalid Values** | `age` outside `[10, 100]` (96 rows), `quantity` outside `[1, 100]` (26 rows), negative `shipping_cost` (2 rows), invalid `days_to_ship` (11 rows) | Replaced out-of-range numeric entries with `NaN` so summary averages are not skewed |
| **Date Formatting** | 267 rows with non-ISO date formatting | Parsed `order_date` with `pd.to_datetime(..., errors="coerce")` and flagged unparsed dates for multi-format parsing |

---

## 3. Key Insights & Business Results (`sqlite3` Analysis)

Across the **4,200 cleaned orders**:
* **Total Revenue:** `$264,269,804.54`
* **Total Profit:** `$49,519,155.07` (**18.74%** overall profit margin)
* **Average Order Value (AOV):** `$62,921.38`
* **Average Customer Satisfaction (CSAT):** `3.02 / 5.00`
* **Fulfillment Breakdown:** **65.02%** Delivered (`2,731`), **14.57%** Returned (`612`), **8.24%** Cancelled (`346`), **7.79%** Shipped (`327`), and **4.38%** Pending (`184`)

### A. Category Revenue vs. Margin Trade-Off
| Product Category | Orders | Total Sales | Total Profit | Profit Margin | Avg CSAT | Return Rate |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Electronics** | 608 | $155,642,577.57 | $19,107,476.57 | 12.28% | 3.00 | 15.79% |
| **Furniture** | 576 | $56,709,203.03 | $16,005,733.05 | 28.22% | 3.03 | 13.72% |
| **Sports** | 614 | $31,686,665.48 | $6,991,123.66 | 22.06% | 2.91 | 15.47% |
| **Clothing** | 632 | $11,563,735.75 | $4,181,201.35 | 36.16% | 3.06 | 13.92% |
| **Beauty** | 601 | $3,881,088.85 | $1,748,717.37 | 45.06% | 3.04 | 13.81% |
| **Books** | 562 | $3,777,514.03 | $1,405,701.75 | 37.21% | 3.11 | 13.52% |
| **Groceries** | 607 | $1,009,019.83 | $79,201.32 | 7.85% | 2.98 | 15.65% |

* **Insight:** **Electronics** drives **58.9%** of total revenue (`$155.64M`) but operates at a lower margin (**12.28%**) and the highest return rate (**15.79%**). Conversely, **Beauty** (**45.06%**), **Books** (**37.21%**), and **Clothing** (**36.16%**) generate 3x higher margins on smaller basket sizes.

### B. Regional Performance
| Region | Orders | Total Sales | Total Profit | Avg Days to Ship |
| :--- | ---: | ---: | ---: | ---: |
| **South** | 866 | $73,519,093.83 | $13,261,974.24 | 5.48 |
| **North** | 848 | $53,613,030.16 | $10,377,562.06 | 5.42 |
| **East** | 833 | $48,501,551.85 | $8,733,415.56 | 5.58 |
| **West** | 869 | $47,962,618.16 | $8,862,052.09 | 5.57 |
| **Central** | 784 | $40,673,510.54 | $8,284,151.12 | 5.54 |

* **Insight:** **South** leads all regions in revenue (`$73.52M`) despite having nearly identical order volume to **West** (`866` vs. `869` orders), reflecting stronger big-ticket demand in the South while shipping times remain uniform (`~5.4–5.6 days`) nationwide.

### C. Payment Method Behavior
* **High-Ticket Driver:** **EMI** generates the highest total revenue (`$63.22M`) and highest AOV (`$92,559.23`), making financing critical for high-value Electronics and Furniture purchases.
* **High-Frequency Driver:** **UPI** leads in transaction volume (**749 orders**, `17.83%` share) with a lower AOV (`$52,371.93`).

### D. Multi-Year Trajectory
* Annual sales (across ISO-parsed dates) rose from **$39.07M** (2020) to **$54.04M** (2021), dipped to **$47.43M** (2022), peaked at **$60.75M** (2023), and recorded **$46.98M** (2024).

---

## 4. Strategic Recommendations

1. **Bundle High-Margin Categories with Electronics:** Cross-sell **Beauty**, **Clothing**, and **Books** (36%–45% margins) alongside **Electronics** orders to lift blended gross margin without relying solely on hardware discounts.
2. **Target Return Reduction in Electronics & Sports:** Audit product descriptions, sizing/spec clarity, and packaging quality for **Electronics** (`15.79%` return rate) and **Sports** (`15.47%` return rate, lowest CSAT at `2.91`).
3. **Expand Zero-Cost EMI Promotions:** Because **EMI** orders average `$92.56K` (+47% above overall AOV), promoting EMI options in **West** and **Central** regions can help close the revenue gap with **South**.
4. **Enforce Ingestion Validation Rules:** Add schema checks at data capture to prevent duplicate `order_id`s, negative quantities/ages, and mixed date formats.

---

## 5. Tableau Dashboard Architecture

The interactive Tableau dashboard (`tableau/retail_sales_dashboard.twbx`) connects directly to the cleaned SQLite export (`data/retail_sales_cleaned.csv`) and includes:
* **Executive KPI Banner:** Total Sales, Total Profit, Profit Margin %, AOV, Return Rate %, and Avg CSAT.
* **Category Profitability Matrix:** Side-by-side comparison of Revenue, Profit Margin %, and Return Rate by `product_category`.
* **Time-Series & Order Lifecycle:** Annual/monthly sales trend line paired with order status distribution (`Delivered`, `Returned`, `Cancelled`, `Shipped`, `Pending`).
* **Regional & Payment Breakdown:** Geographic revenue comparison and AOV vs. order count by `payment_method`.
* **Interactive Filters:** Global filters for `Order Date`, `Product Category`, `Region`, `Payment Method`, and `Gender`.

---

## 6. Repository Structure & How to Run

```text
retail-sales-analysis/
├── data/
│   ├── retail_sales_dataset.csv       # Raw Kaggle dataset
│   ├── retail_sales_cleaned.csv       # Cleaned dataset exported for Tableau
│   └── retail_sales.db                # SQLite database generated by Python
├── notebooks/
│   └── 01_eda_and_cleaning.ipynb      # Data profiling, cleaning, and EDA charts
├── sql/
│   └── business_queries.sql           # Analytical SQL queries run on sqlite3
├── tableau/
│   └── retail_sales_dashboard.twbx    # Tableau workbook
├── presentation/
│   └── retail_sales_insights.pptx     # Executive summary slide deck
├── visuals/
│   └── retail_sales_eda_overview.png  # Summary EDA chart
└── README.md
```

### Quickstart
1. **Clone the repository & install dependencies:**
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
2. **Run the Python EDA & cleaning pipeline** (`notebooks/01_eda_and_cleaning.ipynb`) to generate `data/retail_sales.db` and `data/retail_sales_cleaned.csv`.
3. **Execute SQL queries** against `data/retail_sales.db` using `sqlite3` or Python's `sqlite3` module via `sql/business_queries.sql`.
4. **Open `tableau/retail_sales_dashboard.twbx`** in Tableau Public/Desktop to explore the interactive views.