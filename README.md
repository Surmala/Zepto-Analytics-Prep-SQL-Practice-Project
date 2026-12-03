# Quick-Commerce Analytics Practice Project (Zepto-style)

# A practice project build while preparing for a quick-commerce analytics (SQL,Python,BI).Documenting the Dataset ,the setup ,the mistakes I hit and how i fixed them.

## 1. Important Note on the Data:
 ### The dateset is synthetic ,It was generated with Claude .It is not a real Zepto data and none of its numbers should be quoted as a real business results .
 ###  Purpose: To practice the methods: SQL,Validation,Cohort analysis,story-telling
 ###  The generator plants realistic patterns to discover: peak-hour delivery delays, lower ratings for slow deliveries, heavy-tailed order frequency,     customer churn, and wastage concentrated in perishables.

  Patterns deliberately planted in the data, so there is something to discover:
- Longer delivery times at peak evening hours (7-9 PM)
- Lower ratings when delivery takes more than 20 minutes
- Heavy-tailed order frequency (a few customers order a lot) and customer churn
- Wastage concentrated in perishable categories (fruits, vegetables, dairy, frozen)

## 2. Dataset

| Table | Rows | Description |
|---|---|---|
| orders | 16,041 | One row per order: customer, store, rider, timestamp, status, GMV, discount, delivery fee, coupon, delivery time, rating |
| order_items | 73,432 | Product lines per order |
| inventory_daily | 143,505 | Daily opening stock, stock-out flag, wastage units per store and product (about 65% of all store x product x day combinations) |
| customers | 3,000 | Signup date, home store, acquisition channel, platform |
| products | 120 | 8 categories, MRP, selling price, cost price, shelf life |
| dark_stores | 10 | Stores across Bengaluru, Mumbai and Delhi NCR |
| delivery_partners | 200 | Riders and their stores |

Tools: MySQL Workbench (SQL), Python/pandas (cohorts, stats), Power BI or Tableau (dashboard), Excel (pivots).

## 3. Import log: mistakes and fixes

| # | Issue | How I found it | Fix | Lesson |
|---|---|---|---|---|
| 1 | The Workbench import wizard loaded `orders` with **11,990 rows instead of 16,041** | Compared `COUNT(*)` against the expected count from the generator | Dropped the table, recreated it with explicit types, reloaded | Always reconcile row counts after an import |
| 2 | Date and numeric columns imported as **text** (`order_ts`, `gmv`) | `DESCRIBE orders` | Recreated the table with `DATETIME` and `DECIMAL` types | The wizard guesses types and can reject rows it cannot convert |
| 3 | Import was very slow (`inventory_daily` took about 24 minutes) | Wizard result screen | Use `LOAD DATA LOCAL INFILE` instead of row-by-row inserts | Bulk loading is much faster |
| 4 | Blank `rating` and `coupon_code` values arrive as empty strings | Reviewed the CSV | Convert blanks to NULL on load with `NULLIF(@col,'')` | Blanks are not NULLs until you make them so |
| 5 | Worried that `inventory_daily` looked small | Compared with 143,505 expected | Confirmed it was complete: the generator samples about 65% of store x product x day combinations | Know how the data was built before calling it wrong |

## 4. Validation checklist (run after every import)

```sql
-- Row counts vs expected
SELECT 'orders' tbl, COUNT(*) n FROM orders                      -- 16041
UNION ALL SELECT 'order_items', COUNT(*) FROM order_items        -- 73432
UNION ALL SELECT 'inventory_daily', COUNT(*) FROM inventory_daily -- 143505
UNION ALL SELECT 'customers', COUNT(*) FROM customers            -- 3000
UNION ALL SELECT 'products', COUNT(*) FROM products              -- 120
UNION ALL SELECT 'dark_stores', COUNT(*) FROM dark_stores        -- 10
UNION ALL SELECT 'delivery_partners', COUNT(*) FROM delivery_partners; -- 200

-- Column types across the schema
SELECT table_name, column_name, data_type, column_type, is_nullable
FROM information_schema.columns
WHERE table_schema = 'zepto'
ORDER BY table_name, ordinal_position;

-- Duplicate keys
SELECT order_id, COUNT(*) FROM orders GROUP BY order_id HAVING COUNT(*) > 1;

-- Orphan check (expect 0)
SELECT COUNT(*) FROM order_items oi
LEFT JOIN orders o USING(order_id) WHERE o.order_id IS NULL;

-- Status values and date range
SELECT status, COUNT(*) FROM orders GROUP BY status;
SELECT MIN(order_ts), MAX(order_ts) FROM orders;
```

## 5. Analysis questions

### SQL
1. GMV, orders and AOV by city (delivered only)
2. Month-over-month GMV growth (CTE + `LAG`)
3. Store ranking within each city (`RANK` with `PARTITION BY`)
4. Gross margin % by category
5. Delivery time bucket vs average rating
6. Days between a customer's consecutive orders
7. 30-day repeat rate of new customers
8. Pareto: share of customers driving 80% of GMV
9. Stock-out rate by store and category
10. Wastage cost by category

### Business cases
1. GMV dropped 8% week over week: how do you investigate?
2. Should we open a new dark store in Powai or expand Andheri?
3. Are discounts worth it? Compare retention of WELCOME50 users vs others.
4. Why is delivery time higher at 8-9 PM, and what would you do?
5. Which categories should we push or cut (margin, wastage, stock-outs)?
6. Which acquisition channel performs best?

## 6. Findings (fill in from your own query results)

For each finding, use: **Insight, Evidence, Impact, Action.**

| Question | Insight | Evidence (numbers) | Recommendation |
|---|---|---|---|
| Delivery time vs rating | _add_ | _add_ | _add_ |
| Peak-hour delays | _add_ | _add_ | _add_ |
| Category margin vs wastage | _add_ | _add_ | _add_ |
| Repeat rate and cohorts | _add_ | _add_ | _add_ |

## 7. Skills practised

SQL (joins, CTEs, window functions, subqueries), data cleaning and validation, cohort and funnel analysis, A/B testing basics, unit economics, dashboarding, and communicating insights to non-technical stakeholders. I also used AI as an assistant to generate the practice data and drafts, and I verified its output by reconciling counts and types.

## 8. Files in this project

- `generate_zepto_data.py`
- `schema.sql`
- `zepto_data/*.csv`
- `queries.sql`
- `README.md`
