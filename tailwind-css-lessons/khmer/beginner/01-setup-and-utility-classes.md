# កម្រិតដំបូង ០១: ការដំឡើង និង Utility Classes

## ពន្យល់ឱ្យងាយយល់
នៅក្នុង CSS ធម្មតា អ្នកសរសេរ HTML ក្នុងឯកសារមួយ ហើយសរសេរ CSS ក្នុងឯកសារមួយទៀត ដោយត្រូវគិតឈ្មោះ class ដូចជា `.primary-blue-button`។ **Tailwind CSS** ប្រើវិធីសាស្ត្រ **utility-first**៖ វាផ្តល់ឱ្យអ្នកនូវ class តូចៗដែលមានមុខងារតែមួយគត់ (ដូចជា `bg-blue-600`, `text-white`, `px-4`, `rounded-lg`) ដើម្បីដាក់ផ្ទាល់នៅក្នុង `class` ឬ `className` របស់អ្នក។

វាដូចជាការធ្វើម្ហូបដែលមានគ្រឿងផ្សំវាស់ទុកស្រាប់—អ្នកអាចរចនា UI បានលឿនជាងមុន និងមានស្តង់ដារដូចគ្នាទូទាំងគម្រោង។

---

## ឧទាហរណ៍ជាជំហានៗ

### ១. ការដំឡើងរហ័សជាមួយ Vite + Tailwind v4
```bash
# ដំឡើង Tailwind CSS និង Vite plugin
npm install tailwindcss @tailwindcss/vite
```

```css
/* src/index.css — នាំចូល Tailwind ដោយប្រើតែ ១ បន្ទាត់ */
@import "tailwindcss";
```

*(សម្រាប់ការសាកល្បងរហ័សក្នុង HTML ធម្មតា អ្នកក៏អាចដាក់ `<script src="https://cdn.tailwindcss.com"></script>` ក្នុង `<head>` បានដែរ។)*

### ២. ប៊ូតុងដំបូងរបស់អ្នក
class នីមួយៗធ្វើការងារតែមួយយ៉ាងគត់៖

```html
<!-- bg-blue-600 = ផ្ទៃខៀវ, text-white = អក្សរស, px-4 py-2 = គម្លាតខាងក្នុង -->
<button class="bg-blue-600 text-white px-4 py-2 rounded-lg font-medium">
  ចុចទីនេះ
</button>
```

### ៣. ការបង្កើត Alert Banner
ផ្សំ utility classes ច្រើនចូលគ្នាដើម្បីរចនាប្រអប់ជូនដំណឹងដោយមិនបាច់សរសេរ CSS បន្ថែម៖

```html
<div class="bg-green-100 text-green-800 px-4 py-3 rounded-md font-semibold">
  ✅ ព័ត៌មានរបស់អ្នកត្រូវបានរក្សាទុកជោគជ័យ!
</div>
```

---

## តារាងសង្ខេប Utility Classes សំខាន់ៗ

| Class | កូដ CSS ស្មើនឹង | អត្ថន័យ |
| :--- | :--- | :--- |
| `bg-blue-600` | `background-color: #2563eb;` | ពណ៌ផ្ទៃខាងក្រោយខៀវ (កម្រិត 600) |
| `text-white` | `color: #ffffff;` | អក្សរពណ៌ស |
| `px-4` | `padding-left: 1rem; padding-right: 1rem;` | គម្លាតខាងក្នុងឆ្វេង និងស្តាំ (`16px`) |
| `py-2` | `padding-top: 0.5rem; padding-bottom: 0.5rem;` | គម្លាតខាងក្នុងលើ និងក្រោម (`8px`) |
| `rounded-lg` | `border-radius: 0.5rem;` | កាច់ជ្រុងមូល (`8px`) |
| `font-medium` | `font-weight: 500;` | កម្រាស់អក្សរមធ្យម |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ:** Tailwind ប្រើខ្នាតគម្លាត **4px**៖ `1` ឯកតា = `0.25rem` = `4px`។ ដូច្នេះ `p-4` ស្មើ `16px`, `p-6` ស្មើ `24px`, និង `p-8` ស្មើ `32px`។

> **គន្លឹះ:** កុំតភ្ជាប់ឈ្មោះ class ដោយប្រើ string interpolation ដូចជា `` `bg-${color}-500` ``! ព្រោះ Tailwind ស្កេនរកឈ្មោះ class ពេញលេញពេល build។ ត្រូវសរសេរឈ្មោះ class ពេញជានិច្ច (ឧ. `isError ? "bg-red-500" : "bg-green-500"`)។

> **គន្លឹះ:** នៅក្នុង React (`.jsx`) កុំភ្លេចប្រើ `className="..."` ជំនួស `class="..."`។

---

## លំហាត់អនុវត្ត
បង្កើតប៊ូតុង **"លុប (Delete)"** និងប្រអប់ **"ព័ត៌មាន (Info)"**:
1. បង្កើតប៊ូតុងពណ៌ក្រហម (`bg-red-600`) ដែលមានអក្សរពណ៌សដិត (`text-white font-bold`), គម្លាត `px-5 py-2.5`, និងជ្រុងមូល (`rounded-lg`)។
2. នៅខាងក្រោម បង្កើតប្រអប់ព័ត៌មានពណ៌ខៀវខ្ចី (`bg-sky-100 text-sky-900`) ដោយដាក់ `p-4` និង `rounded-md`។
