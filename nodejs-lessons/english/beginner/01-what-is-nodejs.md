# Beginner 01: What is Node.js & Setup

## In Simple Words

For a long time, **JavaScript** only lived inside web browsers like Chrome or Safari. Its job was to make web pages interactive—showing popups, validating forms, or updating buttons when you clicked them.

**Node.js** is a runtime environment that takes JavaScript **out of the browser** and lets it run directly on your computer or on a server.

Think of JavaScript as a car engine, and the browser as a race track. Node.js puts that same engine inside a delivery truck—now it can drive on real roads, carry files, talk to databases, and serve data to thousands of users at once!

With Node.js, you can use one language (JavaScript) to build:
- **Backend APIs** (the server behind mobile apps and websites)
- **Command-Line (CLI) tools** (scripts you run in your terminal)
- **Automation scripts** (renaming files, scraping data, sending emails)

---

## Step 1: Check Your Installation

Before writing code, open your terminal and check that **Node.js** and **npm** (Node Package Manager, which installs third-party libraries) are installed:

```bash
# Prints your Node.js version (e.g., v20.11.0 or v22.0.0)
node -v

# Prints your npm version (e.g., 10.2.4)
npm -v
```

If both print version numbers, you are ready to go!

---

## Step 2: Your First Node.js Program

Create a file named `index.js` and run it directly with the `node` command. Notice there is no HTML file or browser needed.

```js
// index.js
// Variables and template literals work just like in browser JavaScript
const userName = "Developer";
const currentYear = new Date().getFullYear();

// console.log prints output directly to your terminal
console.log(`Hello, ${userName}! Welcome to Node.js in ${currentYear}.`);

// You also have access to Node-specific info like process.version
console.log(`Running on Node.js version: ${process.version}`);
```

Run it from your terminal:

```bash
node index.js
```

---

## Step 3: Initialize a Project with `package.json`

Every real Node.js project has a `package.json` file. Think of `package.json` as your project's **ID card and recipe book**—it tracks the project name, installed packages, and scripts you can run.

```bash
# Creates a default package.json file without asking interactive questions
npm init -y
```

Open the generated `package.json` and add `"type": "module"` so you can use modern **ES Modules** (`import` / `export`) instead of older `require()` syntax:

```json
{
  "name": "my-first-node-app",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "start": "node index.js"
  }
}
```

Now you can start your app using `npm start`!

---

## Key Concepts Quick Reference

| Term | What It Means | Example |
| :--- | :--- | :--- |
| **Node.js** | Runtime that executes JavaScript outside the browser | `node index.js` |
| **npm** | Package manager for installing libraries and running scripts | `npm install express` |
| **`package.json`** | Project manifest storing metadata, dependencies, and scripts | `"type": "module"` |
| **ES Modules (ESM)** | Modern standard for sharing code across files | `import` / `export` |
| **`process`** | Built-in global object with info about the running Node program | `process.version` |

---

## Common Mistakes / Tips

> **Tip:** Always add `"type": "module"` to your `package.json` right after running `npm init -y`. This lets you use clean, modern `import` and `export` statements everywhere in your project.

- **Running `node` in the wrong folder:** If you see `Error: Cannot find module '.../index.js'`, check your current folder with `pwd` (Mac/Linux) or `cd` (Windows) and make sure you are in the same directory as your `.js` file.
- **Forgetting to save the file:** Node.js reads the file from disk when you run `node index.js`. If your code changes don't seem to run, check that you saved the file in your editor.
- **Browser globals don't exist in Node:** Objects like `window` or `document` belong to the browser's webpage. Trying to use `document.querySelector()` in Node.js will throw a `ReferenceError`.

---

## Mini Exercise

1. Create a new folder called `node-intro` and move into it in your terminal (`mkdir node-intro && cd node-intro`).
2. Run `npm init -y` to create a `package.json` file, then add `"type": "module"` to it.
3. Create a file named `hello.js` that prints:
   - A welcome message with your name
   - The current local date and time using `new Date().toLocaleString()`
   - Your Node.js version using `process.version`
4. Run `node hello.js` in your terminal and verify all three lines appear.
