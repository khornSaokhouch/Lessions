# Beginner 04: Path, OS & CLI Arguments

## 1. Built-in `path` and `os` Modules
```js
import path from "path";
import os from "os";

console.log("Current OS:", os.platform());
console.log("Joined path:", path.join("folder", "notes.json"));
```

## 2. Reading Command-Line Arguments (`process.argv`)
```js
// Run: node greet.js Alex
const name = process.argv[2] || "Guest";
console.log(`Hello, ${name}!`);
```

## Mini Exercise
Build a CLI calculator: `node calc.js 5 3` that adds the two numbers from `process.argv`.
