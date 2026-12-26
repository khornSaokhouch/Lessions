# កម្រិតដំបូង ០២: Modules និង File System (`fs`)

## 1. ការបំបែកកូដជា Modules

`math.js`:
```js
export function add(a, b) {
  return a + b;
}
```
`index.js`:
```js
import { add } from "./math.js";
console.log("2 + 3 =", add(2, 3));
```

---

## 2. ការអាន និងសរសេរឯកសារ (`fs/promises`)

```js
import { writeFile, readFile } from "fs/promises";

await writeFile("note.txt", "សួស្តីពី Node.js!");
const content = await readFile("note.txt", "utf-8");
console.log("ខ្លឹមសារឯកសារ:", content);
```

## លំហាត់អនុវត្ត
រក្សាទុក Array `["រៀន Node.js", "បង្កើត API"]` ទៅក្នុង `tasks.json` ដោយប្រើ `JSON.stringify(tasks, null, 2)` រួចអានមកវិញដោយ `JSON.parse()`។
