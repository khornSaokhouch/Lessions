# Advanced 03: SQLite Database & Testing Endpoints

## In Simple Words

Saving data in a JSON file (`notes.json`) works great for learning, but what happens if two users try to write to the file at the exact same millisecond, or you have 50,000 notes? Reading and rewriting the entire JSON file every time becomes slow and unsafe.

A **database** solves this! **SQLite** is a fast, zero-setup SQL database stored in a single file (`app.db`). Unlike PostgreSQL or MySQL, you don't need to install or run a separate database server—it runs right inside your Node.js app using **`better-sqlite3`**.

Once your API talks to a real database, you also want to **test your endpoints** reliably—both manually with `curl` and automatically using Node's built-in test runner (`node --test`).

---

## Step 1: Install `better-sqlite3`

```bash
npm install better-sqlite3
```

---

## Example 1: Setting Up SQLite & Creating Tables

In `db.js`, open (or create) `app.db` and run `CREATE TABLE IF NOT EXISTS` so your table is ready on startup.

```js
// db.js
import Database from "better-sqlite3";

// Creates app.db if it doesn't exist yet
const db = new Database("app.db");

// Create a notes table with auto-incrementing ID and timestamp
db.exec(`
  CREATE TABLE IF NOT EXISTS notes (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    content TEXT DEFAULT '',
    created_at TEXT DEFAULT CURRENT_TIMESTAMP
  )
`);

export default db;
```

---

## Example 2: Safe Queries with Prepared Statements

Never glue user input into a SQL string like `` `INSERT INTO notes VALUES ('${title}')` ``—that opens your app to **SQL Injection** attacks! Always use `?` placeholders with `db.prepare(...)`.

```js
// notes-queries.js
import db from "./db.js";

// 1. Insert a new note using ? placeholders
const insertStmt = db.prepare("INSERT INTO notes (title, content) VALUES (?, ?)");
const result = insertStmt.run("Learn SQLite", "Prepared statements keep data safe!");
console.log("Inserted note ID:", result.lastInsertRowid);

// 2. Fetch all notes ordered by newest first
const allNotes = db.prepare("SELECT * FROM notes ORDER BY id DESC").all();
console.log("All notes:", allNotes);

// 3. Fetch a single note by ID
const oneNote = db.prepare("SELECT * FROM notes WHERE id = ?").get(result.lastInsertRowid);
console.log("Single note:", oneNote);
```

---

## Example 3: Testing Endpoints with Node's Built-in Test Runner

Modern Node.js includes a built-in test runner (`node:test`) and assertion library (`node:assert/strict`)—no Jest or Vitest install required!

```js
// api.test.js
// Run with: node --test api.test.js (while your server is running on port 4000)
import test from "node:test";
import assert from "node:assert/strict";

const BASE_URL = "http://localhost:4000";

test("GET /notes returns 200 and an array", async () => {
  const res = await fetch(`${BASE_URL}/notes`);
  assert.equal(res.status, 200);

  const data = await res.json();
  assert.ok(Array.isArray(data), "Expected response to be an array");
});

test("POST /notes without title returns 400", async () => {
  const res = await fetch(`${BASE_URL}/notes`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ content: "Missing title" }),
  });

  assert.equal(res.status, 400);
});
```

---

## Key Concepts Quick Reference

| Method / Tool | Purpose | Example |
| :--- | :--- | :--- |
| **`new Database("app.db")`** | Opens or creates a SQLite database file | `const db = new Database("app.db")` |
| **`db.exec(sql)`** | Runs schema setup SQL (like `CREATE TABLE`) | `db.exec("CREATE TABLE ...")` |
| **`stmt.run(...args)`** | Executes `INSERT`, `UPDATE`, or `DELETE` | `insertStmt.run("Title", "Body")` |
| **`stmt.get(...args)`** | Fetches a single matching row (or `undefined`) | `db.prepare("...").get(id)` |
| **`stmt.all(...args)`** | Fetches an array of all matching rows | `db.prepare("...").all()` |
| **`node --test`** | Runs automated tests using `node:test` | `node --test api.test.js` |

---

## Common Mistakes / Tips

> **Tip:** Add `*.db` (or `app.db`) to your `.gitignore` file! Your local database file contains test data and shouldn't be pushed to GitHub.

- **String interpolation in SQL:** Never write `` `WHERE id = ${req.params.id}` ``. Always use `WHERE id = ?` and pass `req.params.id` into `.get(id)` or `.run(id)`.
- **Confusing `.get()`, `.all()`, and `.run()`:** Use `.run()` for writes (`INSERT`/`UPDATE`/`DELETE`), `.get()` when expecting **one** row, and `.all()` when expecting a **list** of rows.
- **Forgetting to check `result.changes` on `DELETE`/`UPDATE`:** In `better-sqlite3`, `deleteStmt.run(id)` returns `{ changes: 0 }` if no row matched that ID—use that to return a `404 Not Found` response!

---

## Mini Exercise

1. Install `better-sqlite3` (`npm install better-sqlite3`) and create `db.js` with the `notes` table.
2. Update your `notes` API from the previous lesson to use `db.prepare(...)` instead of `notes.json` for `GET /notes`, `POST /notes`, and `DELETE /notes/:id` (check `result.changes === 0` for `404`).
3. Create `api.test.js` using `node:test` and `node:assert/strict` with at least 3 tests:
   - Creating a valid note returns `201`
   - Creating a note with an empty title returns `400`
   - Deleting a non-existent note ID returns `404`
4. Start your server in one terminal and run `node --test api.test.js` in another terminal to see all tests pass.
