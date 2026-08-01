# WMS Inventory Variance & Accuracy Dashboard

A data analysis project using Python, SQL, and Excel to find inventory discrepancies and automate warehouse reporting.

---

## The Problem
The warehouse team did manual cycle counts for 45 SKUs in Excel.
Reporting took 4+ hours and we kept missing overcounts and stockout risks that cost the business money.

## My Approach
1. **Data Cleaning**: Loaded `cycle_count_27_07_2025.csv` with Pandas. Handled missing SKUs and negative quantities.
2. **Analysis**: Calculated variance %, variance value, and flagged items outside the ±5% accuracy threshold.
3. **Visualization**: Built charts to highlight top variance items and risk by bin location.
4. **Automation**: Created a Python script that generates the full report in 1 click instead of manual Excel work.

## Key Results
- **Identified +6,888 pcs overcount** across 12 SKUs
- **Flagged -79 pcs stockout risk** on 5 critical SKUs
- **Reduced manual reporting time by 70%**
- **Found root cause**: `BIN_A12` and `BIN_C03` accounted for 22% of all variance

## Tools & Skills
`Python` `Pandas` `Matplotlib` `SQL` `Excel` `Data Cleaning` `Data Visualization` `Business Insights`

## Files in this Repo
| File | Description |
| --- | --- |
| `inventory_analysis.py` | Main script. Runs all cleaning, analysis, and saves charts |
| `cycle_count_27_07_2025.csv` | Raw warehouse cycle count data used for analysis |
| `images/` | Folder containing all charts and dashboards |

## Visuals

### 1. Top 10 Items by Variance Qty
This chart shows which SKUs had the biggest overcount vs undercount.
![Top 10 Variance](images/top10_variance.png)

### 2. Risk by Bin Location
Heatmap showing which bins have the highest variance. Used to prioritize recounts.
![Risk Heatmap](images/bin_heatmap.png)

### 3. Overcount vs Stockout Risk Breakdown
Pie chart of total variance split into overstock and stockout risk.
![Risk Pie](images/risk_pie.png)

## How to Run This Project
```bash
# 1. Install libraries
pip install pandas matplotlib

# 2. Run the analysis
python inventory_analysis.py
pip install pandas matplotlib
python inventory_analysis.py
