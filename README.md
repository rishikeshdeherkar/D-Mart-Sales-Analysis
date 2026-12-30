# D-Mart Sales Analysis Dashboard (Excel)

An Excel project that turns 15,345 order records into pivot summaries and an interactive sales dashboard.

![Dashboard preview](images/dashboard.png)

## Project Overview

This project analyses order-level retail sales data covering **1 January 2023 to 31 December 2024**. The workbook is organised into three sheets: **Raw Data**, **Pivot Tables** and **Dashboard**.

## Objectives

- Summarise sales, profit, discount and quantity across the business
- Compare performance by region, category, city and payment mode
- Track profit over time
- Present the results in one filterable dashboard

## Dataset

15,345 rows and 12 columns, with no missing values and no duplicate order IDs.

| Column | Description | Values |
|---|---|---|
| `order_id` | Unique order identifier | 15,345 unique IDs |
| `region` | Sales region | East, West, North, South |
| `category` | Product category | Clothing, Electronics, Grocery, Home Care, Personal Care |
| `sales` | Order sales amount | 100.10 to 4,999.87 |
| `discount` | Discount rate | 0% to 50% |
| `quantity` | Units in the order | 1 to 9 |
| `order_date` | Date ordered | 2023 to 2024 |
| `delivery_date` | Date delivered | 1 to 7 days after ordering |
| `customer_type` | Customer segment | New, Regular, Member |
| `payment_mode` | Payment method | UPI, Cash, Card |
| `profit` | Order profit | 5.76 to 1,486.66 |
| `city` | City | Bangalore, Chennai, Delhi, Hyderabad, Mumbai, Pune |

## Tools and Techniques

- **Microsoft Excel**
- Pivot tables for aggregation
- Charts: pie, bar, column and line
- Filter controls on the dashboard
- Formulas such as `SUMIF`
- Dashboard layout with KPI cards and navigation buttons

## Dashboard Highlights

- **KPI cards:** total sales, total profit, average discount and units sold
- **Regions:** pie chart
- **Category:** total sales by category
- **Payment mode:** total sales by payment mode
- **Trend:** total profit by date
- **Cities:** total profit for the top 3 cities
- **Filter panel** and buttons for **Raw Data** and **Pivot**

## Key Figures (full dataset)

| Metric | Value |
|---|---|
| Total sales | 39,262,877.52 |
| Total profit | 6,872,139.81 |
| Profit as a share of sales | 17.50% |
| Units sold | 76,831 |
| Average discount | 25.04% |
| Average sales per order | 2,558.68 |

## Insights

- **Electronics** leads categories in both sales (8.02M) and profit (1.40M).
- **North** is the top region by sales (10.14M) and profit (1.77M).
- **Chennai** is the top city by profit (1.16M), narrowly ahead of Delhi and Mumbai.
- **Sales are evenly spread.** The three payment modes are within 0.4% of each other, and category sales are within about 4.5%.
- **Year on year**, sales grew about 1.8% and profit about 2.4% from 2023 to 2024.

## How to Use

1. Download or clone this repository.
2. Open `Dmart_dashboard.xlsx` in desktop Microsoft Excel.
3. Start on the **Dashboard** sheet and use the filter panel to narrow the view.
4. Use the **Raw Data** and **Pivot** buttons to inspect the underlying records and summaries.
5. After changing the data, choose **Data > Refresh All**.

## Repository Structure

```
├── README.md
├── Dmart_dataset.xlsx      # Source data
├── Dmart_dashboard.xlsx    # Raw Data, Pivot Tables and Dashboard
└── images/
    └── dashboard.png       # Dashboard screenshot
```

## Disclaimer

This is a portfolio project. It is not affiliated with or endorsed by DMart.

## Author

**Rishikesh Deherkar**
Computer Science and Engineering (Data Science), A.P. Shah Institute of Technology, Thane
