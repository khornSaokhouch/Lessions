# កម្រិតខ្ពស់ ០២: ES6 Modules និង Classes

## ពន្យល់ឱ្យងាយយល់
ពេលគម្រោងរបស់អ្នកធំឡើង ការដាក់កូដទាំងអស់ក្នុងឯកសារតែមួយពិបាកគ្រប់គ្រងណាស់។ **ES6 Modules** អនុញ្ញាតឱ្យអ្នកបំបែកកូដជាឯកសារផ្សេងៗដោយប្រើ `export` និង `import`។ **Classes** ផ្តល់នូវពុម្ពគំរូ (Blueprint) ស្អាតសម្រាប់បង្កើត Objects ដែលមាន Properties និង Methods ដូចគ្នា (ដូចជាគំរូ `User` ឬ `Product`)។

---

## ឧទាហរណ៍កូដជាជំហានៗ

### ១. ការ Export និង Import Modules
បំបែកកូដជំនួយទៅក្នុង `math.js` ហើយនាំចូលប្រើក្នុង `main.js`៖

```js
// math.js
export const PI = 3.14159;

export function add(a, b) {
  return a + b;
}

export default function multiply(a, b) {
  return a * b;
}
```

```js
// main.js
import multiply, { PI, add } from "./math.js";

console.log(add(2, 3));      // 5
console.log(multiply(4, 5)); // 20
console.log(PI);             // 3.14159
```

### ២. ការបង្កើតពុម្ពគំរូដោយប្រើ `class`
`class` ប្រើ `constructor()` ដើម្បីកំណត់តម្លៃដំបូង និង Methods សម្រាប់សកម្មភាពរួម៖

```js
class Student {
  constructor(name, grade) {
    this.name = name;
    this.grade = grade;
  }

  introduce() {
    return `សួស្តី, ខ្ញុំឈ្មោះ ${this.name} រៀនថ្នាក់ទី ${this.grade}។`;
  }
}

const s1 = new Student("សុខា", 12);
console.log(s1.introduce());
```

### ៣. ការស្នងមរតក (Inheritance) ដោយ `extends` និង `super`
Class កូនអាចទទួលយកលក្ខណៈទាំងអស់ពី Class មេ ហើយបន្ថែម ឬកែប្រែមុខងារខ្លួនឯង៖

```js
class Animal {
  constructor(name) {
    this.name = name;
  }
  speak() {
    return `${this.name} បញ្ចេញសំឡេង។`;
  }
}

class Dog extends Animal {
  speak() {
    return `${this.name} ព្រុស!`;
  }
}

const dog = new Dog("Rex");
console.log(dog.speak()); // Rex ព្រុស!
```

---

## តារាងសង្ខេប៖ Modules និង Classes

| ទម្រង់ | មុខងារ |
| :--- | :--- |
| `export const x = ...` | Named export (នាំចូលដោយ `{ x }`) |
| `export default ...` | Default export (មានតែ ១ ក្នុងមួយឯកសារ) |
| `import { x } from "./file.js"` | នាំចូល Named exports |
| `class Name { constructor() {} }` | កំណត់ពុម្ពគំរូ Object |
| `new Name(...)` | បង្កើត Object ថ្មីពី Class |
| `extends` / `super()` | ស្នងមរតកពី Class មេ / ហៅ Constructor មេ |

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **Tip:** ក្នុង Browser ត្រូវដាក់ `<script type="module" src="main.js"></script>` ទើប `import` / `export` ដំណើរការ។ ម្យ៉ាងទៀត Modules ត្រូវបើកតាម Local server (ដូចជា Live Server) មិនមែន `file://` ទេ។

> **Tip:** ត្រូវសរសេរកន្ទុយ `.js` ជានិច្ចពេល Import ក្នុង Browser (ឧ. `"./math.js"`, មិនមែន `"./math"` ទេ)។

> **Tip:** ក្នុង `constructor` របស់ Class កូន អ្នកត្រូវហៅ `super(...)` មុនពេលប្រើ `this`។

---

## លំហាត់អនុវត្ត
១. បង្កើត `utils.js` ហើយ Export function `formatCurrency(amount)` ដែលត្រឡប់ `` `$${amount.toFixed(2)}` ``។
២. បង្កើត `product.js` ដែលមាន `Product` class (`name`, `price`, និង `describe()` method)។
៣. ក្នុង `app.js` នាំចូលទាំងពីរ បង្កើត `new Product("Laptop", 799)` ហើយបង្ហាញការពិពណ៌នាជាមួយតម្លៃដែលបាន Format។
