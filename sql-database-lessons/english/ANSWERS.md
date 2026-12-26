# SQL & PostgreSQL Homework Answers (10 Solutions)

Complete working PostgreSQL solutions for all 10 exercises in [HOMEWORK.md](./HOMEWORK.md).

---

## Beginner Solutions

### Answer 1: Design a `books` Table Blueprint
```sql
CREATE TABLE books (
  id SERIAL PRIMARY KEY,
  title VARCHAR(150) NOT NULL,
  author VARCHAR(100) NOT NULL,
  published_year INTEGER,
  available BOOLEAN DEFAULT TRUE
);

-- All columns
SELECT * FROM books;

-- Specific columns
SELECT title, author FROM books;
```
**Explanation:** `SERIAL` auto-increments the primary key, `VARCHAR(n)` stores bounded text, `INTEGER` stores whole years, and `BOOLEAN` tracks true/false availability.

---

### Answer 2: Students Table
```sql
CREATE TABLE students (
  id SERIAL PRIMARY KEY,
  full_name VARCHAR(100) NOT NULL,
  email VARCHAR(120) UNIQUE NOT NULL,
  age INTEGER,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO students (full_name, email, age)
VALUES
  ('Sokha Chan', 'sokha@example.com', 20),
  ('Dara Keo', 'dara@example.com', 22),
  ('Vanna Meas', 'vanna@example.com', 19);
```
**Explanation:** `UNIQUE NOT NULL` prevents duplicate or missing emails, and `DEFAULT CURRENT_TIMESTAMP` automatically records when each row was inserted.

---

### Answer 3: Filtering Products
```sql
SELECT name, price
FROM products
WHERE category = 'Electronics' AND price < 500
ORDER BY price DESC
LIMIT 5;
```
**Explanation:** `WHERE` filters rows before sorting, `ORDER BY price DESC` puts the most expensive matching items first, and `LIMIT 5` caps the result set.

---

### Answer 4: Updating & Cleaning Up Inventory
```sql
-- 1. Increase Accessories price by 10%
UPDATE products
SET price = price * 1.10
WHERE category = 'Accessories';

-- 2. Set stock = 0 for product id 4
UPDATE products
SET stock = 0
WHERE id = 4;

-- 3. Delete cheap out-of-stock products
DELETE FROM products
WHERE stock = 0 AND price < 10;
```
**Explanation:** Always include a `WHERE` clause on `UPDATE` and `DELETE` so you don't accidentally modify or wipe every row in the table.

---

## Intermediate Solutions

### Answer 5: Authors & Articles
```sql
CREATE TABLE authors (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  country VARCHAR(50)
);

CREATE TABLE articles (
  id SERIAL PRIMARY KEY,
  title VARCHAR(200) NOT NULL,
  author_id INTEGER REFERENCES authors(id) ON DELETE CASCADE,
  published_at DATE
);

INSERT INTO authors (name, country)
VALUES ('Sokha Chan', 'Cambodia');

INSERT INTO articles (title, author_id, published_at)
VALUES
  ('Intro to PostgreSQL', 1, '2026-12-01'),
  ('Mastering Indexes', 1, '2026-12-10');
```
**Explanation:** `REFERENCES authors(id)` enforces referential integrity, and `ON DELETE CASCADE` automatically removes an author's articles if the author is deleted.

---

### Answer 6: Customer Orders Report
```sql
-- 1. INNER JOIN: only customers who have orders
SELECT o.id AS order_id, c.name, o.total_amount
FROM orders o
INNER JOIN customers c ON o.customer_id = c.id;

-- 2. LEFT JOIN: all customers, including 0 orders
SELECT c.name, COUNT(o.id) AS order_count
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
GROUP BY c.id, c.name
ORDER BY order_count DESC;
```
**Explanation:** `COUNT(o.id)` counts non-null order IDs (returning `0` for customers with no matching orders), whereas `COUNT(*)` would return `1` for unmatched `LEFT JOIN` rows.

---

### Answer 7: Sales Summary
```sql
SELECT
  status,
  COUNT(*) AS order_count,
  SUM(total_amount) AS total_revenue,
  ROUND(AVG(total_amount), 2) AS avg_order
FROM orders
GROUP BY status
HAVING COUNT(*) >= 2;
```
**Explanation:** `WHERE` filters individual rows before grouping; `HAVING` filters groups after `GROUP BY` and aggregate functions are computed.

---

## Advanced Solutions

### Answer 8: Speeding Up Lookups
```sql
CREATE INDEX idx_users_email ON users(email);

CREATE INDEX idx_users_status_created ON users(status, created_at DESC);

EXPLAIN ANALYZE
SELECT id, username, email
FROM users
WHERE email = 'dara@example.com';
```
**Explanation:** `idx_users_email` lets PostgreSQL perform an `Index Scan` instead of scanning all 100,000 rows sequentially. `EXPLAIN ANALYZE` executes the query and reports the real plan and timing.

---

### Answer 9: Safe Bank Transfer
```sql
CREATE TABLE accounts (
  id SERIAL PRIMARY KEY,
  owner VARCHAR(100) NOT NULL,
  balance NUMERIC(12, 2) NOT NULL CHECK (balance >= 0)
);

BEGIN;
  UPDATE accounts SET balance = balance - 100.00 WHERE id = 1;
  UPDATE accounts SET balance = balance + 100.00 WHERE id = 2;
COMMIT;
```
**Explanation:** If `id = 1` only has `$50.00`, the first `UPDATE` violates `CHECK (balance >= 0)` and fails. Because both updates are inside a `BEGIN ... COMMIT` transaction, PostgreSQL aborts and rolls back so no money is lost or created. (Run `ROLLBACK;` to clear the aborted transaction state.)

---

### Answer 10: Complete Mini Storefront
```sql
CREATE TABLE customers (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(120) UNIQUE NOT NULL
);

CREATE TABLE products (
  id SERIAL PRIMARY KEY,
  name VARCHAR(120) NOT NULL,
  price NUMERIC(10, 2) NOT NULL CHECK (price > 0),
  stock INTEGER NOT NULL DEFAULT 0 CHECK (stock >= 0)
);

CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES customers(id),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE order_items (
  id SERIAL PRIMARY KEY,
  order_id INTEGER NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
  product_id INTEGER NOT NULL REFERENCES products(id),
  quantity INTEGER NOT NULL CHECK (quantity > 0),
  unit_price NUMERIC(10, 2) NOT NULL CHECK (unit_price > 0)
);

CREATE INDEX idx_orders_customer_id ON orders(customer_id);

-- Top 3 customers by total spent
SELECT
  c.name AS customer_name,
  SUM(oi.quantity * oi.unit_price) AS total_spent
FROM customers c
INNER JOIN orders o ON o.customer_id = c.id
INNER JOIN order_items oi ON oi.order_id = o.id
GROUP BY c.id, c.name
ORDER BY total_spent DESC
LIMIT 3;
```
**Explanation:** `order_items` models the many-to-many relationship between `orders` and `products` and snapshots `unit_price` at purchase time so future price changes don't alter historical order totals.
