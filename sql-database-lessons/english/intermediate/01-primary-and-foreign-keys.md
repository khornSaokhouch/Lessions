# Intermediate 01: Primary Keys & Foreign Keys

Connect two tables together using a **Foreign Key** (`REFERENCES`):
```sql
CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  user_id INT REFERENCES users(id) ON DELETE CASCADE,
  total NUMERIC(10, 2) NOT NULL
);
```
