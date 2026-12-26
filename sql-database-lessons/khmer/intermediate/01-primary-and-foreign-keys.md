# កម្រិតមធ្យម ០១: Primary Keys និង Foreign Keys

ភ្ជាប់ Table ពីរចូលគ្នាដោយប្រើ **Foreign Key** (`REFERENCES`)៖
```sql
CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  user_id INT REFERENCES users(id) ON DELETE CASCADE,
  total NUMERIC(10, 2) NOT NULL
);
```
