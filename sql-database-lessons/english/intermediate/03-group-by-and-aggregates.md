# Intermediate 03: `GROUP BY` & Aggregate Functions

## In Simple Words

Instead of reading 10,000 individual order rows, managers want summaries: *"What is our total revenue?"*, *"How many orders did each customer place?"*, or *"Which category has the highest average price?"*

**Aggregate functions** (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`) collapse many rows into a single summary number. **`GROUP BY`** splits rows into buckets first (e.g., one bucket per customer) and runs the aggregate function on each bucket.

---

## Step-by-Step Examples

### Example 1: Basic Aggregates Across a Whole Table
```sql
-- Calculate overall order statistics
SELECT
  COUNT(*) AS total_orders,
  SUM(total_amount) AS total_revenue,
  AVG(total_amount) AS average_order_value,
  MAX(total_amount) AS largest_order
FROM orders;
```

### Example 2: Grouping by Customer (`GROUP BY`)
```sql
-- Count orders and total spending PER customer
SELECT
  c.name,
  COUNT(o.id) AS order_count,
  COALESCE(SUM(o.total_amount), 0) AS total_spent
FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id
GROUP BY c.id, c.name
ORDER BY total_spent DESC;
```

### Example 3: Filtering Groups with `HAVING`
```sql
-- Find VIP customers who have spent more than $100 in total
-- Note: WHERE filters rows BEFORE grouping; HAVING filters groups AFTER grouping!
SELECT
  customer_id,
  COUNT(*) AS order_count,
  SUM(total_amount) AS total_spent
FROM orders
GROUP BY customer_id
HAVING SUM(total_amount) > 100;
```

---

## Key Concepts & Rules

| Function / Clause | Purpose | Example |
| :--- | :--- | :--- |
| `COUNT(*)` / `COUNT(col)` | Counts rows (or non-null values in `col`) | `COUNT(o.id)` |
| `SUM(col)` | Adds up numeric values | `SUM(price)` |
| `AVG(col)` | Calculates the average | `AVG(score)` |
| `MIN(col)` / `MAX(col)` | Finds smallest / largest value | `MAX(created_at)` |
| `GROUP BY` | Groups rows sharing the same value(s) | `GROUP BY category` |
| `HAVING` | Filters grouped results (uses aggregates) | `HAVING COUNT(*) >= 3` |

---

## Common Mistakes / Tips

> **Tip:** Every column in your `SELECT` list must either be **inside an aggregate function** (`SUM(amount)`) or listed in **`GROUP BY`**! Otherwise, SQL doesn't know which row's value to display for the group.

> **Tip:** Know when to use `WHERE` vs `HAVING`:
> - Use **`WHERE`** to filter individual rows *before* grouping (e.g., `WHERE status = 'paid'`).
> - Use **`HAVING`** to filter summary results *after* grouping (e.g., `HAVING SUM(total) > 500`).

---

## Mini Exercise

1. Using your `orders` table, write a query to find the total number of orders and the `AVG(total_amount)`.
2. Write a `GROUP BY` query to show how many books each author has written (`COUNT(books.id)`).
3. Add a `HAVING COUNT(books.id) >= 2` clause to show only authors with 2 or more books.
4. Use `COALESCE(SUM(...), 0)` so customers with no orders show `0` instead of `NULL`.
