# Lesson 2: Modules & File System (`fs`)

## 1. Splitting Code with Modules

Instead of putting all code in one huge file, you can split functions into separate files and `export` / `import` them.

### `math.js`
```js
export function add(a, b) {
  return a + b;
}

export function multiply(a, b) {
  return a * b;
}
```

### `index.js`
```js
import { add, multiply } from "./math.js";

console.log("2 + 3 =", add(2, 3));
console.log("4 * 5 =", multiply(4, 5));
```

---

## 2. Reading & Writing Files (`fs/promises`)

Node.js comes with built-in modules. The **`fs`** (File System) module lets you read and save files on your computer!

```js
import { writeFile, readFile } from "fs/promises";

// 1. Write text to a file
await writeFile("note.txt", "Hello from Node.js!");
console.log("File saved!");

// 2. Read text from the file
const content = await readFile("note.txt", "utf-8");
console.log("File content:", content);
```

Run `node index.js` and you will see `note.txt` appear in your folder!

---

## Mini Exercise

1. Create a script that saves a JavaScript array `["Learn Node.js", "Build API"]` into `tasks.json` using `JSON.stringify(tasks, null, 2)`.
2. Read `tasks.json` back and convert it to a JavaScript array using `JSON.parse(content)`.
