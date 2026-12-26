# Beginner 03: Functions & Arrow Functions

## In Simple Words
A **function** is a reusable recipe: you give it ingredients (**parameters**), it follows steps, and it gives back a result (**return value**). Instead of copying and pasting the same code everywhere, you put it in a function once and call it whenever you need it.

---

## Step-by-Step Code Examples

### 1. Function Declaration (Classic Style)
Define a function with `function`, give it parameters inside `( )`, and send back a result with `return`:

```js
// Define the function
function greet(name) {
  return `Hello, ${name}!`;
}

// Call (run) the function with different arguments
console.log(greet("Sokha")); // Hello, Sokha!
console.log(greet("Dara"));  // Hello, Dara!
```

### 2. Arrow Functions (`=>`)
**Arrow functions** are a shorter, modern syntax for writing functions—very common in React and modern JS:

```js
// Standard arrow function
const add = (a, b) => {
  return a + b;
};

// Short one-liner (implicit return — no curly braces or "return" needed!)
const multiply = (a, b) => a * b;

console.log(add(4, 6));      // 10
console.log(multiply(3, 5)); // 15
```

### 3. Default Parameters
You can set a fallback value in case the caller forgets to pass an argument:

```js
const calculateTotal = (price, taxRate = 0.1) => {
  return price + price * taxRate;
};

console.log(calculateTotal(100));       // 110 (uses default 0.1)
console.log(calculateTotal(100, 0.05)); // 105 (uses custom 0.05)
```

---

## Quick Reference: Function Syntax

| Style | Syntax | Best For |
| :--- | :--- | :--- |
| Function Declaration | `function sayHi() { ... }` | Top-level named functions |
| Arrow Function | `const sayHi = () => { ... };` | Callbacks, modern JS, short helpers |
| Implicit Return | `const double = n => n * 2;` | Single-expression calculations |
| Default Parameter | `(name = "Guest") => ...` | Optional arguments |

---

## Common Mistakes & Tips

> **Tip:** `console.log()` prints to the screen, while `return` sends a value **back** to the code that called the function. If a function has no `return`, it returns `undefined`!

> **Tip:** In an arrow function with `{ }` curly braces, you **must** write `return` if you want a value back. `const add = (a, b) => { a + b };` returns `undefined`!

> **Tip:** Keep each function focused on **one clear job** (e.g., `formatPrice` or `validateEmail`). Small functions are much easier to test and reuse.

---

## Mini Exercise
Create two helper functions:
1. Write a classic function `celsiusToFahrenheit(celsius)` that returns `(celsius * 9) / 5 + 32`.
2. Rewrite the same logic as a one-line arrow function called `toFahrenheit`.
3. Call `toFahrenheit(0)` (should be `32`) and `toFahrenheit(30)` (should be `86`) and log both results.
