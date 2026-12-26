# Lesson 3: Components, Styling & Server vs. Client

## 1. Reusable Components & Props

Instead of writing giant `page.tsx` files, we split UI into small, reusable **components**.
You can create a `components/` folder at the root of your project (next to `app/`).

### Example: A Reusable Card Component
Create `components/Card.tsx`:
```tsx
type CardProps = {
  title: string;
  description: string;
};

export default function Card({ title, description }: CardProps) {
  return (
    <div className="rounded-lg border bg-white p-4 shadow-sm">
      <h2 className="text-lg font-semibold">{title}</h2>
      <p className="mt-1 text-sm text-gray-600">{description}</p>
    </div>
  );
}
```

Now use it in `app/page.tsx`:
```tsx
import Card from "@/components/Card";

export default function Home() {
  return (
    <main className="space-y-4">
      <h1 className="text-2xl font-bold">Dashboard</h1>
      <Card title="Learn Next.js" description="Finish Lesson 3 today" />
      <Card title="Build Project" description="Create a Task Manager app" />
    </main>
  );
}
```
> `@/components/Card` uses the `@/` shortcut, which points to the root of your project!

---

## 2. Tailwind CSS Quick Reference

Tailwind lets you style elements directly with `className`:

| Purpose | Tailwind Classes | Meaning |
| :--- | :--- | :--- |
| Spacing | `p-4`, `px-6`, `py-2`, `mt-4`, `gap-3` | Padding, Margin, Gap |
| Layout | `flex`, `items-center`, `justify-between`, `grid` | Flexbox & Grid |
| Text | `text-xl`, `font-bold`, `text-gray-600` | Size, Weight, Color |
| Box | `bg-white`, `border`, `rounded-lg`, `shadow-sm` | Background, Border, Radius |
| Hover | `hover:bg-blue-700` | Style when mouse hovers |

---

## 3. Server Components vs. Client Components (Very Important!)

In Next.js, **every component is a Server Component by default**.

### Server Component (Default)
- Runs on the **server** before reaching the browser.
- **Good for:** Fetching data, reading databases, keeping secrets safe, fast initial load.
- **Cannot use:** `useState`, `useEffect`, `onClick`, `onChange`.

### Client Component (`'use client'`)
- Add `"use client";` at the **very top line** of the file.
- Runs in the **browser**.
- **Good for:** Interactive UI (buttons with `onClick`, forms, `useState`, `useEffect`).

### Rule of Thumb
> Keep pages as **Server Components** when possible, and only put `"use client"` on the small interactive components that actually need `useState` or `onClick`.

---

## Mini Exercise

1. Create `components/Badge.tsx` that accepts a `label: string` prop and renders a small colored pill (`<span className="rounded-full bg-blue-100 px-3 py-1 text-xs font-medium text-blue-800">{label}</span>`).
2. Import and display `<Badge label="Beginner" />` and `<Badge label="Next.js" />` on your Home page.
