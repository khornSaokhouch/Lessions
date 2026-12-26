# Intermediate 01: DOM Manipulation & Events

## In Simple Words
The **DOM** (Document Object Model) is the live tree of HTML elements inside your browser. With JavaScript, you can **select** any HTML element, **change** its text or CSS, and **listen for events** (like button clicks or typing) to make your web page interactive!

---

## Step-by-Step Code Examples

### 1. Selecting & Updating Elements
Use `document.querySelector()` to grab an element using any CSS selector (`#id`, `.class`, or `tag`):

```html
<h1 id="title">Welcome</h1>
<p class="status">Offline</p>
```

```js
const title = document.querySelector("#title");
const statusText = document.querySelector(".status");

// Change text safely with textContent
title.textContent = "Welcome Back, Sokha!";

// Add or toggle a CSS class
statusText.textContent = "Online";
statusText.classList.add("active");
```

### 2. Listening for Click Events (`addEventListener`)
Run code whenever a user clicks a button:

```html
<button id="likeBtn">Likes: 0</button>
```

```js
const likeBtn = document.querySelector("#likeBtn");
let count = 0;

likeBtn.addEventListener("click", () => {
  count++;
  likeBtn.textContent = `Likes: ${count}`;
});
```

### 3. Handling Form Submissions & Input
Prevent the page from refreshing on form submit using `event.preventDefault()`:

```html
<form id="signupForm">
  <input type="text" id="username" placeholder="Enter username" />
  <button type="submit">Join</button>
</form>
<p id="greeting"></p>
```

```js
const form = document.querySelector("#signupForm");
const input = document.querySelector("#username");
const greeting = document.querySelector("#greeting");

form.addEventListener("submit", (event) => {
  event.preventDefault(); // Stops the page from reloading!
  greeting.textContent = `Hello, ${input.value}!`;
  input.value = "";       // Clear the input box
});
```

---

## Quick Reference: DOM & Events

| Method / Property | Purpose | Example |
| :--- | :--- | :--- |
| `document.querySelector()` | Selects first matching element | `document.querySelector(".btn")` |
| `document.querySelectorAll()` | Selects all matching elements | `document.querySelectorAll("li")` |
| `.textContent` | Gets/sets plain text safely | `el.textContent = "Hi";` |
| `.classList.toggle()` | Adds class if missing, removes if present | `box.classList.toggle("dark")` |
| `.addEventListener()` | Runs a function when an event happens | `btn.addEventListener("click", fn)` |
| `event.preventDefault()` | Stops default browser action (e.g., reload) | Inside `submit` handler |

---

## Common Mistakes & Tips

> **Tip:** Prefer `.textContent` over `.innerHTML` when displaying user input. `.innerHTML` can execute malicious scripts (XSS), while `.textContent` treats everything as safe plain text.

> **Tip:** Put your `<script src="app.js" defer></script>` in the `<head>` (with `defer`), or place `<script>` at the bottom of `<body>`. Otherwise, `querySelector` will return `null` because the HTML hasn't loaded yet!

> **Tip:** Always check that your selector matches the HTML (`#` for IDs, `.` for classes). If `el` is `null`, calling `el.addEventListener(...)` will throw an error.

---

## Mini Exercise
Build an interactive **Theme Toggle** button:
1. Create an HTML page with an `<h1>`, a `<p>`, and `<button id="themeBtn">Switch Theme</button>`.
2. In CSS, define a `.dark-mode` class on `body` with dark background (`#0f172a`) and light text (`#f8fafc`).
3. In JS, select `#themeBtn` and add a `"click"` event listener.
4. Inside the listener, run `document.body.classList.toggle("dark-mode")`.
