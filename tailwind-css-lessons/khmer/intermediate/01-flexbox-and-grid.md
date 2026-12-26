# កម្រិតមធ្យម ០១: Flexbox និង Grid

## ពន្យល់ឱ្យងាយយល់
នៅពេលអ្នកចង់ឱ្យធាតុឈរទន្ទឹមគ្នា តម្រឹមកណ្តាល ឬបង្កើតជាក្រឡាកាតច្រើនជួរ អ្នកត្រូវការ **Flexbox** ឬ **CSS Grid**៖
- **Flexbox (`flex`)** សម្រាប់ប្លង់ **១ វិមាត្រ**—រៀបធាតុតាមជួរដេកតែមួយ (ដូចជា Navbar) ឬជួរឈរតែមួយ។
- **Grid (`grid`)** សម្រាប់ប្លង់ **២ វិមាត្រ**—ទាំងជួរដេក និងជួរឈរក្នុងពេលតែមួយ (ដូចជា Gallery ឬ Dashboard)។

---

## ឧទាហរណ៍ជាជំហានៗ

### ១. Navbar ជាមួយ Flexbox (`flex`, `justify-between`, `items-center`)
```html
<nav class="flex items-center justify-between bg-white border-b px-6 py-4">
  <span class="text-xl font-bold text-blue-600">MyBrand</span>
  <div class="flex items-center gap-6 text-sm font-medium text-gray-700">
    <a href="#">ទំព័រដើម</a>
    <a href="#">មេរៀន</a>
    <button class="bg-blue-600 text-white px-4 py-2 rounded-lg">ចូលគណនី</button>
  </div>
</nav>
```

### ២. ក្រឡាកាត Responsive (`grid`, `grid-cols-*`, `gap-*`)
```html
<!-- 1 ជួរលើទូរស័ព្ទ, 2 ជួរលើ Tablet (md), 3 ជួរលើ Desktop (lg) -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 p-6">
  <div class="bg-white p-5 rounded-xl border shadow-sm">កាតទី ១</div>
  <div class="bg-white p-5 rounded-xl border shadow-sm">កាតទី ២</div>
  <div class="bg-white p-5 rounded-xl border shadow-sm">កាតទី ៣</div>
</div>
```

### ៣. ការលាតឆ្លងជួរឈរក្នុង Grid (`col-span-*`)
```html
<div class="grid grid-cols-3 gap-4">
  <div class="col-span-2 bg-blue-100 p-4 rounded-lg">ផ្នែកធំ (2 ជួរឈរ)</div>
  <div class="col-span-1 bg-slate-100 p-4 rounded-lg">របារចំហៀង (1 ជួរឈរ)</div>
</div>
```

---

## តារាងសង្ខេប Flexbox និង Grid

| ប្រព័ន្ធ | Utility | មុខងារ |
| :--- | :--- | :--- |
| Flexbox | `flex`, `flex-col`, `flex-wrap` | បើក flex ជួរដេក ជួរឈរ ឬចុះបន្ទាត់ |
| តម្រឹមអ័ក្សចម្បង | `justify-between`, `justify-center` | តម្រឹមផ្ដេក (ក្នុងជួរដេក) |
| តម្រឹមអ័ក្សកាត់ | `items-center`, `items-start` | តម្រឹមបញ្ឈរ (ក្នុងជួរដេក) |
| Grid | `grid grid-cols-3` | ចែកជា ៣ ជួរឈរស្មើគ្នា |
| Grid Span | `col-span-2` | លាតឆ្លង ២ ជួរឈរ |
| គម្លាត | `gap-4`, `gap-x-6 gap-y-4` | គម្លាតរវាងធាតុក្នុង flex ឬ grid |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ:** `justify-center` និង `items-center` ដំណើរការតែពេលធាតុមេមាន `flex` ឬ `grid` ប៉ុណ្ណោះ! កុំភ្លេចដាក់ `flex` ជាមុនសិន។

> **គន្លឹះ:** ប្រើ `gap-4` ជំនួស margin លើធាតុកូន ព្រោះ `gap` បន្ថែមគម្លាតតែ *ចន្លោះ* ធាតុប៉ុណ្ណោះ មិនប៉ះពាល់គែមខាងក្រៅទេ។

> **គន្លឹះ:** ពេលប្រើ `flex-col` តួនាទីរបស់ `justify-center` (បញ្ឈរ) និង `items-center` (ផ្ដេក) នឹងប្តូរទិសគ្នា!

---

## លំហាត់អនុវត្ត
បង្កើត **Dashboard Layout**:
1. បង្កើត Navbar ខាងលើដោយប្រើ `flex items-center justify-between`។
2. បង្កើតជួរស្ថិតិ ៣ កាត (`grid grid-cols-1 md:grid-cols-3 gap-4`)។
3. បង្កើតផ្នែកខាងក្រោម (`grid grid-cols-1 lg:grid-cols-3 gap-6`) ដែលផ្នែកចម្បងយក `lg:col-span-2` និងផ្នែកសកម្មភាពយក `lg:col-span-1`។
