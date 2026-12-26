# មេរៀនទី ៦: គម្រោងចុងក្រោយ — កម្មវិធី Task Manager

ឥឡូវនេះតោះបូកបញ្ចូល **អ្វីៗទាំងអស់ដែលអ្នកបានរៀន** (Pages, Layouts, Tailwind CSS, Client Components, State, និង API Routes) ទៅជាគម្រោង **Task Manager** ពេញលេញមួយ!

---

## ផែនការគម្រោង

យើងនឹងបង្កើត៖
1. **`app/api/tasks/route.ts`** — Backend API (`GET`, `POST`, `PATCH` សម្រាប់គូសរួចរាល់, `DELETE` សម្រាប់លុប)។
2. **`components/TaskManager.tsx`** — Client Component សម្រាប់មើល, បន្ថែម, គូសរួចរាល់ និងលុប Tasks។
3. **`app/page.tsx`** — ទំព័រដើមសម្រាប់បង្ហាញ Task Manager។

---

## ជំហានទី ១: បង្កើត Backend API (`app/api/tasks/route.ts`)

```ts
import { NextResponse } from "next/server";

export type Task = {
  id: number;
  title: string;
  done: boolean;
};

let tasks: Task[] = [
  { id: 1, title: "រៀនមូលដ្ឋាន Next.js", done: true },
  { id: 2, title: "បង្កើតគម្រោងដំបូងរបស់ខ្ញុំ", done: false },
];

export async function GET() {
  return NextResponse.json(tasks);
}

export async function POST(request: Request) {
  const { title } = await request.json();
  if (!title || !title.trim()) {
    return NextResponse.json({ error: "Title is required" }, { status: 400 });
  }

  const newTask: Task = {
    id: Date.now(),
    title: title.trim(),
    done: false,
  };
  tasks.push(newTask);
  return NextResponse.json(newTask, { status: 201 });
}

export async function PATCH(request: Request) {
  const { id } = await request.json();
  tasks = tasks.map((task) =>
    task.id === id ? { ...task, done: !task.done } : task
  );
  return NextResponse.json({ success: true });
}

export async function DELETE(request: Request) {
  const { id } = await request.json();
  tasks = tasks.filter((task) => task.id !== id);
  return NextResponse.json({ success: true });
}
```

---

## ជំហានទី ២: បង្កើត Frontend UI (`components/TaskManager.tsx`)

```tsx
"use client";

import { useEffect, useState } from "react";
import type { Task } from "@/app/api/tasks/route";

export default function TaskManager() {
  const [tasks, setTasks] = useState<Task[]>([]);
  const [title, setTitle] = useState("");
  const [loading, setLoading] = useState(true);

  // ទាញយក Tasks ពេល Component បើកដំបូង
  const loadTasks = async () => {
    const res = await fetch("/api/tasks");
    const data = await res.json();
    setTasks(data);
    setLoading(false);
  };

  useEffect(() => {
    loadTasks();
  }, []);

  // បន្ថែម Task ថ្មី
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

  // ប្តូរស្ថានភាព រួចរាល់ / មិនទាន់រួច
  const toggleTask = async (id: number) => {
    await fetch("/api/tasks", {
      method: "PATCH",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ id }),
    });
    loadTasks();
  };

  // លុប Task
  const deleteTask = async (id: number) => {
    await fetch("/api/tasks", {
      method: "DELETE",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ id }),
    });
    loadTasks();
  };

  if (loading) {
    return <p className="text-gray-500">កំពុងផ្ទុក Tasks...</p>;
  }

  return (
    <div className="space-y-6">
      <form onSubmit={addTask} className="flex gap-2">
        <input
          type="text"
          value={title}
          onChange={(e) => setTitle(e.target.value)}
          placeholder="តើអ្នកត្រូវធ្វើអ្វីខ្លះ?"
          className="flex-1 rounded-lg border bg-white px-4 py-2 shadow-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
        <button
          type="submit"
          className="rounded-lg bg-blue-600 px-5 py-2 font-medium text-white hover:bg-blue-700"
        >
          បន្ថែម Task
        </button>
      </form>

      <ul className="space-y-2">
        {tasks.length === 0 ? (
          <p className="text-center text-gray-500 py-6">មិនទាន់មាន Task ទេ។ សូមបន្ថែមខាងលើ!</p>
        ) : (
          tasks.map((task) => (
            <li
              key={task.id}
              className="flex items-center justify-between rounded-lg border bg-white p-4 shadow-sm"
            >
              <button
                onClick={() => toggleTask(task.id)}
                className={`text-left flex-1 ${
                  task.done ? "line-through text-gray-400" : "text-gray-800"
                }`}
              >
                {task.done ? "✅ " : "⬜ "}
                {task.title}
              </button>

              <button
                onClick={() => deleteTask(task.id)}
                className="ml-4 text-sm text-red-600 hover:underline"
              >
                លុប
              </button>
            </li>
          ))
        )}
      </ul>
    </div>
  );
}
```

---

## ជំហានទី ៣: ដាក់ចូលក្នុងទំព័រដើម (`app/page.tsx`)

```tsx
import TaskManager from "@/components/TaskManager";

export default function Home() {
  return (
    <main className="mx-auto max-w-xl py-12 px-4">
      <h1 className="text-3xl font-bold mb-2">កម្មវិធីគ្រប់គ្រងការងារ (Task Manager)</h1>
      <p className="text-gray-600 mb-6">
        សាងសង់ដោយ Next.js, TypeScript និង Tailwind CSS។
      </p>
      <TaskManager />
    </main>
  );
}
```

---

## ជំហានទី ៤: ដំណើរការ និងសាកល្បងគម្រោង

```bash
npm run dev
```
បើក `http://localhost:3000` ហើយសាកល្បង៖
- បន្ថែម Task ថ្មី
- ចុចលើ Task ដើម្បីគូសថារួចរាល់ (`✅`)
- លុប Task

---

## ជំហានបន្ទាប់ (ដើម្បីកាន់តែខ្លាំង!)

ពេល Task Manager ដំណើរការល្អហើយ អ្នកអាចបន្តរៀន ៣ ចំណុចនេះ៖
1. **ភ្ជាប់ Database ពិតប្រាកដ**: ប្រើ **Prisma + SQLite** ឬ **Supabase** ដើម្បីឱ្យទិន្នន័យរក្សាទុកជារៀងរហូត ទោះបិទ Server ក៏ដោយ។
2. **ដាក់លើអ៊ីនធឺណិតដោយឥតគិតថ្លៃ**: Upload កូដទៅ GitHub ហើយ Deploy ជាមួយ [Vercel](https://vercel.com/) ក្នុងរយៈពេល ២ នាទី។
3. **បន្ថែមប្រព័ន្ធ Login (Authentication)**: ឱ្យអ្នកប្រើម្នាក់ៗអាច Sign in ដើម្បីមានបញ្ជី Task ផ្ទាល់ខ្លួន។
