# ចម្លើយកិច្ចការផ្ទះ Tailwind CSS

ដំណោះស្រាយ HTML/CSS ពេញលេញ និងការពន្យល់សង្ខេបសម្រាប់លំហាត់ទាំង ១០ នៅក្នុង [HOMEWORK.md](./HOMEWORK.md)។

---

## កម្រិតដំបូង

### ចម្លើយទី ១: ការដំឡើង និង Utility Classes
```html
<button class="bg-blue-600 text-white px-5 py-2.5 font-medium rounded-lg">
  Get Started
</button>
```
**ការពន្យល់៖** Utility class នីមួយៗគ្រប់គ្រងលក្ខណៈ CSS តែមួយ៖ `bg-blue-600` (ផ្ទៃ) `text-white` (ពណ៌អក្សរ) `px-5`/`py-2.5` (padding) `font-medium` (កម្រាស់ 500) និង `rounded-lg` (ជ្រុងកោង)។

---

### ចម្លើយទី ២: ពណ៌, គម្លាត និងអក្សរ
```html
<div class="bg-emerald-50 text-emerald-900 p-5 rounded-xl">
  <h2 class="text-lg font-bold">New Course Available</h2>
  <p class="mt-1 text-sm text-emerald-700 leading-relaxed">
    Learn Tailwind CSS v4 from scratch with 10 hands-on lessons.
  </p>
</div>
```
**ការពន្យល់៖** ការផ្គូផ្គងផ្ទៃស្រាល (`-50`) ជាមួយអក្សរចាស់ (`-900` / `-700`) ផ្តល់ភាពច្បាស់ល្អ ហើយ `mt-1` និង `leading-relaxed` ជួយឱ្យងាយស្រួលអាន។

---

### ចម្លើយទី ៣: ស៊ុម និងស្រមោល
```html
<div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-md flex items-center gap-4 max-w-sm">
  <div class="size-12 rounded-full bg-indigo-100 text-indigo-700 font-bold flex items-center justify-center">
    AK
  </div>
  <div>
    <h3 class="font-bold text-slate-900">Sokha</h3>
    <p class="text-sm text-slate-500">Frontend Developer</p>
  </div>
</div>
```
**ការពន្យល់៖** `border border-slate-200` និង `shadow-md` ញែកកាតចេញពីផ្ទៃទំព័រ ហើយ `rounded-full` ជាមួយ `size-12` បង្កើតជារង្វង់មូលស្មើ។

---

### ចម្លើយទី ៤: ទទឹង និងកម្ពស់
```html
<div class="max-w-4xl mx-auto p-4">
  <div class="flex gap-4">
    <aside class="w-1/3 bg-slate-100 p-4 rounded-lg min-h-48">
      Sidebar
    </aside>
    <main class="w-2/3 bg-white border border-slate-200 p-4 rounded-lg min-h-48">
      Main Content
    </main>
  </div>
</div>
```
**ការពន្យល់៖** `max-w-4xl mx-auto` កំណត់ទទឹងអតិបរមា និងតម្រឹមនៅកណ្តាល។ `w-1/3` និង `w-2/3` ចែកជួរ Flex ជា ៣៣% និង ៦៧%។

---

## កម្រិតមធ្យម

### ចម្លើយទី ៥: Flexbox & Grid
```html
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
  <div class="bg-white p-6 rounded-xl border border-slate-200 shadow-sm">
    <h3 class="font-bold text-lg">Fast</h3>
    <p class="text-sm text-slate-600 mt-1">Build interfaces rapidly with utility classes.</p>
  </div>
  <div class="bg-white p-6 rounded-xl border border-slate-200 shadow-sm">
    <h3 class="font-bold text-lg">Responsive</h3>
    <p class="text-sm text-slate-600 mt-1">Mobile-first breakpoints out of the box.</p>
  </div>
  <div class="bg-white p-6 rounded-xl border border-slate-200 shadow-sm">
    <h3 class="font-bold text-lg">Modern</h3>
    <p class="text-sm text-slate-600 mt-1">Clean CSS variables and zero unused styles.</p>
  </div>
</div>
```
**ការពន្យល់៖** `grid-cols-1` សម្រាប់ទូរស័ព្ទ រួច `md:grid-cols-2` និង `lg:grid-cols-3` បង្កើនចំនួនជួរឈរលើអេក្រង់ធំ។

---

### ចម្លើយទី ៦: Responsive & Hover
```html
<div class="flex flex-col md:flex-row items-start md:items-center justify-between gap-4 p-5 bg-white border border-slate-200 rounded-xl transition duration-200 hover:shadow-lg hover:border-blue-400">
  <div>
    <h3 class="font-bold text-lg">Mechanical Keyboard</h3>
    <p class="text-sm text-slate-500">Compact 75% wireless layout</p>
  </div>
  <button class="bg-blue-600 text-white px-4 py-2 rounded-lg transition hover:bg-blue-700 active:scale-95">
    Add to Cart
  </button>
</div>
```
**ការពន្យល់៖** `flex-col md:flex-row` ប្តូរទិសដៅនៅទំហំ `md`។ `transition` ជួយឱ្យ `hover:` និង `active:scale-95` ដំណើរការយ៉ាងរលូន។

---

### ចម្លើយទី ៧: Positioning & `z-index`
```html
<div class="relative bg-white border-2 border-indigo-600 rounded-2xl p-6 max-w-xs mt-4">
  <span class="absolute -top-3 right-4 bg-indigo-600 text-white text-xs font-bold px-3 py-1 rounded-full z-10">
    POPULAR
  </span>
  <h3 class="text-xl font-bold text-slate-900">Pro Plan</h3>
  <p class="text-3xl font-extrabold text-indigo-600 mt-2">$19<span class="text-sm font-normal text-slate-500">/mo</span></p>
  <ul class="mt-4 space-y-2 text-sm text-slate-600">
    <li>Unlimited projects</li>
    <li>Priority support</li>
  </ul>
</div>
```
**ការពន្យល់៖** `relative` លើកាតកំណត់ជាគោលដើម្បីឱ្យ `absolute -top-3 right-4` បិទភ្ជាប់ស្លាកនៅគែមលើស្តាំ ដោយមាន `z-10` រក្សាវានៅស្រទាប់ខាងលើ។

---

## កម្រិតខ្ពស់

### ចម្លើយទី ៨: Dark Mode & Custom Theme
```css
/* src/index.css */
@import "tailwindcss";

@theme {
  --color-brand: #4f46e5;
}
```

```html
<div class="bg-white dark:bg-slate-900 text-slate-900 dark:text-slate-100 border border-slate-200 dark:border-slate-700 p-6 rounded-xl max-w-md">
  <h2 class="text-xl font-bold">Theme Ready</h2>
  <p class="text-slate-600 dark:text-slate-400 mt-1">
    Supports both light and dark themes with a custom brand color.
  </p>
  <button class="mt-4 bg-brand text-white px-4 py-2 rounded-lg font-medium">
    Continue
  </button>
</div>
```
**ការពន្យល់៖** `@theme` របស់ Tailwind v4 បង្កើត class ដូចជា `bg-brand` ដោយស្វ័យប្រវត្តិពី `--color-brand` ចំណែក `dark:` ប្តូរពណ៌ផ្ទៃ ស៊ុម និងអក្សរនៅពេលប្រើ Dark mode។

---

### ចម្លើយទី ៩: គម្រោងចុងក្រោយ — ផ្នែក Landing Page
```html
<nav class="sticky top-0 z-40 bg-white/90 backdrop-blur border-b border-slate-200">
  <div class="max-w-6xl mx-auto px-6 py-4 flex items-center justify-between">
    <span class="text-xl font-bold text-indigo-600">CloudFlow</span>
    <div class="hidden md:flex items-center gap-6 text-sm font-medium text-slate-600">
      <a href="#features" class="hover:text-indigo-600 transition">Features</a>
      <a href="#pricing" class="hover:text-indigo-600 transition">Pricing</a>
      <a href="#faq" class="hover:text-indigo-600 transition">FAQ</a>
    </div>
    <button class="bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-medium px-4 py-2 rounded-lg transition">
      Get Started
    </button>
  </div>
</nav>

<section class="max-w-4xl mx-auto text-center py-20 px-6">
  <h1 class="text-4xl md:text-5xl font-extrabold text-slate-900 tracking-tight">
    Ship Modern Apps Faster
  </h1>
  <p class="mt-4 text-lg text-slate-600 max-w-2xl mx-auto">
    Everything your team needs to build, deploy, and monitor cloud workflows in minutes.
  </p>
  <div class="mt-8 flex flex-wrap justify-center gap-4">
    <button class="bg-indigo-600 hover:bg-indigo-700 text-white font-medium px-6 py-3 rounded-lg transition">
      Start Free
    </button>
    <button class="border border-slate-300 hover:bg-slate-50 text-slate-700 font-medium px-6 py-3 rounded-lg transition">
      Live Demo
    </button>
  </div>
</section>
```
**ការពន្យល់៖** ការប្រើ `sticky top-0 z-40` ជាមួយ `bg-white/90 backdrop-blur` បង្កើត Header ថ្លាព្រាលដែលជាប់ខាងលើ ហើយ Hero ប្រើទំហំអក្សរ Responsive (`text-4xl md:text-5xl`)។

---

### ចម្លើយទី ១០: Animations និង Components
```html
<!-- ១. Loading Spinner -->
<div class="flex items-center gap-3">
  <div class="size-6 border-2 border-blue-600 border-t-transparent rounded-full animate-spin"></div>
  <span class="text-sm text-slate-600">Loading...</span>
</div>

<!-- ២. Skeleton Card -->
<div class="p-4 border border-slate-200 rounded-xl max-w-sm space-y-3 animate-pulse mt-4">
  <div class="h-4 bg-slate-200 rounded w-3/4"></div>
  <div class="h-4 bg-slate-200 rounded w-1/2"></div>
</div>

<!-- ៣. Lifting Hover Card -->
<div class="p-6 bg-white border border-slate-200 rounded-xl shadow-sm transition-all duration-300 hover:-translate-y-1 hover:shadow-lg max-w-sm mt-4">
  <h3 class="font-bold text-lg">Interactive Card</h3>
  <p class="text-sm text-slate-600 mt-1">Hover to see the smooth lift effect.</p>
</div>
```
**ការពន្យល់៖** `border-t-transparent` បើកចំហគែមខាងលើដើម្បីឱ្យ `animate-spin` មើលទៅដូច Spinner។ `animate-pulse` ធ្វើឱ្យភ្លឹបភ្លែតស្រាលៗ ហើយ `hover:-translate-y-1` លើកកាតឡើងលើក្នុងរយៈពេល `300ms`។
