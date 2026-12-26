# កិច្ចការផ្ទះ Node.js (១០ លំហាត់)

អនុវត្តមេរៀនទាំង **១០** ក្នុងវគ្គសិក្សានេះ ដោយធ្វើលំហាត់ទាំង ១០ ខាងក្រោម។ លំហាត់នីមួយៗមានតម្រូវការ និងលទ្ធផលរំពឹងទុកច្បាស់លាស់។

> ផ្ទៀងផ្ទាត់ចម្លើយរបស់អ្នកជាមួយ [ANSWERS.md](./ANSWERS.md) ពេលអ្នកធ្វើរួច។

---

## កម្រិតដំបូង (៤ លំហាត់)

### លំហាត់ទី ១ (មេរៀន ០១ — តើ Node.js ជាអ្វី): កម្មវិធីបង្ហាញព័ត៌មានប្រព័ន្ធ
បង្កើតឯកសារ `hello-node.js` ដែល៖
1. បោះពុម្ពឈ្មោះរបស់អ្នក និងកាលបរិច្ឆេទថ្ងៃនេះដោយប្រើ `new Date().toDateString()`។
2. បោះពុម្ពកំណែ Node.js (`process.version`) និងប្រព័ន្ធប្រតិបត្តិការ (`process.platform`)។
3. គណនា និងបោះពុម្ពតម្លៃសរុបនៃទំនិញ ៣ មុខ តម្លៃ `$4.50` ក្នុងមួយមុខ បូកពន្ធ 10%។

**លទ្ធផលរំពឹងទុក (ឧទាហរណ៍):**
```text
Hello, Dara! Today is Sat Dec 26 2026
Node.js version: v20.11.0 | Platform: darwin
Total with 10% tax: $14.85
```

---

### លំហាត់ទី ២ (មេរៀន ០២ — Modules & File System `fs`): ម៉ូឌុលគណនា និងឯកសារ Log
1. បង្កើត ES module ឈ្មោះ `math.js` ដែល export អនុគមន៍ `add(a, b)` និង `multiply(a, b)`។
2. បង្កើត `app.js` ដែល import `add` និង `multiply` ពី `./math.js` (កំណត់ `"type": "module"` ក្នុង `package.json`)។
3. គណនា `add(12, 8)` និង `multiply(6, 7)` រួចសរសេរចូលឯកសារ `results.txt` ដោយប្រើ `fs/promises` (`writeFile`)។
4. អាន `results.txt` មកវិញដោយប្រើ `readFile` ហើយបង្ហាញលើ console។

**លទ្ធផលរំពឹងទុក:**
```text
12 + 8 = 20
6 * 7 = 42
```

---

### លំហាត់ទី ៣ (មេរៀន ០៣ — Async / Await & Callbacks): កិច្ចការ Async តាមលំដាប់
សរសេរអនុគមន៍ `async` ឈ្មោះ `runTasks()` ក្នុង `tasks.js` ដែល៖
1. ប្រើ helper `delay(ms, message)` ដែលត្រឡប់ `Promise` ជាមួយ `message` បន្ទាប់ពី `ms` មិល្លីវិនាទី។
2. `await` ៣ ជំហានតាមលំដាប់៖
   - បន្ទាប់ពី 500 ms: `"Step 1: Connected to server"`
   - បន្ទាប់ពី 500 ms: `"Step 2: Fetched user profile"`
   - បន្ទាប់ពី 500 ms: `"Step 3: Done!"`
3. ប្រើ `try / catch` ដើម្បីចាប់កំហុសប្រសិនបើ Promise បរាជ័យ។

**លទ្ធផលរំពឹងទុក:**
```text
Step 1: Connected to server
Step 2: Fetched user profile
Step 3: Done!
```

---

### លំហាត់ទី ៤ (មេរៀន ០៤ — Path, OS & CLI Arguments): កម្មវិធីរាប់ពាក្យតាម CLI
បង្កើត CLI script `word-count.js` ដោយប្រើ `process.argv`, `path`, និង `fs/promises` ដែល៖
1. ទទួលឈ្មោះឯកសារពី CLI argument (ឧ. `node word-count.js sample.txt`)។
2. បើមិនមានឈ្មោះឯកសារ បោះពុម្ព `"Usage: node word-count.js <filename>"` ហើយបញ្ឈប់ដោយ code `1`។
3. បង្កើត path ពេញដោយ `path.resolve(process.cwd(), filename)` អានឯកសារ រួចបង្ហាញចំនួនបន្ទាត់ ចំនួនពាក្យ និង home directory (`os.homedir()`)។

**លទ្ធផលរំពឹងទុក:**
```text
File: /path/to/sample.txt
Lines: 4 | Words: 23
Home Dir: /Users/student
```

---

## កម្រិតមធ្យម (៣ លំហាត់)

### លំហាត់ទី ៥ (មេរៀន ០១ — Express.js): Books Mini API
បង្កើត Express server លើ port `3000` ជាមួយ array នៃសៀវភៅ (`{ id, title, author }`)៖
1. `GET /books` — ត្រឡប់សៀវភៅទាំងអស់ជា JSON។
2. `GET /books/:id` — ត្រឡប់សៀវភៅតាម `id` ឬ `404` `{ "error": "Book not found" }`។
3. `POST /books` — ទទួល `{ title, author }` បង្កើត `id` ថ្មី រួចត្រឡប់ `201` ជាមួយសៀវភៅថ្មី។

**លទ្ធផលរំពឹងទុក (`POST /books`):**
```json
{
  "id": 3,
  "title": "Clean Code",
  "author": "Robert C. Martin"
}
```

---

### លំហាត់ទី ៦ (មេរៀន ០២ — Middleware & Error Handling): Request Logger & Error Handler
បន្ថែមលើ Express app៖
1. Logger middleware ដែលបោះពុម្ព `[METHOD] /path - TIMESTAMP` រាល់ request។
2. Route `GET /divide?a=10&b=2` ដែលត្រឡប់ `{ "result": 5 }`។ បើ `b` ជា `0` ឬមិនមែនលេខ បញ្ជូន `Error` ទៅ `next(err)` ជាមួយ `err.status = 400`។
3. Error-handling middleware `(err, req, res, next)` ដែលត្រឡប់ `{ "error": err.message }` ជាមួយ `err.status || 500`។

**លទ្ធផលរំពឹងទុក (`GET /divide?a=10&b=0`, status `400`):**
```json
{
  "error": "Cannot divide by zero"
}
```

---

### លំហាត់ទី ៧ (មេរៀន ០៣ — `express.Router()` & Input Validation): Users Router
រៀបចំ Express app ដោយប្រើ `express.Router()`៖
1. បង្កើត `routes/users.js` មាន `GET /` និង `POST /` រួចភ្ជាប់នៅ `/api/users` ក្នុង `server.js`។
2. ក្នុង `POST /api/users` ពិនិត្យថា `name` (string មិនទទេ) និង `email` (string មាន `@`) ត្រឹមត្រូវ។
3. ត្រឡប់ `400` `{ "error": "..." }` បើទិន្នន័យមិនត្រឹមត្រូវ ឬ `201` បើជោគជ័យ។

**លទ្ធផលរំពឹងទុក (`POST /api/users` ពេល email មិនត្រឹមត្រូវ, status `400`):**
```json
{
  "error": "Valid email is required"
}
```

---

## កម្រិតខ្ពស់ (៣ លំហាត់)

### លំហាត់ទី ៨ (មេរៀន ០១ — `.env` & JWT Auth): Route ការពារដោយ JWT
ប្រើ `dotenv` និង `jsonwebtoken`៖
1. ទាញ `PORT` និង `JWT_SECRET` ពី `.env` (មានតម្លៃលំនាំដើមបើគ្មាន `.env`)។
2. `POST /login` — ទទួល `{ username }` បង្កើត JWT មានសុពលភាព `1h` ហើយត្រឡប់ `{ token }`។
3. `GET /profile` — ប្រើ middleware `authenticateToken` ដើម្បីផ្ទៀងផ្ទាត់ `Authorization: Bearer <token>` ហើយត្រឡប់ `{ message: "Welcome!", user }` ឬ `401`/`403` បើគ្មាន/ខុស token។

**លទ្ធផលរំពឹងទុក (`GET /profile` ជាមួយ token ត្រឹមត្រូវ):**
```json
{
  "message": "Welcome!",
  "user": { "username": "sokha", "iat": 1700000000, "exp": 1700003600 }
}
```

---

### លំហាត់ទី ៩ (មេរៀន ០២ — គម្រោងចុងក្រោយ: Notes API): Notes API រក្សាទុកក្នុង File
បង្កើត Notes API ដែលរក្សាទុកទិន្នន័យក្នុង `notes.json` ដោយប្រើ `fs/promises`៖
1. អនុគមន៍ `readNotes()` (ត្រឡប់ `[]` បើមិនទាន់មាន `notes.json`) និង `writeNotes(notes)`។
2. `GET /notes` — ត្រឡប់ notes ទាំងអស់ពី `notes.json`។
3. `POST /notes` — ផ្ទៀងផ្ទាត់ `title` និង `content` រក្សាទុក `{ id: Date.now(), title, content }` ហើយត្រឡប់ `201`។
4. `DELETE /notes/:id` — លុប note តាម `id` ឬត្រឡប់ `404` បើរកមិនឃើញ។

**លទ្ធផលរំពឹងទុក (`POST /notes` status `201`):**
```json
{
  "id": 1735200000000,
  "title": "Grocery List",
  "content": "Milk, Eggs, Coffee"
}
```

---

### លំហាត់ទី ១០ (មេរៀន ០៣ — SQLite & Testing): Tasks API ជាមួយ `better-sqlite3`
បង្កើត Tasks API ដោយប្រើ `better-sqlite3`៖
1. បើក `tasks.db` និងបង្កើតតារាង `tasks (id INTEGER PRIMARY KEY AUTOINCREMENT, title TEXT NOT NULL, completed INTEGER DEFAULT 0)`។
2. `GET /tasks` — ទាញទិន្នន័យទាំងអស់ដោយ `.prepare(...).all()`។
3. `POST /tasks` — បញ្ចូល task ថ្មីដោយ `.prepare("INSERT INTO tasks (title) VALUES (?)").run(title)` ហើយត្រឡប់ `201`។
4. `PATCH /tasks/:id` — កែប្រែ `completed` (`0` ឬ `1`) ហើយត្រឡប់ `404` បើ `info.changes === 0`។

**លទ្ធផលរំពឹងទុក (`POST /tasks` status `201`):**
```json
{
  "id": 1,
  "title": "Learn SQLite",
  "completed": 0
}
```
