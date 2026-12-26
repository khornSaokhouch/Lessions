# Advanced 03: TypeScript in React & API Calls

## In Simple Words

In real-world web apps, TypeScript shines brightest at the **boundaries**:
1. **API calls** — typing the JSON data coming from your backend.
2. **React components** — typing `props`, `useState`, and `event` handlers so your UI never receives `undefined` by surprise.

When your API types and UI props match, renaming a field on the backend immediately highlights every component that needs updating.

---

## Step-by-Step Examples

### Example 1: Typing a `fetch` API Call with Generics
```ts
interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

async function fetchJson<T>(url: string): Promise<T> {
  const response = await fetch(url);
  if (!response.ok) {
    throw new Error(`HTTP error! Status: ${response.status}`);
  }
  return response.json() as Promise<T>;
}

async function loadTodos(): Promise<void> {
  const todos = await fetchJson<Todo[]>("https://jsonplaceholder.typicode.com/todos?_limit=5");
  todos.forEach((t) => console.log(t.title));
}
```

### Example 2: Typing React Component Props & State
```tsx
import React, { useState } from "react";

interface UserCardProps {
  name: string;
  role: "admin" | "member";
  onSelect: (name: string) => void;
}

export function UserCard({ name, role, onSelect }: UserCardProps) {
  const [likes, setLikes] = useState<number>(0);

  return (
    <div>
      <h3>{name} ({role})</h3>
      <button onClick={() => setLikes((prev) => prev + 1)}>Likes: {likes}</button>
      <button onClick={() => onSelect(name)}>Select</button>
    </div>
  );
}
```

### Example 3: Typing Form & Input Events
```tsx
import React, { useState } from "react";

export function SearchBox() {
  const [query, setQuery] = useState("");

  // React.ChangeEvent<HTMLInputElement> gives exact autocomplete for e.target.value
  const handleChange = (e: React.ChangeEvent<HTMLInputElement>): void => {
    setQuery(e.target.value);
  };

  const handleSubmit = (e: React.FormEvent<HTMLFormElement>): void => {
    e.preventDefault();
    console.log("Searching for:", query);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input value={query} onChange={handleChange} placeholder="Search..." />
    </form>
  );
}
```

---

## Key Concepts & Rules

| Pattern | TypeScript Type | Why It Helps |
| :--- | :--- | :--- |
| **Async Return** | `Promise<User[]>` | Tells callers what `await` will resolve to |
| **Component Props** | `interface Props { ... }` | Catches missing or mistyped JSX attributes |
| **Nullable State** | `useState<User \| null>(null)` | Forces null-checks before rendering `user.name` |
| **Input Change Event** | `React.ChangeEvent<HTMLInputElement>` | Types `e.target.value` as `string` |
| **Form Submit Event** | `React.FormEvent<HTMLFormElement>` | Types `e.preventDefault()` safely |

---

## Common Mistakes / Tips

> **Tip:** When calling `useState(null)`, TypeScript infers the type as `null` forever! Always provide a generic union like `useState<User | null>(null)` when state starts empty and is loaded later.

> **Tip:** Never trust external API responses blindly in production—combine TypeScript interfaces with a runtime validator (like `zod`) if the API is outside your control.

---

## Mini Exercise

1. Create a file `api-example.ts`.
2. Define an interface `Product { id: number; name: string; price: number }`.
3. Write an `async function getProducts(): Promise<Product[]>` that returns a mock `Promise.resolve([...])` list of 2 products.
4. Write a `type ProductState = { status: "loading" } | { status: "ready"; items: Product[] } | { status: "error"; error: string }`.
5. Write a function `renderStatus(state: ProductState): string` that handles all 3 cases cleanly.
