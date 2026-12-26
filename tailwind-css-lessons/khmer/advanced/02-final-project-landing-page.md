# កម្រិតខ្ពស់ ០២: គម្រោងបញ្ចប់ — ទំព័រដើម SaaS Landing Page

## ពន្យល់ឱ្យងាយយល់
នៅក្នុងគម្រោងបញ្ចប់នេះ អ្នកនឹងផ្គុំចំណេះដឹងទាំងអស់—**ពណ៌ គម្លាត អក្សរ ទំហំ Flexbox, Grid, Responsive, Hover States និង Dark Mode**—ដើម្បីបង្កើតជា **SaaS Landing Page** ដ៏ទំនើបមួយ។

ទំព័រដើមល្អមាន ៣ ផ្នែកសំខាន់ៗ៖ **Navbar** ជាប់ខាងលើ, **Hero Section** ដែលទាក់ទាញ និង **Feature Grid** ដែលបត់បែនតាមអេក្រង់។

---

## ឧទាហរណ៍ជាជំហានៗ

### ១. Sticky Navigation Bar
```html
<nav class="sticky top-0 z-40 bg-white/90 backdrop-blur border-b border-slate-200">
  <div class="max-w-6xl mx-auto px-6 py-4 flex items-center justify-between">
    <span class="text-xl font-bold text-indigo-600">CloudFlow</span>
    <div class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
      <a href="#features" class="hover:text-indigo-600 transition">មុខងារ</a>
      <a href="#pricing" class="hover:text-indigo-600 transition">តម្លៃ</a>
      <a href="#faq" class="hover:text-indigo-600 transition">សំណួរ</a>
    </div>
    <button class="bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-medium px-4 py-2 rounded-lg transition">
      ចាប់ផ្តើម
    </button>
  </div>
</nav>
```

### ២. Hero Section
```html
<section class="py-20 px-6 text-center bg-gradient-to-b from-indigo-50 to-white">
  <div class="max-w-3xl mx-auto space-y-6">
    <span class="inline-block bg-indigo-100 text-indigo-700 text-xs font-semibold px-3 py-1 rounded-full">
      កំណែថ្មី v2.0
    </span>
    <h1 class="text-4xl md:text-6xl font-extrabold tracking-tight text-slate-900">
      បញ្ចប់គម្រោងរបស់អ្នកលឿនជាងមុន ២ ដង។
    </h1>
    <p class="text-lg text-slate-600 leading-relaxed">
      គ្រប់គ្រងកិច្ចការ សហការជាមួយក្រុមការងារ និងដាក់ឱ្យដំណើរការដោយទំនុកចិត្ត។
    </p>
    <div class="flex flex-col sm:flex-row justify-center gap-4 pt-2">
      <button class="bg-indigo-600 hover:bg-indigo-700 text-white px-6 py-3 rounded-xl font-semibold shadow-md transition">
        សាកល្បងឥតគិតថ្លៃ
      </button>
      <button class="bg-white hover:bg-slate-50 text-slate-700 border border-slate-300 px-6 py-3 rounded-xl font-semibold transition">
        មើលវីដេអូណែនាំ
      </button>
    </div>
  </div>
</section>
```

### ៣. ក្រឡាមុខងារ ៣ ជួរ (Responsive Feature Grid)
```html
<section id="features" class="max-w-6xl mx-auto px-6 py-16">
  <h2 class="text-3xl font-bold text-center text-slate-900 mb-12">អ្វីគ្រប់យ៉ាងដែលអ្នកត្រូវការ</h2>
  <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
    <div class="p-6 bg-white border border-slate-200 rounded-2xl shadow-sm hover:shadow-md transition">
      <div class="size-10 bg-indigo-100 text-indigo-600 rounded-lg flex items-center justify-center font-bold mb-4">
        ⚡
      </div>
      <h3 class="text-lg font-bold text-slate-900">ល្បឿនលឿនទាន់ចិត្ត</h3>
      <p class="text-slate-600 text-sm mt-2 leading-relaxed">
        ធ្វើបច្ចុប្បន្នភាពភ្លាមៗ និងសហការគ្នាដោយគ្មានការរអាក់រអួល។
      </p>
    </div>

    <div class="p-6 bg-white border border-slate-200 rounded-2xl shadow-sm hover:shadow-md transition">
      <div class="size-10 bg-emerald-100 text-emerald-600 rounded-lg flex items-center justify-center font-bold mb-4">
        🔒
      </div>
      <h3 class="text-lg font-bold text-slate-900">សុវត្ថិភាពខ្ពស់</h3>
      <p class="text-slate-600 text-sm mt-2 leading-relaxed">
        ការពារទិន្នន័យក្រុមការងាររបស់អ្នកជាមួយការអ៊ិនគ្រីបស្តង់ដារ។
      </p>
    </div>

    <div class="p-6 bg-white border border-slate-200 rounded-2xl shadow-sm hover:shadow-md transition">
      <div class="size-10 bg-amber-100 text-amber-600 rounded-lg flex items-center justify-center font-bold mb-4">
        📊
      </div>
      <h3 class="text-lg font-bold text-slate-900">របាយការណ៍ឆ្លាតវៃ</h3>
      <p class="text-slate-600 text-sm mt-2 leading-relaxed">
        តាមដានវឌ្ឍនភាពការងារជាមួយក្រាហ្វិកងាយយល់។
      </p>
    </div>
  </div>
</section>
```

---

## តារាងសង្ខេបប្លង់ Landing Page

| ផ្នែក | Utilities សំខាន់ៗ |
| :--- | :--- |
| Navbar | `sticky top-0 z-40 backdrop-blur`, `flex justify-between`, `hidden md:flex` |
| Hero | `bg-gradient-to-b`, `max-w-3xl mx-auto`, `text-4xl md:text-6xl` |
| Feature Grid | `grid grid-cols-1 md:grid-cols-3 gap-8`, `rounded-2xl shadow-sm` |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ:** ខ្ចប់ខ្លឹមសារខាងក្នុងនៃផ្នែកនីមួយៗដោយ `max-w-6xl mx-auto px-6` ដើម្បីឱ្យផ្ទៃខាងក្រោយលាតពេញអេក្រង់ ប៉ុន្តែអក្សរនៅតម្រឹមស្មើគ្នាស្អាត។

> **គន្លឹះ:** ប្រើ `hidden md:flex` លើតំណភ្ជាប់ Navbar ដើម្បីលាក់វាលើអេក្រង់ទូរស័ព្ទតូច កុំឱ្យចង្អៀត។

---

## លំហាត់អនុវត្ត
បំពេញ Landing Page ដោយបន្ថែម **Footer** និង **Dark Mode**:
1. បន្ថែម `<footer>` ៣ ជួរនៅខាងក្រោមជាមួយ `bg-slate-900 text-slate-400 py-12 px-6`។
2. បន្ថែម `dark:` classes លើ Hero និង Feature cards ដើម្បីឱ្យទំព័រទាំងមូលស្អាតទាំងក្នុង Dark Mode។
