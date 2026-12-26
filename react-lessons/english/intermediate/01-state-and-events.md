# Intermediate 01: State (`useState`) & Events

## 1. Handling Clicks & Updating State
```jsx
import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>+1</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
}
```

## 2. Controlled Inputs (`onChange`)
```jsx
import { useState } from "react";

export default function NameInput() {
  const [name, setName] = useState("");
  return (
    <div>
      <input value={name} onChange={(e) => setName(e.target.value)} placeholder="Type your name" />
      <p>Hello, {name || "stranger"}!</p>
    </div>
  );
}
```

## Mini Exercise
Build a "Show / Hide Password" input using a boolean `useState(false)`.
