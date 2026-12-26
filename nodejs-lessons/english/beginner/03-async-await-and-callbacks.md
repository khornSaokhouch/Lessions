# Beginner 03: Async / Await & Error Handling

## 1. Why Async Code?
Reading files, querying databases, and calling APIs take time. `async` / `await` lets Node.js wait cleanly without freezing your app.

```js
async function getUser() {
  try {
    const res = await fetch("https://jsonplaceholder.typicode.com/users/1");
    const user = await res.json();
    console.log("User:", user.name);
  } catch (error) {
    console.error("Failed to fetch:", error.message);
  }
}

getUser();
```

## Mini Exercise
Write an `async` function `wait(ms)` using `new Promise((resolve) => setTimeout(resolve, ms))` and `await wait(1000)` before printing `"Done!"`.
