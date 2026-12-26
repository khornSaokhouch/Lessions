# កម្រិតមធ្យម ០២: Responsive Design និង Hover States

## ពន្យល់ឱ្យងាយយល់
គេហទំព័រត្រូវបើកមើលលើទូរស័ព្ទ Tablet និងកុំព្យូទ័រ។ Tailwind ប្រើគោលការណ៍ **Mobile-First**៖ class ដែលគ្មាន prefix (ដូចជា `text-sm`) ប្រើសម្រាប់ទូរស័ព្ទឡើងទៅ រីឯ prefix (`md:text-lg`, `lg:text-xl`) ប្រើសម្រាប់អេក្រង់ធំជាង។

សម្រាប់សកម្មភាពពេលយក Mouse ដាក់ពីលើ ឬចុច អ្នកគ្រាន់តែដាក់ prefix `hover:`, `focus:`, `active:`, ឬ `group-hover:` នៅពីមុខ class ណាមួយ។

---

## ឧទាហរណ៍ជាជំហានៗ

### ១. ប្លង់ Responsive ពីទូរស័ព្ទទៅកុំព្យូទ័រ
```html
<!-- ទូរស័ព្ទ: តម្រៀបបញ្ឈរ & អក្សរតូច. Tablet (md+): តម្រៀបផ្ដេក & អក្សរធំ -->
<div class="flex flex-col md:flex-row items-center gap-4 p-4 md:p-8">
  <img src="https://via.placeholder.com/120" alt="វគ្គសិក្សា" class="w-full md:w-40 rounded-lg" />
  <div>
    <h2 class="text-xl md:text-3xl font-bold">ការរចនា Responsive</h2>
    <p class="text-sm md:text-base text-gray-600 mt-1">
      បត់បែនយ៉ាងរលូនពីអេក្រង់ទូរស័ព្ទទៅកុំព្យូទ័រ។
    </p>
  </div>
</div>
```

### ២. ប៊ូតុងមានចលនា (`hover:`, `active:`, និង `transition`)
```html
<button class="bg-blue-600 text-white px-5 py-2.5 rounded-lg font-medium transition duration-200 hover:bg-blue-700 hover:shadow-md active:scale-95">
  ចុះឈ្មោះឥឡូវនេះ
</button>
```

### ៣. ការប្រើ `group` និង `group-hover:`
ដាក់ `group` លើកាតមេ ដើម្បីឱ្យពេលដាក់ Mouse លើកាតទាំងមូល អក្សរខាងក្នុងប្តូរពណ៌តាម!

```html
<a href="#" class="group block p-5 bg-white border rounded-xl hover:border-blue-500 transition">
  <h3 class="font-bold text-gray-900 group-hover:text-blue-600 transition">
    អានអត្ថបទ →
  </h3>
  <p class="text-sm text-gray-500 mt-1">ដាក់ Mouse លើកាតនេះ ដើម្បីមើលចំណងជើងប្តូរពណ៌។</p>
</a>
```

---

## តារាងសង្ខេប Breakpoints និង States

| Prefix | ទទឹងអេក្រង់ / សកម្មភាព | ឧទាហរណ៍ |
| :--- | :--- | :--- |
| *(គ្មាន)* | `0px` (ទូរស័ព្ទ) | `grid-cols-1` |
| `sm:` | `640px` ឡើងទៅ | `sm:px-6` |
| `md:` | `768px` ឡើងទៅ (Tablet) | `md:flex-row` |
| `lg:` | `1024px` ឡើងទៅ (Laptop) | `lg:grid-cols-3` |
| `xl:` | `1280px` ឡើងទៅ (Desktop) | `xl:max-w-6xl` |
| `hover:` | ពេលដាក់ Mouse ពីលើ | `hover:bg-blue-700` |
| `focus:` | ពេលចុចចូល Input | `focus:ring-2` |
| `active:` | ពេលកំពុងចុចសង្កត់ | `active:scale-95` |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ:** កុំគិតថា `sm:` មានន័យថា "សម្រាប់តែអេក្រង់តូច"! `sm:bg-red-500` មានន័យថា "ចាប់ពី `640px` **ឡើងទៅ**"។ ត្រូវរចនាទូរស័ព្ទមុនដោយគ្មាន prefix រួចបន្ថែម `md:` និង `lg:`។

> **គន្លឹះ:** ត្រូវដាក់ `transition duration-200` ជាមួយ `hover:` ជានិច្ច ដើម្បីឱ្យការប្តូរពណ៌មើលទៅរលូន។

---

## លំហាត់អនុវត្ត
បង្កើត **Responsive Feature Card**:
1. លើទូរស័ព្ទ តម្រៀបបញ្ឈរ (`flex-col text-center`) ហើយលើ `md:` តម្រៀបផ្ដេក (`md:flex-row md:text-left`)។
2. ដាក់ `group` លើកាត និង `hover:shadow-lg hover:-translate-y-1 transition`។
3. ធ្វើឱ្យចំណងជើងកាតប្តូរពណ៌ខៀវ (`group-hover:text-blue-600`) ពេល hover លើកាត។
