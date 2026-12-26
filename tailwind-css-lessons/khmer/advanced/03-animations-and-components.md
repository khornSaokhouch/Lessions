# កម្រិតខ្ពស់ ០៣: ចលនា (Animations) និង Reusable Components

## ពន្យល់ឱ្យងាយយល់
ចលនាតូចៗ—ដូចជារង្វង់វិល Loading, កាត Skeleton ដែលលោតភ្លឹបភ្លែត ឬប៊ូតុងដែលផុសឡើងពេល Hover—ធ្វើឱ្យកម្មវិធីមើលទៅរស់រវើក។ Tailwind មានចលនាស្រាប់ដូចជា `animate-spin`, `animate-pulse`, `animate-bounce` និង `transition`។

នៅពេលអ្នកប្រើ class ដដែលៗលើប៊ូតុង ១០ កន្លែង អ្នកគួរបង្កើត Component ប្រើឡើងវិញ (ក្នុង React ឬ `@apply`) ដើម្បីកុំឱ្យសរសេរកូដស្ទួន។

---

## ឧទាហរណ៍ជាជំហានៗ

### ១. ចលនាដែលមានស្រាប់ (`animate-spin`, `animate-pulse`)
```html
<!-- Loading spinner -->
<div class="flex items-center gap-3">
  <div class="size-5 border-2 border-blue-600 border-t-transparent rounded-full animate-spin"></div>
  <span class="text-sm text-gray-600">កំពុងផ្ទុកទិន្នន័យ...</span>
</div>

<!-- កាត Skeleton loading -->
<div class="p-4 border rounded-xl max-w-sm space-y-3 animate-pulse">
  <div class="h-4 bg-slate-200 rounded w-3/4"></div>
  <div class="h-4 bg-slate-200 rounded w-1/2"></div>
</div>
```

### ២. ចលនារលូនពេល Hover (`transition`, `duration-300`, `translate`)
```html
<div class="p-6 bg-white border rounded-xl shadow-sm transition-all duration-300 hover:-translate-y-1 hover:shadow-lg">
  <h3 class="font-bold text-lg">កាតមានចលនា</h3>
  <p class="text-gray-600 text-sm mt-1">ផុសឡើងលើបន្តិចពេលដាក់ Mouse ពីលើ។</p>
</div>
```

### ៣. ការបង្កើត Reusable Button Component (React + Tailwind)
```jsx
function Button({ variant = "primary", children, ...props }) {
  const base = "px-4 py-2 rounded-lg font-medium transition active:scale-95";
  const variants = {
    primary: "bg-blue-600 text-white hover:bg-blue-700",
    danger: "bg-red-600 text-white hover:bg-red-700",
    outline: "border border-gray-300 text-gray-700 hover:bg-gray-50",
  };

  return (
    <button className={`${base} ${variants[variant]}`} {...props}>
      {children}
    </button>
  );
}
```

---

## តារាងសង្ខេប Animations និង Transitions

| Utility | ចលនា | ការប្រើប្រាស់ |
| :--- | :--- | :--- |
| `animate-spin` | វិលជុំវិញ 360° | Loading spinners |
| `animate-pulse` | ភ្លឺ-ស្រអាប់ថ្នមៗ | Skeleton loading |
| `animate-bounce` | លោតឡើងចុះ | សញ្ញាព្រួញចុះក្រោម |
| `animate-ping` | រលករីកចេញក្រៅ | សញ្ញាស្ថានភាព Online |
| `transition duration-300` | ប្តូរលក្ខណៈដោយរលូន | ពណ៌, ស្រមោល, ទីតាំង |
| `hover:-translate-y-1` | រំកិលឡើងលើ 4px ពេល hover | កាតអន្តរកម្ម |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ:** ត្រូវដាក់ `transition` នៅលើធាតុ **ដើម** មិនមែនដាក់តែលើ `hover:` ទេ! បើអ្នកសរសេរ `hover:transition` នោះចលនានឹងរលូនតែពេលចូល ហើយកន្ត្រាក់ពេលដក Mouse ចេញ។

> **គន្លឹះ:** នៅក្នុង React គួរបង្កើត `<Button />` Component ជំនួសឱ្យការប្រើ `@apply` ច្រើនពេកក្នុង CSS។

---

## លំហាត់អនុវត្ត
បង្កើត **Loading & Interactive Status Demo**:
1. បង្កើតកាត Skeleton ដោយប្រើ `animate-pulse` ដែលមានរបារប្រផេះ ៣ ទំហំខុសគ្នា (`w-3/4`, `w-full`, `w-1/2`)។
2. បង្កើតស្លាក "Online" ដែលមានចំណុចបៃតងប្រើ `animate-ping`។
3. បង្កើត Component `<Button variant="primary" | "danger">` ដែលមាន `transition active:scale-95`។
