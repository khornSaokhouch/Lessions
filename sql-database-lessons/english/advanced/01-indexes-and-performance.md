# Advanced 01: Indexes & Query Performance

## In Simple Words

Imagine looking for a word in a 1,000-page textbook. Without an index at the back, you'd have to flip through every single page from page 1 to page 1,000 (a **Full Table Scan**). With an index, you jump straight to the exact page in milliseconds!

A database **Index** is a special lookup structure (usually a B-Tree) that makes `SELECT ... WHERE ...`, `JOIN`, and `ORDER BY` queries dramatically faster on large tables.

---

## Step-by-Step Examples

### Example 1: Creating a Single-Column Index
```sql
-- Speed up lookups by email (e.g., during user login)
CREATE INDEX idx_users_email ON users(email);

-- Now this query jumps directly to the matching row instead of scanning the whole table
SELECT id, name FROM users WHERE email = 'sokha@example.com';
```

### Example 2: Composite (Multi-Column) Index
```sql
-- Useful when you frequently filter by BOTH customer_id and status together
CREATE INDEX idx_orders_customer_status ON orders(customer_id, status);

-- ✅ Uses the composite index effectively
SELECT * FROM orders WHERE customer_id = 42 AND status = 'paid';
```

### Example 3: Inspecting Query Speed with `EXPLAIN`
```sql
-- Ask the database to show its execution plan (without running or with EXPLAIN ANALYZE)
EXPLAIN ANALYZE
SELECT * FROM orders WHERE customer_id = 42;
```
Look for **Index Scan** (fast) instead of **Seq Scan** / **Full Table Scan** (slow on big tables).

---

## Key Concepts & Rules

| Concept | What It Means | Trade-off |
| :--- | :--- | :--- |
| **B-Tree Index** | Default sorted tree index for `=`, `<`, `>`, `BETWEEN` | Very fast reads |
| **Unique Index** | Enforces uniqueness + speeds up lookups | Automatically created for `PRIMARY KEY` and `UNIQUE` |
| **Composite Index** | Index on `(col_a, col_b)` | Helps queries filtering on `col_a` or `(col_a, col_b)` |
| **Write Overhead** | Every `INSERT`, `UPDATE`, `DELETE` must also update indexes | Too many indexes slow down writes! |

---

## Common Mistakes / Tips

> **Tip:** Don't index every column blindly! Indexes take up disk space and slow down `INSERT` and `UPDATE` operations. Only index columns frequently used in `WHERE`, `JOIN ... ON`, and `ORDER BY`.

> **Tip:** Remember the **Leftmost Prefix Rule** for composite indexes: an index on `(customer_id, status)` helps queries filtering by `customer_id` alone, or `customer_id AND status`, but usually *not* queries filtering by `status` alone.

---

## Mini Exercise

1. Check what indexes already exist on your `orders` or `users` table (e.g., `\d orders` in PostgreSQL or `PRAGMA index_list('orders');` in SQLite).
2. Create an index `idx_books_author` on `books(author_id)`.
3. Run `EXPLAIN` (or `EXPLAIN QUERY PLAN` in SQLite) on `SELECT * FROM books WHERE author_id = 1;` and observe whether it uses the index.
