# Intermediate 01: State & Interactivity

## 1. Using `useState` in a Client Component

Create `components/Counter.tsx`:
```tsx
"use client";

import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div className="flex items-center gap-4 rounded-lg border bg-white p-4">
      <p className="text-lg font-medium">Count: {count}</p>
      <button
        onClick={() => setCount(count + 1)}
        className="rounded bg-blue-600 px-4 py-2 text-white hover:bg-blue-700"
      >
        +1
      </button>
    </div>
  );
}
```

---

## 2. Forms, Lists & `.filter()`

```tsx
"use client";

import { useState } from "react";

export default function SimpleTodo() {
  const [input, setInput] = useState("");
  const [todos, setTodos] = useState<string[]>(["Learn Next.js"]);

  const handleAdd = (e: React.FormEvent) => {
    e.preventDefault();
    if (!input.trim()) return;
    setTodos([...todos, input.trim()]);
    setInput("");
  };

  const handleDelete = (indexToRemove: number) => {
    setTodos(todos.filter((_, index) => index !== indexToRemove));
  };

  return (
    <div className="space-y-4">
      <form onSubmit={handleAdd} className="flex gap-2">
        <input
          value={input}
          onChange={(e) => setInput(e.target.value)}
          placeholder="New task..."
          className="flex-1 rounded border px-3 py-2"
        />
        <button type="submit" className="rounded bg-green-600 px-4 py-2 text-white">
          Add
        </button>
      </form>
      <ul className="space-y-2">
        {todos.map((todo, index) => (
          <li key={index} className="flex justify-between rounded border bg-white p-3">
            <span>{todo}</span>
            <button onClick={() => handleDelete(index)} className="text-red-600">
              Delete
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

## Mini Exercise
Add a "Clear All" button that resets `todos` to `[]`.
