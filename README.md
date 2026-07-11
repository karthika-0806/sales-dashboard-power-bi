Sales Performance Dashboard - Power BI
📌 Project Overview

This project presents an interactive Sales Performance Dashboard developed using Microsoft Power BI with the Sample Superstore dataset. The dashboard provides valuable insights into sales, profit, customer activity, and regional performance through interactive visualizations and slicers.

The goal of this project is to transform raw sales data into meaningful business insights that support data-driven decision-making.

🎯 Objectives
Analyze overall sales performance.
Monitor profit generated across different regions.
Compare sales across product categories.
Track sales trends over time.
Build an interactive dashboard using Power BI.
Practice data visualization and business intelligence concepts.
🛠️ Tools & Technologies
Microsoft Power BI Desktop
Sample Superstore Dataset (CSV)
DAX (Data Analysis Expressions)
📂 Dataset Information

The dashboard is built using the Sample Superstore dataset.

Important Columns Used
Order Date
Customer ID
Order ID
Region
Category
Sales
Profit
Segment
📈 Dashboard Features
KPI Cards
Total Sales
Total Profit
Total Orders
Total Customers
Visualizations
📈 Sales Trend by Month-Year (Line Chart)
📊 Sales by Region (Bar Chart)
🍩 Sales by Category (Donut Chart)
Interactive Slicers
Region
Category
Year

These slicers allow users to filter the dashboard dynamically.

📊 DAX Measures Used
Total Sales = SUM('Sample - Superstore'[Sales])

Total Profit = SUM('Sample - Superstore'[Profit])

Total Orders = DISTINCTCOUNT('Sample - Superstore'[Order ID])

Total Customers = DISTINCTCOUNT('Sample - Superstore'[Customer ID])
Date Columns
Month = FORMAT([Order Date], "MMMM")

Month Year = FORMAT([Order Date], "MMM yyyy")

Year = YEAR([Order Date])
📌 Key Insights
The dashboard highlights total sales, profit, orders, and customers at a glance.
Regional analysis helps identify the highest-performing sales regions.
Category-wise analysis compares the contribution of different product categories.
Monthly sales trends help understand changes in performance over time.
Interactive filters enable users to explore data by region, category, and year.
📸 Dashboard Preview

Dashboard Screenshot

(Add your exported dashboard screenshot here.)

📁 Project Structure
Sales-Performance-Dashboard/
│
├── Sample - Superstore.csv
├── Sales Dashboard.pbix
├── Dashboard Screenshot.png
├── README.md
🚀 Learning Outcomes

Through this project, I gained hands-on experience in:

Importing and transforming data in Power BI
Creating calculated columns and DAX measures
Building interactive dashboards
Designing KPI cards and business charts
Implementing slicers for dynamic filtering
Presenting business insights using data visualization
