# SQL & PostgreSQL Homework (10 Problems)

Practice each of the **10 lessons** in this course by completing these 10 SQL exercises. Each problem includes clear requirements and expected output.

> Compare your solutions with [ANSWERS.md](./ANSWERS.md) when you finish.

---

## Beginner (4 Problems)

### Problem 1 (Lesson 01 — What is SQL & Tables): Design a `books` Table Blueprint
Before writing complex queries, design a table structure for a library:
1. List 5 columns for a `books` table (`id`, `title`, `author`, `published_year`, `available`) and choose the best PostgreSQL data type for each (`SERIAL`, `VARCHAR(150)`, `INTEGER`, `BOOLEAN`).
2. Write a `SELECT` query that returns all columns from `books`, and another `SELECT` query that returns only `title` and `author`.

**Expected Output (for `SELECT title, author FROM books;`):**
```text
        title         |    author
----------------------+---------------
 Clean Code           | Robert Martin
 The Pragmatic Coder  | Andrew Hunt
```

---

### Problem 2 (Lesson 02 — `CREATE TABLE` & `INSERT`): Students Table
1. Create a table named `students` with:
   - `id` (`SERIAL PRIMARY KEY`)
   - `full_name` (`VARCHAR(100) NOT NULL`)
   - `email` (`VARCHAR(120) UNIQUE NOT NULL`)
   - `age` (`INTEGER`)
   - `created_at` (`TIMESTAMP DEFAULT CURRENT_TIMESTAMP`)
2. Insert **3** student rows into `students` in a single `INSERT INTO` statement.

**Expected Output:**
```text
INSERT 0 3
```

---

### Problem 3 (Lesson 03 — `SELECT`, `WHERE` & `ORDER BY`): Filtering Products
Assume a `products` table with `(id, name, category, price, stock)`:
1. Select `name` and `price` for all products in the `'Electronics'` category where `price` is less than `500`.
2. Sort the results by `price` from highest to lowest (`DESC`), and limit the output to the top `5` rows.

**Expected Output:**
```text
     name      | price
---------------+--------
 Monitor 24"   | 189.00
 Mechanical KB |  75.00
 Wireless Mouse|  25.00
```

---

### Problem 4 (Lesson 04 — `UPDATE` & `DELETE`): Updating & Cleaning Up Inventory
Using the `products` table:
1. Increase `price` by `10%` (`price * 1.10`) for all products in the `'Accessories'` category.
2. Set `stock = 0` for the product with `id = 4`.
3. Delete all products where `stock = 0` and `price < 10`.

**Expected Output:**
```text
UPDATE ...
UPDATE 1
DELETE ...
```

---

## Intermediate (3 Problems)

### Problem 5 (Lesson 01 — Primary & Foreign Keys): Authors & Articles
Create two related tables with a one-to-many relationship:
1. `authors` (`id SERIAL PRIMARY KEY`, `name VARCHAR(100) NOT NULL`, `country VARCHAR(50)`).
2. `articles` (`id SERIAL PRIMARY KEY`, `title VARCHAR(200) NOT NULL`, `author_id INTEGER REFERENCES authors(id) ON DELETE CASCADE`, `published_at DATE`).
3. Insert 1 author and 2 articles linked to that author.

**Expected Output (`SELECT * FROM articles;`):**
```text
 id |        title         | author_id | published_at
----+----------------------+-----------+--------------
  1 | Intro to PostgreSQL  |         1 | 2026-12-01
  2 | Mastering Indexes    |         1 | 2026-12-10
```

---

### Problem 6 (Lesson 02 — `INNER JOIN` & `LEFT JOIN`): Customer Orders Report
Assume `customers (id, name)` and `orders (id, customer_id, total_amount, order_date)`:
1. Write an `INNER JOIN` query to show each order's `id`, the customer's `name`, and `total_amount`.
2. Write a `LEFT JOIN` query to list **all** customers and their order count (including customers with `0` orders).

**Expected Output (`LEFT JOIN` query):**
```text
  name  | order_count
--------+-------------
 Sokha  |           3
 Dara   |           1
 Vanna  |           0
```

---

### Problem 7 (Lesson 03 — `GROUP BY` & Aggregates): Sales Summary
Assume an `orders` table with `(id, customer_id, status, total_amount)`:
1. Calculate the total revenue (`SUM(total_amount)`), average order value (`AVG(total_amount)`), and number of orders (`COUNT(*)`) for each `status`.
2. Filter the grouped results using `HAVING` to only show statuses with at least `2` orders.

**Expected Output:**
```text
  status   | order_count | total_revenue | avg_order
-----------+-------------+---------------+-----------
 completed |          12 |       1450.00 |    120.83
 pending   |           3 |        210.00 |     70.00
```

---

## Advanced (3 Problems)

### Problem 8 (Lesson 01 — Indexes & Query Performance): Speeding Up Lookups
Assume a `users` table with 100,000 rows `(id, username, email, status, created_at)`:
1. Create a standard B-tree index `idx_users_email` on `email`.
2. Create a composite index `idx_users_status_created` on `(status, created_at DESC)`.
3. Write an `EXPLAIN ANALYZE` query to inspect how PostgreSQL finds a user by `email = 'dara@example.com'`.

**Expected Output:**
```text
Index Scan using idx_users_email on users ...
```

---

### Problem 9 (Lesson 02 — Transactions & Constraints): Safe Bank Transfer
1. Create an `accounts` table with `id SERIAL PRIMARY KEY`, `owner VARCHAR(100) NOT NULL`, and `balance NUMERIC(12, 2) NOT NULL CHECK (balance >= 0)`.
2. Write a PostgreSQL transaction (`BEGIN; ... COMMIT;`) that transfers `$100.00` from `id = 1` to `id = 2` (deducting `$100` from `id = 1` and adding `$100` to `id = 2`).
3. Explain what happens if `id = 1` only has `$50.00` when the transaction runs.

**Expected Output:**
```text
BEGIN
UPDATE 1
UPDATE 1
COMMIT
```

---

### Problem 10 (Lesson 03 — Final Project: E-Commerce Schema): Complete Mini Storefront
Design and query a 4-table e-commerce schema:
1. Tables: `customers`, `products` (with `CHECK (price > 0)` and `CHECK (stock >= 0)`), `orders`, and `order_items` (junction table with `quantity CHECK (quantity > 0)` and `unit_price`).
2. Add an index on `orders(customer_id)`.
3. Write a query that returns the **top 3 customers** by total money spent across all `orders`.

**Expected Output:**
```text
 customer_name | total_spent
---------------+-------------
 Sokha Chan    |      890.50
 Dara Keo      |      540.00
 Bopha Lim     |      315.00
```
