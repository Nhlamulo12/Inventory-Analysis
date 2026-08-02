# Inventory Variance Analysis Dashboard

Automated WMS reporting tool that analyzes cycle count data to improve inventory accuracy and reduce manual work.

## 🎯 Business Impact
- **70% reduction** in manual reporting time 
- **98%+ inventory accuracy** maintained
- **1000+ cycle count records** analyzed 
- Identified +6,888 pcs overcount and -79 pcs stockout risk

## 📸 Screenshots
![Dashboard](images/dashboard.png)
*Weekly KPI Dashboard: Inventory Accuracy %, Stockouts, Top Variances*

![Variance Chart](images/variance_chart.png)
*Top Variance SKUs flagged for "URGENT COUNT"*

## 🛠️ Tech Stack
`Python` `Pandas` `SQL` `Excel` `WMS` `Data Analysis`

## 📂 Files
- `inventory_analysis.py` - Main script to process data and generate reports
- `cycle_count_data.csv` - Sample cycle count data
- `images/` - Dashboard and chart screenshots

## 🚀 How to Run
```bash
pip install pandas openpyxl
python inventory_analysis.py
