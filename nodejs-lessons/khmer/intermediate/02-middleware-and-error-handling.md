# កម្រិតមធ្យម ០២: Middleware និង Error Handling

## ពន្យល់ឱ្យងាយយល់

ស្រមៃថា Request ដែលចូលមក Express Server របស់អ្នក គឺដូចជា **អ្នកដំណើរនៅអាកាសយានដ្ឋាន** មុននឹងឡើងយន្តហោះ (ទៅដល់ Route ចុងក្រោយ)៖
1. ឆ្លងកាត់កន្លែងពិនិត្យសំបុត្រ (Log Middleware: កត់ត្រាថានរណាមក ម៉ោងប៉ុន្មាន)។
2. ឆ្លងកាត់កន្លែងស្កេនសុវត្ថិភាព (Auth Middleware: ពិនិត្យសិទ្ធិថាមាន Token ត្រឹមត្រូវឬអត់)។
3. បើគ្រប់យ៉ាងត្រឹមត្រូវ ទើបអនុញ្ញាតឱ្យទៅដល់កៅអីយន្តហោះ (Route Handler)។
4. បើមានបញ្ហាណាមួយកើតឡើងនៅចំណុចណាក៏ដោយ អ្នកគ្រប់គ្រងសុវត្ថិភាព (**Error Handling Middleware**) នឹងចេញមុខមកដោះស្រាយភ្លាមៗ ដោយមិនឱ្យអាកាសយានដ្ឋានទាំងមូលគាំងឡើយ។

នៅក្នុង Express.js **Middleware** គឺជាអនុគមន៍ដែលដំណើរការ **នៅចន្លោះ** ការទទួល `req` និងការផ្ញើ `res`។ វាមាន ៣ Parameters គឺ `(req, res, next)` ដែល `next()` ប្រើសម្រាប់បញ្ជូនបន្តទៅជំហានបន្ទាប់។

---

## ឧទាហរណ៍កូដជាជំហានៗ

### ឧទាហរណ៍ទី ១: បង្កើត Custom Logger Middleware និង CORS

អ្នកអាចប្រើ Middleware ស្រាប់ពី npm (ដូចជា `cors` ដើម្បីឱ្យ Frontend អាចហៅ API បាន) និងបង្កើត Middleware ផ្ទាល់ខ្លួនសម្រាប់កត់ត្រា Logs៖

```bash
npm install cors
```

```js
// server.js
import express from "express";
import cors from "cors";

const app = express();

// ១. Built-in និង Third-party Middleware
app.use(cors()); // អនុញ្ញាតឱ្យ Frontend (ដូចជា React/Next.js) ហៅ API នេះបាន
app.use(express.json()); // អាន JSON body

// ២. Custom Logger Middleware (ដំណើរការសម្រាប់គ្រប់ Request)
app.use((req, res, next) => {
  const start = Date.now();
  // ពេល Response ផ្ញើចប់ ទើបគណនារយៈពេល
  res.on("finish", () => {
    const duration = Date.now() - start;
    console.log(`[${new Date().toISOString()}] ${req.method} ${req.url} -> ${res.statusCode} (${duration}ms)`);
  });
  next(); // សំខាន់ណាស់! ត្រូវហៅ next() ដើម្បីបន្តទៅ Route បន្ទាប់
});

app.get("/", (req, res) => {
  res.json({ message: "សួស្តីពី Express Middleware!" });
});
```

### ឧទាហរណ៍ទី ២: Middleware សម្រាប់ពិនិត្យសិទ្ធិលើ Route ជាក់លាក់

អ្នកមិនចាំបាច់ប្រើ Middleware លើគ្រប់ Route ទេ។ អ្នកអាចដាក់វានៅលើតែ Route ណាដែលត្រូវការការពារប៉ុណ្ណោះ៖

```js
// Middleware ពិនិត្យ API Key ងាយៗ
function checkApiKey(req, res, next) {
  const apiKey = req.headers["x-api-key"];
  if (apiKey !== "secret-123") {
    // ឈប់ត្រឹមនេះ ហើយផ្ញើ 401 ត្រឡប់ទៅវិញ (មិនហៅ next() ទេ)
    return res.status(401).json({ error: "API Key មិនត្រឹមត្រូវ ឬគ្មានសិទ្ធិ!" });
  }
  next(); // អនុញ្ញាតឱ្យចូលទៅ Route Handler
}

// Route ធម្មតា (អ្នកណាក៏ចូលបាន)
app.get("/public", (req, res) => {
  res.json({ data: "នេះជាទិន្នន័យសាធារណៈ" });
});

// Route ឯកជន (ត្រូវឆ្លងកាត់ checkApiKey ជាមុន)
app.get("/private", checkApiKey, (req, res) => {
  res.json({ data: "នេះជាទិន្នន័យសម្ងាត់!" });
});
```

### ឧទាហរណ៍ទី ៣: ការគ្រប់គ្រង Error រួម (Centralized Error Handling)

ជំនួសឱ្យការសរសេរ `res.status(500).json(...)` ដដែលៗនៅគ្រប់ Route យើងបង្កើត **Error-handling Middleware** មួយនៅ **ចុងក្រោយគេបង្អស់** ដែលមាន **4 Parameters**: `(err, req, res, next)`។

```js
// Route ដែលអាចបង្កើត Error
app.get("/boom", (req, res, next) => {
  const err = new Error("មានបញ្ហាបច្ចេកទេសនៅក្នុង Server!");
  err.status = 500;
  next(err); // បោះ err ទៅឱ្យ Error-handling Middleware ខាងក្រោម
});

// 404 Handler (ដាក់នៅក្រោយ Routes ទាំងអស់ ប៉ុន្តែមុន Error Handler)
app.use((req, res) => {
  res.status(404).json({ error: `រកមិនឃើញផ្លូវ ${req.method} ${req.url} ទេ` });
});

// Centralized Error Handling Middleware (ត្រូវតែមាន 4 parameters)
app.use((err, req, res, next) => {
  console.error("Error Log:", err.message);
  const status = err.status || 500;
  res.status(status).json({
    error: err.message || "Internal Server Error",
  });
});

app.listen(4000, () => console.log("Server រត់នៅ Port 4000"));
```

---

## សេចក្តីសង្ខេបគោលគំនិតសំខាន់ៗ

- **លំដាប់នៃ Middleware សំខាន់ណាស់**: Express ដំណើរការ Middleware និង Routes ពីលើចុះក្រោមតាមលំដាប់ដែលអ្នកសរសេរ។
- **`next()`**: បញ្ជូនការគ្រប់គ្រងទៅ Middleware ឬ Route បន្ទាប់។
- **`next(err)`**: រំលង Routes ធម្មតាទាំងអស់ ហើយបញ្ជូនផ្ទាល់ទៅ Error-handling Middleware។
- **Error-handling Middleware**: ត្រូវតែមាន Parameters ចំនួន ៤ គឺ `(err, req, res, next)` ហើយដាក់នៅ **ខាងក្រោមគេបង្អស់**។
- **`cors()`**: Middleware សម្រាប់អនុញ្ញាតឱ្យ Browser នៅ Domain ឬ Port ផ្សេង (ដូចជា `localhost:3000`) ហៅមក API របស់អ្នក (`localhost:4000`) បាន។

---

## កំហុសឆ្គងញឹកញាប់ និងគន្លឹះ (Common Mistakes / Tips)

> **Tip:** នៅក្នុង Express 5 (ឬបើប្រើ Express 4 ជាមួយ `try/catch`) ត្រូវប្រាកដថា Error ដែលកើតឡើងក្នុង `async` routes ត្រូវបានបញ្ជូនទៅ `next(err)` ដើម្បីឱ្យ Error Handler រួមអាចចាប់វាបាន!

- **កំហុសទី ១: ភ្លេចហៅ `next()` និងមិនផ្ញើ `res.json()`**
  - បើ Middleware មិនហៅ `next()` ហើយក៏មិនផ្ញើ `res` ត្រឡប់ទៅវិញ Request នឹងគាំងរង់ចាំរហូត (Hanging / Timeout)។
- **កំហុសទី ២: ដាក់ Error-handling Middleware នៅខាងលើ Routes**
  - បើដាក់នៅខាងលើ Routes វានឹងមិនអាចចាប់ Error ដែលកើតឡើងនៅក្នុង Routes ខាងក្រោមបានទេ។
- **កំហុសទី ៣: ភ្លេចដាក់ Parameter ទី ៤ (`next`) ក្នុង Error Handler**
  - Express សម្គាល់ Error Handler តាមរយៈចំនួន Parameters ទាំង ៤ `(err, req, res, next)`។ បើអ្នកសរសេរតែ `(err, req, res)` វានឹងមិនដំណើរការជា Error Handler ទេ!

---

## លំហាត់អនុវត្ត

1. ដំឡើង `cors` (`npm install cors`) រួចបើកប្រើ `app.use(cors())` នៅក្នុង `server.js`។
2. សរសេរ Logger Middleware ដែលបង្ហាញ Method, URL, និងពេលវេលាបច្ចុប្បន្នរាល់ពេលមាន Request ចូលមក។
3. បង្កើត Middleware ឈ្មោះ `requireAdmin` ដែលពិនិត្យ Header `x-role === "admin"`។ បើមិនមែន ត្រឡប់ Status `403` (`Forbidden`)។ ប្រើវាលើ Route `GET /admin/dashboard`។
4. បន្ថែម 404 Handler និង Centralized Error Handler `(err, req, res, next)` នៅចុងបញ្ចប់នៃ `server.js` រួចសាកល្បងហៅ Route ដែលមិនមាន និង Route ដែលបោះ `next(new Error("Test error"))`។
