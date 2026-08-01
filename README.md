# WMS Inventory Variance & Accuracy Dashboard

A data analysis project to find inventory discrepancies and automate warehouse reporting.

## The Problem
Manual cycle counts for 45 SKUs took 4+ hours in Excel. We were missing overcounts and stockout risks.

## My Approach
1. **Data Cleaning**: Loaded CSV with Pandas, handled missing values
2. **Analysis**: Calculated variance %, flagged items >5% threshold
3. **Visualization**: Created charts to show top variance and risk by bin
4. **Automation**: Python script to generate report in 1 click

## Key Results
- Identified **+6,888 pcs overcount** worth R300k
- Flagged **-79 pcs stockout risk** on critical SKUs  
- Reduced manual reporting time by **70%**
- Top issue: `BIN_A12` had 22% of all variance

## Tools & Skills
`Python` `Pandas` `Matplotlib` `SQL` `Excel` `Data Visualization` `Problem Solving`

## Files in this Repo
| File | What it does |
| --- | --- |
| `inventory_analysis.py` | Main script that runs all analysis |
| `cycle_count_27_07_2025.csv` | Raw warehouse cycle count data |
| `images/` | All charts and dashboards |

## How to Run
```bash
pip install pandas matplotlib
python inventory_analysis.py
