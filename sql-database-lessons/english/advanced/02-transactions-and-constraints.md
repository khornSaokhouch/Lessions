# Advanced 02: Transactions (`BEGIN`, `COMMIT`, `ROLLBACK`)

Transactions ensure multiple queries succeed or fail together (like a bank transfer):
```sql
BEGIN;
UPDATE accounts SET balance = balance - 50 WHERE id = 1;
UPDATE accounts SET balance = balance + 50 WHERE id = 2;
COMMIT; -- Or ROLLBACK; if something failed
```
