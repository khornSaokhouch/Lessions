# កម្រិតដំបូង ០៤: Path, OS និង CLI Arguments

## ពន្យល់ឱ្យងាយយល់

ពេលអ្នកបង្កើតកម្មវិធី Node.js ដែលដំណើរការលើកុំព្យូទ័រផ្សេងៗគ្នា (ដូចជា Windows, macOS, ឬ Linux) អ្នកនឹងជួបបញ្ហាដូចជា របៀបសរសេរទីតាំងឯកសារខុសគ្នា (Windows ប្រើ `\` ចំណែក macOS/Linux ប្រើ `/`)។
- **`path` module**: ជួយតភ្ជាប់ទីតាំងឯកសារឱ្យត្រូវតាមប្រព័ន្ធប្រតិបត្តិការដោយស្វ័យប្រវត្តិ (មិនបាច់បារម្ភរឿង `/` ឬ `\` ទេ)។
- **`os` module**: ផ្តល់ព័ត៌មានអំពីកុំព្យូទ័រដែលកំពុងដំណើរការកម្មវិធី ដូចជា ប្រព័ន្ធប្រតិបត្តិការ CPU ឬទំហំ Memory។
- **CLI Arguments (`process.argv`)**: ស្រមៃថាអ្នកវាយពាក្យបញ្ជាក្នុង Terminal ដូចជា `node greet.js សុខា`។ ពាក្យ `"សុខា"` ដែលអ្នកបញ្ជូនចូលតាម Terminal នោះហើយគឺជា **CLI Argument** ដែលជួយឱ្យកម្មវិធីរបស់អ្នកអាចទទួលទិន្នន័យពីអ្នកប្រើប្រាស់ដោយផ្ទាល់។

---

## ឧទាហរណ៍កូដជាជំហានៗ

### ឧទាហរណ៍ទី ១: ការប្រើប្រាស់ `path` និង `os` Modules

`path` និង `os` គឺជា Built-in Modules របស់ Node.js ដូច្នេះអ្នកអាច `import` មកប្រើបានភ្លាមៗដោយមិនបាច់ដំឡើងអ្វីបន្ថែមឡើយ៖

```js
// system-info.js
import path from "path";
import os from "os";

// ១. ព័ត៌មានអំពីប្រព័ន្ធ (OS)
console.log("ប្រព័ន្ធប្រតិបត្តិការ:", os.platform()); // ឧ. darwin, win32, linux
console.log("ឈ្មោះអ្នកប្រើប្រាស់:", os.userInfo().username);
console.log("ចំនួន CPU Cores:", os.cpus().length);

// គណនាទំហំ RAM សេសសល់គិតជា GB
const freeRamGB = (os.freemem() / 1024 / 1024 / 1024).toFixed(2);
console.log(`RAM នៅសល់: ${freeRamGB} GB`);

// ២. ការតភ្ជាប់ផ្លូវឯកសារដោយសុវត្ថិភាព (path)
const filePath = path.join("data", "users", "notes.json");
console.log("ផ្លូវឯកសារ:", filePath);

// ទាញយកឈ្មោះឯកសារ និងកន្ទុយឯកសារ
console.log("ឈ្មោះឯកសារ:", path.basename(filePath)); // notes.json
console.log("កន្ទុយឯកសារ:", path.extname(filePath));  // .json
```

### ឧទាហរណ៍ទី ២: ការអានពាក្យបញ្ជាពី Terminal (`process.argv`)

`process.argv` គឺជា Array ដែលផ្ទុកពាក្យទាំងអស់ដែលអ្នកវាយក្នុង Terminal៖
- `process.argv[0]` = ទីតាំងកម្មវិធី `node`
- `process.argv[1]` = ទីតាំងឯកសារ `.js` ដែលកំពុងរត់
- `process.argv[2]` ឡើងទៅ = តម្លៃដែលអ្នកបញ្ជូនចូល!

```js
// greet.js
// ដំណើរការក្នុង Terminal: node greet.js ដារ៉ា Khmer
const name = process.argv[2] || "ភ្ញៀវ";
const lang = process.argv[3] || "Khmer";

if (lang === "EN") {
  console.log(`Hello ${name}! Welcome to Node.js CLI.`);
} else {
  console.log(`សួស្តី ${name}! សូមស្វាគមន៍មកកាន់ Node.js CLI។`);
}
```

### ឧទាហរណ៍ទី ៣: បង្កើតម៉ាស៊ីនគិតលេខ CLI ដោយប្រើ `process.argv`

តម្លៃដែលទទួលបានពី `process.argv` តែងតែជា **String** ជានិច្ច។ ដូច្នេះបើចង់គណនាលេខ ត្រូវបម្លែងវាដោយ `Number(...)` ជាមុនសិន៖

```js
// calc.js
// ដំណើរការ: node calc.js add 10 5
const [, , operation, num1Str, num2Str] = process.argv;

const num1 = Number(num1Str);
const num2 = Number(num2Str);

// ពិនិត្យមើលថាតើអ្នកប្រើប្រាស់បញ្ចូលលេខត្រឹមត្រូវឬអត់
if (!operation || Number.isNaN(num1) || Number.isNaN(num2)) {
  console.log("របៀបប្រើ: node calc.js <add|sub|mul> <លេខ១> <លេខ២>");
  process.exit(1); // បញ្ឈប់កម្មវិធីដោយកូដ Error
}

if (operation === "add") {
  console.log(`លទ្ធផល: ${num1 + num2}`);
} else if (operation === "sub") {
  console.log(`លទ្ធផល: ${num1 - num2}`);
} else if (operation === "mul") {
  console.log(`លទ្ធផល: ${num1 * num2}`);
} else {
  console.log("ប្រមាណវិធីមិនត្រឹមត្រូវ! សូមប្រើ add, sub, ឬ mul។");
}
```

---

## សេចក្តីសង្ខេបគោលគំនិតសំខាន់ៗ

- **`path.join(...)`**: តភ្ជាប់ឈ្មោះថត និងឯកសារឱ្យត្រូវតាម OS (Windows/Mac/Linux)។
- **`path.resolve(...)`**: បម្លែងផ្លូវឯកសារទៅជា Absolute Path ពេញលេញ។
- **`import.meta.dirname`** *(Node 20.11+)*: ទាញយកទីតាំងថតបច្ចុប្បន្ននៃឯកសារ ESM ដែលកំពុងរត់។
- **`os.platform()` / `os.freemem()`**: មើលប្រភេទ OS និងទំហំ RAM ទំនេរ។
- **`process.argv`**: Array នៃ Arguments ពី Terminal (ទិន្នន័យអ្នកប្រើប្រាស់ចាប់ផ្តើមពី Index `2`)។
- **`process.exit(1)`**: បញ្ឈប់កម្មវិធីភ្លាមៗនៅពេលមានកំហុស (កូដ `0` មានន័យថាជោគជ័យ, `1` មានន័យថាបរាជ័យ)។

---

## កំហុសឆ្គងញឹកញាប់ និងគន្លឹះ (Common Mistakes / Tips)

> **Tip:** ប្រើ `path.join()` ជានិច្ចជំនួសឱ្យការតភ្ជាប់ String ដោយ `"folder/" + "file.txt"` ដើម្បីឱ្យកូដរបស់អ្នកដំណើរការបានល្អទាំងលើ Windows និង macOS/Linux។

- **កំហុសទី ១: ភ្លេចបម្លែង `process.argv` ទៅជាលេខ**
  - ប្រសិនបើអ្នកសរសេរ `process.argv[2] + process.argv[3]` សម្រាប់ `5` និង `3` លទ្ធផលនឹងចេញ `"53"` ជំនួសឱ្យ `8`! ត្រូវប្រើ `Number()` ជានិច្ច។
- **កំហុសទី ២: ច្រឡំ Index នៃ `process.argv`**
  - អ្នកចាប់ផ្តើមដំបូងតែងតែប្រើ `process.argv[0]` ឬ `process.argv[1]` ដោយគិតថាវាជា Argument ដំបូង។ ចងចាំថា Argument របស់អ្នកប្រើប្រាស់ចាប់ផ្តើមពី **`process.argv[2]`**។
- **កំហុសទី ៣: ប្រើ `__dirname` នៅក្នុង ES Modules (`"type": "module"`)**
  - `__dirname` មានតែនៅក្នុង CommonJS ចាស់ប៉ុណ្ណោះ។ ក្នុង Node.js ESM ទំនើប (v20.11+) សូមប្រើ `import.meta.dirname` ជំនួសវិញ។

---

## លំហាត់អនុវត្ត

1. បង្កើតឯកសារ `cli-notes.js` ដែលទទួលឈ្មោះឯកសារ និងសារពី Terminal ឧទាហរណ៍៖ `node cli-notes.js my-note.txt "រៀន Node.js"`។
2. ប្រើ `path.join("notes", fileName)` ដើម្បីបង្កើតផ្លូវឯកសារនៅក្នុងថត `notes` (ប្រើ `mkdir("notes", { recursive: true })` ពី `fs/promises` ដើម្បីបង្កើតថតបើមិនទាន់មាន)។
3. រក្សាទុកសារទៅក្នុងឯកសារនោះដោយប្រើ `writeFile` រួចបង្ហាញសារបញ្ជាក់ជាមួយផ្លូវឯកសារពេញលេញ (`path.resolve(...)`)។
4. បន្ថែមការត្រួតពិនិត្យ៖ ប្រសិនបើអ្នកប្រើប្រាស់ភ្លេចបញ្ចូលឈ្មោះឯកសារ ឬសារ សូមបង្ហាញរបៀបប្រើត្រឹមត្រូវ រួចហៅ `process.exit(1)`។
