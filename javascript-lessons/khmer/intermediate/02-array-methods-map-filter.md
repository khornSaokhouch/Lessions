# កម្រិតមធ្យម ០២: Array Methods (`map`, `filter`, `reduce`)

## ពន្យល់ឱ្យងាយយល់
ជំនួសឱ្យការសរសេរ `for` loop វែងៗរាល់ពេលធ្វើការជាមួយបញ្ជី JavaScript ផ្តល់ជូន Methods ដ៏មានអានុភាព៖
- **`map()`**: បម្លែងគ្រប់ធាតុទៅជាអ្វីថ្មី (ត្រឡប់ Array ថ្មីដែលមានប្រវែងស្មើដើម)។
- **`filter()`**: រក្សាទុកតែធាតុដែលឆ្លងកាត់លក្ខខណ្ឌ (ត្រឡប់ Array ថ្មី)។
- **`reduce()`**: បូកបញ្ចូលធាតុទាំងអស់ទៅជាតម្លៃតែមួយ (ដូចជាផលបូកសរុប)។

---

## ឧទាហរណ៍កូដជាជំហានៗ

### ១. ការបម្លែងធាតុដោយប្រើ `.map()`
ប្រើ `.map()` ពេលអ្នកចង់បាន Array ថ្មីពីធាតុនីមួយៗនៃ Array ដើម៖

```js
const prices = [10, 20, 30];

// គុណតម្លៃនីមួយៗនឹង 2
const doubled = prices.map((price) => price * 2);

console.log(doubled); // [20, 40, 60]
console.log(prices);  // [10, 20, 30] (Array ដើមមិនផ្លាស់ប្តូរទេ!)
```

### ២. ការចម្រាញ់ធាតុដោយប្រើ `.filter()`
ត្រឡប់ `true` ដើម្បីទុកធាតុនោះ ឬ `false` ដើម្បីរំលងវា៖

```js
const users = [
  { name: "តារា", active: true },
  { name: "បុប្ផា", active: false },
  { name: "វណ្ណា", active: true },
];

const activeUsers = users.filter((user) => user.active === true);
console.log(activeUsers); // មានតែ តារា និង វណ្ណា
```

### ៣. ការបូកសរុបដោយប្រើ `.reduce()` និងការតភ្ជាប់ Methods
អ្នកអាចតភ្ជាប់ `.filter()` និង `.reduce()` ចូលគ្នាបានយ៉ាងស្អាត៖

```js
const cart = [
  { item: "សៀវភៅ", price: 12, inStock: true },
  { item: "ប៊ិច", price: 2, inStock: false },
  { item: "កាតាប", price: 25, inStock: true },
];

const totalInStock = cart
  .filter((product) => product.inStock)            // ទុកតែទំនិញដែលមានក្នុងស្តុក
  .reduce((sum, product) => sum + product.price, 0); // ចាប់ផ្តើមបូកពី 0

console.log(totalInStock); // 37
```

---

## តារាងសង្ខេប៖ Array Methods

| Method | លទ្ធផលត្រឡប់ | កែប្រែ Array ដើមទេ? |
| :--- | :--- | :--- |
| `.map(fn)` | Array ថ្មីនៃធាតុដែលបានបម្លែង | ទេ |
| `.filter(fn)` | Array ថ្មីនៃធាតុដែល `fn` ត្រឡប់ `true` | ទេ |
| `.reduce(fn, init)` | តម្លៃតែមួយ (លេខ, Object, ។ល។) | ទេ |
| `.find(fn)` | ធាតុដំបូងដែលត្រូវគ្នា (ឬ `undefined`) | ទេ |
| `.forEach(fn)` | `undefined` (គ្រាន់តែរត់កូដលើធាតុនីមួយៗ) | ទេ |

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **Tip:** ត្រូវដាក់តម្លៃចាប់ផ្តើម (ដូចជា `0`) ជា Argument ទី ២ ក្នុង `.reduce((acc, item) => ..., 0)` ជានិច្ច។ បើគ្មានវា `.reduce()` នឹង Error លើ Array ទទេ!

> **Tip:** បើអ្នកប្រើ `{ }` ក្នុង `.map()` ឬ `.filter()` កុំភ្លេចសរសេរ `return`! បើភ្លេច `.map()` នឹងចេញ `[undefined, undefined, ...]`។

> **Tip:** ប្រើ `.find()` ជំនួស `.filter()` ពេលអ្នកត្រូវការ **ធាតុតែ ១** (ឧ. រកអ្នកប្រើតាម ID)—`.find()` ឈប់ភ្លាមពេលរកឃើញដំបូង។

---

## លំហាត់អនុវត្ត
ដោយមាន `const scores = [45, 82, 91, 60, 38, 77];`៖
១. ប្រើ `.filter()` ដើម្បីបង្កើត `passingScores` (ពិន្ទុ `>= 60`)។
២. ប្រើ `.map()` លើ `passingScores` ដើម្បីបូកបន្ថែម `5` ពិន្ទុលើកទឹកចិត្តដល់ពិន្ទុនីមួយៗ។
៣. ប្រើ `.reduce()` ដើម្បីគណនាផលបូកសរុបនៃពិន្ទុដែលបានបូកបន្ថែមរួច។
៤. បង្ហាញលទ្ធផលទាំង ៣ ដោយ `console.log()`។
