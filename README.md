# ABC Bank — Churn Retention Analysis (Code + Analysis)

This repository contains the reproducible analysis artifacts for the ABC Bank churn / retention project.

## Structure

```
ABC-Bank-Churn-Retention/
├── README.md
├── requirements.txt
├── data/
│   └── Bank_Customer_Churn_Prediction.csv
├── notebooks/
│   └── ABC_Bank_Churn_Analysis.ipynb
├── outputs/
|   ├── Bank_Customer_Churn_Enhanced.csv   
│   ├── Hypothesis_results.csv
│   └── tier1_customers_for_campaign.csv
├── visuals/
│   ├── 01_churn_by_tier.png
│   ├── 02_churn_by_products.png
│   ├── 03_churn_by_activity.png
│   ├── 04_revenue_at_risk.png
│   ├── 05_roi_comparison.png
│   ├── 06_interaction_heatmap.png
│   ├── 07_segment_comparison.png
│   └── 08_churn_by_country.png
└── report/
    ├── Data Driven-Customer Retention Strategy Report.md
    ├── Data-Driven Customer Retention Strategy Report.pdf
    └── Feature_engineering_documentation.md
```

## Reproducibility

- Open `notebooks/ABC_Bank_Churn_Analysis.ipynb` and run top-to-bottom.
- The notebook reads from `data/` and writes exports to `outputs/` and `visuals/` using repo-relative paths (no hardcoded machine paths).

## Key deliverables (traceability)

- Hypothesis test summary: `outputs/phase4_hypothesis_results.csv`
- Tier-1 campaign target list: `outputs/tier1_customers_for_campaign.csv`
- Feature engineering logic (business + technical): `outputs/phase5_feature_engineering_documentation.txt`
- Report visuals (PNG): `visuals/`
 - Narrative report: `report/Data Driven-Customer Retention Strategy Report.md`
