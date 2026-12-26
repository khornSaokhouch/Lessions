# Beginner 03: Arrays, Objects & Union Types

## In Simple Words

Real apps rarely work with just single numbers or strings—they work with **lists of items** (arrays), **grouped data** (objects), and values that can be **more than one type** (union types).

TypeScript lets you describe the exact contents of an array, the exact properties of an object, and allow flexible choices using the `|` (OR) symbol.

---

## Step-by-Step Examples

### Example 1: Typed Arrays
```ts
// Two ways to type an array (both mean the exact same thing)
const scores: number[] = [95, 88, 72];
const tags: Array<string> = ["typescript", "beginner"];

scores.push(100); // ✅ Valid
// scores.push("A+"); // ❌ Error: Argument of type 'string' is not assignable to 'number'
```

### Example 2: Typed Objects & Optional Properties
```ts
// Define the exact shape of an object
const product: {
  id: number;
  name: string;
  discount?: number; // '?' means this property is optional
} = {
  id: 101,
  name: "Mechanical Keyboard",
};

console.log(product.name); // "Mechanical Keyboard"
console.log(product.discount ?? 0); // 0 (if discount is undefined)
```

### Example 3: Union Types (`|`)
```ts
// A value that can be EITHER a string OR a number
let orderId: string | number;

orderId = "ORD-2026"; // ✅ Valid
orderId = 1045;       // ✅ Valid
// orderId = true;    // ❌ Error: boolean is not allowed

// Arrays can also hold union types
const mixedList: (string | number)[] = ["apple", 5, "banana", 10];
```

---

## Key Concepts & Rules

- **Array syntax:** Use `type[]` (e.g., `string[]`, `number[]`) for clean, readable array types.
- **Object shape:** List each property and its type inside `{ prop: type }`.
- **Optional properties:** Add `?` after the property name (`age?: number`) when a field might be omitted.
- **Union types (`|`):** Combine multiple allowed types (`string | null`, `"loading" | "done"`).
- **Readonly properties:** Prefix with `readonly` (`readonly id: number`) to prevent accidental modification.

---

## Common Mistakes / Tips

> **Tip:** Be careful with `(string | number)[]` vs `string | number[]`.
> - `(string | number)[]` means an array that can contain both strings and numbers.
> - `string | number[]` means *either* a single string *or* an array of numbers!

> **Tip:** When accessing an optional property like `product.discount`, TypeScript treats its type as `number | undefined`. Always check for `undefined` or use nullish coalescing (`??`) before doing math with it.

---

## Mini Exercise

1. Create a file `collections.ts`.
2. Create an array `fruits: string[]` with 3 fruit names.
3. Define an object `student` with properties `id` (number), `name` (string), `email` (optional string), and `scores` (array of numbers).
4. Create a variable `idCode: string | number` and test assigning both `"STU-01"` and `101` to it.
5. Try adding a `boolean` to `fruits` to confirm TypeScript blocks it, then fix it and compile.
