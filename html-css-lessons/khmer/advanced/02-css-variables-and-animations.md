# កម្រិតខ្ពស់ ០២: CSS Variables និង Animations

## ពន្យល់ឱ្យងាយយល់
**CSS Variables** (Custom Properties) អនុញ្ញាតឱ្យអ្នករក្សាទុកតម្លៃដែលប្រើញឹកញាប់—ដូចជាពណ៌មេ ឬគម្លាត—នៅកន្លែងតែមួយ ដើម្បីកែប្រែ Theme ទាំងមូលបានយ៉ាងលឿន។ **CSS Transitions & Animations** បន្ថែមចលនារលូនលើប៊ូតុង និងផ្ទាំងនានាដោយមិនចាំបាច់ប្រើ JavaScript។

---

## ឧទាហរណ៍កូដជាជំហានៗ

### ១. ការកំណត់ និងប្រើប្រាស់ CSS Variables (`:root`)
កំណត់អថេរក្នុង `:root` ដើម្បីប្រើបានទូទាំងឯកសារ ហើយហៅប្រើដោយ `var(--name)`៖

```css
:root {
  --primary: #2563eb;
  --primary-dark: #1d4ed8;
  --bg: #ffffff;
  --text: #0f172a;
  --radius: 8px;
}

body {
  background-color: var(--bg);
  color: var(--text);
}

.btn {
  background-color: var(--primary);
  color: white;
  border-radius: var(--radius);
  padding: 10px 20px;
}
```

### ២. ចលនារលូនពេលដាក់ Mouse លើ (`transition`)
`transition` ធ្វើឱ្យការផ្លាស់ប្តូររវាងស្ថានភាពធម្មតា និង `:hover` មើលទៅរលូន៖

```css
.btn {
  background-color: var(--primary);
  transform: translateY(0);
  /* ធ្វើចលនារលូនក្នុងរយៈពេល 0.25 វិនាទី */
  transition: background-color 0.25s ease, transform 0.2s ease;
}

.btn:hover {
  background-color: var(--primary-dark);
  transform: translateY(-2px); /* ហើបឡើងលើបន្តិចពេលដាក់ Mouse លើ */
}
```

### ៣. ចលនាច្រើនជំហានដោយប្រើ `@keyframes`
ប្រើ `@keyframes` ពេលអ្នកចង់ឱ្យចលនាដំណើរការដោយស្វ័យប្រវត្តិ ឬវិលជុំរហូត៖

```css
@keyframes fadeSlideUp {
  from {
    opacity: 0;
    transform: translateY(16px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.hero-title {
  animation: fadeSlideUp 0.6s ease-out forwards;
}
```

---

## តារាងសង្ខេប៖ Variables និង Motion

| មុខងារ | ទម្រង់សរសេរ | មុខងារ |
| :--- | :--- | :--- |
| កំណត់អថេរ | `--brand: #2563eb;` | រក្សាទុកតម្លៃ CSS (ក្នុង `:root`) |
| ប្រើអថេរ | `color: var(--brand);` | ទាញតម្លៃមកប្រើ |
| តម្លៃជំនួស | `var(--brand, blue)` | ប្រើ `blue` បើគ្មាន `--brand` |
| `transition` | `transition: all 0.3s ease;` | ចលនារលូនពេលប្តូរស្ថានភាព (`:hover`) |
| `@keyframes` | `@keyframes spin { ... }` | កំណត់ជំហាននៃចលនា |
| `animation` | `animation: spin 1s linear infinite;` | ចាក់ដំណើរការ `@keyframes` |

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **Tip:** ត្រូវដាក់ `transition` លើ **Selector គោល** (`.btn`) មិនមែនលើ `.btn:hover` ទេ! បើដាក់តែលើ `:hover` ពេលដក Mouse ចេញ វានឹងលោតត្រឡប់ភ្លាមៗដោយគ្មានចលនារលូន។

> **Tip:** ដើម្បីឱ្យចលនាដើររលូន (60fps) គួរធ្វើចលនាលើ `transform` និង `opacity` ជំនួសឱ្យ `width` ឬ `margin`។

> **Tip:** គោរពអ្នកប្រើប្រាស់ដែលវិលមុខជាមួយចលនា ដោយប្រើ `@media (prefers-reduced-motion: reduce) { * { animation: none; transition: none; } }`។

---

## លំហាត់អនុវត្ត
បង្កើតកាតដែលមាន CSS Variables និងចលនា៖
១. កំណត់ `--card-bg`, `--card-text`, និង `--accent` ក្នុង `:root`។
២. បង្កើត `.card` ដែលប្រើអថេរទាំងនោះ និងមាន `transition: transform 0.25s ease, box-shadow 0.25s ease`។
៣. នៅលើ `.card:hover` លើកកាតឡើងដោយ `transform: translateY(-6px)` និងបន្ថែម `box-shadow`។
៤. បន្ថែម `@keyframes pulse` លើផ្លាកសញ្ញា (Badge) នៅក្នុងកាត។
