# Beginner 03: Components, Tailwind CSS & Server vs. Client

## In Simple Words

Building a web page without **components** is like building a house out of wet clay—every time you need a window, you have to sculpt it from scratch. With **React Components**, you design a `Card` or `Button` *once* and reuse it anywhere, passing in different text via **props** (just like function arguments).

To style those components, **Tailwind CSS** gives you tiny, ready-to-use utility classes (like `p-4` for padding or `text-blue-600` for color) so you don't have to jump back and forth between HTML and separate `.css` files.

Finally, Next.js has two places your components can run:
- **Server Components (Default):** Built on the server like a restaurant kitchen—fast, secure, and great for loading data, but customers cannot click or type directly inside the kitchen.
- **Client Components (`"use client"`):** Sent to the browser like the dining table—needed whenever a user clicks a button (`onClick`), types in an input, or uses `useState`.

---

## Step-by-Step Code Examples

### 1. Creating a Reusable Component with TypeScript Props (`components/Card.tsx`)

Create a `components/` folder in your project root and add `Card.tsx`:

```tsx
// components/Card.tsx
// Define what inputs (props) this component accepts
type CardProps = {
  title: string;
  description: string;
  tag?: string; // Optional prop because of the `?`
};

export default function Card({ title, description, tag }: CardProps) {
  return (
    <div className="rounded-xl border border-gray-200 bg-white p-5 shadow-sm transition hover:shadow-md">
      <div className="flex items-center justify-between">
        <h2 className="text-lg font-semibold text-gray-900">{title}</h2>
        {tag && (
          <span className="rounded-full bg-blue-100 px-2.5 py-0.5 text-xs font-medium text-blue-700">
            {tag}
          </span>
        )}
      </div>
      <p className="mt-2 text-sm text-gray-600">{description}</p>
    </div>
  );
}
```

---

### 2. Using Your Component in a Server Component (`app/page.tsx`)

By default, `app/page.tsx` is a **Server Component**. It can import and render `Card` using the `@/` alias (which points to your project root):

```tsx
// app/page.tsx (Server Component by default — no "use client" needed)
import Card from "@/components/Card";

export default function HomePage() {
  return (
    <main className="mx-auto max-w-3xl space-y-4 p-8">
      <h1 className="text-2xl font-bold">My Learning Roadmap</h1>

      <div className="grid gap-4 sm:grid-cols-2">
        <Card
          title="Learn Next.js"
          description="Master App Router, layouts, and dynamic routes."
          tag="Beginner"
        />
        <Card
          title="Build Task Manager"
          description="Connect a real database and deploy to production."
          tag="Goal"
        />
      </div>
    </main>
  );
}
```

---

### 3. Adding Interactivity with a Client Component (`components/LikeButton.tsx`)

Because `useState` and `onClick` run in the user's browser, add `"use client";` at the very top of the file:

```tsx
// components/LikeButton.tsx
"use client"; // Must be line 1!

import { useState } from "react";

export default function LikeButton() {
  const [likes, setLikes] = useState(0);

  return (
    <button
      onClick={() => setLikes(likes + 1)}
      className="rounded-lg bg-blue-600 px-4 py-2 text-sm font-medium text-white hover:bg-blue-700"
    >
      👍 Like ({likes})
    </button>
  );
}
```

---

## Tailwind CSS & Component Quick Reference

| Category | Common Classes / Rules |
| :--- | :--- |
| **Spacing** | `p-4` (all-around padding), `px-6` (left/right), `py-2` (top/bottom), `mt-4` (margin-top), `gap-3` |
| **Layout** | `flex`, `items-center`, `justify-between`, `grid`, `grid-cols-2`, `mx-auto max-w-3xl` |
| **Typography** | `text-sm`, `text-xl`, `font-semibold`, `font-bold`, `text-gray-600` |
| **Borders & Surface** | `bg-white`, `border`, `rounded-lg`, `shadow-sm`, `hover:bg-blue-700` |
| **Server Component** | Default in `app/`. Can `async`/`await` data. **Cannot** use `useState`, `useEffect`, or `onClick`. |
| **Client Component** | Has `"use client";` at line 1. **Can** use hooks and browser events. |

---

## Common Mistakes / Tips

- **Putting `"use client";` after `import` statements:** `"use client";` must be the very first line of the file (before any `import`), or Next.js will ignore it and throw an error when you use `useState`.
- **Turning the whole page into a Client Component:** Don't put `"use client";` on `app/page.tsx` just for one button. Keep `page.tsx` as a Server Component and import a small Client Component like `<LikeButton />` inside it.
- **Using `class` instead of `className`:** In JSX/React, `class` is a reserved JavaScript keyword, so always write `className="..."`.

> **Tip:** Think "Server by default, Client only at the leaves." Keeping most of your UI as Server Components sends less JavaScript to the browser and makes your site load much faster.

---

## Mini Exercise

1. Create `components/Badge.tsx` that accepts `label: string` and `color?: "blue" | "green"` props and renders a pill-shaped badge using Tailwind CSS.
2. Render at least two `<Badge />` components on `app/page.tsx` with different labels.
3. Create `components/LikeButton.tsx` with `"use client";` and render it on `app/page.tsx`, then test clicking it in the browser.
