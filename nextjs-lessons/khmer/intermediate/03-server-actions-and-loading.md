# កម្រិតមធ្យម ០៣: Server Actions, Loading និង Error UI

## 1. Server Actions (`"use server"`)

Server Actions អនុញ្ញាតឱ្យអ្នកដំណើរការអនុគមន៍លើ Server ផ្ទាល់ពី `<form>` ដោយមិនបាច់សរសេរ API route ដោយដៃ!

```tsx
// app/actions.ts
"use server";

export async function createNote(formData: FormData) {
  const title = formData.get("title") as string;
  console.log("បានរក្សាទុកលើ Server:", title);
}
```

ប្រើក្នុង Server Component៖
```tsx
import { createNote } from "./actions";

export default function NoteForm() {
  return (
    <form action={createNote} className="flex gap-2 p-6">
      <input name="title" placeholder="ចំណងជើង Note..." className="border px-3 py-2" />
      <button type="submit" className="bg-blue-600 px-4 py-2 text-white">រក្សាទុក</button>
    </form>
  );
}
```

---

## 2. ឯកសារ UI ពិសេសរបស់ Next.js

នៅក្នុង Folder route ណាមួយ (ដូចជា `app/tasks/`)៖
- `loading.tsx`: បង្ហាញដោយស្វ័យប្រវត្តិពេល Server Component កំពុងទាញទិន្នន័យ។
- `error.tsx`: បង្ហាញដោយស្វ័យប្រវត្តិពេលមាន Error (ត្រូវដាក់ `"use client"`)។
- `not-found.tsx`: បង្ហាញពេលហៅ `notFound()`។

```tsx
// app/tasks/loading.tsx
export default function Loading() {
  return <p className="p-6 text-gray-500">កំពុងផ្ទុក Tasks...</p>;
}
```

## លំហាត់អនុវត្ត
បង្កើត `app/tasks/loading.tsx` និង `app/tasks/not-found.tsx`។
