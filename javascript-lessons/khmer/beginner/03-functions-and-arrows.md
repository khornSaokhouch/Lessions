# កម្រិតដំបូង ០៣: អនុគមន៍ និង Arrow Functions

## ពន្យល់ឱ្យងាយយល់
**អនុគមន៍ (Function)** គឺដូចជារូបមន្តធ្វើម្ហូបដែលប្រើឡើងវិញបាន៖ អ្នកផ្តល់គ្រឿងផ្សំ (**Parameters**) វាអនុវត្តតាមជំហាន ហើយឱ្យលទ្ធផលត្រឡប់មកវិញ (**Return value**)។ ជំនួសឱ្យការចម្លងកូដដដែលៗ អ្នកដាក់វាក្នុង Function ម្តង ហើយហៅប្រើគ្រប់ពេលដែលត្រូវការ។

---

## ឧទាហរណ៍កូដជាជំហានៗ

### ១. Function Declaration (របៀបបុរាណ)
កំណត់ Function ដោយ `function`, ដាក់ Parameters ក្នុង `( )`, ហើយបញ្ជូនលទ្ធផលមកវិញដោយ `return`៖

```js
// កំណត់ Function
function greet(name) {
  return `សួស្តី, ${name}!`;
}

// ហៅប្រើ Function ជាមួយតម្លៃខុសៗគ្នា
console.log(greet("សុខា")); // សួស្តី, សុខា!
console.log(greet("តារា")); // សួស្តី, តារា!
```

### ២. Arrow Functions (`=>`)
**Arrow functions** គឺជារបៀបសរសេរខ្លី និងទំនើប—ប្រើញឹកញាប់បំផុតក្នុង React និង JS សម័យថ្មី៖

```js
// Arrow function ធម្មតា
const add = (a, b) => {
  return a + b;
};

// សរសេរខ្លីមួយបន្ទាត់ (Implicit return — មិនបាច់ដាក់ { } និង return ទេ!)
const multiply = (a, b) => a * b;

console.log(add(4, 6));      // 10
console.log(multiply(3, 5)); // 15
```

### ៣. Default Parameters (តម្លៃលំនាំដើម)
អ្នកអាចកំណត់តម្លៃបម្រុងទុក ក្នុងករណីអ្នកហៅភ្លេចបញ្ជូនតម្លៃមក៖

```js
const calculateTotal = (price, taxRate = 0.1) => {
  return price + price * taxRate;
};

console.log(calculateTotal(100));       // 110 (ប្រើតម្លៃលំនាំដើម 0.1)
console.log(calculateTotal(100, 0.05)); // 105 (ប្រើតម្លៃថ្មី 0.05)
```

---

## តារាងសង្ខេប៖ ទម្រង់ Function

| របៀប | ទម្រង់សរសេរ | សមស្របសម្រាប់ |
| :--- | :--- | :--- |
| Function Declaration | `function sayHi() { ... }` | អនុគមន៍ធំៗដែលមានឈ្មោះ |
| Arrow Function | `const sayHi = () => { ... };` | Callbacks, JS ទំនើប |
| Implicit Return | `const double = n => n * 2;` | ការគណនាខ្លីៗ ១ បន្ទាត់ |
| Default Parameter | `(name = "Guest") => ...` | Parameters ដែលអាចរំលងបាន |

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **Tip:** `console.log()` គ្រាន់តែបង្ហាញលើអេក្រង់ប៉ុណ្ណោះ ចំណែក `return` បញ្ជូនតម្លៃ **ត្រឡប់ទៅកាន់កូដដែលហៅវា**។ បើ Function គ្មាន `return` ទេ វាត្រឡប់ `undefined`!

> **Tip:** ក្នុង Arrow function ដែលមាន `{ }` អ្នក **ត្រូវតែ** សរសេរ `return` បើចង់បានតម្លៃត្រឡប់មកវិញ។ `const add = (a, b) => { a + b };` នឹងត្រឡប់ `undefined`!

> **Tip:** ធ្វើឱ្យ Function នីមួយៗផ្តោតលើ **ការងារច្បាស់លាស់តែ ១** (ឧ. `formatPrice` ឬ `validateEmail`) ដើម្បីងាយស្រួលថែទាំ។

---

## លំហាត់អនុវត្ត
បង្កើត Function ជំនួយចំនួន ២៖
១. សរសេរ Function បុរាណ `celsiusToFahrenheit(celsius)` ដែល `return (celsius * 9) / 5 + 32`។
២. សរសេរវាឡើងវិញជា Arrow function ខ្លី ១ បន្ទាត់ឈ្មោះ `toFahrenheit`។
៣. ហៅ `toFahrenheit(0)` (ត្រូវបាន `32`) និង `toFahrenheit(30)` (ត្រូវបាន `86`) រួចបង្ហាញលទ្ធផល។
