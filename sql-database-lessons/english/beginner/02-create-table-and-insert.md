# Beginner 02: `CREATE TABLE` & `INSERT INTO`

## In Simple Words

Before you can store any data in a database, you must first build the container—that's **`CREATE TABLE`**. You tell the database the table's name, what columns it has, and what kind of data each column accepts (numbers, text, dates).

Once the table exists, **`INSERT INTO`** is how you add new rows of data into it.

---

## Step-by-Step Examples

### Example 1: Creating a Table with Data Types
```sql
-- Create a 'products' table with 4 columns
CREATE TABLE products (
  id INT PRIMARY KEY,          -- Unique whole number for each product
  name VARCHAR(100) NOT NULL,  -- Text up to 100 chars, cannot be empty
  price DECIMAL(10, 2) NOT NULL, -- Price with 2 decimal places (e.g., 19.99)
  in_stock BOOLEAN DEFAULT TRUE  -- True/false, defaults to TRUE if omitted
);
```

### Example 2: Inserting a Single Row
```sql
-- List the columns first, then provide matching VALUES in the same order
INSERT INTO products (id, name, price, in_stock)
VALUES (1, 'Wireless Mouse', 24.50, TRUE);
```

### Example 3: Inserting Multiple Rows at Once
```sql
-- You can omit 'in_stock' and it will automatically use DEFAULT TRUE
INSERT INTO products (id, name, price)
VALUES
  (2, 'Mechanical Keyboard', 79.99),
  (3, 'USB-C Hub', 35.00);
```

---

## Key Concepts & Rules

| Data Type | Stores What? | Example |
| :--- | :--- | :--- |
| `INT` / `INTEGER` | Whole numbers | `1`, `42`, `-10` |
| `VARCHAR(n)` / `TEXT` | Text strings (up to `n` chars or unlimited) | `'Phnom Penh'` |
| `DECIMAL(10, 2)` | Exact decimal numbers (best for money!) | `19.99`, `1250.00` |
| `BOOLEAN` | True or false flags | `TRUE`, `FALSE` |
| `DATE` / `TIMESTAMP` | Calendar dates and date+time | `'2026-05-01'` |

- **`NOT NULL`:** Prevents a column from being left empty.
- **`DEFAULT`:** Provides an automatic value if none is given during `INSERT`.

---

## Common Mistakes / Tips

> **Tip:** Always use **single quotes** (`'Wireless Mouse'`) for text values in SQL, never double quotes (`"..."`). Double quotes are reserved for column/table identifiers in PostgreSQL and SQLite!

> **Tip:** Use `DECIMAL` (or `NUMERIC`) for money and prices—never `FLOAT`, because floating-point math can cause tiny rounding errors (like `$0.10 + $0.20 = $0.30000000000000004`).

---

## Mini Exercise

1. Open an SQLite or PostgreSQL playground (or local database).
2. Write a `CREATE TABLE` statement for a `users` table with:
   - `id` (`INT PRIMARY KEY`)
   - `username` (`VARCHAR(50) NOT NULL`)
   - `email` (`VARCHAR(100) NOT NULL`)
   - `is_active` (`BOOLEAN DEFAULT TRUE`)
3. Use `INSERT INTO` to add 3 different users into your `users` table.
4. Run `SELECT * FROM users;` to verify your rows were saved.
