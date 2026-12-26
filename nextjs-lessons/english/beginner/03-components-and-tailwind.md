# Beginner 03: Components, Tailwind CSS & Server vs. Client

## 1. Reusable Components & Props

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

Use it in `app/page.tsx`:
```tsx
import Card from "@/components/Card";

export default function Home() {
  return (
    <main className="space-y-4 p-6">
      <Card title="Learn Next.js" description="Finish Beginner lessons" />
      <Card title="Build Project" description="Create a Task Manager" />
    </main>
  );
}
```

---

## 2. Tailwind CSS Quick Reference

- Spacing: `p-4`, `px-6`, `py-2`, `mt-4`, `gap-3`
- Layout: `flex`, `items-center`, `justify-between`, `grid`
- Text: `text-xl`, `font-bold`, `text-gray-600`
- Box: `bg-white`, `border`, `rounded-lg`, `shadow-sm`

---

## 3. Server vs. Client Components

- **Server Component (Default)**: Runs on the server. Great for fetching data & fast loads. Cannot use `useState` or `onClick`.
- **Client Component (`"use client"`)**: Add `"use client";` at line 1. Runs in the browser. Needed for `useState`, `useEffect`, `onClick`, and forms.

## Mini Exercise
Create a `components/Badge.tsx` component with a `label: string` prop and render two badges on your home page.
