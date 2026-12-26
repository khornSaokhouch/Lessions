# កម្រិតដំបូង ០៣: `SELECT`, `WHERE`, `ORDER BY` និង `LIMIT`

## ពន្យល់ឱ្យងាយយល់

ការមានទិន្នន័យរាប់ពាន់ជួរមិនមានប្រយោជន៍ទេ បើអ្នកត្រូវមើលទាំងអស់រហូត។ SQL អនុញ្ញាតឱ្យអ្នកសួរសំណួរចំៗ៖
- **`SELECT`** ជ្រើសរើស *Columns ណាខ្លះ* ដែលត្រូវបង្ហាញ។
- **`WHERE`** ច្រោះយក *Rows ណាខ្លះ* ដែលត្រូវនឹងលក្ខខណ្ឌ។
- **`ORDER BY`** តម្រៀបលទ្ធផល (A–Z ឬ ពីខ្ពស់ទៅទាប)។
- **`LIMIT`** កំណត់ចំនួនជួរអតិបរមាដែលត្រូវបង្ហាញ (ល្អសម្រាប់ "Top 5" ឬ Pagination)។

---

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: ច្រោះទិន្នន័យដោយ `WHERE`
```sql
-- រកទំនិញទាំងអស់ដែលមានតម្លៃលើស $30 ហើយកំពុងមានក្នុងស្តុក
SELECT name, price
FROM products
WHERE price > 30 AND in_stock = TRUE;
```

### ឧទាហរណ៍ទី ២: ស្វែងរកតាមលំនាំ (`LIKE`) និងបញ្ជី (`IN`)
```sql
-- រកទំនិញដែលឈ្មោះមានពាក្យ 'Keyboard'
SELECT * FROM products
WHERE name LIKE '%Keyboard%';

-- រកទំនិញដែលមាន ID 1, 3, ឬ 5
SELECT * FROM products
WHERE id IN (1, 3, 5);
```

### ឧទាហរណ៍ទី ៣: តម្រៀប (`ORDER BY`) និងកំណត់ចំនួន (`LIMIT`)
```sql
-- ទាញយកទំនិញថ្លៃបំផុត 3 មុខ តម្រៀបពីខ្ពស់ទៅទាប
SELECT name, price
FROM products
ORDER BY price DESC
LIMIT 3;
```

---

## គោលគំនិត និងវិធានសំខាន់ៗ

| Clause | គោលបំណង | ឧទាហរណ៍ |
| :--- | :--- | :--- |
| `WHERE` | ច្រោះ Rows តាមលក្ខខណ្ឌ | `WHERE age >= 18` |
| `AND` / `OR` | ផ្គុំលក្ខខណ្ឌច្រើនចូលគ្នា | `WHERE role = 'admin' OR active = TRUE` |
| `LIKE` | ស្វែងរកអក្សរតាមលំនាំ (`%` = តួអក្សរអ្វីក៏បាន) | `WHERE email LIKE '%@gmail.com'` |
| `IS NULL` | ពិនិត្យតម្លៃទទេ / គ្មានទិន្នន័យ | `WHERE phone IS NULL` |
| `ORDER BY` | តម្រៀបលទ្ធផល (`ASC` ឡើង, `DESC` ចុះ) | `ORDER BY created_at DESC` |
| `LIMIT` | ត្រឡប់យ៉ាងច្រើន `N` ជួរ | `LIMIT 10` |

**លំដាប់សរសេរ Clauses៖**
`SELECT` → `FROM` → `WHERE` → `ORDER BY` → `LIMIT`

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** កុំសរសេរ `WHERE phone = NULL`! ក្នុង SQL ពាក្យ `NULL` មានន័យថា "មិនដឹង" ដូច្នេះ `= NULL` មិនដែលពិតទេ។ ត្រូវប្រើ `WHERE phone IS NULL` ឬ `WHERE phone IS NOT NULL` ជានិច្ច។

> **គន្លឹះ៖** ជៀសវាង `SELECT *` ក្នុងកូដកម្មវិធីពិត—រាយតែ Columns ដែលអ្នកត្រូវការ (`SELECT id, name`) ដើម្បីឱ្យលឿន និងសុវត្ថិភាព។

---

## លំហាត់អនុវត្ត

ដោយប្រើតារាង `users` ឬ `products` ពីមេរៀនទី ០២៖
1. សរសេរ Query ទាញយកទំនិញដែលមាន `price` ចន្លោះពី `20` ដល់ `80` (`WHERE price BETWEEN 20 AND 80`)។
2. សរសេរ Query រកអ្នកប្រើដែល `email` បញ្ចប់ដោយ `'@example.com'` ដោយប្រើ `LIKE`។
3. តម្រៀបទំនិញតាម `name` ពី A–Z (`ASC`) ហើយបង្ហាញតែ `2` ជួរដំបូង (`LIMIT 2`)។
