# Intermediate 02: `useEffect` & Fetching API Data

## 1. Running Side Effects with `useEffect`
`useEffect` runs code when a component mounts or when specific state changes.

```jsx
import { useEffect, useState } from "react";

export default function UsersList() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch("https://jsonplaceholder.typicode.com/users")
      .then((res) => res.json())
      .then((data) => {
        setUsers(data);
        setLoading(false);
      });
  }, []); // [] means run once on mount

  if (loading) return <p>Loading...</p>;

  return (
    <ul>
      {users.map((u) => (
        <li key={u.id}>{u.name} ({u.email})</li>
      ))}
    </ul>
  );
}
```

## Mini Exercise
Add an `error` state with `.catch()` to display `"Failed to load users"` if the network request fails.
