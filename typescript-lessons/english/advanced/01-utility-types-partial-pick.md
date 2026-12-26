# Advanced 01: Utility Types (`Partial`, `Pick`, `Omit`, `Record`)

## In Simple Words

When building real apps, you often need variations of an existing type. For example, when *updating* a user profile, every field is optional; when displaying a *public card*, you want to hide the password.

Instead of copying and pasting interfaces, TypeScript gives you built-in **Utility Types**—shortcuts that transform one type into another automatically.

---

## Step-by-Step Examples

### Example 1: `Partial<T>` and `Required<T>`
```ts
interface UserProfile {
  id: number;
  name: string;
  bio: string;
}

// Partial<T> makes ALL properties optional — great for PATCH / update functions
function updateUser(id: number, updates: Partial<UserProfile>): void {
  console.log(`Updating user ${id} with`, updates);
}

updateUser(1, { bio: "TypeScript learner" }); // ✅ Only 'bio' is needed!
```

### Example 2: `Pick<T, Keys>` and `Omit<T, Keys>`
```ts
interface Account {
  id: number;
  username: string;
  email: string;
  passwordHash: string;
}

// Pick: keep ONLY the listed fields
type PublicAccount = Pick<Account, "id" | "username">;

// Omit: keep everything EXCEPT the listed fields
type SafeAccount = Omit<Account, "passwordHash">;

const publicInfo: PublicAccount = { id: 1, username: "sokha" };
```

### Example 3: `Record<Keys, Value>` and `Readonly<T>`
```ts
type Role = "admin" | "editor" | "viewer";

// Record creates a dictionary/map where every key in Role maps to a string[]
const permissions: Record<Role, string[]> = {
  admin: ["read", "write", "delete"],
  editor: ["read", "write"],
  viewer: ["read"],
};

// Readonly prevents any property from being reassigned
const config: Readonly<{ apiUrl: string }> = { apiUrl: "https://api.example.com" };
// config.apiUrl = "other"; // ❌ Error: Cannot assign to 'apiUrl' because it is read-only
```

---

## Key Concepts & Rules

| Utility Type | Effect | Common Use Case |
| :--- | :--- | :--- |
| `Partial<T>` | Makes all properties optional (`?`) | Update/patch payloads |
| `Required<T>` | Makes all properties required | Validated final config |
| `Pick<T, K>` | Keeps only selected keys `K` | Summary cards, DTOs |
| `Omit<T, K>` | Removes selected keys `K` | Hiding secrets (`password`), form creation (omitting `id`) |
| `Record<K, V>` | Maps keys `K` to value type `V` | Lookup tables, dictionaries |
| `Readonly<T>` | Marks all properties `readonly` | Immutable state & constants |

---

## Common Mistakes / Tips

> **Tip:** Prefer `Omit<User, "id">` when creating a "Create User" form type—if you later add a new required field to `User`, your form type will automatically require it too!

> **Tip:** `Partial<T>` is *shallow*—it only makes top-level properties optional, not nested objects inside `T`.

---

## Mini Exercise

1. Create a file `utilities.ts` with an interface `Task { id: number; title: string; completed: boolean; secretNote: string }`.
2. Create `type CreateTaskInput = Omit<Task, "id">`.
3. Create `type UpdateTaskInput = Partial<CreateTaskInput>`.
4. Create `type TaskSummary = Pick<Task, "id" | "title">`.
5. Create a `Record<"todo" | "done", TaskSummary[]>` object with at least one task in each list and compile.
