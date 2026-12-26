# កម្រិតដំបូង ០៤: Arrays និង Objects

## ពន្យល់ឱ្យងាយយល់
ពេលអ្នកមាន **បញ្ជី** នៃធាតុជាច្រើន (ដូចជាផ្លែឈើ ឬពិន្ទុ) អ្នកផ្ទុកវាក្នុង **Array** (`[ ]`)។ ពេលអ្នកមាន **វត្ថុតែមួយដែលមានលក្ខណៈសម្បត្តិច្រើន** (ដូចជាអ្នកប្រើប្រាស់ម្នាក់ដែលមានឈ្មោះ អាយុ និងអ៊ីមែល) អ្នកផ្ទុកវាក្នុង **Object** (`{ }`)។

---

## ឧទាហរណ៍កូដជាជំហានៗ

### ១. ការប្រើប្រាស់ Arrays (`[ ]`)
Array គឺជាបញ្ជីដែលមានលំដាប់។ ចងចាំថា៖ JavaScript ចាប់ផ្តើមរាប់ពី **index `0`**!

```js
const fruits = ["ប៉ោម", "ចេក", "ស្វាយ"];

console.log(fruits[0]); // "ប៉ោម" (ធាតុទី ១)
console.log(fruits.length); // 3

// បន្ថែមនៅខាងចុង និងលុបពីខាងចុង
fruits.push("ក្រូច");  // ["ប៉ោម", "ចេក", "ស្វាយ", "ក្រូច"]
fruits.pop();          // លុប "ក្រូច" ចេញ

// រត់កាត់គ្រប់ធាតុ
for (const fruit of fruits) {
  console.log(fruit);
}
```

### ២. ការប្រើប្រាស់ Objects (`{ }`)
Object ផ្ទុកទិន្នន័យជាគូ `key: value`។ ចូលប្រើតម្លៃដោយប្រើសញ្ញាចុច (`.`):

```js
const user = {
  name: "វណ្ណា",
  age: 22,
  isMember: true,
};

console.log(user.name); // "វណ្ណា"

// កែប្រែតម្លៃចាស់ និងបន្ថែម Property ថ្មី
user.age = 23;
user.city = "ភ្នំពេញ";

console.log(user);
```

### ៣. Array នៃ Objects (ទិន្នន័យជាក់ស្តែង)
API និង Database ស្ទើរតែទាំងអស់ត្រឡប់ទិន្នន័យជា **Array នៃ Objects**៖

```js
const students = [
  { name: "តារា", score: 88 },
  { name: "សុភា", score: 95 },
];

console.log(students[1].name); // "សុភា"
```

---

## តារាងសង្ខេប៖ Arrays ទល់នឹង Objects

| លក្ខណៈ | Array `[ ]` | Object `{ }` |
| :--- | :--- | :--- |
| **គោលបំណង** | បញ្ជីធាតុមានលំដាប់ | វត្ថុតែមួយដែលមាន Properties |
| **ការទាញយកតម្លៃ** | `arr[0]` (តាម Index) | `obj.key` ឬ `obj["key"]` |
| **ទំហំ** | `arr.length` | `Object.keys(obj).length` |
| **Methods ទូទៅ** | `.push()`, `.pop()`, `.includes()` | `Object.keys()`, `Object.values()` |

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **Tip:** Index នៃ Array ចាប់ផ្តើមពី **`0`** មិនមែន `1` ទេ! ធាតុចុងក្រោយក្នុង Array គឺតែងតែជា `arr[arr.length - 1]`។

> **Tip:** ទោះបី Array ឬ Object ប្រកាសដោយ `const` ក៏ដោយ អ្នកនៅតែអាចកែធាតុខាងក្នុងវាបាន (ឧ. `fruits.push("គូលែន")` ឬ `user.age = 24`)។ `const` ហាមតែការប្តូរអថេរទាំងមូល (`fruits = []`) ប៉ុណ្ណោះ។

> **Tip:** ប្រើ **Destructuring** ដើម្បីទាញតម្លៃចេញយ៉ាងខ្លី៖ `const { name, age } = user;` បង្កើតអថេរ `name` និង `age` ក្នុងមួយបន្ទាត់!

---

## លំហាត់អនុវត្ត
បង្កើតបញ្ជីទំនិញខ្នាតតូច៖
១. បង្កើត Object `phone` ដែលមាន `brand`, `model`, `price`, និង `inStock: true`។
២. កែប្រែ `phone.price` ទៅជាតម្លៃបញ្ចុះតម្លៃ។
៣. បង្កើត Array `cart` ដែលមាន Object ទំនិញ ២ (នីមួយៗមាន `name` និង `price`)។
៤. ប្រើ `for...of` loop ដើម្បីបង្ហាញ `name` និង `price` នៃទំនិញនីមួយៗពី `cart`។
