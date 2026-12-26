# Beginner 04: `UPDATE` & `DELETE`

## In Simple Words

Data changes over time: a user updates their email, a product goes on sale, or an old order is cancelled.
- **`UPDATE`** modifies existing rows in a table.
- **`DELETE`** removes existing rows from a table.

Both commands are powerful—and dangerous if you forget the **`WHERE`** clause, because without `WHERE`, they will modify or erase **every single row** in the table!

---

## Step-by-Step Examples

### Example 1: Updating Specific Columns
```sql
-- Change the price of product #2 and mark it out of stock
UPDATE products
SET price = 69.99,
    in_stock = FALSE
WHERE id = 2;
```

### Example 2: Updating Based on Current Values
```sql
-- Give a 10% discount to all products priced over $50
UPDATE products
SET price = price * 0.90
WHERE price > 50;
```

### Example 3: Deleting Specific Rows
```sql
-- Remove a single product by its ID
DELETE FROM products
WHERE id = 3;

-- Remove all discontinued/out-of-stock products
DELETE FROM products
WHERE in_stock = FALSE;
```

---

## Key Concepts & Rules

| Command | Syntax | What It Does |
| :--- | :--- | :--- |
| `UPDATE` | `UPDATE tbl SET col = val WHERE cond;` | Updates matching rows |
| `DELETE` | `DELETE FROM tbl WHERE cond;` | Deletes matching rows |
| `TRUNCATE` | `TRUNCATE TABLE tbl;` | Quickly empties the entire table (keeps table structure) |
| `DROP TABLE` | `DROP TABLE tbl;` | Completely destroys the table and its data |

---

## Common Mistakes / Tips

> **Tip:** **The Golden Rule of `UPDATE` and `DELETE`:** Always run a `SELECT * FROM table WHERE ...` *first* with the exact same `WHERE` condition! Once you confirm it selects only the rows you intend, replace `SELECT *` with `DELETE` or `UPDATE`.

> **Tip:** Never run `UPDATE users SET role = 'admin';` or `DELETE FROM users;` without a `WHERE` clause unless you truly mean to change or wipe the entire table!

---

## Mini Exercise

1. Insert a temporary test row into `products`: `INSERT INTO products (id, name, price) VALUES (99, 'Test Item', 10.00);`.
2. Run `SELECT * FROM products WHERE id = 99;` to verify it exists.
3. Use `UPDATE` to change its `name` to `'Updated Test Item'` and `price` to `15.00`.
4. Verify the change with `SELECT`, then safely remove only that row using `DELETE FROM products WHERE id = 99;`.
