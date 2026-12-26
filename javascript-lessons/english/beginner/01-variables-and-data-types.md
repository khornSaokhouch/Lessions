# Beginner 01: Variables & Data Types

## In Simple Words
A **variable** is like a labeled storage box where you keep information (a name, a score, a true/false flag) so your program can use or update it later. **Data types** describe *what kind* of value is inside the box—text, numbers, booleans, or empty values.

---

## Step-by-Step Code Examples

### 1. Declaring Variables with `const` and `let`
In modern JavaScript, use `const` by default (for values that won't be reassigned) and `let` only when the value needs to change:

```js
const studentName = "Alex"; // Cannot be reassigned later
let score = 10;             // Can be updated later

score = 15;                 // Works! score is now 15
// studentName = "Sam";     // Error! Cannot reassign a const variable

console.log(studentName, score); // Output: Alex 15
```

### 2. The Core Primitive Data Types
JavaScript has several built-in data types. You can check any value's type using `typeof`:

```js
const greeting = "Hello!";    // String (text inside quotes)
const age = 21;               // Number (integers or decimals like 3.14)
const isOnline = true;        // Boolean (true or false)
let middleName;               // Undefined (declared, but no value given yet)
const selectedItem = null;    // Null (intentionally empty)

console.log(typeof greeting);     // "string"
console.log(typeof age);          // "number"
console.log(typeof isOnline);     // "boolean"
console.log(typeof middleName);   // "undefined"
```

### 3. Template Literals (Combining Text & Variables)
Use backticks `` ` `` and `${...}` to cleanly insert variables into strings:

```js
const firstName = "Dara";
const lessonsDone = 3;

// Template literal (recommended)
const message = `Hi ${firstName}, you completed ${lessonsDone} lessons!`;
console.log(message); // Hi Dara, you completed 3 lessons!
```

---

## Quick Reference: Variables & Data Types

| Keyword / Type | Meaning | Example |
| :--- | :--- | :--- |
| `const` | Constant reference (cannot reassign) | `const pi = 3.14;` |
| `let` | Reassignable variable | `let count = 0;` |
| `String` | Text wrapped in quotes (`"..."` or `'...'`) | `"Cambodia"` |
| `Number` | Whole numbers or decimals | `42`, `9.5` |
| `Boolean` | Logical true or false | `true`, `false` |
| `undefined` | Variable created without a value | `let x;` |
| `null` | Intentionally empty value | `let user = null;` |

---

## Common Mistakes & Tips

> **Tip:** Avoid using `var` in modern JavaScript. Always use `const` first, and switch to `let` only if you need to reassign the variable.

> **Tip:** Be careful with quotes! `"10"` (with quotes) is a **String**, while `10` (without quotes) is a **Number**. `"10" + 5` gives `"105"`, not `15`!

> **Tip:** Fun JavaScript quirk: `typeof null` returns `"object"` due to a historic bug in JavaScript—even though `null` is a primitive empty value.

---

## Mini Exercise
Open your browser console (or a `.js` file with Node.js) and practice:
1. Create a `const` variable called `myName` with your name (String).
2. Create a `let` variable called `points` starting at `0` (Number).
3. Create a `const` variable called `isLearning` set to `true` (Boolean).
4. Add `25` to `points` (`points = points + 25;`).
5. Use a template literal `` `...` `` with `console.log` to print: `"Alex has 25 points. Learning: true"`.
