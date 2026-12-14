# Task 3 — SQL for Data Analysis

## Project overview
This project uses a small, illustrative ecommerce dataset to demonstrate SQL-based data extraction and analysis in **SQLite**. It includes customers, products, orders, and order items.

## Files
- `task3_sql_analysis.sql` — complete SQL script: schema, sample data, SELECT/WHERE/ORDER BY, GROUP BY, INNER/LEFT JOIN, a portable RIGHT JOIN equivalent, subqueries, SUM/AVG, a view, indexes, and NULL handling.
- `ecommerce.db` — ready-to-query SQLite database.
- `*_output.csv` — query result tables.
- `*_screenshot.png` — screenshot-style images of executed query outputs.
- `11_monthly_revenue_chart.png` — visual summary of monthly revenue.
- `Task3_SQL_Analysis_Report.pdf` — formatted project report.

## How to run
1. Install SQLite (free) or use DB Browser for SQLite.
2. Open `ecommerce.db`, or create a fresh database and run `task3_sql_analysis.sql`.
3. In a terminal, run:
   ```bash
   sqlite3 ecommerce.db < task3_sql_analysis.sql
   ```
   Note: The SQL script drops and recreates the project tables so it can be rerun from a clean state.

## Dataset notes
The data is synthetic and created for this assignment. It is not customer or transaction data from a real company. Dates cover July–October 2025. Revenue is calculated as `quantity * unit_price` for **Completed** orders only. Currency values are represented in Indian rupees (INR).

## Analysis included
1. Basic filtering and sorting of completed orders.
2. Revenue by product category using `GROUP BY` and `SUM`.
3. Customer/order analysis using `INNER JOIN`.
4. Customer order counts using `LEFT JOIN`.
5. Retaining all products with a `LEFT JOIN` equivalent to a `RIGHT JOIN` (portable across SQLite versions).
6. A subquery identifying customers spending above the average customer spend.
7. Completed order count, total revenue, and average order value using aggregate functions.
8. A `monthly_revenue` view for month-wise analysis.
9. Indexes on commonly joined/filtered columns and `EXPLAIN QUERY PLAN`.
10. NULL-safe revenue reporting with `COALESCE`.

## SQL dialect note
SQLite is used for this submission. SQLite supports `INNER JOIN` and `LEFT JOIN`. To keep the task portable across SQLite versions, the RIGHT JOIN concept is demonstrated by reversing the table order and using a `LEFT JOIN`, which returns the same retained-side result.

## Limitations
This is a compact learning dataset, so query plans may choose table scans instead of indexes. Indexes are included to demonstrate optimization practice; performance benefits are most visible on larger datasets.
