# Retail Sales Analysis Dashboard (Power BI)

## Project overview
An end-to-end beginner-friendly Power BI portfolio project using a **synthetic retail sales dataset**.
It analyzes sales, profit, order volume, product/category performance, regions, customer types and payment modes.

> Dataset note: All records are fictional and generated for demonstration. They do not represent a real company or customers.

## Files
- `Sales_Data.csv` — 1,200 sample order-line records, Jan 2024–Dec 2025
- `DAX_Measures.txt` — ready-to-create DAX measures and Date table instructions
- `Dashboard_Guide.md` — recommended report layout, visuals and build steps
- `Data_Dictionary.md` — column definitions

## How to build in Power BI Desktop
1. Open Power BI Desktop.
2. Select **Home → Get data → Text/CSV** and import `Sales_Data.csv`.
3. Confirm `OrderDate` is Date, `DiscountPct` is Decimal Number, and amount columns are Decimal Number.
4. Rename the imported table to `Sales_Data`.
5. Create the Date table and relationship described in `DAX_Measures.txt`.
6. Add the DAX measures.
7. Build the report using `Dashboard_Guide.md`.
8. Save the finished report as `Retail_Sales_Analysis.pbix`.

## Suggested portfolio description
Built an interactive Power BI retail sales dashboard to track revenue, profit, order trends, category and regional performance. Used Power Query for data preparation, DAX for KPIs and time intelligence, and interactive slicers for drill-down analysis.

## Skills demonstrated
Power BI, Power Query, DAX, data cleaning, KPI reporting, data visualization, business analysis.
