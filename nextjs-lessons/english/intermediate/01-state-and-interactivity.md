# Intermediate 01: State & Interactivity

## In Simple Words

Imagine a scoreboard at a basketball game. The painted team names never change on their own—those are like **props**. The numbers on the digital scoreboard change every time someone scores—that is **state**.

In React and Next.js:
- **State (`useState`)** is a component's short-term memory in the browser. When state changes, React automatically re-renders the component so the screen matches the latest data.
- **Controlled Inputs** connect an `<input>` box directly to state (`value={text}` + `onChange`), so React always knows what the user has typed.
- **Immutable Updates** mean you never directly mutate an array with `.push()` or `.splice()`—instead, you hand React a *brand-new* array using `[...items, newItem]` or `.filter()` so React knows something changed.

Because `useState` and event handlers (`onClick`, `onChange`, `onSubmit`) run in the browser, any component using them **must** be a Client Component (`"use client"`).

---

## Step-by-Step Code Examples

### 1. Basic Memory with `useState` (`components/Counter.tsx`)

`useState(0)` returns a pair: the current value (`count`) and a setter function (`setCount`) to update it:

```tsx
// components/Counter.tsx
"use client";

import { useState } from "react";

export default function Counter() {
  // 0 is the initial value when the component first appears
  const [count, setCount] = useState<number>(0);

  return (
    <div className="flex items-center gap-4 rounded-xl border bg-white p-4 shadow-sm">
      <p className="text-lg font-medium">Count: {count}</p>
      <button
        onClick={() => setCount(count + 1)}
        className="rounded-lg bg-blue-600 px-4 py-2 text-sm font-medium text-white hover:bg-blue-700"
      >
        +1
      </button>
      <button
        onClick={() => setCount(0)}
        className="rounded-lg border px-4 py-2 text-sm font-medium text-gray-700 hover:bg-gray-50"
      >
        Reset
      </button>
    </div>
  );
}
```

---

### 2. Controlled Forms, Adding & Deleting Items (`components/SimpleTodo.tsx`)

Here is how to manage a list of tasks with unique IDs, form submission, and deletion:

```tsx
// components/SimpleTodo.tsx
"use client";

import { useState } from "react";

type Todo = {
  id: number;
  text: string;
};

export default function SimpleTodo() {
  const [input, setInput] = useState("");
  const [todos, setTodos] = useState<Todo[]>([
    { id: 1, text: "Learn useState" },
  ]);

  const handleAdd = (e: React.FormEvent) => {
    e.preventDefault(); // Stop the browser from refreshing the page on submit
    if (!input.trim()) return; // Ignore empty or whitespace-only input

    const newTodo: Todo = { id: Date.now(), text: input.trim() };
    setTodos([...todos, newTodo]); // Create a new array with the new item at the end
    setInput(""); // Clear the input box
  };

  const handleDelete = (idToRemove: number) => {
    // Keep every item EXCEPT the one matching idToRemove
    setTodos(todos.filter((todo) => todo.id !== idToRemove));
  };

  return (
    <div className="mx-auto max-w-md space-y-4">
      <form onSubmit={handleAdd} className="flex gap-2">
        <input
          value={input}
          onChange={(e) => setInput(e.target.value)}
          placeholder="New task..."
          className="flex-1 rounded-lg border bg-white px-3 py-2 text-sm"
        />
        <button
          type="submit"
          className="rounded-lg bg-green-600 px-4 py-2 text-sm font-medium text-white hover:bg-green-700"
        >
          Add
        </button>
      </form>

      <ul className="space-y-2">
        {todos.map((todo) => (
          <li
            key={todo.id}
            className="flex items-center justify-between rounded-lg border bg-white p-3"
          >
            <span>{todo.text}</span>
            <button
              onClick={() => handleDelete(todo.id)}
              className="text-sm font-medium text-red-600 hover:underline"
            >
              Delete
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

---

## State & Array Update Quick Reference

| Action | Wrong (Mutates State) | Right (Creates New Value) |
| :--- | :--- | :--- |
| **Add item** | `todos.push(newTodo)` | `setTodos([...todos, newTodo])` |
| **Remove item** | `todos.splice(index, 1)` | `setTodos(todos.filter((t) => t.id !== id))` |
| **Update item** | `todo.done = true` | `setTodos(todos.map((t) => t.id === id ? { ...t, done: true } : t))` |
| **Form submit** | Missing `e.preventDefault()` | Call `e.preventDefault()` as the first line |
| **List `key`** | `key={index}` (breaks on delete) | `key={todo.id}` (stable unique ID) |

---

## Common Mistakes / Tips

- **Forgetting `e.preventDefault()` in `onSubmit`:** Without it, HTML forms reload the entire page and wipe out all your React state.
- **Mutating arrays directly with `.push()`:** React checks if the array reference changed. Modifying the existing array in place won't trigger a re-render.
- **Using array `index` as `key`:** If you delete the first item in a list, every remaining item's index shifts, which can cause React to mix up input values or animations. Always use a unique `id`.

> **Tip:** Need to know how many tasks are left? Don't create a separate `useState` for `taskCount`—just compute `const taskCount = todos.length` directly during render so it can never get out of sync!

---

## Mini Exercise

1. Add `components/SimpleTodo.tsx` to your project and render it inside `app/page.tsx`.
2. Add a `"Clear All"` button below the list that calls `setTodos([])` (only show it when `todos.length > 0`).
3. Add a live counter above the list that displays `"Total tasks: X"` using `todos.length`.
4. Test adding 3 tasks, deleting the middle one, and clicking `"Clear All"`.
