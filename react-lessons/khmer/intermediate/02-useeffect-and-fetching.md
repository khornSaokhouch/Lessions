# កម្រិតមធ្យម ០២: `useEffect` និងការទាញទិន្នន័យ (Data Fetching)

## ពន្យល់ឱ្យងាយយល់
តួនាទីចម្បងរបស់ Component គឺគណនា JSX និងបង្ហាញលើអេក្រង់។ អ្វីៗដែលទាក់ទងទៅ **ខាងក្រៅ** Component—ដូចជាការទាញទិន្នន័យពី API, ការកំណត់ម៉ោង (`setInterval`), ឬការប្តូរ `document.title`—ត្រូវបានហៅថា **Side Effects**។

Hook `useEffect` អនុញ្ញាតឱ្យអ្នកដំណើរការ side effects *បន្ទាប់ពី* React render រួច និងកំណត់ *ពេលណា* វាត្រូវដំណើរការម្តងទៀតតាមរយៈ **Dependency Array** (`[...]`)។

---

## ឧទាហរណ៍ជាជំហានៗ

### ១. ទាញទិន្នន័យតែម្តងពេលបើក Component (`[]`)
ការដាក់ Array ទទេ `[]` ប្រាប់ React ថា៖ *"ដំណើរការកូដនេះតែម្តងគត់ ពេល Component បង្ហាញខ្លួនដំបូង។"*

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
        if (!res.ok) throw new Error("មិនអាចទាញទិន្នន័យបានទេ");
        const data = await res.json();
        setUsers(data);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    }

    loadUsers();
  }, []); // Array ទទេ = ដំណើរការតែម្តងពេល mount

  if (loading) return <p>កំពុងផ្ទុកបញ្ជីអ្នកប្រើប្រាស់...</p>;
  if (error) return <p>កំហុស: {error}</p>;

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name} ({user.email})</li>
      ))}
    </ul>
  );
}
```

### ២. ដំណើរការម្តងទៀតពេលតម្លៃផ្លាស់ប្តូរ (`[userId]`)
```jsx
import { useEffect, useState } from "react";

function UserProfile({ userId }) {
  const [user, setUser] = useState(null);

  useEffect(() => {
    let ignore = false;

    async function fetchUser() {
      const res = await fetch(`https://jsonplaceholder.typicode.com/users/${userId}`);
      const data = await res.json();
      if (!ignore) setUser(data);
    }

    fetchUser();

    // Cleanup function ការពារកុំឱ្យទិន្នន័យចាស់ជាន់លើទិន្នន័យថ្មី
    return () => {
      ignore = true;
    };
  }, [userId]); // ដំណើរការម្តងទៀតរាល់ពេល userId ប្តូរ

  if (!user) return <p>កំពុងផ្ទុក...</p>;
  return <h3>{user.name}</h3>;
}
```

### ៣. ការសម្អាត (Cleanup) សម្រាប់ Timer
```jsx
import { useEffect, useState } from "react";

function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const id = setInterval(() => {
      setSeconds((s) => s + 1);
    }, 1000);

    // បញ្ឈប់ timer ពេល Component ត្រូវបានបិទ
    return () => clearInterval(id);
  }, []);

  return <p>រយៈពេល: {seconds} វិនាទី</p>;
}
```

---

## តារាងសង្ខេប Dependency Array

| Dependency Array | ពេលណា Effect ដំណើរការ |
| :--- | :--- |
| `useEffect(fn)` (មិនដាក់) | បន្ទាប់ពី **រាល់** ការ render (កម្រប្រើណាស់!) |
| `useEffect(fn, [])` | តែ **ម្តងគត់** ពេល Component បង្ហាញខ្លួន |
| `useEffect(fn, [a, b])` | ពេលបង្ហាញខ្លួន និងរាល់ពេល `a` ឬ `b` ប្តូរ |
| `return () => { ... }` | សម្អាតមុន effect បន្ទាប់ ឬពេល Component បិទ |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ:** កុំដាក់ `async` ផ្ទាល់លើ callback របស់ `useEffect` (`useEffect(async () => ...)` មិនត្រឹមត្រូវទេ)។ ត្រូវបង្កើត function `async` *នៅខាងក្នុង* `useEffect` រួចហៅវា។

> **គន្លឹះ:** ការហៅ `setState` ក្នុង `useEffect` ដោយគ្មាន dependency array នឹងបង្កើត **Infinite Loop** (ដំណើរការវិលជុំមិនឈប់)។ ត្រូវដាក់ `[]` ឬ `[deps]` ជានិច្ច។

> **គន្លឹះ:** ពេលទាញទិន្នន័យពី API ត្រូវគ្រប់គ្រងស្ថានភាពទាំង ៣ ជានិច្ច៖ **Loading**, **Error**, និង **Success**។

---

## លំហាត់អនុវត្ត
បង្កើត Component `PostViewer`:
1. ទាញអត្ថបទពី `https://jsonplaceholder.typicode.com/posts?_limit=5` នៅក្នុង `useEffect`។
2. បង្ហាញ `"កំពុងផ្ទុកអត្ថបទ..."` ពេលកំពុងទាញ និងបង្ហាញសារកំហុសបើបរាជ័យ។
3. បង្ហាញ `title` និង `body` របស់អត្ថបទនីមួយៗ។
4. បន្ថែម: បង្កើត state `limit` (`5` ឬ `10`) ហើយដាក់វាក្នុង dependency array ដើម្បីឱ្យការប្តូរចំនួនទាញទិន្នន័យថ្មីដោយស្វ័យប្រវត្តិ។
