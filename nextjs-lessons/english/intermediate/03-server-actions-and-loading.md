# Intermediate 03: Server Actions, Loading & Error UI

## In Simple Words

Normally, when a user submits a form, you have to:
1. Write a Client Component with `onSubmit`, `e.preventDefault()`, and `fetch("/api/...")`.
2. Write an API Route (`route.ts`) to receive the request.

**Server Actions (`"use server"`)** skip the middleman. They let you write a normal TypeScript function that runs securely on the server, and pass it directly to `<form action={myServerAction}>`—no manual `fetch()` or `api/` route required!

Meanwhile, Next.js also gives you three special filenames—`loading.tsx`, `error.tsx`, and `not-found.tsx`—that automatically handle waiting, crashes, and missing pages for any route folder.

---

## Step-by-Step Code Examples

### 1. Writing a Server Action (`app/actions.ts`)

Create a file with `"use server";` at the top. After saving data on the server, call `revalidatePath()` so Next.js refreshes the page with the latest data:

```ts
// app/actions.ts
"use server";

import { revalidatePath } from "next/cache";

export async function createNote(formData: FormData) {
  // Read the input's `name="title"` attribute from FormData
  const title = formData.get("title")?.toString().trim();

  if (!title) {
    throw new Error("Note title cannot be empty.");
  }

  // In a real app, you would save `title` to your database here
  console.log("Saved note on the server:", title);

  // Tell Next.js to refresh the /notes page data
  revalidatePath("/notes");
}
```

---

### 2. Using the Server Action in a Form (`app/notes/page.tsx`)

Notice that `NoteForm` doesn't even need `"use client"`!

```tsx
// app/notes/page.tsx
import { createNote } from "@/app/actions";

export default function NotesPage() {
  return (
    <main className="mx-auto max-w-xl p-8">
      <h1 className="text-2xl font-bold">Quick Notes</h1>

      {/* Pass the Server Action directly to `action` */}
      <form action={createNote} className="mt-4 flex gap-2">
        <input
          name="title"
          required
          placeholder="Write a note..."
          className="flex-1 rounded-lg border bg-white px-3 py-2"
        />
        <button
          type="submit"
          className="rounded-lg bg-blue-600 px-4 py-2 font-medium text-white hover:bg-blue-700"
        >
          Save
        </button>
      </form>
    </main>
  );
}
```

---

### 3. Automatic Loading & Error UI (`loading.tsx` & `error.tsx`)

Drop these special files inside any route folder (such as `app/tasks/`):

```tsx
// app/tasks/loading.tsx
// Automatically shown while app/tasks/page.tsx is awaiting data on the server
export default function Loading() {
  return (
    <div className="mx-auto max-w-2xl p-8">
      <div className="h-8 w-48 animate-pulse rounded bg-gray-200" />
      <div className="mt-4 h-20 animate-pulse rounded-lg bg-gray-200" />
    </div>
  );
}
```

```tsx
// app/tasks/error.tsx
"use client"; // Error boundaries MUST be Client Components!

export default function ErrorPage({
  error,
  reset,
}: {
  error: Error;
  reset: () => void;
}) {
  return (
    <div className="mx-auto max-w-xl p-8 text-center">
      <h2 className="text-xl font-bold text-red-600">Something went wrong!</h2>
      <p className="mt-2 text-sm text-gray-600">{error.message}</p>
      <button
        onClick={() => reset()}
        className="mt-4 rounded-lg bg-gray-900 px-4 py-2 text-sm text-white"
      >
        Try Again
      </button>
    </div>
  );
}
```

---

## Special App Router Files Quick Reference

| File / Directive | Must Be Client? | Purpose |
| :--- | :--- | :--- |
| `"use server";` | No (Server only) | Marks a function as a Server Action callable from forms or Client Components. |
| `loading.tsx` | No | Instant fallback UI (like a skeleton loader) while `page.tsx` loads data. |
| `error.tsx` | **Yes (`"use client"`)** | Catches runtime errors in that route segment and provides a `reset()` retry button. |
| `not-found.tsx` | No | Custom 404 UI shown when you call `notFound()` from `next/navigation`. |

---

## Common Mistakes / Tips

- **Forgetting `"use client";` in `error.tsx`:** React Error Boundaries only work on the client. If you omit `"use client";` in `error.tsx`, Next.js will throw a build error.
- **Forgetting the `name` attribute on `<input>` in Server Action forms:** `formData.get("title")` only works if your `<input>` has `name="title"`.
- **Forgetting `revalidatePath()`:** If your Server Action updates data and the page still shows old data, call `revalidatePath("/your-route")` at the end of the action.

> **Tip:** Want to show a `"Saving..."` spinner on your submit button inside a Server Action form? Create a small Client Component button that calls `const { pending } = useFormStatus()` from `react-dom` and disables itself while `pending` is `true`!

---

## Mini Exercise

1. Create `app/actions.ts` with a `createNote` Server Action and wire it up to a form in `app/notes/page.tsx`.
2. Create `app/notes/loading.tsx` with a simple loading skeleton or `"Loading notes..."` message.
3. Create `app/notes/not-found.tsx` with a friendly `"Page not found"` message and a `<Link href="/">` back home.
4. Submit the form at `http://localhost:3000/notes` and check your terminal to see `"Saved note on the server: ..."` printed!
