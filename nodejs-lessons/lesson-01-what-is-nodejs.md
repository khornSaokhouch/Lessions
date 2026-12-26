# Lesson 1: What is Node.js & Setup

## 1. What is Node.js? (In Simple Words)

Normally, **JavaScript** only runs inside a web browser (Chrome, Safari).
**Node.js** lets you run JavaScript **directly on your computer or server**!

With Node.js, you can build:
- Backend APIs (for Next.js, mobile apps, etc.)
- Command-line tools and automation scripts
- Real-time apps (chat, notifications)

---

## 2. Check Your Installation

Open your terminal and run:
```bash
node -v
npm -v
```
- `node` runs your JavaScript files.
- `npm` (Node Package Manager) installs useful libraries built by other developers.

---

## 3. Your First Node.js Program

1. Create a folder and open it:
   ```bash
   mkdir my-node-app
   cd my-node-app
   ```
2. Create a file called `index.js`:
   ```js
   const name = "Developer";
   console.log(`Hello, ${name}! Welcome to Node.js!`);
   ```
3. Run it in your terminal:
   ```bash
   node index.js
   ```

---

## 4. Initialize `package.json`

Every Node.js project has a `package.json` file that describes the project and lists installed packages:
```bash
npm init -y
```
To use modern `import` / `export` syntax, open `package.json` and add:
```json
"type": "module"
```

---

## Mini Exercise

1. Create `hello.js` that prints the current date and time using `new Date().toLocaleString()`.
2. Run it with `node hello.js`.
