# Advanced 01: Closures & Scope

## In Simple Words
**Scope** determines *where* a variable can be seen in your code (global vs. inside a function or `{ }` block). A **Closure** happens when an inner function "remembers" variables from its outer function, even after the outer function has finished running—like a backpack of variables it carries around.

---

## Step-by-Step Code Examples

### 1. Global, Function, and Block Scope
Variables declared with `let` and `const` live only inside the `{ }` block where they are created:

```js
const appName = "MyApp"; // Global scope (accessible everywhere)

function showInfo() {
  const secret = "1234"; // Function scope (only inside showInfo)

  if (true) {
    const temp = "hi";   // Block scope (only inside this if block)
    console.log(appName, secret, temp);
  }
  // console.log(temp);  // ReferenceError: temp is not defined
}
```

### 2. Understanding Closures with a Counter
When `createCounter()` finishes, `count` would normally disappear—but the returned inner function keeps `count` alive privately:

```js
function createCounter() {
  let count = 0; // Private variable! Cannot be changed directly from outside

  return function () {
    count++;
    return count;
  };
}

const counterA = createCounter();
console.log(counterA()); // 1
console.log(counterA()); // 2

const counterB = createCounter(); // Independent closure!
console.log(counterB()); // 1
```

### 3. Practical Closure: Function Factory
Closures let you build customized functions on the fly:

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

## Quick Reference: Scope & Closures

| Concept | Meaning | Example |
| :--- | :--- | :--- |
| **Global Scope** | Declared outside all functions/blocks | `const site = "Dev";` |
| **Function Scope** | Accessible only inside that function | `function fn() { const x = 1; }` |
| **Block Scope** | `let`/`const` inside `{ ... }` (`if`, `for`) | `if (true) { let y = 2; }` |
| **Lexical Scope** | Inner functions can read outer variables | Inner reads outer's `count` |
| **Closure** | Function + its remembered outer variables | `createCounter()` returning `() => ++count` |

---

## Common Mistakes & Tips

> **Tip:** Minimize global variables! Putting everything in global scope can cause accidental name collisions between different scripts.

> **Tip:** Closures are great for **data privacy**—like keeping a bank balance or counter hidden so external code can only update it through your returned methods.

> **Tip:** In a `for (let i = 0; i < 3; i++)` loop with `setTimeout`, `let` creates a fresh `i` per iteration. Using `var` instead of `let` shares one `i` and prints `3, 3, 3`!

---

## Mini Exercise
Build a private `createBankAccount(initialBalance)` using a closure:
1. Store `let balance = initialBalance;` inside `createBankAccount`.
2. Return an object with two methods:
   - `deposit(amount)`: adds `amount` to `balance` and returns the new balance.
   - `getBalance()`: returns the current `balance`.
3. Create `const myAcc = createBankAccount(100)`, deposit `50`, and verify `myAcc.getBalance()` returns `150` while `myAcc.balance` is `undefined`.
