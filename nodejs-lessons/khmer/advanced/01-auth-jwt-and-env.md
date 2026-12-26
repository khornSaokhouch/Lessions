# កម្រិតខ្ពស់ ០១: Environment Variables (`.env`) និង JWT Authentication

## 1. ការប្រើ `.env` សម្រាប់ទិន្នន័យសម្ងាត់

កុំសរសេរ Password ឬ API keys ផ្ទាល់ក្នុងកូដ!
បង្កើតឯកសារ `.env` (ហើយដាក់ `.env` ក្នុង `.gitignore`)៖
```env
PORT=4000
JWT_SECRET=my-super-secret-key
```
ក្នុង Node.js 20.6+ ដំណើរការជាមួយ `--env-file=.env`៖
```bash
node --env-file=.env server.js
```
ទាញយកតម្លៃដោយ `process.env.JWT_SECRET`។

---

## 2. ការបង្កើត និងផ្ទៀងផ្ទាត់ JWT Tokens

```bash
npm install jsonwebtoken
```

```js
import jwt from "jsonwebtoken";

// បង្កើត Token ពេល Login
const token = jwt.sign({ userId: 1, email: "user@example.com" }, process.env.JWT_SECRET, {
  expiresIn: "1d",
});

// Middleware សម្រាប់ការពារ Routes ឯកជន
function requireAuth(req, res, next) {
  const authHeader = req.headers.authorization; // "Bearer <token>"
  const token = authHeader?.split(" ")[1];
  if (!token) return res.status(401).json({ error: "Unauthorized" });

  try {
    req.user = jwt.verify(token, process.env.JWT_SECRET);
    next();
  } catch {
    res.status(401).json({ error: "Token មិនត្រឹមត្រូវ" });
  }
}
```

## លំហាត់អនុវត្ត
បង្កើត `GET /profile` route ដែលប្រើ `requireAuth` ហើយត្រឡប់ `req.user`។
