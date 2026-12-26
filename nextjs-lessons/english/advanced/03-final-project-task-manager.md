# Advanced 03: Final Project — Full-Stack Task Manager & Deployment

## In Simple Words

It is time to connect every piece you have learned into one real, full-stack application:
- **Pages & Layouts (`app/layout.tsx`, `app/page.tsx`)** give your app a clean shell and SEO metadata.
- **Client State (`"use client"`)** powers the interactive input box, checkboxes, and delete buttons.
- **API Routes (`app/api/tasks/route.ts`) + Database (Prisma)** save your tasks permanently on the server.
- **Deployment (Vercel)** puts your app on a real `https://...` URL that anyone in the world can visit!

Think of building this project like assembling a car: the UI is the steering wheel and dashboard, the API route is the transmission, the database is the engine, and Vercel is the highway.

---

## Step-by-Step Code Examples

### 1. Upgrade Your API Route to Use Prisma (`app/api/tasks/route.ts`)

If you completed Advanced 01, swap out the in-memory array in `app/api/tasks/route.ts` for real Prisma database calls so tasks survive server restarts:

```ts
// app/api/tasks/route.ts
import { NextResponse } from "next/server";
import { prisma } from "@/lib/prisma";

export async function GET() {
  const tasks = await prisma.task.findMany({
    orderBy: { createdAt: "desc" },
  });
  return NextResponse.json(tasks);
}

export async function POST(request: Request) {
  const { title } = await request.json();
  if (!title?.trim()) {
    return NextResponse.json({ error: "Title is required" }, { status: 400 });
  }

  const newTask = await prisma.task.create({
    data: { title: title.trim() },
  });
  return NextResponse.json(newTask, { status: 201 });
}

export async function PATCH(request: Request) {
  const { id, done } = await request.json();
  const updated = await prisma.task.update({
    where: { id },
    data: { done: !done },
  });
  return NextResponse.json(updated);
}

export async function DELETE(request: Request) {
  const { id } = await request.json();
  await prisma.task.delete({ where: { id } });
  return NextResponse.json({ success: true });
}
```

---

### 2. Build the Interactive Task Manager (`components/TaskManager.tsx`)

This Client Component fetches tasks from `/api/tasks`, lets users add/toggle/delete tasks, and updates the UI cleanly:

```tsx
// components/TaskManager.tsx
"use client";

import { useEffect, useState } from "react";

type Task = {
  id: number;
  title: string;
  done: boolean;
};

export default function TaskManager() {
  const [tasks, setTasks] = useState<Task[]>([]);
  const [title, setTitle] = useState("");
  const [loading, setLoading] = useState(true);

  const loadTasks = async () => {
    const res = await fetch("/api/tasks");
    const data: Task[] = await res.json();
    setTasks(data);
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
    await loadTasks();
  };

  const toggleTask = async (task: Task) => {
    await fetch("/api/tasks", {
      method: "PATCH",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ id: task.id, done: task.done }),
    });
    await loadTasks();
  };

  const deleteTask = async (id: number) => {
    await fetch("/api/tasks", {
      method: "DELETE",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ id }),
    });
    await loadTasks();
  };

  if (loading) {
    return <p className="text-gray-500">Loading your tasks...</p>;
  }

  return (
    <div className="space-y-6">
      <form onSubmit={addTask} className="flex gap-2">
        <input
          value={title}
          onChange={(e) => setTitle(e.target.value)}
          placeholder="What do you need to do?"
          className="flex-1 rounded-lg border bg-white px-4 py-2 text-sm"
        />
        <button
          type="submit"
          className="rounded-lg bg-blue-600 px-5 py-2 text-sm font-medium text-white hover:bg-blue-700"
        >
          Add Task
        </button>
      </form>

      <ul className="space-y-2">
        {tasks.map((task) => (
          <li
            key={task.id}
            className="flex items-center justify-between rounded-lg border bg-white p-4 shadow-sm"
          >
            <button
              onClick={() => toggleTask(task)}
              className={
                task.done ? "text-gray-400 line-through" : "text-gray-800"
              }
            >
              {task.done ? "✅ " : "⬜ "} {task.title}
            </button>
            <button
              onClick={() => deleteTask(task.id)}
              className="text-sm font-medium text-red-600 hover:underline"
            >
              Delete
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

---

### 3. Render It on Your Home Page (`app/page.tsx`)

Keep `app/page.tsx` as a Server Component so it can export SEO `metadata` and wrap `<TaskManager />`:

```tsx
// app/page.tsx
import type { Metadata } from "next";
import TaskManager from "@/components/TaskManager";

export const metadata: Metadata = {
  title: "TaskFlow | My Task Manager",
  description: "Full-stack Task Manager built with Next.js, Prisma, and Tailwind CSS.",
};

export default function HomePage() {
  return (
    <main className="mx-auto max-w-2xl p-8">
      <h1 className="mb-6 text-3xl font-bold text-gray-900">My Task Manager</h1>
      <TaskManager />
    </main>
  );
}
```

---

## Pre-Deployment Checklist

| Step | What to Check |
| :--- | :--- |
| **Production Build** | Run `npm run build` locally to catch TypeScript or ESLint errors before pushing. |
| **Database Provider** | SQLite (`file:./dev.db`) is great locally, but serverless platforms like Vercel need a hosted database (like **PostgreSQL** on Neon, Supabase, or Vercel Postgres). |
| **Environment Variables** | Add `DATABASE_URL` (and any API keys) in your hosting provider's **Environment Variables** settings. |
| **Git Push** | Push your code to GitHub, import the repository on [vercel.com](https://vercel.com), and click **Deploy**. |

---

## Common Mistakes / Tips

- **Deploying SQLite (`file:./dev.db`) to Vercel:** Serverless functions have a read-only/ephemeral filesystem, so SQLite files won't persist in production. Switch `provider = "postgresql"` in `prisma/schema.prisma` and use a hosted Postgres URL before deploying.
- **Skipping `npm run build` locally:** `npm run dev` is forgiving, whereas `npm run build` runs strict TypeScript type-checking. Always test `npm run build` first!
- **Forgetting to add `prisma generate` on build:** In `package.json`, setting `"build": "prisma generate && next build"` ensures Prisma Client is generated during deployment.

> **Tip:** Congratulations on reaching the final lesson! After deploying your Task Manager, try adding a filter bar (`All` / `Active` / `Completed`) or user authentication from Advanced 02 to make it truly yours.

---

## Mini Exercise

1. Wire up `app/api/tasks/route.ts`, `components/TaskManager.tsx`, and `app/page.tsx` in your project.
2. Test adding, toggling, and deleting tasks at `http://localhost:3000`, then refresh the page to confirm your tasks persist in the database.
3. Run `npm run build` in your terminal and fix any TypeScript or lint warnings until it succeeds cleanly.
4. Push your project to GitHub and deploy it on [vercel.com](https://vercel.com) (using a hosted Postgres database if deploying with Prisma).
