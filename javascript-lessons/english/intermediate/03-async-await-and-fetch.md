# Intermediate 03: `async` / `await` & `fetch`

## In Simple Words
Fetching data from the internet (like weather info or user profiles from an API) takes time—it doesn't happen instantly. JavaScript uses **Promises** and **`async` / `await`** so your code can wait for the server's response without freezing the entire web page.

---

## Step-by-Step Code Examples

### 1. Fetching JSON Data with `async` / `await`
Mark a function with `async`, then use `await` before `fetch()` and `response.json()`:

```js
async function getUser(userId) {
  const response = await fetch(`https://jsonplaceholder.typicode.com/users/${userId}`);
  const user = await response.json(); // Parse JSON body into a JS object
  console.log(user.name, user.email);
}

getUser(1);
```

### 2. Handling Errors Safely with `try / catch`
Network requests can fail (no internet, 404 Not Found). Always wrap `await` calls in `try / catch` and check `response.ok`:

```js
async function loadPost(id) {
  try {
    const response = await fetch(`https://jsonplaceholder.typicode.com/posts/${id}`);

    // fetch() doesn't throw on 404/500, so check response.ok manually!
    if (!response.ok) {
      throw new Error(`HTTP Error: ${response.status}`);
    }

    const post = await response.json();
    console.log("Title:", post.title);
  } catch (error) {
    console.error("Failed to load post:", error.message);
  }
}

loadPost(1);
```

### 3. Sending Data with `POST`
You can also send data *to* a server by passing an options object to `fetch()`:

```js
async function createPost(title, body) {
  const response = await fetch("https://jsonplaceholder.typicode.com/posts", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title, body, userId: 1 }),
  });
  const result = await response.json();
  console.log("Created ID:", result.id);
}
```

---

## Quick Reference: Async & Fetch

| Keyword / Method | Purpose |
| :--- | :--- |
| `async function` | Marks a function as asynchronous (always returns a Promise) |
| `await promise` | Pauses inside an `async` function until the Promise resolves |
| `fetch(url)` | Sends an HTTP request and returns a Promise of a `Response` |
| `response.ok` | `true` if HTTP status is 200–299 |
| `response.json()` | Reads and parses JSON response body (also returns a Promise!) |
| `try { ... } catch (err)` | Catches network or thrown errors gracefully |

---

## Common Mistakes & Tips

> **Tip:** You can only use `await` inside an `async` function (or at the top level of an ES module). Using `await` in a normal function causes a syntax error.

> **Tip:** Don't forget `await` before `response.json()`! Forgetting it gives you a `Promise { <pending> }` instead of your actual data.

> **Tip:** `fetch()` only rejects on network failures (like offline). A `404` or `500` server error still resolves—so always check `if (!response.ok) throw new Error(...)`.

---

## Mini Exercise
Write an `async` function `fetchTodos()` that:
1. Fetches `https://jsonplaceholder.typicode.com/todos?_limit=5` inside a `try / catch` block.
2. Checks `if (!response.ok)` and throws an error if it fails.
3. Parses the JSON and uses `.forEach()` (or `for...of`) to log each todo's `title`.
4. Call `fetchTodos()` and test it in your browser console!
