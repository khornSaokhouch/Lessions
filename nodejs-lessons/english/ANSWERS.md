# Node.js Homework Answers (10 Solutions)

Complete working solutions for all 10 exercises in [HOMEWORK.md](./HOMEWORK.md). All JavaScript examples assume `"type": "module"` in `package.json`.

---

## Beginner Solutions

### Answer 1: System Info Greeting Script
```js
// hello-node.js
const name = "Dara";
const today = new Date().toDateString();

console.log(`Hello, ${name}! Today is ${today}`);
console.log(`Node.js version: ${process.version} | Platform: ${process.platform}`);

const subtotal = 3 * 4.5;
const totalWithTax = subtotal * 1.1;
console.log(`Total with 10% tax: $${totalWithTax.toFixed(2)}`);
```
**Explanation:** `process.version` and `process.platform` are built-in Node.js globals. `.toFixed(2)` formats currency to 2 decimal places.

---

### Answer 2: Calculator Module & Log File
```js
// math.js
export function add(a, b) {
  return a + b;
}

export function multiply(a, b) {
  return a * b;
}
```

```js
// app.js
import { writeFile, readFile } from "fs/promises";
import { add, multiply } from "./math.js";

const sum = add(12, 8);
const product = multiply(6, 7);

const content = `12 + 8 = ${sum}\n6 * 7 = ${product}\n`;

await writeFile("results.txt", content, "utf-8");
const saved = await readFile("results.txt", "utf-8");
console.log(saved.trim());
```
**Explanation:** ES modules use `export` and `import` (with the `.js` extension). `fs/promises` lets us `await` file operations cleanly without nested callbacks.

---

### Answer 3: Sequential Async Tasks
```js
// tasks.js
function delay(ms, message) {
  return new Promise((resolve) => {
    setTimeout(() => resolve(message), ms);
  });
}

async function runTasks() {
  try {
    const step1 = await delay(500, "Step 1: Connected to server");
    console.log(step1);

    const step2 = await delay(500, "Step 2: Fetched user profile");
    console.log(step2);

    const step3 = await delay(500, "Step 3: Done!");
    console.log(step3);
  } catch (err) {
    console.error("Task failed:", err.message);
  }
}

runTasks();
```
**Explanation:** Wrapping `setTimeout` inside a `Promise` lets `async/await` pause sequentially for each step while `try / catch` handles any unexpected rejection.

---

### Answer 4: CLI Word Counter
```js
// word-count.js
import path from "path";
import os from "os";
import { readFile } from "fs/promises";

const filename = process.argv[2];
if (!filename) {
  console.log("Usage: node word-count.js <filename>");
  process.exit(1);
}

const fullPath = path.resolve(process.cwd(), filename);
const text = await readFile(fullPath, "utf-8");

const lines = text.split(/\r?\n/).length;
const words = text.trim() ? text.trim().split(/\s+/).length : 0;

console.log(`File: ${fullPath}`);
console.log(`Lines: ${lines} | Words: ${words}`);
console.log(`Home Dir: ${os.homedir()}`);
```
**Explanation:** `process.argv[2]` gets the first user argument. `path.resolve` builds an OS-safe absolute path, and `os.homedir()` returns the current user's home directory.

---

## Intermediate Solutions

### Answer 5: Books Mini API
```js
// server.js
import express from "express";

const app = express();
app.use(express.json());

const books = [
  { id: 1, title: "The Pragmatic Programmer", author: "Andrew Hunt" },
  { id: 2, title: "Eloquent JavaScript", author: "Marijn Haverbeke" },
];
let nextId = 3;

app.get("/books", (req, res) => {
  res.json(books);
});

app.get("/books/:id", (req, res) => {
  const book = books.find((b) => b.id === Number(req.params.id));
  if (!book) {
    return res.status(404).json({ error: "Book not found" });
  }
  res.json(book);
});

app.post("/books", (req, res) => {
  const { title, author } = req.body;
  if (!title || !author) {
    return res.status(400).json({ error: "title and author are required" });
  }
  const newBook = { id: nextId++, title, author };
  books.push(newBook);
  res.status(201).json(newBook);
});

app.listen(3000, () => console.log("Server running on http://localhost:3000"));
```
**Explanation:** `express.json()` parses incoming JSON bodies. Route parameters (`req.params.id`) are strings, so `Number(...)` converts them before comparing.

---

### Answer 6: Request Logger & Error Handler
```js
// server.js
import express from "express";

const app = express();

app.use((req, res, next) => {
  console.log(`[${req.method}] ${req.path} - ${new Date().toISOString()}`);
  next();
});

app.get("/divide", (req, res, next) => {
  const a = Number(req.query.a);
  const b = Number(req.query.b);

  if (Number.isNaN(a) || Number.isNaN(b)) {
    const err = new Error("Both a and b must be valid numbers");
    err.status = 400;
    return next(err);
  }
  if (b === 0) {
    const err = new Error("Cannot divide by zero");
    err.status = 400;
    return next(err);
  }

  res.json({ result: a / b });
});

app.use((err, req, res, next) => {
  res.status(err.status || 500).json({ error: err.message || "Server error" });
});

app.listen(3000, () => console.log("Server running on http://localhost:3000"));
```
**Explanation:** Calling `next(err)` skips normal routes and jumps directly to the 4-argument error-handling middleware `(err, req, res, next)`.

---

### Answer 7: Modular Users Router
```js
// routes/users.js
import { Router } from "express";

const router = Router();
const users = [];
let nextId = 1;

router.get("/", (req, res) => {
  res.json(users);
});

router.post("/", (req, res) => {
  const { name, email } = req.body;
  if (typeof name !== "string" || !name.trim()) {
    return res.status(400).json({ error: "Name is required" });
  }
  if (typeof email !== "string" || !email.includes("@")) {
    return res.status(400).json({ error: "Valid email is required" });
  }

  const user = { id: nextId++, name: name.trim(), email: email.trim() };
  users.push(user);
  res.status(201).json(user);
});

export default router;
```

```js
// server.js
import express from "express";
import usersRouter from "./routes/users.js";

const app = express();
app.use(express.json());
app.use("/api/users", usersRouter);

app.listen(3000, () => console.log("Server running on http://localhost:3000"));
```
**Explanation:** `express.Router()` groups related routes in a separate file, and `app.use("/api/users", usersRouter)` mounts them under `/api/users`.

---

## Advanced Solutions

### Answer 8: Protected Profile Route with `.env` & JWT
```js
// server.js
import "dotenv/config";
import express from "express";
import jwt from "jsonwebtoken";

const app = express();
app.use(express.json());

const PORT = process.env.PORT || 3000;
const JWT_SECRET = process.env.JWT_SECRET || "dev-secret-key";

function authenticateToken(req, res, next) {
  const authHeader = req.headers.authorization;
  const token = authHeader && authHeader.split(" ")[1];
  if (!token) {
    return res.status(401).json({ error: "Access token missing" });
  }

  jwt.verify(token, JWT_SECRET, (err, user) => {
    if (err) {
      return res.status(403).json({ error: "Invalid or expired token" });
    }
    req.user = user;
    next();
  });
}

app.post("/login", (req, res) => {
  const { username } = req.body;
  if (!username) {
    return res.status(400).json({ error: "username is required" });
  }
  const token = jwt.sign({ username }, JWT_SECRET, { expiresIn: "1h" });
  res.json({ token });
});

app.get("/profile", authenticateToken, (req, res) => {
  res.json({ message: "Welcome!", user: req.user });
});

app.listen(PORT, () => console.log(`Server running on http://localhost:${PORT}`));
```
**Explanation:** `dotenv/config` loads `.env` variables into `process.env`. `jwt.sign` creates a signed token, and `authenticateToken` verifies the `Bearer` token before allowing access to `/profile`.

---

### Answer 9: File-Persisted Notes API
```js
// server.js
import express from "express";
import { readFile, writeFile } from "fs/promises";

const app = express();
app.use(express.json());

const DATA_FILE = "notes.json";

async function readNotes() {
  try {
    const data = await readFile(DATA_FILE, "utf-8");
    return JSON.parse(data);
  } catch (err) {
    if (err.code === "ENOENT") return [];
    throw err;
  }
}

async function writeNotes(notes) {
  await writeFile(DATA_FILE, JSON.stringify(notes, null, 2), "utf-8");
}

app.get("/notes", async (req, res, next) => {
  try {
    res.json(await readNotes());
  } catch (err) {
    next(err);
  }
});

app.post("/notes", async (req, res, next) => {
  try {
    const { title, content } = req.body;
    if (!title || !content) {
      return res.status(400).json({ error: "title and content are required" });
    }
    const notes = await readNotes();
    const newNote = { id: Date.now(), title, content };
    notes.push(newNote);
    await writeNotes(notes);
    res.status(201).json(newNote);
  } catch (err) {
    next(err);
  }
});

app.delete("/notes/:id", async (req, res, next) => {
  try {
    const id = Number(req.params.id);
    const notes = await readNotes();
    const filtered = notes.filter((n) => n.id !== id);
    if (filtered.length === notes.length) {
      return res.status(404).json({ error: "Note not found" });
    }
    await writeNotes(filtered);
    res.json({ deleted: id });
  } catch (err) {
    next(err);
  }
});

app.listen(3000, () => console.log("Notes API running on http://localhost:3000"));
```
**Explanation:** Handling `ENOENT` in `readNotes()` ensures the API starts cleanly even before `notes.json` exists, and `JSON.stringify(notes, null, 2)` keeps the saved file readable.

---

### Answer 10: Tasks API with `better-sqlite3`
```js
// server.js
import express from "express";
import Database from "better-sqlite3";

const app = express();
app.use(express.json());

const db = new Database("tasks.db");
db.exec(`
  CREATE TABLE IF NOT EXISTS tasks (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    completed INTEGER DEFAULT 0
  )
`);

app.get("/tasks", (req, res) => {
  const rows = db.prepare("SELECT * FROM tasks").all();
  res.json(rows);
});

app.post("/tasks", (req, res) => {
  const { title } = req.body;
  if (!title) {
    return res.status(400).json({ error: "title is required" });
  }
  const info = db.prepare("INSERT INTO tasks (title) VALUES (?)").run(title);
  const created = db.prepare("SELECT * FROM tasks WHERE id = ?").get(info.lastInsertRowid);
  res.status(201).json(created);
});

app.patch("/tasks/:id", (req, res) => {
  const id = Number(req.params.id);
  const { completed } = req.body;
  const value = completed ? 1 : 0;

  const info = db.prepare("UPDATE tasks SET completed = ? WHERE id = ?").run(value, id);
  if (info.changes === 0) {
    return res.status(404).json({ error: "Task not found" });
  }
  const updated = db.prepare("SELECT * FROM tasks WHERE id = ?").get(id);
  res.json(updated);
});

app.listen(3000, () => console.log("Tasks API running on http://localhost:3000"));
```
**Explanation:** Parameterized queries (`?`) prevent SQL injection. `info.lastInsertRowid` gives the new row's ID, and `info.changes` tells us whether an `UPDATE` matched any row.
