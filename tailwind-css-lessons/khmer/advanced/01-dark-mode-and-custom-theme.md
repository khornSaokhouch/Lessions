# កម្រិតខ្ពស់ ០១: Dark Mode និង Custom Theme

## ពន្យល់ឱ្យងាយយល់
កម្មវិធីទំនើបស្ទើរតែទាំងអស់មាន **Dark Mode** និងពណ៌ផ្ទាល់ខ្លួនរបស់ម៉ាក (Brand)។ នៅក្នុង Tailwind អ្នកអាចកំណត់ Dark Mode ផ្ទាល់ដោយប្រើ prefix `dark:` (ឧ. `bg-white dark:bg-slate-900`)។

ហើយនៅក្នុង **Tailwind v4** អ្នកអាចបង្កើតពណ៌ និងពុម្ពអក្សរផ្ទាល់ខ្លួនដោយប្រើ `@theme` នៅក្នុងឯកសារ CSS តែម្តង!

---

## ឧទាហរណ៍ជាជំហានៗ

### ១. ការប្រើ `dark:` សម្រាប់ Light & Dark Mode
```html
<div class="bg-white dark:bg-slate-900 text-slate-900 dark:text-slate-100 p-6 rounded-xl border border-slate-200 dark:border-slate-700">
  <h2 class="text-xl font-bold">គាំទ្រ Dark Mode</h2>
  <p class="text-slate-600 dark:text-slate-400 mt-1">
    ផ្ទៃខាងក្រោយ អក្សរ និងស៊ុមផ្លាស់ប្តូរដោយស្វ័យប្រវត្តិ។
  </p>
</div>
```

### ២. ប៊ូតុងបិទ/បើក Dark Mode ដោយដៃ
```css
/* src/index.css */
@import "tailwindcss";

/* បើក Dark Mode តាម class .dark */
@custom-variant dark (&:where(.dark, .dark *));
```

```js
function toggleDarkMode() {
  document.documentElement.classList.toggle("dark");
}
```

### ៣. ការកំណត់ពណ៌ផ្ទាល់ខ្លួនជាមួយ `@theme` (Tailwind v4)
```css
/* src/index.css */
@import "tailwindcss";

@theme {
  --color-brand: #6366f1;
  --color-brand-dark: #4f46e5;
  --font-display: "Kantumruy Pro", sans-serif;
}
```

```html
<button class="bg-brand hover:bg-brand-dark text-white font-display px-5 py-2.5 rounded-lg">
  ប៊ូតុងពណ៌ Brand
</button>
```

---

## តារាងសង្ខេប Dark Mode និង Theme

| មុខងារ | ទម្រង់កូដ | គោលបំណង |
| :--- | :--- | :--- |
| Dark Mode utility | `dark:bg-slate-900 dark:text-white` | អនុវត្តពេល Dark Mode បើក |
| Class-based dark mode | `@custom-variant dark (&:where(.dark, .dark *));` | អនុញ្ញាតឱ្យ JS ប្តូរ `.dark` លើ `<html>` |
| ពណ៌ផ្ទាល់ខ្លួន | `@theme { --color-brand: #6366f1; }` | បង្កើត `bg-brand`, `text-brand` |
| ពុម្ពអក្សរផ្ទាល់ខ្លួន | `@theme { --font-display: ...; }` | បង្កើត `font-display` |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ:** កុំភ្លេចដាក់ `dark:text-*` និង `dark:border-*` ជាមួយ `dark:bg-*`! បើប្តូរតែផ្ទៃទៅងងឹត អក្សរខ្មៅនឹងមើលមិនឃើញទេ។

> **គន្លឹះ:** ការប្រើ `bg-slate-900` ជំនួស `#000000` (`bg-black`) មើលទៅស្រទន់ និងងាយស្រួលភ្នែកជាង។

---

## លំហាត់អនុវត្ត
បង្កើត **Theme-Aware Profile Card**:
1. បន្ថែម `@custom-variant dark` និង `--color-brand` ក្នុង `@theme` នៃ CSS របស់អ្នក។
2. រចនាកាតដោយដាក់ class សម្រាប់ទាំង Light និង Dark Mode (`bg-white dark:bg-slate-800 text-slate-900 dark:text-white`)។
3. បន្ថែមប៊ូតុងប្រើ `bg-brand text-white` ដែលចុចទៅបិទ/បើក class `dark` លើ `document.documentElement`។
