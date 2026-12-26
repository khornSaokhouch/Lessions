# មេរៀនទី ៣: Components, Tailwind CSS និង Server vs. Client

## 1. Components ដែលប្រើឡើងវិញបាន និង Props

ជំនួសឱ្យការសរសេរកូដវែងៗក្នុង `page.tsx` តែមួយ យើងបំបែក UI ទៅជា **components** តូចៗ។
អ្នកអាចបង្កើត Folder `components/` នៅខាងក្រៅ `app/`។

### ឧទាហរណ៍: Card Component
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

យកវាមកប្រើក្នុង `app/page.tsx`៖
```tsx
import Card from "@/components/Card";

export default function Home() {
  return (
    <main className="space-y-4">
      <h1 className="text-2xl font-bold">ផ្ទាំងគ្រប់គ្រង (Dashboard)</h1>
      <Card title="រៀន Next.js" description="បញ្ចប់មេរៀនទី ៣ ថ្ងៃនេះ" />
      <Card title="បង្កើតគម្រោង" description="បង្កើតកម្មវិធី Task Manager" />
    </main>
  );
}
```
> `@/components/Card` ប្រើ `@/` ដែលសំដៅទៅកាន់ទីតាំងដើម (root) នៃគម្រោងរបស់អ្នក!

---

## 2. មូលដ្ឋាន Tailwind CSS ខ្លីៗ

Tailwind អនុញ្ញាតឱ្យអ្នកតុបតែងម៉ូដផ្ទាល់នៅក្នុង `className`៖

| គោលបំណង | Tailwind Classes | អត្ថន័យ |
| :--- | :--- | :--- |
| គម្លាត | `p-4`, `px-6`, `py-2`, `mt-4`, `gap-3` | Padding, Margin, Gap |
| ការរៀបចំទីតាំង | `flex`, `items-center`, `justify-between`, `grid` | Flexbox និង Grid |
| អក្សរ | `text-xl`, `font-bold`, `text-gray-600` | ទំហំ, កម្រាស់, ពណ៌ |
| ប្រអប់ | `bg-white`, `border`, `rounded-lg`, `shadow-sm` | ផ្ទៃខាងក្រោយ, ស៊ុម, មូលជ្រុង |
| ពេលដាក់ Mouse លើ | `hover:bg-blue-700` | ប្តូរម៉ូដពេល Mouse ចង្អុលលើ |

---

## 3. Server Components ទល់នឹង Client Components (សំខាន់ណាស់!)

នៅក្នុង Next.js **គ្រប់ Component ទាំងអស់គឺជា Server Component ជាលំនាំដើម (default)**។

### Server Component (លំនាំដើម)
- ដំណើរការនៅលើ **Server** មុនពេលបញ្ជូនទៅ Browser។
- **ល្អសម្រាប់៖** ទាញទិន្នន័យ, អាន Database, រក្សាសុវត្ថិភាពកូដសម្ងាត់, បើកទំព័រលឿន។
- **មិនអាចប្រើ៖** `useState`, `useEffect`, `onClick`, `onChange`។

### Client Component (`'use client'`)
- បន្ថែម `"use client";` នៅ **បន្ទាត់ដំបូងគេបង្អស់** នៃឯកសារ។
- ដំណើរការនៅក្នុង **Browser**។
- **ល្អសម្រាប់៖** UI ដែលមានអន្តរកម្ម (ប៊ូតុង `onClick`, Form, `useState`, `useEffect`)។

### ច្បាប់សាមញ្ញ
> ទុកទំព័រជា **Server Component** តាមដែលអាចធ្វើបាន ហើយដាក់ `"use client"` តែលើ Component តូចៗណាដែលត្រូវការ `useState` ឬ `onClick` ប៉ុណ្ណោះ។

---

## លំហាត់អនុវត្ត (Mini Exercise)

1. បង្កើត `components/Badge.tsx` ដែលទទួល `label: string` ហើយបង្ហាញជាផ្លាកពណ៌ (`<span className="rounded-full bg-blue-100 px-3 py-1 text-xs font-medium text-blue-800">{label}</span>`)។
2. យក `<Badge label="អ្នកចាប់ផ្តើម" />` និង `<Badge label="Next.js" />` មកបង្ហាញលើទំព័រដើមរបស់អ្នក។
