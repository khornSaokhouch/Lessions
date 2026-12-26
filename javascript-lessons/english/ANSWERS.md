# JavaScript Homework Answers

Complete working solutions for all **10 homework problems** in [HOMEWORK.md](./HOMEWORK.md).

---

## Beginner

### Answer 1: Receipt Calculator & Formatter (`receipt.js`)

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

**Explanation:** Uses `const` for fixed values, `let` for `quantity` which is reassigned, a ternary expression for the 10% member discount, and template literals for multi-line output.

---

### Answer 2: FizzBuzz & Even Sum (`loops.js`)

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

**Explanation:** Checks `i % 3 === 0 && i % 5 === 0` first so multiples of 15 don't stop at `"Fizz"`. The second loop accumulates even numbers where `i % 2 === 0`.

---

### Answer 3: Temperature Converter & Greeter (`functions.js`)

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

**Explanation:** Demonstrates both a classic function declaration and an ES6 arrow function with a default parameter (`role = "Student"`).

---

### Answer 4: Student Gradebook (`gradebook.js`)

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

**Explanation:** `this.courses.push(courseName)` mutates the object's array, and object destructuring (`const { name, courses } = student`) extracts properties cleanly.

---

## Intermediate

### Answer 5: Interactive Counter & Theme Toggle (`counter.html`)

```html
<!DOCTYPE html>
<html lang="en">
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
  <h1>Count: <span id="count">0</span></h1>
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

**Explanation:** Uses `document.querySelector` to grab DOM nodes, `addEventListener` for click handling, `textContent` for safe text updates, and `classList.toggle` for dark mode.

---

### Answer 6: E-Commerce Cart Analytics (`cart.js`)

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

**Explanation:** Chains functional array methods: `filter` selects available items, `map` formats display strings, and `reduce` sums prices starting from `0`.

---

### Answer 7: User Directory Fetcher (`fetch-users.js`)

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

**Explanation:** `await fetch(...)` waits for the HTTP response, `res.ok` catches 4xx/5xx HTTP errors, and `try/catch` handles both network and HTTP failures.

---

## Advanced

### Answer 8: Bank Account Closure (`bank.js`)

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

**Explanation:** `balance` lives inside `createBankAccount`'s lexical scope. The returned methods form a closure over `balance`, keeping it private.

---

### Answer 9: Task Manager Class & ES6 Module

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

**Explanation:** Splits the `TaskManager` class into its own ES6 module using `export class` and imports it in `app.js` with `import { TaskManager }`.

---

### Answer 10: Mini Weather App (`weather.html`)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Weather App</title>
  <style>
    body { font-family: Arial, sans-serif; max-width: 480px; margin: 40px auto; padding: 0 16px; }
    form { display: flex; gap: 8px; margin-bottom: 20px; }
    input { flex: 1; padding: 10px; font-size: 16px; }
    button { padding: 10px 16px; font-size: 16px; cursor: pointer; }
    #result { padding: 16px; border: 1px solid #d1d5db; border-radius: 8px; background: #f9fafb; }
  </style>
</head>
<body>
  <h1>Weather Lookup</h1>
  <form id="weather-form">
    <input type="text" id="city-input" placeholder="Enter city (e.g. Phnom Penh)" required />
    <button type="submit">Search</button>
  </form>
  <div id="result">Enter a city name to see live weather.</div>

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
          resultEl.textContent = `City "${city}" not found.`;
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
          <p>Temperature: <strong>${temperature}°C</strong></p>
          <p>Wind Speed: <strong>${windspeed} km/h</strong></p>
        `;
      } catch (err) {
        resultEl.textContent = `Error: ${err.message}`;
      }
    });
  </script>
</body>
</html>
```

**Explanation:** Combines form handling (`e.preventDefault()`), loading state UI, chained `async/await` API calls (geocoding followed by forecast), destructuring, and `try/catch` error handling.
