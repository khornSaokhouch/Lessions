# កម្រិតមធ្យម ០១: State និងអន្តរកម្មលើទំព័រ

## ពន្យល់ឱ្យងាយយល់

ទំព័រ Static ធម្មតាប្រៀបដូចជា **ផ្ទាំងគំនូរ** — អ្នកអាចមើលបាន តែមិនអាចផ្លាស់ប្តូរអ្វីលើវាបានទេ។ ដើម្បីឱ្យគេហទំព័រមានជីវិត និងឆ្លើយតបជាមួយអ្នកប្រើប្រាស់ (ដូចជា ចុចប៊ូតុងកើនលេខ បន្ថែមការងារថ្មី ឬលុបចោល) យើងត្រូវប្រើ **State (`useState`)**៖
- **State (`useState`)** ប្រៀបដូចជា **សៀវភៅកត់ត្រាផ្ទាល់ខ្លួនរបស់ Component**។ រាល់ពេលអ្នកកែតម្លៃក្នុង State ដោយប្រើមុខងារ `set...` (ឧ. `setCount`) React នឹងគូរ UI លើអេក្រង់ឡើងវិញដោយស្វ័យប្រវត្តិដើម្បីបង្ហាញតម្លៃថ្មី។
- **Controlled Input**: គឺជាប្រអប់ `<input>` ដែលភ្ជាប់តម្លៃរបស់វាជាមួយ `useState` ដូច្នេះរាល់តួអក្សរដែលអ្នកប្រើវាយចូល ត្រូវបានរក្សាទុកក្នុង State ភ្លាមៗ។
- **`.filter()` & Spread Operator (`[...array, newItem]`)**: នៅក្នុង React យើងមិនកែ Array ដោយផ្ទាល់ (ដូចជា `.push()`) ទេ តែយើងបង្កើត Array ថ្មីមួយជំនួសវិញ ដើម្បីឱ្យ React ដឹងថាមានការផ្លាស់ប្តូរ។

---

## ១. ការប្រើ `useState` សម្រាប់ប៊ូតុងរាប់លេខ (Counter)

ដោយសារ `useState` និង `onClick` ដំណើរការក្នុង Browser យើងត្រូវដាក់ `"use client";` នៅបន្ទាត់ដំបូងជានិច្ច៖

```tsx
// components/Counter.tsx
"use client";

import { useState } from "react";

export default function Counter() {
  // count = តម្លៃបច្ចុប្បន្ន (ចាប់ផ្តើមពី 0)
  // setCount = អនុគមន៍សម្រាប់ផ្លាស់ប្តូរតម្លៃ count
  const [count, setCount] = useState<number>(0);

  return (
    <div className="flex items-center gap-4 rounded-xl border bg-white p-5 shadow-sm">
      <p className="text-lg font-semibold">ចំនួនបច្ចុប្បន្ន៖ {count}</p>

      <button
        onClick={() => setCount(count - 1)}
        className="rounded-lg bg-gray-200 px-4 py-2 font-medium hover:bg-gray-300"
      >
        -1
      </button>

      <button
        onClick={() => setCount(count + 1)}
        className="rounded-lg bg-blue-600 px-4 py-2 font-medium text-white hover:bg-blue-700"
      >
        +1
      </button>
    </div>
  );
}
```

---

## ២. ការគ្រប់គ្រង Form, បញ្ជី (List) និងការលុបដោយ `.filter()`

ឧទាហរណ៍បង្កើតកម្មវិធី Todo List សាមញ្ញដែលអាចបន្ថែម និងលុបបាន៖

```tsx
// components/SimpleTodo.tsx
"use client";

import { useState } from "react";

type TodoItem = {
  id: number;
  text: string;
};

export default function SimpleTodo() {
  const [input, setInput] = useState("");
  const [todos, setTodos] = useState<TodoItem[]>([
    { id: 1, text: "រៀន Next.js App Router" },
  ]);

  // បន្ថែម Todo ថ្មីពេលចុច Submit Form
  const handleAdd = (e: React.FormEvent) => {
    e.preventDefault(); // ការពារកុំឱ្យ Browser Reload ទំព័រពេល Submit
    if (!input.trim()) return; // មិនបន្ថែមបើប្រអប់ទទេ

    const newTodo: TodoItem = {
      id: Date.now(), // បង្កើត ID តែមួយគត់
      text: input.trim(),
    };

    setTodos([...todos, newTodo]); // បង្កើត Array ថ្មីដែលមានធាតុចាស់ + ធាតុថ្មី
    setInput(""); // សម្អាតប្រអប់ Input វិញ
  };

  // លុប Todo តាម ID ដោយប្រើ .filter()
  const handleDelete = (idToRemove: number) => {
    setTodos(todos.filter((todo) => todo.id !== idToRemove));
  };

  return (
    <div className="mx-auto max-w-md space-y-4">
      <form onSubmit={handleAdd} className="flex gap-2">
        <input
          type="text"
          value={input}
          onChange={(e) => setInput(e.target.value)}
          placeholder="វាយបញ្ចូលការងារថ្មី..."
          className="flex-1 rounded-lg border bg-white px-3 py-2"
        />
        <button
          type="submit"
          className="rounded-lg bg-green-600 px-4 py-2 font-medium text-white hover:bg-green-700"
        >
          បន្ថែម
        </button>
      </form>

      <ul className="space-y-2">
        {todos.map((todo) => (
          <li
            key={todo.id}
            className="flex items-center justify-between rounded-lg border bg-white p-3"
          >
            <span>{todo.text}</span>
            <button
              onClick={() => handleDelete(todo.id)}
              className="text-sm font-medium text-red-600 hover:underline"
            >
              លុប
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

---

## តារាងសង្ខេបគោលគំនិត State & Events

| គោលគំនិត | ការប្រើប្រាស់ |
| :--- | :--- |
| **`"use client";`** | ចាំបាច់ត្រូវដាក់នៅបន្ទាត់ដំបូងសម្រាប់ Component ដែលប្រើ `useState` ឬ Event Handlers |
| **`useState(initialValue)`** | បង្កើត State ដែលរក្សាទុកតម្លៃ និងធ្វើបច្ចុប្បន្នភាព UI ពេលផ្លាស់ប្តូរ |
| **`e.preventDefault()`** | ទប់ស្កាត់កុំឱ្យ `<form>` ធ្វើការ Reload ទំព័រពេលចុច Submit |
| **`[...items, newItem]`** | បន្ថែមធាតុថ្មីចូលក្នុង Array State ដោយមិនកែ Array ដើមផ្ទាល់ |
| **`items.filter(...)`** | ដកធាតុចេញពី Array State ដោយទុកតែធាតុដែលមិនត្រូវលុប |

---

## កំហុសឆ្គងញឹកញាប់ និងគន្លឹះ (Common Mistakes / Tips)

> **Tip:** កុំប្រើ `todos.push(...)` ដើម្បីបន្ថែមទិន្នន័យចូល State! React ពិនិត្យមើលថាតើ Array ជា Object ថ្មីឬអត់ ដូច្នេះត្រូវប្រើ `setTodos([...todos, newTodo])` ជានិច្ច។

- **ភ្លេច `e.preventDefault()` ក្នុង `onSubmit`**: បើភ្លេច ទំព័រនឹង Refresh ហើយទិន្នន័យ State ទាំងអស់នឹងរលាយបាត់ភ្លាមៗ។
- **កែ State ដោយផ្ទាល់ (`count = count + 1`)**: ការធ្វើបែបនេះមិនធ្វើឱ្យអេក្រង់ផ្លាស់ប្តូរទេ ត្រូវហៅ `setCount(count + 1)` ជានិច្ច។
- **ប្រើ Index ជា `key` ពេលអាចលុបធាតុបាន**: គួរប្រើ `id` តែមួយគត់ (ដូចជា `todo.id`) ជា `key` ជំនួស `index` ដើម្បីកុំឱ្យ React ច្រឡំធាតុពេលលុប។

---

## លំហាត់អនុវត្ត

1. បង្កើត `components/SimpleTodo.tsx` ហើយយកវាទៅបង្ហាញក្នុង `app/page.tsx`។
2. បន្ថែមប៊ូតុង **"សម្អាតទាំងអស់ (Clear All)"** ខាងក្រោមបញ្ជី ដែលពេលចុចនឹងកំណត់ `setTodos([])`។
3. បង្ហាញសារ "មិនទាន់មានការងារនៅឡើយទេ!" នៅពេល `todos.length === 0`។
4. បន្ថែមអក្សរបង្ហាញចំនួនការងារសរុប (ឧ. `សរុប៖ 3 ការងារ`) នៅខាងលើបញ្ជី។
