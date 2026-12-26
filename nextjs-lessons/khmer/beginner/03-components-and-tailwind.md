# កម្រិតដំបូង ០៣: Components, Tailwind CSS និង Server vs. Client

## ពន្យល់ឱ្យងាយយល់

1. **Components & Props**: ស្រមៃថា **Component** គឺជា **ពុម្ពធ្វើនំ** ឬ **ប្លុក Lego**។ ជំនួសឱ្យការសរសេរកូដប្រអប់កាតដដែលៗ ១០ ដង អ្នកបង្កើតពុម្ព `Card` តែមួយ ហើយបញ្ជូនទិន្នន័យខុសៗគ្នា (ដូចជាចំណងជើង និងការពិពណ៌នា) ចូលតាម **Props**។
2. **Tailwind CSS**: ជំនួសឱ្យការបង្កើតឯកសារ CSS ដាច់ដោយឡែក ហើយដាក់ឈ្មោះ Class វែងៗ Tailwind ផ្តល់ Class ខ្លីៗស្រាប់ៗ (ដូចជា `p-4` សម្រាប់ Padding, `bg-blue-600` សម្រាប់ពណ៌ផ្ទៃ) ដាក់លើ Tag ផ្ទាល់តែម្តង។
3. **Server vs. Client Components**:
   - **Server Component** ប្រៀបដូចជា **ចុងភៅក្នុងផ្ទះបាយ (Server)**៖ ចម្អិនម្ហូប (ទាញទិន្នន័យ បង្កើត HTML) ឱ្យរួចរាល់ រួចលើកមកជូនភ្ញៀវ (Browser)។ វាលឿន និងមានសុវត្ថិភាព!
   - **Client Component (`"use client"`)** ប្រៀបដូចជា **កុងតាក់ភ្លើង និងប៊ូតុងចុចលើតុអាហារ (Browser)**៖ អនុញ្ញាតឱ្យភ្ញៀវចុចប៊ូតុង បើក/បិទ ឬវាយបញ្ចូលអក្សរ (`onClick`, `useState`)។

---

## ១. បង្កើត Reusable Component ជាមួយ Props និង Tailwind CSS

បង្កើត Folder `components/` រួចបង្កើតឯកសារ `components/LessonCard.tsx`៖

```tsx
// components/LessonCard.tsx
// កំណត់ប្រភេទទិន្នន័យ (Props) ដែល Component នេះត្រូវការ
type LessonCardProps = {
  title: string;
  description: string;
  level: string;
};

export default function LessonCard({ title, description, level }: LessonCardProps) {
  return (
    <div className="rounded-xl border border-gray-200 bg-white p-5 shadow-sm transition hover:shadow-md">
      <div className="flex items-center justify-between">
        <h2 className="text-lg font-bold text-slate-900">{title}</h2>
        <span className="rounded-full bg-blue-100 px-3 py-1 text-xs font-medium text-blue-700">
          {level}
        </span>
      </div>
      <p className="mt-2 text-sm text-gray-600">{description}</p>
    </div>
  );
}
```

យក `LessonCard` ទៅប្រើក្នុង `app/page.tsx`៖

```tsx
// app/page.tsx (Server Component លំនាំដើម)
import LessonCard from "@/components/LessonCard";

export default function HomePage() {
  return (
    <main className="mx-auto max-w-3xl space-y-4 p-8">
      <h1 className="text-2xl font-bold">មេរៀន Next.js របស់ខ្ញុំ</h1>

      {/* ប្រើ Component ដដែល តែប្តូរ Props ខុសគ្នា */}
      <div className="grid gap-4 md:grid-cols-2">
        <LessonCard
          title="មូលដ្ឋានគ្រឹះ"
          description="រៀនពីការដំឡើង និងរចនាសម្ព័ន្ធ Folder"
          level="ដំបូង"
        />
        <LessonCard
          title="State និងអន្តរកម្ម"
          description="ប្រើ useState ដើម្បីធ្វើឱ្យប៊ូតុងដំណើរការ"
          level="មធ្យម"
        />
      </div>
    </main>
  );
}
```

---

## ២. ភាពខុសគ្នារវាង Server និង Client Component

ប្រសិនបើអ្នកចង់ឱ្យប៊ូតុងចុចបាន (`onClick`) ត្រូវបន្ថែម `"use client";` នៅបន្ទាត់ដំបូងបំផុតនៃឯកសារ៖

```tsx
// components/LikeButton.tsx
"use client"; // ប្រាប់ Next.js ថា Component នេះដំណើរការក្នុង Browser

import { useState } from "react";

export default function LikeButton() {
  const [likes, setLikes] = useState(0);

  return (
    <button
      onClick={() => setLikes(likes + 1)}
      className="rounded-lg bg-pink-600 px-4 py-2 text-sm font-medium text-white hover:bg-pink-700"
    >
      ❤️ ចូលចិត្ត ({likes})
    </button>
  );
}
```

---

## តារាងប្រៀបធៀប Server vs. Client Components & Tailwind CSS

| ចំណុច | Server Component (លំនាំដើម) | Client Component (`"use client"`) |
| :--- | :--- | :--- |
| **កន្លែងដំណើរការ** | នៅលើ Server | នៅលើ Browser របស់អ្នកប្រើ |
| **ប្រើ `useState` / `useEffect`** | មិនបានទេ | បាន |
| **ប្រើ `onClick` / `onChange`** | មិនបានទេ | បាន |
| **ទាញទិន្នន័យ Database ផ្ទាល់** | បាន (លឿន និងសុវត្ថិភាព) | មិនគួរធ្វើផ្ទាល់ទេ (ត្រូវហៅតាម API) |

**Tailwind CSS Classes ដែលប្រើញឹកញាប់៖**
- **គម្លាត (Spacing)**: `p-4` (Padding ជុំវិញ), `px-4 py-2` (ឆ្វេង-ស្តាំ និង លើ-ក្រោម), `mt-4` (Margin ខាងលើ), `gap-4` (ចន្លោះរវាងធាតុ)
- **ការតម្រៀប (Layout)**: `flex items-center justify-between`, `grid gap-4 md:grid-cols-2`
- **អក្សរ & ប្រអប់**: `text-xl font-bold text-gray-800`, `rounded-xl border bg-white shadow-sm`

---

## កំហុសឆ្គងញឹកញាប់ និងគន្លឹះ (Common Mistakes / Tips)

> **Tip:** រក្សាទំព័រ (`page.tsx`) ជា Server Component តាមលំនាំដើម! ប្រសិនបើទំព័រមួយមានតែប៊ូតុងមួយដែលត្រូវការ `useState` សូមបំបែកតែប៊ូតុងនោះទៅជា Client Component ដាច់ដោយឡែក កុំដាក់ `"use client"` លើ `page.tsx` ទាំងមូល។

- **ដាក់ `"use client"` ខុសទីតាំង**: `"use client";` ត្រូវតែនៅ **បន្ទាត់ទី ១** នៃឯកសារ (មុន `import` ទាំងអស់) បើមិនដូច្នោះទេវានឹងមិនដំណើរការឡើយ។
- **ភ្លេចបញ្ជូន Props គ្រប់ចំនួន**: ប្រសិនបើ TypeScript បង្ហាញបន្ទាត់ក្រហមលើ Component សូមពិនិត្យមើលថាអ្នកបានបញ្ជូន Props ទាំងអស់ដែលកំណត់ក្នុង `type` ហើយឬនៅ។

---

## លំហាត់អនុវត្ត

1. បង្កើត Component ថ្មីឈ្មោះ `components/Badge.tsx` ដែលទទួល Props `label: string` និង `color?: "blue" | "green"`។
2. ប្រើ Tailwind CSS ដើម្បីរចនា Badge ឱ្យមានរាងមូល (`rounded-full`) និងពណ៌ស្អាត។
3. យក `Badge` និង `LikeButton` ទៅបង្ហាញនៅលើទំព័រដើម `app/page.tsx`។
4. សាកល្បងលុប `"use client";` ចេញពី `LikeButton.tsx` មួយភ្លែត ដើម្បីមើល Error Message ដែល Next.js បង្ហាញ រួចដាក់វាត្រឡប់មកវិញ។
