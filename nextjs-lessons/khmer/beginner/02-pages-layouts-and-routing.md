# កម្រិតដំបូង ០២: ទំព័រ (Pages), Layout និង Routing

## ពន្យល់ឱ្យងាយយល់

ស្រមៃថាគេហទំព័ររបស់អ្នកគឺជា **សៀវភៅមួយក្បាល** ឬ **អគារការិយាល័យមួយ**៖
- **File-Based Routing (Folder = URL)**: នៅក្នុង Next.js App Router អ្នកមិនបាច់សរសេរកូដកំណត់ផ្លូវដ៏ស្មុគស្មាញទេ។ គ្រាន់តែបង្កើត Folder នៅក្នុង `app/` នោះវានឹងក្លាយជា URL ដោយស្វ័យប្រវត្តិ។ ឧទាហរណ៍ Folder `about` មានឯកសារ `page.tsx` នោះ URL គឺ `/about`។
- **Layout (`layout.tsx`)**: គឺជា **ស៊ុមរូបភាព ឬគម្របសៀវភៅ** ដែលនៅដដែលជានិច្ច (ដូចជា Navbar ខាងលើ និង Footer ខាងក្រោម) ទោះបីជាអ្នកបើកទំព័រណាក៏ដោយ។
- **`<Link>`**: ដូចជា **ទ្វារផ្លូវកាត់** ដែលនាំអ្នកពីបន្ទប់មួយទៅបន្ទប់មួយភ្លាមៗ ដោយមិនបាច់រុះរើអគារសាងសង់ឡើងវិញ (មិន Reload Browser ទាំងមូល)។
- **Dynamic Routes (`[id]`)**: ដូចជា **ស្លាកលេខបន្ទប់សណ្ឋាគារ**។ អ្នកបង្កើតគំរូទំព័រតែមួយសម្រាប់ `/tasks/[id]` ប៉ុន្តែវាអាចបង្ហាញ `/tasks/1`, `/tasks/2`, ឬ `/tasks/99` បានតាមលេខ `id` ដែលផ្ញើមក។

---

## ១. ការបង្កើតទំព័រថ្មី និងប្រើ `<Link>`

បង្កើតឯកសារ `app/about/page.tsx` ដើម្បីបង្កើតទំព័រ `/about`៖

```tsx
// app/about/page.tsx -> URL: http://localhost:3000/about
import Link from "next/link";

export default function AboutPage() {
  return (
    <main className="mx-auto max-w-2xl p-10">
      <h1 className="text-3xl font-bold text-slate-900">អំពីយើង</h1>
      <p className="mt-3 text-gray-600">
        នេះគឺជាទំព័រ About ដែលបង្កើតឡើងដោយគ្រាន់តែបង្កើត Folder ឈ្មោះ about។
      </p>

      {/* ប្រើ Link ពី next/link ជំនួស <a> ដើម្បីប្តូរទំព័រលឿន */}
      <Link
        href="/"
        className="mt-6 inline-block rounded-lg bg-blue-600 px-4 py-2 text-white hover:bg-blue-700"
      >
        ត្រឡប់ទៅទំព័រដើម
      </Link>
    </main>
  );
}
```

---

## ២. ការប្រើ Shared Layout (`app/layout.tsx`)

អ្វីដែលដាក់ក្នុង `app/layout.tsx` នឹងបង្ហាញលើគ្រប់ទំព័រទាំងអស់។ `{children}` គឺជាកន្លែងដែល Next.js យកមាតិការបស់ `page.tsx` មកដាក់បង្ហាញ៖

```tsx
// app/layout.tsx
import Link from "next/link";
import "./globals.css";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="km">
      <body className="bg-slate-50 text-slate-900">
        {/* Navbar រួមសម្រាប់គ្រប់ទំព័រ */}
        <header className="border-b bg-white">
          <nav className="mx-auto flex max-w-4xl items-center justify-between p-4">
            <Link href="/" className="text-lg font-bold text-blue-600">
              MyNextApp
            </Link>
            <div className="flex gap-4 text-sm font-medium">
              <Link href="/" className="hover:text-blue-600">ទំព័រដើម</Link>
              <Link href="/about" className="hover:text-blue-600">អំពីយើង</Link>
              <Link href="/tasks/1" className="hover:text-blue-600">Task #1</Link>
            </div>
          </nav>
        </header>

        {/* ទំព័រនីមួយៗ (page.tsx) នឹងបង្ហាញនៅទីនេះ */}
        {children}
      </body>
    </html>
  );
}
```

---

## ៣. ការបង្កើត Dynamic Routes (`[id]`)

ពេលអ្នកមានទំព័រច្រើនដែលមានទម្រង់ដូចគ្នា (ឧ. ទំព័រព័ត៌មានលម្អិតផលិតផល ឬ Task) សូមដាក់ឈ្មោះ Folder ក្នុងវង់ក្រចកជ្រុង `[id]`៖

```tsx
// app/tasks/[id]/page.tsx -> URL: /tasks/1, /tasks/42, /tasks/hello
import Link from "next/link";

// ក្នុង Next.js 15+ params គឺជា Promise ដូច្នេះត្រូវប្រើ async/await
export default async function TaskDetailPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;

  return (
    <main className="mx-auto max-w-2xl p-10">
      <span className="rounded-full bg-blue-100 px-3 py-1 text-sm text-blue-700">
        Dynamic Route
      </span>
      <h1 className="mt-4 text-3xl font-bold">ព័ត៌មានលម្អិត Task លេខ #{id}</h1>
      <p className="mt-2 text-gray-600">
        តម្លៃ "{id}" ត្រូវបានទាញចេញពី URL ដោយស្វ័យប្រវត្តិ!
      </p>
      <Link href="/" className="mt-6 inline-block text-blue-600 underline">
        ← ត្រឡប់ក្រោយ
      </Link>
    </main>
  );
}
```

---

## តារាងសង្ខេប File-Based Routing

| ទីតាំងឯកសារ | URL ដែលទទួលបាន | ការពន្យល់ |
| :--- | :--- | :--- |
| `app/page.tsx` | `/` | ទំព័រដើម |
| `app/about/page.tsx` | `/about` | ទំព័រ Static ធម្មតា |
| `app/blog/post-1/page.tsx` | `/blog/post-1` | ទំព័រ Nested (Folder ក្នុង Folder) |
| `app/tasks/[id]/page.tsx` | `/tasks/1`, `/tasks/abc` | Dynamic Route ទទួលតម្លៃតាម `params.id` |
| `app/layout.tsx` | គ្រប់ទំព័រ | ស៊ុមរួម (Navbar, Footer) |

---

## កំហុសឆ្គងញឹកញាប់ និងគន្លឹះ (Common Mistakes / Tips)

> **Tip:** កុំប្រើ `<a href="/about">` សម្រាប់តំណភ្ជាប់ខាងក្នុងគម្រោង Next.js ព្រោះវាធ្វើឱ្យ Browser Reload ទំព័រទាំងមូលឡើងវិញ។ ចូរប្រើ `<Link href="/about">` ពី `next/link` ជានិច្ចដើម្បីឱ្យទំព័រប្តូរភ្លាមៗ!

- **បង្កើត Folder តែភ្លេចបង្កើត `page.tsx`**: បើអ្នកបង្កើត Folder `app/contact/` ទទេ ដោយគ្មាន `page.tsx` ខាងក្នុង នោះ `/contact` នឹងចេញ **404 Not Found**។
- **ភ្លេច `{children}` ក្នុង `layout.tsx`**: បើអ្នកលុប `{children}` ចេញពី `layout.tsx` ទំព័រផ្សេងៗរបស់អ្នកនឹងមិនបង្ហាញមាតិកាឡើយ។
- **ភ្លេច `await params` ក្នុង Dynamic Route**: នៅក្នុង Next.js កំណែថ្មី (15+) `params` គឺជា `Promise` ដូច្នេះត្រូវសរសេរ `async function` និង `const { id } = await params;`។

---

## លំហាត់អនុវត្ត

1. បង្កើតទំព័រថ្មីមួយនៅ `app/contact/page.tsx` ដែលបង្ហាញអ៊ីមែល និងលេខទូរស័ព្ទទំនាក់ទំនង។
2. បន្ថែម `<Link href="/contact">` ទៅក្នុង Navbar នៅក្នុង `app/layout.tsx`។
3. បង្កើត Dynamic Route `app/products/[id]/page.tsx` ដែលបង្ហាញអក្សរ "អ្នកកំពុងមើលផលិតផលលេខ: [id]"។
4. សាកល្បងបើក `/contact`, `/products/100`, និង `/products/laptop` ក្នុង Browser ដើម្បីពិនិត្យលទ្ធផល។
