# nexlevr-sales-demand-forecast
End-to-end 8-week retail sales and inventory demand forecasting pipeline in Python (pandas, NumPy) with actionable PKR stock ordering recommendations for business owners.
# Retail Sales & Demand Forecasting (8-Week Outlook in PKR)
## Overview
This projects was bulit for **Quest 2** of the **NexLevr Advanced Data Analyst Internship**.It translates 52 weeks of historical weekly sales data into a clear, actionable **8-Week Sales and Inventory Ordering forecast (in PKR)** designed in plain, no-technical language for a business owner.
## Business Problem
Retail business owners often struggle with either **overstocking** (tying up cash in slow-moving inventory) or **stockouts** (losing revenue during peak demand weeks).This pipeline analyzes past weekly sales trends and seasonality to project upcoming revenue and recommend exact weekly order quantities.
## Project Files 
`Quest2_Sales_Demand_Forecast.ipynb` - Complete Jupyter Notebook containing data generation, trend analysis, Forecasting logic, and plain-language business recommendations.
`historical_weekly_sales.csv` - 52 weeks of historical sales and order volume data (in PKR).
`sales_forecast_8weeks.csv` - Projected weekly sales, expected demand, and recommended order quantities for the next 8 weeks.
## Key Highlights & Methodology 
* **Historical Analysis (52 Weeks):** Evaluated baseline weekly revenue, growth trends, and seasonal demand fluctuations using `pandas` and `NumPy`.
* **8-Week Demand Projection:** Generated week-by-week sales estimates in **PKR** along with safety stock buffers to prevent stockouts.
* **Plain-Language Executive Summary:** Summarized expected revenue, peak order weeks, and practical restocking actions without technical jargon so a business owner can make immediate purchasing decisions.
## Tools & Technologies
* **Python 3.12** (`pandas`,`numpy`,'matplotlib')
* **Jupyter Notebook**
* **GitHub** (Version Control & Documentation)
## How to Run Locally 
1. Clone this repository:
   ```bash
   git clone https://github.com
   ```
2. Open `Quest2_Sales_Demand_Forecast.ipynb` in Jupyter Notebook or VS Code and run all cells to regenerate the historical and 8-Week forecast CSV files.
