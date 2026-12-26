# កម្រិតខ្ពស់ ០២: Transactions (`BEGIN`, `COMMIT`, `ROLLBACK`)

Transactions ធានាថាការកែប្រែច្រើនដំណើរការជោគជ័យជាមួយគ្នា ឬបរាជ័យជាមួយគ្នា (ដូចជាការផ្ទេរប្រាក់)៖
```sql
BEGIN;
UPDATE accounts SET balance = balance - 50 WHERE id = 1;
UPDATE accounts SET balance = balance + 50 WHERE id = 2;
COMMIT; -- ឬ ROLLBACK; បើមានបញ្ហា
```
