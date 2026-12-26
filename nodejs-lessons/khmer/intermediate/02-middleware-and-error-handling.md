# កម្រិតមធ្យម ០២: Middleware និង Error Handling

## 1. តើ Middleware ជាអ្វី?

អនុគមន៍ Middleware ដំណើរការ **នៅចន្លោះ** ការទទួលសំណើ និងការផ្ញើចម្លើយចុងក្រោយ (សម្រាប់ Log, ពិនិត្យសិទ្ធិ Auth, អាន JSON ឬ CORS)។

```js
// Custom Logger Middleware
app.use((req, res, next) => {
  console.log(`[${new Date().toISOString()}] ${req.method} ${req.url}`);
  next(); // បញ្ជូនបន្តទៅ route/middleware បន្ទាប់
});
```

---

## 2. ការគ្រប់គ្រង Error រួម (Centralized Error Handling)

ដាក់ Error-handling middleware **នៅចុងក្រោយគេ** (មាន 4 parameters: `err, req, res, next`)៖

```js
app.get("/boom", (req, res, next) => {
  next(new Error("មានបញ្ហាអ្វីមួយកើតឡើង!"));
});

app.use((err, req, res, next) => {
  console.error(err.message);
  res.status(500).json({ error: err.message || "Internal Server Error" });
});
```

## លំហាត់អនុវត្ត
ដំឡើង `cors` (`npm install cors`) ហើយបើកប្រើដោយ `app.use(cors())` ដើម្បីឱ្យ Next.js Frontend អាចហៅ Node.js API របស់អ្នកបាន។
