# Intermediate 03: `express.Router()` & Input Validation

## In Simple Words

When your API only has 2 or 3 routes, putting everything inside `server.js` feels fine. But once your app grows to have routes for users, notes, comments, and auth, a single `server.js` file quickly becomes a 500-line mess!

**`express.Router()`** lets you create mini, modular route files—one for `/users`, one for `/notes`, and so on—and then plug them into `server.js` like LEGO bricks.

At the same time, **Input Validation** is like a bouncer at the door: never trust data sent by a client. Before saving anything to a file or database, check that required fields exist, have the right types, and aren't empty. If something is wrong, reject it immediately with a clear `400 Bad Request` message.

---

## Example 1: Splitting Routes with `express.Router()`

Create a dedicated `routes/users.js` file for all user-related endpoints, then mount it in `server.js` at `/users`.

```js
// routes/users.js
import { Router } from "express";

const router = Router();
const users = [
  { id: 1, name: "Alex", email: "alex@example.com" },
];

// Matches GET /users
router.get("/", (req, res) => {
  res.json(users);
});

// Matches GET /users/:id
router.get("/:id", (req, res) => {
  const id = Number(req.params.id);
  const user = users.find((u) => u.id === id);
  if (!user) {
    return res.status(404).json({ error: "User not found" });
  }
  res.json(user);
});

export default router;
```

Now connect it in `server.js`:

```js
// server.js
import express from "express";
import usersRouter from "./routes/users.js";

const app = express();
app.use(express.json());

// Any request starting with /users is forwarded to usersRouter
app.use("/users", usersRouter);

app.listen(4000, () => console.log("Server running on http://localhost:4000"));
```

---

## Example 2: Clean Input Validation Helper

Instead of cluttering your route with giant `if` blocks, write a small validation function (or middleware) that checks the incoming `req.body` and returns clear, helpful error messages.

```js
// Inside routes/users.js
function validateNewUser(req, res, next) {
  const { name, email } = req.body;
  const errors = [];

  if (typeof name !== "string" || name.trim().length < 2) {
    errors.push("name must be at least 2 characters");
  }

  if (typeof email !== "string" || !email.includes("@")) {
    errors.push("email must be a valid email address");
  }

  if (errors.length > 0) {
    return res.status(400).json({ error: "Validation failed", details: errors });
  }

  // Sanitize values before passing them to the route
  req.body.name = name.trim();
  req.body.email = email.trim().toLowerCase();
  next();
}

// Use the validation middleware right before the POST handler
router.post("/", validateNewUser, (req, res) => {
  const newUser = {
    id: Date.now(),
    name: req.body.name,
    email: req.body.email,
  };
  users.push(newUser);
  res.status(201).json(newUser);
});
```

---

## Key Concepts Quick Reference

| Concept | Purpose | Example |
| :--- | :--- | :--- |
| **`Router()`** | Creates a modular, mountable route handler | `const router = Router()` |
| **`app.use("/prefix", router)`** | Mounts a router under a base URL path | `app.use("/users", usersRouter)` |
| **`400 Bad Request`** | Status code when the client sends invalid data | `res.status(400).json({ error })` |
| **`404 Not Found`** | Status code when an item ID doesn't exist | `res.status(404).json({ error })` |
| **Sanitization** | Cleaning user input (e.g., `.trim()`, `.toLowerCase()`) | `name.trim()` |

---

## Common Mistakes / Tips

> **Tip:** Inside `routes/users.js`, define routes relative to `"/"` (like `router.get("/")` and `router.get("/:id")`), **not** `"/users"`. Because `server.js` already mounts it at `"/users"`, writing `router.get("/users")` would accidentally create `/users/users`!

- **Using `req.body.email.includes("@")` without checking if `email` exists:** If the client forgets to send `email`, `req.body.email` is `undefined` and calling `.includes()` throws a `TypeError`! Always check `typeof email === "string"` or use optional chaining (`email?.includes("@")`).
- **Forgetting `return` on validation errors:** If you write `res.status(400).json(...)` without `return`, the rest of the route still executes and saves the bad data anyway.
- **Not trimming whitespace:** A user sending `{ "name": "   " }` passes a naive `if (!name)` check. Always check `name.trim().length > 0`.

---

## Mini Exercise

1. Create a `routes/tasks.js` file using `express.Router()` with an in-memory array `const tasks = []`.
2. Implement `GET /` (returns all tasks) and `POST /` (creates a new task with `{ id, title, done: false }`).
3. Add a `validateTask` middleware that rejects requests with `400` if `title` is missing, not a string, or shorter than 3 characters after `.trim()`.
4. Mount `tasksRouter` at `/tasks` in `server.js` and test both valid and invalid `POST /tasks` requests with `curl`.
