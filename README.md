# 📊 Enterprise Marketing A/B Testing & Decision Analytics

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/SQL-SQLite_3-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/SciPy-Statistical_Testing-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white" alt="SciPy" />
  <img src="https://img.shields.io/badge/Pandas-Data_Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas" />
  <img src="https://img.shields.io/badge/Status-Production_Ready-brightgreen?style=for-the-badge" alt="Status" />
</p>

<p align="center">
  <b>End-to-End Marketing A/B Testing Framework combining SQL Funnel Analytics (16 Production Queries) and Python Statistical Hypothesis Testing to guide data-driven campaign scaling decisions.</b>
</p>

> [!IMPORTANT]
> ### 🚀 Executive Experiment Decision: **SCALE TEST CAMPAIGN**
> The Test Campaign achieved a **+38.07% relative lift in Conversion Rate** (`6.02%` vs. `4.36%`, *p* < 0.05) and **cut Cost Per Acquisition (CPA) by 44.91%** (`$15.90` vs. `$28.86`) while spending **4.59% less** (`$66,076.77` vs. `$69,254.41`).

---

## 📑 Table of Contents

1. [Executive Summary & Key Metrics](#-executive-summary--key-metrics)
2. [Business Problem](#-business-problem)
3. [System Architecture & Funnel Flow](#%EF%B8%8F-system-architecture--funnel-flow)
4. [Database Schema & ER Diagram](#%EF%B8%8F-database-schema--er-diagram)
5. [SQL Query Catalog (16 Production Queries)](#-sql-query-catalog-16-production-queries)
6. [Python Statistical Hypothesis Engine](#-python-statistical-hypothesis-engine)
7. [Key Insights & Funnel Breakdown](#-key-insights--funnel-breakdown)
8. [Repository Structure](#-repository-structure)
9. [Quickstart & Execution Guide](#-quickstart--execution-guide)
10. [Business Recommendations](#-business-recommendations)
11. [Repository & Credits](#-repository--credits)

---

## 📈 Executive Summary & Key Metrics

Across a **30-day controlled experiment**, campaign performance was evaluated from ad impression to completed purchase (`campaign_performance`, `experiment_assignments`, and `funnel_events`):

| Metric | Control Campaign | Test Campaign | Lift / Delta | Winner |
| :--- | :---: | :---: | :---: | :---: |
| **Total Spend (USD)** | `$69,254.41` | `$66,076.77` | **-4.59%** (`-$3,177.64`) | **Test** |
| **Impressions** | `1,621,266` | `1,640,535` | **+1.19%** | **Test** |
| **Website Clicks** | `55,050` | `69,041` | **+25.42%** | **Test** |
| **Click-Through Rate (CTR)** | `3.40%` | `4.21%` | **+23.82% rel.** (`+0.81 pp`) | **Test** |
| **Purchases** | `2,400` | `4,156` | **+73.17%** (`+1,756`) | **Test** |
| **Conversion Rate (CVR = Purchases / Clicks)** | `4.36%` | `6.02%` | **+38.07% rel.** (`+1.66 pp`) | **Test** |
| **Cost Per Click (CPC)** | `$1.26` | `$0.96` | **-23.81%** | **Test** |
| **Cost Per Acquisition (CPA)** | `$28.86` | `$15.90` | **-44.91%** (`-$12.96`) | **Test** |

---

## 🎯 Business Problem

Running competing ad variants without statistical validation risks misallocating marketing spend to random noise. This framework answers five core decision questions:

1. **Conversion Volume & Rate:** Which campaign generates more purchases and higher click-to-purchase conversion efficiency?
2. **Statistical Significance:** Are observed gains statistically significant (*p* < 0.05) rather than sampling variance?
3. **Funnel Bottlenecks:** At which stage (Impression → Click → Content View → Add to Cart → Purchase) does the Test variant outperform Control?
4. **Segment Performance:** How do device type, region, and age group respond across experiment variants?
5. **Budget Allocation:** Should marketing spend be scaled toward the Test campaign or retained on Control?

---

## 🏗️ System Architecture & Funnel Flow

```mermaid
flowchart TD
    A["Raw SQL Data\n(schema.sql + sample_data.sql)"] --> B["SQLite Database\n(SQL/setup_and_run.py)"]
    B --> C["16 Production SQL Queries\n(Funnel, Window Functions, CTEs, Segments)"]
    B --> D["Python EDA & Hypothesis Testing\n(marketing_campaign_ab_testing_analysis.ipynb)"]
    C --> E["KPI & Funnel Comparison\n(CTR, View Rate, Cart Rate, CVR, CPA)"]
    D --> F["Statistical Validation\n(Z-Test, Welch t-Test, Mann-Whitney U)"]
    E --> G["Executive Decision:\nSCALE TEST CAMPAIGN"]
    F --> G
```

### 🔻 Conversion Funnel Breakdown

```text
Stage             Control Campaign             Test Campaign               Relative Gain
──────────────────────────────────────────────────────────────────────────────────────────
Impressions       1,621,266                    1,640,535                   +1.19%
   ↓ (CTR)        3.40%   (55,050 clicks)      4.21%   (69,041 clicks)     +23.82%
Content Views     51.61%  (28,414 views)       52.28%  (36,095 views)      +1.30%
   ↓ (Cart Rate)  22.32%  (6,343 carts)        27.93%  (10,082 carts)      +25.13%
Purchases (CVR)   4.36%   (2,400 purchases)    6.02%   (4,156 purchases)   +38.07%
```

---

## 🗄️ Database Schema & ER Diagram

Three relational tables capture daily campaign aggregates, user-level experiment assignments (`10,000` users), and granular funnel events:

```mermaid
erDiagram
    CAMPAIGN_PERFORMANCE {
        TEXT campaign_name
        DATE campaign_date
        REAL spend_usd
        INTEGER impressions
        INTEGER reach
        INTEGER website_clicks
        INTEGER searches
        INTEGER content_views
        INTEGER add_to_cart
        INTEGER purchases
    }
    EXPERIMENT_ASSIGNMENTS {
        INTEGER user_id PK
        TEXT variant
        DATE assigned_date
        TEXT device_type
        TEXT region
        TEXT age_group
    }
    FUNNEL_EVENTS {
        INTEGER event_id PK
        INTEGER user_id FK
        TEXT event_type
        DATE event_date
        REAL revenue
    }
    EXPERIMENT_ASSIGNMENTS ||--o{ FUNNEL_EVENTS : "triggers"
```

---

## 💡 SQL Query Catalog (16 Production Queries)

All 16 queries in [`SQL/ab_test_queries.sql`](SQL/ab_test_queries.sql) are automated via [`SQL/setup_and_run.py`](SQL/setup_and_run.py):

| # | Query | Primary SQL Techniques |
| :-: | :--- | :--- |
| **Q1** | Campaign Summary Totals | `GROUP BY`, `SUM`, `COUNT(DISTINCT)` |
| **Q2** | Full Funnel Conversion Rates | `NULLIF`, `ROUND`, Stage Ratios |
| **Q3** | Cost Efficiency (CPC, CPCart, CPA) | Unit Economics Aggregations |
| **Q4** | Daily CVR & Purchase Comparison | `CASE WHEN` Pivoting |
| **Q5** | Cumulative Running CVR | `SUM() OVER (PARTITION BY ... ORDER BY ...)` |
| **Q6** | Day-over-Day Purchase Change | `LAG()` Window Function |
| **Q7** | Best & Worst Performing Days | `RANK()` Window Function + CTE |
| **Q8** | Statistical Summary (Avg, Min, Max) | `AVG`, `MIN`, `MAX`, `CAST` |
| **Q9** | Stage-by-Stage Funnel Drop-off | Multi-metric CTE + Subtraction |
| **Q10** | Revenue per User by Variant | `LEFT JOIN` + Distinct User Aggregation |
| **Q11** | Conversion by Device Type | `JOIN` + `CASE` + `GROUP BY` |
| **Q12** | Conversion by Region | `JOIN` + `GROUP BY` |
| **Q13** | Conversion by Age Group | `JOIN` + `GROUP BY` |
| **Q14** | Performance Quartile Ranking | `NTILE(4)` Window Function |
| **Q15** | Weekly Performance Rollup | `STRFTIME('%Y-W%W', ...)` |
| **Q16** | Executive Experiment Decision | Nested CTEs + `CASE WHEN` |

### Key SQL Highlights

```sql
-- Query 16: Final CTE-based experiment recommendation
WITH m AS (
    SELECT campaign_name,
           ROUND(100.0 * SUM(purchases) / NULLIF(SUM(website_clicks), 0), 4) AS cvr,
           ROUND(SUM(spend_usd) / NULLIF(SUM(purchases), 0), 2)              AS cpa
    FROM campaign_performance
    GROUP BY campaign_name
),
ctrl AS (SELECT * FROM m WHERE campaign_name = 'Control Campaign'),
tst  AS (SELECT * FROM m WHERE campaign_name = 'Test Campaign')
SELECT ctrl.cvr                                         AS control_cvr,
       tst.cvr                                          AS test_cvr,
       ROUND(tst.cvr - ctrl.cvr, 4)                     AS absolute_lift,
       ROUND((tst.cvr - ctrl.cvr) / ctrl.cvr * 100, 2)  AS relative_lift_pct,
       ctrl.cpa                                         AS control_cpa,
       tst.cpa                                          AS test_cpa,
       CASE WHEN tst.cvr > ctrl.cvr
            THEN 'SCALE TEST CAMPAIGN'
            ELSE 'KEEP CONTROL' END                     AS recommendation
FROM ctrl, tst;
```

---

## 🧪 Python Statistical Hypothesis Engine

The notebook [`marketing_campaign_ab_testing_analysis.ipynb`](marketing_campaign_ab_testing_analysis.ipynb) validates campaign differences using parametric and non-parametric tests.

### 📐 Statistical Formulations

- **Null Hypothesis ($H_0$):** $\text{CVR}_{\text{test}} = \text{CVR}_{\text{control}}$ (observed difference is due to chance)
- **Alternative Hypothesis ($H_1$):** $\text{CVR}_{\text{test}} \neq \text{CVR}_{\text{control}}$ (statistically significant lift at $\alpha = 0.05$)
- **Two-Proportion Z-Test:**

$$Z = \frac{\hat{p}_2 - \hat{p}_1}{\sqrt{\hat{p}(1 - \hat{p})\left(\frac{1}{n_1} + \frac{1}{n_2}\right)}}, \quad \hat{p} = \frac{x_1 + x_2}{n_1 + n_2}$$

### 📊 Hypothesis Testing & Sample Size Power Snippet

```python
import numpy as np
from scipy import stats

def evaluate_ab_test(clicks_ctrl, purch_ctrl, clicks_test, purch_test, alpha=0.05):
    p1 = purch_ctrl / clicks_ctrl
    p2 = purch_test / clicks_test
    p_pool = (purch_ctrl + purch_test) / (clicks_ctrl + clicks_test)
    se = np.sqrt(p_pool * (1 - p_pool) * (1 / clicks_ctrl + 1 / clicks_test))
    z_stat = (p2 - p1) / se
    p_value = 2 * (1 - stats.norm.cdf(abs(z_stat)))
    return z_stat, p_value, p_value < alpha

z, p_val, significant = evaluate_ab_test(55050, 2400, 69041, 4156)
print(f"Z-stat: {z:.2f}, p-value: {p_val:.2e}, Significant: {significant}")
```

---

## 🔍 Key Insights & Funnel Breakdown

- **Stronger Top-of-Funnel Engagement:** Test CTR rose from `3.40%` to `4.21%` (**+23.82% relative lift**), generating `13,991` additional website clicks at a **23.81% lower CPC** (`$0.96` vs. `$1.26`).
- **Higher Mid-to-Lower Funnel Efficiency:** Content-view-to-cart rate climbed from `22.32%` to `27.93%`, driving `4,156` purchases vs. `2,400` in Control (**+73.17%** total conversions).
- **Substantial Cost Efficiency:** Total spend dropped by `$3,177.64` while CPA fell from `$28.86` to `$15.90` (**-44.91%**), nearly doubling conversion efficiency per dollar spent.
- **Granular Segment & Time Trends:** Queries `Q11–Q15` slice conversion rate and revenue across `device_type`, `region`, `age_group`, and weekly rollups to guide targeted rollout.

---

## 📂 Repository Structure

```text
A-B-testing/
├── SQL/
│   ├── schema.sql                                   # 3 relational tables + indexes
│   ├── sample_data.sql                              # 60 campaign rows, 10K users & funnel events
│   ├── ab_test_queries.sql                          # 16 production SQL queries
│   ├── setup_and_run.py                             # Creates SQLite DB & runs all 16 queries
│   └── ab_testing.db                                # Generated locally by setup_and_run.py (gitignored)
├── marketing_campaign_ab_testing_analysis.ipynb     # Python EDA, visualizations & hypothesis testing
├── .gitattributes
├── .gitignore
└── README.md
```

---

## ⚡ Quickstart & Execution Guide

### Prerequisites
- **Python 3.10+** (standard library `sqlite3` is built-in; `pandas` is optional for formatted table output in `SQL/setup_and_run.py`)
- **Jupyter Notebook** + `pandas`, `numpy`, `scipy`, `matplotlib` for running the analysis notebook

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/ashishpatel1908/A-B-testing.git
cd A-B-testing

# 2. (Optional) Install Python data science dependencies
pip install pandas numpy matplotlib scipy jupyter

# 3. Create the SQLite database and run all 16 SQL queries
python SQL/setup_and_run.py

# 4. Launch the statistical analysis notebook
jupyter notebook marketing_campaign_ab_testing_analysis.ipynb
```

---

## 🎯 Business Recommendations

1. **Scale the Test Campaign:** Shift budget away from the Control variant toward the Test campaign to capture the **+38.07% CVR lift** and **44.91% lower CPA**.
2. **Double Down on High-Converting Segments:** Use the device, region, and age-group breakdowns (`Q11–Q13`) to prioritize top-performing audience slices during rollout.
3. **Standardize Pre-Test Power Calculations:** Retain the notebook's sample-size calculator and Z-test / Welch t-test / Mann-Whitney U pipeline as a reusable blueprint for future marketing experiments.

---

## 👨‍💻 Repository & Credits

- **Repository:** [https://github.com/ashishpatel1908/A-B-testing](https://github.com/ashishpatel1908/A-B-testing) (`@ashishpatel1908`)
- **Original Framework Author:** Swastik Gupta (`@Swastikk31`)
