# ចម្លើយកិច្ចការផ្ទះ React

ដំណោះស្រាយ React ពេញលេញ និងការពន្យល់សង្ខេបសម្រាប់លំហាត់ទាំង ១០ នៅក្នុង [HOMEWORK.md](./HOMEWORK.md)។

---

## កម្រិតដំបូង

### ចម្លើយទី ១: Components និង JSX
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
**ការពន្យល់៖** JSX អនុញ្ញាតឱ្យអ្នកដាក់អថេរ JavaScript ចូលក្នុងកូដ HTML ដោយប្រើ `{}` និងប្រើ `className` ជំនួសឱ្យ `class`។

---

### ចម្លើយទី ២: Props និង Lists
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
**ការពន្យល់៖** `.map()` បំប្លែងទិន្នន័យនីមួយៗក្នុង Array ទៅជា `<ProductCard />`។ ការដាក់ `key={item.id}` ជួយ React តាមដានធាតុក្នុងបញ្ជីបានត្រឹមត្រូវ។

---

### ចម្លើយទី ៣: Conditional Rendering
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
**ការពន្យល់៖** Ternary `? :` ជ្រើសរើសរវាងលទ្ធផល ២ ចំណែក `unreadCount > 0 && ...` បង្ហាញសារតែពេលមានសារថ្មីយ៉ាងតិច ១។

---

### ចម្លើយទី ៤: Styling និង Assets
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
**ការពន្យល់៖** CSS Modules កំណត់ដែន class ដោយស្វ័យប្រវត្តិសម្រាប់ Component នីមួយៗ ដើម្បីកុំឱ្យឈ្មោះ class ជាន់គ្នា។

---

## កម្រិតមធ្យម

### ចម្លើយទី ៥: State និង Events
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
**ការពន្យល់៖** Functional update (`prev => prev + 1`) តែងតែប្រើតម្លៃ State ចុងក្រោយបង្អស់ ហើយ `disabled={count === 0}` ការពារកុំឱ្យចុះក្រោមសូន្យ។

---

### ចម្លើយទី ៦: `useEffect` និងការទាញទិន្នន័យ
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
**ការពន្យល់៖** Dependency array ទទេ `[]` ដំណើរការ `fetch` តែម្តងគត់ពេល Component បង្ហាញដំបូង ហើយ `try/catch/finally` គ្រប់គ្រងស្ថានភាព loading និង error បានយ៉ាងស្អាត។

---

### ចម្លើយទី ៧: Forms និង Validation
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
**ការពន្យល់៖** `[name]: value` អាចធ្វើបច្ចុប្បន្នភាព input ណាមួយក្នុង Handler តែមួយ ហើយ `e.preventDefault()` ការពារកុំឱ្យទំព័រ Refresh ពេល Submit។

---

## កម្រិតខ្ពស់

### ចម្លើយទី ៨: Context និង Custom Hooks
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
**ការពន្យល់៖** `useState(() => ...)` អាន `localStorage` តែម្តងគត់នៅពេលចាប់ផ្តើម ហើយ `useEffect` រក្សាទុកតម្លៃថ្មីទៅ `localStorage` រាល់ពេល `value` ផ្លាស់ប្តូរ។

---

### ចម្លើយទី ៩: គម្រោងចុងក្រោយ — `useDebounce` Hook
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
**ការពន្យល់៖** ការត្រឡប់ `() => clearTimeout(timer)` លុប Timer មុនចោលរាល់ពេលវាយអក្សរថ្មី ដើម្បីឱ្យ `debouncedValue` ផ្លាស់ប្តូរតែក្រោយពេលឈប់វាយ 400ms។

---

### ចម្លើយទី ១០: `useReducer` និង `useMemo`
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
**ការពន្យល់៖** `cartReducer` ប្រមូលផ្តុំការផ្លាស់ប្តូរ State ទាំងអស់នៅកន្លែងតែមួយ ចំណែក `useMemo` រក្សាទុកលទ្ធផល `totalPrice` រហូតដល់ `items` ផ្លាស់ប្តូរ។
