# ចម្លើយកិច្ចការផ្ទះ Node.js (១០ ដំណោះស្រាយ)

ដំណោះស្រាយពេញលេញសម្រាប់លំហាត់ទាំង ១០ ក្នុង [HOMEWORK.md](./HOMEWORK.md)។ ឧទាហរណ៍ទាំងអស់ប្រើ `"type": "module"` ក្នុង `package.json`។

---

## ដំណោះស្រាយកម្រិតដំបូង

### ចម្លើយទី ១: កម្មវិធីបង្ហាញព័ត៌មានប្រព័ន្ធ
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
**ការពន្យល់:** `process.version` និង `process.platform` ជាអថេរសកលរបស់ Node.js ហើយ `.toFixed(2)` បង្ហាញលេខទសភាគ ២ ខ្ទង់។

---

### ចម្លើយទី ២: ម៉ូឌុលគណនា និងឯកសារ Log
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
**ការពន្យល់:** ES modules ប្រើ `export` និង `import` (ត្រូវដាក់ `.js`)។ `fs/promises` អនុញ្ញាតឱ្យប្រើ `await` លើការអាន និងសរសេរឯកសារ។

---

### ចម្លើយទី ៣: កិច្ចការ Async តាមលំដាប់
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
**ការពន្យល់:** ការដាក់ `setTimeout` ក្នុង `Promise` អនុញ្ញាតឱ្យ `async/await` រង់ចាំតាមលំដាប់ ហើយ `try / catch` ចាប់កំហុសបើមានបញ្ហា។

---

### ចម្លើយទី ៤: កម្មវិធីរាប់ពាក្យតាម CLI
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
**ការពន្យល់:** `process.argv[2]` ទាញយក argument ទី១ ពី CLI។ `path.resolve` បង្កើតផ្លូវឯកសារពេញ និង `os.homedir()` ផ្តល់ home directory។

---

## ដំណោះស្រាយកម្រិតមធ្យម

### ចម្លើយទី ៥: Books Mini API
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
**ការពន្យល់:** `express.json()` បំប្លែង JSON body ហើយ `Number(req.params.id)` បំប្លែង string ពី URL ទៅជាលេខ។

---

### ចម្លើយទី ៦: Request Logger & Error Handler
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
**ការពន្យល់:** ការហៅ `next(err)` បញ្ជូនកំហុសផ្ទាល់ទៅកាន់ error-handling middleware ដែលមាន 4 parameters `(err, req, res, next)`។

---

### ចម្លើយទី ៧: Users Router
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
**ការពន្យល់:** `express.Router()` ជួយបំបែក routes ទៅឯកសារផ្សេង ហើយភ្ជាប់តាម `app.use("/api/users", usersRouter)`។

---

## ដំណោះស្រាយកម្រិតខ្ពស់

### ចម្លើយទី ៨: Route ការពារដោយ JWT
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
**ការពន្យល់:** `dotenv/config` ទាញតម្លៃពី `.env`។ `jwt.sign` បង្កើត token ហើយ `authenticateToken` ផ្ទៀងផ្ទាត់ `Bearer` token មុនអនុញ្ញាតឱ្យចូល `/profile`។

---

### ចម្លើយទី ៩: Notes API រក្សាទុកក្នុង File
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
**ការពន្យល់:** ការត្រួតពិនិត្យ `err.code === "ENOENT"` ការពារកុំឱ្យ API គាំងពេលមិនទាន់មាន `notes.json`។

---

### ចម្លើយទី ១០: Tasks API ជាមួយ `better-sqlite3`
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
**ការពន្យល់:** Parameterized queries (`?`) ការពារ SQL injection ហើយ `info.changes` បង្ហាញថាតើមានជួរដេកត្រូវបានកែប្រែឬអត់។
