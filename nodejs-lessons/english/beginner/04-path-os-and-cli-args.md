# Beginner 04: Path, OS & CLI Arguments

## In Simple Words

When you write a Node.js program that runs on different computers (Windows, macOS, Linux), two tricky things happen:
1. **File paths look different:** Windows uses backslashes (`folder\notes.json`), while macOS and Linux use forward slashes (`folder/notes.json`). If you hardcode slashes, your code can break on another machine. The built-in **`path`** module builds safe, cross-platform paths for you.
2. **Users want to pass input from the terminal:** Just like you type `git commit -m "hello"`, your Node.js scripts can read words typed after `node script.js` using **`process.argv`**.

Meanwhile, the built-in **`os`** module lets your app inspect the computer it is running on—such as the operating system, CPU cores, or home directory.

---

## Example 1: Safe File Paths with `path`

Never glue file paths together with `+ "/" +`. Use `path.join()` and `path.resolve()` so Node.js picks the right separator for the current OS automatically.

```js
// path-demo.js
import path from "path";

// Safely joins folder and file names for any OS
const notesPath = path.join("data", "2026", "notes.json");
console.log("Joined path:", notesPath);

// Extracts useful parts from a path
console.log("File name:", path.basename(notesPath));   // notes.json
console.log("Extension:", path.extname(notesPath));    // .json
console.log("Folder:", path.dirname(notesPath));       // data/2026

// Converts a relative path into a full absolute path from your current directory
console.log("Absolute path:", path.resolve("notes.json"));
```

---

## Example 2: Inspecting the System with `os`

The `os` module is great for diagnostics, logging system info, or finding the user's home folder.

```js
// os-demo.js
import os from "os";

console.log("Operating System:", os.platform()); // e.g., "darwin" (Mac), "win32", "linux"
console.log("Home Directory:", os.homedir());    // e.g., /Users/alex
console.log("CPU Cores:", os.cpus().length);     // e.g., 8

// os.freemem() returns bytes; divide by 1024^3 to convert to Gigabytes
const freeGB = (os.freemem() / 1024 ** 3).toFixed(2);
console.log(`Free Memory: ${freeGB} GB`);
```

---

## Example 3: Reading Command-Line Arguments (`process.argv`)

When you run `node greet.js Alex`, Node.js puts every space-separated word into an array called `process.argv`:
- `process.argv[0]` → path to the `node` executable
- `process.argv[1]` → path to your script (`greet.js`)
- `process.argv[2]` and onward → the actual arguments you typed!

```js
// greet.js
// Run in terminal: node greet.js Alex --loud

// Grab all user arguments starting from index 2
const args = process.argv.slice(2);
const name = args[0] || "Guest";
const isLoud = args.includes("--loud");

let greeting = `Hello, ${name}!`;
if (isLoud) {
  greeting = greeting.toUpperCase();
}

console.log(greeting);
```

---

## Key Concepts Quick Reference

| Tool / Property | Purpose | Example |
| :--- | :--- | :--- |
| **`path.join(...)`** | Joins path segments using the OS's separator | `path.join("src", "app.js")` |
| **`path.resolve(...)`** | Returns a full absolute path | `path.resolve("data.json")` |
| **`path.extname(p)`** | Gets the file extension | `path.extname("pic.png")` → `".png"` |
| **`os.platform()`** | Identifies the OS (`win32`, `darwin`, `linux`) | `os.platform()` |
| **`os.homedir()`** | Returns the current user's home folder | `os.homedir()` |
| **`process.argv`** | Array of command-line arguments | `process.argv.slice(2)` |

---

## Common Mistakes / Tips

> **Tip:** Always use `process.argv.slice(2)` to skip the first two elements (`node` path and script path). That way, `args[0]` is always the first argument the user actually typed!

- **Forgetting that `process.argv` values are always strings:** If a user types `node calc.js 5 3`, `"5" + "3"` will give `"53"` instead of `8`! Always convert numbers with `Number(args[0])`.
- **Hardcoding `/` or `\` in paths:** Writing `"data\\file.txt"` breaks on Mac/Linux. Use `path.join("data", "file.txt")` instead.
- **Spaces in arguments:** If a user wants to pass a name with a space, like `"Alex Smith"`, they must wrap it in quotes in the terminal: `node greet.js "Alex Smith"`.

---

## Mini Exercise

1. Create a CLI calculator file named `calc.js`.
2. Read two numbers from `process.argv.slice(2)` and convert them with `Number()`.
3. Validate that both values are real numbers using `Number.isNaN()`. If either is missing or invalid, print `"Usage: node calc.js <num1> <num2>"` and exit.
4. Print the sum, difference, and product of the two numbers.
5. Test it in your terminal with `node calc.js 12 4` and `node calc.js hello 4`.
