# កម្រិតខ្ពស់ ០៣: SQLite Database និងការតេស្ត API

## 1. ការប្រើ SQLite ជាមួយ `better-sqlite3`
```bash
npm install better-sqlite3
```
```js
import Database from "better-sqlite3";

const db = new Database("app.db");
db.exec("CREATE TABLE IF NOT EXISTS notes (id INTEGER PRIMARY KEY, title TEXT)");

// បញ្ចូលទិន្នន័យ
db.prepare("INSERT INTO notes (title) VALUES (?)").run("រៀន SQLite");

// ទាញទិន្នន័យ
const notes = db.prepare("SELECT * FROM notes").all();
console.log(notes);
```

## 2. ការតេស្ត API
ប្រើ `curl` ឬ Postman/Thunder Client ដើម្បីតេស្ត `GET`, `POST`, `PATCH`, `DELETE` និង status codes (`200`, `201`, `400`, `404`)។
