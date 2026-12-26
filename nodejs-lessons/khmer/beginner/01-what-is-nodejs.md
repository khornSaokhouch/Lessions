# កម្រិតដំបូង ០១: តើ Node.js ជាអ្វី និងការដំឡើង

## ពន្យល់ឱ្យងាយយល់

ស្រមៃថា **JavaScript** គឺជាភាសាដែលពីមុនចេះនិយាយតែនៅក្នុង **Web Browser** (ដូចជា Chrome, Safari, Firefox) ប៉ុណ្ណោះ ដើម្បីធ្វើឱ្យគេហទំព័រមានចលនា ឬចុចប៊ូតុងបាន។ ប៉ុន្តែនៅពេលដែលអ្នកចង់បង្កើតកម្មវិធីនៅខាងក្រោយឆាក (**Backend** / **Server**) ដូចជា ការរក្សាទុកទិន្នន័យ ការអានឯកសារ ឬការបង្កើត API សម្រាប់ទូរស័ព្ទ និងគេហទំព័រប្រើប្រាស់ JavaScript នៅក្នុង Browser មិនអាចធ្វើបានទេ។

**Node.js** គឺជា "ម៉ាស៊ីន" (Runtime Environment) ដែលយកម៉ាស៊ីន V8 របស់ Google Chrome មកដាក់នៅខាងក្រៅ Browser ដើម្បីឱ្យ **JavaScript អាចដំណើរការផ្ទាល់នៅលើកុំព្យូទ័រ ឬ Server** បាន។

និយាយឱ្យងាយយល់៖
- **Browser JavaScript** = ចុងភៅដែលធ្វើការតែនៅក្នុងផ្ទះបាយនៃគេហទំព័រ (បង្ហាញ UI, ចុចប៊ូតុង)។
- **Node.js** = អ្នកគ្រប់គ្រងភោជនីយដ្ឋាននៅខាងក្រោយឆាក (ទទួលការបញ្ជាទិញ, បើកទូទឹកកកអាន/សរសេរទិន្នន័យ, ផ្ញើម្ហូបទៅភ្ញៀវ)។

ជាមួយ Node.js អ្នកអាចប្រើភាសា JavaScript តែមួយគត់ដើម្បីសរសេរទាំង Frontend និង Backend!

---

## ឧទាហរណ៍កូដជាជំហានៗ

### ឧទាហរណ៍ទី ១: ពិនិត្យមើលការដំឡើង Node.js និង npm

មុនពេលចាប់ផ្តើមសរសេរកូដ សូមបើក Terminal (Command Prompt / PowerShell / macOS Terminal) ហើយវាយពាក្យបញ្ជាខាងក្រោមដើម្បីពិនិត្យថា Node.js និង `npm` (Node Package Manager) បានដំឡើងរួចហើយឬនៅ៖

```bash
# ពិនិត្យ Version របស់ Node.js (គួរតែជា v18, v20 ឬ v22 ឡើងទៅ)
node -v

# ពិនិត្យ Version របស់ npm (ឧបករណ៍សម្រាប់ដំឡើង Packages/Libraries)
npm -v
```

### ឧទាហរណ៍ទី ២: កម្មវិធី Node.js ដំបូង (`index.js`)

បង្កើតឯកសារឈ្មោះ `index.js` រួចសរសេរកូដ JavaScript ធម្មតា។ ចំណាំថា Node.js មិនមាន `document` ឬ `window` ដូច Browser ទេ ប៉ុន្តែមាន `console.log()` និង `process` សម្រាប់ធ្វើការជាមួយប្រព័ន្ធកុំព្យូទ័រ។

```js
// កំណត់អថេរឈ្មោះអ្នកប្រើប្រាស់
const name = "សុខា";
const currentHour = new Date().getHours();

// បង្ហាញសារស្វាគមន៍នៅក្នុង Terminal
console.log(`សួស្តី ${name}! សូមស្វាគមន៍មកកាន់ Node.js!`);
console.log(`ម៉ោងបច្ចុប្បន្នគឺ៖ ${currentHour} នាទី`);

// បង្ហាញ Version របស់ Node.js ដែលកំពុងដំណើរការ
console.log("Node.js Version:", process.version);
```

ដើម្បីដំណើរការឯកសារនេះ សូមវាយក្នុង Terminal៖

```bash
node index.js
```

### ឧទាហរណ៍ទី ៣: បង្កើត `package.json` និងបើកប្រើ Modern ESM (`import`/`export`)

រាល់គម្រោង Node.js ទំនើបគួរតែមានឯកសារ `package.json` ដែលប្រៀបដូចជា "អត្តសញ្ញាណប័ណ្ណ" របស់គម្រោង។ ដំណើរការពាក្យបញ្ជានេះក្នុងថតគម្រោង៖

```bash
# បង្កើត package.json ដោយស្វ័យប្រវត្តិ
npm init -y
```

បន្ទាប់មក បើកឯកសារ `package.json` ហើយបន្ថែម `"type": "module"` ដើម្បីឱ្យ Node.js ស្គាល់ពាក្យ `import` និង `export` ទំនើប (ES Modules)៖

```json
{
  "name": "my-first-node-app",
  "version": "1.0.0",
  "type": "module",
  "main": "index.js",
  "scripts": {
    "start": "node index.js"
  }
}
```

ឥឡូវនេះ អ្នកអាចដំណើរការកម្មវិធីបានដោយវាយ `npm start` ជំនួសឱ្យ `node index.js`!

---

## សេចក្តីសង្ខេបគោលគំនិតសំខាន់ៗ

| ពាក្យបច្ចេកទេស / ពាក្យបញ្ជា | អត្ថន័យ និងការប្រើប្រាស់ |
| :--- | :--- |
| **Node.js** | កម្មវិធីសម្រាប់ដំណើរការ JavaScript នៅក្រៅ Browser (លើកុំព្យូទ័រ ឬ Server) |
| **npm** | កម្មវិធីគ្រប់គ្រង Package (ដំឡើង Library ដូចជា Express, SQLite ជាដើម) |
| **`node file.js`** | ពាក្យបញ្ជាសម្រាប់ដំណើរការឯកសារ JavaScript នៅក្នុង Terminal |
| **`package.json`** | ឯកសារកំណត់ព័ត៌មានគម្រោង, scripts និងបញ្ជី Packages ដែលបានដំឡើង |
| **`"type": "module"`** | ការកំណត់ក្នុង `package.json` ដើម្បីប្រើ `import` / `export` ទំនើប (ESM) |
| **`process`** | Object ពិសេសក្នុង Node.js សម្រាប់មើលព័ត៌មានប្រព័ន្ធ និងដំណើរការកម្មវិធី |

---

## កំហុសឆ្គងញឹកញាប់ និងគន្លឹះ (Common Mistakes / Tips)

> **Tip:** ប្រើ Node.js LTS (Long Term Support) ជានិច្ចសម្រាប់គម្រោងពិតប្រាកដ ព្រោះវាមានស្ថិរភាពខ្ពស់ និងទទួលបានការគាំទ្រយូរអង្វែង។

- **កំហុសទី ១: ព្យាយាមប្រើ `document` ឬ `alert()` ក្នុង Node.js**
  - កូដដូចជា `document.getElementById(...)` ឬ `alert("Hi")` នឹង Error (`ReferenceError: document is not defined`) ព្រោះ Node.js មិនមែនជា Browser ទេ។ សូមប្រើ `console.log()` សម្រាប់បង្ហាញលទ្ធផលក្នុង Terminal។
- **កំហុសទី ២: ភ្លេចដាក់ `"type": "module"` ក្នុង `package.json`**
  - បើអ្នកប្រើ `import ... from ...` ដោយមិនបានបន្ថែម `"type": "module"` ទេ Node.js នឹងបង្ហាញ Warning ឬ Error `Cannot use import statement outside a module`។
- **កំហុសទី ៣: ដំណើរការ `node` ខុសទីតាំងថត (Directory)**
  - មុននឹងវាយ `node index.js` ត្រូវប្រាកដថា Terminal របស់អ្នកកំពុងស្ថិតនៅក្នុងថត (folder) ដែលមានឯកសារ `index.js` នោះ (ប្រើពាក្យបញ្ជា `ls` ឬ `dir` ដើម្បីពិនិត្យ)។

---

## លំហាត់អនុវត្ត

1. បង្កើតថតថ្មីមួយឈ្មោះ `lesson-01` ហើយចូលទៅក្នុងថតនោះតាម Terminal (`mkdir lesson-01 && cd lesson-01`)។
2. ដំណើរការ `npm init -y` ដើម្បីបង្កើត `package.json` រួចបន្ថែម `"type": "module"` ទៅក្នុង `package.json`។
3. បង្កើតឯកសារ `hello.js` ដែលបង្ហាញឈ្មោះរបស់អ្នក កាលបរិច្ឆេទបច្ចុប្បន្ន (`new Date().toLocaleString()`) និងប្រព័ន្ធប្រតិបត្តិការ (`process.platform`)។
4. បន្ថែម `"hello": "node hello.js"` នៅក្នុងផ្នែក `"scripts"` នៃ `package.json`។
5. សាកល្បងដំណើរការកម្មវិធីដោយវាយ `npm run hello` នៅក្នុង Terminal ហើយពិនិត្យមើលលទ្ធផល។
