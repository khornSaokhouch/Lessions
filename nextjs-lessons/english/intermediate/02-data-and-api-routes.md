# Intermediate 02: Data & API Routes

Next.js lets you build backend endpoints inside `app/api/.../route.ts`.

## 1. Creating `app/api/tasks/route.ts`

```ts
import { NextResponse } from "next/server";

export type Task = {
  id: number;
  title: string;
  done: boolean;
};

let tasks: Task[] = [
  { id: 1, title: "Learn API routes", done: false },
];

export async function GET() {
  return NextResponse.json(tasks);
}

export async function POST(request: Request) {
  const { title } = await request.json();
  if (!title?.trim()) {
    return NextResponse.json({ error: "Title is required" }, { status: 400 });
  }
  const newTask: Task = { id: Date.now(), title: title.trim(), done: false };
  tasks.push(newTask);
  return NextResponse.json(newTask, { status: 201 });
}

export async function PATCH(request: Request) {
  const { id } = await request.json();
  tasks = tasks.map((t) => (t.id === id ? { ...t, done: !t.done } : t));
  return NextResponse.json({ success: true });
}

export async function DELETE(request: Request) {
  const { id } = await request.json();
  tasks = tasks.filter((t) => t.id !== id);
  return NextResponse.json({ success: true });
}
```

---

## 2. Calling Your API with `fetch()`

```ts
const res = await fetch("/api/tasks");
const tasks = await res.json();
```

## Mini Exercise
Test `GET http://localhost:3000/api/tasks` in your browser to see the JSON response.
