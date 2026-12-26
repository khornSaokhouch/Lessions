# JavaScript Homework (10 Problems)

Complete all **10 homework problems** below—each problem corresponds directly to one of the 10 lessons in this course (**4 Beginner**, **3 Intermediate**, **3 Advanced**).

Run Node.js (`node file.js`) for console problems, or open `.html` files in your browser for DOM/fetch problems. Check [ANSWERS.md](./ANSWERS.md) only after attempting each problem yourself.

---

## Beginner (4 Problems)

### Problem 1: Receipt Calculator & Formatter (Lesson: Beginner 01 — Variables & Data Types)
Write a script (`receipt.js`) that stores product purchase details and prints a formatted receipt.

**Requirements:**
1. Declare `const itemName = "Mechanical Keyboard"`, `const unitPrice = 45.5`, `let quantity = 2`, and `const isMember = true`.
2. Update `quantity` to `3`.
3. Calculate `subtotal` (`unitPrice * quantity`) and `discount` (`isMember ? subtotal * 0.1 : 0`), then `total = subtotal - discount`.
4. Print a multi-line template literal showing the item, quantity, total, and `typeof total`.

**Expected Output:**
```text
Item: Mechanical Keyboard
Qty: 3
Total: $122.85
Type of total: number
```

---

### Problem 2: FizzBuzz & Even Sum (Lesson: Beginner 02 — Conditions & Loops)
Write a script (`loops.js`) that practices `for` loops and `if / else if / else` conditions.

**Requirements:**
1. Loop from `1` to `15` (inclusive):
   - Print `"FizzBuzz"` if divisible by both `3` and `5`.
   - Print `"Fizz"` if divisible by `3`.
   - Print `"Buzz"` if divisible by `5`.
   - Otherwise print the number.
2. In a second loop from `1` to `20`, calculate and print the sum of all **even** numbers.

**Expected Output:**
Numbers 1–15 with Fizz/Buzz/FizzBuzz replacements, followed by:
`Sum of even numbers (1-20): 110`

---

### Problem 3: Temperature Converter & Greeter (Lesson: Beginner 03 — Functions & Arrows)
Write a script (`functions.js`) with two reusable functions.

**Requirements:**
1. Write a function `celsiusToFahrenheit(c)` that returns `(c * 9) / 5 + 32`.
2. Write an arrow function `greetUser = (name, role = "Student") => ...` using a default parameter that returns `"Welcome, <name> (<role>)!"`.
3. Test both functions with at least 2 calls each and log the results.

**Expected Output:**
```text
0°C = 32°F
25°C = 77°F
Welcome, Dara (Student)!
Welcome, Lina (Mentor)!
```

---

### Problem 4: Student Gradebook (Lesson: Beginner 04 — Arrays & Objects)
Create a script (`gradebook.js`) that manages a student object and a list of courses.

**Requirements:**
1. Create an object `student` with properties: `name`, `age`, `courses` (an array of 2 strings), and a method `addCourse(courseName)` that pushes a new course into `this.courses`.
2. Call `student.addCourse("TypeScript")`.
3. Destructure `name` and `courses` from `student`, and log the student's name and total number of courses.

**Expected Output:**
```text
Student: Sokha
Courses (3): HTML & CSS, JavaScript, TypeScript
```

---

## Intermediate (3 Problems)

### Problem 5: Interactive Counter & Theme Toggle (Lesson: Intermediate 01 — DOM Manipulation & Events)
Create an HTML page (`counter.html`) with embedded `<script>` for interactive DOM updates.

**Requirements:**
1. Display a heading with `<span id="count">0</span>`, an `+1` button (`#inc-btn`), a `Reset` button (`#reset-btn`), and a `Toggle Dark Mode` button (`#theme-btn`).
2. Clicking `+1` increments the count in the DOM.
3. Clicking `Reset` sets the count back to `0`.
4. Clicking `Toggle Dark Mode` toggles a `.dark` CSS class on `document.body`.

**Expected Output:**
Clicking `+1` updates the number live on screen, `Reset` returns it to `0`, and `Toggle Dark Mode` switches the page between light and dark themes.

---

### Problem 6: E-Commerce Cart Analytics (Lesson: Intermediate 02 — Array Methods: `map`, `filter`, `reduce`)
Write a script (`cart.js`) to process an array of shopping cart items without using `for` loops.

**Requirements:**
Given:
```js
const cart = [
  { name: "Laptop", price: 900, inStock: true },
  { name: "Mouse", price: 25, inStock: true },
  { name: "Monitor", price: 300, inStock: false },
  { name: "USB-C Hub", price: 45, inStock: true }
];
```
1. Use `filter()` to get only items where `inStock === true`.
2. Use `map()` on the in-stock items to create an array of strings like `"Laptop ($900)"`.
3. Use `reduce()` on the in-stock items to calculate the total price.

**Expected Output:**
```text
In-stock labels: [ 'Laptop ($900)', 'Mouse ($25)', 'USB-C Hub ($45)' ]
Total in-stock price: $970
```

---

### Problem 7: User Directory Fetcher (Lesson: Intermediate 03 — `async` / `await` & `fetch`)
Write an async script (`fetch-users.js`, runnable in Node 18+ or browser console) that fetches users from a public API.

**Requirements:**
1. Write an `async function loadUsers()` that fetches `https://jsonplaceholder.typicode.com/users`.
2. Check `if (!res.ok) throw new Error(...)`.
3. Parse JSON with `await res.json()` and log the `name` and `email` of the first 3 users.
4. Wrap the logic in `try / catch` to log a friendly error message if the request fails.

**Expected Output:**
```text
1. Leanne Graham — Sincere@april.biz
2. Ervin Howell — Shanna@melissa.tv
3. Clementine Bauch — Nathan@yesenia.net
```

---

## Advanced (3 Problems)

### Problem 8: Bank Account Closure (Lesson: Advanced 01 — Closures & Scope)
Write a script (`bank.js`) that uses a closure to protect account balance from direct external modification.

**Requirements:**
1. Create `createBankAccount(initialBalance = 0)` that keeps `balance` in a private closure variable.
2. Return an object with 3 methods:
   - `deposit(amount)`: adds `amount` if `amount > 0`.
   - `withdraw(amount)`: subtracts `amount` if `amount > 0 && amount <= balance`, otherwise logs `"Insufficient funds"`.
   - `getBalance()`: returns current `balance`.
3. Verify that `account.balance` is `undefined` from outside.

**Expected Output:**
```text
Balance after deposit: 150
Insufficient funds
Final balance: 110
Direct access: undefined
```

---

### Problem 9: Task Manager Class & ES6 Module (Lesson: Advanced 02 — ES6 Modules & Classes)
Create two ES6 module files (`taskManager.js` and `app.js`, or run with `"type": "module"` in `package.json`).

**Requirements:**
1. In `taskManager.js`, export a `TaskManager` class with:
   - `constructor()` initializing `this.tasks = []`.
   - `addTask(title)` pushing `{ id: Date.now(), title, done: false }`.
   - `completeTask(index)` setting `done = true` for that task.
   - `listTasks()` returning formatted strings (`[x] Title` or `[ ] Title`).
2. In `app.js`, import `TaskManager`, add 2 tasks, complete the first one, and log `listTasks()`.

**Expected Output:**
```text
[ '[x] Learn ES6 Classes', '[ ] Build Weather App' ]
```

---

### Problem 10: Mini Weather App (Lesson: Advanced 03 — Final Project: Weather App)
Build a complete, interactive **Weather Lookup App** (`weather.html`) combining DOM events, `async/await`, `fetch`, and error handling.

**Requirements:**
1. Include a form with a city `<input>` and a `Search` `<button>`, plus a `<div id="result">` display area.
2. On submit, prevent page reload (`e.preventDefault()`), show `"Loading..."`, and fetch coordinates for the city from Open-Meteo Geocoding API:
   `https://geocoding-api.open-meteo.com/v1/search?name=<CITY>&count=1`
3. If a city is found, fetch current weather from:
   `https://api.open-meteo.com/v1/forecast?latitude=<LAT>&longitude=<LON>&current_weather=true`
4. Display the city name, country, temperature (°C), and wind speed. Handle "City not found" and network errors gracefully with `try/catch`.

**Expected Output:**
Typing `"Phnom Penh"` and submitting displays `"Loading..."` briefly, then shows the live temperature and wind speed for Phnom Penh, Cambodia.
