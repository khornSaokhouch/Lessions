# កម្រិតខ្ពស់ ០៣: SQLite Database និងការតេស្ត API

## ពន្យល់ឱ្យងាយយល់

ការរក្សាទុកទិន្នន័យក្នុងឯកសារ `notes.json` ងាយស្រួលសម្រាប់ការចាប់ផ្តើម ប៉ុន្តែនៅពេលទិន្នន័យកើនឡើងដល់រាប់ពាន់ជួរ ឬមានអ្នកប្រើប្រាស់ច្រើនហៅ API ព្រមគ្នា ឯកសារ JSON អាចយឺត ឬខូចទិន្នន័យ។ ដូច្នេះយើងត្រូវការ **Database**!

**SQLite** គឺជា Database ដ៏អស្ចារ្យសម្រាប់ Node.js ព្រោះ៖
- វា **មិនចាំបាច់ដំឡើង Server ផ្សេង** ដូច MySQL ឬ PostgreSQL ទេ។
- ទិន្នន័យទាំងអស់ត្រូវបានរក្សាទុកនៅក្នុង **ឯកសារតែមួយ** (ឧទាហរណ៍ `app.db`) នៅក្នុងថតគម្រោងរបស់អ្នក។
- វាលឿនខ្លាំង និងគាំទ្រភាសា **SQL** ស្តង់ដារ។

នៅក្នុងមេរៀននេះ យើងប្រើ Library `better-sqlite3` ដែលងាយស្រួល និងលឿនបំផុតក្នុង Node.js រួមជាមួយវិធី **តេស្ត API** ដោយស្វ័យប្រវត្តិ (ប្រើ Built-in `node:test` និង `assert`)។

---

## ឧទាហរណ៍កូដជាជំហានៗ

### ឧទាហរណ៍ទី ១: ភ្ជាប់ SQLite និងបង្កើតតារាង (`db.js`)

ដំឡើង `better-sqlite3`៖

```bash
npm install better-sqlite3
```

បង្កើតឯកសារ `db.js` ដើម្បីបង្កើត Database និងតារាង `notes`៖

```js
// db.js
import Database from "better-sqlite3";

// បង្កើត ឬបើកឯកសារ Database ឈ្មោះ app.db
const db = new Database("app.db");

// បង្កើតតារាង notes បើមិនទាន់មាន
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

### ឧទាហរណ៍ទី ២: ប្រើ SQLite Queries (`INSERT`, `SELECT`, `DELETE`) ដោយសុវត្ថិភាព

ជាមួយ `better-sqlite3` យើងប្រើ **Prepared Statements** (`?` placeholder) ដើម្បីការពារពីការវាយប្រហារ **SQL Injection**៖

```js
// db-demo.js
import db from "./db.js";

// ១. បញ្ចូលទិន្នន័យថ្មី (INSERT)
const insertStmt = db.prepare("INSERT INTO notes (title, content) VALUES (?, ?)");
const result = insertStmt.run("រៀន SQLite", "SQLite លឿន និងងាយប្រើ!");
console.log("បានបញ្ចូលជួរថ្មី ID:", result.lastInsertRowid);

// ២. ទាញទិន្នន័យទាំងអស់ (SELECT ALL)
const allNotes = db.prepare("SELECT * FROM notes ORDER BY id DESC").all();
console.log("កំណត់ត្រាទាំងអស់:", allNotes);

// ៣. ទាញទិន្នន័យតែ ១ ជួរតាម ID (SELECT ONE)
const oneNote = db.prepare("SELECT * FROM notes WHERE id = ?").get(result.lastInsertRowid);
console.log("កំណត់ត្រា ID ថ្មី:", oneNote);

// ៤. លុបទិន្នន័យ (DELETE)
const delResult = db.prepare("DELETE FROM notes WHERE id = ?").run(result.lastInsertRowid);
console.log("ចំនួនជួរដែលបានលុប:", delResult.changes);
```

### ឧទាហរណ៍ទី ៣: ការតេស្ត API ដោយប្រើ Built-in Test Runner (`node --test`)

ក្រៅពីតេស្តដោយដៃជាមួយ `curl` ឬ Postman អ្នកអាចសរសេរ Automated Test ដោយប្រើ `node:test` និង `node:assert` ដែលមានស្រាប់ក្នុង Node.js (មិនបាច់ដំឡើង Jest ឬ Vitest ទេ)៖

```js
// api.test.js
import test from "node:test";
import assert from "node:assert/strict";

const BASE_URL = "http://localhost:4000";

test("GET /notes ត្រូវត្រឡប់ Status 200 និងជា Array", async () => {
  const res = await fetch(`${BASE_URL}/notes`);
  assert.equal(res.status, 200);

  const data = await res.json();
  assert.ok(Array.isArray(data), "លទ្ធផលត្រូវតែជា Array");
});

test("POST /notes ដោយគ្មាន title ត្រូវត្រឡប់ Status 400", async () => {
  const res = await fetch(`${BASE_URL}/notes`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ content: "គ្មានចំណងជើង" }),
  });
  assert.equal(res.status, 400);
});
```

បើក Server នៅ Terminal មួយ រួចដំណើរការតេស្តនៅ Terminal មួយទៀត៖

```bash
node --test api.test.js
```

---

## សេចក្តីសង្ខេបគោលគំនិតសំខាន់ៗ

| ពាក្យបច្ចេកទេស / Method | អត្ថន័យ និងការប្រើប្រាស់ |
| :--- | :--- |
| **`better-sqlite3`** | Library សម្រាប់ប្រើ SQLite Database ក្នុង Node.js |
| **`db.exec(sql)`** | ដំណើរការពាក្យបញ្ជា SQL ទូទៅ (ដូចជា `CREATE TABLE`) |
| **`db.prepare(sql).run(...)`** | ដំណើរការ `INSERT`, `UPDATE`, ឬ `DELETE` (ត្រឡប់ `changes` និង `lastInsertRowid`) |
| **`db.prepare(sql).all(...)`** | ដំណើរការ `SELECT` ដើម្បីទាញយកទិន្នន័យច្រើនជួរ (Array) |
| **`db.prepare(sql).get(...)`** | ដំណើរការ `SELECT` ដើម្បីទាញយកទិន្នន័យតែ ១ ជួរ (Object ឬ `undefined`) |
| **Parameterized Query (`?`)** | ការដាក់ `?` ជំនួសតម្លៃក្នុង SQL ដើម្បីការពារ SQL Injection |
| **`node --test`** | ឧបករណ៍តេស្តកូដស្រាប់ក្នុង Node.js (v18+) |

---

## កំហុសឆ្គងញឹកញាប់ និងគន្លឹះ (Common Mistakes / Tips)

> **Tip:** កុំភ្លេចបន្ថែម `*.db` ទៅក្នុង `.gitignore` ដើម្បីកុំឱ្យឯកសារ Database ផ្ទាល់ខ្លួនរបស់អ្នកត្រូវបាន Upload ទៅ GitHub។

- **កំហុសទី ១: តភ្ជាប់ String ផ្ទាល់នៅក្នុង SQL Query (SQL Injection)**
  - **កុំសរសេរ** ``db.prepare(`SELECT * FROM notes WHERE title = '${title}'`)`` ព្រោះវាអាចឱ្យ Hacker បញ្ចូលកូដ SQL ខូចមកលុប Database របស់អ្នកបាន! ត្រូវប្រើ `?` ជានិច្ច៖ `db.prepare("SELECT * FROM notes WHERE title = ?").all(title)`។
- **កំហុសទី ២: ប្រើ `await` ជាមួយ `better-sqlite3`**
  - `better-sqlite3` ដំណើរការជា Synchronous (លឿនបំផុតក្នុង C++) ដូច្នេះមិនចាំបាច់ដាក់ `await` នៅមុខ `.run()`, `.get()`, ឬ `.all()` ទេ។
- **កំហុសទី ៣: ភ្លេចបើក Server មុនរត់ `api.test.js`**
  - បើ Test របស់អ្នកហៅ `fetch("http://localhost:4000/notes")` ត្រូវប្រាកដថា Server កំពុងរត់លើ Port `4000` ជាមុនសិន បើមិនដូច្នោះទេវានឹង Error `ECONNREFUSED`។

---

## លំហាត់អនុវត្ត

1. ដំឡើង `better-sqlite3` ហើយបង្កើត `db.js` ដែលបង្កើតតារាង `notes (id, title, content, created_at)` នៅក្នុង `app.db`។
2. កែសម្រួលគម្រោង Notes API ពីមេរៀនមុន ឱ្យប្រើ `db.prepare(...)` របស់ SQLite ជំនួសឱ្យ `notes.json` សម្រាប់ `GET /notes`, `POST /notes`, `PATCH /notes/:id`, និង `DELETE /notes/:id`។
3. បង្កើតឯកសារ `api.test.js` ដោយប្រើ `node:test` និង `node:assert/strict` ដើម្បីតេស្តយ៉ាងតិច ៣ ករណី (`POST /notes` ជោគជ័យ `201`, `POST /notes` គ្មានចំណងជើង `400`, និង `GET /notes` `200`)។
4. បើក Server រួចដំណើរការ `node --test api.test.js` ដើម្បីបញ្ជាក់ថា Tests ទាំងអស់ឆ្លងកាត់ (Pass)។
