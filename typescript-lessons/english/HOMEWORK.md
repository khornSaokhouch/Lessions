# TypeScript Homework (10 Problems)

Complete all **10 homework problems** below—each problem corresponds directly to one of the 10 lessons in this course (**4 Beginner**, **3 Intermediate**, **3 Advanced**).

Compile and check your `.ts` files with `npx tsc --noEmit` (or `npx tsx file.ts` to run). Check [ANSWERS.md](./ANSWERS.md) only after attempting each problem yourself.

---

## Beginner (4 Problems)

### Problem 1: Fix Type Bugs & Setup Check (Lesson: Beginner 01 — Why TypeScript & Setup)
Create `ex01-setup.ts` and add explicit TypeScript types so the compiler catches invalid calls.

**Requirements:**
1. Write `function calculateTotal(price: number, quantity: number): number` that returns `price * quantity`.
2. Write `function formatGreeting(name: string): string` that returns `"Hello, " + name`.
3. Call both functions with valid arguments and log the results.
4. Add a commented-out invalid call (e.g., `// calculateTotal("10", 2)`) and explain in a comment why TypeScript rejects it.

**Expected Output:**
```text
Total: 60
Hello, Dara
```

---

### Problem 2: Basic Types & Inference (Lesson: Beginner 02 — Basic Types & Inference)
Create `ex02-basics.ts` demonstrating explicit annotations vs. TypeScript's automatic type inference.

**Requirements:**
1. Declare `courseTitle: string = "TypeScript 101"`, `lessonCount: number = 10`, and `isPublished: boolean = true` with explicit types.
2. Declare `studentScore = 95` and `studentName = "Sokha"` **without** explicit type annotations (rely on inference).
3. Write a function `getPassStatus(score: number): boolean` that returns `score >= 60`.
4. Log a summary string using all variables.

**Expected Output:**
```text
Course: TypeScript 101 (10 lessons, Published: true)
Sokha scored 95 — Passed: true
```

---

### Problem 3: Arrays, Objects & Union Types (Lesson: Beginner 03 — Arrays, Objects & Unions)
Create `ex03-arrays-unions.ts` to model a product inventory item with union IDs.

**Requirements:**
1. Declare `tags: string[]` with 3 technology tags.
2. Declare `productId: string | number` and test assigning both `"SKU-101"` and `101`.
3. Create a typed object `product: { id: string | number; name: string; price: number; inStock: boolean }`.
4. Log the product details and tags joined by `", "`.

**Expected Output:**
```text
Product #101: Mechanical Keyboard ($75) — In Stock: true
Tags: typescript, hardware, office
```

---

### Problem 4: Typed Functions & Optional Parameters (Lesson: Beginner 04 — Functions with Types)
Create `ex04-functions.ts` with typed parameters, optional parameters, default parameters, and `void`.

**Requirements:**
1. Write `applyDiscount(price: number, discountPercent: number = 10): number` that returns the discounted price.
2. Write `logOrder(item: string, note?: string): void` that logs `"Order: <item>"` and appends `" (Note: <note>)"` only if `note` is provided.
3. Call `applyDiscount(100)` (using default) and `applyDiscount(200, 25)`, and call `logOrder` both with and without `note`.

**Expected Output:**
```text
90
150
Order: Laptop
Order: Mouse (Note: Leave at reception)
```

---

## Intermediate (3 Problems)

### Problem 5: Interfaces vs Types (Lesson: Intermediate 01 — Interfaces vs Types)
Create `ex05-interfaces.ts` to model users and admins using `interface` inheritance and `type` aliases.

**Requirements:**
1. Define a `type UserId = string | number;`.
2. Define an `interface User` with `readonly id: UserId`, `name: string`, and optional `email?: string`.
3. Define `interface AdminUser extends User` adding `permissions: string[]`.
4. Create one `AdminUser` object and log their name and permissions.

**Expected Output:**
```text
Admin: Lina | Permissions: read, write, delete
```

---

### Problem 6: Enums & Literal Types (Lesson: Intermediate 02 — Enums & Literal Types)
Create `ex06-literals.ts` to restrict values to a fixed set of choices.

**Requirements:**
1. Define `type OrderStatus = "pending" | "shipped" | "delivered" | "cancelled";`.
2. Define `enum Priority { Low = "LOW", Medium = "MEDIUM", High = "HIGH" }`.
3. Write `function describeOrder(status: OrderStatus, priority: Priority): string` returning a formatted message.
4. Test with `"shipped"` and `Priority.High`.

**Expected Output:**
```text
Order is currently SHIPPED [Priority: HIGH]
```

---

### Problem 7: Generic Box & API Wrapper (Lesson: Intermediate 03 — Generics Basics)
Create `ex07-generics.ts` using `<T>` generics for reusable functions and interfaces.

**Requirements:**
1. Write a generic function `getFirstItem<T>(items: T[]): T | undefined` that returns `items[0]`.
2. Define a generic interface `ApiResponse<T>` with `{ success: boolean; data: T; timestamp: number }`.
3. Create an `ApiResponse<string[]>` and an `ApiResponse<{ id: number; name: string }>`, and log both.
4. Test `getFirstItem` with a `number[]` and a `string[]`.

**Expected Output:**
```text
First number: 10
First word: alpha
User response: { success: true, data: { id: 1, name: 'Dara' }, ... }
```

---

## Advanced (3 Problems)

### Problem 8: Utility Types (`Partial`, `Pick`, `Omit`, `Record`) (Lesson: Advanced 01 — Utility Types)
Create `ex08-utilities.ts` to transform an existing `UserProfile` interface without duplicating fields.

**Requirements:**
Given:
```ts
interface UserProfile {
  id: number;
  username: string;
  email: string;
  passwordHash: string;
  bio: string;
}
```
1. Create `type PublicUser = Omit<UserProfile, "passwordHash">;`.
2. Create `type UserPreview = Pick<UserProfile, "id" | "username">;`.
3. Write `function updateProfile(user: UserProfile, updates: Partial<UserProfile>): UserProfile` returning `{ ...user, ...updates }`.
4. Create `const roleCounts: Record<"admin" | "member", number> = { admin: 2, member: 15 };` and log the updated profile and role counts.

**Expected Output:**
Updated `bio` in the returned profile without mutating the original object, plus `{ admin: 2, member: 15 }`.

---

### Problem 9: Discriminated Unions & Type Guards (Lesson: Advanced 02 — Type Narrowing & Guards)
Create `ex09-narrowing.ts` to safely handle a union of network states.

**Requirements:**
1. Define a discriminated union `NetworkState`:
   - `{ status: "loading" }`
   - `{ status: "success"; data: string }`
   - `{ status: "error"; message: string }`
2. Write `function renderState(state: NetworkState): string` using a `switch (state.status)` statement to return an appropriate string for each case.
3. Also write a custom type guard `function isStringArray(val: unknown): val is string[]` that checks `Array.isArray(val) && val.every((item) => typeof item === "string")`.

**Expected Output:**
```text
Loading data...
Loaded: User list ready
Error: 404 Not Found
isStringArray(["a", "b"]): true
```

---

### Problem 10: Typed React Component & API Fetch (Lesson: Advanced 03 — TypeScript in React & API Calls)
Create `ex10-react-api.tsx` (or check types with `tsc`) modeling a typed React component that fetches posts from an API.

**Requirements:**
1. Define `interface Post { id: number; title: string; body: string; }`.
2. Define `interface PostListProps { initialLimit?: number; }`.
3. Write a typed async helper `async function fetchPosts(limit: number): Promise<Post[]>` that fetches `https://jsonplaceholder.typicode.com/posts?_limit=${limit}` and checks `res.ok`.
4. Build a `PostList({ initialLimit = 5 }: PostListProps)` React functional component using `useState<Post[]>([])`, `useState<boolean>(true)`, and `useState<string | null>(null)` for loading/error states, and `useEffect` to load the posts.

**Expected Output:**
Type-safe React component with zero `any` types that compiles cleanly under `strict` TypeScript and renders a list of post titles or loading/error states.
