# កិច្ចការផ្ទះ JavaScript (១០ លំហាត់)

សូមធ្វើលំហាត់ទាំង **១០** ខាងក្រោម—លំហាត់នីមួយៗត្រូវគ្នា ១-ទល់-១ ជាមួយមេរៀនទាំង ១០ ក្នុងវគ្គសិក្សានេះ (**កម្រិតដំបូង ៤**, **កម្រិតមធ្យម ៣**, **កម្រិតខ្ពស់ ៣**)។

ប្រើ Node.js (`node file.js`) សម្រាប់លំហាត់ Console ឬបើក `.html` ក្នុង Browser សម្រាប់លំហាត់ DOM/Fetch។ សូមមើល [ANSWERS.md](./ANSWERS.md) តែបន្ទាប់ពីអ្នកបានព្យាយាមធ្វើដោយខ្លួនឯងរួចសិន។

---

## កម្រិតដំបូង (៤ លំហាត់)

### លំហាត់ទី ១: កម្មវិធីគណនាវិក្កយបត្រ (មេរៀន៖ កម្រិតដំបូង ០១ — អថេរ និងប្រភេទទិន្នន័យ)
សរសេរកូដ (`receipt.js`) ដើម្បីរក្សាទុកព័ត៌មានទិញទំនិញ និងបង្ហាញវិក្កយបត្រ។

**លក្ខខណ្ឌតម្រូវ៖**
1. ប្រកាស `const itemName = "Mechanical Keyboard"`, `const unitPrice = 45.5`, `let quantity = 2`, និង `const isMember = true`។
2. កែប្រែតម្លៃ `quantity` ទៅជា `3`។
3. គណនា `subtotal` (`unitPrice * quantity`), `discount` (បញ្ចុះ ១០% បើ `isMember` ជា `true`), និង `total = subtotal - discount`។
4. បង្ហាញលទ្ធផលជា Template Literal រួមទាំង `typeof total`។

**លទ្ធផលរំពឹងទុក៖**
```text
Item: Mechanical Keyboard
Qty: 3
Total: $122.85
Type of total: number
```

---

### លំហាត់ទី ២: FizzBuzz និងផលបូកលេខគូ (មេរៀន៖ កម្រិតដំបូង ០២ — លក្ខខណ្ឌ និងរង្វិលជុំ)
សរសេរកូដ (`loops.js`) ដើម្បីអនុវត្ត `for` loop និង `if / else if / else`។

**លក្ខខណ្ឌតម្រូវ៖**
1. រត់រង្វិលជុំពី `1` ដល់ `15`៖
   - បង្ហាញ `"FizzBuzz"` បើចែកដាច់នឹង `3` និង `5`។
   - បង្ហាញ `"Fizz"` បើចែកដាច់នឹង `3`។
   - បង្ហាញ `"Buzz"` បើចែកដាច់នឹង `5`។
   - បើមិនដូច្នោះទេ បង្ហាញលេខនោះ។
2. ក្នុងរង្វិលជុំទី ២ ពី `1` ដល់ `20` គណនា និងបង្ហាញផលបូកនៃ **លេខគូ** ទាំងអស់។

**លទ្ធផលរំពឹងទុក៖**
លេខ ១–១៥ ជាមួយ Fizz/Buzz/FizzBuzz និងបន្ទាត់ចុងក្រោយ៖
`Sum of even numbers (1-20): 110`

---

### លំហាត់ទី ៣: កម្មវិធីបម្លែងសីតុណ្ហភាព និងស្វាគមន៍ (មេរៀន៖ កម្រិតដំបូង ០៣ — អនុគមន៍ និង Arrow Functions)
សរសេរកូដ (`functions.js`) ដែលមានអនុគមន៍ ២។

**លក្ខខណ្ឌតម្រូវ៖**
1. បង្កើត `celsiusToFahrenheit(c)` ដែលត្រឡប់ `(c * 9) / 5 + 32`។
2. បង្កើត Arrow Function `greetUser = (name, role = "Student") => ...` ដែលមាន Default Parameter ហើយត្រឡប់ `"Welcome, <name> (<role>)!"`។
3. សាកល្បងហៅអនុគមន៍ទាំងពីរយ៉ាងតិច ២ ដងក្នុងមួយមុខ។

**លទ្ធផលរំពឹងទុក៖**
```text
0°C = 32°F
25°C = 77°F
Welcome, Dara (Student)!
Welcome, Lina (Mentor)!
```

---

### លំហាត់ទី ៤: សៀវភៅព័ត៌មានសិស្ស (មេរៀន៖ កម្រិតដំបូង ០៤ — Arrays & Objects)
សរសេរកូដ (`gradebook.js`) ដើម្បីគ្រប់គ្រង Object សិស្ស និងបញ្ជីមុខវិជ្ជា។

**លក្ខខណ្ឌតម្រូវ៖**
1. បង្កើត Object `student` ដែលមាន `name`, `age`, `courses` (Array មាន ២ មុខវិជ្ជា) និង method `addCourse(courseName)`។
2. ហៅ `student.addCourse("TypeScript")`។
3. ប្រើ Destructuring យក `name` និង `courses` ចេញពី `student` ហើយបង្ហាញឈ្មោះ និងចំនួនមុខវិជ្ជាសរុប។

**លទ្ធផលរំពឹងទុក៖**
```text
Student: Sokha
Courses (3): HTML & CSS, JavaScript, TypeScript
```

---

## កម្រិតមធ្យម (៣ លំហាត់)

### លំហាត់ទី ៥: កម្មវិធីរាប់លេខ និងប្តូរ Dark Mode (មេរៀន៖ កម្រិតមធ្យម ០១ — DOM & Events)
បង្កើតទំព័រ HTML (`counter.html`) ដែលមាន `<script>` សម្រាប់កែប្រែ DOM។

**លក្ខខណ្ឌតម្រូវ៖**
1. បង្ហាញ `<span id="count">0</span>`, ប៊ូតុង `+1` (`#inc-btn`), `Reset` (`#reset-btn`), និង `Toggle Dark Mode` (`#theme-btn`)។
2. ចុច `+1` ដើម្បីបង្កើនលេខលើអេក្រង់។
3. ចុច `Reset` ដើម្បីកំណត់លេខទៅ `0` វិញ។
4. ចុច `Toggle Dark Mode` ដើម្បីបិទ/បើក class `.dark` លើ `document.body`។

**លទ្ធផលរំពឹងទុក៖**
លេខផ្លាស់ប្តូរភ្លាមៗលើទំព័រ និងអាចប្តូរពណ៌ផ្ទៃ Light/Dark បាន។

---

### លំហាត់ទី ៦: វិភាគកន្ត្រកទំនិញ (មេរៀន៖ កម្រិតមធ្យម ០២ — `map`, `filter`, `reduce`)
សរសេរកូដ (`cart.js`) ដើម្បីដំណើរការ Array ទំនិញដោយមិនប្រើ `for` loop។

**លក្ខខណ្ឌតម្រូវ៖**
ដោយមាន៖
```js
const cart = [
  { name: "Laptop", price: 900, inStock: true },
  { name: "Mouse", price: 25, inStock: true },
  { name: "Monitor", price: 300, inStock: false },
  { name: "USB-C Hub", price: 45, inStock: true }
];
```
1. ប្រើ `filter()` យកតែទំនិញដែល `inStock === true`។
2. ប្រើ `map()` បង្កើត Array នៃអក្សរដូចជា `"Laptop ($900)"`។
3. ប្រើ `reduce()` គណនាតម្លៃសរុបនៃទំនិញដែលមានក្នុងស្តុក។

**លទ្ធផលរំពឹងទុក៖**
```text
In-stock labels: [ 'Laptop ($900)', 'Mouse ($25)', 'USB-C Hub ($45)' ]
Total in-stock price: $970
```

---

### លំហាត់ទី ៧: ទាញយកបញ្ជីអ្នកប្រើប្រាស់ពី API (មេរៀន៖ កម្រិតមធ្យម ០៣ — `async` / `await` & `fetch`)
សរសេរកូដ (`fetch-users.js`) ដើម្បីទាញទិន្នន័យពី API។

**លក្ខខណ្ឌតម្រូវ៖**
1. បង្កើត `async function loadUsers()` ដែលហៅ `https://jsonplaceholder.typicode.com/users`។
2. ពិនិត្យ `if (!res.ok) throw new Error(...)`។
3. បម្លែង JSON ដោយ `await res.json()` ហើយបង្ហាញ `name` និង `email` របស់អ្នកប្រើប្រាស់ ៣ នាក់ដំបូង។
4. ប្រើ `try / catch` ដើម្បីចាប់កំហុស។

**លទ្ធផលរំពឹងទុក៖**
```text
1. Leanne Graham — Sincere@april.biz
2. Ervin Howell — Shanna@melissa.tv
3. Clementine Bauch — Nathan@yesenia.net
```

---

## កម្រិតខ្ពស់ (៣ លំហាត់)

### លំហាត់ទី ៨: គណនីធនាគារដោយប្រើ Closure (មេរៀន៖ កម្រិតខ្ពស់ ០១ — Closures & Scope)
សរសេរកូដ (`bank.js`) ដើម្បីការពារសមតុល្យទឹកប្រាក់ដោយប្រើ Closure។

**លក្ខខណ្ឌតម្រូវ៖**
1. បង្កើត `createBankAccount(initialBalance = 0)` ដែលលាក់ `balance` ជាអថេរឯកជនក្នុង Closure។
2. ត្រឡប់ Object ដែលមាន ៣ methods៖ `deposit(amount)`, `withdraw(amount)` (បង្ហាញ `"Insufficient funds"` បើដកលើស), និង `getBalance()`។
3. បញ្ជាក់ថា `account.balance` ជា `undefined` ពីខាងក្រៅ។

**លទ្ធផលរំពឹងទុក៖**
```text
Balance after deposit: 150
Insufficient funds
Final balance: 110
Direct access: undefined
```

---

### លំហាត់ទី ៩: កម្មវិធីគ្រប់គ្រងកិច្ចការជាមួយ Class & ES6 Modules (មេរៀន៖ កម្រិតខ្ពស់ ០២ — ES6 Modules & Classes)
បង្កើតឯកសារ ES6 module ចំនួន ២ (`taskManager.js` និង `app.js`)។

**លក្ខខណ្ឌតម្រូវ៖**
1. ក្នុង `taskManager.js` export `class TaskManager` ដែលមាន `constructor()`, `addTask(title)`, `completeTask(index)`, និង `listTasks()` (ត្រឡប់ `[x] Title` ឬ `[ ] Title`)។
2. ក្នុង `app.js` import `TaskManager`, បន្ថែម ២ កិច្ចការ, បញ្ចប់កិច្ចការទី ១, ហើយបង្ហាញ `listTasks()`។

**លទ្ធផលរំពឹងទុក៖**
```text
[ '[x] Learn ES6 Classes', '[ ] Build Weather App' ]
```

---

### លំហាត់ទី ១០: គម្រោងចុងក្រោយ — កម្មវិធីអាកាសធាតុ (មេរៀន៖ កម្រិតខ្ពស់ ០៣ — Final Project: Weather App)
បង្កើត **Weather Lookup App** (`weather.html`) ដោយរួមបញ្ចូល DOM events, `async/await`, `fetch` និងការគ្រប់គ្រងកំហុស។

**លក្ខខណ្ឌតម្រូវ៖**
1. ដាក់ Form មាន `<input>` សម្រាប់ឈ្មោះទីក្រុង ប៊ូតុង `Search` និង `<div id="result">`។
2. ពេល Submit ការពារកុំឱ្យទំព័រ Reload (`e.preventDefault()`), បង្ហាញ `"Loading..."` ហើយហៅ Open-Meteo Geocoding API:
   `https://geocoding-api.open-meteo.com/v1/search?name=<CITY>&count=1`
3. បើរកឃើញទីក្រុង ហៅ Weather API:
   `https://api.open-meteo.com/v1/forecast?latitude=<LAT>&longitude=<LON>&current_weather=true`
4. បង្ហាញឈ្មោះទីក្រុង ប្រទេស សីតុណ្ហភាព (°C) និងល្បឿនខ្យល់។ ដោះស្រាយករណីរកមិនឃើញទីក្រុង ឬគ្មានអ៊ីនធឺណិតដោយ `try/catch`។

**លទ្ធផលរំពឹងទុក៖**
វាយ `"Phnom Penh"` រួចចុច Search នឹងបង្ហាញ `"Loading..."` មួយភ្លែត បន្ទាប់មកបង្ហាញសីតុណ្ហភាព និងល្បឿនខ្យល់ផ្ទាល់។
