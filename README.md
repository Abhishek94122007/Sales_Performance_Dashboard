# Dynamic Sales Performance Dashboard – Excel + Power BI

## Deliverables
- Excel workbook with five structured Excel tables and an overview dashboard with formula-driven KPI cards and charts.
- CSV copies of the five source tables for convenient import.
- Power Query M templates to load and type the Excel tables.
- DAX measures for revenue, profit, margin, orders, average order value and YoY growth.
- Star-schema relationship guide, report design and Power BI publishing guide.

## Build steps
1. Open `Sales_Performance_Source_Data_and_Excel_Dashboard.xlsx` in Excel and review the Dashboard sheet and five data sheets.
2. In Power BI Desktop, Get Data → Excel, select the workbook, and choose the five named tables: FactSales, DimProduct, DimCustomer, DimRegion, DimDate.
3. Apply the Power Query M examples if desired. Replace `C:\PATH\` with the actual workbook path before using the scripts.
4. Build relationships from `docs/STAR_SCHEMA.md`.
5. Add measures from `dax/Measures.dax`.
6. Create report pages following `docs/REPORT_DESIGN.md`.
7. Publish using `docs/PUBLISHING_GUIDE.md`.

## Data
Synthetic fictional-company data: 1,800 sales orders across 2024–2025, eight products, 40 customers, five regions, and a complete date dimension. IDs are referentially consistent.

## Limitations
This package includes a functional Excel dashboard starter and Power BI implementation materials, not a `.pbix` file or a published Power BI Service URL. Publishing requires the user's Power BI account and workspace. Excel's dashboard charts are formula-driven; full slicer-driven interactivity is intended in Power BI.
