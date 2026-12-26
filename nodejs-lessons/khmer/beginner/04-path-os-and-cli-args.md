# កម្រិតដំបូង ០៤: Path, OS និង CLI Arguments

## 1. `path` និង `os` Modules
```js
import path from "path";
import os from "os";

console.log("ប្រព័ន្ធប្រតិបត្តិការ:", os.platform());
console.log("ផ្លូវឯកសារ:", path.join("folder", "notes.json"));
```

## 2. ការអានពាក្យបញ្ជាពី Terminal (`process.argv`)
```js
// ដំណើរការ: node greet.js Alex
const name = process.argv[2] || "ភ្ញៀវ";
console.log(`សួស្តី ${name}!`);
```

## លំហាត់អនុវត្ត
បង្កើតម៉ាស៊ីនគិតលេខ CLI: `node calc.js 5 3` ដែលបូកលេខទាំងពីរពី `process.argv`។
