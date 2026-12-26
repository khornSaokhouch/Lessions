# Advanced 01: Real Database with Prisma

In-memory arrays reset when the server restarts. **Prisma ORM** lets you save data permanently in **SQLite** or **PostgreSQL**.

## 1. Install Prisma

```bash
npm install prisma @prisma/client
npx prisma init --datasource-provider sqlite
```

---

## 2. Define Your Model (`prisma/schema.prisma`)

```prisma
model Task {
  id        Int      @id @default(autoincrement())
  title     String
  done      Boolean  @default(false)
  createdAt DateTime @default(now())
}
```

Push the schema to create the database:
```bash
npx prisma db push
```

---

## 3. Create a Prisma Client Helper (`lib/prisma.ts`)

```ts
import { PrismaClient } from "@prisma/client";

const globalForPrisma = global as unknown as { prisma: PrismaClient };

export const prisma = globalForPrisma.prisma || new PrismaClient();

if (process.env.NODE_ENV !== "production") globalForPrisma.prisma = prisma;
```

---

## 4. Query Data in a Server Component

```tsx
import { prisma } from "@/lib/prisma";

export default async function TasksPage() {
  const tasks = await prisma.task.findMany({ orderBy: { createdAt: "desc" } });

  return (
    <ul className="space-y-2 p-6">
      {tasks.map((task) => (
        <li key={task.id} className="rounded border p-3">{task.title}</li>
      ))}
    </ul>
  );
}
```

## Mini Exercise
Run `npx prisma studio` in your terminal to view and edit your database visually in the browser!
