# កម្រិតមធ្យម ០៣: `express.Router()` និង Input Validation

## ពន្យល់ឱ្យងាយយល់

នៅពេល API របស់អ្នកធំឡើង អ្នកនឹងមាន Routes ច្រើន ដូចជា `/users`, `/products`, `/orders`, `/notes`។ ប្រសិនបើអ្នកដាក់ Routes ទាំងអស់នៅក្នុង `server.js` តែមួយ ឯកសារនោះនឹងវែងរញ៉េរញ៉ៃ និងពិបាកថែទាំ។
**`express.Router()`** ប្រៀបដូចជា **សៀវភៅកំណត់ត្រាបំបែកតាមផ្នែក**៖
- `routes/users.js` គ្រប់គ្រងតែរឿងអ្នកប្រើប្រាស់។
- `routes/notes.js` គ្រប់គ្រងតែរឿងកំណត់ត្រា។
- `server.js` គ្រាន់តែជាអ្នកភ្ជាប់ផ្នែកទាំងអស់ចូលគ្នាប៉ុណ្ណោះ!

ចំណែក **Input Validation (ការត្រួតពិនិត្យទិន្នន័យចូល)** គឺដូចជា **ឆ្មាំទ្វារ** ដែលពិនិត្យទិន្នន័យដែលអ្នកប្រើប្រាស់ផ្ញើមក (ក្នុង `req.body`) មុនពេលយកទៅរក្សាទុកក្នុង Database។ ឧទាហរណ៍៖ តើអ៊ីមែលមានសញ្ញា `@` ទេ? តើឈ្មោះទទេឬអត់? តើលេខសម្ងាត់ខ្លីពេកឬទេ?

---

## ឧទាហរណ៍កូដជាជំហានៗ

### ឧទាហរណ៍ទី ១: បំបែក Routes ដោយប្រើ `express.Router()`

បង្កើតថត `routes/` ហើយបង្កើតឯកសារ `routes/users.js`៖

```js
// routes/users.js
import { Router } from "express";

const router = Router();
const users = [
  { id: 1, name: "ដារ៉ា", email: "dara@example.com" },
];

// ផ្លូវ "/" នៅទីនេះនឹងក្លាយជា "/users" ពេលភ្ជាប់ក្នុង server.js
router.get("/", (req, res) => {
  res.json(users);
});

// ផ្លូវ "/:id" នឹងក្លាយជា "/users/:id"
router.get("/:id", (req, res) => {
  const user = users.find((u) => u.id === Number(req.params.id));
  if (!user) {
    return res.status(404).json({ error: "រកមិនឃើញអ្នកប្រើប្រាស់ទេ" });
  }
  res.json(user);
});

export default router;
```

បន្ទាប់មក ភ្ជាប់ `usersRouter` នៅក្នុង `server.js`៖

```js
// server.js
import express from "express";
import usersRouter from "./routes/users.js";

const app = express();
app.use(express.json());

// រាល់សំណើដែលចាប់ផ្តើមដោយ /users នឹងត្រូវបញ្ជូនទៅ usersRouter
app.use("/users", usersRouter);

app.listen(4000, () => console.log("Server រត់នៅ Port 4000"));
```

### ឧទាហរណ៍ទី ២: ការត្រួតពិនិត្យទិន្នន័យ (Manual Validation)

នៅក្នុង `routes/users.js` អ្នកអាចបន្ថែម Route `POST /` ដែលពិនិត្យទិន្នន័យមុននឹងរក្សាទុក៖

```js
// នៅក្នុង routes/users.js
router.post("/", (req, res) => {
  const { name, email, age } = req.body;
  const errors = [];

  // ១. ពិនិត្យឈ្មោះ (មិនត្រូវទទេ ហើយយ៉ាងតិច ២ តួអក្សរ)
  if (typeof name !== "string" || name.trim().length < 2) {
    errors.push("ឈ្មោះត្រូវតែមានយ៉ាងតិច ២ តួអក្សរ");
  }

  // ២. ពិនិត្យអ៊ីមែល
  if (typeof email !== "string" || !email.includes("@")) {
    errors.push("សូមបញ្ចូលអ៊ីមែលឱ្យបានត្រឹមត្រូវ");
  }

  // ៣. ពិនិត្យអាយុ (បើមានបញ្ចូល ត្រូវតែជាលេខវិជ្ជមាន)
  if (age !== undefined && (typeof age !== "number" || age < 1)) {
    errors.push("អាយុត្រូវតែជាលេខធំជាង 0");
  }

  // បើមាន Error ត្រឡប់ Status 400 ជាមួយបញ្ជីកំហុស
  if (errors.length > 0) {
    return res.status(400).json({ errors });
  }

  const newUser = {
    id: Date.now(),
    name: name.trim(),
    email: email.trim().toLowerCase(),
    age: age ?? null,
  };
  users.push(newUser);
  res.status(201).json(newUser);
});
```

### ឧទាហរណ៍ទី ៣: ប្រើ Validation Middleware ដើម្បីប្រើឡើងវិញបាន

ដើម្បីកុំឱ្យកូដ Validation ធ្វើឱ្យ Route Handler វែងពេក អ្នកអាចបំបែកវាទៅជា Middleware មួយដោយឡែក៖

```js
// Middleware សម្រាប់ត្រួតពិនិត្យទិន្នន័យ User
function validateUser(req, res, next) {
  const { name, email } = req.body || {};
  if (!name?.trim() || !email?.includes("@")) {
    return res.status(400).json({
      error: "ត្រូវការឈ្មោះ និងអ៊ីមែលត្រឹមត្រូវ",
    });
  }
  // សម្អាតទិន្នន័យមុនបញ្ជូនទៅ Route
  req.body.name = name.trim();
  req.body.email = email.trim().toLowerCase();
  next();
}

// ប្រើ validateUser នៅពីមុខ Route Handler
router.post("/quick", validateUser, (req, res) => {
  res.status(201).json({ created: req.body });
});
```

---

## សេចក្តីសង្ខេបគោលគំនិតសំខាន់ៗ

- **`express.Router()`**: បង្កើត Router តូចៗដើម្បីបំបែក Routes តាមមុខងារ (Modular Routes)។
- **`app.use("/prefix", router)`**: ភ្ជាប់ Router ចូលទៅក្នុងកម្មវិធីធំ ដោយកំណត់ផ្លូវដើម (Prefix)។
- **Input Validation**: ការពិនិត្យប្រភេទ ទម្រង់ និងដែនកំណត់នៃទិន្នន័យពីអ្នកប្រើប្រាស់មុននឹងដំណើរការបន្ត។
- **Sanitization (ការសម្អាតទិន្នន័យ)**: ដូចជា `.trim()` ដើម្បីលុបដកឃ្លាលើស និង `.toLowerCase()` សម្រាប់អ៊ីមែល។
- **HTTP Status `400 Bad Request`**: ប្រើជានិច្ចនៅពេលទិន្នន័យដែលផ្ញើមកមិនត្រឹមត្រូវ។

---

## កំហុសឆ្គងញឹកញាប់ និងគន្លឹះ (Common Mistakes / Tips)

> **Tip:** កុំជឿជាក់លើទិន្នន័យដែលផ្ញើមកពី Frontend ១០០% ឡើយ (Never trust client input)! ទោះបី Frontend មាន Form Validation រួចហើយក៏ដោយ Backend ត្រូវតែធ្វើ Validation ម្តងទៀតជានិច្ច ដើម្បីការពារការផ្ញើទិន្នន័យខុសតាម `curl` ឬ Postman។

- **កំហុសទី ១: សរសេរផ្លូវជាន់គ្នាក្នុង Router និង `server.js`**
  - បើក្នុង `server.js` អ្នកសរសេរ `app.use("/users", usersRouter)` ហើយក្នុង `routes/users.js` អ្នកសរសេរ `router.get("/users", ...)` នោះ URL ពិតប្រាកដនឹងក្លាយជា `/users/users`! ក្នុង `users.js` គួរសរសេរ `router.get("/", ...)`។
- **កំហុសទី ២: មិនពិនិត្យ `req.body` ជាមុន (`Cannot destructure property ... of undefined`)**
  - បើអ្នកប្រើប្រាស់ផ្ញើ `POST` ដោយគ្មាន Body សោះ `req.body` អាចជា `undefined`។ គួរប្រើ `const { name } = req.body || {};` ដើម្បីការពារការគាំង។
- **កំហុសទី ៣: ភ្លេច `export default router`**
  - រាល់ឯកសារ Router ត្រូវតែ `export default router` ដើម្បីឱ្យ `server.js` អាច `import` យកទៅប្រើបាន។

---

## លំហាត់អនុវត្ត

1. បង្កើតថត `routes/` និងឯកសារ `routes/products.js` ដោយប្រើ `express.Router()`។
2. បង្កើត Routes នៅក្នុង `routes/products.js`៖
   - `GET /` ដើម្បីបង្ហាញបញ្ជីផលិតផលទាំងអស់។
   - `POST /` ដើម្បីបន្ថែមផលិតផលថ្មី (`name`, `price`)។
3. បង្កើត Validation Middleware ឈ្មោះ `validateProduct` ដែលពិនិត្យថា `name` មិនទទេ និង `price` ត្រូវតែជាលេខធំជាង `0`។ បើខុស ត្រឡប់ Status `400`។
4. ភ្ជាប់ `productsRouter` នៅក្នុង `server.js` ក្រោមផ្លូវ `/products` រួចសាកល្បងផ្ញើទិន្នន័យត្រូវ និងខុសតាម Postman ឬ `curl`។
