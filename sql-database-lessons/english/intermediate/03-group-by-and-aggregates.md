# Intermediate 03: `GROUP BY` & Aggregates (`COUNT`, `SUM`, `AVG`)

```sql
SELECT user_id, COUNT(*) AS order_count, SUM(total) AS total_spent
FROM orders
GROUP BY user_id
HAVING SUM(total) > 100;
```
