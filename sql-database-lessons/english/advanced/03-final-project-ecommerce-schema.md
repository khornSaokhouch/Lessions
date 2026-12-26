# Advanced 03: Final Project — E-Commerce Database Schema

## In Simple Words

Let's put everything you've learned together—**tables, data types, primary & foreign keys, constraints, indexes, joins, and aggregates**—to design a clean, production-style **E-Commerce Database**.

A real store needs:
1. `users` (customers)
2. `products` (items for sale)
3. `orders` (a purchase header)
4. `order_items` (the individual products inside each order—a many-to-many bridge!)

---

## Step-by-Step Examples

### Example 1: Creating the Complete Schema
```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  full_name VARCHAR(100) NOT NULL,
  email VARCHAR(150) UNIQUE NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE products (
  id SERIAL PRIMARY KEY,
  name VARCHAR(150) NOT NULL,
  price DECIMAL(10, 2) NOT NULL CHECK (price >= 0),
  stock INT NOT NULL DEFAULT 0 CHECK (stock >= 0)
);

CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  user_id INT NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  status VARCHAR(20) NOT NULL DEFAULT 'pending',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE order_items (
  id SERIAL PRIMARY KEY,
  order_id INT NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
  product_id INT NOT NULL REFERENCES products(id) ON DELETE RESTRICT,
  quantity INT NOT NULL CHECK (quantity > 0),
  unit_price DECIMAL(10, 2) NOT NULL CHECK (unit_price >= 0)
);

-- Indexes for common lookups
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_order_items_order_id ON order_items(order_id);
```

### Example 2: Placing an Order Safely with a Transaction
```sql
BEGIN;

-- 1. Create the order for user 1
INSERT INTO orders (user_id, status) VALUES (1, 'paid');

-- 2. Add items (assuming order id = 1, product id = 2)
INSERT INTO order_items (order_id, product_id, quantity, unit_price)
VALUES (1, 2, 2, 25.00);

-- 3. Reduce product stock
UPDATE products SET stock = stock - 2 WHERE id = 2;

COMMIT;
```

### Example 3: Reporting Query (Total Spent per Customer)
```sql
SELECT
  u.full_name,
  COUNT(DISTINCT o.id) AS total_orders,
  COALESCE(SUM(oi.quantity * oi.unit_price), 0) AS total_spent
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
LEFT JOIN order_items oi ON o.id = oi.order_id
GROUP BY u.id, u.full_name
ORDER BY total_spent DESC;
```

---

## Key Concepts & Rules

- **Junction / Bridge Table (`order_items`):** Connects `orders` and `products` because one order can have many products, and one product can appear in many orders.
- **Snapshot `unit_price`:** Always store `unit_price` inside `order_items`! If a product's price changes next month, past receipts must still show the price the customer actually paid.
- **Foreign Key Strategy:** `ON DELETE CASCADE` on `order_items.order_id` (deleting an order cleans up its line items), `ON DELETE RESTRICT` on `products` (cannot delete a product that was already sold).

---

## Common Mistakes / Tips

> **Tip:** Never rely solely on `products.price` to calculate past order totals—if you raise a product's price later, old order totals would silently change! Storing `unit_price` on `order_items` keeps historical receipts accurate.

> **Tip:** Always wrap order creation + stock deduction in a **Transaction** (`BEGIN ... COMMIT`) so you never end up with a paid order that forgot to reduce inventory.

---

## Mini Exercise

1. Run the full schema in your SQL playground (note: in SQLite, replace `SERIAL PRIMARY KEY` with `INTEGER PRIMARY KEY AUTOINCREMENT`).
2. Insert 2 users and 3 products.
3. Place 2 orders for User 1 and 1 order for User 2 using transactions.
4. Run the **Reporting Query** (Example 3) to see each user's `total_orders` and `total_spent`.
5. Write one more query to find the **best-selling product** by total `quantity` sold (`GROUP BY p.id, p.name ORDER BY total_sold DESC LIMIT 1`).
