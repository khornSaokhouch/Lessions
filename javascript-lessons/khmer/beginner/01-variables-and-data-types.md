# កម្រិតដំបូង ០១: អថេរ និងប្រភេទទិន្នន័យ

## ពន្យល់ឱ្យងាយយល់
**អថេរ (Variable)** ប្រៀបដូចជាប្រអប់ផ្ទុកទិន្នន័យដែលមានស្លាកឈ្មោះ (ដូចជា ឈ្មោះ ពិន្ទុ ឬស្ថានភាពពិត/មិនពិត) ដើម្បីឱ្យកម្មវិធីយកមកប្រើ ឬកែប្រែនៅពេលក្រោយ។ **ប្រភេទទិន្នន័យ (Data Types)** ប្រាប់ថាទិន្នន័យក្នុងប្រអប់នោះជាអ្វី—អក្សរ លេខ Boolean ឬទទេ។

---

## ឧទាហរណ៍កូដជាជំហានៗ

### ១. ការប្រកាសអថេរដោយប្រើ `const` និង `let`
ក្នុង JavaScript សម័យថ្មី សូមប្រើ `const` ជាលំនាំដើម (សម្រាប់តម្លៃមិនផ្លាស់ប្តូរ) និងប្រើ `let` តែពេលតម្លៃត្រូវកែប្រែនៅពេលក្រោយ៖

```js
const studentName = "Alex"; // មិនអាចប្តូរតម្លៃបានទេ
let score = 10;             // អាចកែប្រែតម្លៃបាន

score = 15;                 // ដំណើរការ! score ឥឡូវគឺ 15
// studentName = "Sam";     // Error! មិនអាចប្តូរតម្លៃ const បានទេ

console.log(studentName, score); // លទ្ធផល៖ Alex 15
```

### ២. ប្រភេទទិន្នន័យមូលដ្ឋាន (Primitive Data Types)
អ្នកអាចពិនិត្យប្រភេទនៃតម្លៃណាមួយដោយប្រើ `typeof`៖

```js
const greeting = "សួស្តី!";  // String (អក្សរក្នុងសញ្ញាធ្មេញកណ្តុរ)
const age = 21;               // Number (លេខគត់ ឬទសភាគ)
const isOnline = true;        // Boolean (true ឬ false)
let middleName;               // Undefined (ប្រកាសហើយ តែមិនទាន់មានតម្លៃ)
const selectedItem = null;    // Null (ទទេដោយចេតនា)

console.log(typeof greeting);     // "string"
console.log(typeof age);          // "number"
console.log(typeof isOnline);     // "boolean"
console.log(typeof middleName);   // "undefined"
```

### ៣. Template Literals (ការភ្ជាប់អក្សរ និងអថេរ)
ប្រើសញ្ញា `` ` `` (Backticks) និង `${...}` ដើម្បីដាក់អថេរចូលក្នុងអក្សរយ៉ាងស្អាត៖

```js
const firstName = "តារា";
const lessonsDone = 3;

const message = `សួស្តី ${firstName}, អ្នកបានរៀនចប់ ${lessonsDone} មេរៀនហើយ!`;
console.log(message);
```

---

## តារាងសង្ខេប៖ អថេរ និងប្រភេទទិន្នន័យ

| ពាក្យគន្លឹះ / ប្រភេទ | អត្ថន័យ | ឧទាហរណ៍ |
| :--- | :--- | :--- |
| `const` | តម្លៃថេរ (មិនអាចប្តូរតម្លៃ) | `const pi = 3.14;` |
| `let` | អថេរដែលអាចប្តូរតម្លៃបាន | `let count = 0;` |
| `String` | អក្សរក្នុង `"..."` ឬ `'...'` | `"កម្ពុជា"` |
| `Number` | លេខគត់ ឬទសភាគ | `42`, `9.5` |
| `Boolean` | តម្លៃតក្ក (ពិត ឬ មិនពិត) | `true`, `false` |
| `undefined` | អថេរដែលមិនទាន់កំណត់តម្លៃ | `let x;` |
| `null` | តម្លៃទទេដោយចេតនា | `let user = null;` |

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **Tip:** កុំប្រើ `var` ក្នុង JavaScript សម័យថ្មី។ ប្រើ `const` ជាមុនជានិច្ច ហើយប្តូរទៅ `let` តែពេលត្រូវការកែតម្លៃ។

> **Tip:** ប្រយ័ត្នសញ្ញាធ្មេញកណ្តុរ! `"10"` ជា **String** ចំណែក `10` ជា **Number**។ `"10" + 5` នឹងចេញ `"105"` មិនមែន `15` ទេ!

> **Tip:** ក្នុង JavaScript `typeof null` ត្រឡប់ `"object"` ដោយសារកំហុសប្រវត្តិសាស្ត្ររបស់ភាសា—ទោះបី `null` ជាតម្លៃទទេក៏ដោយ។

---

## លំហាត់អនុវត្ត
បើក Browser Console (ឬឯកសារ `.js` ជាមួយ Node.js) ហើយអនុវត្ត៖
១. បង្កើតអថេរ `const` ឈ្មោះ `myName` ដាក់ឈ្មោះរបស់អ្នក (String)។
២. បង្កើតអថេរ `let` ឈ្មោះ `points` ចាប់ផ្តើមពី `0` (Number)។
៣. បង្កើតអថេរ `const` ឈ្មោះ `isLearning` កំណត់ជា `true` (Boolean)។
៤. បូក `25` ទៅឱ្យ `points` (`points = points + 25;`)។
៥. ប្រើ Template literal `` `...` `` ជាមួយ `console.log` ដើម្បីបង្ហាញ៖ `"Alex has 25 points. Learning: true"`។
