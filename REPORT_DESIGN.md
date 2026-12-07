# Power BI report design

Create at least three report pages:

## 1. Sales Overview
- KPI cards: Total Revenue, Total Profit, Orders, Profit Margin %.
- Line chart: DimDate[YearMonth] vs Total Revenue.
- Clustered bar: DimRegion[Region] vs Total Revenue.
- Donut: DimProduct[Category] vs Total Revenue.
- Slicers: Year, Region, Category, Customer Segment.

## 2. Product Analysis
- Bar chart: ProductName vs Total Revenue / Total Profit.
- Matrix: Category → Subcategory → ProductName with Revenue, Cost, Profit, Margin.
- Slicers: Year, Region, Category.

## 3. Customer & Trend Analysis
- Line chart: YearMonth vs Revenue and Profit.
- Column chart: Customer Segment vs Orders.
- Map: DimRegion[City] or State, bubble size Total Revenue (map visual availability depends on tenant settings).
- Slicers: Year, Region, Segment.

Use Format → Edit interactions to validate cross-filtering. Sort Month by MonthNo; use YearMonth for multi-year trend charts. Format currency in INR and percentages appropriately.
