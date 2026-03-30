# 👗 ReturnIQ - Fashion Return Intelligence System
### End-to-End Data Analytics Project | Indian Fashion & Apparel Retail

![Dashboard Preview](https://github.com/MohsinR11/returniq-fashion-analytics/blob/main/Dashboard/Visuals/Page%201%20Executive%20Summary.png)

---

## Project Overview

ReturnIQ is an advanced end-to-end data analytics system built to solve one of Indian fashion retail's most expensive and least understood problems - **product returns**.

Most companies know their return rate. They do not know **why** customers return, **which operational failures** are causing it, **which suppliers and photographers** are responsible, and **exactly how much it is costing** beyond the refund amount.

This project builds a complete intelligence system that answers all of these questions - from root cause attribution to a machine learning risk model that predicts return probability **before an order is dispatched**.

---

## Business Problem

> A mid-size Indian fashion brand is processing **15,932 returns** out of 50,000 orders - a **31.9% return rate**. The refund outflow is **₹3.01 crore**. The true cost including reverse logistics, repackaging, forward shipping loss, and payment gateway charges, net of value recovered, is **₹2.01 crore**. Leadership does not know why this is happening or where to start fixing it.

---

## What This Project Delivers

| Deliverable | Description |
|---|---|
| Root Cause Engine | Quantifies % contribution of 6 root cause categories |
| Return Segmentation | Classifies every return into Quality Victim, Expectation Gap, Logistics Victim, or Policy Abuser |
| Supplier Audit | Attributes excess return cost to each supplier with defect rates |
| Photographer Audit | Links color mismatch returns to specific photography vendors |
| SKU Risk Profiling | Scores all 600 SKUs on a 6-dimension risk model (0-100) |
| ML Risk Model | XGBoost model predicts return probability before dispatch (AUC: 0.7683) |
| True Cost Calculator | Calculates net cost per return beyond refund amount |
| Savings Roadmap | 5 interventions with ROI, investment required, and payback period |
| Power BI Dashboard | 6-page interactive dashboard with premium fashion design |
| Business Insights Report | Professional HTML report with 10 key findings and recommendations |

---

## Key Findings
```
Overall Return Rate        : 31.9%
Total True Cost of Returns : ₹2.01 Crore (over 24 months)
Monthly Return Cost Burn   : ₹8.4 Lakhs/month
Net Recoverable Savings    : ₹12.8 Lakhs with ₹8L investment
Payback Period             : 9.2 months
```

### Top 10 Insights

1. **Size Issues drive 36.1% of all returns** - the single largest root cause, fixable with size charts
2. **Sarees have the highest return rate at 43.0%** - fabric expectation mismatch is the primary driver
3. **Quickshot Studio adds +5.3pp to return rate** - 65.1% color accuracy causing ₹4.1L in mismatch returns
4. **49.9% of returns are genuine quality failures** - supplier problem, not customer problem
5. **60 SKUs are at Critical Risk** - highest risk SKU has 54.9% return rate
6. **Serial returners identified at 7.1% of customers** - returning at 35.9% vs 31.6% for normal customers
7. **COD is NOT the primary return driver** - only 0.5pp difference vs UPI (counter-intuitive finding)
8. **True cost is ₹1,263 per return** - 33% higher than just the refund amount
9. **Return rate is structural, not seasonal** - flat at 31-33% across all 24 months
10. **Adding size charts has 2059% ROI** - ₹50K investment saves ₹10.3L

---

## Savings Roadmap

| Priority | Intervention | Returns Saved | Investment | Net Saving | ROI | Payback |
|---|---|---|---|---|---|---|
| 1 | Add Size Charts to All Listings | 855 | ₹50K | ₹10.3L | **2059%** | 1.1 months |
| 2 | Replace Quickshot Studio | 603 | ₹2.0L | ₹5.6L | **281%** | 6.3 months |
| 3 | Minimum 4 Images per Listing | 142 | ₹1.5L | ₹0.3L | **20%** | 20.1 months |
| 4 | Drop High Risk Suppliers | 12 | ₹3.0L | -₹2.8L | -95% | Never |
| 5 | Block COD for Serial Returners | 36 | ₹1.0L | -₹0.5L | -55% | Never |

> Interventions 4 and 5 have negative ROI - included to show honest analysis, not just positive findings.

---

## Return Segmentation

| Segment | Returns | % | True Cost | Avg Cost | Action Required |
|---|---|---|---|---|---|
| Quality Victim | 7,955 | 49.9% | ₹1.07 Cr | ₹1,339 | Fix supplier quality |
| Expectation Gap | 4,374 | 27.5% | ₹51.4L | ₹1,175 | Fix photography and listings |
| Logistics Victim | 2,226 | 14.0% | ₹31.6L | ₹1,421 | Fix delivery partners |
| Policy Abuser | 1,377 | 8.6% | ₹11.6L | ₹844 | Enforce return policy |

---

## ML Model Performance

| Model | AUC-ROC | F1 Score | Precision | Recall |
|---|---|---|---|---|
| Logistic Regression | 0.6729 | 0.4952 | 0.4701 | 0.5232 |
| Random Forest | 0.7488 | 0.5819 | 0.5167 | 0.6660 |
| Gradient Boosting | 0.7693 | 0.5401 | 0.5897 | 0.4981 |
| **XGBoost (Final)** | **0.7683** | **0.5447** | **0.5771** | **0.5157** |

### Risk Band Validation

| Risk Band | Orders | Actual Return Rate |
|---|---|---|
| Very Low (0-25) | 18,461 | 10.0% |
| Low (25-45) | 14,281 | 30.8% |
| Medium (45-65) | 11,177 | 48.5% |
| High (65-80) | 4,637 | 64.5% |
| Critical (80-100) | 1,444 | **88.4%** |

---

## Tech Stack

![Python](https://img.shields.io/badge/Python-3.10-blue?style=flat-square&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.0-150458?style=flat-square&logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-1.24-013243?style=flat-square&logo=numpy)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.3-F7931E?style=flat-square&logo=scikit-learn)
![XGBoost](https://img.shields.io/badge/XGBoost-1.7-FF6600?style=flat-square)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=flat-square&logo=powerbi)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter)

| Category | Tools Used |
|---|---|
| Language | Python 3.10 |
| Data Manipulation | Pandas, NumPy |
| Machine Learning | Scikit-learn, XGBoost, Imbalanced-learn (SMOTE) |
| Visualisation | Matplotlib, Seaborn, Power BI |
| Statistical Analysis | SciPy, Correlation Analysis |
| ML Techniques | Logistic Regression, Random Forest, Gradient Boosting, XGBoost |
| Imbalance Handling | SMOTE (Synthetic Minority Oversampling) |
| Report Generation | HTML, CSS |
| Version Control | Git, GitHub |

---

## Project Structure
```
returniq-fashion-analytics/
│
├── Data/
│   ├── Raw/                              ← 6 generated CSV files
│   ├── Cleaned/                          ← 7 cleaned and feature-engineered files
│   └── Processed/                        ← 10 analysis-ready output files
│
├── Notebooks/
│   ├── 01_dataset_generation.ipynb       ← Synthetic data generation
│   ├── 02_data_cleaning.ipynb            ← Cleaning and feature engineering
│   ├── 03_exploratory_analysis.ipynb     ← 12 EDA charts
│   ├── 04_root_cause_analysis.ipynb      ← Root cause engine and segmentation
│   ├── 05_return_risk_model.ipynb        ← ML model training and evaluation
│   ├── 06_true_cost_calculator.ipynb     ← Financial impact and savings roadmap
│   └── 07_business_insights_report.ipynb ← HTML report generator
│
├── Models/
│   ├── xgboost_return_risk_model.pkl     ← Trained XGBoost model
│   ├── label_encoders.pkl                ← Fitted label encoders
│   ├── feature_list.json                 ← Model feature list
│   └── model_metrics.json                ← All model performance metrics
│
├── Reports/
│   ├── chart_01 to chart_20.png          ← 20 analysis charts
│   └── ReturnIQ_Business_Insights_Report.html ← Full insights report
│
├── Dashboard/
│   └── ReturnIQ_FashionAnalytics.pbix    ← Power BI dashboard (6 pages)
│
├── requirements.txt                      ← Python dependencies
└── README.md                             ← This file
```

---

## Dashboard Pages

| Page | Title | Contents |
|---|---|---|
| 1 | Executive Summary | KPIs, return rate by category, monthly trend, return reasons |
| 2 | Return Rate Analysis | State, payment method, delivery partner, price band breakdown |
| 3 | Root Cause Intelligence | Pareto funnel, reason heatmap, segment distribution |
| 4 | Supplier & Photographer Audit | Risk matrix, quality scores, blame attribution |
| 5 | Customer Segmentation | Serial returners, risk tiers, age and device analysis |
| 6 | Savings Roadmap | ROI by intervention, break even, priority action table |

---

## Dataset Summary

| Table | Rows | Columns | Description |
|---|---|---|---|
| orders | 50,000 | 31 | Full order lifecycle with return flag |
| customers | 8,000 | 17 | Demographics, CLV, risk tier |
| products | 600 | 19 | SKU attributes, return rate, risk score |
| returns | 15,932 | 20 | Return details with true cost breakdown |
| supplier_quality | 240 | 13 | Monthly quality metrics per supplier |
| photographer_performance | 120 | 14 | Monthly listing quality per photographer |

> All data is synthetically generated using realistic Indian fashion retail parameters including actual city names, supplier types, fabric categories, and regional return behaviour patterns.

---

## Business Impact Summary

| Metric | Value |
|---|---|
| Problem Identified | 31.9% return rate costing ₹2.01 Cr true cost over 24 months |
| Root Cause Found | Size issues (36%), quality failures (24%), photography (18%) |
| Savings Identified | ₹12.8L net savings with ₹8L investment |
| Highest ROI Action | Add size charts — 2059% ROI, 1.1 month payback |
| Model Deployed | XGBoost pre-dispatch risk scorer — AUC 0.7683 |
| Critical SKUs Flagged | 60 products needing immediate intervention |

---

## How to Run
```bash
# 1. Clone the repository
git clone https://github.com/yourusername/returniq-fashion-analytics.git
cd returniq-fashion-analytics

# 2. Create virtual environment
python -m venv venv
venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run notebooks in order
# Start Jupyter in VS Code and run 01 through 07 sequentially

# 5. Open Power BI dashboard
# Open Dashboard/ReturnIQ_FashionAnalytics.pbix in Power BI Desktop
```

---

## Author

**Mohsin Raza**
Data Analyst | Python · SQL · Power BI · Machine Learning

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/mohsinraza-data/)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mohsinansari1799@gmail.com)
[![Portfolio](https://img.shields.io/badge/Projects-View_Work-000000?style=for-the-badge&logo=github)](https://github.com/MohsinR11)

---

*Built as part of an advanced data analytics portfolio targeting entry-level analyst roles in Indian fashion, retail, and e-commerce companies including Myntra, Nykaa, Snitch, Bewakoof, Virgio, and Reliance Retail.*
