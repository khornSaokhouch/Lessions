# កម្រិតខ្ពស់ ០១: Database ពិតប្រាកដជាមួយ Prisma

Array ក្នុង Memory នឹងបាត់ពេល Server restart។ **Prisma ORM** ជួយរក្សាទុកទិន្នន័យជារៀងរហូតក្នុង **SQLite** ឬ **PostgreSQL**។

## 1. ដំឡើង Prisma

```bash
npm install prisma @prisma/client
npx prisma init --datasource-provider sqlite
```

---

## 2. កំណត់ Model (`prisma/schema.prisma`)

```prisma
model Task {
  id        Int      @id @default(autoincrement())
  title     String
  done      Boolean  @default(false)
  createdAt DateTime @default(now())
}
```

បង្កើតតារាងក្នុង Database៖
```bash
npx prisma db push
```

---

## 3. បង្កើត Prisma Client Helper (`lib/prisma.ts`)

```ts
import { PrismaClient } from "@prisma/client";

const globalForPrisma = global as unknown as { prisma: PrismaClient };

export const prisma = globalForPrisma.prisma || new PrismaClient();

if (process.env.NODE_ENV !== "production") globalForPrisma.prisma = prisma;
```

---

## 4. ទាញទិន្នន័យក្នុង Server Component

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

## លំហាត់អនុវត្ត
ដំណើរការ `npx prisma studio` ក្នុង Terminal ដើម្បីមើល និងកែទិន្នន័យ Database ក្នុង Browser!
