# Advanced 01: Real Database with Prisma

## In Simple Words

Until now, our tasks lived in a JavaScript array (`let tasks = [...]`) in server memory. The problem? Every time you restart the server or deploy a new version, that memory is wiped clean—just like writing notes on a whiteboard that gets erased every night.

A **database** (like **SQLite** for local development or **PostgreSQL** for production) saves your data permanently to disk.

Normally, talking to a database requires writing raw **SQL** strings (`SELECT * FROM tasks WHERE done = false`). **Prisma ORM** (Object-Relational Mapping) acts like a translator:
- You describe your data tables once in a readable file (`prisma/schema.prisma`).
- Prisma generates a fully typed TypeScript client (`prisma.task.findMany()`, `prisma.task.create(...)`) with autocomplete and compile-time safety!

---

## Step-by-Step Code Examples

### 1. Install Prisma & Define Your Schema (`prisma/schema.prisma`)

Run these commands in your project root to install Prisma and initialize SQLite:

```bash
npm install prisma @prisma/client
npx prisma init --datasource-provider sqlite
```

Open `prisma/schema.prisma` and add your `Task` model:

```prisma
// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "sqlite"
  url      = env("DATABASE_URL") // Defined in .env (e.g., "file:./dev.db")
}

model Task {
  id        Int      @id @default(autoincrement()) // Auto-incrementing primary key
  title     String
  done      Boolean  @default(false)
  createdAt DateTime @default(now())
}
```

Push the schema to create your actual SQLite database file and generate the TypeScript client:

```bash
npx prisma db push
```

---

### 2. Create a Reusable Prisma Client (`lib/prisma.ts`)

In Next.js development mode, hot-reloading re-runs files frequently. If you run `new PrismaClient()` on every reload, you can exhaust database connections. Storing a single shared instance on `globalThis` prevents that:

```ts
// lib/prisma.ts
import { PrismaClient } from "@prisma/client";

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined;
};

// Reuse the existing client in development, or create a new one
export const prisma = globalForPrisma.prisma ?? new PrismaClient();

if (process.env.NODE_ENV !== "production") {
  globalForPrisma.prisma = prisma;
}
```

---

### 3. Query & Mutate Data in a Server Component (`app/tasks/page.tsx`)

Because Server Components run only on the server, you can import `prisma` directly inside `app/tasks/page.tsx`—your database credentials are never exposed to the browser:

```tsx
// app/tasks/page.tsx
import { prisma } from "@/lib/prisma";

export default async function TasksPage() {
  // Fetch all tasks from SQLite, newest first
  const tasks = await prisma.task.findMany({
    orderBy: { createdAt: "desc" },
  });

  return (
    <main className="mx-auto max-w-2xl p-8">
      <h1 className="text-2xl font-bold">Saved Tasks ({tasks.length})</h1>

      {tasks.length === 0 ? (
        <p className="mt-4 text-gray-500">No tasks in the database yet.</p>
      ) : (
        <ul className="mt-4 space-y-2">
          {tasks.map((task) => (
            <li
              key={task.id}
              className="flex items-center justify-between rounded-lg border bg-white p-4"
            >
              <span>{task.title}</span>
              <span className="text-xs text-gray-500">
                {task.done ? "Done" : "Pending"}
              </span>
            </li>
          ))}
        </ul>
      )}
    </main>
  );
}
```

---

## Prisma Commands & Methods Quick Reference

| Command / Method | What It Does |
| :--- | :--- |
| `npx prisma db push` | Syncs `schema.prisma` changes to your database and updates the Prisma Client. |
| `npx prisma studio` | Opens a visual web dashboard (`localhost:5555`) to view, add, and edit rows. |
| `prisma.task.findMany()` | Reads a list of tasks (supports `where`, `orderBy`, `take`). |
| `prisma.task.create({ data: { title } })` | Inserts a new row into the `Task` table. |
| `prisma.task.update({ where: { id }, data: { done: true } })` | Updates an existing row by `id`. |
| `prisma.task.delete({ where: { id } })` | Deletes a row by `id`. |

---

## Common Mistakes / Tips

- **Importing `@/lib/prisma` inside a `"use client"` file:** Databases cannot run in the browser! Only import `prisma` in Server Components, Server Actions (`"use server"`), or API Routes (`route.ts`).
- **Editing `schema.prisma` without running `npx prisma db push`:** Your TypeScript types and database columns won't match until you push the schema again.
- **Committing `.env` or `dev.db` to Git:** Make sure `.env` and `prisma/*.db` are listed in `.gitignore` so you don't leak secrets or local test data.

> **Tip:** `npx prisma studio` is your best friend while learning! Keep it open in a separate terminal tab so you can watch rows appear, update, and delete in real time as you test your app.

---

## Mini Exercise

1. Install Prisma (`npm install prisma @prisma/client`), run `npx prisma init --datasource-provider sqlite`, and add the `Task` model to `prisma/schema.prisma`.
2. Run `npx prisma db push` to create the SQLite database.
3. Run `npx prisma studio` in your terminal, open it in the browser, and manually add 2 sample tasks.
4. Create `lib/prisma.ts` and `app/tasks/page.tsx`, then visit `http://localhost:3000/tasks` to see your database tasks rendered on the page!
