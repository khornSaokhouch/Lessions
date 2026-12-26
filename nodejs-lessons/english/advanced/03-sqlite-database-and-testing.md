# Advanced 03: SQLite Database & Testing Endpoints

## 1. Using SQLite with `better-sqlite3`
```bash
npm install better-sqlite3
```
```js
import Database from "better-sqlite3";

const db = new Database("app.db");
db.exec("CREATE TABLE IF NOT EXISTS notes (id INTEGER PRIMARY KEY, title TEXT)");

// Insert
db.prepare("INSERT INTO notes (title) VALUES (?)").run("Learn SQLite");

// Query
const notes = db.prepare("SELECT * FROM notes").all();
console.log(notes);
```

## 2. Testing Your API
Use `curl` or Postman/Thunder Client to test `GET`, `POST`, `PATCH`, and `DELETE` status codes (`200`, `201`, `400`, `404`).
