# កម្រិតដំបូង ០១: មូលដ្ឋានគ្រឹះ និងការដំឡើងគម្រោង

## 1. តើ Next.js ជាអ្វី?

ស្រមៃថាអ្នកកំពុងសាងសង់ផ្ទះមួយ៖
- **HTML** គឺជាជញ្ជាំង និងគ្រោងផ្ទះ។
- **CSS** គឺជាថ្នាំលាប និងការតុបតែង។
- **JavaScript** គឺជាប្រព័ន្ធភ្លើង និងទ្វារ។
- **React** គឺជាឧបករណ៍សម្រាប់បង្កើតផ្នែក UI ដែលប្រើឡើងវិញបាន។
- **Next.js** គឺជា **Framework ពេញលេញលើ React** ដែលផ្តល់ Routing ស្វ័យប្រវត្តិ, Server Components, Backend APIs និង Tailwind CSS ស្រាប់។

---

## 2. មូលដ្ឋាន JavaScript & React ខ្លីៗ

```ts
// ១. អថេរ
const siteName = "My App";
let count = 0;

// ២. Arrow Function
const greet = (name: string) => `សួស្តី ${name}`;

// ៣. Destructuring
const user = { name: "Alex", age: 22 };
const { name, age } = user;

// ៤. .map() សម្រាប់បញ្ជី
const fruits = ["ប៉ោម", "ចេក", "ស្វាយ"];
fruits.map((fruit) => <li key={fruit}>{fruit}</li>);
```

---

## 3. បង្កើតគម្រោង Next.js ដំបូង

1. ពិនិត្យ Node.js ក្នុង Terminal៖
   ```bash
   node -v
   ```
2. បង្កើតគម្រោង៖
   ```bash
   npx create-next-app@latest my-first-app
   ```
   ជ្រើសរើស៖ TypeScript (**Yes**), ESLint (**Yes**), Tailwind CSS (**Yes**), `src/` (**No**), App Router (**Yes**), Turbopack (**Yes**).
3. បើក Server៖
   ```bash
   cd my-first-app
   npm run dev
   ```
   ចូលទៅកាន់ `http://localhost:3000`។

---

## 4. រចនាសម្ព័ន្ធ Folder

```text
my-first-app/
├── app/
│   ├── layout.tsx      <-- ស៊ុមរួម (Navbar, Footer, Fonts)
│   ├── page.tsx        <-- ទំព័រដើម (/)
│   └── globals.css     <-- CSS រួម និង Tailwind
├── public/             <-- រូបភាព និងឯកសារផ្សេងៗ
├── package.json        <-- កញ្ចប់កម្មវិធី និង Scripts
└── tsconfig.json       <-- ការកំណត់ TypeScript
```

## លំហាត់អនុវត្ត
កែ `app/page.tsx` ដើម្បីបង្ហាញចំណងជើង និងអត្ថបទផ្ទាល់ខ្លួន រួច Save ហើយមើល `http://localhost:3000`។
