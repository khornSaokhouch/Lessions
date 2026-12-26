# កម្រិតមធ្យម ០៣: Server Actions, Loading និង Error UI

## ពន្យល់ឱ្យងាយយល់

1. **Server Actions (`"use server"`)**: ជាធម្មតា ពេលចង់ផ្ញើទិន្នន័យពី Form ទៅ Server អ្នកត្រូវបង្កើត API Route (`/api/...`) ហើយសរសេរ `fetch()` ពី Client។ ប៉ុន្តែជាមួយ **Server Actions** អ្នកគ្រាន់តែសរសេរអនុគមន៍មួយដែលមាន `"use server"` ហើយភ្ជាប់វាទៅ `<form action={...}>` ដោយផ្ទាល់ — ប្រៀបដូចជា **បំពង់បញ្ជូនផ្ទាល់ពីតុអាហារទៅផ្ទះបាយ** ដោយមិនបាច់ហៅអ្នករត់តុ (API Route) ឡើយ!
2. **ឯកសារ UI ពិសេសរបស់ Next.js**:
   - **`loading.tsx`**: ប្រៀបដូចជា **ស្លាក "សូមរង់ចាំបន្តិច..."** ដែលបង្ហាញដោយស្វ័យប្រវត្តិខណៈពេលទំព័រកំពុងទាញទិន្នន័យពី Server។
   - **`error.tsx`**: ប្រៀបដូចជា **បន្ទប់សង្គ្រោះបន្ទាន់** ដែលចាប់យកកំហុស (Error) កុំឱ្យគេហទំព័រទាំងមូលគាំង និងអនុញ្ញាតឱ្យអ្នកប្រើចុច "សាកល្បងម្តងទៀត"។
   - **`not-found.tsx`**: ប្រៀបដូចជា **ផ្លាក "រកមិនឃើញទំព័រនេះទេ (404)"** ដែលបង្ហាញពេលរកទិន្នន័យមិនឃើញ។

---

## ១. ការប្រើប្រាស់ Server Actions (`"use server"`)

បង្កើតឯកសារ `app/actions.ts` សម្រាប់ដំណើរការលើ Server៖

```tsx
// app/actions.ts
"use server"; // កំណត់ថាអនុគមន៍ទាំងអស់ក្នុងឯកសារនេះដំណើរការលើ Server ផ្ទាល់

import { revalidatePath } from "next/cache";

export async function createNote(formData: FormData) {
  // ទាញយកតម្លៃពី <input name="title" />
  const title = formData.get("title") as string;

  if (!title || !title.trim()) {
    return;
  }

  // នៅទីនេះអ្នកអាចរក្សាទុកចូល Database ដោយផ្ទាល់បាន!
  console.log("បានរក្សាទុកលើ Server:", title.trim());

  // ប្រាប់ Next.js ឱ្យផ្ទុកទិន្នន័យទំព័រ /notes ឡើងវិញ
  revalidatePath("/notes");
}
```

យក Server Action ទៅប្រើក្នុង `<form>` នៅក្នុង Server Component (`app/notes/page.tsx`)៖

```tsx
// app/notes/page.tsx
import { createNote } from "../actions";

export default function NotesPage() {
  return (
    <main className="mx-auto max-w-lg p-8">
      <h1 className="text-2xl font-bold">កំណត់ត្រាថ្មី (Server Action)</h1>

      {/* ហៅ Server Action ផ្ទាល់តាម action={createNote} */}
      <form action={createNote} className="mt-4 flex gap-2">
        <input
          type="text"
          name="title"
          required
          placeholder="សរសេរចំណងជើង Note..."
          className="flex-1 rounded-lg border bg-white px-3 py-2"
        />
        <button
          type="submit"
          className="rounded-lg bg-blue-600 px-4 py-2 text-white hover:bg-blue-700"
        >
          រក្សាទុក
        </button>
      </form>
    </main>
  );
}
```

---

## ២. ការបង្កើត `loading.tsx`, `error.tsx` និង `not-found.tsx`

ដាក់ឯកសារទាំងនេះនៅក្នុង Folder route ណាមួយ (ឧទាហរណ៍ `app/tasks/`)៖

```tsx
// app/tasks/loading.tsx — បង្ហាញស្វ័យប្រវត្តិពេល page.tsx កំពុង await ទិន្នន័យ
export default function Loading() {
  return (
    <div className="p-8 text-center">
      <p className="animate-pulse text-lg text-gray-500">
        កំពុងផ្ទុកទិន្នន័យ Tasks សូមរង់ចាំ...
      </p>
    </div>
  );
}
```

```tsx
// app/tasks/error.tsx — ត្រូវតែជា Client Component ("use client") ជានិច្ច!
"use client";

export default function Error({
  error,
  reset,
}: {
  error: Error;
  reset: () => void;
}) {
  return (
    <div className="mx-auto max-w-md rounded-xl border border-red-200 bg-red-50 p-6 text-center">
      <h2 className="text-lg font-bold text-red-700">មានបញ្ហាបច្ចេកទេស!</h2>
      <p className="mt-2 text-sm text-red-600">{error.message}</p>
      <button
        onClick={() => reset()} // សាកល្បង Render ទំព័រឡើងវិញ
        className="mt-4 rounded-lg bg-red-600 px-4 py-2 text-sm text-white"
      >
        សាកល្បងម្តងទៀត
      </button>
    </div>
  );
}
```

```tsx
// app/tasks/not-found.tsx — បង្ហាញពេលហៅ notFound() ក្នុង page.tsx
import Link from "next/link";

export default function NotFound() {
  return (
    <div className="p-10 text-center">
      <h2 className="text-2xl font-bold">រកមិនឃើញ Task នេះទេ (404)</h2>
      <Link href="/" className="mt-4 inline-block text-blue-600 underline">
        ត្រឡប់ទៅទំព័រដើម
      </Link>
    </div>
  );
}
```

---

## តារាងសង្ខេបឯកសារពិសេសក្នុង App Router

| ឯកសារ | តួនាទី | ប្រភេទ Component |
| :--- | :--- | :--- |
| **`actions.ts` (`"use server"`)** | អនុគមន៍ដំណើរការលើ Server សម្រាប់ Form ឬ Mutation | Server Only |
| **`loading.tsx`** | UI បង្ហាញពេលកំពុងទាញទិន្នន័យ (Streaming) | Server ឬ Client |
| **`error.tsx`** | ចាប់ Error ក្នុង Route Segment និងផ្តល់ប៊ូតុង `reset()` | **ត្រូវតែជា Client (`"use client"`)** |
| **`not-found.tsx`** | UI បង្ហាញពេលហៅ `notFound()` ពី `next/navigation` | Server ឬ Client |

---

## កំហុសឆ្គងញឹកញាប់ និងគន្លឹះ (Common Mistakes / Tips)

> **Tip:** ក្នុង `<form action={serverAction}>` កុំភ្លេចដាក់ attribute `name="..."` នៅលើ `<input>` ជានិច្ច (ឧ. `name="title"`) ព្រោះ `formData.get("title")` ទាញយកតម្លៃតាមរយៈ `name` នេះ!

- **ភ្លេច `"use client"` ក្នុង `error.tsx`**: Next.js តម្រូវឱ្យ `error.tsx` ជា Client Component ជានិច្ច បើមិនដាក់ `"use client";` វានឹងបង្ហាញ Error ពេល Build។
- **ភ្លេច `revalidatePath()` ក្រោយ Server Action**: ប្រសិនបើអ្នករក្សាទុកទិន្នន័យថ្មីលើ Server ហើយទំព័រមិនបង្ហាញទិន្នន័យថ្មីភ្លាមៗទេ សូមហៅ `revalidatePath("/your-route")` នៅចុង Server Action។

---

## លំហាត់អនុវត្ត

1. បង្កើត `app/actions.ts` ជាមួយ Server Action `createNote` និងទំព័រ `app/notes/page.tsx`។
2. សាកល្បងវាយអក្សរចូល Form ហើយចុច Submit រួចពិនិត្យមើល Terminal (កន្លែង `npm run dev`) ដើម្បីឃើញសារ `console.log` ដែលរត់លើ Server។
3. បង្កើត `app/tasks/loading.tsx`, `app/tasks/error.tsx`, និង `app/tasks/not-found.tsx`។
4. ក្នុង `app/tasks/[id]/page.tsx` សាកល្បងហៅ `if (id === "0") notFound();` (import `notFound` ពី `next/navigation`) ហើយបើក `/tasks/0` ដើម្បីមើលទំព័រ `not-found.tsx`។
