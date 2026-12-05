# Retail Sales Analysis Dashboard

## 1. Project Overview

The **Retail Sales Analysis Dashboard** is an interactive Business Intelligence project developed using Microsoft Power BI.

This project focuses on analyzing retail sales data to understand business performance across sales, profit, customers, products, categories, regions, and sales channels.

The dashboard provides meaningful business insights through interactive visualizations and key performance indicators (KPIs), helping businesses make better data-driven decisions.

## 2. Project Objectives

- Analyze overall sales and profitability.
- Identify high-performing and low-performing regions.
- Understand customer segment purchasing behavior.
- Evaluate product and category performance.
- Analyze the impact of discounts on profitability.
- Monitor product returns and customer satisfaction.
- Identify top-performing customers, products, and cities.
- Compare sales performance across different channels.

## 3. Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Dashboard Development |
| Power Query | Data Cleaning and Transformation |
| DAX | Measures and Calculations |
| Data Modeling | Relationship Management |
| Data Visualization | Business Insights |

## 4. Dataset Information

- **Main Table:** `sales_data`
- **Total Records:** 15,001
- **Date Table:** `dim_date`
- **Data Domain:** Retail Sales

### Important Columns

- Order_ID
- Order_Date
- Customer_ID
- Region
- City
- Segment
- Channel
- Category
- Subcategory
- Product_ID
- Quantity
- Unit_Price_INR
- Discount
- Sales_INR
- Discount_Amount_INR
- Net_Sales_INR
- Cost_INR
- Profit_INR
- Shipping_Days
- Returned
- Customer_Satisfaction
- Payment_Method

## 5. Dashboard Structure

The project contains five interactive Power BI dashboard pages.

### Dashboard 1 – Sales Overview

- Sales Channel Performance by Customer Segment
- Monthly Sales, Profit and Profit Margin Analysis
- Category-wise Return Rate
- Product Returns vs Customer Satisfaction
- Regional and Category-wise Sales & Profit Performance

### Dashboard 2 – Regional Sales Analysis

- Monthly Net Sales Trend
- Quarterly Revenue Performance
- Regional Sales Performance
- Profit Contribution by Region and Category
- Top 10 Cities by Revenue
- Regional Profit Contribution Analysis
- Returned vs Non-Returned Orders

### Dashboard 3 – Sales & Profit Analysis

- Sales Channel Contribution
- Discount Distribution by Category
- Profit Contribution by Region
- Discount vs Profit Analysis
- Average Shipping Days by Region
- Revenue vs Profit by Product

### Dashboard 4 – Customer & Category Analysis

- Segment-wise Profit Performance
- Subcategory-wise Profit Performance
- Segment-wise Sales Performance
- Category-wise Revenue Performance
- Average Customer Satisfaction by Category
- Profit Margin % by Product Category

### Dashboard 5 – Product Performance Analysis

- Top 10 Customers by Quantity
- Top 10 Products by Quantity
- Top 10 Products by Sales
- Top 10 Products by Discount Amount
- Top 10 Cities by Order Volume
- Regional Sales Performance by Category

## 6. Key Performance Indicators (KPIs)

The dashboard includes five major KPIs:

1. Total Sales
2. Total Profit
3. Total Customers
4. Total Orders
5. Net Sales

### KPI Summary

| KPI | Value |
|---|---:|
| Total Sales | 80.95M |
| Total Profit | 27.28M |
| Total Customers | 15K |
| Total Orders | 15K |
| Net Sales | 72.27M |

## 7. Interactive Features

- Channel Filter
- Month Filter
- Region Filter
- Category Filter
- City Filter
- Dynamic KPI Cards
- Interactive Charts
- Cross-Filtering
- Data-driven Visualizations

## 8. Key Business Insights

- Online channel contributes the largest share of net sales.
- South region records the highest regional net sales.
- Consumer segment contributes the highest sales and profit.
- Technology category records the highest category-wise revenue.
- Regional and category-wise analysis helps identify business performance differences.
- Return rate and customer satisfaction analysis helps identify areas for operational improvement.

## 9. Project Files

```text
Retail-Sales-Analysis-Dashboard/
│
├── Dataset/
│   ├── sales_data.csv
│   └── README.md
│
├── Screenshots/
│   ├── Dashboard_1_Sales_Overview.png
│   ├── Dashboard_2_Regional_Analysis.png
│   ├── Dashboard_3_Sales_Profit_Analysis.png
│   ├── Dashboard_4_Customer_Category_Analysis.png
│   └── Dashboard_5_Product_Performance.png
│
├── Retail_Sales_Analysis_Dashboard.pbix
│
└── README.md
```

## 10. Dashboard Previews

### 1. Sales Overview
![Sales Overview](Screenshots/Dashboard_1_Sales_Overview.png)

### 2. Regional Sales Analysis
![Regional Sales Analysis](Screenshots/Dashboard_2_Regional_Sales_Analysis.png)

### 3. Sales & Profit Analysis
![Sales & Profit Analysis](Screenshots/Dashboard_3_Sales_Profit_Analysis.png)

### 4. Customer & Category Analysis
![Customer & Category Analysis](Screenshots/Dashboard_4_Customer_Category_Analysis.png)

### 5. Product Performance
![Product Performance](Screenshots/Dashboard_5_Product_Performance.png)

## 11. Conclusion

This project demonstrates the practical application of Microsoft Power BI in analyzing retail business data and converting it into meaningful business insights.

Through five interactive dashboards, the project provides a comprehensive view of sales performance, profitability, customer behavior, product performance, and regional trends.

It demonstrates practical skills in data cleaning, data modeling, DAX calculations, and business intelligence reporting.

---

**Project Name:** Retail Sales Analysis Dashboard

**Technology:** Microsoft Power BI

**Domain:** Retail Analytics

**Project Type:** Business Intelligence & Data Analytics
