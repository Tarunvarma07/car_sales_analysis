# car_sales_analysis project 
Overview

This project focuses on analyzing car sales data to understand sales performance, pricing trends, product demand, and regional performance. The goal of the project is to convert raw sales data into meaningful business insights using SQL and Power BI.

The analysis covers Year-to-Date (YTD), Month-to-Date (MTD), and Year-over-Year (YoY) performance, along with product, color, and region-level insights.

Problem Statement

The car dealership lacked a single, consolidated view to track sales performance across time, products, and regions. Sales data was available in raw format, making it difficult to analyze trends, identify growth opportunities, and support data-driven decision-making.

Dataset

Source: Car Sales dataset (Excel/CSV format)

Records: ~23,900 sales transactions

Time period: 2022–2023

Data includes:

Vehicle details (company, model, body style, color, engine, transmission)

Sales information (price, date)

Customer attributes

Dealer and regional details

Raw dataset files are included in this repository for reference and learning purposes.

Tools & Technologies

PostgreSQL – Data storage, data loading, and SQL-based analysis

SQL – Data validation, aggregation, and analytical queries

Microsoft Power BI – Dashboard development and visualization

Power Query – Data cleaning and transformation

DAX – KPI calculations and time intelligence

Microsoft Excel – Initial data source


Project Workflow:

1. Reviewed and cleaned the raw car sales data in Excel to understand structure and fix basic inconsistencies.
2. Converted the cleaned Excel data into CSV format for database loading.
3. Created a PostgreSQL database and loaded the data using a staging table approach to handle raw data safely.
4. Wrote analytical SQL queries to analyze sales performance and pricing trends.
5. Built an interactive Power BI dashboard to visualize KPIs, trends, and regional performance.
6. Analyzed dashboard results to generate business insights and recommendations.
7. Documented the complete analysis and findings in a project report.


Key KPIs :

Total Sales

YTD Sales

MTD Sales

YoY Sales Growth

Average Selling Price

Total Cars Sold


Key Insights :

YTD sales increased by $70.8M, showing strong growth

YoY sales growth of 23.6%

SUVs are the top-selling body style (26% of total sales)

Pale White is the most preferred color (47% of sales)

Austin is the highest-performing region

Middletown is underperforming and needs attention

Average price dropped slightly by $220 (0.79%), indicating pricing or mix changes
