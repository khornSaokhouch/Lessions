# កម្រិតមធ្យម ០២: `INNER JOIN` និង `LEFT JOIN`

```sql
-- ទាញតែអ្នកប្រើដែលមានការបញ្ជាទិញ
SELECT users.name, orders.total
FROM users
INNER JOIN orders ON users.id = orders.user_id;

-- ទាញអ្នកប្រើទាំងអស់ ទោះបីមាន 0 ការបញ្ជាទិញក៏ដោយ
SELECT users.name, orders.total
FROM users
LEFT JOIN orders ON users.id = orders.user_id;
```
