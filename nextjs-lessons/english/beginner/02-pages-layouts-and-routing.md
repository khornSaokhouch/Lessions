# Beginner 02: Pages, Layouts & Routing

In Next.js App Router, **folders = URLs**.

## 1. File-Based Routing

| File Path | URL |
| :--- | :--- |
| `app/page.tsx` | `http://localhost:3000/` |
| `app/about/page.tsx` | `http://localhost:3000/about` |
| `app/contact/page.tsx` | `http://localhost:3000/contact` |

Create `app/about/page.tsx`:
```tsx
export default function AboutPage() {
  return (
    <main className="p-10">
      <h1 className="text-2xl font-bold">About Me</h1>
      <p className="mt-2">This is my About page.</p>
    </main>
  );
}
```

---

## 2. Navigation with `<Link>`

Use `<Link>` from `next/link` for instant navigation without full page reloads:
```tsx
import Link from "next/link";

export default function Home() {
  return (
    <nav className="flex gap-4 p-6">
      <Link href="/" className="text-blue-600 underline">Home</Link>
      <Link href="/about" className="text-blue-600 underline">About</Link>
    </nav>
  );
}
```

---

## 3. Shared Layouts (`app/layout.tsx`)

Put a shared Navbar or Footer in `app/layout.tsx`. `{children}` renders whichever `page.tsx` is active.

---

## 4. Dynamic Routes (`[id]`)

Create `app/tasks/[id]/page.tsx` to handle `/tasks/1`, `/tasks/42`, etc.:
```tsx
export default async function TaskDetailPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  return <h1 className="p-10 text-2xl font-bold">Task #{id}</h1>;
}
```

## Mini Exercise
Create `/about` and `/tasks/[id]`, then add navigation links in `app/layout.tsx`.
