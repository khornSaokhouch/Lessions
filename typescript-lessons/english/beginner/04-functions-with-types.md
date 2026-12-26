# Beginner 04: Functions with Types

## In Simple Words

Functions are the building blocks of your program—they take inputs, do some work, and return a result. With TypeScript, you can label **what inputs a function expects** (parameters) and **what output it promises to give back** (return type).

This acts like a contract: anyone calling your function knows exactly what to pass in, and TypeScript warns you if your function accidentally returns the wrong kind of data.

---

## Step-by-Step Examples

### Example 1: Parameters and Return Types
```ts
// Both parameters are numbers, and the return value must be a number
function add(a: number, b: number): number {
  return a + b;
}

const sum = add(5, 10); // ✅ 15
// add("5", 10);        // ❌ Error: Argument of type 'string' is not assignable to 'number'
```

### Example 2: Optional & Default Parameters
```ts
// 'greeting' has a default value; 'title' is optional (?)
function formatWelcome(
  name: string,
  greeting: string = "Hello",
  title?: string
): string {
  if (title) {
    return `${greeting}, ${title} ${name}!`;
  }
  return `${greeting}, ${name}!`;
}

console.log(formatWelcome("Bopha"));                 // "Hello, Bopha!"
console.log(formatWelcome("Bopha", "Suostei", "Ms."));// "Suostei, Ms. Bopha!"
```

### Example 3: Arrow Functions & `void` Return Type
```ts
// Use 'void' when a function does NOT return any value (e.g., only logs or updates UI)
const logMessage = (message: string): void => {
  console.log(`[LOG]: ${message}`);
};

logMessage("Server started");
```

---

## Key Concepts & Rules

| Feature | Syntax | Purpose |
| :--- | :--- | :--- |
| **Typed Parameter** | `(name: string)` | Enforces the type of argument passed in |
| **Return Type** | `(...): boolean` | Enforces what the function returns |
| **`void` Return** | `(...): void` | Indicates the function returns nothing |
| **Optional Param** | `(note?: string)` | Caller can omit this argument (`undefined`) |
| **Default Param** | `(tax: number = 0.1)` | Uses fallback value if omitted |

---

## Common Mistakes / Tips

> **Tip:** Optional parameters (`param?: string`) must come **after** required parameters. Writing `function test(a?: string, b: number)` will cause a TypeScript error!

> **Tip:** Even though TypeScript can often *infer* a function's return type, writing it explicitly on exported or shared functions is a best practice—it catches accidental `return` mistakes inside the function body.

---

## Mini Exercise

1. Create a file `functions.ts`.
2. Write a function `calculateDiscount(price: number, discountPercent: number = 10): number` that returns the final price after the discount.
3. Write an arrow function `printReceipt(item: string, finalPrice: number): void` that logs `"Item: <item> | Final Price: $<finalPrice>"`.
4. Call `calculateDiscount(100)` (using the default 10%) and `calculateDiscount(100, 25)` and pass the results to `printReceipt`.
5. Compile and run with `npx tsc functions.ts && node functions.js`.
