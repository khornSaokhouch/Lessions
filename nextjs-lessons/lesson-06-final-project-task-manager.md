# Lesson 6: Final Project — Task Manager App

Now let's combine **everything you learned** (Pages, Layouts, Tailwind CSS, Client Components, State, and API Routes) into a complete **Task Manager** project!

---

## Project Plan

We will build:
1. **`app/api/tasks/route.ts`** — Backend API (`GET`, `POST`, `PATCH` to toggle done, `DELETE` to remove).
2. **`components/TaskManager.tsx`** — Interactive Client Component to view, add, complete, and delete tasks.
3. **`app/page.tsx`** — Clean Home page displaying the Task Manager.

---

## Step 1: Create the Backend API (`app/api/tasks/route.ts`)

```ts
import { NextResponse } from "next/server";

export type Task = {
  id: number;
  title: string;
  done: boolean;
};

let tasks: Task[] = [
  { id: 1, title: "Learn Next.js basics", done: true },
  { id: 2, title: "Build my first full project", done: false },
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

## Step 2: Create the Frontend UI (`components/TaskManager.tsx`)

```tsx
"use client";

import { useEffect, useState } from "react";
import type { Task } from "@/app/api/tasks/route";

export default function TaskManager() {
  const [tasks, setTasks] = useState<Task[]>([]);
  const [title, setTitle] = useState("");
  const [loading, setLoading] = useState(true);

  // Load tasks when the component first appears
  const loadTasks = async () => {
    const res = await fetch("/api/tasks");
    const data = await res.json();
    setTasks(data);
    setLoading(false);
  };

  useEffect(() => {
    loadTasks();
  }, []);

  // Add a new task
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

  // Toggle completed status
  const toggleTask = async (id: number) => {
    await fetch("/api/tasks", {
      method: "PATCH",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ id }),
    });
    loadTasks();
  };

  // Delete a task
  const deleteTask = async (id: number) => {
    await fetch("/api/tasks", {
      method: "DELETE",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ id }),
    });
    loadTasks();
  };

  if (loading) {
    return <p className="text-gray-500">Loading tasks...</p>;
  }

  return (
    <div className="space-y-6">
      <form onSubmit={addTask} className="flex gap-2">
        <input
          type="text"
          value={title}
          onChange={(e) => setTitle(e.target.value)}
          placeholder="What do you need to do?"
          className="flex-1 rounded-lg border bg-white px-4 py-2 shadow-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
        <button
          type="submit"
          className="rounded-lg bg-blue-600 px-5 py-2 font-medium text-white hover:bg-blue-700"
        >
          Add Task
        </button>
      </form>

      <ul className="space-y-2">
        {tasks.length === 0 ? (
          <p className="text-center text-gray-500 py-6">No tasks yet. Add one above!</p>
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
                Delete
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

## Step 3: Put It on Your Home Page (`app/page.tsx`)

```tsx
import TaskManager from "@/components/TaskManager";

export default function Home() {
  return (
    <main className="mx-auto max-w-xl py-12 px-4">
      <h1 className="text-3xl font-bold mb-2">My Task Manager</h1>
      <p className="text-gray-600 mb-6">
        Built with Next.js, TypeScript, and Tailwind CSS.
      </p>
      <TaskManager />
    </main>
  );
}
```

---

## Step 4: Run & Test Your Project

```bash
npm run dev
```
Open `http://localhost:3000` and try:
- Adding a new task
- Clicking a task to mark it complete (`✅`)
- Deleting a task

---

## What's Next? (Level Up!)

Once your Task Manager works, here are 3 great next steps to keep growing:
1. **Add a real database**: Connect **Prisma + SQLite** or **Supabase** so tasks stay saved forever even after restarting the server.
2. **Deploy online for free**: Push your code to GitHub and deploy with [Vercel](https://vercel.com/) in 2 minutes.
3. **Add Authentication**: Let users sign in so each person has their own private tasks.
