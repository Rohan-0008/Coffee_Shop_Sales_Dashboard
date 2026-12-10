# Coffee Shop Sales Analysis

An Excel-based analysis of 149,116 coffee-shop transactions that turns raw sales data into operational insights on demand timing, product mix, and store performance.

![Coffee Shop Sales Dashboard](./Coffee_Shop_Sales_Dashboard.png)

## Business problem

Coffee-shop managers need a practical view of when demand occurs, which products drive revenue, and how locations differ. This project analyzes six months of transactions to support staffing, product availability, and store-level performance reviews.

## Tools and analytical workflow

- **Microsoft Excel:** transaction-level source data, helper fields, PivotTable-based analysis, charts, and month/day filtering in the live dashboard version.
- **Data model:** 149,116 transactions from 01-Jan-2023 to 30-Jun-2023 across Astoria, Hell's Kitchen, and Lower Manhattan.
- **Measures:** sales are calculated as transaction quantity × unit price, then analyzed by month, weekday, hour, store, product category, product type, and size.
- **Dashboard views:** KPIs, hourly demand, category/size mix, store comparison, top products, and weekday order volume.

## KPI snapshot

| Metric | Result |
|---|---:|
| Total sales | $698,812.33 |
| Transactions | 149,116 |
| Quantity sold | 214,470 |
| Average sales per transaction | $4.69 |
| Average quantity per transaction | 1.44 |
| Date coverage | 01-Jan-2023 to 30-Jun-2023 |

## Analytical highlights

### 1. Sales accelerated sharply through the period

Sales rose from **$76,145.19 in February** to **$166,485.88 in June**, a **118.6%** increase. May and June together account for **46.3%** of six-month revenue. This makes the late-period demand increase the most important trend to investigate when planning future capacity and inventory.

### 2. The morning window drives a disproportionate share of revenue

The **08:00-10:00** window produces **$256,542.79** in sales, or **36.7%** of all revenue. **10:00** is the peak hour alone, with **26,713** units and **$88,673.39** in sales. Staffing and product preparation should be evaluated first around this three-hour window.

### 3. Store revenue is balanced, but customer spend differs

Hell's Kitchen leads total sales at **$236,511.17** and has the most transactions (**50,735**). Lower Manhattan has fewer transactions (**47,782**) but the highest average sales per transaction at **$4.81**, compared with **$4.59** at Astoria. This suggests a useful store-level question: what mix or basket drivers support higher spend in Lower Manhattan?

### 4. Coffee and Tea anchor the product mix

Coffee contributes **$269,952.45 (38.6%)** of sales and Tea contributes **$196,405.95 (28.1%)**. Together, they generate **66.7%** of revenue. Barista Espresso is the highest-revenue product type at **$91,406.20**; the five leading product types account for **51.4%** of sales.

### 5. Weekday sales are stable, with a small Monday lead

Monday has the highest sales at **$101,677.28**, while Friday has the most transactions (**21,701**). Sales are closely grouped across the week, with only a **4.9%** gap between Monday and Saturday. A stable baseline schedule is likely more appropriate than large weekday-specific staffing swings.

### 6. Size classification needs attention

Records marked **Not Defined** represent **44,518 transactions (29.9%)**. This is a material data-quality gap: clearer size capture would improve product-mix and upsell analysis.

These findings describe patterns in the supplied data. They do not prove the causes of changing demand or customer behaviour.

## Dashboard features

- Month and weekday filters for period-level analysis.
- KPI cards for total sales, transaction count, average bill, and average quantity.
- Hourly quantity trend for identifying service peaks.
- Product-category and size distribution views.
- Store comparison by sales and transaction count.
- Top-product and weekday performance charts.

## Repository structure

~~~text
.
├── Coffee Shop Sales.xlsx             # Raw transaction workbook
├── Coffee_Shop_Sales_Dashboard.png    # Static dashboard preview
├── Coffee Shop Sales Analysis.pdf     # Project objective and analysis brief
└── README.md                           # Project documentation
~~~

## Reproduce or extend the analysis

1. Open Coffee Shop Sales.xlsx and use the Transactions worksheet as the source.
2. Calculate sales as transaction quantity × unit price.
3. Create month, weekday, hour, and product-size fields if they are not already present.
4. Build PivotTables for the KPIs and breakdowns above; use Month Name and Day Name as dashboard filters.
5. Reconcile PivotTable totals to the source before publishing the dashboard.

## Repository note

The dashboard image in this repository is a static export. The live Excel dashboard used for the analysis includes month/day slicers, PivotTables, and charts, but that interactive workbook is not yet versioned here. Adding it would make the project fully refreshable and auditable.

For the project objective and suggested questions, see [Coffee Shop Sales Analysis.pdf](./Coffee%20Shop%20Sales%20Analysis.pdf).
