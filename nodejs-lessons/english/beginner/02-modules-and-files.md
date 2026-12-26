# Beginner 02: Modules & File System (`fs`)

## In Simple Words

Imagine trying to write a 300-page book inside one giant paragraph with no chapters. It would be impossible to read or maintain! In Node.js, **Modules** are like chapters—they let you split your code into small, organized files where each file has one clear job (for example, `math.js` for calculations, `users.js` for user logic).

Node.js also gives you built-in modules for talking to your computer. One of the most useful is **`fs/promises`** (File System), which lets your JavaScript code read, create, update, and delete files on your hard drive—just like opening and saving documents, but automated with code.

---

## Example 1: Splitting Code with ES Modules (`import` / `export`)

Create a helper file `math.js` that exports functions, and a main file `index.js` that imports and uses them.

```js
// math.js
// Named exports allow you to share multiple functions from one file
export function add(a, b) {
  return a + b;
}

export function multiply(a, b) {
  return a * b;
}
```

```js
// index.js
// Always include the ".js" extension when importing local files in ESM
import { add, multiply } from "./math.js";

console.log("2 + 3 =", add(2, 3));       // 5
console.log("4 * 5 =", multiply(4, 5));  // 20
```

---

## Example 2: Reading & Writing Text Files (`fs/promises`)

Node.js includes `fs/promises` out of the box—no `npm install` needed. Using `async`/`await` with `fs/promises` keeps your code clean and easy to read.

```js
// files-demo.js
import { writeFile, readFile, appendFile } from "fs/promises";

// 1. Write a brand-new file (creates it if missing, overwrites if it exists)
await writeFile("note.txt", "Hello from Node.js!\n", "utf-8");

// 2. Add another line to the end without erasing the existing content
await appendFile("note.txt", "Learning the fs module.\n", "utf-8");

// 3. Read the entire file back as a string (always pass "utf-8" for text)
const content = await readFile("note.txt", "utf-8");
console.log("File content:\n" + content);
```

---

## Example 3: Saving & Loading JSON Data

Most Node.js apps store structured data (like tasks, users, or settings) as **JSON**. You convert JavaScript objects/arrays to text with `JSON.stringify()`, and convert text back to JavaScript with `JSON.parse()`.

```js
// json-demo.js
import { writeFile, readFile } from "fs/promises";

const users = [
  { id: 1, name: "Alice", role: "Admin" },
  { id: 2, name: "Bob", role: "Member" },
];

// JSON.stringify(data, null, 2) formats the JSON with 2-space indentation
await writeFile("users.json", JSON.stringify(users, null, 2), "utf-8");

// Read the file and parse it back into a real JavaScript array
const rawText = await readFile("users.json", "utf-8");
const loadedUsers = JSON.parse(rawText);

console.log("First user's name:", loadedUsers[0].name); // Alice
```

---

## Key Concepts Quick Reference

| Concept | Purpose | Example |
| :--- | :--- | :--- |
| **`export`** | Makes a function, variable, or class available to other files | `export function add(a, b) {}` |
| **`import`** | Brings exported items into the current file | `import { add } from "./math.js"` |
| **`writeFile()`** | Creates or overwrites a file | `await writeFile("a.txt", "hi")` |
| **`appendFile()`** | Adds content to the end of an existing file | `await appendFile("a.txt", "more")` |
| **`readFile()`** | Reads a file's contents (use `"utf-8"` for text) | `await readFile("a.txt", "utf-8")` |
| **`JSON.stringify()`** | Converts a JS object/array into a JSON string | `JSON.stringify(obj, null, 2)` |
| **`JSON.parse()`** | Converts a JSON string back into a JS object/array | `JSON.parse(rawText)` |

---

## Common Mistakes / Tips

> **Tip:** Always pass `"utf-8"` as the encoding when calling `readFile("file.txt", "utf-8")`. Without it, Node.js returns a raw `Buffer` (like `<Buffer 48 65 6c 6c 6f>`) instead of readable text.

- **Forgetting `.js` in local imports:** In Node.js ES Modules, `import { add } from "./math"` will fail. You must write `import { add } from "./math.js"`.
- **Importing from `fs` instead of `fs/promises`:** The classic `fs` module uses older callback functions. Make sure your import path is `"fs/promises"` when using `await`.
- **Reading a file that doesn't exist:** Calling `readFile()` on a missing file throws an `ENOENT` error. Wrap it in `try / catch` if the file might not exist yet.

---

## Mini Exercise

1. Create a file named `tasks.js` (make sure `"type": "module"` is in your `package.json`).
2. Define a JavaScript array: `const tasks = ["Learn Node.js", "Practice fs/promises", "Build an API"];`.
3. Use `writeFile` and `JSON.stringify(tasks, null, 2)` to save the array into `tasks.json`.
4. Read `tasks.json` back with `readFile(..., "utf-8")` and convert it back into an array with `JSON.parse()`.
5. Loop through the loaded array (e.g., with `forEach`) and print each task numbered (`1. Learn Node.js`, etc.).
