# Lesson 5: Data & API Routes

Right now, if you refresh the browser, `useState` resets!
To save and load data, a web app talks to a **Backend API**. Next.js lets you build backend API endpoints inside the **same project**.

---

## 1. Creating an API Route (`route.ts`)

Inside `app/api/`, any file named `route.ts` becomes a backend endpoint!

| File Path | API URL |
| :--- | :--- |
| `app/api/hello/route.ts` | `http://localhost:3000/api/hello` |
| `app/api/tasks/route.ts` | `http://localhost:3000/api/tasks` |

### Example: `app/api/hello/route.ts`
```ts
import { NextResponse } from "next/server";

export async function GET() {
  return NextResponse.json({ message: "Hello from Next.js API!" });
}
```
Visit `http://localhost:3000/api/hello` in your browser and you will see JSON:
```json
{ "message": "Hello from Next.js API!" }
```

---

## 2. Building a Tasks API (`GET` & `POST`)

Create `app/api/tasks/route.ts` to store tasks in memory (later you can swap this array for a real database like PostgreSQL, SQLite, or MongoDB):

```ts
import { NextResponse } from "next/server";

export type Task = {
  id: number;
  title: string;
  done: boolean;
};

// Temporary in-memory storage (resets when server restarts)
let tasks: Task[] = [
  { id: 1, title: "Finish Lesson 5", done: false },
  { id: 2, title: "Build Final Project", done: false },
];

// GET /api/tasks -> Return all tasks
export async function GET() {
  return NextResponse.json(tasks);
}

// POST /api/tasks -> Create a new task
export async function POST(request: Request) {
  const body = await request.json();

  if (!body.title || !body.title.trim()) {
    return NextResponse.json({ error: "Title is required" }, { status: 400 });
  }

  const newTask: Task = {
    id: Date.now(),
    title: body.title.trim(),
    done: false,
  };

  tasks.push(newTask);
  return NextResponse.json(newTask, { status: 201 });
}
```

---

## 3. Calling Your API from the Frontend (`fetch`)

Inside a Client Component, you can call `/api/tasks` using `fetch()`:

```tsx
// Load tasks (GET)
const res = await fetch("/api/tasks");
const data = await res.json();

// Create a task (POST)
const res = await fetch("/api/tasks", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ title: "Buy milk" }),
});
const createdTask = await res.json();
```

---

## Mini Exercise

1. Create `app/api/tasks/route.ts` with `GET` and `POST`.
2. Visit `http://localhost:3000/api/tasks` in your browser to see your JSON list!
3. Bonus: Add a `DELETE` handler to `app/api/tasks/route.ts` that reads `{ id }` from `await request.json()` and removes that task from `tasks`.
