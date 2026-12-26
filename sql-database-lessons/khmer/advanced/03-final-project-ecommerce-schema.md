# កម្រិតខ្ពស់ ០៣: គម្រោងបញ្ចប់ — រចនា E-Commerce Database Schema

## ពន្យល់ឱ្យងាយយល់

តោះផ្គុំអ្វីគ្រប់យ៉ាងដែលអ្នកបានរៀន—**តារាង, ប្រភេទទិន្នន័យ, Primary & Foreign Keys, Constraints, Indexes, Joins, និង Aggregates**—ដើម្បីរចនា **E-Commerce Database** ស្អាត និងប្រើបានពិតប្រាកដ។

ហាងអនឡាញពិតប្រាកដត្រូវការតារាង ៤៖
1. `users` (អតិថិជន)
2. `products` (ទំនិញសម្រាប់លក់)
3. `orders` (ក្បាលវិក្កយបត្របញ្ជាទិញ)
4. `order_items` (មុខទំនិញលម្អិតក្នុងការបញ្ជាទិញនីមួយៗ—តារាងស្ពាន Many-to-Many!)

---

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: បង្កើត Schema ពេញលេញ
```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  full_name VARCHAR(100) NOT NULL,
  email VARCHAR(150) UNIQUE NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE products (
  id SERIAL PRIMARY KEY,
  name VARCHAR(150) NOT NULL,
  price DECIMAL(10, 2) NOT NULL CHECK (price >= 0),
  stock INT NOT NULL DEFAULT 0 CHECK (stock >= 0)
);

CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  user_id INT NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  status VARCHAR(20) NOT NULL DEFAULT 'pending',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE order_items (
  id SERIAL PRIMARY KEY,
  order_id INT NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
  product_id INT NOT NULL REFERENCES products(id) ON DELETE RESTRICT,
  quantity INT NOT NULL CHECK (quantity > 0),
  unit_price DECIMAL(10, 2) NOT NULL CHECK (unit_price >= 0)
);

-- Indexes សម្រាប់ការស្វែងរកញឹកញាប់
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_order_items_order_id ON order_items(order_id);
```

### ឧទាហរណ៍ទី ២: ការបញ្ជាទិញដោយសុវត្ថិភាពជាមួយ Transaction
```sql
BEGIN;

-- ១. បង្កើត Order សម្រាប់ User 1
INSERT INTO orders (user_id, status) VALUES (1, 'paid');

-- ២. បន្ថែមទំនិញ (ឧបមា order id = 1, product id = 2)
INSERT INTO order_items (order_id, product_id, quantity, unit_price)
VALUES (1, 2, 2, 25.00);

-- ៣. កាត់ស្តុកទំនិញ
UPDATE products SET stock = stock - 2 WHERE id = 2;

COMMIT;
```

### ឧទាហរណ៍ទី ៣: Query របាយការណ៍ (ការចំណាយសរុបរបស់អតិថិជនម្នាក់ៗ)
```sql
SELECT
  u.full_name,
  COUNT(DISTINCT o.id) AS total_orders,
  COALESCE(SUM(oi.quantity * oi.unit_price), 0) AS total_spent
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
LEFT JOIN order_items oi ON o.id = oi.order_id
GROUP BY u.id, u.full_name
ORDER BY total_spent DESC;
```

---

## គោលគំនិត និងវិធានសំខាន់ៗ

- **Junction / Bridge Table (`order_items`):** ភ្ជាប់ `orders` និង `products` ព្រោះការបញ្ជាទិញមួយអាចមានទំនិញច្រើន ហើយទំនិញមួយអាចស្ថិតក្នុងការបញ្ជាទិញច្រើន។
- **Snapshot `unit_price`:** ត្រូវរក្សាទុក `unit_price` ក្នុង `order_items` ជានិច្ច! បើតម្លៃទំនិញឡើងថ្លៃនៅខែក្រោយ វិក្កយបត្រចាស់ត្រូវតែបង្ហាញតម្លៃដែលអតិថិជនបានបង់ពិតប្រាកដ។
- **យុទ្ធសាស្ត្រ Foreign Key:** `ON DELETE CASCADE` លើ `order_items.order_id` (លុប Order លុបបន្ទាត់ខាងក្នុងផង), `ON DELETE RESTRICT` លើ `products` (ហាមលុបទំនិញដែលធ្លាប់លក់រួចហើយ)។

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** កុំពឹងផ្អែកតែលើ `products.price` ដើម្បីគណនាប្រាក់វិក្កយបត្រចាស់ៗ—បើអ្នកដំឡើងថ្លៃទំនិញនៅពេលក្រោយ តម្លៃសរុបនៃវិក្កយបត្រចាស់នឹងប្រែប្រួលខុស! ការរក្សាទុក `unit_price` លើ `order_items` រក្សាប្រវត្តិវិក្កយបត្រឱ្យត្រឹមត្រូវ។

> **គន្លឹះ៖** ត្រូវខ្ចប់ការបង្កើត Order + ការកាត់ស្តុកក្នុង **Transaction** (`BEGIN ... COMMIT`) ជានិច្ច ដើម្បីកុំឱ្យមាន Order ដែលបង់ប្រាក់ហើយ តែភ្លេចកាត់ស្តុក។

---

## លំហាត់អនុវត្ត

1. រត់ Schema ទាំងមូលក្នុង SQL playground (ចំណាំ៖ ក្នុង SQLite ប្តូរ `SERIAL PRIMARY KEY` ទៅជា `INTEGER PRIMARY KEY AUTOINCREMENT`)។
2. បញ្ចូលអ្នកប្រើ ២ នាក់ និងទំនិញ ៣ មុខ។
3. បង្កើតការបញ្ជាទិញ ២ ដងសម្រាប់ User 1 និង ១ ដងសម្រាប់ User 2 ដោយប្រើ Transactions។
4. រត់ **Query របាយការណ៍** (ឧទាហរណ៍ទី ៣) ដើម្បីមើល `total_orders` និង `total_spent` របស់អ្នកប្រើនីមួយៗ។
5. សរសេរ Query មួយទៀតដើម្បីរក **ទំនិញដែលលក់ដាច់បំផុត** តាមចំនួន `quantity` សរុប (`GROUP BY p.id, p.name ORDER BY total_sold DESC LIMIT 1`)។
