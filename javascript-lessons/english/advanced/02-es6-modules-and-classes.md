# Advanced 02: ES6 Modules & Classes

## In Simple Words
As your codebase grows, putting everything in one giant file becomes hard to manage. **ES6 Modules** let you split code into clean, separate files using `export` and `import`. **Classes** provide a clean blueprint for creating objects that share the same properties and methods (like a `User` or `Product` template).

---

## Step-by-Step Code Examples

### 1. Exporting & Importing Modules
Split reusable helpers into `math.js` and import them in `main.js`:

```js
// math.js
export const PI = 3.14159;

export function add(a, b) {
  return a + b;
}

export default function multiply(a, b) {
  return a * b;
}
```

```js
// main.js
import multiply, { PI, add } from "./math.js";

console.log(add(2, 3));      // 5
console.log(multiply(4, 5)); // 20
console.log(PI);             // 3.14159
```

### 2. Creating a Blueprint with `class`
A `class` uses `constructor()` to set initial properties and methods for shared behavior:

```js
class Student {
  constructor(name, grade) {
    this.name = name;
    this.grade = grade;
  }

  introduce() {
    return `Hi, I'm ${this.name} in grade ${this.grade}.`;
  }
}

const s1 = new Student("Sokha", 12);
console.log(s1.introduce()); // Hi, I'm Sokha in grade 12.
```

### 3. Inheritance with `extends` and `super`
A child class can inherit everything from a parent class and add its own features:

```js
class Animal {
  constructor(name) {
    this.name = name;
  }
  speak() {
    return `${this.name} makes a sound.`;
  }
}

class Dog extends Animal {
  speak() {
    return `${this.name} barks!`;
  }
}

const dog = new Dog("Rex");
console.log(dog.speak()); // Rex barks!
```

---

## Quick Reference: Modules & Classes

| Syntax | Purpose |
| :--- | :--- |
| `export const x = ...` | Named export (import with `{ x }`) |
| `export default ...` | Default export (one per file; import with any name) |
| `import { x } from "./file.js"` | Imports named exports |
| `class Name { constructor() {} }` | Defines an object blueprint |
| `new Name(...)` | Creates an instance of a class |
| `extends` / `super()` | Inherits from a parent class / calls parent constructor |

---

## Common Mistakes & Tips

> **Tip:** In the browser, `<script type="module" src="main.js"></script>` is required for `import` / `export` to work. Also, modules must be served over a local server (like VS Code Live Server), not `file://`.

> **Tip:** Always include the `.js` file extension in browser imports (e.g., `"./math.js"`, not `"./math"`).

> **Tip:** In a subclass `constructor`, you must call `super(...)` before using `this`.

---

## Mini Exercise
1. Create `utils.js` and export a `formatCurrency(amount)` function that returns `` `$${amount.toFixed(2)}` ``.
2. Create `product.js` with a `Product` class (`name`, `price`, and a `describe()` method).
3. In `app.js`, import both and create a `new Product("Laptop", 799)` and log its formatted description.
