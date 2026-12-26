# Advanced 02: Transactions & Constraints

## In Simple Words

Imagine transferring \$100 from Sokha's bank account to Dara's account. That requires **two** updates:
1. Subtract \$100 from Sokha.
2. Add \$100 to Dara.

What if the power goes out after step 1? Sokha loses \$100 and Dara gets nothing! A **Transaction** wraps multiple SQL statements into an **all-or-nothing** unit: either *everything* succeeds (`COMMIT`), or *everything* is undone (`ROLLBACK`).

---

## Step-by-Step Examples

### Example 1: Bank Transfer Transaction (`BEGIN`, `COMMIT`, `ROLLBACK`)
```sql
BEGIN; -- Start the transaction

UPDATE accounts SET balance = balance - 100 WHERE id = 1; -- Sokha
UPDATE accounts SET balance = balance + 100 WHERE id = 2; -- Dara

-- If both succeed, save permanently:
COMMIT;

-- If anything went wrong before COMMIT, undo everything:
-- ROLLBACK;
```

### Example 2: `CHECK` Constraints (Enforcing Business Rules)
```sql
-- Prevent invalid data at the database level!
CREATE TABLE accounts (
  id SERIAL PRIMARY KEY,
  owner VARCHAR(100) NOT NULL,
  balance DECIMAL(12, 2) NOT NULL CHECK (balance >= 0) -- Balance can NEVER go negative
);

-- ❌ Error: violates check constraint "accounts_balance_check"
INSERT INTO accounts (owner, balance) VALUES ('Test', -50.00);
```

### Example 3: Combining Constraints in a Table
```sql
CREATE TABLE coupons (
  id SERIAL PRIMARY KEY,
  code VARCHAR(20) UNIQUE NOT NULL,
  discount_percent INT NOT NULL CHECK (discount_percent BETWEEN 1 AND 100),
  is_active BOOLEAN NOT NULL DEFAULT TRUE
);
```

---

## Key Concepts & Rules

**ACID Properties of Transactions:**
- **A – Atomicity:** All-or-nothing (`COMMIT` or `ROLLBACK`).
- **C – Consistency:** Database rules (`CHECK`, `FOREIGN KEY`, `NOT NULL`) are never broken.
- **I – Isolation:** Concurrent transactions don't corrupt each other's intermediate data.
- **D – Durability:** Once committed, data survives crashes and power loss.

---

## Common Mistakes / Tips

> **Tip:** Always put `CHECK` constraints (like `price >= 0` or `quantity > 0`) in the database—even if your frontend/backend already validates them. Bugs in app code happen, and database constraints are your final safety net!

> **Tip:** Keep transactions as short as possible. Never make slow external HTTP/API calls while a database transaction is open, because open transactions can lock rows and block other users.

---

## Mini Exercise

1. Create an `accounts` table with `id`, `owner`, and `balance DECIMAL(10, 2) CHECK (balance >= 0)`.
2. Insert two accounts: `('Sokha', 500.00)` and `('Dara', 200.00)`.
3. Start a transaction (`BEGIN;`), subtract `100` from Sokha, add `100` to Dara, and run `ROLLBACK;` instead of `COMMIT;`.
4. Run `SELECT * FROM accounts;` and confirm both balances are still `500.00` and `200.00`.
5. Repeat with `COMMIT;` and verify the transfer succeeded.
