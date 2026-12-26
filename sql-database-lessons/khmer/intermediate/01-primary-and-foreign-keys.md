# កម្រិតមធ្យម ០១: Primary Keys និង Foreign Keys

## ពន្យល់ឱ្យងាយយល់

ហេតុអ្វីបានជាគេហៅថា **Relational** Database? ព្រោះតារាងនីមួយៗមានទំនាក់ទំនងជាមួយគ្នា!
- **Primary Key (`PRIMARY KEY`)** គឺជាលេខសម្គាល់តែមួយគត់សម្រាប់ជួរនីមួយៗក្នុងតារាង (ដូចលេខអត្តសញ្ញាណប័ណ្ណ—គ្មានពីរជួរណាដូចគ្នា ហើយមិនអាចទទេបានទេ)។
- **Foreign Key (`FOREIGN KEY`)** គឺជា Column ក្នុងតារាងមួយដែលចង្អុលទៅ Primary Key របស់តារាង *មួយទៀត* ដើម្បីភ្ជាប់ពួកវាចូលគ្នាដោយសុវត្ថិភាព។

---

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: បង្កើតតារាងមេ (Parent) និងតារាងកូន (Child)
```sql
-- តារាងមេ៖ customers
CREATE TABLE customers (
  id SERIAL PRIMARY KEY,          -- លេខសម្គាល់កើនស្វ័យប្រវត្តិ (PostgreSQL)
  name VARCHAR(100) NOT NULL,
  email VARCHAR(100) UNIQUE NOT NULL
);

-- តារាងកូន៖ orders (ការបញ្ជាទិញនីមួយៗជារបស់អតិថិជនម្នាក់)
CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  customer_id INT NOT NULL,
  total_amount DECIMAL(10, 2) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (customer_id) REFERENCES customers(id)
);
```

### ឧទាហរណ៍ទី ២: របៀបដែល Foreign Key ការពារភាពត្រឹមត្រូវនៃទិន្នន័យ
```sql
-- ជាដំបូង បញ្ចូលអតិថិជន (ទទួលបាន id = 1)
INSERT INTO customers (name, email) VALUES ('Sokha', 'sokha@example.com');

-- ✅ ត្រឹមត្រូវ៖ customer_id 1 មានក្នុងតារាង customers
INSERT INTO orders (customer_id, total_amount) VALUES (1, 49.99);

-- ❌ កំហុស៖ Foreign Key violation! គ្មានអតិថិជន id = 999 ទេ
INSERT INTO orders (customer_id, total_amount) VALUES (999, 25.00);
```

### ឧទាហរណ៍ទី ៣: ការលុបតបន្ត (`ON DELETE CASCADE`)
```sql
-- បើអតិថិជនត្រូវបានលុប លុបការបញ្ជាទិញរបស់គាត់ដោយស្វ័យប្រវត្តិផងដែរ
CREATE TABLE orders_cascade (
  id SERIAL PRIMARY KEY,
  customer_id INT NOT NULL REFERENCES customers(id) ON DELETE CASCADE,
  total_amount DECIMAL(10, 2) NOT NULL
);
```

---

## គោលគំនិត និងវិធានសំខាន់ៗ

| Key / Constraint | គោលបំណង | វិធាន |
| :--- | :--- | :--- |
| `PRIMARY KEY` | កំណត់អត្តសញ្ញាណជួរនីមួយៗ | ត្រូវតែមិនជាន់គ្នា និង `NOT NULL` |
| `FOREIGN KEY` | ភ្ជាប់ទៅ Primary Key តារាងផ្សេង | តម្លៃត្រូវតែមានក្នុងតារាងនោះ (ឬ `NULL`) |
| `UNIQUE` | ការពារតម្លៃស្ទួនក្នុង Column | ឧ. អ្នកប្រើពីរនាក់មិនអាចប្រើ `email` ដូចគ្នា |
| `ON DELETE CASCADE` | លុបជួរកូនស្វ័យប្រវត្តិពេលជួរមេត្រូវលុប | ប្រើដោយប្រុងប្រយ័ត្នដើម្បីកុំឱ្យបាត់ប្រវត្តិសំខាន់ |
| `ON DELETE RESTRICT` | រារាំងការលុបជួរមេបើនៅមានជួរកូន | សុវត្ថិភាពបំផុត (ជាលំនាំដើម) |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** កុំរក្សាទុក ID ច្រើនដោយដាក់ក្បៀសក្នុង Column តែមួយ (ដូចជា `order_ids = "1,2,3"`)។ ផ្ទុយទៅវិញ ដាក់ Foreign Key (`customer_id`) នៅលើតារាងកូន—នោះជារបៀបត្រឹមត្រូវនៃ Relational Database!

> **គន្លឹះ៖** ប្រើ `ON DELETE RESTRICT` សម្រាប់ទិន្នន័យហិរញ្ញវត្ថុដូចជា `orders` ឬ `invoices` ដើម្បីកុំឱ្យបាត់បង់ប្រវត្តិគណនេយ្យពេលគណនីត្រូវបានលុប។

---

## លំហាត់អនុវត្ត

1. រចនាតារាង ២៖ `authors` (`id`, `name`) និង `books` (`id`, `title`, `published_year`, `author_id`)។
2. បន្ថែម `PRIMARY KEY` លើតារាងទាំងពីរ និង `FOREIGN KEY` លើ `books.author_id` យោងទៅ `authors(id)`។
3. បញ្ចូលអ្នកនិពន្ធ ១ នាក់ និងសៀវភៅ ២ ក្បាលរបស់គាត់។
4. សាកបញ្ចូលសៀវភៅដែលមាន `author_id = 999` ហើយសង្កេតមើលសារកំហុស Foreign Key។
