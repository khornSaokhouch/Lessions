# កម្រិតខ្ពស់ ០៣: គម្រោងចុងក្រោយ — Task Manager & Deployment

បូកបញ្ចូលអ្វីៗទាំងអស់ដែលអ្នកបានរៀនទៅជា **Task Manager** ពេញលេញ!

## 1. `components/TaskManager.tsx`

```tsx
"use client";

import { useEffect, useState } from "react";
import type { Task } from "@/app/api/tasks/route";

export default function TaskManager() {
  const [tasks, setTasks] = useState<Task[]>([]);
  const [title, setTitle] = useState("");
  const [loading, setLoading] = useState(true);

  const loadTasks = async () => {
    const res = await fetch("/api/tasks");
    setTasks(await res.json());
    setLoading(false);
  };

  useEffect(() => {
    loadTasks();
  }, []);

  const addTask = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!title.trim()) return;
    await fetch("/api/tasks", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ title }),
    });
    setTitle("");
    loadTasks();
  };

  const toggleTask = async (id: number) => {
    await fetch("/api/tasks", {
      method: "PATCH",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ id }),
    });
    loadTasks();
  };

  const deleteTask = async (id: number) => {
    await fetch("/api/tasks", {
      method: "DELETE",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ id }),
    });
    loadTasks();
  };

  if (loading) return <p className="text-gray-500">កំពុងផ្ទុក Tasks...</p>;

  return (
    <div className="space-y-6">
      <form onSubmit={addTask} className="flex gap-2">
        <input
          value={title}
          onChange={(e) => setTitle(e.target.value)}
          placeholder="តើអ្នកត្រូវធ្វើអ្វីខ្លះ?"
          className="flex-1 rounded-lg border bg-white px-4 py-2"
        />
        <button type="submit" className="rounded-lg bg-blue-600 px-5 py-2 text-white">
          បន្ថែម Task
        </button>
      </form>
      <ul className="space-y-2">
        {tasks.map((task) => (
          <li key={task.id} className="flex justify-between rounded-lg border bg-white p-4">
            <button
              onClick={() => toggleTask(task.id)}
              className={task.done ? "line-through text-gray-400" : "text-gray-800"}
            >
              {task.done ? "✅ " : "⬜ "} {task.title}
            </button>
            <button onClick={() => deleteTask(task.id)} className="text-sm text-red-600">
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

## 2. SEO Metadata (`app/layout.tsx`)

```ts
export const metadata = {
  title: "My Task Manager",
  description: "កម្មវិធីគ្រប់គ្រងការងារសាងសង់ដោយ Next.js",
};
```

---

## 3. Deploy ទៅ Vercel

1. Push គម្រោងរបស់អ្នកទៅ GitHub។
2. ចូល [vercel.com](https://vercel.com), Import repository របស់អ្នក ហើយចុច **Deploy**។
3. កម្មវិធី Next.js របស់អ្នកដំណើរការលើអ៊ីនធឺណិតហើយ!
