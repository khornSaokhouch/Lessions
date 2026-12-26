# Beginner 03: `SELECT`, `WHERE`, `ORDER BY` & `LIMIT`

## In Simple Words

Having thousands of rows in a database isn't useful if you always have to look at all of them. SQL lets you ask precise questions:
- **`SELECT`** chooses *which columns* to show.
- **`WHERE`** filters *which rows* match your condition.
- **`ORDER BY`** sorts the results (A–Z, or highest to lowest).
- **`LIMIT`** caps how many rows come back (great for "Top 5" lists or pagination).

---

## Step-by-Step Examples

### Example 1: Filtering Rows with `WHERE`
```sql
-- Find all products that cost more than $30 and are currently in stock
SELECT name, price
FROM products
WHERE price > 30 AND in_stock = TRUE;
```

### Example 2: Pattern Matching (`LIKE`) & Lists (`IN`)
```sql
-- Find products whose name contains 'Keyboard' (case-insensitive in some DBs, or use ILIKE in Postgres)
SELECT * FROM products
WHERE name LIKE '%Keyboard%';

-- Find products with ID 1, 3, or 5
SELECT * FROM products
WHERE id IN (1, 3, 5);
```

### Example 3: Sorting (`ORDER BY`) and Limiting (`LIMIT`)
```sql
-- Get the 3 most expensive products, sorted from highest price to lowest
SELECT name, price
FROM products
ORDER BY price DESC
LIMIT 3;
```

---

## Key Concepts & Rules

| Clause | Purpose | Example |
| :--- | :--- | :--- |
| `WHERE` | Filter rows by condition | `WHERE age >= 18` |
| `AND` / `OR` | Combine multiple conditions | `WHERE role = 'admin' OR active = TRUE` |
| `LIKE` | Match text patterns (`%` = any characters) | `WHERE email LIKE '%@gmail.com'` |
| `IS NULL` | Check for missing/empty values | `WHERE phone IS NULL` |
| `ORDER BY` | Sort results (`ASC` = ascending, `DESC` = descending) | `ORDER BY created_at DESC` |
| `LIMIT` | Return at most `N` rows | `LIMIT 10` |

**Clause Execution Order (How to write them):**
`SELECT` → `FROM` → `WHERE` → `ORDER BY` → `LIMIT`

---

## Common Mistakes / Tips

> **Tip:** Never write `WHERE phone = NULL`! In SQL, `NULL` means "unknown", so `= NULL` always evaluates to unknown (false). Always use `WHERE phone IS NULL` or `WHERE phone IS NOT NULL`.

> **Tip:** Avoid `SELECT *` in production application code—list only the columns you actually need (`SELECT id, name`). It makes queries faster and prevents bugs if new columns are added later.

---

## Mini Exercise

Using the `users` or `products` table from Lesson 02:
1. Write a query to select all rows where `price` is between `20` and `80` (`WHERE price BETWEEN 20 AND 80`).
2. Write a query to find all users whose `email` ends with `'@example.com'` using `LIKE`.
3. Sort all products by `name` alphabetically (`ASC`) and return only the first `2` rows (`LIMIT 2`).
