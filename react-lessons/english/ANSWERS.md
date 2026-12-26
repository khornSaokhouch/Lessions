# React Homework Answers

Complete, working React solutions and brief explanations for all 10 problems in [HOMEWORK.md](./HOMEWORK.md).

---

## Beginner

### Answer 1: Components & JSX
```jsx
export function WelcomeCard() {
  const studentName = "Dara";
  const course = "React";

  return (
    <div className="welcome-card">
      <h2>Welcome, {studentName}!</h2>
      <p>You are learning {course}.</p>
    </div>
  );
}
```
**Explanation:** JSX lets you embed JavaScript variables directly inside markup using curly braces `{}` and uses `className` instead of `class`.

---

### Answer 2: Props & Lists
```jsx
function ProductCard({ name, price }) {
  return (
    <div>
      <h3>{name}</h3>
      <p>${price}</p>
    </div>
  );
}

export default function App() {
  const products = [
    { id: 1, name: "Mouse", price: 25 },
    { id: 2, name: "Keyboard", price: 65 },
  ];

  return (
    <div>
      {products.map((item) => (
        <ProductCard key={item.id} name={item.name} price={item.price} />
      ))}
    </div>
  );
}
```
**Explanation:** `.map()` transforms each data object into a `<ProductCard />` element. Passing a unique `key={item.id}` helps React track list items efficiently.

---

### Answer 3: Conditional Rendering
```jsx
export function StatusBanner({ isLoggedIn, unreadCount }) {
  return (
    <div>
      <p>{isLoggedIn ? "Welcome back!" : "Please log in."}</p>
      {unreadCount > 0 && <span>You have {unreadCount} new messages</span>}
    </div>
  );
}
```
**Explanation:** Ternary `? :` chooses between two branches, while `unreadCount > 0 && ...` renders the badge only when there is at least 1 unread message.

---

### Answer 4: Styling & Assets
```css
/* src/components/Alert.module.css */
.box {
  padding: 12px 16px;
  border-radius: 8px;
  font-weight: 500;
}

.success {
  background-color: #dcfce7;
  color: #166534;
}
```

```jsx
// src/components/Alert.jsx
import styles from "./Alert.module.css";

export function Alert({ message }) {
  return <div className={`${styles.box} ${styles.success}`}>{message}</div>;
}
```
**Explanation:** CSS Modules automatically scope class names locally to the component, preventing accidental style collisions across files.

---

## Intermediate

### Answer 5: State & Events
```jsx
import { useState } from "react";

export function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>Count: {count}</h2>
      <button onClick={() => setCount((prev) => prev + 1)}>+1</button>
      <button
        onClick={() => setCount((prev) => prev - 1)}
        disabled={count === 0}
      >
        -1
      </button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
}
```
**Explanation:** Functional updates (`prev => prev + 1`) always read the latest state, and `disabled={count === 0}` prevents the counter from going negative.

---

### Answer 6: `useEffect` & Data Fetching
```jsx
import { useEffect, useState } from "react";

export function UserList() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    async function fetchUsers() {
      try {
        const res = await fetch("https://jsonplaceholder.typicode.com/users");
        if (!res.ok) throw new Error("Failed to fetch users");
        const data = await res.json();
        setUsers(data);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    }

    fetchUsers();
  }, []);

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error: {error}</p>;

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```
**Explanation:** An empty dependency array `[]` runs the fetch once on mount, while `try/catch/finally` cleanly manages loading and error states.

---

### Answer 7: Forms & Validation
```jsx
import { useState } from "react";

export function LoginForm() {
  const [form, setForm] = useState({ email: "", password: "" });
  const [errors, setErrors] = useState({});
  const [success, setSuccess] = useState(false);

  function handleChange(e) {
    const { name, value } = e.target;
    setForm((prev) => ({ ...prev, [name]: value }));
  }

  function handleSubmit(e) {
    e.preventDefault();
    const nextErrors = {};

    if (!form.email.includes("@")) {
      nextErrors.email = "Please enter a valid email.";
    }
    if (form.password.length < 6) {
      nextErrors.password = "Password must be at least 6 characters.";
    }

    setErrors(nextErrors);
    setSuccess(Object.keys(nextErrors).length === 0);
  }

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <input
          name="email"
          value={form.email}
          onChange={handleChange}
          placeholder="Email"
        />
        {errors.email && <p>{errors.email}</p>}
      </div>
      <div>
        <input
          name="password"
          type="password"
          value={form.password}
          onChange={handleChange}
          placeholder="Password"
        />
        {errors.password && <p>{errors.password}</p>}
      </div>
      <button type="submit">Login</button>
      {success && <p>Login successful!</p>}
    </form>
  );
}
```
**Explanation:** Computed property `[name]: value` updates any input in one handler, and `e.preventDefault()` stops the browser from reloading the page on submit.

---

## Advanced

### Answer 8: Context & Custom Hooks
```jsx
import { useEffect, useState } from "react";

export function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    const saved = localStorage.getItem(key);
    return saved !== null ? JSON.parse(saved) : initialValue;
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
}
```
**Explanation:** Lazy initialization (`useState(() => ...)`) reads `localStorage` only once on mount, and `useEffect` keeps `localStorage` synced whenever `value` changes.

---

### Answer 9: Final Project — Debounced Search Hook
```jsx
import { useEffect, useState } from "react";

export function useDebounce(value, delay = 400) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}

export function SearchBox() {
  const [query, setQuery] = useState("");
  const debouncedQuery = useDebounce(query, 400);

  return (
    <div>
      <input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search movies..."
      />
      <p>Searching for: {debouncedQuery}</p>
    </div>
  );
}
```
**Explanation:** Returning `() => clearTimeout(timer)` cancels the previous timer on each keystroke so `debouncedValue` only updates once the user pauses for 400ms.

---

### Answer 10: `useReducer` & `useMemo`
```jsx
import { useMemo, useReducer } from "react";

function cartReducer(state, action) {
  switch (action.type) {
    case "ADD_ITEM":
      return [...state, action.payload];
    case "REMOVE_ITEM":
      return state.filter((item) => item.id !== action.payload);
    case "CLEAR":
      return [];
    default:
      return state;
  }
}

export function ShoppingCart() {
  const [items, dispatch] = useReducer(cartReducer, []);

  const totalPrice = useMemo(() => {
    return items.reduce((sum, item) => sum + item.price, 0);
  }, [items]);

  return (
    <div>
      <button
        onClick={() =>
          dispatch({
            type: "ADD_ITEM",
            payload: { id: Date.now(), name: "Book", price: 15 },
          })
        }
      >
        Add Book ($15)
      </button>
      <button onClick={() => dispatch({ type: "CLEAR" })}>Clear Cart</button>
      <p>Items: {items.length} | Total: ${totalPrice}</p>
      <ul>
        {items.map((item) => (
          <li key={item.id}>
            {item.name} (${item.price}){" "}
            <button
              onClick={() =>
                dispatch({ type: "REMOVE_ITEM", payload: item.id })
              }
            >
              Remove
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```
**Explanation:** `cartReducer` keeps all state transitions pure and predictable in one switch statement, while `useMemo` caches `totalPrice` until `items` changes.
