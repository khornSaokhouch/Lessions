# Advanced 01: Environment Variables (`.env`) & JWT Authentication

## In Simple Words

Two rules apply to almost every real backend app:
1. **Keep secrets out of your code:** Passwords, database URLs, and API keys should never be written directly inside `.js` files (especially if you push code to GitHub). Instead, you store them in a hidden **`.env` file** on your machine and read them via `process.env`.
2. **Remember who is logged in:** HTTP is *stateless*—by default, your server forgets who you are the instant a request finishes. A **JWT (JSON Web Token)** solves this like a **concert wristband**:
   - You show your ID (email & password) at the gate (`/login`).
   - Security checks it and puts a tamper-proof wristband (**JWT**) on your wrist.
   - For the rest of the night, you just show your wristband in the `Authorization` header (`Bearer <token>`) to enter VIP areas without logging in again.

---

## Example 1: Loading Secrets with `.env` (Built into Node.js)

Create a `.env` file in your project root and add `.env` to `.gitignore` so it is never committed to Git.

```env
# .env
PORT=4000
JWT_SECRET=change-this-to-a-long-random-secret-key
```

In Node.js 20.6+, you don't even need an external package to load `.env`—just pass `--env-file=.env`:

```bash
node --env-file=.env server.js
```

```js
// config-check.js
const port = process.env.PORT || 4000;
const jwtSecret = process.env.JWT_SECRET;

if (!jwtSecret) {
  throw new Error("Missing JWT_SECRET! Run with: node --env-file=.env server.js");
}

console.log(`Config loaded! Server will use port ${port}`);
```

---

## Example 2: Signing a JWT on Login (`jsonwebtoken`)

Install the `jsonwebtoken` package:

```bash
npm install jsonwebtoken
```

When a user logs in with valid credentials, create a signed token with `jwt.sign(payload, secret, options)`.

```js
// auth-login.js
import express from "express";
import jwt from "jsonwebtoken";

const app = express();
app.use(express.json());

app.post("/login", (req, res) => {
  const { email, password } = req.body;

  // In a real app, verify the password hash against your database!
  if (email !== "alex@example.com" || password !== "password123") {
    return res.status(401).json({ error: "Invalid email or password" });
  }

  // Create a signed JWT containing non-sensitive user info
  const token = jwt.sign(
    { userId: 1, email },
    process.env.JWT_SECRET,
    { expiresIn: "1d" } // Token expires automatically after 1 day
  );

  res.json({ token });
});
```

---

## Example 3: Protecting Routes with Auth Middleware

Create a `requireAuth` middleware that reads the `Authorization: Bearer <token>` header, verifies the signature with `jwt.verify()`, and attaches the decoded user to `req.user`.

```js
// auth-middleware.js
function requireAuth(req, res, next) {
  const authHeader = req.headers.authorization; // Expected: "Bearer eyJhbG..."
  const token = authHeader?.startsWith("Bearer ")
    ? authHeader.split(" ")[1]
    : null;

  if (!token) {
    return res.status(401).json({ error: "Missing authentication token" });
  }

  try {
    // Verifies signature and expiration; throws an error if tampered or expired
    req.user = jwt.verify(token, process.env.JWT_SECRET);
    next();
  } catch {
    return res.status(401).json({ error: "Invalid or expired token" });
  }
}

// Protected route: only reachable if requireAuth calls next()
app.get("/profile", requireAuth, (req, res) => {
  res.json({ message: "Protected profile data", user: req.user });
});
```

---

## Key Concepts Quick Reference

| Concept | What It Does | Example |
| :--- | :--- | :--- |
| **`.env` file** | Stores secrets and environment config locally | `JWT_SECRET=my-secret` |
| **`--env-file=.env`** | Built-in Node flag (v20.6+) to load `.env` | `node --env-file=.env server.js` |
| **`jwt.sign()`** | Creates a signed token with an expiration | `jwt.sign({ userId: 1 }, secret, { expiresIn: "1d" })` |
| **`jwt.verify()`** | Checks token signature & expiry, returns payload | `jwt.verify(token, secret)` |
| **`Bearer <token>`** | Standard HTTP `Authorization` header format | `Authorization: Bearer eyJ...` |
| **`401 Unauthorized`** | Status code when token is missing or invalid | `res.status(401).json({ error })` |

---

## Common Mistakes / Tips

> **Tip:** Never store passwords, credit card numbers, or private secrets inside a JWT payload! A JWT is **signed** (tamper-proof), not encrypted—anyone can decode the middle part of a JWT and read its contents.

- **Committing `.env` to Git:** Always add `.env` to your `.gitignore` file immediately, and commit a safe `.env.example` (with placeholder values) instead.
- **`process.env.JWT_SECRET` is `undefined`:** If you forget `--env-file=.env` when starting Node, `jwt.sign()` will throw `secretOrPrivateKey must have a value`. Add a startup check that fails fast if `JWT_SECRET` is missing.
- **Forgetting `"Bearer "` prefix:** Clients must send `Authorization: Bearer <token>`. Splitting by `" "` without checking gives `undefined` if the client sends just the raw token.

---

## Mini Exercise

1. Create a `.env` file with `PORT=4000` and `JWT_SECRET=super-secret-dev-key`.
2. Build a `server.js` with `POST /login` (returns a JWT when `email` and `password` match) and `GET /profile` protected by `requireAuth`.
3. Run the server with `node --env-file=.env server.js`.
4. Use `curl` to `POST /login`, copy the returned `token`, and call `GET /profile` with `-H "Authorization: Bearer <YOUR_TOKEN>"`.
5. Try calling `GET /profile` without the header or with a fake token to verify it returns `401`.
