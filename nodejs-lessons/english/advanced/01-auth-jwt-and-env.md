# Advanced 01: Environment Variables (`.env`) & JWT Authentication

## 1. Using `.env` for Secrets

Never hardcode passwords or API keys in your code!
Create a `.env` file (and add `.env` to `.gitignore`):
```env
PORT=4000
JWT_SECRET=my-super-secret-key
```
In Node.js 20.6+, run with `--env-file=.env`:
```bash
node --env-file=.env server.js
```
Access variables with `process.env.JWT_SECRET`.

---

## 2. Signing & Verifying JWT Tokens

```bash
npm install jsonwebtoken
```

```js
import jwt from "jsonwebtoken";

// Create a token on login
const token = jwt.sign({ userId: 1, email: "user@example.com" }, process.env.JWT_SECRET, {
  expiresIn: "1d",
});

// Middleware to protect private routes
function requireAuth(req, res, next) {
  const authHeader = req.headers.authorization; // "Bearer <token>"
  const token = authHeader?.split(" ")[1];
  if (!token) return res.status(401).json({ error: "Unauthorized" });

  try {
    req.user = jwt.verify(token, process.env.JWT_SECRET);
    next();
  } catch {
    res.status(401).json({ error: "Invalid token" });
  }
}
```

## Mini Exercise
Create a protected `GET /profile` route using `requireAuth` that returns `req.user`.
