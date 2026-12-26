# Intermediate 02: `JOIN`s (`INNER JOIN` & `LEFT JOIN`)

## In Simple Words

Because data is split across multiple tables (`customers` and `orders`), you often need to combine them back together when asking questions—for example: *"Show me every order along with the customer's name."*

**`JOIN`** stitches two tables together using their matching Key columns (`orders.customer_id = customers.id`):
- **`INNER JOIN`** returns only rows that have a match in **both** tables.
- **`LEFT JOIN`** returns **all** rows from the left table, even if there is no match in the right table (filling missing columns with `NULL`).

---

## Step-by-Step Examples

### Example 1: `INNER JOIN` (Only Matching Rows)
```sql
-- Show orders that have a matching customer
SELECT
  orders.id AS order_id,
  customers.name AS customer_name,
  orders.total_amount
FROM orders
INNER JOIN customers ON orders.customer_id = customers.id;
```

### Example 2: `LEFT JOIN` (Keep All Left-Table Rows)
```sql
-- Show ALL customers, even those who have NEVER placed an order!
-- Customers with 0 orders will have NULL for order_id and total_amount.
SELECT
  c.name AS customer_name,
  o.id AS order_id,
  o.total_amount
FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id;
```

### Example 3: Finding Unmatched Rows with `LEFT JOIN`
```sql
-- Find customers who have NEVER placed an order
SELECT c.id, c.name, c.email
FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id
WHERE o.id IS NULL;
```

---

## Key Concepts & Rules

| Join Type | What It Returns | Best Use Case |
| :--- | :--- | :--- |
| `INNER JOIN` | Only rows where both tables match | Getting orders with valid customer details |
| `LEFT JOIN` | All rows from left table + matches from right | Listing all users and their optional orders |
| `RIGHT JOIN` | All rows from right table + matches from left | Rarely needed (just swap tables and use `LEFT JOIN`) |
| **Table Aliases** | Short names like `customers c` and `orders o` | Makes long `JOIN` queries clean and readable |

---

## Common Mistakes / Tips

> **Tip:** Always specify the table name or alias before shared column names (write `c.id`, not just `id`). Otherwise SQL throws an `"ambiguous column name: id"` error because both tables have an `id` column!

> **Tip:** Be careful when putting a `WHERE` filter on the right-hand table of a `LEFT JOIN` (e.g., `WHERE o.total_amount > 50`). That turns your `LEFT JOIN` into an `INNER JOIN` because `NULL` rows fail the condition! Put right-table conditions inside the `ON` clause if you still want unmatched left rows.

---

## Mini Exercise

Using the `authors` and `books` tables from Intermediate 01:
1. Insert a new author who hasn't written any books yet.
2. Write an `INNER JOIN` query to list every book title alongside its author's name.
3. Write a `LEFT JOIN` query to list **all** authors and their books (the new author should appear with `NULL` for book title).
4. Add `WHERE books.id IS NULL` to find authors with zero books.
