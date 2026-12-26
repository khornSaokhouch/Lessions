# Intermediate 02: `useEffect` & Data Fetching

## In Simple Words
A React component's main job is to calculate JSX and display it on screen. Anything that reaches **outside** the component—like fetching data from an API, setting a timer (`setInterval`), or updating `document.title`—is called a **side effect**.

The `useEffect` hook lets you run side effects *after* React renders the component, and control *when* they re-run using a **dependency array** (`[...]`).

---

## Step-by-Step Examples

### 1. Fetching Data Once on Mount (`[]`)
Passing an empty array `[]` as the second argument tells React: *"Run this effect only once when the component first appears."*

```jsx
import { useEffect, useState } from "react";

function UserList() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    async function loadUsers() {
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

    loadUsers();
  }, []); // Empty dependency array = run once on mount

  if (loading) return <p>Loading users...</p>;
  if (error) return <p>Error: {error}</p>;

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name} ({user.email})</li>
      ))}
    </ul>
  );
}
```

### 2. Re-running an Effect When a Value Changes
Include variables in the dependency array `[userId]` so the effect re-runs whenever `userId` changes.

```jsx
import { useEffect, useState } from "react";

function UserProfile({ userId }) {
  const [user, setUser] = useState(null);

  useEffect(() => {
    let ignore = false; // Prevent stale responses from overwriting newer ones

    async function fetchUser() {
      const res = await fetch(`https://jsonplaceholder.typicode.com/users/${userId}`);
      const data = await res.json();
      if (!ignore) setUser(data);
    }

    fetchUser();

    // Cleanup function runs before the next effect or when component unmounts
    return () => {
      ignore = true;
    };
  }, [userId]); // Re-runs every time userId changes

  if (!user) return <p>Loading...</p>;
  return <h3>{user.name}</h3>;
}
```

### 3. Cleanup Function for Timers
If you start a timer or event listener inside `useEffect`, always return a cleanup function to stop it when the component unmounts.

```jsx
import { useEffect, useState } from "react";

function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const id = setInterval(() => {
      setSeconds((s) => s + 1);
    }, 1000);

    // Clear the interval so it doesn't leak memory
    return () => clearInterval(id);
  }, []);

  return <p>Elapsed: {seconds}s</p>;
}
```

---

## Quick Reference: Dependency Array Behavior

| Dependency Array | When the Effect Runs |
| :--- | :--- |
| `useEffect(fn)` (omitted) | After **every** render (rarely what you want!) |
| `useEffect(fn, [])` | Only **once** when the component mounts |
| `useEffect(fn, [a, b])` | On mount, and whenever `a` or `b` changes |
| `return () => { ... }` | Cleanup runs before the next effect and on unmount |

---

## Common Mistakes & Tips

> **Tip:** Never make the `useEffect` callback itself `async` (`useEffect(async () => ...)`). Effects must return either `undefined` or a cleanup function, whereas an `async` function returns a Promise. Define an `async` function *inside* `useEffect` and call it instead.

> **Tip:** Calling `setState` inside `useEffect` without a dependency array causes an **infinite loop**: render -> effect -> setState -> render -> effect... Always provide `[]` or `[deps]`.

> **Tip:** Always handle all three UI states when fetching data: **loading**, **error**, and **success**.

---

## Mini Exercise
Build a `PostViewer` component:
1. Fetch posts from `https://jsonplaceholder.typicode.com/posts?_limit=5` inside `useEffect`.
2. Show `"Loading posts..."` while fetching, and display an error message if the request fails.
3. Render each post's `title` and `body`.
4. Bonus: Add a `Refresh` button or a `limit` state (`5` vs `10`) and include `limit` in the `useEffect` dependency array so changing the limit re-fetches automatically.
