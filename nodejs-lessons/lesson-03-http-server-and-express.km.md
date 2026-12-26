# មេរៀនទី ៣: Web Server និង Express.js

**Web server** ចាំទទួលសំណើ (ដូចជា `GET /hello` ឬ `POST /tasks`) ហើយផ្ញើចម្លើយត្រឡប់ទៅវិញ (ជាទូទៅជា **JSON**)។

Library ដែលពេញនិយម និងងាយស្រួលបំផុតសម្រាប់បង្កើត Node.js Server គឺ **Express.js**។

---

## 1. ដំឡើង Express

នៅក្នុង Folder គម្រោងរបស់អ្នក សូមវាយ៖
```bash
npm install express
```

---

## 2. Express Server ដំបូងរបស់អ្នក (`server.js`)

```js
import express from "express";

const app = express();
const PORT = 4000;

// អនុញ្ញាតឱ្យ Express អាន JSON ពី request body
app.use(express.json());

// GET http://localhost:4000/
app.get("/", (req, res) => {
  res.json({ message: "សូមស្វាគមន៍មកកាន់ Node.js API របស់ខ្ញុំ!" });
});

// GET http://localhost:4000/hello/Alex
app.get("/hello/:name", (req, res) => {
  const { name } = req.params;
  res.json({ greeting: `សួស្តី ${name}!` });
});

app.listen(PORT, () => {
  console.log(`Server កំពុងដំណើរការនៅ http://localhost:${PORT}`);
});
```

បើកដំណើរការ Server៖
```bash
node server.js
```
បើក `http://localhost:4000` និង `http://localhost:4000/hello/Alex` ក្នុង Browser!

---

## 3. ការទទួលសំណើ `POST`

ពេល Client ផ្ញើទិន្នន័យមក Server (ឧទាហរណ៍ បង្កើតអ្នកប្រើ ឬកំណត់ត្រាថ្មី) វាប្រើ `POST`៖

```js
app.post("/echo", (req, res) => {
  const data = req.body; // ទិន្នន័យដែល Client បានផ្ញើមក
  res.status(201).json({
    received: data,
  });
});
```

---

## លំហាត់អនុវត្ត (Mini Exercise)

1. បន្ថែម Route `GET /status` ដែលត្រឡប់ `{ status: "ok", time: new Date().toISOString() }`។
2. បិទហើយបើក `node server.js` ម្តងទៀត រួចចូលមើល `http://localhost:4000/status`។
