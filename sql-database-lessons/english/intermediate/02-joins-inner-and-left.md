# Intermediate 02: `INNER JOIN` & `LEFT JOIN`

```sql
-- Only users who have orders
SELECT users.name, orders.total
FROM users
INNER JOIN orders ON users.id = orders.user_id;

-- All users, even if they have 0 orders
SELECT users.name, orders.total
FROM users
LEFT JOIN orders ON users.id = orders.user_id;
```
