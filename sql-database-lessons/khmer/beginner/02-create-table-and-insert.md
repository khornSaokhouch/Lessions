# កម្រិតដំបូង ០២: `CREATE TABLE` និង `INSERT INTO`

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(150) UNIQUE NOT NULL
);

INSERT INTO users (name, email)
VALUES ('Alex', 'alex@example.com');
```
