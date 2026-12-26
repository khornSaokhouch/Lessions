# Lesson 2: Pages, Layouts & Routing

In Next.js (App Router), **folders = URLs**. You don't need any extra routing library!

---

## 1. File-Based Routing

Every folder inside `app/` that has a `page.tsx` file becomes a web page:

| File Path | Browser URL |
| :--- | :--- |
| `app/page.tsx` | `http://localhost:3000/` |
| `app/about/page.tsx` | `http://localhost:3000/about` |
| `app/contact/page.tsx` | `http://localhost:3000/contact` |
| `app/blog/first-post/page.tsx` | `http://localhost:3000/blog/first-post` |

### Example: Creating an About Page
Create a file at `app/about/page.tsx`:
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
Now visit `http://localhost:3000/about`!

---

## 2. Navigating Between Pages with `<Link>`

In normal HTML, you use `<a href="/about">`.
In Next.js, use **`<Link>`** from `next/link` because it switches pages **instantly without reloading the whole browser**:

```tsx
import Link from "next/link";

export default function Home() {
  return (
    <main className="p-10">
      <h1 className="text-3xl font-bold">Home Page</h1>
      <nav className="mt-4 flex gap-4">
        <Link href="/about" className="text-blue-600 underline">
          Go to About
        </Link>
        <Link href="/contact" className="text-blue-600 underline">
          Go to Contact
        </Link>
      </nav>
    </main>
  );
}
```

---

## 3. Shared Layouts (`layout.tsx`)

What if you want a **Navbar** and **Footer** to appear on *every* page?
Put them in `app/layout.tsx`!

`children` is a placeholder where Next.js inserts the current `page.tsx`:

```tsx
import Link from "next/link";
import "./globals.css";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body className="min-h-screen bg-gray-50 text-gray-900">
        {/* Shared Navbar */}
        <header className="bg-white border-b px-6 py-4 flex gap-6">
          <Link href="/" className="font-bold">MyApp</Link>
          <Link href="/about" className="hover:underline">About</Link>
          <Link href="/tasks" className="hover:underline">Tasks</Link>
        </header>

        {/* The current page renders here */}
        <div className="max-w-3xl mx-auto p-6">
          {children}
        </div>
      </body>
    </html>
  );
}
```

---

## 4. Dynamic Routes (`[id]`)

What if you have 100 tasks or 100 blog posts? You don't create 100 folders!
You create **one** folder with square brackets: `app/tasks/[id]/page.tsx`.

- `/tasks/1` → `id` is `"1"`
- `/tasks/42` → `id` is `"42"`

```tsx
export default async function TaskDetailPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;

  return (
    <main>
      <h1 className="text-2xl font-bold">Task Details</h1>
      <p className="mt-2">You are viewing Task #{id}</p>
    </main>
  );
}
```

---

## Mini Exercise

1. Create `app/about/page.tsx` and `app/tasks/page.tsx`.
2. Update `app/layout.tsx` to have a shared navigation bar with links to `/`, `/about`, and `/tasks`.
3. Create `app/tasks/[id]/page.tsx` and test visiting `http://localhost:3000/tasks/123`.
