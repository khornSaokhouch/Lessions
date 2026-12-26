# Intermediate 02: Middleware & Error Handling

## 1. What is Middleware?

Middleware functions run **between** receiving a request and sending the final response (for logging, checking auth, parsing JSON, or CORS).

```js
// Custom Logger Middleware
app.use((req, res, next) => {
  console.log(`[${new Date().toISOString()}] ${req.method} ${req.url}`);
  next(); // Pass control to the next route/middleware
});
```

---

## 2. Centralized Error Handling

Put error-handling middleware **last** (with 4 parameters: `err, req, res, next`):

```js
app.get("/boom", (req, res, next) => {
  next(new Error("Something went wrong!"));
});

app.use((err, req, res, next) => {
  console.error(err.message);
  res.status(500).json({ error: err.message || "Internal Server Error" });
});
```

## Mini Exercise
Install `cors` (`npm install cors`) and enable it with `app.use(cors())` so a Next.js frontend can call your Node.js API.
