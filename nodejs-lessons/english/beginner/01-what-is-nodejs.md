# Beginner 01: What is Node.js & Setup

## 1. What is Node.js?

Normally, **JavaScript** only runs inside a browser. **Node.js** lets you run JavaScript **directly on your computer or server** to build backend APIs, CLI tools, and automation scripts.

## 2. Check Your Installation

```bash
node -v
npm -v
```

## 3. Your First Program (`index.js`)

```js
const name = "Developer";
console.log(`Hello, ${name}! Welcome to Node.js!`);
```
Run it:
```bash
node index.js
```

## 4. Initialize `package.json`

```bash
npm init -y
```
Add `"type": "module"` to `package.json` so you can use modern `import` / `export` syntax.

## Mini Exercise
Create `hello.js` that prints `new Date().toLocaleString()` and run it with `node hello.js`.
