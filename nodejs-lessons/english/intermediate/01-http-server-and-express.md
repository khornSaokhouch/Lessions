# Intermediate 01: Web Servers & Express.js

## In Simple Words

When you open a website or use a mobile app, your device sends a **request** across the internet to a **web server**, and the server sends back a **response** (like HTML or JSON data).

Think of a web server like a restaurant kitchen:
- **Client (Browser / App):** The customer ordering food.
- **HTTP Request (`GET`, `POST`, `DELETE`):** The order slip sent to the kitchen.
- **Route (`/users`, `/notes`):** Which station in the kitchen handles the order.
- **HTTP Response (`200 OK`, `404 Not Found`):** The finished dish (or a polite note saying "we're out of that").

Node.js has a built-in `http` module, but writing everything with it from scratch is repetitive. **Express.js** is a lightweight, super-popular framework that makes creating routes, reading JSON, and sending responses effortless.

---

## Step 1: Install Express

In your project folder (with `"type": "module"` in `package.json`), install Express:

```bash
npm install express
```

---

## Example 1: Your First Express Server (`GET` Routes)

A `GET` route is used when the client wants to **read** data without changing anything on the server.

```js
// server.js
import express from "express";

const app = express();
const PORT = 4000;

// Route 1: Home route (http://localhost:4000/)
app.get("/", (req, res) => {
  res.json({ message: "Welcome to my Node.js API!" });
});

// Route 2: Dynamic route parameter (:name)
// Visiting /hello/Alex sets req.params.name to "Alex"
app.get("/hello/:name", (req, res) => {
  const { name } = req.params;
  res.json({ greeting: `Hello, ${name}!` });
});

// Route 3: Query string parameters (?role=admin)
// Visiting /search?topic=nodejs sets req.query.topic to "nodejs"
app.get("/search", (req, res) => {
  const topic = req.query.topic || "everything";
  res.json({ searchingFor: topic });
});

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});
```

---

## Example 2: Receiving JSON Data with `POST`

When a client wants to **create** something (like a new user or note), it sends a `POST` request with a JSON body. Express needs `app.use(express.json())` to automatically parse that incoming JSON into `req.body`.

```js
// post-example.js
import express from "express";

const app = express();
const PORT = 4000;

// IMPORTANT: Parses incoming JSON request bodies into req.body
app.use(express.json());

app.post("/echo", (req, res) => {
  // 201 Created is the standard status code when creating a new resource
  res.status(201).json({
    receivedAt: new Date().toISOString(),
    data: req.body,
  });
});

app.listen(PORT, () => {
  console.log(`Server listening on http://localhost:${PORT}`);
});
```

Test it in another terminal with `curl`:

```bash
curl -X POST http://localhost:4000/echo \
  -H "Content-Type: application/json" \
  -d '{"title":"Hello Express"}'
```

---

## Key Concepts Quick Reference

| Concept | What It Means | Example |
| :--- | :--- | :--- |
| **`express()`** | Creates your Express application instance | `const app = express()` |
| **`app.use(express.json())`** | Middleware that parses JSON request bodies | `req.body` |
| **`req.params`** | Values from URL path placeholders (`:id`) | `/users/:id` → `req.params.id` |
| **`req.query`** | Values from URL query strings (`?page=2`) | `/users?page=2` → `req.query.page` |
| **`res.status(code).json(obj)`** | Sets HTTP status code and sends JSON response | `res.status(201).json({ ok: true })` |
| **`app.listen(PORT)`** | Starts the server on a specific port | `app.listen(4000)` |

---

## Common Mistakes / Tips

> **Tip:** Always put `app.use(express.json())` at the top of your `server.js` **before** your routes. Otherwise, `req.body` will be `undefined` inside your `POST` handlers!

- **Sending two responses in one route:** Calling `res.json(...)` and then `res.send(...)` in the same handler causes `Error [ERR_HTTP_HEADERS_SENT]`. Use `return res.status(400).json(...)` when exiting early.
- **Forgetting to restart the server:** After editing `server.js`, stop the server (`Ctrl + C`) and re-run it—or use Node's built-in watch mode: `node --watch server.js`.
- **Port already in use (`EADDRINUSE`):** Another server is already running on port `4000`. Either stop the old process or pick a different port.

---

## Mini Exercise

1. Create a `server.js` file with Express listening on port `4000`.
2. Add `app.use(express.json())` near the top.
3. Add a `GET /status` route that returns `{ status: "ok", uptime: process.uptime(), time: new Date().toISOString() }`.
4. Add a `POST /greet` route that reads `{ name }` from `req.body` and responds with status `201` and `{ message: "Hello, <name>!" }`.
5. Start the server with `node --watch server.js` and test `/status` in your browser and `/greet` with `curl`.
