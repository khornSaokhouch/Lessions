# Node.js Homework (10 Problems)

Practice each of the **10 lessons** in this course by completing these 10 exercises. Each problem includes clear requirements and expected output.

> Compare your solutions with [ANSWERS.md](./ANSWERS.md) when you finish.

---

## Beginner (4 Problems)

### Problem 1 (Lesson 01 — What is Node.js & Setup): System Info Greeting Script
Create a script `hello-node.js` that:
1. Prints your name and today's date using `new Date().toDateString()`.
2. Prints the current Node.js version (`process.version`) and operating system platform (`process.platform`).
3. Prints the result of a simple calculation (e.g., total price of 3 items at `$4.50` each with 10% tax).

**Expected Output (example):**
```text
Hello, Dara! Today is Sat Dec 26 2026
Node.js version: v20.11.0 | Platform: darwin
Total with 10% tax: $14.85
```

---

### Problem 2 (Lesson 02 — Modules & File System `fs`): Calculator Module & Log File
1. Create an ES module `math.js` that exports two functions: `add(a, b)` and `multiply(a, b)`.
2. Create `app.js` that imports `add` and `multiply` from `./math.js` (remember `"type": "module"` in `package.json`).
3. Compute `add(12, 8)` and `multiply(6, 7)`, then write the results to a file named `results.txt` using `fs/promises` (`writeFile`).
4. Read `results.txt` back with `readFile` and print its contents to the console.

**Expected Output:**
```text
12 + 8 = 20
6 * 7 = 42
```

---

### Problem 3 (Lesson 03 — Async / Await & Callbacks): Sequential Async Tasks
Write an `async` function `runTasks()` in `tasks.js` that:
1. Uses a helper `delay(ms, message)` returning a `Promise` that resolves with `message` after `ms` milliseconds.
2. Awaits three steps in order:
   - After 500 ms: `"Step 1: Connected to server"`
   - After 500 ms: `"Step 2: Fetched user profile"`
   - After 500 ms: `"Step 3: Done!"`
3. Wraps the `await` calls in `try / catch` and logs any error if a promise rejects.

**Expected Output:**
```text
Step 1: Connected to server
Step 2: Fetched user profile
Step 3: Done!
```

---

### Problem 4 (Lesson 04 — Path, OS & CLI Arguments): CLI Word Counter
Create a CLI script `word-count.js` using `process.argv`, `path`, and `fs/promises` that:
1. Reads a filename passed as a CLI argument (e.g., `node word-count.js sample.txt`).
2. If no filename is provided, prints `"Usage: node word-count.js <filename>"` and exits with code `1`.
3. Resolves the file path using `path.resolve(process.cwd(), filename)`, reads the file, and prints the total number of lines and words, plus the user's OS home directory (`os.homedir()`).

**Expected Output:**
```text
File: /path/to/sample.txt
Lines: 4 | Words: 23
Home Dir: /Users/student
```

---

## Intermediate (3 Problems)

### Problem 5 (Lesson 01 — Web Servers & Express.js): Books Mini API
Build an Express server on port `3000` with an in-memory array of books (`{ id, title, author }`):
1. `GET /books` — returns all books as JSON.
2. `GET /books/:id` — returns the book with matching `id`, or `404` `{ "error": "Book not found" }`.
3. `POST /books` — accepts `{ title, author }` in JSON body, assigns a new `id`, adds it to the array, and returns `201` with the created book.

**Expected Output (`POST /books`):**
```json
{
  "id": 3,
  "title": "Clean Code",
  "author": "Robert C. Martin"
}
```

---

### Problem 6 (Lesson 02 — Middleware & Error Handling): Request Logger & Error Handler
Extend an Express app with:
1. A custom logger middleware that prints `[METHOD] /path - TIMESTAMP` for every incoming request.
2. A route `GET /divide?a=10&b=2` that returns `{ "result": 5 }`. If `b` is `0` or missing/non-numeric, pass an `Error` to `next(err)` with `err.status = 400`.
3. A centralized error-handling middleware `(err, req, res, next)` that returns `{ "error": err.message }` with `err.status || 500`.

**Expected Output (`GET /divide?a=10&b=0` with status `400`):**
```json
{
  "error": "Cannot divide by zero"
}
```

---

### Problem 7 (Lesson 03 — `express.Router()` & Input Validation): Modular Users Router
Organize an Express app using `express.Router()`:
1. Create `routes/users.js` with `GET /` and `POST /` routes, mounted at `/api/users` in `server.js`.
2. In `POST /api/users`, validate that `name` (non-empty string) and `email` (string containing `@`) are present.
3. Return `400` with `{ "error": "..." }` if validation fails, or `201` with the created user if valid.

**Expected Output (`POST /api/users` with invalid email, status `400`):**
```json
{
  "error": "Valid email is required"
}
```

---

## Advanced (3 Problems)

### Problem 8 (Lesson 01 — Environment Variables `.env` & JWT Auth): Protected Profile Route
Using `dotenv` and `jsonwebtoken`:
1. Load `PORT` and `JWT_SECRET` from `.env` (with sensible fallback defaults for local testing).
2. `POST /login` — accepts `{ username }`, signs a JWT containing `{ username }` that expires in `1h`, and returns `{ token }`.
3. `GET /profile` — uses an `authenticateToken` middleware that reads the `Authorization: Bearer <token>` header, verifies the JWT, and returns `{ message: "Welcome!", user }`, or `401`/`403` if missing/invalid.

**Expected Output (`GET /profile` with valid Bearer token):**
```json
{
  "message": "Welcome!",
  "user": { "username": "sokha", "iat": 1700000000, "exp": 1700003600 }
}
```

---

### Problem 9 (Lesson 02 — Final Project: Notes REST API): File-Persisted Notes API
Build a Notes API that persists notes to `notes.json` using `fs/promises`:
1. Helper functions `readNotes()` (returns `[]` if `notes.json` does not exist) and `writeNotes(notes)`.
2. `GET /notes` — returns all notes from `notes.json`.
3. `POST /notes` — validates `title` and `content`, saves `{ id: Date.now(), title, content }` to `notes.json`, and returns `201`.
4. `DELETE /notes/:id` — removes the matching note from `notes.json`, or returns `404` if not found.

**Expected Output (`POST /notes` status `201`):**
```json
{
  "id": 1735200000000,
  "title": "Grocery List",
  "content": "Milk, Eggs, Coffee"
}
```

---

### Problem 10 (Lesson 03 — SQLite Database & Testing Endpoints): Tasks API with `better-sqlite3`
Create a SQLite-backed Tasks API using `better-sqlite3`:
1. Open/create `tasks.db` and run `CREATE TABLE IF NOT EXISTS tasks (id INTEGER PRIMARY KEY AUTOINCREMENT, title TEXT NOT NULL, completed INTEGER DEFAULT 0)`.
2. `GET /tasks` — queries all rows using `.prepare(...).all()`.
3. `POST /tasks` — inserts a new task using a parameterized `.prepare("INSERT INTO tasks (title) VALUES (?)").run(title)` and returns `201` with the inserted row.
4. `PATCH /tasks/:id` — toggles or updates `completed` (`0` or `1`) and returns `404` if no row was changed (`info.changes === 0`).

**Expected Output (`POST /tasks` status `201`):**
```json
{
  "id": 1,
  "title": "Learn SQLite",
  "completed": 0
}
```
