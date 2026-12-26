# ចម្លើយកិច្ចការផ្ទះ TypeScript

ចម្លើយពេញលេញសម្រាប់លំហាត់ទាំង **១០** ក្នុង [HOMEWORK.md](./HOMEWORK.md)។

---

## កម្រិតដំបូង

### ចម្លើយទី ១: កែតម្រូវកំហុស Type និងពិនិត្យ Setup (`ex01-setup.ts`)

```ts
function calculateTotal(price: number, quantity: number): number {
  return price * quantity;
}

function formatGreeting(name: string): string {
  return `Hello, ${name}`;
}

console.log("Total:", calculateTotal(20, 3));
console.log(formatGreeting("Dara"));

// កំហុស៖ TypeScript មិនអនុញ្ញាតឱ្យបញ្ចូល 'string' ("10") ទៅកន្លែងដែលត្រូវការ 'number' ទេ
// calculateTotal("10", 2);
```

**ការពន្យល់៖** ការដាក់ `: number` និង `: string` ជួយឱ្យ TypeScript ចាប់កំហុសភ្លាមៗមុនពេលកូដដំណើរការ។

---

### ចម្លើយទី ២: Basic Types និង Type Inference (`ex02-basics.ts`)

```ts
const courseTitle: string = "TypeScript 101";
const lessonCount: number = 10;
const isPublished: boolean = true;

// TypeScript ទស្សន៍ទាយប្រភេទទិន្នន័យដោយស្វ័យប្រវត្តិ (number និង string)
const studentScore = 95;
const studentName = "Sokha";

function getPassStatus(score: number): boolean {
  return score >= 60;
}

console.log(`Course: ${courseTitle} (${lessonCount} lessons, Published: ${isPublished})`);
console.log(`${studentName} scored ${studentScore} — Passed: ${getPassStatus(studentScore)}`);
```

**ការពន្យល់៖** ប្រើ Type ដោយផ្ទាល់លើ Parameter និង Return Type របស់ Function ចំណែកអថេរដែលមានតម្លៃដើមអាចទុកឱ្យ TypeScript ទស្សន៍ទាយបាន។

---

### ចម្លើយទី ៣: Arrays, Objects និង Union Types (`ex03-arrays-unions.ts`)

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

**ការពន្យល់៖** `string[]` កំណត់ Array នៃអក្សរ និង `string | number` អនុញ្ញាតឱ្យប្រើបានទាំងអក្សរ និងលេខ។

---

### ចម្លើយទី ៤: អនុគមន៍មាន Types និង Optional Parameters (`ex04-functions.ts`)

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

**ការពន្យល់៖** `discountPercent: number = 10` គឺ Default parameter, `note?: string` គឺ Optional parameter និង `: void` មានន័យថា Function មិន Return តម្លៃទេ។

---

## កម្រិតមធ្យម

### ចម្លើយទី ៥: Interfaces vs Types (`ex05-interfaces.ts`)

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

**ការពន្យល់៖** `type` សម្រាប់ Union alias និង `interface` សម្រាប់ Object blueprint ដែលអាច `extends` បន្តគ្នាបាន។

---

### ចម្លើយទី ៦: Enums និង Literal Types (`ex06-literals.ts`)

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

**ការពន្យល់៖** Literal Types និង `enum` ជួយការពារការវាយអក្សរខុស ដោយកំណត់ជម្រើសដែលអាចទទួលយកបានជាមុន។

---

### ចម្លើយទី ៧: Generics Basics (`ex07-generics.ts`)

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

**ការពន្យល់៖** `<T>` អនុញ្ញាតឱ្យ Function និង Interface ប្រើជាមួយទិន្នន័យគ្រប់ប្រភេទដោយរក្សាសុវត្ថិភាព Type។

---

## កម្រិតខ្ពស់

### ចម្លើយទី ៨: Utility Types (`ex08-utilities.ts`)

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

**ការពន្យល់៖** `Omit` ដក field សម្ងាត់ចេញ, `Pick` ជ្រើសយកតែ field ដែលត្រូវការ, `Partial` ធ្វើឱ្យគ្រប់ field ក្លាយជា optional និង `Record` កំណត់ key-value types។

---

### ចម្លើយទី ៩: Type Narrowing និង Type Guards (`ex09-narrowing.ts`)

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

**ការពន្យល់៖** `switch (state.status)` បង្រួម Union type ទៅតាមលក្ខខណ្ឌនីមួយៗ ហើយ `val is string[]` ជា Type Predicate សម្រាប់ពិនិត្យ `unknown`។

---

### ចម្លើយទី ១០: TypeScript ក្នុង React & API Calls (`ex10-react-api.tsx`)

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

**ការពន្យល់៖** កំណត់ Type ឱ្យ Props (`PostListProps`), State (`useState<Post[]>`, `useState<string | null>`) និង API response (`Promise<Post[]>`) ព្រមទាំងពិនិត្យ `err instanceof Error` ក្នុង `catch`។
