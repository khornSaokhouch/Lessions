# កម្រិតមធ្យម ០៣: `GROUP BY` និង Aggregate Functions

## ពន្យល់ឱ្យងាយយល់

ជំនួសឱ្យការអានទិន្នន័យបញ្ជាទិញ ១០,០០០ ជួរ អ្នកគ្រប់គ្រងចង់បានសេចក្តីសង្ខេប៖ *"តើចំណូលសរុបប៉ុន្មាន?"*, *"អតិថិជនម្នាក់ៗបញ្ជាទិញប៉ុន្មានដង?"*, ឬ *"ប្រភេទទំនិញណាមានតម្លៃមធ្យមខ្ពស់ជាងគេ?"*

**Aggregate functions** (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`) បង្រួមជួរជាច្រើនទៅជាលេខសង្ខេបតែមួយ។ **`GROUP BY`** បែងចែក Rows ជាក្រុមៗជាមុន (ឧ. មួយក្រុមសម្រាប់អតិថិជនម្នាក់) រួចដំណើរការ Aggregate function លើក្រុមនីមួយៗ។

---

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: Aggregates មូលដ្ឋានលើតារាងទាំងមូល
```sql
-- គណនាស្ថិតិសរុបនៃការបញ្ជាទិញទាំងអស់
SELECT
  COUNT(*) AS total_orders,
  SUM(total_amount) AS total_revenue,
  AVG(total_amount) AS average_order_value,
  MAX(total_amount) AS largest_order
FROM orders;
```

### ឧទាហរណ៍ទី ២: ដាក់ជាក្រុមតាមអតិថិជន (`GROUP BY`)
```sql
-- រាប់ចំនួនការបញ្ជាទិញ និងការចំណាយសរុប សម្រាប់អតិថិជនម្នាក់ៗ
SELECT
  c.name,
  COUNT(o.id) AS order_count,
  COALESCE(SUM(o.total_amount), 0) AS total_spent
FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id
GROUP BY c.id, c.name
ORDER BY total_spent DESC;
```

### ឧទាហរណ៍ទី ៣: ច្រោះក្រុមដោយ `HAVING`
```sql
-- រកអតិថិជន VIP ដែលបានចំណាយសរុបលើស $100
-- ចំណាំ៖ WHERE ច្រោះ Rows មុនពេល Group; HAVING ច្រោះក្រុម ក្រោយពេល Group!
SELECT
  customer_id,
  COUNT(*) AS order_count,
  SUM(total_amount) AS total_spent
FROM orders
GROUP BY customer_id
HAVING SUM(total_amount) > 100;
```

---

## គោលគំនិត និងវិធានសំខាន់ៗ

| Function / Clause | គោលបំណង | ឧទាហរណ៍ |
| :--- | :--- | :--- |
| `COUNT(*)` / `COUNT(col)` | រាប់ចំនួន Rows (ឬតម្លៃមិនមែន NULL) | `COUNT(o.id)` |
| `SUM(col)` | បូកសរុបតម្លៃលេខ | `SUM(price)` |
| `AVG(col)` | គណនាតម្លៃមធ្យម | `AVG(score)` |
| `MIN(col)` / `MAX(col)` | រកតម្លៃតូចបំផុត / ធំបំផុត | `MAX(created_at)` |
| `GROUP BY` | ផ្គុំ Rows ដែលមានតម្លៃដូចគ្នាជាក្រុម | `GROUP BY category` |
| `HAVING` | ច្រោះលទ្ធផលក្រុម (ប្រើជាមួយ Aggregates) | `HAVING COUNT(*) >= 3` |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** គ្រប់ Column ក្នុង `SELECT` ត្រូវតែនៅ **ក្នុង Aggregate function** (`SUM(amount)`) ឬមានឈ្មោះក្នុង **`GROUP BY`**! បើមិនដូច្នេះ SQL នឹងផ្តល់កំហុស។

> **គន្លឹះ៖** ដឹងពីភាពខុសគ្នារវាង `WHERE` និង `HAVING`៖
> - ប្រើ **`WHERE`** ដើម្បីច្រោះ Rows នីមួយៗ *មុន* ពេលដាក់ក្រុម (ឧ. `WHERE status = 'paid'`)។
> - ប្រើ **`HAVING`** ដើម្បីច្រោះលទ្ធផលសង្ខេប *ក្រោយ* ពេលដាក់ក្រុម (ឧ. `HAVING SUM(total) > 500`)។

---

## លំហាត់អនុវត្ត

1. ប្រើតារាង `orders` សរសេរ Query រកចំនួនការបញ្ជាទិញសរុប និង `AVG(total_amount)`។
2. សរសេរ `GROUP BY` Query ដើម្បីបង្ហាញថាតើអ្នកនិពន្ធម្នាក់ៗបានសរសេរសៀវភៅប៉ុន្មានក្បាល (`COUNT(books.id)`)។
3. បន្ថែម `HAVING COUNT(books.id) >= 2` ដើម្បីបង្ហាញតែអ្នកនិពន្ធដែលមានសៀវភៅ ២ ក្បាលឡើងទៅ។
4. ប្រើ `COALESCE(SUM(...), 0)` ដើម្បីឱ្យអតិថិជនគ្មានការបញ្ជាទិញបង្ហាញ `0` ជំនួស `NULL`។
