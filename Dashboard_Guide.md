# Dashboard Build Guide

## Page 1 — Executive Overview
**KPI cards (top):**
- Total Sales (format: ₹, thousands separator)
- Total Profit
- Total Orders
- Profit Margin %

**Visuals:**
1. Line chart: Total Sales by Date[Year-Month]
2. Clustered bar chart: Total Sales by Region
3. Donut chart: Total Sales by Category
4. Column chart: Total Profit by Category

**Slicers:** Date[Year], Region, Category, CustomerType

## Page 2 — Product Performance
1. Bar chart: Total Sales by Product (sort descending)
2. Bar chart: Total Profit by Product
3. Matrix: Category > Product with Total Sales, Total Profit, Units Sold, Profit Margin %
4. Slicers: Category, Region

## Page 3 — Customer & Payment Insights
1. Donut chart: Orders by CustomerType
2. Column chart: Total Sales by PaymentMode
3. Matrix: Region and CustomerType with Total Orders and Total Sales

## Design suggestions
- Use a clean white/light background.
- Use one consistent accent color and restrained chart colors.
- Keep page titles clear and align visuals to a grid.
- Add tooltips to show Sales, Profit, Orders and Margin.
- Test every slicer by selecting multiple regions/categories.
- Avoid clutter; prioritize readable labels.

## Data model
Create a Date table and a one-to-many relationship:
`Date[Date]` → `Sales_Data[OrderDate]`.

Sort `Date[Month]` by `Date[Month Number]` if using month names without Year-Month.
