# មេរៀនទី ២: Modules និង File System (`fs`)

## 1. ការបំបែកកូដជា Modules

ជំនួសឱ្យការសរសេរកូដទាំងអស់ក្នុងឯកសារតែមួយ អ្នកអាចបំបែកអនុគមន៍ទៅឯកសារផ្សេងៗ ហើយ `export` / `import` មកប្រើ។

### `math.js`
```js
export function add(a, b) {
  return a + b;
}

export function multiply(a, b) {
  return a * b;
}
```

### `index.js`
```js
import { add, multiply } from "./math.js";

console.log("2 + 3 =", add(2, 3));
console.log("4 * 5 =", multiply(4, 5));
```

---

## 2. ការអាន និងសរសេរឯកសារ (`fs/promises`)

Node.js មាន Modules ស្រាប់ៗជាច្រើន។ Module **`fs`** (File System) អនុញ្ញាតឱ្យអ្នកអាន និងរក្សាទុកឯកសារលើកុំព្យូទ័រ!

```js
import { writeFile, readFile } from "fs/promises";

// ១. សរសេរអក្សរចូលឯកសារ
await writeFile("note.txt", "សួស្តីពី Node.js!");
console.log("បានរក្សាទុកឯកសារ!");

// ២. អានអក្សរពីឯកសារ
const content = await readFile("note.txt", "utf-8");
console.log("ខ្លឹមសារឯកសារ:", content);
```

ដំណើរការ `node index.js` នោះអ្នកនឹងឃើញ `note.txt` កើតឡើងក្នុង Folder របស់អ្នក!

---

## លំហាត់អនុវត្ត (Mini Exercise)

1. បង្កើត Script ដែលរក្សាទុក Array `["រៀន Node.js", "បង្កើត API"]` ទៅក្នុង `tasks.json` ដោយប្រើ `JSON.stringify(tasks, null, 2)`។
2. អាន `tasks.json` មកវិញ ហើយបម្លែងទៅជា Array ដោយប្រើ `JSON.parse(content)`។
