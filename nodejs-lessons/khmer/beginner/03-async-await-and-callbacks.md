# កម្រិតដំបូង ០៣: Async / Await និង Callbacks

## ពន្យល់ឱ្យងាយយល់

ស្រមៃថាអ្នកទៅហាងកាហ្វេមួយ៖
- **Synchronous (ដំណើរការតាមលំដាប់រង់ចាំ)**: អ្នកកុម្ម៉ង់កាហ្វេ រួចឈររង់ចាំនៅមុខបញ្ជររហូតទាល់តែកាហ្វេឆុងរួច ទើបអ្នកភ្ញៀវបន្ទាប់អាចកុម្ម៉ង់បាន។ បើកាហ្វេត្រូវការ ៥ នាទី គ្រប់គ្នាត្រូវឈរគាំងស្ទះរង់ចាំទាំងអស់គ្នា!
- **Asynchronous (ដំណើរការមិនរង់ចាំគាំង)**: អ្នកកុម្ម៉ង់កាហ្វេ អ្នកលក់ឱ្យ "បង្កាន់ដៃ" (Promise) មួយដល់អ្នក។ អ្នកអាចទៅអង្គុយលេងទូរស័ព្ទ ហើយអ្នកភ្ញៀវផ្សេងទៀតក៏អាចកុម្ម៉ង់បានភ្លាមៗ។ ពេលកាហ្វេរួចរាល់ គេហៅឈ្មោះអ្នកទៅយក!

នៅក្នុង Node.js កិច្ចការដូចជា **ការអានឯកសារ ការទាញទិន្នន័យពី Database ឬការហៅ API** សុទ្ធតែត្រូវការពេលវេលា។ Node.js ប្រើ **Asynchronous** ដើម្បីកុំឱ្យ Server គាំង។
- **Callback**: ជាវិធីចាស់ ដោយបោះ Function មួយឱ្យដំណើរការពេលកិច្ចការចប់ (ងាយនឹងរញ៉េរញ៉ៃ ឬហៅថា Callback Hell)។
- **Promise & `async`/`await`**: ជាវិធីទំនើប ដែលធ្វើឱ្យកូដ Asynchronous មើលទៅស្អាត និងអានស្រួលដូចកូដធម្មតា។

---

## ឧទាហរណ៍កូដជាជំហានៗ

### ឧទាហរណ៍ទី ១: ការប្រៀបធៀប Callback ជាមួយ Promise

នេះជារបៀបដែល `setTimeout` ប្រើ Callback ធៀបនឹងការបង្កើត Promise ដោយខ្លួនឯង៖

```js
// ១. វិធី Callback (ប្រើជាមួយ setTimeout)
console.log("ចាប់ផ្តើម...");
setTimeout(() => {
  console.log("រួចរាល់ក្រោយ ១ វិនាទី (Callback)");
}, 1000);
console.log("កូដនេះដំណើរការមុន setTimeout!");

// ២. វិធីទំនើប: បង្កើតអនុគមន៍ដែលត្រឡប់ Promise
function delay(ms) {
  return new Promise((resolve) => {
    setTimeout(resolve, ms);
  });
}

// ប្រើប្រាស់ជាមួយ async/await
async function runDemo() {
  console.log("កំពុងរង់ចាំ ២ វិនាទី...");
  await delay(2000); // រង់ចាំនៅត្រឹមនេះ ដោយមិនធ្វើឱ្យកម្មវិធីគាំង
  console.log("រួចរាល់ក្រោយ ២ វិនាទី (async/await)!");
}

runDemo();
```

### ឧទាហរណ៍ទី ២: ការហៅ API និងដោះស្រាយ Error ដោយ `try / catch`

ពេលប្រើ `async`/`await` យើងតែងតែដាក់កូដនៅក្នុង `try { ... } catch (error) { ... }` ដើម្បីចាប់យកបញ្ហាដូចជា គ្មានអ៊ីនធឺណិត ឬ Server ឆ្លើយតបខុស៖

```js
async function getUser(userId) {
  try {
    console.log(`កំពុងទាញយកទិន្នន័យអ្នកប្រើប្រាស់ ID: ${userId}...`);

    // fetch() ជាអនុគមន៍ស្រាប់ក្នុង Node.js 18+ សម្រាប់ហៅ API
    const response = await fetch(
      `https://jsonplaceholder.typicode.com/users/${userId}`
    );

    // ពិនិត្យមើលថាតើ HTTP Status ជោគជ័យឬអត់ (200-299)
    if (!response.ok) {
      throw new Error(`HTTP Error! Status: ${response.status}`);
    }

    const user = await response.json();
    console.log("ឈ្មោះ:", user.name);
    console.log("អ៊ីមែល:", user.email);
  } catch (error) {
    // បើមាន Error ក្នុង try វានឹងលោតមកកាន់ catch ភ្លាម
    console.error("បរាជ័យក្នុងការទាញទិន្នន័យ:", error.message);
  }
}

getUser(1);
```

### ឧទាហរណ៍ទី ៣: ដំណើរការកិច្ចការច្រើនព្រមគ្នាដោយ `Promise.all()`

ប្រសិនបើអ្នកត្រូវហៅ API ២ ឬអានឯកសារ ២ ដែលមិនពឹងផ្អែកលើគ្នា អ្នកមិនចាំបាច់ `await` ម្តងមួយៗទេ ប្រើ `Promise.all()` ដើម្បីឱ្យវាដំណើរការព្រមគ្នា និងលឿនជាងមុន៖

```js
import { readFile } from "fs/promises";

async function loadMultipleFiles() {
  try {
    // ដំណើរការអានឯកសារទាំងពីរព្រមគ្នាក្នុងពេលតែមួយ
    const [pkgData, userRes] = await Promise.all([
      readFile("package.json", "utf-8"),
      fetch("https://jsonplaceholder.typicode.com/users/1").then((r) => r.json()),
    ]);

    const pkg = JSON.parse(pkgData);
    console.log("ឈ្មោះគម្រោង:", pkg.name);
    console.log("អ្នកប្រើប្រាស់ពី API:", userRes.name);
  } catch (err) {
    console.error("មានបញ្ហា:", err.message);
  }
}

loadMultipleFiles();
```

---

## សេចក្តីសង្ខេបគោលគំនិតសំខាន់ៗ

| គោលគំនិត | អត្ថន័យ និងការប្រើប្រាស់ |
| :--- | :--- |
| **`async function`** | ប្រកាសអនុគមន៍ដែលដំណើរការជា Asynchronous (តែងតែត្រឡប់ជា Promise) |
| **`await`** | រង់ចាំឱ្យ Promise បញ្ចប់ មុននឹងបន្តទៅបន្ទាត់បន្ទាប់ (ប្រើបានតែក្នុង `async` ឬកម្រិតកំពូលនៃ ESM) |
| **Promise** | វត្ថុតំណាងឱ្យលទ្ធផលនៅពេលអនាគត (អាចជា Pending, Fulfilled ឬ Rejected) |
| **`try / catch`** | ប្លុកសម្រាប់ចាប់ Error ដែលកើតឡើងពេលប្រើ `await` កុំឱ្យកម្មវិធីគាំង |
| **`Promise.all([...])`** | ដំណើរការ Promises ច្រើនព្រមគ្នា ហើយរង់ចាំរហូតដល់ទាំងអស់ចប់ |
| **Callback** | Function ដែលបោះទៅឱ្យ Function ផ្សេងហៅពេលកិច្ចការចប់ |

---

## កំហុសឆ្គងញឹកញាប់ និងគន្លឹះ (Common Mistakes / Tips)

> **Tip:** ប្រើ `async`/`await` រួមជាមួយ `try/catch` ជានិច្ចជំនួសឱ្យ Callback ព្រោះវាជួយឱ្យកូដស្អាត ងាយស្រួលអាន និងងាយស្រួលរកកំហុស។

- **កំហុសទី ១: ភ្លេចដាក់ `await` នៅមុខ Promise**
  - បើអ្នកសរសេរ `const data = response.json();` ដោយគ្មាន `await` អថេរ `data` នឹងក្លាយជា `Promise { <pending> }` មិនមែនជាទិន្នន័យពិតទេ។
- **កំហុសទី ២: ប្រើ `await` នៅក្នុង Function ធម្មតាដែលគ្មាន `async`**
  - ការប្រើ `await` ក្នុង Function ដែលមិនបានដាក់ `async` នឹងបង្កើត `SyntaxError: await is only valid in async functions`។
- **កំហុសទី ៣: មិនពិនិត្យ `response.ok` ពេលប្រើ `fetch()`**
  - `fetch()` មិនបោះ Error ទេទោះបី Server ត្រឡប់ Status `404` ឬ `500` ក៏ដោយ! អ្នកត្រូវពិនិត្យ `if (!response.ok)` ដោយខ្លួនឯង។

---

## លំហាត់អនុវត្ត

1. បង្កើតឯកសារ `async-practice.js` ហើយសរសេរអនុគមន៍ `wait(ms)` ដែលត្រឡប់ Promise ដោយប្រើ `setTimeout`។
2. សរសេរអនុគមន៍ `async function countdown()` ដែលរាប់ថយក្រោយពី `3`, `2`, `1` ដោយរង់ចាំ `1000ms` រាល់លេខនីមួយៗ រួចបង្ហាញពាក្យ `"ចាប់ផ្តើម!"`។
3. បង្កើតអនុគមន៍ `async function fetchPost(id)` ដើម្បីទាញយកទិន្នន័យពី `https://jsonplaceholder.typicode.com/posts/${id}` ដោយប្រើ `try / catch` និងពិនិត្យ `response.ok`។
4. សាកល្បងហៅ `fetchPost(1)` និង `fetchPost(99999)` (ID ដែលមិនមាន) ដើម្បីមើលថា `try/catch` ចាប់ Error បានត្រឹមត្រូវឬអត់។
