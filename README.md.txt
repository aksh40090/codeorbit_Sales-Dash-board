# Sales Performance Dashboard

## Project Overview
This project was developed as part of the **CodeOrbit Tech Data Analyst Internship – Task 3**.

The objective is to create an interactive Sales Performance Dashboard using Microsoft Power BI to analyze sales revenue, product performance, category-wise sales, regional sales, and monthly sales trends.

## Objectives
- Analyze overall sales performance.
- Identify the top 5 products based on quantity sold.
- Understand sales distribution across product categories.
- Compare sales performance across different regions.
- Analyze monthly sales trends.
- Create an interactive dashboard using Power BI slicers.

## Tools and Technologies Used
- Microsoft Power BI Desktop
- Microsoft Excel / CSV
- DAX (Data Analysis Expressions)
- Data Visualization

## Dataset Description

The dashboard uses the cleaned sales dataset generated during Task 1 of the internship.

The dataset contains the following columns:

| Column | Description |
|---|---|
| Order_ID | Unique order identifier |
| Order_Date | Date of the order |
| Product | Product name |
| Category | Product category |
| Region | Sales region |
| Quantity | Quantity of products sold |
| Unit_Price | Price per unit |
| Customer_ID | Customer identifier |

The dataset contains 120 records after removing duplicate rows and handling missing values.

## Dashboard Features

### 1. Key Performance Indicators (KPIs)
- Total Sales
- Total Orders
- Average Order Value

### 2. Top 5 Products
A horizontal bar chart displaying the five products with the highest quantities sold.

### 3. Sales by Category
A donut chart representing the distribution of sales revenue across different product categories.

### 4. Sales by Region
A column chart comparing sales revenue across different regions.

### 5. Monthly Sales Trend
A line chart showing monthly sales revenue from January to May 2026.

### 6. Interactive Slicers
The dashboard includes three interactive filters:
- Region
- Category
- Product

These slicers allow users to filter the dashboard dynamically and explore specific sales information.

## Key Performance Results

| Metric | Result |
|---|---:|
| Total Sales | ₹5,337,210 |
| Total Orders | 120 |
| Average Order Value | ₹44,476.75 |

## Project Structure

```text
CodeOrbit_SalesDashboard/
│
├── cleaned_dataset.csv
├── Sales_Dashboard.pbix
├── Dashboard_Screenshot.png
└── README.md
```

## How to Run the Project

1. Download or clone this repository.
2. Install Microsoft Power BI Desktop.
3. Open `Sales_Dashboard.pbix`.
4. If prompted, update the dataset file location.
5. Explore the dashboard using the interactive slicers.

## Learning Outcomes

Through this project, I learned:

- How to import and work with datasets in Power BI.
- How to create calculated columns and DAX measures.
- How to build KPI cards.
- How to create bar charts, column charts, donut charts, and line charts.
- How to apply Top N filters.
- How to create interactive slicers.
- How to design an interactive business dashboard.

## Conclusion

This project demonstrates how Power BI can be used to transform raw sales data into meaningful visual insights. The interactive dashboard helps users understand sales performance, identify top-performing products, compare regions, and analyze monthly revenue trends.

---

**Internship:** CodeOrbit Tech – Data Analyst Internship  
**Project:** Task 3 – Dashboard Creation  
**Domain:** Data Analytics