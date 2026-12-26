# កិច្ចការផ្ទះ SQL & PostgreSQL (១០ លំហាត់)

អនុវត្តមេរៀនទាំង **១០** ក្នុងវគ្គសិក្សានេះ ដោយធ្វើលំហាត់ SQL ទាំង ១០ ខាងក្រោម។

> ផ្ទៀងផ្ទាត់ចម្លើយរបស់អ្នកជាមួយ [ANSWERS.md](./ANSWERS.md) ពេលអ្នកធ្វើរួច។

---

## កម្រិតដំបូង (៤ លំហាត់)

### លំហាត់ទី ១ (មេរៀន ០១ — តើ SQL ជាអ្វី): រចនាតារាង `books`
1. ជ្រើសរើសប្រភេទទិន្នន័យ PostgreSQL (`SERIAL`, `VARCHAR(150)`, `INTEGER`, `BOOLEAN`) សម្រាប់ ៥ ជួរឈរនៃតារាង `books` (`id`, `title`, `author`, `published_year`, `available`)។
2. សរសេរ `SELECT` ដើម្បីទាញទិន្នន័យទាំងអស់ពី `books` និង `SELECT` មួយទៀតដើម្បីទាញយកតែ `title` និង `author`។

**លទ្ធផលរំពឹងទុក (`SELECT title, author FROM books;`):**
```text
        title         |    author
----------------------+---------------
 Clean Code           | Robert Martin
 The Pragmatic Coder  | Andrew Hunt
```

---

### លំហាត់ទី ២ (មេរៀន ០២ — `CREATE TABLE` & `INSERT`): តារាង `students`
1. បង្កើតតារាង `students` ដែលមាន៖
   - `id` (`SERIAL PRIMARY KEY`)
   - `full_name` (`VARCHAR(100) NOT NULL`)
   - `email` (`VARCHAR(120) UNIQUE NOT NULL`)
   - `age` (`INTEGER`)
   - `created_at` (`TIMESTAMP DEFAULT CURRENT_TIMESTAMP`)
2. បញ្ចូលសិស្ស **៣ នាក់** ក្នុង `INSERT INTO` តែមួយ។

**លទ្ធផលរំពឹងទុក:**
```text
INSERT 0 3
```

---

### លំហាត់ទី ៣ (មេរៀន ០៣ — `SELECT`, `WHERE` & `ORDER BY`): ត្រងទិន្នន័យផលិតផល
ឧបមាថាមានតារាង `products (id, name, category, price, stock)`៖
1. ទាញយក `name` និង `price` សម្រាប់ផលិតផលក្នុង category `'Electronics'` ដែលមាន `price < 500`។
2. តម្រៀបតាម `price` ពីខ្ពស់ទៅទាប (`DESC`) ហើយកំណត់យកតែ `5` ជួរដំបូង (`LIMIT 5`)។

**លទ្ធផលរំពឹងទុក:**
```text
     name      | price
---------------+--------
 Monitor 24"   | 189.00
 Mechanical KB |  75.00
 Wireless Mouse|  25.00
```

---

### លំហាត់ទី ៤ (មេរៀន ០៤ — `UPDATE` & `DELETE`): កែប្រែ និងលុបទំនិញ
ដោយប្រើតារាង `products`៖
1. ដំឡើង `price` ចំនួន `10%` (`price * 1.10`) សម្រាប់ផលិតផលក្នុង category `'Accessories'`។
2. កំណត់ `stock = 0` សម្រាប់ផលិតផលដែលមាន `id = 4`។
3. លុបផលិតផលទាំងអស់ដែលមាន `stock = 0` និង `price < 10`។

**លទ្ធផលរំពឹងទុក:**
```text
UPDATE ...
UPDATE 1
DELETE ...
```

---

## កម្រិតមធ្យម (៣ លំហាត់)

### លំហាត់ទី ៥ (មេរៀន ០១ — Primary & Foreign Keys): អ្នកនិពន្ធ និងអត្ថបទ
បង្កើតតារាង ២ ដែលភ្ជាប់គ្នា (one-to-many)៖
1. `authors` (`id SERIAL PRIMARY KEY`, `name VARCHAR(100) NOT NULL`, `country VARCHAR(50)`)។
2. `articles` (`id SERIAL PRIMARY KEY`, `title VARCHAR(200) NOT NULL`, `author_id INTEGER REFERENCES authors(id) ON DELETE CASCADE`, `published_at DATE`)។
3. បញ្ចូលអ្នកនិពន្ធ ១ នាក់ និងអត្ថបទ ២ ដែលភ្ជាប់ទៅអ្នកនិពន្ធនោះ។

**លទ្ធផលរំពឹងទុក (`SELECT * FROM articles;`):**
```text
 id |        title         | author_id | published_at
----+----------------------+-----------+--------------
  1 | Intro to PostgreSQL  |         1 | 2026-12-01
  2 | Mastering Indexes    |         1 | 2026-12-10
```

---

### លំហាត់ទី ៦ (មេរៀន ០២ — `INNER JOIN` & `LEFT JOIN`): របាយការណ៍ការបញ្ជាទិញ
ឧបមាថាមាន `customers (id, name)` និង `orders (id, customer_id, total_amount, order_date)`៖
1. សរសេរ `INNER JOIN` ដើម្បីបង្ហាញ `order_id`, ឈ្មោះអតិថិជន (`name`), និង `total_amount`។
2. សរសេរ `LEFT JOIN` ដើម្បីបង្ហាញអតិថិជន **ទាំងអស់** និងចំនួនការបញ្ជាទិញរបស់ពួកគេ (រួមទាំងអ្នកដែលមាន `0` orders)។

**លទ្ធផលរំពឹងទុក (`LEFT JOIN`):**
```text
  name  | order_count
--------+-------------
 Sokha  |           3
 Dara   |           1
 Vanna  |           0
```

---

### លំហាត់ទី ៧ (មេរៀន ០៣ — `GROUP BY` & Aggregates): សង្ខេបការលក់
ឧបមាថាមានតារាង `orders (id, customer_id, status, total_amount)`៖
1. គណនាចំណូលសរុប (`SUM(total_amount)`), តម្លៃមធ្យម (`AVG(total_amount)`), និងចំនួនការបញ្ជាទិញ (`COUNT(*)`) តាម `status` នីមួយៗ។
2. ប្រើ `HAVING` ដើម្បីបង្ហាញតែ `status` ដែលមានការបញ្ជាទិញយ៉ាងតិច `2`។

**លទ្ធផលរំពឹងទុក:**
```text
  status   | order_count | total_revenue | avg_order
-----------+-------------+---------------+-----------
 completed |          12 |       1450.00 |    120.83
 pending   |           3 |        210.00 |     70.00
```

---

## កម្រិតខ្ពស់ (៣ លំហាត់)

### លំហាត់ទី ៨ (មេរៀន ០១ — Indexes & Performance): បង្កើនល្បឿនការស្វែងរក
ឧបមាថាមានតារាង `users` ដែលមាន 100,000 ជួរ `(id, username, email, status, created_at)`៖
1. បង្កើត index `idx_users_email` លើ `email`។
2. បង្កើត composite index `idx_users_status_created` លើ `(status, created_at DESC)`។
3. ប្រើ `EXPLAIN ANALYZE` ដើម្បីពិនិត្យការស្វែងរក `email = 'dara@example.com'`។

**លទ្ធផលរំពឹងទុក:**
```text
Index Scan using idx_users_email on users ...
```

---

### លំហាត់ទី ៩ (មេរៀន ០២ — Transactions & Constraints): ការផ្ទេរប្រាក់ប្រកបដោយសុវត្ថិភាព
1. បង្កើតតារាង `accounts` មាន `id SERIAL PRIMARY KEY`, `owner VARCHAR(100) NOT NULL`, និង `balance NUMERIC(12, 2) NOT NULL CHECK (balance >= 0)`។
2. សរសេរ transaction (`BEGIN; ... COMMIT;`) ដើម្បីផ្ទេរ `$100.00` ពី `id = 1` ទៅ `id = 2`។
3. ពន្យល់ថានឹងមានអ្វីកើតឡើងបើ `id = 1` មានសមតុល្យត្រឹមតែ `$50.00`។

**លទ្ធផលរំពឹងទុក:**
```text
BEGIN
UPDATE 1
UPDATE 1
COMMIT
```

---

### លំហាត់ទី ១០ (មេរៀន ០៣ — គម្រោងចុងក្រោយ: E-Commerce Schema): ប្រព័ន្ធហាងអនឡាញ
រចនា និងសរសេរ query សម្រាប់តារាង E-Commerce ទាំង ៤៖
1. តារាង៖ `customers`, `products` (មាន `CHECK (price > 0)` និង `CHECK (stock >= 0)`), `orders`, និង `order_items` (មាន `quantity CHECK (quantity > 0)` និង `unit_price`)។
2. បង្កើត index លើ `orders(customer_id)`។
3. សរសេរ query ដើម្បីស្វែងរក **អតិថិជនកំពូលទាំង ៣ នាក់** ដែលចំណាយប្រាក់ច្រើនជាងគេ។

**លទ្ធផលរំពឹងទុក:**
```text
 customer_name | total_spent
---------------+-------------
 Sokha Chan    |      890.50
 Dara Keo      |      540.00
 Bopha Lim     |      315.00
```
