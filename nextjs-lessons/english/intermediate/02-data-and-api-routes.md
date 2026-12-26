# Intermediate 02: Data & API Routes

## In Simple Words

Think of your web app like a restaurant:
- The **frontend** (React components in the browser) is the **dining room** where users click buttons and view data.
- The **backend** is the **kitchen** where data is stored, validated, and protected.
- **API Routes (`route.ts`)** are the **waiters** carrying orders (`GET`, `POST`, `PATCH`, `DELETE`) between the dining room and the kitchen using JSON.

In Next.js App Router, you don't need a separate Express or Python server for your API. Any `route.ts` file inside `app/api/...` automatically becomes a backend HTTP endpoint!

---

## Step-by-Step Code Examples

### 1. Building a Full CRUD API Route (`app/api/tasks/route.ts`)

Create `app/api/tasks/route.ts` to handle reading (`GET`), creating (`POST`), toggling (`PATCH`), and deleting (`DELETE`) tasks:

```ts
// app/api/tasks/route.ts
import { NextResponse } from "next/server";

export type Task = {
  id: number;
  title: string;
  done: boolean;
};

// In-memory store (resets when the server restarts; we'll add a real database in Advanced 01)
let tasks: Task[] = [
  { id: 1, title: "Learn Next.js API routes", done: false },
];

// GET /api/tasks -> Return all tasks as JSON
export async function GET() {
  return NextResponse.json(tasks);
}

// POST /api/tasks -> Create a new task
export async function POST(request: Request) {
  const { title } = await request.json();

  // Validate input before saving
  if (!title || !title.trim()) {
    return NextResponse.json(
      { error: "Title is required" },
      { status: 400 }
    );
  }

  const newTask: Task = {
    id: Date.now(),
    title: title.trim(),
    done: false,
  };
  tasks.push(newTask);

  return NextResponse.json(newTask, { status: 201 });
}

// PATCH /api/tasks -> Toggle a task's "done" status
export async function PATCH(request: Request) {
  const { id } = await request.json();
  tasks = tasks.map((task) =>
    task.id === id ? { ...task, done: !task.done } : task
  );
  return NextResponse.json({ success: true });
}

// DELETE /api/tasks -> Remove a task by ID
export async function DELETE(request: Request) {
  const { id } = await request.json();
  tasks = tasks.filter((task) => task.id !== id);
  return NextResponse.json({ success: true });
}
```

---

### 2. Fetching Data in a Server Component vs. Client Component

If you want to fetch data on the server (or from an external API), a **Server Component** can be `async` and `await fetch(...)` directly without `useState` or `useEffect`:

```tsx
// app/posts/page.tsx (Server Component)
type Post = {
  id: number;
  title: string;
};

export default async function PostsPage() {
  // Runs on the server — no loading spinner flicker on initial load!
  const res = await fetch("https://jsonplaceholder.typicode.com/posts?_limit=5", {
    cache: "no-store", // Always fetch fresh data on each request
  });
  const posts: Post[] = await res.json();

  return (
    <main className="mx-auto max-w-2xl space-y-3 p-8">
      <h1 className="text-2xl font-bold">Latest Posts</h1>
      {posts.map((post) => (
        <div key={post.id} className="rounded-lg border bg-white p-4">
          {post.title}
        </div>
      ))}
    </main>
  );
}
```

And from a **Client Component**, call your own `/api/tasks` route with `fetch`:

```ts
// Inside a Client Component event handler:
const createRes = await fetch("/api/tasks", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ title: "Buy groceries" }),
});
const createdTask = await createRes.json();
```

---

## HTTP Methods & Status Codes Quick Reference

| HTTP Method | Purpose | Typical Status Code |
| :--- | :--- | :--- |
| `GET` | Read / fetch data | `200 OK` |
| `POST` | Create a new resource | `201 Created` (or `400 Bad Request` if invalid) |
| `PATCH` | Partially update a resource (e.g., toggle `done`) | `200 OK` |
| `DELETE` | Remove a resource | `200 OK` |

---

## Common Mistakes / Tips

- **Putting `page.tsx` and `route.ts` in the same folder:** Next.js does not allow both `page.tsx` and `route.ts` in the exact same folder—they would fight over the same URL. Always keep API routes inside `app/api/`.
- **Forgetting `headers: { "Content-Type": "application/json" }` in `POST`/`PATCH`:** Without it or `JSON.stringify(...)`, `await request.json()` on the server may fail.
- **Calling your own `/api/...` route from a Server Component:** Server Components already run on the server! You can query your database or helper functions directly instead of making an HTTP call to yourself.

> **Tip:** You can test any `GET` API route directly in your browser by visiting `http://localhost:3000/api/tasks`! For `POST`, `PATCH`, and `DELETE`, you can use `curl` in the terminal or tools like Thunder Client / Postman.

---

## Mini Exercise

1. Create `app/api/tasks/route.ts` with `GET`, `POST`, `PATCH`, and `DELETE` handlers.
2. Start `npm run dev` and open `http://localhost:3000/api/tasks` in your browser to see the JSON array.
3. In a new terminal tab, test creating a task with `curl`:
   ```bash
   curl -X POST http://localhost:3000/api/tasks \
     -H "Content-Type: application/json" \
     -d '{"title":"Test from curl"}'
   ```
4. Refresh `http://localhost:3000/api/tasks` in your browser and confirm your new task appears!
