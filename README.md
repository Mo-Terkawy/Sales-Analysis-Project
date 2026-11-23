# Customer Analytics Reporting View | SQL Server

A T-SQL reporting view that turns sales transactions into customer-level metrics and rule-based segments. The project focuses on readable SQL, customer aggregation and reusable reporting logic.

## What the SQL does

The script creates `gold.report_customers` using two common table expressions:

1. **Base query:** joins `gold.fact_sales` to `gold.dim_customers`, selects customer and transaction fields, and excludes rows without an order date.
2. **Customer aggregation:** groups transactions by customer and calculates order count, sales, quantity, distinct products, last order date and purchase lifespan.

The final view adds age groups, customer segments, recency, average order value and average monthly spend.

## Segmentation rules

| Segment | Rule in the script |
| --- | --- |
| VIP | Total sales above 5,000 and purchase lifespan of at least 12 months |
| Regular | Total sales at or below 5,000 and purchase lifespan of at least 12 months |
| New | All remaining customers |

These are project-specific rules, not a predictive model. In particular, `New` is the fallback label in the SQL, rather than a verified customer acquisition status.

## Repository guide

- [view report customer.sql](view%20report%20customer.sql): original view definition with comments and calculation logic.
- [DataWarehouseAnalytics.bak](DataWarehouseAnalytics.bak): SQL Server database backup supplied with the project.

## Run the view

1. Use a compatible SQL Server instance and SQL Server Management Studio.
2. Restore the supplied database backup into a suitable local or development environment. Check the restore file paths and SQL Server version compatibility first.
3. Confirm that `gold.fact_sales` and `gold.dim_customers` exist in the selected database.
4. Open `view report customer.sql`, select that database and run it to create the view. If `gold.report_customers` already exists, review how you want to update it before running the script.
5. Query the view for reporting, for example:

```sql
SELECT TOP (100) *
FROM gold.report_customers;
```

## Metric notes

- **Recency:** month boundaries between the last order date and `GETDATE()`, so the value changes with the date the query runs.
- **Lifespan:** month boundaries between the first and last order dates.
- **Average order value:** total sales divided by distinct orders, with a zero-sales branch.
- **Average monthly spend:** total sales divided by lifespan; when lifespan is zero, the script returns total sales.
- **Age:** calendar-year difference from birth date, not a birthday-adjusted age calculation.

Division precision depends on the source column types. Read these definitions before comparing the results with other customer reports.

The original SQL and database backup are retained unchanged. No business impact or causal result is claimed.
