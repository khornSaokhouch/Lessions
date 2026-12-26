# កម្រិតដំបូង ០៤: រូបភាព, Fonts និង Metadata (SEO)

## ពន្យល់ឱ្យងាយយល់

ពេលអ្នកបង្កើតគេហទំព័រ អ្នកមិនត្រឹមតែចង់ឱ្យវាដំណើរការប៉ុណ្ណោះទេ អ្នកក៏ចង់ឱ្យវា **ស្អាត លឿន និងងាយស្រួលរកឃើញលើ Google** ផងដែរ៖
- **`next/image` (`<Image>`)**: ប្រៀបដូចជា **អ្នកបង្ហាប់រូបភាពឆ្លាតវៃ**។ បើអ្នកប្រើ `<img>` ធម្មតា រូបភាពធំៗនឹងធ្វើឱ្យគេហទំព័រយឺត។ ប៉ុន្តែ `<Image>` របស់ Next.js នឹងកាត់បន្ថយទំហំរូបភាព ប្តូរទៅជា WebP ដោយស្វ័យប្រវត្តិ និងការពារកុំឱ្យទំព័រលោតចុះឡើងពេលកំពុង Load។
- **`next/font` (Google Fonts)**: ប្រៀបដូចជា **ការដោនឡូតពុម្ពអក្សរទុកជាមុនលើ Server** ដើម្បីកុំឱ្យអក្សរលោតប្តូរម៉ូតពេលបើកទំព័រ និងជួយឱ្យគេហទំព័រគាំទ្រអក្សរខ្មែរដូចជា `Noto Sans Khmer` ឬ `Kantumruy Pro` បានយ៉ាងស្អាត។
- **Metadata**: ប្រៀបដូចជា **ក្របមុខ និងការពិពណ៌នាសង្ខេបនៃសៀវភៅ** ដែលបង្ហាញលើ Tab របស់ Browser និងនៅពេលអ្នកចែករំលែក Link លើ Facebook ឬស្វែងរកលើ Google។

---

## ១. ការប្រើប្រាស់រូបភាពលឿនជាមួយ `<Image>`

ដាក់រូបភាពរបស់អ្នកនៅក្នុង Folder `public/` (ឧទាហរណ៍ `public/profile.png`) រួចហៅប្រើតាម `next/image`៖

```tsx
// components/ProfileCard.tsx
import Image from "next/image";

export default function ProfileCard() {
  return (
    <div className="flex items-center gap-4 rounded-xl border bg-white p-4 shadow-sm">
      {/* ត្រូវកំណត់ width និង height ជានិច្ចសម្រាប់រូបភាពក្នុង public/ */}
      <Image
        src="/profile.png"
        alt="រូបភាពប្រវត្តិរូបរបស់អ្នកនិពន្ធ"
        width={80}
        height={80}
        className="rounded-full object-cover"
        priority // ប្រាប់ឱ្យ Load រូបភាពនេះមុនគេ (ល្អសម្រាប់រូបភាពសំខាន់ខាងលើ)
      />
      <div>
        <h2 className="text-lg font-bold">សុខ ដារ៉ា</h2>
        <p className="text-sm text-gray-600">អ្នកអភិវឌ្ឍន៍គេហទំព័រ Next.js</p>
      </div>
    </div>
  );
}
```

---

## ២. ការដាក់ Google Fonts ខ្មែរ និងអង់គ្លេស (`next/font/google`)

ដាក់ Font នៅក្នុង `app/layout.tsx` ដើម្បីឱ្យគ្រប់ទំព័រប្រើពុម្ពអក្សរស្អាតដូចគ្នា៖

```tsx
// app/layout.tsx
import { Kantumruy_Pro } from "next/font/google";
import "./globals.css";

// ដោនឡូត Font Kantumruy Pro ដែលគាំទ្រភាសាខ្មែរ និងឡាតាំង
const kantumruy = Kantumruy_Pro({
  subsets: ["khmer", "latin"],
  weight: ["400", "600", "700"],
});

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="km" className={kantumruy.className}>
      <body className="bg-slate-50 text-slate-900">{children}</body>
    </html>
  );
}
```

---

## ៣. ការកំណត់ Metadata សម្រាប់ SEO

អ្នកអាចកំណត់ `metadata` រួមក្នុង `app/layout.tsx` ឬកំណត់ដោយឡែកសម្រាប់ទំព័រនីមួយៗក្នុង `page.tsx` (ដំណើរការតែក្នុង Server Component ប៉ុណ្ណោះ)៖

```tsx
// app/about/page.tsx
import type { Metadata } from "next";

// បង្ហាញលើ Tab Browser និងលទ្ធផល Google Search
export const metadata: Metadata = {
  title: "អំពីយើង | គេហទំព័រសិក្សា Next.js",
  description: "ស្វែងយល់បន្ថែមអំពីបេសកកម្ម និងមេរៀន Next.js ជាភាសាខ្មែរ",
};

export default function AboutPage() {
  return (
    <main className="p-10">
      <h1 className="text-2xl font-bold">អំពីយើង</h1>
    </main>
  );
}
```

---

## សេចក្តីសង្ខេបគោលគំនិតសំខាន់ៗ

- **`<Image>` (`next/image`)**: បង្ហាប់រូបភាពដោយស្វ័យប្រវត្តិ; ត្រូវការ `src`, `alt`, `width`, និង `height`។
- **`next/font/google`**: ទាញយក Google Fonts ដោយមិនប៉ះពាល់ល្បឿនគេហទំព័រ។ គាំទ្រ `Noto_Sans_Khmer`, `Kantumruy_Pro`, `Inter` ។ល។
- **`export const metadata`**: កំណត់ `title` និង `description` សម្រាប់ SEO ក្នុង Server Component។
- **រូបភាពពី Internet (External URLs)**: ប្រសិនបើដាក់ Link រូបភាពពីគេហទំព័រក្រៅ (ឧ. `https://...`) ត្រូវកំណត់ `remotePatterns` នៅក្នុងឯកសារ `next.config.ts` ជាមុនសិន។

---

## កំហុសឆ្គងញឹកញាប់ និងគន្លឹះ (Common Mistakes / Tips)

> **Tip:** កុំដាក់ពាក្យថា `/public/profile.png` នៅក្នុង `src`! ត្រូវសរសេរត្រឹមតែ `src="/profile.png"` ព្រោះ Next.js ចាត់ទុក `public/` ជាទីតាំងដើម (Root) ស្រាប់ហើយ។

- **ភ្លេច `width` និង `height` លើ `<Image>`**: ប្រសិនបើមិនដាក់ `width` និង `height` (ឬ `fill`) Next.js នឹងបង្ហាញ Error ព្រោះវាត្រូវការដឹងទំហំដើម្បីទប់ស្កាត់ការលោតទំព័រ។
- **ប្រើ `export const metadata` ក្នុង Client Component**: ប្រសិនបើឯកសារមាន `"use client";` នៅខាងលើ អ្នកមិនអាច Export `metadata` បានទេ។ ត្រូវរក្សា `page.tsx` ជា Server Component។
- **ភ្លេចដាក់ `alt` លើរូបភាព**: `alt` ជួយសម្រាប់ SEO និងអ្នកពិការភ្នែកដែលប្រើកម្មវិធីអានអេក្រង់។

---

## លំហាត់អនុវត្ត

1. ទាញយករូបភាពមួយ (ឧ. `avatar.jpg` ឬ `.png`) មកដាក់ក្នុង Folder `public/` របស់គម្រោងអ្នក។
2. បង្ហាញរូបភាពនោះលើទំព័រ `app/page.tsx` ដោយប្រើ `<Image>` ពី `next/image` ជាមួយ `width={120}` និង `height={120}`។
3. បើក `app/layout.tsx` ហើយដំឡើង Font `Kantumruy_Pro` (ឬ `Noto_Sans_Khmer`) ពី `next/font/google`។
4. បន្ថែម `export const metadata` ទៅក្នុង `app/about/page.tsx` ហើយពិនិត្យមើលចំណងជើងលើ Browser Tab ពេលអ្នកបើក `/about`។
