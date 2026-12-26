# កិច្ចការផ្ទះ Tailwind CSS (១០ លំហាត់)

អនុវត្តអ្វីដែលអ្នកបានរៀនពីមេរៀនទាំង **១០**! សូមសរសេរកូដដោយប្រើ Tailwind utility classes ហើយផ្ទៀងផ្ទាត់ចម្លើយនៅក្នុង [ANSWERS.md](./ANSWERS.md)។

---

## កម្រិតដំបូង (៤ លំហាត់)

### លំហាត់ទី ១: ការដំឡើង និង Utility Classes (មេរៀន៖ កម្រិតដំបូង ០១)
បង្កើតប៊ូតុងចម្បង (Primary button) ដោយប្រើតែ Tailwind utility classes៖
1. ប្រើផ្ទៃពណ៌ខៀវ (`bg-blue-600`) និងអក្សរពណ៌ស (`text-white`)។
2. បន្ថែម padding ផ្ដេក `px-5` បញ្ឈរ `py-2.5` និងកម្រាស់អក្សរមធ្យម (`font-medium`)។
3. កោងជ្រុងដោយប្រើ `rounded-lg`។

**លទ្ធផលរំពឹងទុក៖**
- ប៊ូតុងពណ៌ខៀវដែលមានអក្សរ `Get Started` មានគម្លាតសមស្រប និងជ្រុងកោងស្អាត។

---

### លំហាត់ទី ២: ពណ៌, គម្លាត និងអក្សរ (មេរៀន៖ កម្រិតដំបូង ០២)
បង្កើតប្រអប់ជូនដំណឹង (Announcement banner) ដែលមានអក្សរ និងគម្លាតស្អាត៖
1. ប្រើផ្ទៃពណ៌បៃតងស្រាល (`bg-emerald-50`) អក្សរពណ៌បៃតងចាស់ (`text-emerald-900`) និង padding `p-5`។
2. បន្ថែមចំណងជើងដិត (`text-lg font-bold`) សរសេរថា `New Course Available`។
3. បន្ថែមកថាខណ្ឌខាងក្រោម (`mt-1 text-sm text-emerald-700 leading-relaxed`) សរសេរថា `Learn Tailwind CSS v4 from scratch with 10 hands-on lessons.`។

**លទ្ធផលរំពឹងទុក៖**
- ប្រអប់ជូនដំណឹងពណ៌បៃតងស្រាល ដែលងាយស្រួលអាន និងមានឋានានុក្រមច្បាស់លាស់រវាងចំណងជើង និងខ្លឹមសារ។

---

### លំហាត់ទី ៣: ស៊ុម និងស្រមោល (មេរៀន៖ កម្រិតដំបូង ០៣)
រចនាកាតព័ត៌មានអ្នកប្រើប្រាស់ (Profile Card)៖
1. ផ្ទៃពណ៌ស (`bg-white`) padding `p-6` ជ្រុងកោង `rounded-2xl` ស៊ុម `border border-slate-200` និងស្រមោល `shadow-md`។
2. បញ្ចូល Avatar រាងមូល (`size-12 rounded-full bg-indigo-100 text-indigo-700 font-bold flex items-center justify-center`) បង្ហាញអក្សរ `AK`។
3. បង្ហាញឈ្មោះ (`Sokha`) និងតួនាទី (`Frontend Developer`) នៅជាប់ ឬក្រោម Avatar។

**លទ្ធផលរំពឹងទុក៖**
- កាតពណ៌សស្អាត មានស៊ុមស្រាល ស្រមោលទន់ និង Avatar រាងមូល។

---

### លំហាត់ទី ៤: ទទឹង និងកម្ពស់ (មេរៀន៖ កម្រិតដំបូង ០៤)
បង្កើតប្លង់ ២ ជួរឈរនៅក្នុង Container កណ្តាល៖
1. ប្រើ Container ខាងក្រៅដែលមាន `max-w-4xl mx-auto p-4`។
2. ដាក់ `flex gap-4` នៅខាងក្នុង។
3. បង្កើត Sidebar (`w-1/3 bg-slate-100 p-4 rounded-lg min-h-48`) និង Main Content (`w-2/3 bg-white border border-slate-200 p-4 rounded-lg min-h-48`)។

**លទ្ធផលរំពឹងទុក៖**
- ប្លង់នៅចំកណ្តាលទំព័រ (ទទឹងអតិបរមា `max-w-4xl`) ដែលមាន Sidebar ៣៣% ខាងឆ្វេង និង Main Content ៦៧% ខាងស្តាំ។

---

## កម្រិតមធ្យម (៣ លំហាត់)

### លំហាត់ទី ៥: Flexbox & Grid (មេរៀន៖ កម្រិតមធ្យម ០១)
បង្កើត Grid កាតចំនួន ៣ ដែលបត់បែនតាមទំហំអេក្រង់៖
1. ប្រើ CSS Grid (`grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6`)។
2. បង្កើតកាតចំនួន ៣ (`bg-white p-6 rounded-xl border border-slate-200 shadow-sm`) ដែលមានចំណងជើង `Fast`, `Responsive`, `Modern` និងការពន្យល់ខ្លីៗ។

**លទ្ធផលរំពឹងទុក៖**
- ១ ជួរឈរលើទូរស័ព្ទ ២ ជួរឈរលើ Tablet (`md`) និង ៣ ជួរឈរលើ Desktop (`lg`) ដោយមានគម្លាត `gap-6` ស្មើគ្នា។

---

### លំហាត់ទី ៦: Responsive & Hover (មេរៀន៖ កម្រិតមធ្យម ០២)
បង្កើតកាតផលិតផលដែលផ្លាស់ប្តូរតាមទំហំអេក្រង់ និងមានចលនាពេលដាក់ Mouse ពីលើ៖
1. រៀបបញ្ឈរលើទូរស័ព្ទ (`flex flex-col`) និងប្តូរជាផ្តេកលើ Tablet+ (`md:flex-row`)។
2. បន្ថែមចលនារលូន (`transition duration-200 hover:shadow-lg hover:border-blue-400`)។
3. ខាងក្នុងមានប៊ូតុងដែលប្រើ `bg-blue-600 text-white px-4 py-2 rounded-lg transition hover:bg-blue-700 active:scale-95`។

**លទ្ធផលរំពឹងទុក៖**
- ទូរស័ព្ទបង្ហាញជាបញ្ឈរ និងអេក្រង់ធំបង្ហាញជាផ្តេក។ ពេល Hover មានស្រមោលធំឡើង និងស៊ុមប្តូរពណ៌ខៀវ ហើយពេលចុចប៊ូតុងវាបង្រួមបន្តិច។

---

### លំហាត់ទី ៧: Positioning & `z-index` (មេរៀន៖ កម្រិតមធ្យម ០៣)
បង្កើតកាតតម្លៃ (Pricing card) ដែលមានស្លាក `"POPULAR"` នៅជ្រុងខាងលើ៖
1. កំណត់កាតជា `relative bg-white border-2 border-indigo-600 rounded-2xl p-6 max-w-xs`។
2. បិទភ្ជាប់ស្លាកនៅជ្រុងខាងលើស្តាំ (`absolute -top-3 right-4 bg-indigo-600 text-white text-xs font-bold px-3 py-1 rounded-full z-10`) ជាមួយអក្សរ `POPULAR`។
3. បន្ថែមចំណងជើង `Pro Plan`, តម្លៃ `$19/mo` និងបញ្ជីមុខងារ។

**លទ្ធផលរំពឹងទុក៖**
- ស្លាក `POPULAR` ស្ថិតនៅលើគែមខាងលើស្តាំនៃកាត និងស្ថិតនៅស្រទាប់ខាងលើ។

---

## កម្រិតខ្ពស់ (៣ លំហាត់)

### លំហាត់ទី ៨: Dark Mode & Custom Theme (មេរៀន៖ កម្រិតខ្ពស់ ០១)
កំណត់ពណ៌ Brand ផ្ទាល់ខ្លួនក្នុង Tailwind v4 និងបង្កើតកាតដែលគាំទ្រ Dark Mode៖
1. នៅក្នុង CSS សូម import Tailwind ហើយកំណត់ `--color-brand: #4f46e5;` ក្នុង `@theme`។
2. បង្កើតកាត `<div class="bg-white dark:bg-slate-900 text-slate-900 dark:text-slate-100 border border-slate-200 dark:border-slate-700 p-6 rounded-xl">` ដែលមានចំណងជើង អត្ថបទពណ៌ស្រាល (`text-slate-600 dark:text-slate-400`) និងប៊ូតុងប្រើ `bg-brand text-white px-4 py-2 rounded-lg`។

**លទ្ធផលរំពឹងទុក៖**
- Light mode បង្ហាញកាតពណ៌សអក្សរខ្មៅ ចំណែក Dark mode ប្តូរទៅផ្ទៃ slate-900 អក្សរស ដោយរក្សាពណ៌ប៊ូតុង `brand` ដដែល។

---

### លំហាត់ទី ៩: គម្រោងចុងក្រោយ — ផ្នែក Landing Page (មេរៀន៖ កម្រិតខ្ពស់ ០២)
បង្កើត Sticky Navbar និង Hero Section សម្រាប់គេហទំព័រ SaaS៖
1. **Navbar៖** `sticky top-0 z-40 bg-white/90 backdrop-blur border-b border-slate-200` មានឈ្មោះ `CloudFlow`, តំណភ្ជាប់ ៣ ដែលលាក់លើទូរស័ព្ទ (`hidden md:flex gap-6`) និងប៊ូតុង `Get Started`។
2. **Hero៖** Container កណ្តាល (`max-w-4xl mx-auto text-center py-20 px-6`) មានចំណងជើងធំ (`text-4xl md:text-5xl font-extrabold`) អត្ថបទរង និងប៊ូតុង CTA ២ (`Start Free` និង `Live Demo`)។

**លទ្ធផលរំពឹងទុក៖**
- Navbar ជាប់នៅខាងលើជានិច្ចពេល Scroll ជាមួយផ្ទៃព្រាលស្អាត ហើយ Hero នៅចំកណ្តាល និង Responsive។

---

### លំហាត់ទី ១០: Animations និង Components (មេរៀន៖ កម្រិតខ្ពស់ ០៣)
បង្កើត Loading states និងកាតដែលមានចលនាពេល Hover៖
1. **Loading Spinner៖** `size-6 border-2 border-blue-600 border-t-transparent rounded-full animate-spin` នៅជាប់អក្សរ `Loading...`។
2. **Skeleton Card៖** កាតដែលមាន `animate-pulse` និងរបារទទេ ២ (`h-4 bg-slate-200 rounded`)។
3. **Lifting Card៖** កាតដែលមាន `transition-all duration-300 hover:-translate-y-1 hover:shadow-lg`។

**លទ្ធផលរំពឹងទុក៖**
- Spinner វិលជានិច្ច របារ Skeleton ភ្លឹបភ្លែតស្រាលៗ ហើយកាតអន្តរកម្មលើកឡើងលើ 4px យ៉ាងរលូនពេល Hover។
