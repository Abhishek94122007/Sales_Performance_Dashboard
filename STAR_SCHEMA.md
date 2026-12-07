# Star schema

Fact table: `FactSales` (one row per order line / sample order).

Dimension tables:
- `DimProduct` via ProductID
- `DimCustomer` via CustomerID
- `DimRegion` via RegionID
- `DimDate` via Date = FactSales[OrderDate]

Relationships (all 1-to-many, single direction from dimension to fact):
- DimProduct[ProductID] 1 → * FactSales[ProductID]
- DimCustomer[CustomerID] 1 → * FactSales[CustomerID]
- DimRegion[RegionID] 1 → * FactSales[RegionID]
- DimDate[Date] 1 → * FactSales[OrderDate]

Hide numeric key columns from report view where appropriate. Mark DimDate as the date table using DimDate[Date]. Do not merge dimension descriptive columns into the fact table unless there is a specific reason.
