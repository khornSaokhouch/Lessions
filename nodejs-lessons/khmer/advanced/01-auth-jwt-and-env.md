# កម្រិតខ្ពស់ ០១: Environment Variables (`.env`) និង JWT Authentication

## ពន្យល់ឱ្យងាយយល់

ពេលអ្នកបង្កើតកម្មវិធីពិតប្រាកដ អ្នកនឹងមានព័ត៌មានសម្ងាត់ដូចជា **Password របស់ Database**, **API Keys**, ឬ **Secret Key**។ អ្នកមិនត្រូវសរសេរតម្លៃសម្ងាត់ទាំងនេះផ្ទាល់នៅក្នុងកូដ `.js` ទេ (ព្រោះបើអ្នក Upload កូដទៅ GitHub អ្នកដទៃនឹងឃើញវាភ្លាម!)។ ជំនួសមកវិញ យើងរក្សាទុកវានៅក្នុងឯកសារ **`.env`** (Environment Variables) ដែលមិនត្រូវបាន Upload ទៅ GitHub ឡើយ។

ចំណែក **JWT (JSON Web Token)** គឺដូចជា **កាតចេញចូលបុគ្គលិក (VIP Badge)**៖
1. ពេលអ្នកប្រើប្រាស់ Login ដោយជោគជ័យ Server បង្កើត **JWT Token** (កាតសម្គាល់ខ្លួនដែលមានហត្ថលេខាសម្ងាត់) ផ្ញើទៅឱ្យអ្នកប្រើប្រាស់។
2. រាល់ពេលអ្នកប្រើប្រាស់ចង់ចូលមើលទិន្នន័យឯកជន (ដូចជា `/profile`) គេត្រូវបង្ហាញ Token នោះនៅក្នុង Header (`Authorization: Bearer <token>`)។
3. Server ប្រើ `JWT_SECRET` ដើម្បីផ្ទៀងផ្ទាត់ថា Token នោះជាការពិត និងមិនទាន់ផុតកំណត់ មុននឹងអនុញ្ញាតឱ្យចូល។

---

## ឧទាហរណ៍កូដជាជំហានៗ

### ឧទាហរណ៍ទី ១: ការប្រើប្រាស់ឯកសារ `.env` ជាមួយ Node.js ទំនើប

បង្កើតឯកសារ `.env` នៅក្នុងថតដើមនៃគម្រោង (ហើយកុំភ្លេចបន្ថែម `.env` ទៅក្នុង `.gitignore`)៖

```env
PORT=4000
JWT_SECRET=my-super-secret-key-2026
```

ចាប់ពី Node.js v20.6+ ឡើងទៅ អ្នកមិនចាំបាច់ដំឡើង Package `dotenv` ទៀតទេ! អ្នកអាចដំណើរការដោយប្រើ Flag `--env-file=.env`៖

```bash
node --env-file=.env server.js
```

នៅក្នុងកូដ JavaScript អ្នកទាញយកតម្លៃទាំងនោះតាមរយៈ `process.env`៖

```js
// ទាញយកតម្លៃពី .env (ឬប្រើតម្លៃលំនាំដើម 4000 បើមិនបានកំណត់)
const PORT = process.env.PORT || 4000;
const JWT_SECRET = process.env.JWT_SECRET;

if (!JWT_SECRET) {
  console.error("កំហុស: មិនបានកំណត់ JWT_SECRET នៅក្នុង .env ទេ!");
  process.exit(1);
}
```

### ឧទាហរណ៍ទី ២: បង្កើត JWT Token ពេល Login (`jsonwebtoken`)

ដំឡើង `jsonwebtoken`៖

```bash
npm install jsonwebtoken
```

បង្កើត Route `POST /login` ដើម្បីចេញ Token ឱ្យអ្នកប្រើប្រាស់៖

```js
import express from "express";
import jwt from "jsonwebtoken";

const app = express();
app.use(express.json());

const JWT_SECRET = process.env.JWT_SECRET;

app.post("/login", (req, res) => {
  const { email, password } = req.body || {};

  // ឧទាហរណ៍ពិនិត្យគណនី (ក្នុងគម្រោងពិត ត្រូវពិនិត្យជាមួយ Database និង Hash Password)
  if (email !== "dara@example.com" || password !== "123456") {
    return res.status(401).json({ error: "អ៊ីមែល ឬពាក្យសម្ងាត់មិនត្រឹមត្រូវ!" });
  }

  // បង្កើត JWT Token ដែលមានផ្ទុក userId, email និងផុតកំណត់ក្នុង ១ ថ្ងៃ
  const token = jwt.sign(
    { userId: 1, email },
    JWT_SECRET,
    { expiresIn: "1d" }
  );

  res.json({ message: "ចូលគណនីជោគជ័យ!", token });
});
```

### ឧទាហរណ៍ទី ៣: បង្កើត Middleware `requireAuth` ដើម្បីការពារ Private Routes

Middleware នេះនឹងអាន Token ពី Header `Authorization` រួចផ្ទៀងផ្ទាត់មុននឹងអនុញ្ញាតឱ្យចូល Route៖

```js
function requireAuth(req, res, next) {
  // ទម្រង់ Header: "Authorization: Bearer eyJhbGciOi..."
  const authHeader = req.headers.authorization;
  const token = authHeader?.startsWith("Bearer ")
    ? authHeader.split(" ")[1]
    : null;

  if (!token) {
    return res.status(401).json({ error: "សូមភ្ជាប់ Token ជាមុន (Unauthorized)" });
  }

  try {
    // ផ្ទៀងផ្ទាត់ Token ដោយប្រើ Secret Key ដដែល
    const decoded = jwt.verify(token, JWT_SECRET);
    req.user = decoded; // រក្សាទុកព័ត៌មានអ្នកប្រើប្រាស់ក្នុង req.user
    next();
  } catch (err) {
    return res.status(401).json({ error: "Token មិនត្រឹមត្រូវ ឬផុតកំណត់ហើយ!" });
  }
}

// Private Route: មានតែអ្នកដែលមាន Token ត្រឹមត្រូវទើបចូលបាន
app.get("/profile", requireAuth, (req, res) => {
  res.json({
    message: "សូមស្វាគមន៍មកកាន់ទំព័រផ្ទាល់ខ្លួន!",
    user: req.user,
  });
});

app.listen(process.env.PORT || 4000, () => {
  console.log("Auth Server កំពុងដំណើរការ...");
});
```

---

## សេចក្តីសង្ខេបគោលគំនិតសំខាន់ៗ

| គោលគំនិត | អត្ថន័យ និងការប្រើប្រាស់ |
| :--- | :--- |
| **`.env`** | ឯកសាររក្សាទុកអថេរសម្ងាត់ (`PORT`, `JWT_SECRET`, `DB_URL`) ក្រៅកូដ |
| **`--env-file=.env`** | Flag របស់ Node.js 20.6+ សម្រាប់ Load ឯកសារ `.env` ដោយស្វ័យប្រវត្តិ |
| **`jwt.sign(payload, secret, opts)`** | បង្កើត JWT Token ថ្មីជាមួយកាលកំណត់ (`expiresIn`) |
| **`jwt.verify(token, secret)`** | ផ្ទៀងផ្ទាត់ភាពត្រឹមត្រូវនៃ Token និងទាញយកទិន្នន័យ Payload មកវិញ |
| **`Authorization: Bearer <token>`** | ទម្រង់ HTTP Header ស្តង់ដារសម្រាប់ផ្ញើ JWT Token មក Server |
| **`401 Unauthorized`** | HTTP Status Code ពេលអ្នកប្រើប្រាស់គ្មាន Token ឬ Token មិនត្រឹមត្រូវ |

---

## កំហុសឆ្គងញឹកញាប់ និងគន្លឹះ (Common Mistakes / Tips)

> **Tip:** កុំដាក់ព័ត៌មានសម្ងាត់ដូចជា Password ឬលេខកាតធនាគារនៅក្នុង JWT Payload ឡើយ! ព្រោះ JWT គ្រាន់តែ Encode (Base64) ប៉ុណ្ណោះ អ្នកណាក៏អាច Decode មើលទិន្នន័យខាងក្នុងបានដែរ (គ្រាន់តែគេមិនអាចក្លែងបន្លំហត្ថលេខាបានប៉ុណ្ណោះ)។

- **កំហុសទី ១: Upload ឯកសារ `.env` ទៅ GitHub**
  - ត្រូវបន្ថែម `.env` ទៅក្នុង `.gitignore` ជានិច្ចមុនពេល `git commit`។
- **កំហុសទី ២: ភ្លេច `--env-file=.env` ពេលដំណើរការ Node.js**
  - បើអ្នកវាយតែ `node server.js` តម្លៃ `process.env.JWT_SECRET` នឹងចេញ `undefined` ដែលធ្វើឱ្យ `jwt.sign()` Error (`secretOrPrivateKey must have a value`)។
- **កំហុសទី ៣: ភ្លេចពាក្យ `Bearer ` នៅមុខ Token**
  - ពេលតេស្តក្នុង Postman ឬ `curl` ត្រូវសរសេរ Header ឱ្យត្រូវទម្រង់៖ `Authorization: Bearer eyJhbG...` (មានដកឃ្លាមួយនៅចន្លោះ `Bearer` និង Token)។

---

## លំហាត់អនុវត្ត

1. បង្កើតឯកសារ `.env` ដែលមាន `PORT=4000` និង `JWT_SECRET=secret-khmer-123` និងបង្កើត `.gitignore` ដែលមាន `.env` និង `node_modules/`។
2. បង្កើត `server.js` ដែលមាន Route `POST /login` និង Middleware `requireAuth`។
3. បង្កើត Route `GET /profile` ដែលប្រើ `requireAuth` ហើយត្រឡប់ `req.user`។
4. ដំណើរការ Server ដោយ `node --env-file=.env server.js` រួចប្រើ `curl` ឬ Postman ដើម្បី៖
   - ហៅ `POST /login` ដើម្បីទទួលយក `token`។
   - ហៅ `GET /profile` ដោយគ្មាន Token (ត្រូវតែបាន `401`)។
   - ហៅ `GET /profile` ដោយភ្ជាប់ `Authorization: Bearer <token>` (ត្រូវតែបាន `200` និងទិន្នន័យ `user`)។
