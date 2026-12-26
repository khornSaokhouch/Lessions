# កម្រិតខ្ពស់ ០១: Closures និង Scope

## ពន្យល់ឱ្យងាយយល់
**Scope** កំណត់ថា *កន្លែងណាខ្លះ* ដែលអថេរមួយអាចមើលឃើញ និងប្រើបានក្នុងកូដ (Global ទល់នឹងខាងក្នុង Function ឬប្លុក `{ }`)។ **Closure** កើតឡើងពេល Function ខាងក្នុង "ចងចាំ" អថេរពី Function ខាងក្រៅរបស់វា ទោះបី Function ខាងក្រៅនោះបានដំណើរការចប់ហើយក៏ដោយ—ដូចជាកាបូបស្ពាយដែលវាយកតាមខ្លួន។

---

## ឧទាហរណ៍កូដជាជំហានៗ

### ១. Global, Function, និង Block Scope
អថេរដែលប្រកាសដោយ `let` និង `const` រស់នៅតែក្នុងប្លុក `{ }` ដែលវាត្រូវបានបង្កើតប៉ុណ្ណោះ៖

```js
const appName = "MyApp"; // Global scope (ប្រើបានគ្រប់កន្លែង)

function showInfo() {
  const secret = "1234"; // Function scope (តែក្នុង showInfo)

  if (true) {
    const temp = "សួស្តី"; // Block scope (តែក្នុង if block នេះ)
    console.log(appName, secret, temp);
  }
  // console.log(temp);  // ReferenceError: temp is not defined
}
```

### ២. ការយល់ដឹងអំពី Closures តាមរយៈ Counter
ពេល `createCounter()` ចប់ អថេរ `count` គួរតែបាត់បង់—ប៉ុន្តែ Function ខាងក្នុងដែលត្រឡប់មកវិញរក្សា `count` ទុកជាឯកជន៖

```js
function createCounter() {
  let count = 0; // អថេរឯកជន! មិនអាចកែដោយផ្ទាល់ពីខាងក្រៅបានទេ

  return function () {
    count++;
    return count;
  };
}

const counterA = createCounter();
console.log(counterA()); // 1
console.log(counterA()); // 2

const counterB = createCounter(); // Closure ដាច់ដោយឡែក!
console.log(counterB()); // 1
```

### ៣. ការប្រើប្រាស់ជាក់ស្តែង៖ Function Factory
Closures អនុញ្ញាតឱ្យអ្នកបង្កើត Functions តាមតម្រូវការភ្លាមៗ៖

```js
function makeMultiplier(factor) {
  return (number) => number * factor;
}

const double = makeMultiplier(2);
const triple = makeMultiplier(3);

console.log(double(5)); // 10
console.log(triple(5)); // 15
```

---

## តារាងសង្ខេប៖ Scope និង Closures

| គំនិត | អត្ថន័យ | ឧទាហរណ៍ |
| :--- | :--- | :--- |
| **Global Scope** | ប្រកាសនៅខាងក្រៅគ្រប់ Function/Block | `const site = "Dev";` |
| **Function Scope** | ប្រើបានតែក្នុង Function នោះ | `function fn() { const x = 1; }` |
| **Block Scope** | `let`/`const` ក្នុង `{ ... }` (`if`, `for`) | `if (true) { let y = 2; }` |
| **Lexical Scope** | Function ខាងក្នុងអានអថេរខាងក្រៅបាន | ខាងក្នុងអាន `count` ខាងក្រៅ |
| **Closure** | Function + អថេរខាងក្រៅដែលវាចងចាំ | `createCounter()` ត្រឡប់ `() => ++count` |

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **Tip:** កាត់បន្ថយអថេរ Global! ការដាក់អ្វីៗទាំងអស់ក្នុង Global scope អាចធ្វើឱ្យឈ្មោះអថេរជាន់គ្នារវាងឯកសារផ្សេងៗ។

> **Tip:** Closures ល្អបំផុតសម្រាប់ **ការពារទិន្នន័យឯកជន (Data privacy)**—ដូចជាការលាក់សមតុល្យគណនីធនាគារ កុំឱ្យកូដខាងក្រៅកែប្រែដោយផ្ទាល់។

> **Tip:** ក្នុង `for (let i = 0; i < 3; i++)` ជាមួយ `setTimeout`, `let` បង្កើត `i` ថ្មីរាល់ជុំ។ ការប្រើ `var` វិញនឹងបោះពុម្ព `3, 3, 3`!

---

## លំហាត់អនុវត្ត
បង្កើតគណនីធនាគារឯកជន `createBankAccount(initialBalance)` ដោយប្រើ Closure៖
១. រក្សាទុក `let balance = initialBalance;` នៅខាងក្នុង `createBankAccount`។
២. ត្រឡប់ Object ដែលមាន Methods ២៖
   - `deposit(amount)`: បូក `amount` ទៅ `balance` រួចត្រឡប់ `balance` ថ្មី។
   - `getBalance()`: ត្រឡប់ `balance` បច្ចុប្បន្ន។
៣. បង្កើត `const myAcc = createBankAccount(100)`, ដាក់ប្រាក់ `50`, ហើយផ្ទៀងផ្ទាត់ថា `myAcc.getBalance()` ត្រឡប់ `150` ខណៈ `myAcc.balance` គឺ `undefined`។
