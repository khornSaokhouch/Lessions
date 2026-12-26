# Advanced 02: Type Narrowing & Type Guards

## In Simple Words

When a variable has a union type like `string | number` or `Success | Error`, TypeScript won't let you call `.toUpperCase()` directly because it might be a number.

**Type Narrowing** is the process of proving to TypeScript which specific type a value has inside an `if` block. Once narrowed, TypeScript unlocks full autocomplete and type safety for that branch.

---

## Step-by-Step Examples

### Example 1: Built-in Narrowing (`typeof`, `in`, `instanceof`)
```ts
function formatInput(value: string | number): string {
  if (typeof value === "string") {
    // TypeScript knows 'value' is string here
    return value.trim().toUpperCase();
  }
  // TypeScript knows 'value' MUST be number here
  return value.toFixed(2);
}
```

### Example 2: Discriminated Unions (The Cleanest Pattern)
```ts
// Give every union member a shared literal property like 'status' or 'type'
type ApiResult =
  | { status: "success"; data: string[] }
  | { status: "error"; message: string };

function handleResult(result: ApiResult): void {
  if (result.status === "success") {
    console.log("Items:", result.data.join(", ")); // ✅ 'data' exists here
  } else {
    console.error("Failed:", result.message);       // ✅ 'message' exists here
  }
}
```

### Example 3: Custom Type Guard (`is` Predicate)
```ts
interface Dog { bark: () => void; }
interface Cat { meow: () => void; }

// 'pet is Dog' tells TypeScript: if this returns true, treat 'pet' as a Dog
function isDog(pet: Dog | Cat): pet is Dog {
  return "bark" in pet;
}

function makeSound(pet: Dog | Cat): void {
  if (isDog(pet)) {
    pet.bark(); // ✅ Narrowed to Dog
  } else {
    pet.meow(); // ✅ Narrowed to Cat
  }
}
```

---

## Key Concepts & Rules

| Narrowing Technique | Checks What? | Example |
| :--- | :--- | :--- |
| `typeof x === "string"` | Primitives (`string`, `number`, `boolean`) | `if (typeof id === "number")` |
| `x instanceof Error` | Class instances | `if (err instanceof Error)` |
| `"prop" in obj` | Whether a property exists on an object | `if ("bark" in pet)` |
| Discriminated Union | Shared literal tag (`kind`, `status`, `type`) | `switch (event.type)` |
| Type Predicate (`x is T`) | Custom reusable check function | `function isUser(x: unknown): x is User` |

---

## Common Mistakes / Tips

> **Tip:** Always use **Discriminated Unions** (e.g., `type: "loading" | "success" | "error"`) for application state and API responses. They are much easier to read and maintain than nested `in` checks.

> **Tip:** Remember that `typeof null === "object"` in JavaScript! Always check `if (val !== null && typeof val === "object")` when checking for objects.

---

## Mini Exercise

1. Create a file `narrowing.ts`.
2. Define a discriminated union `Shape`:
   - `{ kind: "circle"; radius: number }`
   - `{ kind: "rectangle"; width: number; height: number }`
3. Write a function `getArea(shape: Shape): number` using a `switch (shape.kind)` statement to compute the area (`Math.PI * shape.radius ** 2` for circle, `width * height` for rectangle).
4. Test both shapes and compile with `npx tsc narrowing.ts`.
