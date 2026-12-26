# កម្រិតមធ្យម ០១: Web Server និង Express.js

## ពន្យល់ឱ្យងាយយល់

ស្រមៃថា **Web Server** គឺដូចជា **អ្នករត់តុនៅក្នុងភោជនីយដ្ឋាន**៖
1. ភ្ញៀវ (Browser / Mobile App) ផ្ញើការបញ្ជាទិញ (**HTTP Request**) ដូចជា "សុំបញ្ជីមុខម្ហូប" (`GET /menu`) ឬ "សុំបង្កើតការបញ្ជាទិញថ្មី" (`POST /orders`)។
2. អ្នករត់តុ (Server) ទទួលសំណើ ពិនិត្យមើល និងរៀបចំលទ្ធផល (**HTTP Response**) ផ្ញើត្រឡប់ទៅភ្ញៀវវិញ (ជាទូទៅជាទម្រង់ **JSON** ជាមួយលេខកូដស្ថានភាព ដូចជា `200 OK` ឬ `404 Not Found`)។

Node.js មាន `http` module ស្រាប់សម្រាប់បង្កើត Server ប៉ុន្តែការសរសេរដោយប្រើ `http` សុទ្ធគឺស្មុគស្មាញ និងវែងឆ្ងាយ។ ដូច្នេះអ្នកអភិវឌ្ឍន៍ភាគច្រើនប្រើ **Express.js** ដែលជា Framework ដ៏ពេញនិយម ស្រាល និងងាយស្រួលបំផុតសម្រាប់បង្កើត REST API ក្នុង Node.js។

---

## ឧទាហរណ៍កូដជាជំហានៗ

### ឧទាហរណ៍ទី ១: ដំឡើង Express និងបង្កើត Server ដំបូង

ដំបូង ដំឡើង Express នៅក្នុងថតគម្រោងរបស់អ្នក (ត្រូវប្រាកដថាមាន `package.json` ជាមួយ `"type": "module"`)៖

```bash
npm install express
```

បន្ទាប់មក បង្កើតឯកសារ `server.js`៖

```js
// server.js
import express from "express";

const app = express();
const PORT = 4000;

// បើកឱ្យ Express អាចអានទិន្នន័យ JSON ដែលផ្ញើមកក្នុង req.body បាន
app.use(express.json());

// Route មូលដ្ឋាន (GET /)
app.get("/", (req, res) => {
  res.json({
    message: "សូមស្វាគមន៍មកកាន់ Node.js API របស់ខ្ញុំ!",
    version: "1.0.0",
  });
});

// ចាប់ផ្តើមបើក Server ឱ្យរង់ចាំទទួលសំណើនៅលើ Port 4000
app.listen(PORT, () => {
  console.log(`Server កំពុងដំណើរការនៅ http://localhost:${PORT}`);
});
```

### ឧទាហរណ៍ទី ២: ការប្រើ Route Parameters (`:id`) និង Query Strings (`?search=...`)

នៅពេលបង្កើត API អ្នកត្រូវការទទួលតម្លៃពី URL តាម ២ របៀបសំខាន់ៗ៖
- **`req.params`**: ទទួលតម្លៃដែលជាផ្នែកមួយនៃផ្លូវ URL (ឧ. `/users/42`)។
- **`req.query`**: ទទួលតម្លៃបន្ទាប់ពីសញ្ញា `?` (ឧ. `/products?category=books&limit=10`)។

```js
// Route Parameter: /hello/សុខា -> req.params.name === "សុខា"
app.get("/hello/:name", (req, res) => {
  const { name } = req.params;
  res.json({ greeting: `សួស្តី ${name}!` });
});

// Query String: /search?q=nodejs&page=2
app.get("/search", (req, res) => {
  const keyword = req.query.q || "";
  const page = Number(req.query.page) || 1;

  res.json({
    query: keyword,
    page,
    results: [`លទ្ធផលសម្រាប់ "${keyword}" ទំព័រទី ${page}`],
  });
});
```

### ឧទាហរណ៍ទី ៣: ការទទួលទិន្នន័យពី `POST` Request និងប្រើ HTTP Status Codes

ពេលអ្នកប្រើប្រាស់ផ្ញើទិន្នន័យថ្មីមក Server (ឧ. បង្កើតគណនី ឬបន្ថែមទំនិញ) គេប្រើ Method `POST` ហើយដាក់ទិន្នន័យក្នុង `req.body`៖

```js
const items = [
  { id: 1, name: "កាហ្វេទឹកដោះគោ" },
  { id: 2, name: "តែបៃតង" },
];

// ទាញបញ្ជីទំនិញទាំងអស់
app.get("/items", (req, res) => {
  res.json(items);
});

// បន្ថែមទំនិញថ្មី (POST)
app.post("/items", (req, res) => {
  const { name } = req.body;

  // ពិនិត្យបើអ្នកប្រើប្រាស់មិនបានផ្ញើឈ្មោះមក
  if (!name || !name.trim()) {
    return res.status(400).json({ error: "សូមបញ្ចូលឈ្មោះទំនិញ!" });
  }

  const newItem = {
    id: items.length + 1,
    name: name.trim(),
  };
  items.push(newItem);

  // 201 Created មានន័យថាបង្កើតទិន្នន័យថ្មីបានជោគជ័យ
  res.status(201).json(newItem);
});
```

---

## សេចក្តីសង្ខេបគោលគំនិតសំខាន់ៗ

| គោលគំនិត / HTTP Status | អត្ថន័យ និងការប្រើប្រាស់ |
| :--- | :--- |
| **`app.use(express.json())`** | Middleware សម្រាប់បម្លែង JSON body ដែលផ្ញើមកទៅជា `req.body` |
| **`GET` / `POST` / `PATCH` / `DELETE`** | HTTP Methods សម្រាប់ អាន / បង្កើត / កែប្រែ / លុប ទិន្នន័យ |
| **`req.params` / `req.query` / `req.body`** | កន្លែងទាញទិន្នន័យពី URL path, URL `?key=val`, និង JSON body |
| **`200 OK` / `201 Created`** | សំណើជោគជ័យ (`200`) និងបង្កើតទិន្នន័យថ្មីជោគជ័យ (`201`) |
| **`400 Bad Request` / `404 Not Found`** | ទិន្នន័យផ្ញើមកមិនត្រឹមត្រូវ (`400`) ឬរកមិនឃើញទិន្នន័យ (`404`) |
| **`500 Internal Server Error`** | មានបញ្ហាបច្ចេកទេសនៅខាង Server |

---

## កំហុសឆ្គងញឹកញាប់ និងគន្លឹះ (Common Mistakes / Tips)

> **Tip:** ប្រើ `node --watch server.js` *(មានក្នុង Node.js 18.11+)* ដើម្បីឱ្យ Server ចាប់ផ្តើមដំណើរការឡើងវិញដោយស្វ័យប្រវត្តិរាល់ពេលអ្នកកែប្រែ និង Save កូដ!

- **កំហុសទី ១: `req.body` ចេញ `undefined`**
  - មូលហេតុគឺភ្លេចដាក់ `app.use(express.json())` នៅខាងលើ Routes ឬភ្លេចកំណត់ Header `Content-Type: application/json` ពេលផ្ញើសំណើពី `curl` / Postman។
- **កំហុសទី ២: ភ្លេច `return` ពេលផ្ញើ Error Response**
  - បើអ្នកសរសេរ `res.status(400).json(...)` ដោយគ្មាន `return` កូដខាងក្រោមនឹងនៅតែបន្តរត់ ហើយព្យាយាមផ្ញើ Response ម្តងទៀត ដែលបង្កើត Error `Cannot set headers after they are sent to the client`។
- **កំហុសទី ៣: ភ្លេចបិទ Server ចាស់មុនបើកថ្មី (`EADDRINUSE`)**
  - បើឃើញ Error `EADDRINUSE: address already in use :::4000` មានន័យថាមាន Server កំពុងរត់លើ Port `4000` រួចហើយ។ ចុច `Ctrl + C` ក្នុង Terminal ដើម្បីបិទវាសិន។

---

## លំហាត់អនុវត្ត

1. បង្កើតគម្រោងថ្មី ដំឡើង `express` និងបង្កើត `server.js` ដែលរត់នៅលើ Port `4000`។
2. បន្ថែម Route `GET /status` ដែលត្រឡប់ `{ status: "ok", uptime: process.uptime(), time: new Date().toISOString() }`។
3. បង្កើត Array `books = [{ id: 1, title: "Node.js ងាយយល់" }]` និងបង្កើត Routes៖
   - `GET /books` ដើម្បីបង្ហាញសៀវភៅទាំងអស់។
   - `GET /books/:id` ដើម្បីស្វែងរកសៀវភៅតាម `id` (បើរកមិនឃើញ ត្រឡប់ Status `404`)។
   - `POST /books` ដើម្បីបន្ថែមសៀវភៅថ្មី (ពិនិត្យ `title` បើទទេ ត្រឡប់ Status `400`)។
4. សាកល្បងហៅ Routes ទាំងអស់ដោយប្រើ Browser, Postman ឬ `curl`។
