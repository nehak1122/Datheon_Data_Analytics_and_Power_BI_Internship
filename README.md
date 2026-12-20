# Superstore Sales Analysis
**Datheon Data Analytics & Power BI Internship**

## Project Overview
This project analyzes the Superstore Sales dataset to understand **customer purchase volume, monthly seasonality, category-wise revenue and discount sensitivity**, and turns the results into business takeaways.

## Folder Structure
```
├── data/
│   ├── superstore_sales.csv      # raw dataset
│   └── superstore_clean.csv      # cleaned dataset (created by the notebook)
├── notebooks/
│   └── superstore_analysis.ipynb # full analysis with findings
├── images/                       # charts used in this README
├── requirements.txt
└── README.md
```

## Steps Followed
1. Loaded the Superstore Sales dataset.
2. **Cleaned the data:** removed 806 non-order rows (a lookup table pasted at the bottom of the file) and 1 duplicate row, parsed `Order Date`, and extracted Year, Month and Year-Month.
3. Grouped by **Category, Region and Segment** to compute total Sales and Profit.
4. Plotted monthly sales, seasonality, customer purchase volume and discount vs profit.
5. Documented the business findings in Markdown inside the notebook.

## Key Findings
1. **Discounts above 30% destroy profit.** They are about 14% of order lines but lost roughly $135K.
2. **Furniture has only a 2.5% margin**, compared with about 17% for Technology and Office Supplies.
3. **Sales are seasonal:** September, November and December generate about 43% of annual sales.
4. **Central region has the lowest margin (7.9%)** and the highest average discount (24%).
5. **Customers are loyal** (98.5% buy more than once) and the **top 20% of customers drive 48% of sales**, but some big customers are unprofitable.
6. Sales grew +29.5% in 2017 and +20.4% in 2018 with a stable margin of about 13%.

## Charts
![Monthly sales](images/monthly_sales.png)
![Discount vs Profit](images/discount_vs_profit.png)
![Seasonality](images/seasonality.png)

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/superstore_analysis.ipynb
```
Run the notebook from the `notebooks/` folder so the relative paths (`../data/`) work.

## Tools
Python, Pandas, Matplotlib, Seaborn, Jupyter Notebook
