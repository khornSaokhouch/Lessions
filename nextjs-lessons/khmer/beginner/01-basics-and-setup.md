# កម្រិតដំបូង ០១: មូលដ្ឋានគ្រឹះ និងការដំឡើងគម្រោង Next.js

## ពន្យល់ឱ្យងាយយល់

ស្រមៃថាអ្នកកំពុងសាងសង់ផ្ទះមួយខ្នង៖
- **HTML** គឺជាគ្រោងឆ្អឹង និងជញ្ជាំងផ្ទះ (ទម្រង់ និងអត្ថបទលើទំព័រ)។
- **CSS / Tailwind CSS** គឺជាថ្នាំលាប ពណ៌ និងការតុបតែងផ្ទះឱ្យស្អាត។
- **JavaScript / TypeScript** គឺជាប្រព័ន្ធភ្លើង កុងតាក់ និងទ្វារដែលធ្វើឱ្យផ្ទះមានជីវិត។
- **React** គឺជាឧបករណ៍សម្រាប់បង្កើតគ្រឿងបង្គុំ (Components) ដូចជាបង្អួច ឬទ្វារ ដែលអាចយកទៅប្រើឡើងវិញបាន។
- **Next.js** គឺជា **Framework ពេញលេញលើ React** — ដូចជាការទិញឈុតសាងសង់ផ្ទះដែលមានប្រព័ន្ធទឹក ភ្លើង ផ្លូវដើរ (Routing) និងប្រព័ន្ធសុវត្ថិភាពរៀបចំរួចជាស្រេច។ អ្នកមិនបាច់រៀបចំអ្វីៗពីសូន្យឡើយ។

---

## ១. មូលដ្ឋាន JavaScript, TypeScript និង React ខ្លីៗ

មុននឹងចាប់ផ្តើម Next.js អ្នកគួរស្គាល់សញ្ញា និងរបៀបសរសេរសំខាន់ៗទាំងនេះ៖

```tsx
// ១. ការប្រកាសអថេរ (Variables)
const siteName: string = "សាលារៀន Next.js"; // const = តម្លៃថេរ មិនអាចប្តូរបាន
let studentCount: number = 25;               // let = តម្លៃអាចផ្លាស់ប្តូរបាន

// ២. Arrow Function (អនុគមន៍ខ្លី)
const greetStudent = (name: string): string => {
  return `សួស្តី ${name}! សូមស្វាគមន៍មកកាន់ Next.js`;
};

// ៣. Object Destructuring (ទាញយកតម្លៃពី Object ឱ្យខ្លី)
const student = { name: "សុខា", level: "Beginner" };
const { name, level } = student;

// ៤. ការប្រើ .map() ដើម្បីបង្ហាញបញ្ជីលើអេក្រង់ (JSX)
const lessons = ["មូលដ្ឋានគ្រឹះ", "Routing", "Components"];

export default function LessonList() {
  return (
    <ul>
      {/* កុំភ្លេចដាក់ key ឱ្យរាល់ item ក្នុង .map() */}
      {lessons.map((lesson, index) => (
        <li key={index}>{lesson}</li>
      ))}
    </ul>
  );
}
```

---

## ២. ការដំឡើង និងបង្កើតគម្រោង Next.js ដំបូង

សូមប្រាកដថាអ្នកបានដំឡើង **Node.js** (កំណែ 18.18 ឬថ្មីជាងនេះ) រួចរាល់ក្នុងម៉ាស៊ីនរបស់អ្នក។

```bash
# ជំហានទី ១: ពិនិត្យមើលកំណែ Node.js
node -v

# ជំហានទី ២: បង្កើតគម្រោង Next.js ថ្មីឈ្មោះ my-first-app
npx create-next-app@latest my-first-app

# ពេលសួរសំណួរ សូមជ្រើសរើស៖
# - TypeScript?       Yes
# - ESLint?           Yes
# - Tailwind CSS?     Yes
# - `src/` directory? No
# - App Router?       Yes
# - Turbopack?        Yes

# ជំហានទី ៣: ចូលទៅក្នុង Folder គម្រោង ហើយបើក Development Server
cd my-first-app
npm run dev
```

បន្ទាប់មក បើក Browser ហើយចូលទៅកាន់ `http://localhost:3000` អ្នកនឹងឃើញទំព័រដើមរបស់ Next.js។

---

## ៣. ការយល់ដឹងពីរចនាសម្ព័ន្ធ Folder និងកែ `app/page.tsx`

ពេលបង្កើតគម្រោងរួច អ្នកនឹងឃើញ Folder សំខាន់ៗដូចខាងក្រោម៖

```text
my-first-app/
├── app/
│   ├── layout.tsx      <-- ស៊ុមរួមសម្រាប់គេហទំព័រទាំងមូល (Navbar, Footer, Fonts)
│   ├── page.tsx        <-- ទំព័រដើម (/) ដែលអ្នកប្រើប្រាស់ឃើញមុនគេ
│   └── globals.css     <-- ឯកសារ CSS រួម និងការកំណត់ Tailwind CSS
├── public/             <-- កន្លែងផ្ទុករូបភាព Logo ឬឯកសារ Static
├── package.json        <-- បញ្ជី Libraries និង Scripts (dev, build, start)
└── tsconfig.json       <-- ការកំណត់សម្រាប់ TypeScript
```

ឧទាហរណ៍ការសរសេរទំព័រដើមសាមញ្ញនៅក្នុង `app/page.tsx`៖

```tsx
// app/page.tsx — នេះជា Server Component លំនាំដើមរបស់ Next.js
export default function HomePage() {
  const courseTitle = "រៀន Next.js App Router ជាភាសាខ្មែរ";

  return (
    <main className="min-h-screen bg-slate-50 p-10">
      <div className="mx-auto max-w-2xl rounded-xl bg-white p-8 shadow-sm">
        <h1 className="text-3xl font-bold text-blue-600">{courseTitle}</h1>
        <p className="mt-4 text-gray-700">
          នេះគឺជាគម្រោង Next.js ដំបូងរបស់ខ្ញុំ។ រាល់ពេលខ្ញុំ Save ឯកសារនេះ
          Browser នឹងធ្វើបច្ចុប្បន្នភាពដោយស្វ័យប្រវត្តិ!
        </p>
      </div>
    </main>
  );
}
```

---

## សេចក្តីសង្ខេបគោលគំនិតសំខាន់ៗ

| ពាក្យបច្ចេកទេស / ឯកសារ | តួនាទី និងអត្ថន័យ |
| :--- | :--- |
| **App Router (`app/`)** | ប្រព័ន្ធ Routing ទំនើបរបស់ Next.js ដែលប្រើ Folder ដើម្បីបង្កើត URL |
| **`app/page.tsx`** | ឯកសារសម្រាប់បង្ហាញ UI នៃទំព័រដើម (`/`) |
| **`app/layout.tsx`** | ឯកសារស៊ុមរួម ដែលគ្របដណ្តប់លើទំព័រទាំងអស់ |
| **`public/`** | ទីតាំងដាក់រូបភាព ឬឯកសារដែលអាចហៅប្រើផ្ទាល់តាម URL (ឧ. `/logo.png`) |
| **`npm run dev`** | ពាក្យបញ្ជាសម្រាប់បើក Server សម្រាប់សាកល្បងពេលកំពុងសរសេរកូដ |
| **JSX / TSX** | របៀបសរសេរ HTML នៅក្នុងកូដ JavaScript/TypeScript |

---

## កំហុសឆ្គងញឹកញាប់ និងគន្លឹះ (Common Mistakes / Tips)

> **Tip:** កុំភ្លេចបើក Terminal នៅក្នុង Folder គម្រោង (`my-first-app`) មុននឹងវាយ `npm run dev`។ បើអ្នកនៅខាងក្រៅ Folder គម្រោង Terminal នឹងរក `package.json` មិនឃើញទេ។

- **ភ្លេចបិទ Tag ក្នុង JSX**: នៅក្នុង React/Next.js រាល់ Tag ត្រូវតែបិទជានិច្ច (ឧ. `<br />`, `<img />`, ឬ `<div></div>`) ខុសពី HTML ធម្មតា។
- **ប្រើ `class` ជំនួស `className`**: ក្នុង JSX ត្រូវប្រើ `className="..."` សម្រាប់ដាក់ Tailwind CSS classes ព្រោះ `class` ជាពាក្យបម្រុងរបស់ JavaScript។
- **ភ្លេច `export default`**: រាល់ឯកសារ `page.tsx` និង `layout.tsx` ត្រូវតែមាន `export default function ...` បើមិនដូច្នោះទេ Next.js នឹងបង្ហាញ Error។

---

## លំហាត់អនុវត្ត

1. បើក Terminal ហើយបង្កើតគម្រោងថ្មីដោយប្រើ `npx create-next-app@latest my-first-app`។
2. ចូលទៅក្នុង Folder `my-first-app` ហើយដំណើរការ `npm run dev` រួចបើក `http://localhost:3000` ក្នុង Browser។
3. បើកឯកសារ `app/page.tsx` រួចលុបកូដចាស់ចេញ ហើយសរសេរទំព័រណែនាំខ្លួនឯង (ឈ្មោះ មុខរបរ និងគោលដៅរៀន Next.js)។
4. បន្ថែមបញ្ជីជំនាញ ៣ យ៉ាងរបស់អ្នកដោយប្រើ Array និង `.map()` រួច Save ហើយពិនិត្យមើលលទ្ធផលលើ Browser។
