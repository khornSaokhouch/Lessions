# Intermediate 02: Array Methods (`map`, `filter`, `reduce`)

## In Simple Words
Instead of writing messy `for` loops every time you work with lists, JavaScript gives arrays built-in superpowers:
- **`map()`**: Transforms every item into something new (returns a new array of the same length).
- **`filter()`**: Keeps only items that pass a test (returns a shorter or equal array).
- **`reduce()`**: Combines all items into a single value (like a total sum).

---

## Step-by-Step Code Examples

### 1. Transforming Items with `.map()`
Use `.map()` when you want a new array based on each item in the original array:

```js
const prices = [10, 20, 30];

// Multiply every price by 2
const doubled = prices.map((price) => price * 2);

console.log(doubled); // [20, 40, 60]
console.log(prices);  // [10, 20, 30] (original is unchanged!)
```

### 2. Filtering Items with `.filter()`
Return `true` to keep an item, or `false` to skip it:

```js
const users = [
  { name: "Dara", active: true },
  { name: "Bopha", active: false },
  { name: "Vanna", active: true },
];

const activeUsers = users.filter((user) => user.active === true);
console.log(activeUsers); // [{ name: "Dara", ... }, { name: "Vanna", ... }]
```

### 3. Summing Values with `.reduce()` and Chaining Methods
You can chain `.filter()` and `.map()` together, then use `.reduce()` to get a total:

```js
const cart = [
  { item: "Book", price: 12, inStock: true },
  { item: "Pen", price: 2, inStock: false },
  { item: "Bag", price: 25, inStock: true },
];

const totalInStock = cart
  .filter((product) => product.inStock)          // Keep only in-stock items
  .reduce((sum, product) => sum + product.price, 0); // Start sum at 0

console.log(totalInStock); // 37
```

---

## Quick Reference: Array Methods

| Method | What It Returns | Mutates Original? |
| :--- | :--- | :--- |
| `.map(fn)` | New array with transformed items | No |
| `.filter(fn)` | New array with items where `fn` returns `true` | No |
| `.reduce(fn, init)` | Single accumulated value (number, object, etc.) | No |
| `.find(fn)` | First matching item (or `undefined`) | No |
| `.forEach(fn)` | `undefined` (just runs a side effect per item) | No |

---

## Common Mistakes & Tips

> **Tip:** Always pass a starting value (like `0`) as the second argument to `.reduce((acc, item) => ..., 0)`. Without it, `.reduce()` crashes on empty arrays!

> **Tip:** If you use `{ }` curly braces inside `.map()` or `.filter()`, don't forget `return`! Missing `return` makes `.map()` produce `[undefined, undefined, ...]`.

> **Tip:** Use `.find()` instead of `.filter()` when you only need **one** item (e.g., finding a user by ID)—`.find()` stops as soon as it finds the first match.

---

## Mini Exercise
Given `const scores = [45, 82, 91, 60, 38, 77];`:
1. Use `.filter()` to create `passingScores` (scores `>= 60`).
2. Use `.map()` on `passingScores` to add `5` bonus points to each score.
3. Use `.reduce()` to calculate the total sum of the bonus-adjusted passing scores.
4. Print all three results with `console.log()`.
