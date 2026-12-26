# Intermediate 01: Primary Keys & Foreign Keys

## In Simple Words

Why are they called **Relational** Databases? Because tables relate to one another!
- A **Primary Key (`PRIMARY KEY`)** is a unique ID badge for every row in a table (like a national ID number—no two rows can share it, and it can never be empty).
- A **Foreign Key (`FOREIGN KEY`)** is a column in one table that points to the Primary Key of *another* table, linking them together safely.

---

## Step-by-Step Examples

### Example 1: Creating Parent & Child Tables
```sql
-- Parent table: customers
CREATE TABLE customers (
  id SERIAL PRIMARY KEY,          -- Auto-incrementing unique ID (PostgreSQL)
  name VARCHAR(100) NOT NULL,
  email VARCHAR(100) UNIQUE NOT NULL
);

-- Child table: orders (each order belongs to ONE customer)
CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  customer_id INT NOT NULL,
  total_amount DECIMAL(10, 2) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (customer_id) REFERENCES customers(id)
);
```

### Example 2: How Foreign Keys Protect Data Integrity
```sql
-- First, insert a customer (gets id = 1)
INSERT INTO customers (name, email) VALUES ('Sokha', 'sokha@example.com');

-- ✅ Valid: customer_id 1 exists in customers
INSERT INTO orders (customer_id, total_amount) VALUES (1, 49.99);

-- ❌ Error: Foreign Key violation! There is no customer with id = 999
INSERT INTO orders (customer_id, total_amount) VALUES (999, 25.00);
```

### Example 3: Cascading Deletes (`ON DELETE CASCADE`)
```sql
-- If a customer is deleted, automatically delete their orders too
CREATE TABLE orders_cascade (
  id SERIAL PRIMARY KEY,
  customer_id INT NOT NULL REFERENCES customers(id) ON DELETE CASCADE,
  total_amount DECIMAL(10, 2) NOT NULL
);
```

---

## Key Concepts & Rules

| Key / Constraint | Purpose | Rules |
| :--- | :--- | :--- |
| `PRIMARY KEY` | Uniquely identifies each row | Must be unique and `NOT NULL` |
| `FOREIGN KEY` | Links to a Primary Key in another table | Value must exist in the referenced table (or be `NULL`) |
| `UNIQUE` | Prevents duplicate values in a column | E.g., two users cannot share the same `email` |
| `ON DELETE CASCADE` | Auto-deletes child rows when parent is deleted | Use carefully so you don't lose important history |
| `ON DELETE RESTRICT` | Blocks deleting a parent if child rows exist | Default safe behavior in most databases |

---

## Common Mistakes / Tips

> **Tip:** Never store comma-separated IDs in a single column (like `order_ids = "1,2,3"`). Instead, put a Foreign Key (`customer_id`) on the child table—that's how relational databases are designed to work!

> **Tip:** Use `ON DELETE RESTRICT` (the default) for financial records like `orders` or `invoices` so you don't accidentally wipe accounting history when a user account is deleted.

---

## Mini Exercise

1. Design two tables: `authors` (`id`, `name`) and `books` (`id`, `title`, `published_year`, `author_id`).
2. Add a `PRIMARY KEY` to both tables and a `FOREIGN KEY` on `books.author_id` referencing `authors(id)`.
3. Insert 1 author and 2 books written by that author.
4. Try inserting a book with `author_id = 999` and observe the Foreign Key error.
