# Intermediate 01: Web Servers & Express.js

## 1. Install Express

```bash
npm install express
```

## 2. Create `server.js`

```js
import express from "express";

const app = express();
const PORT = 4000;

app.use(express.json());

app.get("/", (req, res) => {
  res.json({ message: "Welcome to my Node.js API!" });
});

app.get("/hello/:name", (req, res) => {
  res.json({ greeting: `Hello, ${req.params.name}!` });
});

app.post("/echo", (req, res) => {
  res.status(201).json({ received: req.body });
});

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});
```

## Mini Exercise
Add a `GET /status` route returning `{ status: "ok", time: new Date().toISOString() }`.
