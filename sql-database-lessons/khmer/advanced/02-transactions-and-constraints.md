# កម្រិតខ្ពស់ ០២: Transactions និង Constraints

## ពន្យល់ឱ្យងាយយល់

ស្រមៃដល់ការផ្ទេរប្រាក់ \$100 ពីគណនី Sokha ទៅគណនី Dara។ វាត្រូវការ Update **ពីរដង**៖
1. ដក \$100 ពី Sokha។
2. បន្ថែម \$100 ឱ្យ Dara។

ចុះបើដាច់ភ្លើងបន្ទាប់ពីជំហានទី ១? Sokha បាត់ \$100 ហើយ Dara មិនបានអ្វីសោះ! **Transaction** ខ្ចប់បញ្ជា SQL ច្រើនចូលគ្នាជាឯកតា **"ទាំងអស់ ឬ គ្មានអ្វីសោះ"**៖ បើ *គ្រប់យ៉ាង* ជោគជ័យ ទើបរក្សាទុក (`COMMIT`) បើមានបញ្ហា ត្រូវត្រឡប់ក្រោយវិញទាំងអស់ (`ROLLBACK`)។

---

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: Transaction ផ្ទេរប្រាក់ (`BEGIN`, `COMMIT`, `ROLLBACK`)
```sql
BEGIN; -- ចាប់ផ្តើម Transaction

UPDATE accounts SET balance = balance - 100 WHERE id = 1; -- Sokha
UPDATE accounts SET balance = balance + 100 WHERE id = 2; -- Dara

-- បើទាំងពីរជោគជ័យ រក្សាទុកជាអចិន្ត្រៃយ៍៖
COMMIT;

-- បើមានកំហុសមុន COMMIT បោះបង់ការកែប្រែទាំងអស់៖
-- ROLLBACK;
```

### ឧទាហរណ៍ទី ២: `CHECK` Constraints (កំណត់ច្បាប់អាជីវកម្ម)
```sql
-- ការពារទិន្នន័យមិនត្រឹមត្រូវនៅកម្រិត Database តែម្តង!
CREATE TABLE accounts (
  id SERIAL PRIMARY KEY,
  owner VARCHAR(100) NOT NULL,
  balance DECIMAL(12, 2) NOT NULL CHECK (balance >= 0) -- សមតុល្យមិនអាចអវិជ្ជមានបានទេ
);

-- ❌ កំហុស៖ បំពានលក្ខខណ្ឌ CHECK (balance >= 0)
INSERT INTO accounts (owner, balance) VALUES ('Test', -50.00);
```

### ឧទាហរណ៍ទី ៣: ផ្គុំ Constraints ច្រើនក្នុងតារាងតែមួយ
```sql
CREATE TABLE coupons (
  id SERIAL PRIMARY KEY,
  code VARCHAR(20) UNIQUE NOT NULL,
  discount_percent INT NOT NULL CHECK (discount_percent BETWEEN 1 AND 100),
  is_active BOOLEAN NOT NULL DEFAULT TRUE
);
```

---

## គោលគំនិត និងវិធានសំខាន់ៗ

**លក្ខណៈ ACID នៃ Transactions៖**
- **A – Atomicity:** ទាំងអស់ ឬ គ្មានអ្វីសោះ (`COMMIT` ឬ `ROLLBACK`)។
- **C – Consistency:** ច្បាប់ Database (`CHECK`, `FOREIGN KEY`, `NOT NULL`) មិនត្រូវបានបំពានឡើយ។
- **I – Isolation:** Transaction ដែលរត់ដំណាលគ្នាមិនបំពានទិន្នន័យកណ្តាលទីរបស់គ្នាទេ។
- **D – Durability:** ពេល `COMMIT` រួច ទិន្នន័យនៅគង់វង្សទោះបីដាច់ភ្លើង ឬ Crash។

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** ត្រូវដាក់ `CHECK` constraints (ដូចជា `price >= 0` ឬ `quantity > 0`) ក្នុង Database ជានិច្ច—ទោះបី Frontend/Backend បានពិនិត្យរួចហើយក៏ដោយ។ កំហុសក្នុងកូដកម្មវិធីអាចកើតឡើង ហើយ Database constraint គឺជាខែលការពារចុងក្រោយ!

> **គន្លឹះ៖** រក្សា Transaction ឱ្យខ្លីបំផុត។ កុំហៅ API ខាងក្រៅដែលយឺតៗខណៈ Transaction កំពុងបើក ព្រោះវាអាច Lock ជួរទិន្នន័យ និងរាំងស្ទះអ្នកប្រើផ្សេងទៀត។

---

## លំហាត់អនុវត្ត

1. បង្កើតតារាង `accounts` ដែលមាន `id`, `owner`, និង `balance DECIMAL(10, 2) CHECK (balance >= 0)`។
2. បញ្ចូលគណនី ២៖ `('Sokha', 500.00)` និង `('Dara', 200.00)`។
3. ចាប់ផ្តើម Transaction (`BEGIN;`) ដក `100` ពី Sokha បន្ថែម `100` ឱ្យ Dara រួចរត់ `ROLLBACK;` ជំនួស `COMMIT;`។
4. រត់ `SELECT * FROM accounts;` ដើម្បីបញ្ជាក់ថាសមតុល្យនៅ `500.00` និង `200.00` ដដែល។
5. ធ្វើម្តងទៀតដោយប្រើ `COMMIT;` ហើយពិនិត្យថាការផ្ទេរប្រាក់បានជោគជ័យ។
