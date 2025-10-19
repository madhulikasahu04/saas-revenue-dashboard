# SaaS Revenue Dashboard | Power BI + Excel

This project visualises and analyses recurring revenue metrics for a mock SaaS business. It demonstrates how to transform financial data into actionable insights using trend and variance analysis — directly relevant to financial reporting and audit-style checks.

## Key Metrics
- Monthly Recurring Revenue (MRR)
- Annual Recurring Revenue (ARR)
- Churn Rate
- Variance vs Forecast (Actual − Forecast)
- Net Revenue Retention (derived)

## Tools Used
- **Power BI**: Dashboard creation and KPI visualisation (`reports/SaaS_Revenue_Dashboard.pbix` – placeholder to be replaced)
- **Excel**: Data cleaning, PivotTables, forecasting (`data/processed_data.xlsx`)
- **CSV**: Source dataset (`data/raw_data.csv`)

## Visuals
![Revenue Dashboard](visuals/monthly_revenue_chart.png)
![Churn Analysis](visuals/churn_analysis.png)
![Variance Breakdown](visuals/variance_breakdown.png)

## Data
- Synthetic dataset for demonstration. Replace with your own data if needed.
- CSV: `data/raw_data.csv`
- Excel (two sheets: Revenue, Reporting_View): `data/processed_data.xlsx`

## Outcomes
- Built a **variance analysis** model to compare Actual vs Forecast MRR.
- Demonstrated ability to **clean, model, and report financial data** with Power BI and Excel.
- Produced **visual insights** that support **month-end reporting** and **audit-style testing** of revenue movements.

## How to Use
1. Open `reports/SaaS_Revenue_Dashboard.pbix` in Power BI Desktop.
2. Load `data/processed_data.xlsx` (sheet `Reporting_View`) as your primary table.
3. Recreate visuals similar to `/visuals` or replace with screenshots from your PBIX.
4. Commit and push the folder as-is to GitHub to preserve working image paths.

---

**Folder Structure**
```
SaaS_Revenue_Dashboard/
├─ data/
│  ├─ raw_data.csv
│  └─ processed_data.xlsx
├─ reports/
│  └─ SaaS_Revenue_Dashboard.pbix
├─ visuals/
│  ├─ monthly_revenue_chart.png
│  ├─ churn_analysis.png
│  └─ variance_breakdown.png
└─ README.md
```
