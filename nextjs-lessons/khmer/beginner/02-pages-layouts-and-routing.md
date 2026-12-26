# កម្រិតដំបូង ០២: ទំព័រ, Layout និង Routing

នៅក្នុង Next.js App Router **Folder = URL**។

## 1. File-Based Routing

| ទីតាំងឯកសារ | URL |
| :--- | :--- |
| `app/page.tsx` | `http://localhost:3000/` |
| `app/about/page.tsx` | `http://localhost:3000/about` |
| `app/contact/page.tsx` | `http://localhost:3000/contact` |

បង្កើត `app/about/page.tsx`៖
```tsx
export default function AboutPage() {
  return (
    <main className="p-10">
      <h1 className="text-2xl font-bold">អំពីខ្ញុំ</h1>
      <p className="mt-2">នេះគឺជាទំព័រ About របស់ខ្ញុំ។</p>
    </main>
  );
}
```

---

## 2. ការផ្លាស់ប្តូរទំព័រដោយប្រើ `<Link>`

ប្រើ `<Link>` ពី `next/link` ដើម្បីប្តូរទំព័របានលឿនដោយមិន Reload Browser៖
```tsx
import Link from "next/link";

export default function Home() {
  return (
    <nav className="flex gap-4 p-6">
      <Link href="/" className="text-blue-600 underline">ទំព័រដើម</Link>
      <Link href="/about" className="text-blue-600 underline">អំពីខ្ញុំ</Link>
    </nav>
  );
}
```

---

## 3. Shared Layouts (`app/layout.tsx`)

ដាក់ Navbar ឬ Footer រួមនៅក្នុង `app/layout.tsx`។ `{children}` នឹងបង្ហាញទំព័រ `page.tsx` ដែលកំពុងបើក។

---

## 4. Dynamic Routes (`[id]`)

បង្កើត `app/tasks/[id]/page.tsx` សម្រាប់ `/tasks/1`, `/tasks/42` ជាដើម៖
```tsx
export default async function TaskDetailPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  return <h1 className="p-10 text-2xl font-bold">Task លេខ #{id}</h1>;
}
```

## លំហាត់អនុវត្ត
បង្កើត `/about` និង `/tasks/[id]` រួចបន្ថែម Link ក្នុង `app/layout.tsx`។
