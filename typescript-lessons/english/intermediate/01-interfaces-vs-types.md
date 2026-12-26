# Intermediate 01: Interfaces vs Types

## In Simple Words

Once your objects grow larger, writing `{ id: number; name: string; ... }` inline everywhere gets messy. Both **`interface`** and **`type`** let you create reusable blueprints (names) for your data shapes.

Think of `interface` as a blueprint specifically designed for **objects and classes** (which can be extended easily), while `type` (type alias) is a flexible label for **anything**—objects, unions, primitives, or tuples.

---

## Step-by-Step Examples

### Example 1: Defining an Object Shape with `interface` and `type`
```ts
// Using interface
interface User {
  readonly id: number;
  name: string;
  email: string;
}

// Using type alias
type Product = {
  readonly id: number;
  title: string;
  price: number;
};

const user: User = { id: 1, name: "Vanna", email: "vanna@example.com" };
const item: Product = { id: 10, title: "Mouse", price: 25 };
```

### Example 2: Extending (`extends` vs `&` Intersection)
```ts
// Interfaces use 'extends' to inherit properties
interface Person {
  name: string;
}

interface Employee extends Person {
  role: string;
  salary: number;
}

// Types use '&' (intersection) to combine shapes
type Timestamped = {
  createdAt: Date;
};

type LogEntry = Person & Timestamped & {
  action: string;
};
```

### Example 3: What Only `type` Can Do (Unions & Primitives)
```ts
// 'type' can alias primitives, unions, and tuples — 'interface' cannot!
type ID = string | number;
type Status = "pending" | "approved" | "rejected";
type Coordinates = [number, number]; // Tuple: [latitude, longitude]

const orderId: ID = "A-99";
const currentStatus: Status = "approved";
const phnomPenh: Coordinates = [11.5564, 104.9282];
```

---

## Key Concepts & Rules

| Feature | `interface` | `type` |
| :--- | :--- | :--- |
| **Describe objects** | ✅ Yes | ✅ Yes |
| **Unions (`A \| B`) & Primitives** | ❌ No | ✅ Yes |
| **Extending / Combining** | `extends` | `&` (Intersection) |
| **Declaration Merging** | ✅ Yes (two interfaces with same name merge) | ❌ No (duplicate error) |
| **Best Use Case** | Public APIs, object models, class contracts | Unions, tuples, function types, utility compositions |

---

## Common Mistakes / Tips

> **Tip:** Pick one style for object models and stay consistent across your project. Many teams use `interface` for object shapes and `type` for unions, tuples, and function signatures.

> **Tip:** Watch out for **declaration merging** with `interface`: if you accidentally declare `interface User` twice in the same file, TypeScript merges them instead of warning you! `type User` will warn you immediately about the duplicate name.

---

## Mini Exercise

1. Create a file `models.ts`.
2. Define an `interface BaseEntity` with `id: number` and `createdAt: string`.
3. Define an `interface Article extends BaseEntity` that adds `title: string`, `published: boolean`, and `tags: string[]`.
4. Define a `type ArticleStatus = "draft" | "published" | "archived"`.
5. Create a sample `Article` object and log it to the console.
