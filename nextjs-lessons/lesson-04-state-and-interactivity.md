# Lesson 4: State & Interactivity

To make a page react when a user clicks a button or types into an input box, we use **React State (`useState`)** inside a **Client Component**.

---

## 1. Your First Interactive Component (`useState`)

Create `components/Counter.tsx`:
```tsx
"use client"; // Required because we use useState and onClick!

import { useState } from "react";

export default function Counter() {
  // count = current value, setCount = function to update it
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

### How `useState` Works
1. `useState(0)` starts `count` at `0`.
2. When you click the button, `setCount(count + 1)` updates `count` to `1`.
3. React automatically **re-renders** the component to show the new number on screen!

---

## 2. Handling Forms & Text Input

Let's build a simple form where a user can type a task and add it to a list:

```tsx
"use client";

import { useState } from "react";

export default function SimpleTodo() {
  const [input, setInput] = useState("");
  const [todos, setTodos] = useState<string[]>(["Learn Next.js", "Drink water"]);

  const handleAdd = (e: React.FormEvent) => {
    e.preventDefault(); // Stops the page from refreshing on form submit
    if (!input.trim()) return; // Ignore empty input

    // Create a new array with the old todos + the new one
    setTodos([...todos, input.trim()]);
    setInput(""); // Clear the input box
  };

  return (
    <div className="space-y-4">
      <form onSubmit={handleAdd} className="flex gap-2">
        <input
          type="text"
          value={input}
          onChange={(e) => setInput(e.target.value)}
          placeholder="Write a new task..."
          className="flex-1 rounded border px-3 py-2"
        />
        <button
          type="submit"
          className="rounded bg-green-600 px-4 py-2 text-white hover:bg-green-700"
        >
          Add
        </button>
      </form>

      <ul className="space-y-2">
        {todos.map((todo, index) => (
          <li key={index} className="rounded border bg-white p-3">
            {todo}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### Key Rules to Remember
- **Never mutate state directly** (don't do `todos.push(...)`). Always create a new array: `[...todos, newItem]`.
- **Always add `key={...}`** when rendering a list with `.map()`.

---

## Mini Exercise

Add a **Delete** button next to each `<li>` in `SimpleTodo` using `.filter()`:
```tsx
const handleDelete = (indexToRemove: number) => {
  setTodos(todos.filter((_, index) => index !== indexToRemove));
};
```
Test adding and deleting items in your browser!
