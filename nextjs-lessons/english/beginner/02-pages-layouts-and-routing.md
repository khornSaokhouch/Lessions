# Beginner 02: Pages, Layouts & Routing

## In Simple Words

Think of the `app/` folder in Next.js like a filing cabinet for your website's rooms:
- **Folders are URLs.** If you create a folder named `about` inside `app/`, Next.js automatically creates the `/about` web address.
- **`page.tsx` is the room itself.** A folder only becomes a visitable web page when it contains a `page.tsx` file.
- **`layout.tsx` is the hallway and roof.** Anything you put in `app/layout.tsx` (like a top navigation bar or footer) wraps around every page inside it—and stays put when you switch rooms!
- **`[id]` folders are wildcard rooms.** Instead of creating `tasks/1/page.tsx`, `tasks/2/page.tsx`, and `tasks/3/page.tsx` by hand, one `app/tasks/[id]/page.tsx` file handles *any* task ID.

---

## Step-by-Step Code Examples

### 1. Creating a New Page (`app/about/page.tsx`)

To create `/about`, make a folder `app/about` and add `page.tsx` inside it:

```tsx
// app/about/page.tsx
// Visiting http://localhost:3000/about renders this component.

export default function AboutPage() {
  return (
    <main className="mx-auto max-w-2xl p-10">
      <h1 className="text-3xl font-bold text-gray-900">About This App</h1>
      <p className="mt-3 text-gray-600">
        This page lives at app/about/page.tsx and is automatically routed to /about.
      </p>
    </main>
  );
}
```

---

### 2. Shared Layout & Instant Navigation (`app/layout.tsx`)

Never use plain `<a>` tags for internal pages—they force the browser to reload the entire site. Use `<Link>` from `next/link` inside `app/layout.tsx` so navigation feels instant and the navbar is shared everywhere:

```tsx
// app/layout.tsx
import type { Metadata } from "next";
import Link from "next/link";
import "./globals.css";

export const metadata: Metadata = {
  title: "My Next.js App",
  description: "Learning Next.js App Router",
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body className="min-h-screen bg-gray-50 text-gray-900">
        {/* Shared Navbar rendered on every page */}
        <nav className="border-b bg-white px-6 py-4">
          <div className="mx-auto flex max-w-3xl gap-6 font-medium">
            <Link href="/" className="text-blue-600 hover:underline">
              Home
            </Link>
            <Link href="/about" className="text-blue-600 hover:underline">
              About
            </Link>
            <Link href="/tasks/1" className="text-blue-600 hover:underline">
              Task #1
            </Link>
          </div>
        </nav>

        {/* `{children}` is replaced by whichever page.tsx matches the current URL */}
        {children}
      </body>
    </html>
  );
}
```

---

### 3. Dynamic Routes (`app/tasks/[id]/page.tsx`)

Wrap a folder name in square brackets like `[id]` to capture part of the URL. In Next.js 15+, `params` is a `Promise`, so make your page component `async` and `await params`:

```tsx
// app/tasks/[id]/page.tsx
// Matches /tasks/1, /tasks/42, /tasks/hello, etc.

export default async function TaskDetailPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  // Unwrap the dynamic URL segment
  const { id } = await params;

  return (
    <main className="mx-auto max-w-2xl p-10">
      <h1 className="text-3xl font-bold">Task #{id}</h1>
      <p className="mt-2 text-gray-600">
        You are viewing details for task ID: <span className="font-mono">{id}</span>
      </p>
    </main>
  );
}
```

---

## Routing Quick Reference

| File Path | Matching URL | Purpose |
| :--- | :--- | :--- |
| `app/page.tsx` | `/` | Home page |
| `app/about/page.tsx` | `/about` | Static route |
| `app/tasks/[id]/page.tsx` | `/tasks/1`, `/tasks/abc` | Dynamic route (`id` comes from `params`) |
| `app/layout.tsx` | All routes | Root layout (`<html>`, `<body>`, shared UI) |
| `app/tasks/layout.tsx` | `/tasks/*` | Nested layout only for `/tasks` pages |

---

## Common Mistakes / Tips

- **Naming the file `about.tsx` instead of `about/page.tsx`:** In the App Router, `app/about.tsx` will **not** create a route. The file must be named `page.tsx` inside an `about/` folder.
- **Using `<a href="/about">` instead of `<Link href="/about">`:** Plain `<a>` tags cause a full browser refresh and lose client state. Always use `next/link` for internal routes.
- **Forgetting `await params` in dynamic routes:** In Next.js 15+, `params` is asynchronous. Accessing `params.id` without `await` will cause a runtime/type error.

> **Tip:** You can also create nested layouts! For example, adding `app/tasks/layout.tsx` gives all `/tasks/...` pages their own sidebar or header without affecting `/about` or `/`.

---

## Mini Exercise

1. Create `app/contact/page.tsx` with a heading `"Contact Us"` and a short message.
2. Create `app/tasks/[id]/page.tsx` using the dynamic route pattern above.
3. Open `app/layout.tsx` and add `<Link>` items for `/`, `/about`, `/contact`, and `/tasks/99`.
4. Run `npm run dev` and click every link in the browser to confirm they load instantly without a full page reload.
