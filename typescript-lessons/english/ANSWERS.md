# TypeScript Homework Answers

Complete working solutions for all **10 homework problems** in [HOMEWORK.md](./HOMEWORK.md).

---

## Beginner

### Answer 1: Fix Type Bugs & Setup Check (`ex01-setup.ts`)

```ts
function calculateTotal(price: number, quantity: number): number {
  return price * quantity;
}

function formatGreeting(name: string): string {
  return `Hello, ${name}`;
}

console.log("Total:", calculateTotal(20, 3));
console.log(formatGreeting("Dara"));

// Invalid call — TypeScript rejects passing a string ("10") where a number is expected:
// calculateTotal("10", 2);
```

**Explanation:** Adding `: number` and `: string` parameter/return annotations lets TypeScript catch mismatched types at compile time before the code ever runs.

---

### Answer 2: Basic Types & Inference (`ex02-basics.ts`)

```ts
const courseTitle: string = "TypeScript 101";
const lessonCount: number = 10;
const isPublished: boolean = true;

// TypeScript automatically infers number and string here
const studentScore = 95;
const studentName = "Sokha";

function getPassStatus(score: number): boolean {
  return score >= 60;
}

console.log(`Course: ${courseTitle} (${lessonCount} lessons, Published: ${isPublished})`);
console.log(`${studentName} scored ${studentScore} — Passed: ${getPassStatus(studentScore)}`);
```

**Explanation:** Explicit types are useful for documentation and function boundaries, while local variables with initial values can rely on TypeScript's type inference.

---

### Answer 3: Arrays, Objects & Union Types (`ex03-arrays-unions.ts`)

```ts
const tags: string[] = ["typescript", "hardware", "office"];

let productId: string | number = "SKU-101";
productId = 101;

const product: {
  id: string | number;
  name: string;
  price: number;
  inStock: boolean;
} = {
  id: productId,
  name: "Mechanical Keyboard",
  price: 75,
  inStock: true,
};

console.log(`Product #${product.id}: ${product.name} ($${product.price}) — In Stock: ${product.inStock}`);
console.log(`Tags: ${tags.join(", ")}`);
```

**Explanation:** `string[]` enforces an array of strings, and `string | number` allows either a string or numeric ID.

---

### Answer 4: Typed Functions & Optional Parameters (`ex04-functions.ts`)

```ts
function applyDiscount(price: number, discountPercent: number = 10): number {
  return price - (price * discountPercent) / 100;
}

function logOrder(item: string, note?: string): void {
  if (note) {
    console.log(`Order: ${item} (Note: ${note})`);
  } else {
    console.log(`Order: ${item}`);
  }
}

console.log(applyDiscount(100));
console.log(applyDiscount(200, 25));
logOrder("Laptop");
logOrder("Mouse", "Leave at reception");
```

**Explanation:** `discountPercent: number = 10` provides a default value, `note?: string` marks an optional parameter (`string | undefined`), and `: void` indicates no return value.

---

## Intermediate

### Answer 5: Interfaces vs Types (`ex05-interfaces.ts`)

```ts
type UserId = string | number;

interface User {
  readonly id: UserId;
  name: string;
  email?: string;
}

interface AdminUser extends User {
  permissions: string[];
}

const admin: AdminUser = {
  id: "ADM-01",
  name: "Lina",
  permissions: ["read", "write", "delete"],
};

console.log(`Admin: ${admin.name} | Permissions: ${admin.permissions.join(", ")}`);
```

**Explanation:** `type` creates a union alias (`UserId`), while `interface` supports `extends` inheritance and `readonly` / optional (`?`) properties.

---

### Answer 6: Enums & Literal Types (`ex06-literals.ts`)

```ts
type OrderStatus = "pending" | "shipped" | "delivered" | "cancelled";

enum Priority {
  Low = "LOW",
  Medium = "MEDIUM",
  High = "HIGH",
}

function describeOrder(status: OrderStatus, priority: Priority): string {
  return `Order is currently ${status.toUpperCase()} [Priority: ${priority}]`;
}

console.log(describeOrder("shipped", Priority.High));
```

**Explanation:** Literal union types (`OrderStatus`) and string `enum`s (`Priority`) prevent typos by restricting inputs to exact allowed values.

---

### Answer 7: Generic Box & API Wrapper (`ex07-generics.ts`)

```ts
function getFirstItem<T>(items: T[]): T | undefined {
  return items[0];
}

interface ApiResponse<T> {
  success: boolean;
  data: T;
  timestamp: number;
}

const tagsResponse: ApiResponse<string[]> = {
  success: true,
  data: ["alpha", "beta"],
  timestamp: Date.now(),
};

const userResponse: ApiResponse<{ id: number; name: string }> = {
  success: true,
  data: { id: 1, name: "Dara" },
  timestamp: Date.now(),
};

console.log("First number:", getFirstItem([10, 20, 30]));
console.log("First word:", getFirstItem(tagsResponse.data));
console.log("User response:", userResponse);
```

**Explanation:** The type parameter `<T>` lets `getFirstItem` and `ApiResponse` work with any type while preserving full type safety for the returned or wrapped value.

---

## Advanced

### Answer 8: Utility Types (`ex08-utilities.ts`)

```ts
interface UserProfile {
  id: number;
  username: string;
  email: string;
  passwordHash: string;
  bio: string;
}

type PublicUser = Omit<UserProfile, "passwordHash">;
type UserPreview = Pick<UserProfile, "id" | "username">;

function updateProfile(user: UserProfile, updates: Partial<UserProfile>): UserProfile {
  return { ...user, ...updates };
}

const originalUser: UserProfile = {
  id: 1,
  username: "sokha_dev",
  email: "sokha@example.com",
  passwordHash: "hashed_secret",
  bio: "Learning JS",
};

const updatedUser = updateProfile(originalUser, { bio: "Learning TypeScript!" });
const preview: UserPreview = { id: updatedUser.id, username: updatedUser.username };
const publicCard: PublicUser = {
  id: updatedUser.id,
  username: updatedUser.username,
  email: updatedUser.email,
  bio: updatedUser.bio,
};

const roleCounts: Record<"admin" | "member", number> = {
  admin: 2,
  member: 15,
};

console.log("Updated:", publicCard);
console.log("Preview:", preview);
console.log("Role counts:", roleCounts);
```

**Explanation:** `Omit` removes sensitive fields, `Pick` selects a subset, `Partial` makes every property optional for patch updates, and `Record` maps keys to a value type.

---

### Answer 9: Discriminated Unions & Type Guards (`ex09-narrowing.ts`)

```ts
type NetworkState =
  | { status: "loading" }
  | { status: "success"; data: string }
  | { status: "error"; message: string };

function renderState(state: NetworkState): string {
  switch (state.status) {
    case "loading":
      return "Loading data...";
    case "success":
      return `Loaded: ${state.data}`;
    case "error":
      return `Error: ${state.message}`;
  }
}

function isStringArray(val: unknown): val is string[] {
  return Array.isArray(val) && val.every((item) => typeof item === "string");
}

console.log(renderState({ status: "loading" }));
console.log(renderState({ status: "success", data: "User list ready" }));
console.log(renderState({ status: "error", message: "404 Not Found" }));
console.log('isStringArray(["a", "b"]):', isStringArray(["a", "b"]));
```

**Explanation:** Switching on the shared discriminant `state.status` narrows `NetworkState` to the exact branch. The `val is string[]` predicate tells TypeScript the checked `unknown` value is a `string[]`.

---

### Answer 10: Typed React Component & API Fetch (`ex10-react-api.tsx`)

```tsx
import React, { useEffect, useState } from "react";

interface Post {
  id: number;
  title: string;
  body: string;
}

interface PostListProps {
  initialLimit?: number;
}

async function fetchPosts(limit: number): Promise<Post[]> {
  const res = await fetch(`https://jsonplaceholder.typicode.com/posts?_limit=${limit}`);
  if (!res.ok) {
    throw new Error(`HTTP ${res.status}: Failed to fetch posts`);
  }
  const data: Post[] = await res.json();
  return data;
}

export function PostList({ initialLimit = 5 }: PostListProps) {
  const [posts, setPosts] = useState<Post[]>([]);
  const [loading, setLoading] = useState<boolean>(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    let active = true;

    async function load() {
      try {
        setLoading(true);
        const result = await fetchPosts(initialLimit);
        if (active) {
          setPosts(result);
          setError(null);
        }
      } catch (err) {
        if (active) {
          setError(err instanceof Error ? err.message : "Unknown error");
        }
      } finally {
        if (active) {
          setLoading(false);
        }
      }
    }

    load();
    return () => {
      active = false;
    };
  }, [initialLimit]);

  if (loading) return <p>Loading posts...</p>;
  if (error) return <p>Error: {error}</p>;

  return (
    <ul>
      {posts.map((post) => (
        <li key={post.id}>
          <strong>{post.title}</strong>
        </li>
      ))}
    </ul>
  );
}
```

**Explanation:** Explicitly types props (`PostListProps`), state hooks (`useState<Post[]>`, `useState<string | null>`), and the async API response (`Promise<Post[]>`), while safely narrowing `err` in `catch` using `err instanceof Error`.
