# Beginner 02: Basic Types & Type Inference

## In Simple Words

Every piece of data in your program has a shape or category—like text, a number, or a true/false flag. In TypeScript, these categories are called **types**.

You can write types yourself (**explicit type annotation**), or let TypeScript figure them out automatically (**type inference**). TypeScript is smart: if you write `let score = 100;`, it automatically knows `score` is a `number` without you needing to write `: number`.

---

## Step-by-Step Examples

### Example 1: Explicit Type Annotations
```ts
// Primitive types: string, number, boolean
const username: string = "Dara";
const price: number = 19.99;
const isLoggedIn: boolean = true;

// Once a variable has a type, you cannot assign a different type to it
let points: number = 50;
points = 75;       // ✅ OK
// points = "high"; // ❌ Error: Type 'string' is not assignable to type 'number'
```

### Example 2: Type Inference in Action
```ts
// TypeScript automatically infers the type from the initial value
let city = "Phnom Penh"; // Inferred as string
let year = 2026;         // Inferred as number
let isActive = false;    // Inferred as boolean

// city = 123; // ❌ Error: Type 'number' is not assignable to type 'string'
```

### Example 3: `any` vs `unknown` (Handling Uncertain Data)
```ts
// ❌ Avoid 'any' — it turns off TypeScript's protection completely
let riskyData: any = "hello";
riskyData = 42;
// riskyData.toUpperCase(); // No error in editor, but CRASHES at runtime!

// ✅ Prefer 'unknown' — forces you to check the type before using it
let safeData: unknown = "hello";
if (typeof safeData === "string") {
  console.log(safeData.toUpperCase()); // ✅ Safe! TypeScript knows it's a string here
}
```

---

## Key Concepts & Rules

| Type | Description | Example |
| :--- | :--- | :--- |
| `string` | Text values | `"Hello"`, `'TS'`, `` `Hi ${name}` `` |
| `number` | All numbers (integers & decimals) | `10`, `3.14`, `-5` |
| `boolean` | Logical true or false | `true`, `false` |
| `null` / `undefined` | Empty or uninitialized values | `let x: null = null;` |
| `unknown` | Safer alternative to `any`; requires a check first | `if (typeof val === "string")` |
| `any` | Disables type checking (use only as a last resort) | `let data: any = ...` |

---

## Common Mistakes / Tips

> **Tip:** Don't over-annotate! If you initialize a variable right away (`const count = 0;`), let TypeScript infer the type. Add explicit types when a variable is declared without an initial value (`let status: string;`) or for function parameters.

> **Tip:** Never use `any` just to silence a red squiggly line. Using `unknown` + a `typeof` check keeps your app safe from runtime crashes.

---

## Mini Exercise

1. Create a file `basics.ts`.
2. Declare three variables using **type inference**: `courseTitle` (a string), `totalLessons` (a number), and `isPublished` (a boolean).
3. Declare one variable `certificateId` with an **explicit** type `string | null` and set it to `null`.
4. Write a variable `userInput: unknown = "typescript"`. Use an `if (typeof userInput === "string")` block to print its length (`userInput.length`).
5. Compile with `npx tsc basics.ts` and verify there are zero errors.
