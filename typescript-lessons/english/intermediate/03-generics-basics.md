# Intermediate 03: Generics Basics

## In Simple Words

Imagine a **shipping box**: the box doesn't care whether you put shoes, books, or a laptop inside—it wraps whatever you give it safely. **Generics** (`<T>`) are like reusable boxes for your functions and types.

Without generics, you'd either write duplicate functions (`getFirstString`, `getFirstNumber`) or lose type safety with `any`. Generics let you write one function or type that **remembers the exact type** you passed in.

---

## Step-by-Step Examples

### Example 1: Generic Function
```ts
// <T> is a type placeholder. TypeScript fills it in based on the argument!
function getFirstItem<T>(items: T[]): T | undefined {
  return items[0];
}

const firstNum = getFirstItem([10, 20, 30]);       // Inferred as number | undefined
const firstWord = getFirstItem(["a", "b", "c"]);   // Inferred as string | undefined
```

### Example 2: Generic Interface (Great for API Responses)
```ts
// Wrap any data type inside a standard API response structure
interface ApiResponse<T> {
  success: boolean;
  data: T;
  error?: string;
}

interface Book {
  title: string;
  pages: number;
}

const bookResponse: ApiResponse<Book> = {
  success: true,
  data: { title: "Clean Code", pages: 464 },
};
```

### Example 3: Generic Constraints (`extends`)
```ts
// Restrict <T> so it MUST have a 'length' property
function logLength<T extends { length: number }>(item: T): number {
  console.log(`Length is: ${item.length}`);
  return item.length;
}

logLength("Hello");       // ✅ strings have .length
logLength([1, 2, 3, 4]);  // ✅ arrays have .length
// logLength(123);        // ❌ Error: number does not have a 'length' property
```

---

## Key Concepts & Rules

| Concept | Syntax | What It Does |
| :--- | :--- | :--- |
| **Type Parameter** | `<T>` | Placeholder for a type provided when used |
| **Multiple Generics** | `<K, V>` | Use multiple placeholders (e.g., Key and Value) |
| **Constraint** | `<T extends Base>` | Requires `T` to have at least the properties of `Base` |
| **Default Generic** | `<T = string>` | Uses `string` if the caller doesn't specify `T` |

---

## Common Mistakes / Tips

> **Tip:** You don't always have to write `<string>` when calling a generic function (`getFirstItem<string>(["a"])`). TypeScript usually **infers** `T` automatically from the argument you pass!

> **Tip:** Use clear names for generics when there are multiple: `T` (Type) for single generics, `TData` / `TError` for APIs, or `K` / `V` for Key/Value maps.

---

## Mini Exercise

1. Create a file `generics.ts`.
2. Write a generic function `wrapInArray<T>(value: T): T[]` that takes any value and returns it inside a 1-element array (`[value]`).
3. Create a generic interface `PaginatedList<T>` with `items: T[]`, `total: number`, and `page: number`.
4. Use `PaginatedList<{ id: number; name: string }>` to create a sample list of 2 users.
5. Compile and verify there are no TypeScript errors.
