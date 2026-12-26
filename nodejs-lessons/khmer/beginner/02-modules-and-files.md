# កម្រិតដំបូង ០២: Modules និង File System (`fs`)

## ពន្យល់ឱ្យងាយយល់

ពេលអ្នកសរសេរកម្មវិធីធំឡើងៗ អ្នកមិនអាចដាក់កូដរាប់ពាន់បន្ទាត់នៅក្នុងឯកសារតែមួយ (`index.js`) បានទេ ព្រោះវានឹងពិបាកអាន និងពិបាកកែសម្រួល។ ដូច្នេះយើងត្រូវបំបែកកូដជាផ្នែកតូចៗតាមមុខងារ ដូចជា **Modules** ដែរ។

ស្រមៃថា **Modules** គឺដូចជា **ប្រអប់ឧបករណ៍** ផ្សេងៗគ្នា៖ ប្រអប់មួយសម្រាប់គណនាលេខ (`math.js`) ប្រអប់មួយទៀតសម្រាប់គ្រប់គ្រងអ្នកប្រើប្រាស់ (`users.js`)។ ពេលត្រូវការប្រើ អ្នកគ្រាន់តែ `import` វាមកប្រើប៉ុណ្ណោះ!

ចំណែក **File System (`fs`)** គឺជា Module ស្រាប់របស់ Node.js ដែលអនុញ្ញាតឱ្យកម្មវិធីរបស់អ្នក **អាន សរសេរ បង្កើត ឬលុបឯកសារ** នៅលើ Hard Disk របស់កុំព្យូទ័រ (ដូចជាឯកសារ `.txt` ឬ `.json`)។ យើងប្រើ `fs/promises` ព្រោះវាអាចប្រើជាមួយ `async`/`await` ដែលទំនើប និងងាយស្រួលអាន។

---

## ឧទាហរណ៍កូដជាជំហានៗ

### ឧទាហរណ៍ទី ១: បង្កើត និងប្រើប្រាស់ Module ផ្ទាល់ខ្លួន (`export` / `import`)

បង្កើតឯកសារ `math.js` ដើម្បីផ្ទុកអនុគមន៍គណនាលេខ៖

```js
// math.js
// ប្រើ export ដើម្បីអនុញ្ញាតឱ្យឯកសារផ្សេងទាញយកទៅប្រើបាន
export function add(a, b) {
  return a + b;
}

export function multiply(a, b) {
  return a * b;
}

// អ្នកក៏អាច export អថេរថេរ (constant) បានដែរ
export const PI = 3.14159;
```

បន្ទាប់មក បង្កើត `index.js` ដើម្បីហៅអនុគមន៍ពី `math.js` មកប្រើ៖

```js
// index.js
// ត្រូវដាក់កន្ទុយ .js ជានិច្ចពេល import ឯកសារផ្ទាល់ខ្លួនក្នុង Node.js ESM
import { add, multiply, PI } from "./math.js";

console.log("២ + ៣ =", add(2, 3));
console.log("៤ x ៥ =", multiply(4, 5));
console.log("តម្លៃ PI =", PI);
```

### ឧទាហរណ៍ទី ២: ការសរសេរ និងអានឯកសារអត្ថបទ (`fs/promises`)

Node.js ផ្តល់ជូន `fs/promises` សម្រាប់ធ្វើការជាមួយឯកសារដោយមិនធ្វើឱ្យកម្មវិធីគាំង៖

```js
// file-demo.js
import { writeFile, readFile, appendFile } from "fs/promises";

// ១. សរសេរអត្ថបទថ្មីទៅក្នុង note.txt (បើមានរួច វានឹងសរសេរជាន់ពីលើ)
await writeFile("note.txt", "សួស្តីពី Node.js!\n", "utf-8");

// ២. បន្ថែមអត្ថបទនៅខាងចុងឯកសារដោយមិនលុបរបស់ចាស់
await appendFile("note.txt", "នេះជាបន្ទាត់ទី ២។\n", "utf-8");

// ៣. អានខ្លឹមសារទាំងអស់ពី note.txt
const content = await readFile("note.txt", "utf-8");
console.log("ខ្លឹមសារឯកសារ៖\n" + content);
```

### ឧទាហរណ៍ទី ៣: រក្សាទុក និងអានទិន្នន័យ JSON

ជាទូទៅ Backend ត្រូវរក្សាទុកទិន្នន័យជា **JSON** (JavaScript Object Notation)។ យើងប្រើ `JSON.stringify()` ដើម្បីបម្លែង Array/Object ទៅជាអត្ថបទ និង `JSON.parse()` ដើម្បីបម្លែងត្រឡប់មកវិញ៖

```js
// json-demo.js
import { writeFile, readFile } from "fs/promises";

const users = [
  { id: 1, name: "ដារ៉ា", role: "Admin" },
  { id: 2, name: "បុប្ផា", role: "User" },
];

// បម្លែងជា JSON ដែលមានទម្រង់ស្អាត (ដកឃ្លា 2 spaces) រួចរក្សាទុក
await writeFile("users.json", JSON.stringify(users, null, 2), "utf-8");
console.log("បានរក្សាទុក users.json ដោយជោគជ័យ!");

// អានឯកសារ JSON មកវិញ រួចបម្លែងជា JavaScript Array
const rawData = await readFile("users.json", "utf-8");
const parsedUsers = JSON.parse(rawData);

console.log("អ្នកប្រើប្រាស់ទី ១:", parsedUsers[0].name);
```

---

## សេចក្តីសង្ខេបគោលគំនិតសំខាន់ៗ

- **`export` / `import`**: ប្រើសម្រាប់ចែករំលែកកូដរវាងឯកសារផ្សេងៗគ្នា (ESM)។
- **`fs/promises`**: Module របស់ Node.js សម្រាប់អាន/សរសេរឯកសារដោយប្រើ `await`។
- **`readFile(path, "utf-8")`**: អានឯកសារជាអត្ថបទ (បើមិនដាក់ `"utf-8"` វានឹងត្រឡប់ជា `Buffer` ជំនួសវិញ)។
- **`writeFile(path, data)`**: បង្កើត ឬសរសេរជាន់លើឯកសារ។
- **`appendFile(path, data)`**: បន្ថែមទិន្នន័យនៅខាងចុងឯកសារដែលមានស្រាប់។
- **`JSON.stringify(obj, null, 2)`**: បម្លែង Object/Array ទៅជា JSON String ដែលងាយអាន។
- **`JSON.parse(str)`**: បម្លែង JSON String ត្រឡប់ទៅជា Object/Array វិញ។

---

## កំហុសឆ្គងញឹកញាប់ និងគន្លឹះ (Common Mistakes / Tips)

> **Tip:** កុំភ្លេចដាក់ `"utf-8"` ជា Argument ទី ២ ក្នុង `readFile("file.txt", "utf-8")` ដើម្បីទទួលបានអត្ថបទធម្មតាជំនួសឱ្យ `<Buffer 48 65 ...>`។

- **កំហុសទី ១: ភ្លេចកន្ទុយ `.js` ពេល `import`**
  - នៅក្នុង Node.js ES Modules ការសរសេរ `import { add } from "./math"` នឹង Error (`ERR_MODULE_NOT_FOUND`)។ ត្រូវសរសេរពេញថា `import { add } from "./math.js"` ជានិច្ច។
- **កំហុសទី ២: អានឯកសារដែលមិនទាន់មាន (`ENOENT`)**
  - បើអ្នកហៅ `readFile("missing.json", "utf-8")` ហើយឯកសារនោះមិនមានទេ កម្មវិធីនឹងគាំង។ គួរប្រើ `try / catch` ដើម្បីដោះស្រាយករណីរកឯកសារមិនឃើញ។
- **កំហុសទី ៣: ភ្លេច `await` នៅមុខ `writeFile` ឬ `readFile`**
  - ព្រោះ `fs/promises` ដំណើរការជា Asynchronous បើភ្លេច `await` អ្នកនឹងទទួលបាន `Promise { <pending> }` ជំនួសឱ្យខ្លឹមសារឯកសារ។

---

## លំហាត់អនុវត្ត

1. បង្កើតឯកសារ `storage.js` ដែលមានអនុគមន៍ `saveTasks(tasks)` និង `loadTasks()` សម្រាប់រក្សាទុក និងអានទិន្នន័យពី `tasks.json` (ប្រើ `try/catch` ក្នុង `loadTasks()` ដើម្បីត្រឡប់ `[]` ប្រសិនបើឯកសារមិនទាន់មាន)។
2. បង្កើត `app.js` ហើយ `import` អនុគមន៍ទាំងពីរពី `./storage.js`។
3. នៅក្នុង `app.js` សាកល្បងរក្សាទុក Array `["រៀន Node.js", "បង្កើត API", "អនុវត្តលំហាត់"]` ទៅក្នុង `tasks.json`។
4. អានទិន្នន័យពី `tasks.json` មកវិញ រួចប្រើ `.forEach()` ដើម្បីបង្ហាញកិច្ចការនីមួយៗជាមួយលេខរៀងនៅក្នុង Terminal។
