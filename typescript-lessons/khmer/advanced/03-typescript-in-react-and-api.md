# កម្រិតខ្ពស់ ០៣: TypeScript ក្នុង React និង API Calls

## ពន្យល់ឱ្យងាយយល់

ក្នុងកម្មវិធីវេបសាយពិត TypeScript មានប្រយោជន៍ខ្លាំងបំផុតនៅ **ចំណុចតភ្ជាប់**៖
1. **API calls** — កំណត់ប្រភេទទិន្នន័យ JSON ដែលមកពី Backend។
2. **React components** — កំណត់ប្រភេទ `props`, `useState`, និង `event` handlers ដើម្បីកុំឱ្យ UI ទទួលបាន `undefined` ដោយមិនដឹងខ្លួន។

ពេលប្រភេទទិន្នន័យ API និង UI props ត្រូវគ្នា ការប្តូរឈ្មោះ Field នៅ Backend នឹងប្រាប់អ្នកភ្លាមថា Component ណាខ្លះត្រូវកែ។

---

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: ប្រើ Generics ជាមួយ `fetch` API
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

### ឧទាហរណ៍ទី ២: កំណត់ Type ឱ្យ React Props និង State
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

### ឧទាហរណ៍ទី ៣: កំណត់ Type ឱ្យ Form និង Input Events
```tsx
import React, { useState } from "react";

export function SearchBox() {
  const [query, setQuery] = useState("");

  // React.ChangeEvent<HTMLInputElement> ផ្តល់ Autocomplete ឱ្យ e.target.value
  const handleChange = (e: React.ChangeEvent<HTMLInputElement>): void => {
    setQuery(e.target.value);
  };

  const handleSubmit = (e: React.FormEvent<HTMLFormElement>): void => {
    e.preventDefault();
    console.log("កំពុងស្វែងរក៖", query);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input value={query} onChange={handleChange} placeholder="ស្វែងរក..." />
    </form>
  );
}
```

---

## គោលគំនិត និងវិធានសំខាន់ៗ

| លំនាំ | TypeScript Type | ប្រយោជន៍ |
| :--- | :--- | :--- |
| **Async Return** | `Promise<User[]>` | ប្រាប់ថាលទ្ធផល `await` នឹងជាអ្វី |
| **Component Props** | `interface Props { ... }` | ចាប់កំហុស JSX attributes ដែលខ្វះ ឬខុស |
| **Nullable State** | `useState<User \| null>(null)` | បង្ខំឱ្យពិនិត្យ null មុនពេលបង្ហាញ `user.name` |
| **Input Change Event** | `React.ChangeEvent<HTMLInputElement>` | កំណត់ `e.target.value` ជា `string` |
| **Form Submit Event** | `React.FormEvent<HTMLFormElement>` | ប្រើ `e.preventDefault()` ដោយសុវត្ថិភាព |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** ពេលហៅ `useState(null)` TypeScript នឹងទាយថាវាជា `null` រហូត! ត្រូវសរសេរ Generic union ដូចជា `useState<User | null>(null)` ជានិច្ចពេល State ចាប់ផ្តើមទទេ ហើយទទួលទិន្នន័យពេលក្រោយ។

> **គន្លឹះ៖** កុំទុកចិត្តទិន្នន័យ API ពីខាងក្រៅ ១០០% ក្នុង Production—គួរផ្សំ TypeScript interfaces ជាមួយ Runtime validator (ដូចជា `zod`) បើ API នៅក្រៅការគ្រប់គ្រងរបស់អ្នក។

---

## លំហាត់អនុវត្ត

1. បង្កើតឯកសារ `api-example.ts`។
2. បង្កើត `interface Product { id: number; name: string; price: number }`។
3. សរសេរ `async function getProducts(): Promise<Product[]>` ដែលត្រឡប់ `Promise.resolve([...])` មានទំនិញ ២ មុខ។
4. បង្កើត `type ProductState = { status: "loading" } | { status: "ready"; items: Product[] } | { status: "error"; error: string }`។
5. សរសេរអនុគមន៍ `renderStatus(state: ProductState): string` ដែលដោះស្រាយទាំង ៣ ករណីឱ្យបានស្អាត។
