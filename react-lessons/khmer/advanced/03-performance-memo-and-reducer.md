# កម្រិតខ្ពស់ ០៣: `useReducer` និង Performance (`useMemo`)

## 1. គ្រប់គ្រង State ស្មុគស្មាញដោយ `useReducer`
```jsx
import { useReducer } from "react";

function reducer(state, action) {
  if (action.type === "inc") return { count: state.count + 1 };
  if (action.type === "reset") return { count: 0 };
  return state;
}

export default function Counter() {
  const [state, dispatch] = useReducer(reducer, { count: 0 });
  return <button onClick={() => dispatch({ type: "inc" })}>ចំនួន: {state.count}</button>;
}
```

## 2. រក្សាទុកលទ្ធផលគណនាដោយ `useMemo`
```jsx
const total = useMemo(() => items.reduce((sum, item) => sum + item.price, 0), [items]);
```
