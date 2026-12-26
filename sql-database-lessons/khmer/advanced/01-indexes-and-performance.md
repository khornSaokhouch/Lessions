# កម្រិតខ្ពស់ ០១: Indexes និង Query Performance

**Index** ជួយឱ្យការស្វែងរក `WHERE` និង `JOIN` លឿនជាងមុនខ្លាំងលើ Table ធំៗ៖
```sql
CREATE INDEX idx_orders_user_id ON orders(user_id);

EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 42;
```
