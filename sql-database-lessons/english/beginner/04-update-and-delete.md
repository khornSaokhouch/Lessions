# Beginner 04: `UPDATE` & `DELETE`

> **Warning:** Always include a `WHERE` clause, or you will update/delete every row!

```sql
UPDATE users
SET name = 'Alex Kim'
WHERE id = 1;

DELETE FROM users
WHERE id = 1;
```
