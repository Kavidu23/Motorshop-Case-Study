# Toman Bike Shop Sales Performance Dashboard

## Project Overview
This project is a Business Intelligence portfolio piece built to transform raw bike shop sales data into an executive-ready dashboard using SQL Server and Power BI. The goal was to uncover business performance trends, analyze profitability, and present meaningful insights in a clear and interactive format.

It highlights my ability to work across the full BI workflow: data preparation, transformation, modeling, KPI development, and dashboard design.

## Why This Project Matters
This dashboard was designed to help stakeholders understand:
- Revenue and profit performance over time
- Seasonal sales trends
- Rider growth and customer behavior
- Monthly performance patterns
- Overall business profitability and financial health

The project demonstrates not only dashboard creation, but also the analytical thinking behind turning operational data into strategic business insights.

## Key Objectives
- Analyze sales performance across multiple years
- Track revenue, profit, and rider growth
- Identify seasonal and monthly trends
- Understand customer and rider behavior
- Build a professional dashboard for business decision-making

## Tools and Technologies
- Microsoft SQL Server
- Power BI
- DAX (Data Analysis Expressions)
- Power Query
- Data Modeling
- Business Intelligence & Data Visualization

## Data Preparation with SQL
The data preparation process was completed in SQL before importing the dataset into Power BI. Key tasks included:
- Combining annual datasets
- Joining sales and cost data
- Creating calculated business fields such as:
  - Revenue
  - Cost of Goods Sold (COGS)
  - Profit
- Preparing a clean analytical dataset for reporting

Example logic used in the preparation stage:

```sql
Revenue = Riders * Price
Profit = Riders * (Price - COGS)
```

## Power BI Dashboard Features
The final dashboard includes:
- Interactive year-based filtering
- Revenue and profit analysis
- Rider trend monitoring
- Seasonal performance comparison
- Monthly KPI tracking
- Executive-style KPI cards
- Clear visual storytelling for business users

## DAX Measures Implemented
Key DAX measures were created to support the dashboard, including:
- Total Revenue
- Total Profit
- Total Riders
- Profit Margin %
- Average Revenue
- Average Profit

Example measure:

```dax
Profit Margin =
DIVIDE(
    SUM(Query1[Profit]),
    SUM(Query1[Revenue])
)
```

## Business Insights Delivered
The dashboard provides insights into:
- Peak revenue periods throughout the year
- Seasonal demand fluctuations
- Changes in rider activity over time
- Monthly revenue and profit trends
- Overall business profitability
- Performance patterns that support business planning

## Dashboard Preview

![Toman Bike Shop Sales Performance Dashboard](image.png)

## Skills Demonstrated
This project showcases strong capabilities in:
- Business Intelligence
- SQL Query Writing
- Data Cleaning and Transformation
- Data Modeling
- DAX Calculations
- KPI Development
- Dashboard Design
- Business Analytics
- Financial Analysis
- Data Visualization

## Portfolio Value
This project is valuable for showcasing my analytical and BI capabilities because it reflects a complete end-to-end solution—from raw data preparation to polished business reporting. It is especially relevant for roles such as:
- Business Intelligence Analyst
- Data Analyst
- Business Analyst
- Power BI Developer

## Summary
The Toman Bike Shop Sales Performance Dashboard is a strong example of how data can be transformed into actionable business insight. It demonstrates my ability to combine technical skills in SQL and Power BI with business understanding to deliver professional, decision-oriented reporting.
