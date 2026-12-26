# Beginner 02: Modules & File System (`fs`)

## 1. Splitting Code with Modules

`math.js`:
```js
export function add(a, b) {
  return a + b;
}
```
`index.js`:
```js
import { add } from "./math.js";
console.log("2 + 3 =", add(2, 3));
```

---

## 2. Reading & Writing Files (`fs/promises`)

```js
import { writeFile, readFile } from "fs/promises";

await writeFile("note.txt", "Hello from Node.js!");
const content = await readFile("note.txt", "utf-8");
console.log("File content:", content);
```

## Mini Exercise
Save a JavaScript array `["Learn Node.js", "Build API"]` into `tasks.json` using `JSON.stringify(tasks, null, 2)`, then read it back with `JSON.parse()`.
