# Telecom Customer Churn & Retention Analysis

End-to-end customer churn analysis for a telecom subscription business.
The project focuses on identifying at-risk customers, understanding churn drivers,
and designing data-driven retention strategies with quantified ROI.

## Business Problem
Customer churn directly impacts revenue in subscription-based businesses.
Replacing a lost customer is significantly more expensive than retaining an existing one.
The goal of this project is to build a practical churn analytics framework that can be
used by a retention or marketing team.

## Data
- Source: IBM Telco Customer Churn dataset
- Granularity: One row per customer
- Size: ~7,000 customers, 20+ attributes
- Target variable: `Churn` (Yes / No)

## Approach
1. Data cleaning and validation
2. Feature engineering based on customer tenure, contract, billing, and services
3. Exploratory analysis to identify churn patterns
4. Churn prediction using a Random Forest model
5. Percentile-based risk segmentation (Low / Medium / High)
6. Retention strategy design with ROI estimation
7. Export of Tableau-ready datasets for visualization

## Key Insights
- Month-to-month contracts are the strongest churn driver
- Short-tenure customers have significantly higher churn rates
- Electronic check payment method correlates with higher churn
- Percentile-based risk tiers enable consistent and actionable targeting

## Outputs
- Clean analysis base table (ABT)
- Customer-level churn probability and risk tiers
- Churn driver importance table
- Risk segment profile summary
- ROI estimation for retention campaigns
- Tableau-ready CSV files

## Tools Used
- Python (pandas, numpy, scikit-learn, matplotlib)
- Jupyter Notebook
- Tableau (for dashboard visualization)

---
## Dashboard Preview
![Dashboard](Tableau%20Teleco%20Churn/Teleco%20Dashboard.jpeg)

## 📂 Folder Structure

```text
Telco-Customer-Churn/
├── Data/
│   ├── raw/
│   │   └── Telco-Customer-Churn.csv
│   └── processed/
│       ├── telco_abt.csv
│       ├── customer_scored.csv
│       ├── feature_importance_top.csv
│       ├── risk_profile.csv
│       ├── roi_summary.csv
│       └── kpi.csv
│
├── notebooks/
│   ├── 01_telecom_churn_analysis.ipynb
│   └── 02_churn_model_scoring_and_roi.ipynb
│
├── dashboards/
│   ├── telecom_churn_dashboard.twbx
│   └── telecom_dashboard_preview.jpeg
│
└── README.md
```