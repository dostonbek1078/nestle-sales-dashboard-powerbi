# Nestlé Sales Analytics Dashboard (Power BI)

A 3-page Power BI report on 10,000 ice-cream sales transactions (2013–2014): revenue trends,
product and region performance, and sales-rep performance. The project is saved in the
**Power BI Project (.pbip)** format, so the data model, DAX measures and report layout are plain
text files that can be read and versioned on GitHub.

> The dataset is a practice dataset with Nestlé product names, provided in the Data Analytics course
> at Farobiy IT Academy. It is not official Nestlé data.

![Executive Overview](images/1_executive_overview.png)

| Product & Region Deep Dive | Sales Rep Performance |
|---|---|
| ![Product & Region](images/2_product_region.png) | ![Sales Rep](images/3_sales_rep.png) |

## Dataset

`Sales.xlsx`: 10,000 rows, January 2013 – December 2014.
Columns: Date, SalesRep, Product, Units, Price, Total Sales, City, State, Region, Day.
11 products, 4 regions (East, South, West, North).

The dataset has **no OrderID, no cost and no target/plan data**, so order-level metrics,
Gross Margin and Target vs Actual are not part of this report.

## Data cleaning (Power Query, `Sales_Staging` query)

1. Explicit data types for every column (no auto-detect).
2. Text standardised: non-printing characters removed, spaces trimmed, double spaces collapsed.
3. Rows without Date, Units or Price filtered out.
4. Exact duplicate rows removed (1 row). Without an OrderID, two identical rows could also be two
   real identical sales; this is a documented assumption.
5. `Day` column removed (it is derived from Date and lives in DimDate).
6. `Revenue = Units × Price` recalculated instead of trusting the Excel `Total Sales` column.

**Control figures after refresh:** 9,999 transactions · Total Revenue 10,226,142 · Units Sold 33,871.

## Data model (star schema)

- **FactSales**: one row per transaction (Date, SalesRep, Product, City, Units, Price, Revenue)
- **DimDate**: calendar table, marked as date table (auto date/time is off)
- **DimProduct**
- **DimRegion**: City → State → Region hierarchy (key: City)
- **DimSalesRep**

All relationships are one-to-many with single-direction filtering.

## DAX measures (20, in the `_Measures` table)

| Folder | Measures |
|---|---|
| 1 Core | Total Revenue, Units Sold, Transactions, Avg Sale per Transaction, Avg Selling Price |
| 2 Time Intelligence | Revenue PY, Revenue YoY %, Revenue YTD, Revenue PM, Revenue MoM % |
| (card label) | YoY Growth: shows the YoY % as text, or "No prior year" when 2013 is selected |
| 3 Share & Rank | Revenue Share % (Total), Revenue Share % (Selected), Product Rank, Rep Rank |
| 4 Pareto | Cumulative Revenue % (Product), Top 20% Products Revenue Share, Top 20% Reps Revenue Share |
| 5 Sales Rep | Active Sales Reps, Revenue per Rep |

All divisions use `DIVIDE`. `Revenue YoY %` compares the latest year in the current filter context
with the year before (2014 vs 2013 when no year is selected: +3.3%). For 2013 there is no prior year in the data, so the
KPI card shows "No prior year" instead of a blank. The Top 20% measures use
`TOPN` over `ADDCOLUMNS(ALLSELECTED(...))`, so they respect the slicers.

## Report pages

1. **Executive Overview**: KPI cards, revenue trend, YoY
2. **Product & Region Deep Dive**: product ranking, Pareto, Region → State → City drill-down
3. **Sales Rep Performance**: rep ranking and revenue per rep

Year, Region and Product slicers are synced across pages.

## How to open

1. Install **Power BI Desktop** (Windows, free).
2. Download or clone this repository and open `Nestle_Sales.pbip`.
3. Home → Transform data → Edit parameters → set **FilePath** to the full path of `Sales.xlsx` on your computer.
4. Click **Refresh**. The cards should show the control figures above.

If Power BI asks about preview features, turn on the Power BI Project (.pbip), TMDL and PBIR options
under File → Options → Preview features and restart.

## Repository structure

```
Nestle_Sales.pbip                 entry point
Nestle_Sales.SemanticModel/       data model: tables, relationships, Power Query, DAX (TMDL)
Nestle_Sales.Report/              report pages and visuals (PBIR)
Sales.xlsx                        source data
images/                           report screenshots
```

## AI use

This project was built with help from an AI assistant (Claude), which generated the data model,
Power Query steps, DAX measures and report files. I opened, refreshed and checked the report in
Power BI Desktop myself, and I am working through every part of it (model, cleaning, DAX) so that
I can explain and change it on my own.

**Author:** Dostonbek Xo'jamnazarov, Economics & Data Science, New Uzbekistan University
