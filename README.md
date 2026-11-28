# Retail Sales Performance Analysis

**What drives profit at a US retail superstore, and what is quietly destroying it?**

An end-to-end analysis of 9,994 retail transactions (2014–2017): data cleaning and statistical investigation in **Python (pandas)**, presented as an interactive, multi-page **Tableau** dashboard.

🔗 **[View the live interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/diana.oira/viz/RetailSalesPerformanceDashboard_17958237844900/Cover)**

---

## Headline finding

> **Sales with no discount earned $320,988, more than the company's entire profit ($286,397).
> Sales discounted above 20% lost $135,376, wiping out almost half of it.**

| | Value |
|---|---|
| Total sales | $2,297,201 |
| Total profit | $286,397 |
| Profit margin | 12.5% |
| Orders / customers | 5,009 / 793 |

---

## Business questions

1. How is the business performing overall, and is it growing?
2. Which product categories and sub-categories make or lose money?
3. How do discounts affect profit?
4. Which regions and states are strongest and weakest?
5. Are there seasonal patterns the business should plan for?

---

## Approach

### 1. Data quality assessment
- Checked shape, data types, missing values and duplicates (none found).
- Identified that `Order Date` and `Ship Date` were stored as text, and that `Postal Code` was stored as a number.

### 2. Data cleaning
- Converted `Order Date` and `Ship Date` to datetime.
- Converted `Postal Code` to text and **restored lost leading zeros** (e.g. `8701` → `08701` for Lakewood, NJ).
- Dropped `Row ID` (just a row number) and `Country` (a single value: United States).

### 3. Outlier investigation (IQR method)
- Applied the 1.5 × IQR rule to `Sales`: **1,167 potential outliers** (11.7% of rows).
- Investigated rather than deleted them. Unit prices were consistent (e.g. the Canon imageCLASS copier at $3,499.99 each time), so they are **genuine high-value orders**, not errors.
- These 11.7% of transactions generate **64.3% of revenue**, so removing them would have badly distorted the analysis. They were **flagged** in a `High Value Order` column instead.

### 4. Exploratory data analysis
- KPIs, category and sub-category profitability, regional margins, yearly growth, monthly trend and seasonality.
- Grouped discounts into bands to measure their impact on profit and on the share of loss-making sales.

### 5. Dashboard
A four-page Tableau dashboard with navigation buttons and global filters (Region, Category, Year):

| Page | Contents |
|---|---|
| **Cover** | Project summary and navigation |
| **Overview** | KPIs, monthly sales trend with trend line, seasonality |
| **Products & Discounts** | Profit by sub-category, profit by discount band |
| **Regions** | Profit map by state, profit margin by region |

---

## Key findings

1. **Heavy discounting destroys profit.** Sales discounted above 20% lost $135,376 in total (≈47% of total profit). **100%** of sales discounted 41–80% lost money.
2. **Revenue is concentrated in high-value orders.** 11.7% of transactions generate 64.3% of sales.
3. **The business is growing.** Sales rose from ~$484k (2014) to ~$733k (2017), with the strongest growth in 2016 (+29.5%). Sales peak in **September, November and December** and are lowest in **February**.
4. **Furniture has the weakest margin.** **Tables** (−$17,725) and **Bookcases** (−$3,473) are loss-making and heavily discounted (~26% and ~21% on average).
5. **Supplies is the exception.** It loses money despite low discounts (~8%), so its losses likely come from pricing or costs, not discounting.
6. **Central is the weakest region** (7.9% margin vs. West's 14.9%), with the highest average discount. **Texas** is the biggest loss-making state (−$25,729).

---

## Recommendations

1. **Cap discounts at 20%**, starting with Tables, Bookcases and the Central region.
2. **Review pricing and costs for Tables**, the largest loss-making sub-category.
3. **Investigate Supplies separately**, since discounting does not explain its losses.
4. **Prepare for Q4 demand** with stock and staffing ahead of the September–December peaks.
5. **Protect high-value customers**, as a small share of orders drives most revenue.

---

## Limitations

- The data shows that discounts and losses are **associated**; it does not prove discounts **cause** the losses (e.g. hard-to-sell products may receive bigger discounts).
- The $135,376 figure is an estimate of **profit at risk**. Some customers might not have bought without the discount.
- The dataset covers 2014–2017 only and contains no cost, inventory or marketing data.

---

## Repository structure

```
├── retail_sales.ipynb       # Full analysis: cleaning, outliers, EDA, conclusions
├── data.csv                 # Original dataset (unchanged)
├── retail_sales_clean.csv   # Cleaned dataset used for the Tableau dashboard
├── requirements.txt         # Python packages
└── README.md
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook retail_sales.ipynb
```

## Tools

**Python** (pandas, NumPy, Matplotlib) · **Jupyter Notebook** · **Tableau Public** · **Statistics** (quartiles, IQR, linear trend)

## Data

Sample Superstore dataset (US retail orders, 2014–2017), a public sample dataset widely used for analytics practice.

---

**Author:** Diana Oira · Data Science, Moringa School
