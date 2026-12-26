# កម្រិតមធ្យម ០៣: `async` / `await` និង `fetch`

## ពន្យល់ឱ្យងាយយល់
ការទាញយកទិន្នន័យពីអ៊ីនធឺណិត (ដូចជាព័ត៌មានអាកាសធាតុ ឬទិន្នន័យអ្នកប្រើពី API) ត្រូវការពេលវេលា—វាមិនកើតឡើងភ្លាមៗទេ។ JavaScript ប្រើ **Promises** និង **`async` / `await`** ដើម្បីឱ្យកូដរបស់អ្នករង់ចាំចម្លើយពី Server ដោយមិនធ្វើឱ្យទំព័រវេបសាយគាំង។

---

## ឧទាហរណ៍កូដជាជំហានៗ

### ១. ការទាញទិន្នន័យ JSON ដោយប្រើ `async` / `await`
ដាក់ `async` នៅមុខ Function ហើយប្រើ `await` មុន `fetch()` និង `response.json()`៖

```js
async function getUser(userId) {
  const response = await fetch(`https://jsonplaceholder.typicode.com/users/${userId}`);
  const user = await response.json(); // បម្លែង JSON ទៅជា JS object
  console.log(user.name, user.email);
}

getUser(1);
```

### ២. ការដោះស្រាយ Error ដោយសុវត្ថិភាពជាមួយ `try / catch`
សំណើបណ្តាញអាចបរាជ័យ (គ្មានអ៊ីនធឺណិត, 404 Not Found)។ ត្រូវរុំ `await` ក្នុង `try / catch` និងពិនិត្យ `response.ok` ជានិច្ច៖

```js
async function loadPost(id) {
  try {
    const response = await fetch(`https://jsonplaceholder.typicode.com/posts/${id}`);

    // fetch() មិនបោះ Error លើ 404/500 ទេ ដូច្នេះត្រូវពិនិត្យ response.ok!
    if (!response.ok) {
      throw new Error(`HTTP Error: ${response.status}`);
    }

    const post = await response.json();
    console.log("ចំណងជើង៖", post.title);
  } catch (error) {
    console.error("មិនអាចទាញទិន្នន័យបានទេ៖", error.message);
  }
}

loadPost(1);
```

### ៣. ការផ្ញើទិន្នន័យទៅ Server ដោយប្រើ `POST`
អ្នកក៏អាចផ្ញើទិន្នន័យ *ទៅ* Server ដោយបន្ថែម Options object ក្នុង `fetch()`៖

```js
async function createPost(title, body) {
  const response = await fetch("https://jsonplaceholder.typicode.com/posts", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title, body, userId: 1 }),
  });
  const result = await response.json();
  console.log("បានបង្កើត ID:", result.id);
}
```

---

## តារាងសង្ខេប៖ Async និង Fetch

| ពាក្យគន្លឹះ / Method | មុខងារ |
| :--- | :--- |
| `async function` | កំណត់ Function ជា Asynchronous (តែងតែត្រឡប់ Promise) |
| `await promise` | រង់ចាំក្នុង `async` function រហូតដល់ Promise រួចរាល់ |
| `fetch(url)` | ផ្ញើសំណើ HTTP និងត្រឡប់ Promise នៃ `Response` |
| `response.ok` | `true` បើលេខកូដ HTTP ចន្លោះ 200–299 |
| `response.json()` | អាន និងបម្លែង JSON (ក៏ត្រឡប់ Promise ដែរ!) |
| `try { ... } catch (err)` | ចាប់យក Error ដោយសុវត្ថិភាព |

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **Tip:** អ្នកអាចប្រើ `await` បានតែក្នុង `async` function (ឬកម្រិតកំពូលនៃ ES module) ប៉ុណ្ណោះ។

> **Tip:** កុំភ្លេច `await` មុន `response.json()`! បើភ្លេច អ្នកនឹងទទួលបាន `Promise { <pending> }` ជំនួសទិន្នន័យពិត។

> **Tip:** `fetch()` បរាជ័យតែពេលដាច់អ៊ីនធឺណិតប៉ុណ្ណោះ។ កំហុស `404` ឬ `500` នៅតែចាត់ទុកថាជោគជ័យ—ដូច្នេះត្រូវពិនិត្យ `if (!response.ok) throw new Error(...)` ជានិច្ច។

---

## លំហាត់អនុវត្ត
សរសេរ `async` function ឈ្មោះ `fetchTodos()` ដែល៖
១. ទាញទិន្នន័យពី `https://jsonplaceholder.typicode.com/todos?_limit=5` នៅក្នុង `try / catch`។
២. ពិនិត្យ `if (!response.ok)` ហើយបោះ Error បើបរាជ័យ។
៣. បម្លែង JSON រួចប្រើ `.forEach()` (ឬ `for...of`) ដើម្បីបង្ហាញ `title` នៃ todo នីមួយៗ។
៤. ហៅ `fetchTodos()` ហើយសាកល្បងក្នុង Browser Console!
