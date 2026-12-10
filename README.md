# Coffee Shop Sales Analysis

An Excel-based analysis of transaction-level coffee-shop sales that identifies revenue trends, product demand, store performance, and peak ordering times.

![Coffee Shop Sales Dashboard](./Coffee_Shop_Sales_Dashboard.png)

> **Repository note:** The dashboard above is a static export. The committed workbook contains one raw Transactions sheet, not the underlying dashboard worksheet, formulas, PivotTables, charts, or slicers.

## Business problem

A coffee-shop operator needs a concise view of sales performance to understand when customers buy, what they buy, and how locations compare. This project uses six months of transaction data to surface sales, order volume, product mix, store results, and hourly demand.

## Data, tools, and workflow

- **Microsoft Excel:** one workbook with 149,116 transaction rows and 11 source fields.
- **Period:** 01-Jan-2023 to 30-Jun-2023.
- **Source fields:** transaction date/time, quantity, store, unit price, product category, type, and detail.
- **Dashboard asset:** a static PNG export of the intended sales dashboard.
- **Analysis approach:** validate sales as transaction quantity × unit price; group the raw data by month, hour, weekday, store, category, and product type; then reconcile the results to the dashboard image.

The workbook contains no formulas, Excel Tables, PivotTables, charts, filters, or saved dashboard objects. This README therefore describes the data analysis and static export, not unverified Excel implementation details.

## KPI snapshot

| Metric | Verified result |
|---|---:|
| Total sales | $698,812.33 |
| Transactions | 149,116 |
| Quantity sold | 214,470 |
| Average sales per transaction | $4.69 |
| Average quantity per transaction | 1.44 |
| Date coverage | 01-Jan-2023 to 30-Jun-2023 |

## Dashboard features

The static dashboard presents:

- KPI cards for total sales, total footfall, average bill/person, and average order/person.
- Quantity ordered by hour, with 10:00 as the peak hour.
- Sales mix by product category and order mix by size.
- Sales and transaction comparison across Astoria, Hell's Kitchen, and Lower Manhattan.
- Top-five product types by sales and weekday order volume.
- Month and weekday controls shown in the export. Their interactivity cannot be verified because the underlying dashboard workbook is not included.

## Key findings

- **June** is the top sales month at **$166,485.88**. **February** is lowest at **$76,145.19**.
- **10:00** is the busiest hour, with **26,713** units and **$88,673.39** in sales.
- **Coffee** is the largest category at **$269,952.45** or **38.63%** of total sales.
- **Barista Espresso** is the highest-revenue product type at **$91,406.20**.
- **Hell's Kitchen** generates the highest store sales at **$236,511.17**. Lower Manhattan has the highest sales per transaction at **$4.81**.

These are observed patterns in the supplied data, not causal conclusions.

## Repository structure

~~~text
.
├── Coffee Shop Sales.xlsx             # Raw workbook with one Transactions worksheet
├── Coffee_Shop_Sales_Dashboard.png    # Static dashboard export
├── Coffee Shop Sales Analysis.pdf     # Project objective and recommended-analysis brief
└── README.md                           # Project documentation
~~~

## Reproduce or extend the analysis

1. Open Coffee Shop Sales.xlsx and use the Transactions worksheet as the source.
2. Calculate sales for each record as transaction_qty × unit_price.
3. Summarize sales and quantity by month, hour, weekday, store location, product category, and product type.
4. Compare the results to Coffee_Shop_Sales_Dashboard.png.
5. For a refreshable rebuild, retain the workbook objects in version control: source table, documented calculated fields or Power Query steps, PivotTables, PivotCharts, and slicers.

## Known limitations

- The source does not include a customer identifier, so the dashboard label **Footfall** can only be verified as transaction-record count, not unique visitors.
- The dashboard uses a dollar symbol, but a formal currency code and source-system provenance are not documented.
- The static export does not preserve the formulas, chart ranges, filters, or slicer connections used to create it.

For the project objective and suggested business questions, see [Coffee Shop Sales Analysis.pdf](./Coffee%20Shop%20Sales%20Analysis.pdf).
