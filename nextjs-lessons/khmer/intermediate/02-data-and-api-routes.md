# កម្រិតមធ្យម ០២: ទិន្នន័យ និង API Routes

## ពន្យល់ឱ្យងាយយល់

ស្រមៃថាគេហទំព័ររបស់អ្នកគឺជា **ភោជនីយដ្ឋានមួយ**៖
- **Frontend (Browser)** គឺជា **តុអាហារ** ដែលភ្ញៀវអង្គុយមើលម៉ឺនុយ និងកម្ម៉ង់ម្ហូប។
- **Backend / API Route (`route.ts`)** គឺជា **បង្អួចទទួលកម្ម៉ង់ និងផ្ទះបាយ**។ ភ្ញៀវមិនអាចដើរចូលផ្ទះបាយដោយផ្ទាល់បានទេ តែពួកគេអាចផ្ញើសំណើតាម **API** (ជាទម្រង់ JSON)។
- **HTTP Methods** គឺជាប្រភេទសំណើដែលផ្ញើទៅ API៖
  - `GET`: សុំមើលទិន្នន័យ (ឧ. សុំមើលបញ្ជី Tasks)
  - `POST`: បង្កើតទិន្នន័យថ្មី (ឧ. បន្ថែម Task ថ្មី)
  - `PATCH`: កែប្រែទិន្នន័យខ្លះ (ឧ. ប្តូរស្ថានភាព Task ទៅជា "រួចរាល់")
  - `DELETE`: លុបទិន្នន័យ

នៅក្នុង Next.js App Router អ្នកអាចបង្កើត Backend API នៅក្នុងគម្រោងតែមួយដោយគ្រាន់តែបង្កើតឯកសារ `route.ts` នៅក្នុង `app/api/.../`។

---

## ១. បង្កើត API Route (`app/api/tasks/route.ts`)

បង្កើតឯកសារ `app/api/tasks/route.ts` ដើម្បីគ្រប់គ្រង CRUD (Create, Read, Update, Delete)៖

```ts
// app/api/tasks/route.ts -> URL: http://localhost:3000/api/tasks
import { NextResponse } from "next/server";

export type Task = {
  id: number;
  title: string;
  done: boolean;
};

// ទិន្នន័យបណ្តោះអាសន្នក្នុង Memory (មុនពេលប្រើ Database ក្នុងមេរៀនកម្រិតខ្ពស់)
let tasks: Task[] = [
  { id: 1, title: "រៀនបង្កើត API Routes", done: false },
  { id: 2, title: "សាកល្បង fetch ទិន្នន័យ", done: true },
];

// ១. GET: ទាញយកបញ្ជី Tasks ទាំងអស់
export async function GET() {
  return NextResponse.json(tasks);
}

// ២. POST: បង្កើត Task ថ្មី
export async function POST(request: Request) {
  const body = await request.json();

  // ពិនិត្យភាពត្រឹមត្រូវនៃទិន្នន័យ (Validation)
  if (!body.title || !body.title.trim()) {
    return NextResponse.json(
      { error: "សូមបញ្ចូលចំណងជើង Task" },
      { status: 400 }
    );
  }

  const newTask: Task = {
    id: Date.now(),
    title: body.title.trim(),
    done: false,
  };

  tasks.push(newTask);
  return NextResponse.json(newTask, { status: 201 });
}

// ៣. PATCH: ប្តូរស្ថានភាព done របស់ Task
export async function PATCH(request: Request) {
  const { id } = await request.json();
  tasks = tasks.map((t) => (t.id === id ? { ...t, done: !t.done } : t));
  return NextResponse.json({ success: true });
}

// ៤. DELETE: លុប Task តាម id
export async function DELETE(request: Request) {
  const { id } = await request.json();
  tasks = tasks.filter((t) => t.id !== id);
  return NextResponse.json({ success: true });
}
```

---

## ២. ការហៅ API ពី Client Component ដោយប្រើ `fetch()`

អ្នកអាចហៅ API របស់អ្នកពី Client Component ដើម្បីបង្ហាញ ឬបញ្ជូនទិន្នន័យ៖

```tsx
// components/TaskFetcher.tsx
"use client";

import { useEffect, useState } from "react";
import type { Task } from "@/app/api/tasks/route";

export default function TaskFetcher() {
  const [tasks, setTasks] = useState<Task[]>([]);

  // ទាញទិន្នន័យពេល Component បង្ហាញលើកដំបូង
  useEffect(() => {
    async function load() {
      const res = await fetch("/api/tasks");
      const data = await res.json();
      setTasks(data);
    }
    load();
  }, []);

  // ឧទាហរណ៍ការផ្ញើ POST Request ដើម្បីបង្កើត Task ថ្មី
  const addSampleTask = async () => {
    const res = await fetch("/api/tasks", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ title: "Task ថ្មីពី Client" }),
    });
    if (res.ok) {
      const created: Task = await res.json();
      setTasks((prev) => [...prev, created]);
    }
  };

  return (
    <div className="space-y-4">
      <button
        onClick={addSampleTask}
        className="rounded-lg bg-blue-600 px-4 py-2 text-white"
      >
        + បន្ថែម Task សាកល្បង
      </button>
      <ul className="space-y-2">
        {tasks.map((task) => (
          <li key={task.id} className="rounded border bg-white p-3">
            {task.done ? "✅" : "⬜"} {task.title}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

---

## តារាងសង្ខេប HTTP Methods និង Status Codes

| Method / Status | អត្ថន័យ |
| :--- | :--- |
| **`GET`** | ទាញយកទិន្នន័យ (Read) |
| **`POST`** | បង្កើតទិន្នន័យថ្មី (Create) |
| **`PATCH` / `PUT`** | កែប្រែទិន្នន័យដែលមានស្រាប់ (Update) |
| **`DELETE`** | លុបទិន្នន័យ (Delete) |
| **`200 OK` / `201 Created`** | ជោគជ័យ / បង្កើតថ្មីបានជោគជ័យ |
| **`400 Bad Request`** | ទិន្នន័យដែលផ្ញើមកមិនត្រឹមត្រូវ ឬខ្វះព័ត៌មាន |

---

## កំហុសឆ្គងញឹកញាប់ និងគន្លឹះ (Common Mistakes / Tips)

> **Tip:** អ្នកអាចសាកល្បង `GET` API Route ដោយផ្ទាល់ក្នុង Browser ដោយចូលទៅកាន់ `http://localhost:3000/api/tasks` ដើម្បីមើលទិន្នន័យ JSON!

- **បង្កើត `page.tsx` និង `route.ts` ក្នុង Folder តែមួយ**: Next.js មិនអនុញ្ញាតឱ្យមានទាំង `page.tsx` និង `route.ts` នៅក្នុង Folder ជាមួយគ្នាទេ ព្រោះវានឹងប៉ះទង្គិច URL គ្នា។ ដូច្នេះត្រូវដាក់ API Routes នៅក្នុង `app/api/` ជានិច្ច។
- **ភ្លេច `headers: { "Content-Type": "application/json" }`**: ពេលផ្ញើ `POST`, `PATCH`, ឬ `DELETE` ជាមួយ `JSON.stringify(...)` កុំភ្លេចដាក់ Header នេះដើម្បីឱ្យ Server ដឹងថាទិន្នន័យជា JSON។
- **ទិន្នន័យបាត់ពេល Restart Server**: ដោយសារ `let tasks = [...]` រក្សាទុកក្នុង Memory (RAM) វានឹងត្រឡប់ទៅដើមវិញពេល Restart Server។ ក្នុងមេរៀនកម្រិតខ្ពស់ យើងនឹងប្តូរទៅប្រើ Database ពិតប្រាកដ (Prisma)។

---

## លំហាត់អនុវត្ត

1. បង្កើត `app/api/tasks/route.ts` តាមកូដខាងលើ។
2. បើក `http://localhost:3000/api/tasks` ក្នុង Browser ដើម្បីពិនិត្យមើល JSON ដែលត្រឡប់មកវិញ។
3. បង្កើត `components/TaskFetcher.tsx` ហើយយកវាទៅដាក់ក្នុង `app/page.tsx`។
4. ចុចប៊ូតុង "+ បន្ថែម Task សាកល្បង" ហើយ Refresh ទំព័រដើម្បីមើលថា Task ថ្មីនៅតែបង្ហាញពី API។
