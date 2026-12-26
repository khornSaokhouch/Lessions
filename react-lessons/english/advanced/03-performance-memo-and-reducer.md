# Advanced 03: `useReducer` & Performance (`useMemo`)

## 1. Complex State with `useReducer`
```jsx
import { useReducer } from "react";

function reducer(state, action) {
  if (action.type === "inc") return { count: state.count + 1 };
  if (action.type === "reset") return { count: 0 };
  return state;
}

export default function Counter() {
  const [state, dispatch] = useReducer(reducer, { count: 0 });
  return <button onClick={() => dispatch({ type: "inc" })}>Count: {state.count}</button>;
}
```

## 2. Caching Calculations with `useMemo`
```jsx
const total = useMemo(() => items.reduce((sum, item) => sum + item.price, 0), [items]);
```
