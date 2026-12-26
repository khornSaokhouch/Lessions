# កម្រិតមធ្យម ០២: ទិន្នន័យ និង API Routes

Next.js អនុញ្ញាតឱ្យអ្នកបង្កើត Backend endpoints ក្នុង `app/api/.../route.ts`។

## 1. បង្កើត `app/api/tasks/route.ts`

```ts
import { NextResponse } from "next/server";

export type Task = {
  id: number;
  title: string;
  done: boolean;
};

let tasks: Task[] = [
  { id: 1, title: "រៀន API routes", done: false },
];

export async function GET() {
  return NextResponse.json(tasks);
}

export async function POST(request: Request) {
  const { title } = await request.json();
  if (!title?.trim()) {
    return NextResponse.json({ error: "ត្រូវការចំណងជើង" }, { status: 400 });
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

## 2. ហៅ API ដោយប្រើ `fetch()`

```ts
const res = await fetch("/api/tasks");
const tasks = await res.json();
```

## លំហាត់អនុវត្ត
សាកបើក `GET http://localhost:3000/api/tasks` ក្នុង Browser ដើម្បីមើលទិន្នន័យ JSON។
