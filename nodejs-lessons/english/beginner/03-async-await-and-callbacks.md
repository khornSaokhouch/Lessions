# Beginner 03: Async / Await & Callbacks

## In Simple Words

Imagine ordering food at a busy coffee shop.
- **Synchronous (blocking):** The cashier takes your order, walks to the espresso machine, makes your coffee, hands it to you, and *only then* talks to the next person in line. Everyone else freezes and waits.
- **Asynchronous (non-blocking):** The cashier takes your order, gives you a buzzer, and immediately helps the next customer. When your coffee is ready, your buzzer rings!

Node.js works like that smart coffee shop. Reading files, querying a database, or fetching data from an API takes time. **Asynchronous code** lets Node.js start a slow task and stay responsive instead of freezing your entire app.

Originally, JavaScript handled this with **callbacks** (functions passed into other functions), which could get messy when nested. Today, we use **Promises** and **`async` / `await`**, which let you write asynchronous code that reads cleanly from top to bottom.

---

## Example 1: From Callbacks to Promises

A **Promise** is an object representing a future value—it is either *pending*, *fulfilled* (succeeded), or *rejected* (failed). Here is how a classic `setTimeout` callback can be wrapped into a clean Promise:

```js
// promise-wait.js

// Helper function that returns a Promise that resolves after `ms` milliseconds
function wait(ms) {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve(`Waited ${ms}ms!`);
    }, ms);
  });
}

console.log("Start");

// Using `await` pauses ONLY this async flow until the Promise finishes
const message = await wait(1000);
console.log(message);
console.log("End");
```

---

## Example 2: Fetching Data with `async` / `await` and `try / catch`

When calling external APIs or reading files, things can fail (no internet, server down, bad URL). Always wrap `await` calls in `try / catch` so your app handles errors gracefully instead of crashing.

```js
// fetch-user.js

async function getUser(userId) {
  try {
    console.log(`Fetching user ${userId}...`);

    // 1. Wait for the network request to finish
    const response = await fetch(`https://jsonplaceholder.typicode.com/users/${userId}`);

    // 2. Check if the HTTP status is OK (200-299)
    if (!response.ok) {
      throw new Error(`HTTP error! Status: ${response.status}`);
    }

    // 3. Wait for the response body to be parsed as JSON
    const user = await response.json();
    console.log("User found:", user.name, `(${user.email})`);
  } catch (error) {
    // Catches network failures or any error thrown inside the try block
    console.error("Failed to fetch user:", error.message);
  }
}

await getUser(1);
```

---

## Example 3: Running Multiple Tasks in Parallel (`Promise.all`)

If you need to fetch two independent things, don't wait for the first one to finish before starting the second! `Promise.all` runs them at the same time and waits until both are done.

```js
// parallel-fetch.js

async function loadDashboard() {
  try {
    // Start both requests at the exact same time
    const [userRes, postsRes] = await Promise.all([
      fetch("https://jsonplaceholder.typicode.com/users/1"),
      fetch("https://jsonplaceholder.typicode.com/posts?userId=1"),
    ]);

    const user = await userRes.json();
    const posts = await postsRes.json();

    console.log(`${user.name} has ${posts.length} posts.`);
  } catch (error) {
    console.error("Dashboard load failed:", error.message);
  }
}

await loadDashboard();
```

---

## Key Concepts Quick Reference

| Concept | What It Does | When to Use |
| :--- | :--- | :--- |
| **Callback** | A function passed to another function to run later | Older Node APIs, `setTimeout`, event listeners |
| **Promise** | Represents a future result (success or failure) | Wrapping async operations cleanly |
| **`async` function** | Marks a function so it can use `await` and returns a Promise | Any function doing async work |
| **`await`** | Pauses inside an `async` function until a Promise settles | Waiting for `fetch`, `readFile`, DB queries |
| **`try / catch`** | Catches errors thrown inside `async` / `await` code | Protecting every async operation from crashes |
| **`Promise.all()`** | Runs multiple Promises in parallel and waits for all | Independent API calls or file reads |

---

## Common Mistakes / Tips

> **Tip:** `fetch()` does **not** throw an error for `404 Not Found` or `500 Server Error` responses! Always check `if (!response.ok)` and throw an `Error` yourself.

- **Forgetting `await`:** If you log `const data = fetch(...)` without `await`, you will see `Promise { <pending> }` instead of the actual data.
- **Using `await` inside a normal function:** Writing `await` inside a function without `async` causes a `SyntaxError`. Add `async` before `function` (or before `() =>`).
- **Sequential `await` when parallel is faster:** If Task B does not depend on Task A's result, use `Promise.all([taskA(), taskB()])` instead of awaiting them one after another.

---

## Mini Exercise

1. Create a file named `async-timer.js`.
2. Write an `async` function `wait(ms)` that returns `new Promise((resolve) => setTimeout(resolve, ms))`.
3. Write an `async` function `countdown()` that prints `"3..."`, waits 1 second, prints `"2..."`, waits 1 second, prints `"1..."`, waits 1 second, and finally prints `"Done!"`.
4. Wrap the calls in `try / catch` and run it with `node async-timer.js`.
