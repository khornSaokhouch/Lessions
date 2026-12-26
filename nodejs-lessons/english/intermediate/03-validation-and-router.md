# Intermediate 03: `express.Router()` & Input Validation

## 1. Organizing Routes with `express.Router()`
Split routes into separate files like `routes/users.js`:
```js
import { Router } from "express";
const router = Router();

router.get("/", (req, res) => {
  res.json([{ id: 1, name: "Alex" }]);
});

export default router;
```
In `server.js`:
```js
import usersRouter from "./routes/users.js";
app.use("/users", usersRouter);
```

## 2. Simple Request Validation
```js
app.post("/users", (req, res) => {
  const { name, email } = req.body;
  if (!name || !email?.includes("@")) {
    return res.status(400).json({ error: "Valid name and email required" });
  }
  res.status(201).json({ name, email });
});
```
