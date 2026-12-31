# 📊 Superstore Sales Analysis: Interactive Excel Dashboard

> Turning 9,800 sales records into a filterable dashboard with KPIs, charts and business insights.

![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346) ![Domain](https://img.shields.io/badge/Domain-Sales%20Analytics-1F4E79)

👤 **Author:** Anuj Bambhaniya

📁 **Workbook:** [Superstore_ExcelDashboard.xlsx](Superstore_ExcelDashboard.xlsx)

## 🎯 Objective

Analyse Superstore sales data to see which categories and regions drive revenue, and present the results in a dashboard that can be filtered without editing formulas.

## ✨ Key Features

- 🎛️ **Dropdown filters:** Region, Category, Segment, Ship Mode and Year
- 📌 **KPI cards:** Total Sales, Order Lines, Average Sales per Line and Unique Orders
- 📈 **Charts:** Monthly Sales Trend, Sales by Category and Sales by Region
- 🧮 **Summary tables:** Formula-driven analysis, plus native PivotTables
- 💱 **Currency conversion:** Sales shown in INR, with original USD values kept

## 🔄 Project Workflow

```mermaid
flowchart TD
    A[📥 Raw Superstore data] --> B[🧹 Data preparation]
    B --> C[💱 USD to INR conversion]
    C --> D[🧮 Summary tables with SUMIFS and COUNTIFS]
    D --> E[📊 Charts and KPI cards]
    E --> F[🎛️ Interactive dropdown filters]
    F --> G[💡 Business insights]
```

## 📸 Project Showcase

### 🖥️ Interactive Dashboard
![Sales dashboard with filters, KPI cards and charts](screenshots/dashboard.png)

### 🗂️ Prepared Dataset
![Data sheet with order, customer, product and sales columns](screenshots/data.png)

### 🧮 Pivot-Style Analysis
![Sales summaries by region, category, segment, sub-category and month](screenshots/pivot-tables.png)

### 💡 Executive Insights
![Summary of key findings](screenshots/insights.png)

## 🏆 Key Insights

| Metric | Result |
|---|---|
| 💰 Total sales | ₹21.21 crore |
| 🧾 Unique orders | 4,922 |
| 👥 Unique customers | 793 |
| 🛒 Average sales per order | ₹43,083 |
| 💻 Top category | Technology (₹7.76 crore) |
| 🌎 Top region | West (₹6.66 crore) |
| 📱 Top sub-category | Phones (₹3.07 crore) |

## 🛠️ Skills Demonstrated

`Data Cleaning` `SUMIFS` `COUNTIFS` `SUMPRODUCT` `Data Validation` `Conditional Formatting` `Charts` `Dashboard Design`

## 🚀 How to Use

1. Download `Superstore_ExcelDashboard.xlsx`.
2. Open it in Microsoft Excel.
3. Go to the **Dashboard** sheet.
4. Pick values from the dropdowns to update the KPIs and charts.

## ⚠️ Limitations

- Many order dates did not convert correctly from the source format, so monthly and yearly figures are not yet reliable.
- The dataset has no Profit or Quantity columns.
- The Unique Orders card covers the full dataset and does not respond to filters.

## 🔮 Future Improvements

- Re-import dates as DD/MM/YYYY and validate the time-based analysis
- Make the Unique Orders card respond to filters
- Standardise chart currency labels to ₹
