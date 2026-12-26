# Advanced 03: Performance (`useMemo`, `useCallback`) & `useReducer`

## In Simple Words
When a component's state becomes complex (like a shopping cart with add, remove, update quantity, and clear actions), `useReducer` organizes all state updates into one clean function instead of scattering `setState` calls everywhere.

Meanwhile, `useMemo` and `useCallback` are **performance optimization hooks**. Think of them as a cache: `useMemo` remembers the *result* of an expensive calculation, and `useCallback` remembers a *function* so child components don't re-render unnecessarily.

---

## Step-by-Step Examples

### 1. Managing Complex State with `useReducer`
`useReducer(reducer, initialState)` separates *what happened* (`dispatch({ type: ... })`) from *how state updates* (`reducer`).

```jsx
import { useReducer } from "react";

const initialState = { count: 0, step: 1 };

function counterReducer(state, action) {
  switch (action.type) {
    case "INCREMENT":
      return { ...state, count: state.count + state.step };
    case "DECREMENT":
      return { ...state, count: state.count - state.step };
    case "SET_STEP":
      return { ...state, step: action.payload };
    case "RESET":
      return initialState;
    default:
      return state;
  }
}

function StepCounter() {
  const [state, dispatch] = useReducer(counterReducer, initialState);

  return (
    <div>
      <h2>Count: {state.count}</h2>
      <button onClick={() => dispatch({ type: "DECREMENT" })}>-</button>
      <button onClick={() => dispatch({ type: "INCREMENT" })}>+</button>
      <button onClick={() => dispatch({ type: "RESET" })}>Reset</button>
      <input
        type="number"
        value={state.step}
        onChange={(e) => dispatch({ type: "SET_STEP", payload: Number(e.target.value) })}
      />
    </div>
  );
}
```

### 2. Caching Expensive Calculations with `useMemo`
```jsx
import { useMemo, useState } from "react";

function ProductFilter({ products }) {
  const [search, setSearch] = useState("");
  const [darkMode, setDarkMode] = useState(false);

  // Only re-filters when `products` or `search` changes (NOT when darkMode toggles)
  const filteredProducts = useMemo(() => {
    return products.filter((p) =>
      p.name.toLowerCase().includes(search.toLowerCase())
    );
  }, [products, search]);

  return (
    <div className={darkMode ? "dark" : "light"}>
      <input value={search} onChange={(e) => setSearch(e.target.value)} />
      <button onClick={() => setDarkMode((d) => !d)}>Toggle Theme</button>
      <p>Showing {filteredProducts.length} items</p>
    </div>
  );
}
```

### 3. Stabilizing Functions with `useCallback` + `React.memo`
```jsx
import { memo, useCallback, useState } from "react";

// memo skips re-rendering if props haven't changed
const ExpensiveButton = memo(function ExpensiveButton({ onAdd }) {
  console.log("Button rendered");
  return <button onClick={onAdd}>Add Item</button>;
});

function Cart() {
  const [items, setItems] = useState(0);
  const [note, setNote] = useState("");

  // Keeps the exact same function reference across renders
  const handleAdd = useCallback(() => {
    setItems((prev) => prev + 1);
  }, []);

  return (
    <div>
      <input value={note} onChange={(e) => setNote(e.target.value)} placeholder="Order note" />
      <p>Items: {items}</p>
      <ExpensiveButton onAdd={handleAdd} />
    </div>
  );
}
```

---

## Quick Reference: Optimization & Reducer Hooks

| Hook | What It Does | When to Use |
| :--- | :--- | :--- |
| `useReducer` | Centralizes state transitions in a reducer | Multiple related state values or complex updates |
| `useMemo` | Caches a computed value | Slow filtering/sorting on large lists |
| `useCallback` | Caches a function reference | Passing callbacks to `React.memo` children or `useEffect` deps |
| `React.memo` | Skips child re-render if props are unchanged | Heavy child components that receive stable props |

---

## Common Mistakes & Tips

> **Tip:** Don't wrap every value and function in `useMemo` or `useCallback` by default! Memoization has its own small memory/comparison cost. Use it when you actually have a slow calculation or a `React.memo` child component.

> **Tip:** A reducer function must be **pure**—never mutate `state` directly (`state.count++`) or make API calls inside it. Always return a new object.

---

## Mini Exercise
Build a `ShoppingCart` using `useReducer` and `useMemo`:
1. Create a `cartReducer` that handles `"ADD_ITEM"`, `"REMOVE_ITEM"`, and `"CLEAR_CART"`.
2. Use `useMemo` to calculate `totalPrice` from the `cart` items array.
3. Render the items, a "Remove" button next to each item, and the calculated `totalPrice`.
