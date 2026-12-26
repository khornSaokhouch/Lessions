# កម្រិតមធ្យម ០១: Web Server និង Express.js

## 1. ដំឡើង Express

```bash
npm install express
```

## 2. បង្កើត `server.js`

```js
import express from "express";

const app = express();
const PORT = 4000;

app.use(express.json());

app.get("/", (req, res) => {
  res.json({ message: "សូមស្វាគមន៍មកកាន់ Node.js API របស់ខ្ញុំ!" });
});

app.get("/hello/:name", (req, res) => {
  res.json({ greeting: `សួស្តី ${req.params.name}!` });
});

app.post("/echo", (req, res) => {
  res.status(201).json({ received: req.body });
});

app.listen(PORT, () => {
  console.log(`Server កំពុងដំណើរការនៅ http://localhost:${PORT}`);
});
```

## លំហាត់អនុវត្ត
បន្ថែម Route `GET /status` ដែលត្រឡប់ `{ status: "ok", time: new Date().toISOString() }`។
