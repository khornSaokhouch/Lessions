# កម្រិតដំបូង ០២: `CREATE TABLE` និង `INSERT INTO`

## ពន្យល់ឱ្យងាយយល់

មុនពេលអាចរក្សាទុកទិន្នន័យក្នុង Database អ្នកត្រូវបង្កើតតារាងជាមុនសិន—នោះគឺ **`CREATE TABLE`**។ អ្នកប្រាប់ Database ពីឈ្មោះតារាង ឈ្មោះ Columns និងប្រភេទទិន្នន័យ (លេខ អក្សរ កាលបរិច្ឆេទ)។

ពេលតារាងត្រូវបានបង្កើតរួច **`INSERT INTO`** គឺជាវិធីបន្ថែមជួរទិន្នន័យថ្មីចូលក្នុងតារាងនោះ។

---

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: បង្កើត Table ជាមួយប្រភេទទិន្នន័យ
```sql
-- បង្កើតតារាង 'products' ដែលមាន 4 Columns
CREATE TABLE products (
  id INT PRIMARY KEY,            -- លេខគត់ពិសេសមិនជាន់គ្នាសម្រាប់ទំនិញនីមួយៗ
  name VARCHAR(100) NOT NULL,    -- អក្សរមិនលើស 100 តួ និងមិនអាចទទេ
  price DECIMAL(10, 2) NOT NULL, -- តម្លៃមានទសភាគ 2 ខ្ទង់ (ឧ. 19.99)
  in_stock BOOLEAN DEFAULT TRUE  -- ពិត/មិនពិត (តម្លៃដើម TRUE បើមិនបញ្ចូល)
);
```

### ឧទាហរណ៍ទី ២: បញ្ចូលទិន្នន័យមួយជួរ (`INSERT INTO`)
```sql
-- រាយឈ្មោះ Columns ជាមុន រួចផ្តល់ VALUES តាមលំដាប់ដូចគ្នា
INSERT INTO products (id, name, price, in_stock)
VALUES (1, 'Wireless Mouse', 24.50, TRUE);
```

### ឧទាហរណ៍ទី ៣: បញ្ចូលទិន្នន័យច្រើនជួរក្នុងពេលតែមួយ
```sql
-- អ្នកអាចរំលង 'in_stock' ហើយវានឹងប្រើ DEFAULT TRUE ដោយស្វ័យប្រវត្តិ
INSERT INTO products (id, name, price)
VALUES
  (2, 'Mechanical Keyboard', 79.99),
  (3, 'USB-C Hub', 35.00);
```

---

## គោលគំនិត និងវិធានសំខាន់ៗ

| ប្រភេទទិន្នន័យ | រក្សាទុកអ្វី? | ឧទាហរណ៍ |
| :--- | :--- | :--- |
| `INT` / `INTEGER` | លេខគត់ | `1`, `42`, `-10` |
| `VARCHAR(n)` / `TEXT` | អក្សរ (កំណត់ត្រឹម `n` តួ ឬ មិនកំណត់) | `'Phnom Penh'` |
| `DECIMAL(10, 2)` | លេខទសភាគច្បាស់លាស់ (ល្អបំផុតសម្រាប់លុយ!) | `19.99`, `1250.00` |
| `BOOLEAN` | តម្លៃពិត ឬ មិនពិត | `TRUE`, `FALSE` |
| `DATE` / `TIMESTAMP` | កាលបរិច្ឆេទ និង ម៉ោង | `'2026-05-01'` |

- **`NOT NULL`:** ការពារមិនឱ្យ Column នោះទទេ។
- **`DEFAULT`:** ផ្តល់តម្លៃស្វ័យប្រវត្តិបើមិនបានបញ្ចូលពេល `INSERT`។

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** ត្រូវប្រើ **Single quotes** (`'Wireless Mouse'`) សម្រាប់តម្លៃអក្សរក្នុង SQL ជានិច្ច កុំប្រើ Double quotes (`"..."`)!

> **គន្លឹះ៖** ប្រើ `DECIMAL` (ឬ `NUMERIC`) សម្រាប់លុយ និងតម្លៃទំនិញ—កុំប្រើ `FLOAT` ព្រោះការគណនា Float អាចមានល្អៀងតូចតាច។

---

## លំហាត់អនុវត្ត

1. បើកកម្មវិធី SQLite ឬ PostgreSQL playground។
2. សរសេរ `CREATE TABLE` សម្រាប់តារាង `users` ដែលមាន៖
   - `id` (`INT PRIMARY KEY`)
   - `username` (`VARCHAR(50) NOT NULL`)
   - `email` (`VARCHAR(100) NOT NULL`)
   - `is_active` (`BOOLEAN DEFAULT TRUE`)
3. ប្រើ `INSERT INTO` ដើម្បីបញ្ចូលអ្នកប្រើ ៣ នាក់ចូលតារាង `users`។
4. រត់ `SELECT * FROM users;` ដើម្បីផ្ទៀងផ្ទាត់ថាទិន្នន័យត្រូវបានរក្សាទុក។
