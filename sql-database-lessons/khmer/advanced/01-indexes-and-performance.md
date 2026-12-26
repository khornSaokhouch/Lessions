# កម្រិតខ្ពស់ ០១: Indexes និង Query Performance

## ពន្យល់ឱ្យងាយយល់

ស្រមៃថាអ្នករកពាក្យមួយក្នុងសៀវភៅ ១,០០០ ទំព័រ។ បើគ្មានលិបិក្រម (Index) នៅខាងក្រោយសៀវភៅទេ អ្នកត្រូវបើកមើលគ្រប់ទំព័រពីទំព័រទី ១ ដល់ ១,០០០ (**Full Table Scan**)។ បើមាន Index អ្នកលោតទៅទំព័រនោះភ្លាមក្នុងរយៈពេលប៉ុន្មានមិល្លីវិនាទី!

**Database Index** គឺជារចនាសម្ព័ន្ធស្វែងរកពិសេស (ជាធម្មតា B-Tree) ដែលធ្វើឱ្យ `SELECT ... WHERE ...`, `JOIN`, និង `ORDER BY` លឿនខ្លាំងលើតារាងធំៗ។

---

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: បង្កើត Index លើ Column មួយ
```sql
-- បង្កើនល្បឿនស្វែងរកតាម email (ឧ. ពេលអ្នកប្រើ Login)
CREATE INDEX idx_users_email ON users(email);

-- ឥឡូវ Query នេះលោតទៅកាន់ Row ដែលត្រូវគ្នាដោយផ្ទាល់
SELECT id, name FROM users WHERE email = 'sokha@example.com';
```

### ឧទាហរណ៍ទី ២: Composite Index (លើច្រើន Columns)
```sql
-- មានប្រយោជន៍ពេលអ្នកច្រោះដោយប្រើទាំង customer_id និង status ជាមួយគ្នាញឹកញាប់
CREATE INDEX idx_orders_customer_status ON orders(customer_id, status);

-- ✅ ប្រើ Composite Index យ៉ាងមានប្រសិទ្ធភាព
SELECT * FROM orders WHERE customer_id = 42 AND status = 'paid';
```

### ឧទាហរណ៍ទី ៣: ពិនិត្យល្បឿន Query ដោយ `EXPLAIN`
```sql
-- សួរ Database ឱ្យបង្ហាញផែនការដំណើរការ (Execution Plan)
EXPLAIN ANALYZE
SELECT * FROM orders WHERE customer_id = 42;
```
រកមើលពាក្យ **Index Scan** (លឿន) ជំនួសឱ្យ **Seq Scan** / **Full Table Scan** (យឺតលើតារាងធំ)។

---

## គោលគំនិត និងវិធានសំខាន់ៗ

| គោលគំនិត | អត្ថន័យ | គុណវិបត្តិ / ការដោះដូរ |
| :--- | :--- | :--- |
| **B-Tree Index** | Index ស្តង់ដារសម្រាប់ `=`, `<`, `>`, `BETWEEN` | អានទិន្នន័យលឿនខ្លាំង |
| **Unique Index** | ការពារភាពស្ទួន + បង្កើនល្បឿនស្វែងរក | បង្កើតស្វ័យប្រវត្តិសម្រាប់ `PRIMARY KEY` និង `UNIQUE` |
| **Composite Index** | Index លើ `(col_a, col_b)` | ជួយ Query ដែលច្រោះ `col_a` ឬ `(col_a, col_b)` |
| **Write Overhead** | រាល់ `INSERT`, `UPDATE`, `DELETE` ត្រូវកែ Index ដែរ | មាន Index ច្រើនពេកធ្វើឱ្យការសរសេរយឺត |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** កុំបង្កើត Index លើគ្រប់ Column ទាំងអស់! Index ស៊ីទំហំ Disk ហើយធ្វើឱ្យ `INSERT` និង `UPDATE` យឺតជាងមុន។ បង្កើត Index តែលើ Columns ដែលប្រើញឹកញាប់ក្នុង `WHERE`, `JOIN ... ON`, និង `ORDER BY`។

> **គន្លឹះ៖** ចងចាំវិធាន **Leftmost Prefix** សម្រាប់ Composite Index៖ Index លើ `(customer_id, status)` ជួយ Query ដែលច្រោះ `customer_id` ឬ `customer_id AND status` ប៉ុន្តែជាធម្មតាមិនជួយ Query ដែលច្រោះតែ `status` មួយមុខទេ។

---

## លំហាត់អនុវត្ត

1. ពិនិត្យមើល Index ដែលមានស្រាប់លើតារាង `orders` ឬ `users` (ឧ. `\d orders` ក្នុង PostgreSQL ឬ `PRAGMA index_list('orders');` ក្នុង SQLite)។
2. បង្កើត Index `idx_books_author` លើ `books(author_id)`។
3. រត់ `EXPLAIN` (ឬ `EXPLAIN QUERY PLAN` ក្នុង SQLite) លើ `SELECT * FROM books WHERE author_id = 1;` ហើយសង្កេតមើលថាតើវាប្រើ Index ឬអត់។
