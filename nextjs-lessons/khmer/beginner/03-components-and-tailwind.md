# កម្រិតដំបូង ០៣: Components, Tailwind CSS និង Server vs. Client

## 1. Reusable Components & Props

បង្កើត `components/Card.tsx`៖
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

ប្រើក្នុង `app/page.tsx`៖
```tsx
import Card from "@/components/Card";

export default function Home() {
  return (
    <main className="space-y-4 p-6">
      <Card title="រៀន Next.js" description="បញ្ចប់មេរៀនកម្រិតដំបូង" />
      <Card title="បង្កើតគម្រោង" description="បង្កើតកម្មវិធី Task Manager" />
    </main>
  );
}
```

---

## 2. មូលដ្ឋាន Tailwind CSS

- គម្លាត: `p-4`, `px-6`, `py-2`, `mt-4`, `gap-3`
- ការរៀបចំ: `flex`, `items-center`, `justify-between`, `grid`
- អក្សរ: `text-xl`, `font-bold`, `text-gray-600`
- ប្រអប់: `bg-white`, `border`, `rounded-lg`, `shadow-sm`

---

## 3. Server vs. Client Components

- **Server Component (លំនាំដើម)**: ដំណើរការលើ Server។ ល្អសម្រាប់ទាញទិន្នន័យ និងបើកលឿន។ មិនអាចប្រើ `useState` ឬ `onClick`។
- **Client Component (`"use client"`)**: ដាក់ `"use client";` នៅបន្ទាត់ដំបូង។ ដំណើរការក្នុង Browser។ ចាំបាច់សម្រាប់ `useState`, `useEffect`, `onClick` និង Form។

## លំហាត់អនុវត្ត
បង្កើត `components/Badge.tsx` ដែលទទួល `label: string` ហើយបង្ហាញ Badge ពីរលើទំព័រដើម។
