# ចម្លើយកិច្ចការផ្ទះ SQL & PostgreSQL (១០ ដំណោះស្រាយ)

ដំណោះស្រាយ PostgreSQL ពេញលេញសម្រាប់លំហាត់ទាំង ១០ ក្នុង [HOMEWORK.md](./HOMEWORK.md)។

---

## ដំណោះស្រាយកម្រិតដំបូង

### ចម្លើយទី ១: រចនាតារាង `books`
```sql
CREATE TABLE books (
  id SERIAL PRIMARY KEY,
  title VARCHAR(150) NOT NULL,
  author VARCHAR(100) NOT NULL,
  published_year INTEGER,
  available BOOLEAN DEFAULT TRUE
);

-- ទាញគ្រប់ជួរឈរ
SELECT * FROM books;

-- ទាញតែ title និង author
SELECT title, author FROM books;
```
**ការពន្យល់:** `SERIAL` បង្កើនលេខស្វ័យប្រវត្តិ, `VARCHAR(n)` សម្រាប់អក្សរ, `INTEGER` សម្រាប់ឆ្នាំ, និង `BOOLEAN` សម្រាប់ស្ថានភាពពិត/មិនពិត។

---

### ចម្លើយទី ២: តារាង `students`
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
**ការពន្យល់:** `UNIQUE NOT NULL` ការពារអ៊ីមែលស្ទួន ឬទទេ ហើយ `DEFAULT CURRENT_TIMESTAMP` កត់ត្រាពេលវេលាបញ្ចូលដោយស្វ័យប្រវត្តិ។

---

### ចម្លើយទី ៣: ត្រងទិន្នន័យផលិតផល
```sql
SELECT name, price
FROM products
WHERE category = 'Electronics' AND price < 500
ORDER BY price DESC
LIMIT 5;
```
**ការពន្យល់:** `WHERE` ត្រងជួរដេកមុនពេលតម្រៀប `ORDER BY price DESC` ហើយ `LIMIT 5` កំណត់ចំនួនលទ្ធផល។

---

### ចម្លើយទី ៤: កែប្រែ និងលុបទំនិញ
```sql
-- ១. ដំឡើងថ្លៃ Accessories 10%
UPDATE products
SET price = price * 1.10
WHERE category = 'Accessories';

-- ២. កំណត់ stock = 0 សម្រាប់ id = 4
UPDATE products
SET stock = 0
WHERE id = 4;

-- ៣. លុបទំនិញអស់ស្តុកដែលថោកជាង $10
DELETE FROM products
WHERE stock = 0 AND price < 10;
```
**ការពន្យល់:** ត្រូវដាក់ `WHERE` ជានិច្ចពេលប្រើ `UPDATE` និង `DELETE` ដើម្បីកុំឱ្យប៉ះពាល់ទិន្នន័យទាំងអស់ក្នុងតារាង។

---

## ដំណោះស្រាយកម្រិតមធ្យម

### ចម្លើយទី ៥: អ្នកនិពន្ធ និងអត្ថបទ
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
**ការពន្យល់:** `REFERENCES authors(id)` ធានាភាពត្រឹមត្រូវនៃទំនាក់ទំនង ហើយ `ON DELETE CASCADE` លុបអត្ថបទដោយស្វ័យប្រវត្តិពេលអ្នកនិពន្ធត្រូវបានលុប។

---

### ចម្លើយទី ៦: របាយការណ៍ការបញ្ជាទិញ
```sql
-- ១. INNER JOIN: អតិថិជនដែលមានការបញ្ជាទិញ
SELECT o.id AS order_id, c.name, o.total_amount
FROM orders o
INNER JOIN customers c ON o.customer_id = c.id;

-- ២. LEFT JOIN: អតិថិជនទាំងអស់ រួមទាំង 0 orders
SELECT c.name, COUNT(o.id) AS order_count
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
GROUP BY c.id, c.name
ORDER BY order_count DESC;
```
**ការពន្យល់:** `COUNT(o.id)` រាប់តែតម្លៃមិនមែន NULL ដូច្នេះអតិថិជនគ្មានការបញ្ជាទិញនឹងបង្ហាញ `0`។

---

### ចម្លើយទី ៧: សង្ខេបការលក់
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
**ការពន្យល់:** `WHERE` ត្រងមុន `GROUP BY` រីឯ `HAVING` ត្រងក្រុមបន្ទាប់ពីគណនា aggregate functions រួច។

---

## ដំណោះស្រាយកម្រិតខ្ពស់

### ចម្លើយទី ៨: បង្កើនល្បឿនការស្វែងរក
```sql
CREATE INDEX idx_users_email ON users(email);

CREATE INDEX idx_users_status_created ON users(status, created_at DESC);

EXPLAIN ANALYZE
SELECT id, username, email
FROM users
WHERE email = 'dara@example.com';
```
**ការពន្យល់:** `idx_users_email` អនុញ្ញាតឱ្យ PostgreSQL ប្រើ `Index Scan` ជំនួសឱ្យការស្កេនតារាងទាំងមូល។

---

### ចម្លើយទី ៩: ការផ្ទេរប្រាក់ប្រកបដោយសុវត្ថិភាព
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
**ការពន្យល់:** ប្រសិនបើ `id = 1` មានត្រឹម `$50.00` នោះ `UPDATE` ដំបូងនឹងបរាជ័យដោយសារ `CHECK (balance >= 0)` ហើយ transaction ទាំងមូលនឹងត្រូវបានបោះបង់ (rollback) ដោយគ្មានការបាត់បង់ប្រាក់។

---

### ចម្លើយទី ១០: ប្រព័ន្ធហាងអនឡាញ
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

-- អតិថិជនកំពូលទាំង ៣ នាក់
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
**ការពន្យល់:** `order_items` ភ្ជាប់ `orders` និង `products` ហើយរក្សាទុក `unit_price` នៅពេលទិញ ដើម្បីកុំឱ្យការប្តូរតម្លៃថ្ងៃក្រោយប៉ះពាល់ដល់ប្រវត្តិវិក្កយបត្រចាស់។
