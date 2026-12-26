# ចម្លើយកិច្ចការផ្ទះ JavaScript

ចម្លើយពេញលេញសម្រាប់លំហាត់ទាំង **១០** ក្នុង [HOMEWORK.md](./HOMEWORK.md)។

---

## កម្រិតដំបូង

### ចម្លើយទី ១: កម្មវិធីគណនាវិក្កយបត្រ (`receipt.js`)

```js
const itemName = "Mechanical Keyboard";
const unitPrice = 45.5;
let quantity = 2;
const isMember = true;

quantity = 3;

const subtotal = unitPrice * quantity;
const discount = isMember ? subtotal * 0.1 : 0;
const total = subtotal - discount;

console.log(`Item: ${itemName}
Qty: ${quantity}
Total: $${total.toFixed(2)}
Type of total: ${typeof total}`);
```

**ការពន្យល់៖** ប្រើ `const` សម្រាប់តម្លៃថេរ, `let` សម្រាប់ `quantity` ដែលត្រូវកែប្រែ, Ternary operator សម្រាប់ការបញ្ចុះតម្លៃ ១០% និង Template Literals។

---

### ចម្លើយទី ២: FizzBuzz និងផលបូកលេខគូ (`loops.js`)

```js
for (let i = 1; i <= 15; i++) {
  if (i % 3 === 0 && i % 5 === 0) {
    console.log("FizzBuzz");
  } else if (i % 3 === 0) {
    console.log("Fizz");
  } else if (i % 5 === 0) {
    console.log("Buzz");
  } else {
    console.log(i);
  }
}

let evenSum = 0;
for (let i = 1; i <= 20; i++) {
  if (i % 2 === 0) {
    evenSum += i;
  }
}
console.log(`Sum of even numbers (1-20): ${evenSum}`);
```

**ការពន្យល់៖** ពិនិត្យលក្ខខណ្ឌ `i % 3 === 0 && i % 5 === 0` មុនគេ ដើម្បីកុំឱ្យលេខ ១៥ បញ្ឈប់ត្រឹម `"Fizz"`។

---

### ចម្លើយទី ៣: កម្មវិធីបម្លែងសីតុណ្ហភាព និងស្វាគមន៍ (`functions.js`)

```js
function celsiusToFahrenheit(c) {
  return (c * 9) / 5 + 32;
}

const greetUser = (name, role = "Student") => {
  return `Welcome, ${name} (${role})!`;
};

console.log(`0°C = ${celsiusToFahrenheit(0)}°F`);
console.log(`25°C = ${celsiusToFahrenheit(25)}°F`);
console.log(greetUser("Dara"));
console.log(greetUser("Lina", "Mentor"));
```

**ការពន្យល់៖** បង្ហាញទាំង Function Declaration និង Arrow Function ដែលមាន Default Parameter (`role = "Student"`)។

---

### ចម្លើយទី ៤: សៀវភៅព័ត៌មានសិស្ស (`gradebook.js`)

```js
const student = {
  name: "Sokha",
  age: 20,
  courses: ["HTML & CSS", "JavaScript"],
  addCourse(courseName) {
    this.courses.push(courseName);
  },
};

student.addCourse("TypeScript");

const { name, courses } = student;
console.log(`Student: ${name}`);
console.log(`Courses (${courses.length}): ${courses.join(", ")}`);
```

**ការពន្យល់៖** `this.courses.push(courseName)` បន្ថែមធាតុថ្មីចូល Array ក្នុង Object ហើយ Destructuring ទាញយក `name` និង `courses`។

---

## កម្រិតមធ្យម

### ចម្លើយទី ៥: កម្មវិធីរាប់លេខ និងប្តូរ Dark Mode (`counter.html`)

```html
<!DOCTYPE html>
<html lang="km">
<head>
  <meta charset="UTF-8" />
  <title>DOM Counter</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 40px; transition: 0.2s; }
    body.dark { background: #111827; color: #f9fafb; }
    button { padding: 8px 14px; margin-right: 8px; cursor: pointer; }
  </style>
</head>
<body>
  <h1>ចំនួន៖ <span id="count">0</span></h1>
  <button id="inc-btn">+1</button>
  <button id="reset-btn">Reset</button>
  <button id="theme-btn">Toggle Dark Mode</button>

  <script>
    let count = 0;
    const countEl = document.querySelector("#count");
    const incBtn = document.querySelector("#inc-btn");
    const resetBtn = document.querySelector("#reset-btn");
    const themeBtn = document.querySelector("#theme-btn");

    incBtn.addEventListener("click", () => {
      count += 1;
      countEl.textContent = count;
    });

    resetBtn.addEventListener("click", () => {
      count = 0;
      countEl.textContent = count;
    });

    themeBtn.addEventListener("click", () => {
      document.body.classList.toggle("dark");
    });
  </script>
</body>
</html>
```

**ការពន្យល់៖** ប្រើ `document.querySelector` ចាប់យក Element, `addEventListener` សម្រាប់ Event ចុច និង `classList.toggle` សម្រាប់ប្តូរ Dark Mode។

---

### ចម្លើយទី ៦: វិភាគកន្ត្រកទំនិញ (`cart.js`)

```js
const cart = [
  { name: "Laptop", price: 900, inStock: true },
  { name: "Mouse", price: 25, inStock: true },
  { name: "Monitor", price: 300, inStock: false },
  { name: "USB-C Hub", price: 45, inStock: true },
];

const inStockItems = cart.filter((item) => item.inStock);
const labels = inStockItems.map((item) => `${item.name} ($${item.price})`);
const totalPrice = inStockItems.reduce((sum, item) => sum + item.price, 0);

console.log("In-stock labels:", labels);
console.log(`Total in-stock price: $${totalPrice}`);
```

**ការពន្យល់៖** `filter` ចម្រាញ់យកទំនិញមានក្នុងស្តុក, `map` បម្លែងទៅជាអក្សរ និង `reduce` បូកសរុបតម្លៃ។

---

### ចម្លើយទី ៧: ទាញយកបញ្ជីអ្នកប្រើប្រាស់ពី API (`fetch-users.js`)

```js
async function loadUsers() {
  try {
    const res = await fetch("https://jsonplaceholder.typicode.com/users");
    if (!res.ok) {
      throw new Error(`HTTP error! Status: ${res.status}`);
    }

    const users = await res.json();
    users.slice(0, 3).forEach((user, index) => {
      console.log(`${index + 1}. ${user.name} — ${user.email}`);
    });
  } catch (error) {
    console.error("Failed to load users:", error.message);
  }
}

loadUsers();
```

**ការពន្យល់៖** `await fetch(...)` រង់ចាំការឆ្លើយតបពី Server, `res.ok` ពិនិត្យស្ថានភាព HTTP និង `try/catch` ចាប់កំហុស។

---

## កម្រិតខ្ពស់

### ចម្លើយទី ៨: គណនីធនាគារដោយប្រើ Closure (`bank.js`)

```js
function createBankAccount(initialBalance = 0) {
  let balance = initialBalance;

  return {
    deposit(amount) {
      if (amount > 0) {
        balance += amount;
      }
    },
    withdraw(amount) {
      if (amount > 0 && amount <= balance) {
        balance -= amount;
      } else {
        console.log("Insufficient funds");
      }
    },
    getBalance() {
      return balance;
    },
  };
}

const account = createBankAccount(100);
account.deposit(50);
console.log("Balance after deposit:", account.getBalance());
account.withdraw(200);
account.withdraw(40);
console.log("Final balance:", account.getBalance());
console.log("Direct access:", account.balance);
```

**ការពន្យល់៖** `balance` ស្ថិតក្នុង Scope របស់ `createBankAccount` ដូច្នេះមានតែ Methods ដែលត្រឡប់ចេញមកប៉ុណ្ណោះដែលអាចអាន ឬកែប្រែវាបាន។

---

### ចម្លើយទី ៩: កម្មវិធីគ្រប់គ្រងកិច្ចការជាមួយ Class & ES6 Modules

**`taskManager.js`:**
```js
export class TaskManager {
  constructor() {
    this.tasks = [];
  }

  addTask(title) {
    this.tasks.push({ id: Date.now(), title, done: false });
  }

  completeTask(index) {
    if (this.tasks[index]) {
      this.tasks[index].done = true;
    }
  }

  listTasks() {
    return this.tasks.map((t) => `[${t.done ? "x" : " "}] ${t.title}`);
  }
}
```

**`app.js`:**
```js
import { TaskManager } from "./taskManager.js";

const manager = new TaskManager();
manager.addTask("Learn ES6 Classes");
manager.addTask("Build Weather App");
manager.completeTask(0);

console.log(manager.listTasks());
```

**ការពន្យល់៖** បំបែក Class ទៅក្នុង Module ផ្ទាល់ខ្លួនដោយ `export class` ហើយនាំចូលមកប្រើក្នុង `app.js` ដោយ `import`។

---

### ចម្លើយទី ១០: គម្រោងចុងក្រោយ — កម្មវិធីអាកាសធាតុ (`weather.html`)

```html
<!DOCTYPE html>
<html lang="km">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>កម្មវិធីអាកាសធាតុ</title>
  <style>
    body { font-family: Arial, sans-serif; max-width: 480px; margin: 40px auto; padding: 0 16px; }
    form { display: flex; gap: 8px; margin-bottom: 20px; }
    input { flex: 1; padding: 10px; font-size: 16px; }
    button { padding: 10px 16px; font-size: 16px; cursor: pointer; }
    #result { padding: 16px; border: 1px solid #d1d5db; border-radius: 8px; background: #f9fafb; }
  </style>
</head>
<body>
  <h1>ស្វែងរកអាកាសធាតុ</h1>
  <form id="weather-form">
    <input type="text" id="city-input" placeholder="វាយឈ្មោះទីក្រុង (ឧ. Phnom Penh)" required />
    <button type="submit">ស្វែងរក</button>
  </form>
  <div id="result">សូមវាយឈ្មោះទីក្រុងដើម្បីមើលអាកាសធាតុផ្ទាល់។</div>

  <script>
    const form = document.querySelector("#weather-form");
    const cityInput = document.querySelector("#city-input");
    const resultEl = document.querySelector("#result");

    form.addEventListener("submit", async (e) => {
      e.preventDefault();
      const city = cityInput.value.trim();
      if (!city) return;

      resultEl.textContent = "Loading...";

      try {
        const geoRes = await fetch(
          `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(city)}&count=1`
        );
        if (!geoRes.ok) throw new Error("Geocoding request failed");
        const geoData = await geoRes.json();

        if (!geoData.results || geoData.results.length === 0) {
          resultEl.textContent = `រកមិនឃើញទីក្រុង "${city}" ទេ។`;
          return;
        }

        const { name, country, latitude, longitude } = geoData.results[0];
        const weatherRes = await fetch(
          `https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&current_weather=true`
        );
        if (!weatherRes.ok) throw new Error("Weather request failed");
        const weatherData = await weatherRes.json();

        const { temperature, windspeed } = weatherData.current_weather;
        resultEl.innerHTML = `
          <h2>${name}, ${country}</h2>
          <p>សីតុណ្ហភាព៖ <strong>${temperature}°C</strong></p>
          <p>ល្បឿនខ្យល់៖ <strong>${windspeed} km/h</strong></p>
        `;
      } catch (err) {
        resultEl.textContent = `កំហុស៖ ${err.message}`;
      }
    });
  </script>
</body>
</html>
```

**ការពន្យល់៖** បញ្ចូល Form event (`e.preventDefault()`), ស្ថានភាព Loading, ការហៅ API ជាបន្តបន្ទាប់ដោយ `async/await` និងការចាប់កំហុសដោយ `try/catch`។
