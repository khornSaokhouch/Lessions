# Lesson 3: Web Servers & Express.js

A **web server** listens for requests (like `GET /hello` or `POST /tasks`) and sends back responses (usually **JSON**).

The most popular and beginner-friendly library for building Node.js servers is **Express.js**.

---

## 1. Install Express

Inside your project folder, run:
```bash
npm install express
```

---

## 2. Your First Express Server (`server.js`)

```js
import express from "express";

const app = express();
const PORT = 4000;

// Allow Express to read JSON in request bodies
app.use(express.json());

// GET http://localhost:4000/
app.get("/", (req, res) => {
  res.json({ message: "Welcome to my Node.js API!" });
});

// GET http://localhost:4000/hello/Alex
app.get("/hello/:name", (req, res) => {
  const { name } = req.params;
  res.json({ greeting: `Hello, ${name}!` });
});

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});
```

Start the server:
```bash
node server.js
```
Open `http://localhost:4000` and `http://localhost:4000/hello/Alex` in your browser!

---

## 3. Handling `POST` Requests

When a client sends data to your server (e.g., creating a user or note), it uses `POST`:

```js
app.post("/echo", (req, res) => {
  const data = req.body; // Data sent by the client
  res.status(201).json({
    received: data,
  });
});
```

---

## Mini Exercise

1. Add a `GET /status` route that returns `{ status: "ok", time: new Date().toISOString() }`.
2. Restart `node server.js` and visit `http://localhost:4000/status`.
