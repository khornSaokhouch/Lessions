# មេរៀនទី ១: មូលដ្ឋានគ្រឹះ និងការដំឡើងគម្រោង

## 1. តើ Next.js ជាអ្វី? (ពន្យល់ឱ្យងាយយល់)

ស្រមៃថាអ្នកកំពុងសាងសង់ផ្ទះមួយ៖
- **HTML** គឺជាជញ្ជាំង និងគ្រោងផ្ទះ។
- **CSS** គឺជាថ្នាំលាប និងការតុបតែង។
- **JavaScript** គឺជាប្រព័ន្ធភ្លើង និងទ្វារដែលអាចបើកបិទបាន។
- **React** គឺជាឧបករណ៍សម្រាប់បង្កើតផ្នែកដែលប្រើឡើងវិញបាន (ដូចជាបង្អួច ឬទ្វារស្រាប់ៗ)។
- **Next.js** គឺជា **Framework ពេញលេញដែលសាងសង់លើ React**។ វាផ្តល់នូវអ្វីៗគ្រប់យ៉ាងសម្រាប់បង្កើតវេបសាយពិតបានលឿន៖
  - ការបង្កើតទំព័រ (Routing) ដោយស្វ័យប្រវត្តិ
  - ដំណើរការលឿន (Server Components)
  - មាន Backend API ក្នុងគម្រោងតែមួយ
  - ងាយស្រួលរចនាម៉ូដជាមួយ Tailwind CSS

---

## 2. មូលដ្ឋាន JavaScript & React ដែលត្រូវដឹងមុន

នេះគឺជាទម្រង់កូដ ៥ យ៉ាងដែលអ្នកនឹងជួបញឹកញាប់បំផុត៖

### ក. អថេរ (`const` និង `let`)
```ts
const siteName = "My App"; // មិនអាចប្តូរតម្លៃបានទេ
let count = 0;             // អាចប្តូរតម្លៃពេលក្រោយបាន
count = 1;
```

### ខ. Arrow Functions
```ts
// អនុគមន៍ធម្មតា
function greet(name: string) {
  return "សួស្តី " + name;
}

// Arrow function (ខ្លីជាង និងពេញនិយមក្នុង React/Next.js)
const greet2 = (name: string) => {
  return `សួស្តី ${name}`;
};
```

### គ. Destructuring (ការទាញយកតម្លៃពី Object)
```ts
const user = { name: "Alex", age: 22 };
const { name, age } = user; // name = "Alex", age = 22
```

### ឃ. `.map()` សម្រាប់បង្ហាញបញ្ជី
```ts
const fruits = ["ប៉ោម", "ចេក", "ស្វាយ"];
// បម្លែងធាតុនីមួយៗទៅជា <li>
fruits.map((fruit) => <li key={fruit}>{fruit}</li>);
```

### ង. React Component
React component គឺជា **អនុគមន៍ JavaScript ដែលត្រឡប់កូដ HTML (JSX)**៖
```tsx
function Welcome() {
  return <h1>សួស្តី! សូមស្វាគមន៍មកកាន់វេបសាយរបស់ខ្ញុំ!</h1>;
}
```

---

## 3. ជំហានបង្កើតគម្រោង Next.js ដំបូង

### ជំហានទី ១: ពិនិត្យ Node.js
បើក Terminal ហើយវាយ៖
```bash
node -v
```
បើឃើញលេខជំនាន់ដូចជា `v20.x.x` ឬ `v22.x.x` គឺរួចរាល់ហើយ! បើមិនទាន់មាន សូមដំឡើង Node.js LTS ពី [nodejs.org](https://nodejs.org/)។

### ជំហានទី ២: បង្កើតគម្រោង
វាយពាក្យបញ្ជានេះក្នុង Terminal៖
```bash
npx create-next-app@latest my-first-app
```
ពេលវាសួរសំណួរ សូមជ្រើសរើសតាមនេះ៖
- TypeScript? **Yes**
- ESLint? **Yes**
- Tailwind CSS? **Yes**
- `src/` directory? **No** (ដើម្បីឱ្យរចនាសម្ព័ន្ធសាមញ្ញ)
- App Router? **Yes**
- Turbopack? **Yes**
- Customize import alias? **No**

### ជំហានទី ៣: បើកដំណើរការ Server
```bash
cd my-first-app
npm run dev
```
បើក Browser ហើយចូលទៅកាន់៖ **`http://localhost:3000`**
អ្នកនឹងឃើញទំព័រដើមរបស់ Next.js!

---

## 4. ស្វែងយល់ពីរចនាសម្ព័ន្ធ Folder

ក្នុង `my-first-app/` អ្នកនឹងឃើញ៖

```text
my-first-app/
├── app/                <-- កូដសំខាន់ៗរបស់អ្នកនៅទីនេះ
│   ├── layout.tsx      <-- ស៊ុមរួមសម្រាប់គ្រប់ទំព័រ (Navbar, Footer, Font)
│   ├── page.tsx        <-- ទំព័រដើម (http://localhost:3000/)
│   └── globals.css     <-- CSS រួម និង Tailwind
├── public/             <-- រូបភាព, icon, ឯកសារផ្សេងៗ
├── package.json        <-- ព័ត៌មានគម្រោង និងកញ្ចប់កម្មវិធីដែលបានដំឡើង
└── tsconfig.json        <-- ការកំណត់ TypeScript
```

> **គន្លឹះ៖** រាល់ពេលអ្នកកែ `app/page.tsx` ហើយ Save, Browser នឹងប្តូរតាម **ដោយស្វ័យប្រវត្តិ**!

---

## លំហាត់អនុវត្ត (Mini Exercise)

1. បើកឯកសារ `app/page.tsx`។
2. ជំនួសកូដខាងក្នុងដោយកូដនេះ៖
   ```tsx
   export default function Home() {
     return (
       <main className="p-10">
         <h1 className="text-3xl font-bold">My First Next.js App</h1>
         <p className="mt-2 text-gray-600">ខ្ញុំកំពុងរៀន Next.js ចាប់ពីសូន្យ!</p>
       </main>
     );
   }
   ```
3. Save ហើយពិនិត្យមើល `http://localhost:3000` ក្នុង Browser។
