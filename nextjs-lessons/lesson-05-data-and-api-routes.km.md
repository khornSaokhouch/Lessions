# មេរៀនទី ៥: ទិន្នន័យ និង API Routes

ឥឡូវនេះ បើអ្នក Refresh Browser នោះ `useState` នឹងបាត់ទិន្នន័យវិញ!
ដើម្បីរក្សាទុក និងទាញទិន្នន័យ កម្មវិធីវេបសាយត្រូវទាក់ទងជាមួយ **Backend API**។ Next.js អនុញ្ញាតឱ្យអ្នកបង្កើត Backend API នៅក្នុង **គម្រោងតែមួយ**។

---

## 1. ការបង្កើត API Route (`route.ts`)

នៅក្នុង `app/api/` រាល់ឯកសារដែលឈ្មោះ `route.ts` នឹងក្លាយជា Backend endpoint!

| ទីតាំងឯកសារ | API URL |
| :--- | :--- |
| `app/api/hello/route.ts` | `http://localhost:3000/api/hello` |
| `app/api/tasks/route.ts` | `http://localhost:3000/api/tasks` |

### ឧទាហរណ៍: `app/api/hello/route.ts`
```ts
import { NextResponse } from "next/server";

export async function GET() {
  return NextResponse.json({ message: "សួស្តីពី Next.js API!" });
}
```
សាកចូល `http://localhost:3000/api/hello` ក្នុង Browser អ្នកនឹងឃើញ JSON៖
```json
{ "message": "សួស្តីពី Next.js API!" }
```

---

## 2. បង្កើត Tasks API (`GET` & `POST`)

បង្កើត `app/api/tasks/route.ts` ដើម្បីទុក Tasks ក្នុង Memory (ពេលក្រោយអ្នកអាចប្តូរទៅ Database ពិតដូចជា PostgreSQL, SQLite ឬ MongoDB)៖

```ts
import { NextResponse } from "next/server";

export type Task = {
  id: number;
  title: string;
  done: boolean;
};

// កន្លែងផ្ទុកបណ្តោះអាសន្ន (បាត់វិញពេល Server restart)
let tasks: Task[] = [
  { id: 1, title: "បញ្ចប់មេរៀនទី ៥", done: false },
  { id: 2, title: "បង្កើតគម្រោងចុងក្រោយ", done: false },
];

// GET /api/tasks -> ទាញយក Tasks ទាំងអស់
export async function GET() {
  return NextResponse.json(tasks);
}

// POST /api/tasks -> បង្កើត Task ថ្មី
export async function POST(request: Request) {
  const body = await request.json();

  if (!body.title || !body.title.trim()) {
    return NextResponse.json({ error: "ត្រូវការចំណងជើង (Title is required)" }, { status: 400 });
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

## 3. ការហៅ API ពី Frontend (`fetch`)

នៅក្នុង Client Component អ្នកអាចហៅ `/api/tasks` ដោយប្រើ `fetch()`៖

```tsx
// ទាញយក Tasks (GET)
const res = await fetch("/api/tasks");
const data = await res.json();

// បង្កើត Task ថ្មី (POST)
const res = await fetch("/api/tasks", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ title: "ទិញទឹកដោះគោ" }),
});
const createdTask = await res.json();
```

---

## លំហាត់អនុវត្ត (Mini Exercise)

1. បង្កើត `app/api/tasks/route.ts` ដែលមាន `GET` និង `POST`។
2. បើក `http://localhost:3000/api/tasks` ក្នុង Browser ដើម្បីមើលទិន្នន័យ JSON!
3. បន្ថែម៖ សាកបន្ថែម `DELETE` handler ក្នុង `app/api/tasks/route.ts` ដែលអាន `{ id }` ពី `await request.json()` ហើយលុប Task នោះចេញពី `tasks`។
