# កម្រិតខ្ពស់ ០១: Database ពិតប្រាកដជាមួយ Prisma ORM

## ពន្យល់ឱ្យងាយយល់

នៅក្នុងមេរៀនមុន យើងបានរក្សាទុក Tasks នៅក្នុង Array (`let tasks = [...]`) ដែលជា Memory បណ្តោះអាសន្ន។ បញ្ហាគឺ **រាល់ពេល Server បិទ ឬ Restart ទិន្នន័យទាំងអស់នឹងបាត់បង់!**
ដើម្បីរក្សាទុកទិន្នន័យជារៀងរហូត យើងត្រូវការ **Database** (ដូចជា SQLite ឬ PostgreSQL)។ ប៉ុន្តែជំនួសឱ្យការសរសេរ SQL ដ៏ស្មុគស្មាញ យើងប្រើ **Prisma ORM**៖
- **Prisma ORM** ប្រៀបដូចជា **អ្នកបកប្រែភាសា** រវាង TypeScript និង Database។ អ្នកគ្រាន់តែសរសេរកូដ TypeScript ងាយៗដូចជា `prisma.task.findMany()` នោះ Prisma នឹងបំប្លែងទៅជា SQL ដោយស្វ័យប្រវត្តិ និងផ្តល់ Type Safety ពេញលេញ។
- **`prisma/schema.prisma`**: ប្រៀបដូចជា **ប្លង់មេ (Blueprint)** ដែលកំណត់ថាតារាង (Table) នីមួយៗក្នុង Database មានជួរឈរ (Columns) អ្វីខ្លះ។
- **SQLite**: ជា Database ស្រាលដែលរក្សាទុកជាឯកសារតែមួយ (`dev.db`) ក្នុងម៉ាស៊ីនរបស់អ្នក — ល្អបំផុតសម្រាប់ការរៀន និងការសាកល្បង!

---

## ១. ដំឡើង Prisma និងកំណត់ Schema (`prisma/schema.prisma`)

ដំឡើង Prisma និងបង្កើតការកំណត់ដំបូងក្នុង Terminal៖

```bash
# ដំឡើង Prisma CLI និង Prisma Client
npm install prisma @prisma/client

# ចាប់ផ្តើម Prisma ជាមួយ SQLite
npx prisma init --datasource-provider sqlite
```

បើកឯកសារ `prisma/schema.prisma` ហើយបន្ថែម `model Task`៖

```prisma
// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "sqlite"
  url      = env("DATABASE_URL") // ទាញពីឯកសារ .env
}

// បង្កើតតារាង Task ក្នុង Database
model Task {
  id        Int      @id @default(autoincrement()) // លេខសម្គាល់កើនស្វ័យប្រវត្តិ
  title     String                               // ចំណងជើង Task
  done      Boolean  @default(false)             // ស្ថានភាព (លំនាំដើម: មិនទាន់រួច)
  createdAt DateTime @default(now())              // កាលបរិច្ឆេទបង្កើត
}
```

រួចដំណើរការពាក្យបញ្ជាខាងក្រោមដើម្បីបង្កើតតារាងក្នុង Database៖

```bash
npx prisma db push
```

---

## ២. បង្កើត Prisma Client Singleton (`lib/prisma.ts`)

ក្នុង Next.js Development Mode រាល់ពេល Save កូដ Server ធ្វើ Reload ញឹកញាប់ ដែលអាចបង្កើតការតភ្ជាប់ Database ច្រើនពេក។ ដូច្នេះយើងបង្កើត `lib/prisma.ts` ដើម្បីប្រើ Prisma Client តែមួយរួមគ្នា៖

```ts
// lib/prisma.ts
import { PrismaClient } from "@prisma/client";

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined;
};

// បើមាន prisma រួចហើយយកមកប្រើ បើមិនទាន់មានទើបបង្កើតថ្មី
export const prisma = globalForPrisma.prisma ?? new PrismaClient();

if (process.env.NODE_ENV !== "production") {
  globalForPrisma.prisma = prisma;
}
```

---

## ៣. ទាញ និងបន្ថែមទិន្នន័យក្នុង Server Component / Server Action

ដោយសារ Server Component ដំណើរការលើ Server អ្នកអាចហៅ `prisma` ដោយផ្ទាល់បាន៖

```tsx
// app/tasks/page.tsx (Server Component)
import { prisma } from "@/lib/prisma";
import { revalidatePath } from "next/cache";

export default async function TasksPage() {
  // ទាញយក Tasks ទាំងអស់ពី Database តម្រៀបពីថ្មីទៅចាស់
  const tasks = await prisma.task.findMany({
    orderBy: { createdAt: "desc" },
  });

  // Server Action សម្រាប់បង្កើត Task ថ្មីចូល Database
  async function addTask(formData: FormData) {
    "use server";
    const title = formData.get("title") as string;
    if (!title?.trim()) return;

    await prisma.task.create({
      data: { title: title.trim() },
    });

    revalidatePath("/tasks"); // ផ្ទុកទំព័រឡើងវិញដើម្បីបង្ហាញទិន្នន័យថ្មី
  }

  return (
    <main className="mx-auto max-w-xl space-y-6 p-8">
      <h1 className="text-2xl font-bold">បញ្ជី Tasks ពី Database</h1>

      <form action={addTask} className="flex gap-2">
        <input
          name="title"
          placeholder="បន្ថែម Task ថ្មី..."
          className="flex-1 rounded-lg border bg-white px-3 py-2"
        />
        <button type="submit" className="rounded-lg bg-blue-600 px-4 py-2 text-white">
          រក្សាទុក
        </button>
      </form>

      <ul className="space-y-2">
        {tasks.map((task) => (
          <li key={task.id} className="rounded-lg border bg-white p-3">
            {task.done ? "✅" : "⬜"} {task.title}
          </li>
        ))}
      </ul>
    </main>
  );
}
```

---

## តារាងសង្ខេបពាក្យបញ្ជា Prisma និង Methods សំខាន់ៗ

| ពាក្យបញ្ជា / Method | តួនាទី |
| :--- | :--- |
| **`npx prisma init --datasource-provider sqlite`** | បង្កើត Folder `prisma/` និងឯកសារ `.env` |
| **`npx prisma db push`** | បញ្ជូន Model ពី `schema.prisma` ទៅបង្កើតតារាងក្នុង Database |
| **`npx prisma studio`** | បើកកម្មវិធីមើល និងកែទិន្នន័យ Database ក្នុង Browser |
| **`prisma.task.findMany()`** | ទាញយកទិន្នន័យទាំងអស់ |
| **`prisma.task.create({ data })`** | បង្កើតជួរដេក (Record) ថ្មី |
| **`prisma.task.update({ where, data })`** | កែប្រែទិន្នន័យតាមលក្ខខណ្ឌ |
| **`prisma.task.delete({ where })`** | លុបទិន្នន័យតាម `id` |

---

## កំហុសឆ្គងញឹកញាប់ និងគន្លឹះ (Common Mistakes / Tips)

> **Tip:** បន្ទាប់ពីកែប្រែ `prisma/schema.prisma` គ្រប់ពេល កុំភ្លេចដំណើរការ `npx prisma db push` ដើម្បីឱ្យ Database និង TypeScript Types ធ្វើបច្ចុប្បន្នភាពតាម!

- **ហៅ `prisma` នៅក្នុង Client Component (`"use client"`)**: មិនអាចប្រើ Prisma ក្នុង Browser បានទេ ព្រោះវាត្រូវការការតភ្ជាប់ Database លើ Server។ ត្រូវប្រើវាតែក្នុង Server Components, Server Actions, ឬ API Routes ប៉ុណ្ណោះ។
- **ភ្លេចឯកសារ `.env`**: Prisma អាន `DATABASE_URL` ពី `.env` (ឧ. `DATABASE_URL="file:./dev.db"`). កុំ Push ឯកសារ `.env` ឬ `dev.db` ឡើង GitHub ជាសាធារណៈ។

---

## លំហាត់អនុវត្ត

1. ដំឡើង Prisma ក្នុងគម្រោងរបស់អ្នក រួចកំណត់ `model Task` ក្នុង `prisma/schema.prisma` និងរត់ `npx prisma db push`។
2. បង្កើត `lib/prisma.ts` និងទំព័រ `app/tasks/page.tsx` តាមឧទាហរណ៍ខាងលើ។
3. បន្ថែម Task ២ ឬ ៣ តាម Form រួចបិទ Server (`Ctrl + C`) ហើយបើក `npm run dev` ឡើងវិញ — សង្កេតឃើញថាទិន្នន័យមិនបាត់បង់ឡើយ!
4. ដំណើរការ `npx prisma studio` ក្នុង Terminal ដើម្បីមើល និងកែទិន្នន័យក្នុង Browser។
