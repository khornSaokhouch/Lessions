# កម្រិតមធ្យម ០២: `useEffect` និងការទាញទិន្នន័យ API

## 1. ការប្រើ `useEffect`
`useEffect` ដំណើរការកូដពេល Component បើកដំបូង ឬពេល State ផ្លាស់ប្តូរ។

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
  }, []); // [] មានន័យថាដំណើរការតែម្តងពេលបើក

  if (loading) return <p>កំពុងផ្ទុក...</p>;

  return (
    <ul>
      {users.map((u) => (
        <li key={u.id}>{u.name} ({u.email})</li>
      ))}
    </ul>
  );
}
```

## លំហាត់អនុវត្ត
បន្ថែម `error` state ជាមួយ `.catch()` ដើម្បីបង្ហាញ `"ទាញទិន្នន័យមិនបានសម្រេច"` បើមានបញ្ហា។
