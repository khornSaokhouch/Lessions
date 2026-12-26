# កម្រិតមធ្យម ០៣: `express.Router()` និង Input Validation

## 1. រៀបចំ Routes ដោយ `express.Router()`
បំបែក Routes ទៅឯកសារផ្សេងគ្នា ដូចជា `routes/users.js`៖
```js
import { Router } from "express";
const router = Router();

router.get("/", (req, res) => {
  res.json([{ id: 1, name: "Alex" }]);
});

export default router;
```
ក្នុង `server.js`៖
```js
import usersRouter from "./routes/users.js";
app.use("/users", usersRouter);
```

## 2. ការត្រួតពិនិត្យទិន្នន័យ (Validation)
```js
app.post("/users", (req, res) => {
  const { name, email } = req.body;
  if (!name || !email?.includes("@")) {
    return res.status(400).json({ error: "ត្រូវការឈ្មោះ និងអ៊ីមែលត្រឹមត្រូវ" });
  }
  res.status(201).json({ name, email });
});
```
