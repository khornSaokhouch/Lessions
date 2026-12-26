# Advanced 01: Indexes & Query Performance

An **index** speeds up `WHERE` and `JOIN` lookups on large tables:
```sql
CREATE INDEX idx_orders_user_id ON orders(user_id);

EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 42;
```
