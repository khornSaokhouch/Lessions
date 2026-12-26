# Intermediate 03: Server Actions, Loading & Error UI

## 1. Server Actions (`"use server"`)

Server Actions let you run server-side functions directly from a `<form>` without manually writing an API route!

```tsx
// app/actions.ts
"use server";

export async function createNote(formData: FormData) {
  const title = formData.get("title") as string;
  console.log("Saved on server:", title);
}
```

Use it in a Server Component:
```tsx
import { createNote } from "./actions";

export default function NoteForm() {
  return (
    <form action={createNote} className="flex gap-2 p-6">
      <input name="title" placeholder="Note title..." className="border px-3 py-2" />
      <button type="submit" className="bg-blue-600 px-4 py-2 text-white">Save</button>
    </form>
  );
}
```

---

## 2. Special Next.js UI Files

Inside any route folder (like `app/tasks/`):
- `loading.tsx`: Automatically shown while a Server Component is fetching data.
- `error.tsx`: Automatically shown if an error occurs (must be `"use client"`).
- `not-found.tsx`: Shown when `notFound()` is called.

```tsx
// app/tasks/loading.tsx
export default function Loading() {
  return <p className="p-6 text-gray-500">Loading tasks...</p>;
}
```

## Mini Exercise
Create `app/tasks/loading.tsx` and `app/tasks/not-found.tsx` to handle loading and missing pages cleanly.
