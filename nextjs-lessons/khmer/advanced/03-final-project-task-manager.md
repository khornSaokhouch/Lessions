# កម្រិតខ្ពស់ ០៣: គម្រោងចុងក្រោយ — Task Manager & Deployment

## ពន្យល់ឱ្យងាយយល់

សូមអបអរសាទរ! នៅក្នុងមេរៀនចុងក្រោយនេះ យើងនឹងបូកបញ្ចូលជំនាញទាំងអស់ដែលអ្នកបានរៀន — **Components, Tailwind CSS, State, API Routes, និង Metadata** — ដើម្បីបង្កើតកម្មវិធី **Task Manager** ពេញលេញមួយ ហើយបង្ហោះវាទៅលើអ៊ីនធឺណិត (**Deployment**)៖
- **Full-Stack Flow**: អ្នកប្រើវាយ Task ក្នុង Client Component (`TaskManager.tsx`) → ផ្ញើសំណើទៅ Backend (`/api/tasks`) → Server រក្សាទុក និងត្រឡប់ទិន្នន័យថ្មីមកបង្ហាញលើអេក្រង់។
- **Deployment (Vercel)**: ប្រៀបដូចជា **ការបើកសម្ពោធហាងរបស់អ្នកជាសាធារណៈ**។ Vercel គឺជាអ្នកបង្កើត Next.js ផ្ទាល់ ដូច្នេះការបង្ហោះគម្រោង Next.js ទៅ Vercel គឺលឿន ស្រួល និងឥតគិតថ្លៃសម្រាប់គម្រោងផ្ទាល់ខ្លួន។

---

## ១. បង្កើត Component គ្រប់គ្រង Tasks (`components/TaskManager.tsx`)

Component នេះប្រើ `useState` និង `useEffect` ដើម្បីទំនាក់ទំនងជាមួយ `/api/tasks` (ដែលយើងបានបង្កើតក្នុងមេរៀនកម្រិតមធ្យម ០២)៖

```tsx
// components/TaskManager.tsx
"use client";

import { useEffect, useState } from "react";
import type { Task } from "@/app/api/tasks/route";

export default function TaskManager() {
  const [tasks, setTasks] = useState<Task[]>([]);
  const [title, setTitle] = useState("");
  const [loading, setLoading] = useState(true);

  // ទាញយកបញ្ជី Tasks ទាំងអស់ពី API
  const loadTasks = async () => {
    try {
      const res = await fetch("/api/tasks");
      const data = await res.json();
      setTasks(data);
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    loadTasks();
  }, []);

  // បន្ថែម Task ថ្មី (POST)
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

  // ប្តូរស្ថានភាព រួចរាល់ / មិនទាន់រួច (PATCH)
  const toggleTask = async (id: number) => {
    await fetch("/api/tasks", {
      method: "PATCH",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ id }),
    });
    loadTasks();
  };

  // លុប Task (DELETE)
  const deleteTask = async (id: number) => {
    await fetch("/api/tasks", {
      method: "DELETE",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ id }),
    });
    loadTasks();
  };

  if (loading) {
    return <p className="py-6 text-center text-gray-500">កំពុងផ្ទុក Tasks...</p>;
  }

  return (
    <div className="space-y-6">
      <form onSubmit={addTask} className="flex gap-2">
        <input
          value={title}
          onChange={(e) => setTitle(e.target.value)}
          placeholder="តើអ្នកត្រូវធ្វើអ្វីខ្លះថ្ងៃនេះ?"
          className="flex-1 rounded-lg border bg-white px-4 py-2 focus:outline-blue-500"
        />
        <button
          type="submit"
          className="rounded-lg bg-blue-600 px-5 py-2 font-medium text-white hover:bg-blue-700"
        >
          បន្ថែម
        </button>
      </form>

      {tasks.length === 0 ? (
        <p className="text-center text-gray-500">មិនទាន់មានការងារនៅឡើយទេ។</p>
      ) : (
        <ul className="space-y-2">
          {tasks.map((task) => (
            <li
              key={task.id}
              className="flex items-center justify-between rounded-lg border bg-white p-4 shadow-sm"
            >
              <button
                onClick={() => toggleTask(task.id)}
                className={`text-left ${
                  task.done ? "text-gray-400 line-through" : "text-gray-800"
                }`}
              >
                {task.done ? "✅ " : "⬜ "} {task.title}
              </button>
              <button
                onClick={() => deleteTask(task.id)}
                className="text-sm font-medium text-red-600 hover:underline"
              >
                លុប
              </button>
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

---

## ២. បង្ហាញលើទំព័រដើម និងកំណត់ Metadata (`app/page.tsx` & `app/layout.tsx`)

```tsx
// app/page.tsx
import TaskManager from "@/components/TaskManager";

export default function HomePage() {
  return (
    <main className="mx-auto max-w-2xl p-8">
      <h1 className="mb-6 text-3xl font-bold text-slate-900">
        កម្មវិធីគ្រប់គ្រងការងារ (Task Manager)
      </h1>
      <TaskManager />
    </main>
  );
}
```

កំណត់ Metadata ក្នុង `app/layout.tsx`៖

```ts
// app/layout.tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "My Task Manager | Next.js",
  description: "កម្មវិធីគ្រប់គ្រងការងារសាងសង់ដោយ Next.js App Router",
};
```

---

## ៣. ការត្រួតពិនិត្យ Build និង Deploy ទៅ Vercel

មុនពេលបង្ហោះទៅអ៊ីនធឺណិត សូមសាកល្បង Build ក្នុងម៉ាស៊ីនជាមុនសិនដើម្បីប្រាកដថាគ្មាន Error៖

1. **សាកល្បង Production Build**:
   ```bash
   npm run build
   ```
2. **Push កូដទៅ GitHub**: បង្កើត Repository ថ្មីលើ GitHub ហើយ Push កូដគម្រោងរបស់អ្នកឡើង។
3. **Deploy លើ Vercel**:
   - ចូលទៅកាន់ [vercel.com](https://vercel.com) ហើយចុច **Sign Up / Login with GitHub**។
   - ចុច **Add New Project** → ជ្រើសរើស Repository របស់អ្នក → ចុច **Deploy**។
   - រង់ចាំប្រហែល ១-២ នាទី នោះអ្នកនឹងទទួលបាន URL សាធារណៈ (ឧ. `https://my-task-manager.vercel.app`)!

---

## សេចក្តីសង្ខេបដំណើរការគម្រោងពេញលេញ

- **UI & Interactivity**: `TaskManager.tsx` (`"use client"`) គ្រប់គ្រង Form និងបញ្ជី។
- **Backend API**: `app/api/tasks/route.ts` ទទួល `GET`, `POST`, `PATCH`, និង `DELETE`។
- **SEO**: `metadata` ក្នុង `app/layout.tsx` ជួយឱ្យ Google និង Browser ស្គាល់ឈ្មោះកម្មវិធី។
- **Production Check**: `npm run build` ពិនិត្យ TypeScript និងកូដទាំងអស់មុន Deploy។

---

## កំហុសឆ្គងញឹកញាប់ និងគន្លឹះ (Common Mistakes / Tips)

> **Tip:** ប្រើ `npm run build` ក្នុង Terminal មុនពេល Push ទៅ GitHub ជានិច្ច! ជួនកាលកូដដំណើរការធម្មតាក្នុង `npm run dev` ប៉ុន្តែអាចមាន TypeScript Error ពេល Build សម្រាប់ Production។

- **ភ្លេចកំណត់ Environment Variables លើ Vercel**: ប្រសិនបើគម្រោងរបស់អ្នកប្រើ Database (ដូចជា PostgreSQL ជាមួយ `DATABASE_URL`) កុំភ្លេចបញ្ចូល Environment Variables ទាំងនោះក្នុង **Settings → Environment Variables** នៅលើ Vercel។
- **SQLite លើ Serverless (Vercel)**: SQLite (`file:./dev.db`) មិនរក្សាទុកទិន្នន័យជាប់លាប់លើ Vercel Serverless ទេ។ សម្រាប់គម្រោងពិតលើ Vercel គួរប្រើ Cloud Database ដូចជា **Neon**, **Supabase**, ឬ **Vercel Postgres** ជាមួយ Prisma។

---

## លំហាត់អនុវត្ត

1. បង្កើត `components/TaskManager.tsx` ហើយដាក់ចូលក្នុង `app/page.tsx` ដើម្បីសាកល្បងបន្ថែម ធីករួចរាល់ និងលុប Tasks។
2. បន្ថែមមុខងារបង្ហាញចំនួន Tasks ដែលនៅសល់ (ឧ. `នៅសល់ 2 ការងារមិនទាន់ធ្វើ`) នៅខាងលើបញ្ជី។
3. ដំណើរការ `npm run build` ក្នុង Terminal ដើម្បីប្រាកដថាគម្រោង Build ដោយគ្មាន Error។
4. Push គម្រោងទៅ GitHub ហើយសាកល្បង Deploy នៅលើ Vercel ដើម្បីទទួលបាន Link ប្រើប្រាស់ពិតប្រាកដ!
