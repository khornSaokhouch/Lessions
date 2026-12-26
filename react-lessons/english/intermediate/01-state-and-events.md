# Intermediate 01: State & Events

## In Simple Words
**Props** are data passed *into* a component from the outside, and they never change inside that component. **State**, on the other hand, is a component's own private memory. Whenever state changes (for example, a user clicks a button, types in a search box, or toggles dark mode), React automatically re-renders the component to show the updated UI.

**Events** are how React listens to user actions—like `onClick`, `onChange`, or `onSubmit`.

---

## Step-by-Step Examples

### 1. Basic Counter with `useState` and `onClick`
`useState(initialValue)` returns an array with two items: the current value and a setter function to update it.

```jsx
import { useState } from "react";

function Counter() {
  // Declare a state variable named "count", starting at 0
  const [count, setCount] = useState(0);

  function handleIncrement() {
    // Use functional update (prev => prev + 1) when new state depends on old state
    setCount((prev) => prev + 1);
  }

  return (
    <div>
      <h2>Count: {count}</h2>
      {/* Pass the function reference, do NOT call it with () */}
      <button onClick={handleIncrement}>+1</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
}
```

### 2. Updating Object & Array State Immutably
Never mutate state directly (like `user.age = 26` or `items.push("new")`). Always create a brand-new copy using the spread operator (`...`).

```jsx
import { useState } from "react";

function TodoApp() {
  const [todos, setTodos] = useState(["Learn useState", "Build a project"]);
  const [input, setInput] = useState("");

  function addTodo() {
    if (!input.trim()) return;
    // Create a new array with all existing items + the new item
    setTodos((prev) => [...prev, input.trim()]);
    setInput("");
  }

  function removeTodo(indexToRemove) {
    // .filter() returns a new array without modifying the original
    setTodos((prev) => prev.filter((_, index) => index !== indexToRemove));
  }

  return (
    <div>
      <input
        value={input}
        onChange={(e) => setInput(e.target.value)}
        placeholder="New task..."
      />
      <button onClick={addTodo}>Add</button>
      <ul>
        {todos.map((todo, i) => (
          <li key={i}>
            {todo} <button onClick={() => removeTodo(i)}>Delete</button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### 3. Toggling Boolean State
```jsx
import { useState } from "react";

function Spoiler({ text }) {
  const [isVisible, setIsVisible] = useState(false);

  return (
    <div>
      <button onClick={() => setIsVisible((prev) => !prev)}>
        {isVisible ? "Hide" : "Show"} Answer
      </button>
      {isVisible && <p>{text}</p>}
    </div>
  );
}
```

---

## Quick Reference: State & Events

| Concept | Example | Rule |
| :--- | :--- | :--- |
| Declare state | `const [val, setVal] = useState(0);` | Call `useState` at the top level of the component |
| Update from previous | `setVal((prev) => prev + 1)` | Safest when new value depends on old value |
| Update array | `setList([...list, newItem])` | Never use `.push()`, `.pop()`, or `.splice()` on state |
| Update object | `setUser({ ...user, name: "Bo" })` | Copy old properties with `...`, then overwrite |
| Click event | `onClick={handleClick}` | Pass a function, not `handleClick()` |

---

## Common Mistakes & Tips

> **Tip:** Writing `onClick={handleClick()}` (with parentheses) calls the function immediately during render instead of when the user clicks! Always write `onClick={handleClick}` or `onClick={() => handleClick(id)}`.

> **Tip:** State updates are **asynchronous** (batched). If you `console.log(count)` right after calling `setCount(count + 1)`, you will still see the old value until the next render.

> **Tip:** Only put data in `useState` if changing it should re-render the UI and it cannot be calculated from existing props or state.

---

## Mini Exercise
Create a `LikeButton` and `CommentBox` component:
1. Track `likes` (starting at `0`) and `isLiked` (starting at `false`) with `useState`.
2. When the button is clicked, toggle `isLiked` and either add `1` or subtract `1` from `likes`.
3. Add a text input and a "Post" button that appends new comments to a `comments` array state and clears the input.
