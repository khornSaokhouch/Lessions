# Intermediate 02: Middleware & Error Handling

## In Simple Words

Imagine going through airport security before boarding a plane. Before you reach your seat (the **route handler**), you pass through checkpoints: ticket check, ID check, and bag scan.

In Express, **Middleware** works the exact same way! A middleware function sits **between** the incoming request and your final route handler. Each middleware receives `(req, res, next)`:
- It can inspect or modify `req` and `res` (for example, logging the request or checking a user's login token).
- It calls `next()` to pass control to the next checkpoint—or sends a response early to stop the request right there.

**Error-handling middleware** is a special safety-net checkpoint placed at the **very end** of your app. Whenever any route fails and passes an error to `next(err)`, Express skips straight to that safety net and sends a clean JSON error instead of crashing or leaking messy stack traces.

---

## Example 1: Custom Logger Middleware

A logger middleware runs on every request, prints the HTTP method and URL, and calls `next()` so the request continues to the matching route.

```js
// middleware-demo.js
import express from "express";

const app = express();

// Runs for EVERY incoming request
app.use((req, res, next) => {
  const timestamp = new Date().toISOString();
  console.log(`[${timestamp}] ${req.method} ${req.url}`);
  next(); // Without next(), the request hangs forever!
});

app.get("/", (req, res) => {
  res.json({ message: "Logged and handled!" });
});

app.listen(4000, () => console.log("Running on http://localhost:4000"));
```

---

## Example 2: Route-Specific Middleware (Auth Guard)

You don't have to run every middleware on every route. You can attach a middleware function to **only** the routes that need it.

```js
// route-middleware.js
import express from "express";

const app = express();

// Reusable middleware that checks for a secret header
function checkApiKey(req, res, next) {
  const apiKey = req.headers["x-api-key"];
  if (apiKey !== "secret-123") {
    // Stop here and respond—do NOT call next()
    return res.status(401).json({ error: "Invalid or missing API key" });
  }
  next(); // Key is valid, proceed to the route!
}

app.get("/public", (req, res) => {
  res.json({ message: "Anyone can see this." });
});

// checkApiKey runs ONLY before /secret
app.get("/secret", checkApiKey, (req, res) => {
  res.json({ message: "Welcome to the VIP area!" });
});

app.listen(4000);
```

---

## Example 3: Centralized Error-Handling Middleware

Express recognizes an error handler because it has **4 parameters**: `(err, req, res, next)`. Always register it **after** all your routes.

```js
// error-handling.js
import express from "express";

const app = express();

app.get("/divide", (req, res, next) => {
  try {
    const a = Number(req.query.a);
    const b = Number(req.query.b);
    if (b === 0) {
      const err = new Error("Cannot divide by zero");
      err.status = 400;
      throw err;
    }
    res.json({ result: a / b });
  } catch (err) {
    // Forward the error to Express's centralized error handler
    next(err);
  }
});

// 404 handler (runs if no route above matched)
app.use((req, res) => {
  res.status(404).json({ error: `Route ${req.method} ${req.url} not found` });
});

// Centralized Error Handler — MUST be last and have 4 parameters
app.use((err, req, res, next) => {
  console.error("Error:", err.message);
  const status = err.status || 500;
  res.status(status).json({ error: err.message || "Internal Server Error" });
});

app.listen(4000);
```

---

## Key Concepts Quick Reference

| Concept | Signature / Placement | Purpose |
| :--- | :--- | :--- |
| **Global Middleware** | `app.use((req, res, next) => ...)` | Runs on all requests (logging, `express.json()`, `cors()`) |
| **Route Middleware** | `app.get("/path", guard, handler)` | Protects or prepares a specific route |
| **`next()`** | Called inside middleware | Moves to the next middleware or route |
| **`next(err)`** | Called with an `Error` object | Skips normal routes and jumps to the error handler |
| **Error Handler** | `app.use((err, req, res, next) => ...)` | Placed **last**; formats all errors into clean JSON |

---

## Common Mistakes / Tips

> **Tip:** Order matters! Express runs middleware and routes from **top to bottom**. Put `express.json()` and loggers at the top, your routes in the middle, a 404 handler after the routes, and your 4-argument error handler at the very bottom.

- **Forgetting `next()`:** If a middleware neither sends a response (`res.json(...)`) nor calls `next()`, the client's browser or `curl` will hang until it times out.
- **Calling `next()` after sending a response:** If you send `res.status(401).json(...)` and *also* call `next()`, Express will crash with `ERR_HTTP_HEADERS_SENT`. Always `return` when stopping early.
- **Missing the 4th parameter in the error handler:** If you write `(err, req, res)` without `next`, Express treats it as normal middleware instead of an error handler!

---

## Mini Exercise

1. Install the `cors` package (`npm install cors`) so frontend apps (like Next.js or React) can call your API.
2. Create `app.js` and register `cors()` and `express.json()` at the top.
3. Add a custom middleware that measures how long each request takes using `Date.now()` and logs `METHOD URL - Xms` when the response finishes (`res.on("finish", ...)`).
4. Add a `GET /boom` route that calls `next(new Error("Test explosion!"))` and a 4-parameter error handler at the bottom that returns status `500` with `{ error: err.message }`.
