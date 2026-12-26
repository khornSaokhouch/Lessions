# មេរៀនទី ៤: State និងអន្តរកម្មលើទំព័រ

ដើម្បីឱ្យទំព័រឆ្លើយតបនៅពេលអ្នកប្រើប្រាស់ចុចប៊ូតុង ឬវាយអក្សរក្នុងប្រអប់ Input យើងប្រើ **React State (`useState`)** នៅក្នុង **Client Component**។

---

## 1. Component ដែលមានអន្តរកម្មដំបូង (`useState`)

បង្កើត `components/Counter.tsx`៖
```tsx
"use client"; // ត្រូវតែដាក់ ព្រោះយើងប្រើ useState និង onClick!

import { useState } from "react";

export default function Counter() {
  // count = តម្លៃបច្ចុប្បន្ន, setCount = អនុគមន៍សម្រាប់កែតម្លៃ
  const [count, setCount] = useState(0);

  return (
    <div className="flex items-center gap-4 rounded-lg border bg-white p-4">
      <p className="text-lg font-medium">ចំនួន: {count}</p>
      <button
        onClick={() => setCount(count + 1)}
        className="rounded bg-blue-600 px-4 py-2 text-white hover:bg-blue-700"
      >
        +1
      </button>
    </div>
  );
}
```

### របៀបដំណើរការរបស់ `useState`
1. `useState(0)` ចាប់ផ្តើម `count` ពី `0`។
2. ពេលអ្នកចុចប៊ូតុង `setCount(count + 1)` ប្តូរ `count` ទៅជា `1`។
3. React នឹង **គូរ UI ឡើងវិញដោយស្វ័យប្រវត្តិ** ដើម្បីបង្ហាញលេខថ្មីលើអេក្រង់!

---

## 2. ការគ្រប់គ្រង Form និងប្រអប់វាយអក្សរ

តោះបង្កើត Form សាមញ្ញមួយដែលអ្នកប្រើអាចវាយ Task ហើយបន្ថែមចូលបញ្ជី៖

```tsx
"use client";

import { useState } from "react";

export default function SimpleTodo() {
  const [input, setInput] = useState("");
  const [todos, setTodos] = useState<string[]>(["រៀន Next.js", "ផឹកទឹក"]);

  const handleAdd = (e: React.FormEvent) => {
    e.preventDefault(); // ការពារកុំឱ្យទំព័រ Refresh ពេល Submit form
    if (!input.trim()) return; // មិនបន្ថែមបើទទេ

    // បង្កើត Array ថ្មីដែលមានទិន្នន័យចាស់ + ទិន្នន័យថ្មី
    setTodos([...todos, input.trim()]);
    setInput(""); // សម្អាតប្រអប់ Input
  };

  return (
    <div className="space-y-4">
      <form onSubmit={handleAdd} className="flex gap-2">
        <input
          type="text"
          value={input}
          onChange={(e) => setInput(e.target.value)}
          placeholder="សរសេរ Task ថ្មី..."
          className="flex-1 rounded border px-3 py-2"
        />
        <button
          type="submit"
          className="rounded bg-green-600 px-4 py-2 text-white hover:bg-green-700"
        >
          បន្ថែម
        </button>
      </form>

      <ul className="space-y-2">
        {todos.map((todo, index) => (
          <li key={index} className="rounded border bg-white p-3">
            {todo}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### ច្បាប់សំខាន់ៗដែលត្រូវចាំ
- **កុំកែប្រែ State ដោយផ្ទាល់** (កុំប្រើ `todos.push(...)`)។ ត្រូវបង្កើត Array ថ្មីជានិច្ច៖ `[...todos, newItem]`។
- **ត្រូវដាក់ `key={...}` ជានិច្ច** នៅពេលបង្ហាញបញ្ជីដោយ `.map()`។

---

## លំហាត់អនុវត្ត (Mini Exercise)

បន្ថែមប៊ូតុង **លុប (Delete)** នៅជាប់ `<li>` នីមួយៗក្នុង `SimpleTodo` ដោយប្រើ `.filter()`៖
```tsx
const handleDelete = (indexToRemove: number) => {
  setTodos(todos.filter((_, index) => index !== indexToRemove));
};
```
សាកល្បងបន្ថែម និងលុបទិន្នន័យក្នុង Browser!
