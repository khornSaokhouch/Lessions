# Beginner 02: Conditions & Loops

## In Simple Words
**Conditions** (`if` / `else`) let your program make decisions—like *"If it's raining, bring an umbrella; otherwise, wear sunglasses."* **Loops** (`for`, `while`) let your program repeat an action automatically—like printing numbers 1 to 100 without writing 100 lines of code.

---

## Step-by-Step Code Examples

### 1. Making Decisions with `if`, `else if`, and `else`
JavaScript checks each condition from top to bottom and runs the first block that is `true`:

```js
const score = 82;

if (score >= 90) {
  console.log("Grade: A");
} else if (score >= 75) {
  console.log("Grade: B"); // Runs because 82 >= 75
} else if (score >= 50) {
  console.log("Grade: C");
} else {
  console.log("Try again!");
}
```

### 2. Repeating Tasks with a `for` Loop
A `for` loop has three parts: `(start; condition; step)`. This loop counts from `1` to `5`:

```js
for (let i = 1; i <= 5; i++) {
  console.log(`Step ${i}`);
}
// Output:
// Step 1
// Step 2
// Step 3
// Step 4
// Step 5
```

### 3. Looping with `while` and `break`
A `while` loop keeps running as long as its condition stays `true`:

```js
let lives = 3;

while (lives > 0) {
  console.log(`Playing... Lives left: ${lives}`);
  lives--; // Decrease lives by 1 each round (prevents infinite loop!)
}

console.log("Game Over!");
```

---

## Quick Reference: Comparison & Loop Tools

| Syntax | Meaning | Example |
| :--- | :--- | :--- |
| `===` / `!==` | Strictly equal / not equal (checks type & value) | `age === 18` |
| `>`, `<`, `>=`, `<=` | Greater than, less than, etc. | `score >= 50` |
| `&&` (AND) / `\|\|` (OR) | Combine conditions | `isLoggedIn && isAdmin` |
| `for (...)` | Repeat a known number of times | `for (let i = 0; i < 5; i++)` |
| `while (...)` | Repeat while a condition is true | `while (count < 10)` |
| `break` / `continue` | Exit loop early / skip to next iteration | `if (i === 3) break;` |

---

## Common Mistakes & Tips

> **Tip:** Always use **`===`** (three equals) instead of `==` (two equals). `5 == "5"` is `true` in JavaScript, which causes sneaky bugs, whereas `5 === "5"` is safely `false`.

> **Tip:** Beware of **infinite loops**! In a `while` loop, make sure something inside the loop changes the condition (like `lives--`), otherwise your browser tab will freeze.

> **Tip:** Don't confuse `=` (assignment: `let x = 5`) with `===` (comparison: `if (x === 5)`).

---

## Mini Exercise
Write a small "Even & Odd Checker" script:
1. Write a `for` loop that runs from `1` to `10`.
2. Inside the loop, use an `if / else` statement with the remainder operator `%` (`i % 2 === 0`) to check if `i` is even or odd.
3. Print `"2 is even"`, `"3 is odd"`, etc., using `console.log`.
4. **Bonus:** Stop the loop early if `i === 7` using `break`.
