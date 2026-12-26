# Beginner 01: Why TypeScript & Setup

## In Simple Words

Imagine writing a letter and having a smart assistant check your spelling and grammar *before* you mail it. **TypeScript** is that assistant for **JavaScript**.

JavaScript is flexible, which makes it easy to start, but it also lets you accidentally pass a number where a string is expected, or misspell a property name—and you only find out when the app crashes in the browser. TypeScript adds **static types** on top of JavaScript so your editor and compiler catch those mistakes *before* your code ever runs.

---

## Step-by-Step Examples

### Example 1: Catching Bugs Before Running Code
```ts
// Plain JavaScript would allow this and fail silently or output "NaN" at runtime.
// TypeScript checks the types immediately in your editor!

function calculateTotal(price: number, quantity: number): number {
  return price * quantity;
}

const total1 = calculateTotal(10, 3); // ✅ Valid: returns 30
// const total2 = calculateTotal("10", 3); // ❌ Error: Argument of type 'string' is not assignable to 'number'
```

### Example 2: Setting Up a TypeScript Project
```bash
# 1. Initialize a new Node.js project
npm init -y

# 2. Install TypeScript as a dev dependency
npm install -D typescript

# 3. Create a tsconfig.json file with default compiler settings
npx tsc --init
```

### Example 3: Writing and Compiling Your First File
```ts
// src/hello.ts
const studentName: string = "Sokha";
const lessonNumber: number = 1;

function greet(name: string, lesson: number): string {
  return `Welcome, ${name}! You are on lesson ${lesson}.`;
}

console.log(greet(studentName, lessonNumber));
```

Run the compiler to turn `.ts` into `.js`, then run it with Node:
```bash
# Compile hello.ts into hello.js
npx tsc src/hello.ts

# Run the generated JavaScript file
node src/hello.js
```

---

## Key Concepts & Rules

| Concept | What It Means | Example |
| :--- | :--- | :--- |
| **Type Safety** | Variables and functions declare what kind of data they accept | `let age: number = 20;` |
| **Compiler (`tsc`)** | Converts `.ts` files into plain `.js` that browsers/Node understand | `npx tsc index.ts` |
| **`tsconfig.json`** | Configuration file controlling how strict TypeScript is | `"strict": true` |
| **Zero Runtime Cost** | Type annotations are removed when compiled to JavaScript | `: string` disappears in `.js` |

---

## Common Mistakes / Tips

> **Tip:** Always enable `"strict": true` inside `tsconfig.json`. It turns on the most helpful checks (like catching `null` and `undefined` errors early) and builds great habits from day one.

> **Tip:** Remember that browsers and Node.js (without extra tools) run JavaScript, not TypeScript directly. If your changes aren't showing up, make sure you ran `npx tsc` (or `npx tsc --watch`) to recompile!

---

## Mini Exercise

1. Create a new folder called `ts-practice` and open it in your terminal.
2. Run `npm init -y`, `npm install -D typescript`, and `npx tsc --init`.
3. Create a file named `intro.ts` with a function `introduce(name: string, age: number): string` that returns `"Hi, I am <name> and I am <age> years old."`.
4. Intentionally pass a number for `name` (e.g., `introduce(25, 25)`) and run `npx tsc intro.ts` to see the error message.
5. Fix the argument to a string, recompile, and run `node intro.js`.
