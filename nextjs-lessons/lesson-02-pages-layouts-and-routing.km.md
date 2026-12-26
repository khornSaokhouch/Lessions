# មេរៀនទី ២: ទំព័រ, Layout និង Routing

នៅក្នុង Next.js (App Router) **Folder = URL**។ អ្នកមិនចាំបាច់ដំឡើងកម្មវិធីបន្ថែមសម្រាប់ Routing ឡើយ!

---

## 1. File-Based Routing (ការបង្កើតទំព័រតាម Folder)

រាល់ Folder នៅក្នុង `app/` ដែលមានឯកសារ `page.tsx` នឹងក្លាយជាទំព័រវេបសាយមួយ៖

| ទីតាំងឯកសារ | URL ក្នុង Browser |
| :--- | :--- |
| `app/page.tsx` | `http://localhost:3000/` |
| `app/about/page.tsx` | `http://localhost:3000/about` |
| `app/contact/page.tsx` | `http://localhost:3000/contact` |
| `app/blog/first-post/page.tsx` | `http://localhost:3000/blog/first-post` |

### ឧទាហរណ៍: បង្កើតទំព័រ About
បង្កើតឯកសារ `app/about/page.tsx`៖
```tsx
export default function AboutPage() {
  return (
    <main className="p-10">
      <h1 className="text-2xl font-bold">អំពីខ្ញុំ (About Me)</h1>
      <p className="mt-2">នេះគឺជាទំព័រ About របស់ខ្ញុំ។</p>
    </main>
  );
}
```
ឥឡូវសាកល្បងចូល `http://localhost:3000/about`!

---

## 2. ការផ្លាស់ប្តូរទំព័រដោយប្រើ `<Link>`

ក្នុង HTML ធម្មតា អ្នកប្រើ `<a href="/about">`។
ក្នុង Next.js សូមប្រើ **`<Link>`** ពី `next/link` ព្រោះវាប្តូរទំព័របាន **លឿនភ្លាមៗដោយមិនបាច់ Reload Browser ទាំងមូល**៖

```tsx
import Link from "next/link";

export default function Home() {
  return (
    <main className="p-10">
      <h1 className="text-3xl font-bold">ទំព័រដើម</h1>
      <nav className="mt-4 flex gap-4">
        <Link href="/about" className="text-blue-600 underline">
          ទៅទំព័រ About
        </Link>
        <Link href="/contact" className="text-blue-600 underline">
          ទៅទំព័រ Contact
        </Link>
      </nav>
    </main>
  );
}
```

---

## 3. Shared Layouts (`layout.tsx`)

ចុះបើអ្នកចង់ឱ្យ **Navbar** និង **Footer** បង្ហាញនៅលើ *គ្រប់ទំព័រ*?
ដាក់វានៅក្នុង `app/layout.tsx`!

`children` គឺជាកន្លែងដែល Next.js យក `page.tsx` បច្ចុប្បន្នមកដាក់៖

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
        {/* Navbar រួម */}
        <header className="bg-white border-b px-6 py-4 flex gap-6">
          <Link href="/" className="font-bold">MyApp</Link>
          <Link href="/about" className="hover:underline">About</Link>
          <Link href="/tasks" className="hover:underline">Tasks</Link>
        </header>

        {/* ទំព័របច្ចុប្បន្ននឹងបង្ហាញនៅទីនេះ */}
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

បើអ្នកមាន Task ១០០ ឬអត្ថបទ ១០០ តើត្រូវបង្កើត Folder ១០០ ឬ? ទេ!
អ្នកគ្រាន់តែបង្កើត Folder **តែមួយ** ដែលមានសញ្ញាដង្កៀប `[ ]`: `app/tasks/[id]/page.tsx`។

- `/tasks/1` → `id` គឺ `"1"`
- `/tasks/42` → `id` គឺ `"42"`

```tsx
export default async function TaskDetailPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;

  return (
    <main>
      <h1 className="text-2xl font-bold">ព័ត៌មានលម្អិត Task</h1>
      <p className="mt-2">អ្នកកំពុងមើល Task លេខ #{id}</p>
    </main>
  );
}
```

---

## លំហាត់អនុវត្ត (Mini Exercise)

1. បង្កើត `app/about/page.tsx` និង `app/tasks/page.tsx`។
2. កែ `app/layout.tsx` ដើម្បីបង្កើត Navbar រួមដែលមាន Link ទៅ `/`, `/about`, និង `/tasks`។
3. បង្កើត `app/tasks/[id]/page.tsx` ហើយសាកចូល `http://localhost:3000/tasks/123`។
