# 📊 Retail Sales Analysis — End-to-End Data Analytics Project

An end-to-end sales analytics project using **Python, SQL and Power BI** to analyze sales performance, profitability, customer behavior, product performance, regional trends and business KPIs.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy)

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Business Problem and Objectives](#-business-problem-and-objectives)
- [Dataset Overview](#-dataset-overview)
- [Technical Stack](#️-technical-stack)
- [Project Structure](#-project-structure)
- [Data Preparation](#-data-preparation)
- [Python EDA](#-python-eda)
- [SQL Analysis](#️-sql-analysis)
- [Customer Analysis](#-customer-analysis)
- [Key Findings and Insights](#-key-findings-and-insights)
- [Power BI Dashboard](#-power-bi-dashboard)
- [Business Recommendations](#-business-recommendations)
- [How to Run](#-how-to-run)
- [Future Enhancements](#-future-enhancements)
- [Author](#-author)

## 🎯 Project Overview

This project follows a complete analytics workflow, from raw transaction data to business reporting.

**Dataset → Python Preparation and EDA → SQL Business Analysis → Power BI Dashboard → Business Insights**

It covers sales and profit performance, seasonal trends, category and product profitability, regional performance, discount impact, repeat customers, segmentation, a customer funnel and cohort retention.

## 💼 Business Problem and Objectives

A retail business needs to know what drives revenue and profit, which customers are valuable, where performance is weak and what to do about it.

**Objectives**

- Measure overall sales and profitability.
- Identify strong and weak products and categories.
- Compare regional, state and monthly performance.
- Understand how discounts affect profit.
- Analyze repeat purchases and customer value.
- Build an interactive dashboard for stakeholders.
- Turn findings into practical recommendations.

## 🗃 Dataset Overview

| Metric | Value |
|---|---|
| Sales records (order lines) | 9,994 |
| Unique orders | 5,009 |
| Unique customers | 793 |
| Unique product names | 1,850 |
| Quantity sold | 37,873 |
| Period | January 2014 to December 2017 |
| Columns | 21 raw, 25 processed |

**Key data areas:** order and shipping dates, ship mode, customer, segment, country, state, city, region, category, sub-category, product, sales, quantity, discount and profit.

## 🛠️ Technical Stack

| Technology | Purpose |
|---|---|
| Python, Jupyter Notebook | Data preparation and analysis |
| Pandas, NumPy | Data manipulation and numerical analysis |
| Matplotlib, Seaborn | Visualization |
| MySQL | Business analysis with SQL |
| Power BI | Dashboard and reporting |
| GitHub | Version control and documentation |

## 📁 Project Structure

```
├── DATASET/
│   ├── Superstore_raw.csv
│   └── Superstore_clean.csv
├── NOTEBOOK/
│   └── Retail_Sales_Analysis.ipynb
├── SQL/
│   └── retail_sales_and_customer_performens_analysis.sql
├── POWER_BI/
│   └── ELSA.pbix
├── POWER_BI_DASHBOARD_SCREENSHOTS/
│   ├── OVERVIEW.png
│   ├── PROFIT.png
│   ├── REVENUE.png
│   └── TREND.png
└── README.md
```

## 🧹 Data Preparation

- Checked data types, missing values and duplicate rows (none missing, none duplicated).
- Converted `Order Date` and `Ship Date` to datetime.
- Checked the date range and the number of unique values per column.
- Created `OrderMonth`, `CohortMonth`, `CohortIndex` and `Profit Margin`.

> An Order ID can appear on several rows because one order may contain several products. These are not duplicate records.

## 🐍 Python EDA

| Area | What was analyzed |
|---|---|
| Customers | Sales per customer, Low / Medium / High segmentation, funnel, average lifetime sales, top 20% contribution |
| Retention | Monthly cohort heatmap |
| Time | Monthly and yearly sales trends |
| Products | Top products by sales and by profit |
| Geography | Sales and profit by region, state and city |
| Discounts | Sales and profit at each discount level |
| Categories | Average profit margin by category |

## 🗄️ SQL Analysis

The SQL script uses aggregations, `CASE`, CTEs and window functions (`RANK`, `LAG`, running totals) to answer questions such as:

- Which products and customers bring the most revenue?
- Who is the top customer in each region?
- How do sales change by month and year, by region and overall?
- Which products lose money?
- How does each discount level perform?
- What share of sales do the leading products contribute?
- Which customers order most often?

**Example: top customer in each region**

```sql
WITH customer_sales AS (
  SELECT region, `customer name`, ROUND(SUM(sales), 2) AS total_sales
  FROM superstore.superstore
  GROUP BY region, `customer name`
),
ranked AS (
  SELECT *, RANK() OVER (PARTITION BY region ORDER BY total_sales DESC) AS rnk
  FROM customer_sales
)
SELECT region, `customer name`, total_sales
FROM ranked
WHERE rnk = 1;
```

## 👥 Customer Analysis

A **repeat customer** is a customer with more than one unique Order ID.

| Metric | Result |
|---|---|
| Total customers | 793 |
| One-time customers | 12 |
| Repeat customers | 781 |
| Repeat customer rate | 98.49% |
| Average orders per customer | 6.3 |
| Average lifetime sales per customer | $2,897 |
| Sales share of top 20% of customers | 48% |

| Orders per customer | Customers |
|---|---|
| 1 | 12 |
| 2 to 3 | 87 |
| 4 to 5 | 230 |
| 6 to 10 | 415 |
| 11 or more | 49 |

## 🔍 Key Findings and Insights

### Overall performance

Sales of **$2.30M** and profit of **$286K**, a **12.5% margin**, with an average order value of about **$459**.

| Year | Sales | Profit | Orders |
|---|---|---|---|
| 2014 | $484K | $50K | 969 |
| 2015 | $471K | $62K | 1,038 |
| 2016 | $609K | $82K | 1,315 |
| 2017 | $733K | $93K | 1,687 |

### Seasonality

September, November and December are the strongest months for both sales and active customers. February is the weakest.

### Category and product

| Category | Sales | Profit | Margin |
|---|---|---|---|
| Technology | $836K | $145K | 17.4% |
| Office Supplies | $719K | $122K | 17.0% |
| Furniture | $742K | $18K | 2.5% |

- **Loss-making sub-categories:** Tables (-$17.7K), Bookcases (-$3.5K) and Supplies (-$1.2K).
- **Best product:** Canon imageCLASS 2200 Advanced Copier, with $61.6K sales and $25.2K profit.
- **Largest product loss:** Cubify CubeX 3D Printer Double Head Print, at -$8.9K.

### Region, state and segment

- **West** ($725K sales, $108K profit) and **East** ($679K, $92K) lead. **Central** earns the least profit ($40K).
- **California** and **New York** are the top states by sales and profit.
- **Texas** (-$25.7K), **Ohio** (-$17.0K) and **Pennsylvania** (-$15.6K) are the largest loss-making states.
- **Consumer** is the biggest segment, with $1.16M sales and $134K profit.

### Discounts

Every discount level of **30% or higher** lost money: about **$135K** in losses on **$363K** of sales.

## 📈 Power BI Dashboard

| Page | Contents |
|---|---|
| Overview | KPI cards, state map, ship mode, target gauge, slicers |
| Trends | Revenue and order trends by region, category share |
| Products | Profit by category and product, sub-category funnel |
| Segment | Regional, segment and sub-category comparisons |

### Dashboard Preview

**Overview**
![Overview](POWER_BI_DASHBOARD_SCREENSHOTS/OVERVIEW.png)

**Profit Analysis**
![Profit](POWER_BI_DASHBOARD_SCREENSHOTS/PROFIT.png)

**Revenue Analysis**
![Revenue](POWER_BI_DASHBOARD_SCREENSHOTS/REVENUE.png)

**Sales Trend**
![Trend](POWER_BI_DASHBOARD_SCREENSHOTS/TREND.png)

## 💡 Business Recommendations

1. **Limit discounts to 20%** and require approval for anything higher.
2. **Review Furniture**, especially Tables and Bookcases, for pricing and discount problems.
3. **Investigate loss-making states**, starting with Texas, Ohio and Pennsylvania.
4. **Retain high-value customers** with targeted offers, as the top 20% bring 48% of sales.
5. **Plan stock and campaigns** ahead of September and the November to December peak.
6. **Judge products by profit as well as revenue.**

## 🚀 How to Run

**Python**

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook
```

Open the notebook in `NOTEBOOK/` and point the file paths to the CSV files in `DATASET/`.

**SQL**

1. Create a MySQL database named `superstore`.
2. Import `Superstore_raw.csv` as a table named `superstore` (the queries expect `month/day/year` dates).
3. Run the queries in `SQL/`.

**Power BI**

Open `POWER_BI/ELSA.pbix` in Power BI Desktop and update the data source path if required.

## 🔮 Future Enhancements

- RFM customer segmentation
- Predictive customer lifetime value
- Deeper cohort retention analysis
- Sales forecasting
- Customer churn prediction
- Automated KPI reporting and drill-through pages

## 👤 Author

**Dharmveer Patel**
Data Analyst | SQL | Python | Power BI | Excel

- GitHub: [dharmveer04](https://github.com/dharmveer04)
- LinkedIn: [dharmveer-patel](https://www.linkedin.com/in/dharmveer-patel-b3188b348)

## 📌 Project Status

**Completed** — Sales Analytics · Customer Analytics · Profitability · Business Intelligence
