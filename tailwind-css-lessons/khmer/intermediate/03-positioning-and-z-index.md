# កម្រិតមធ្យម ០៣: ទីតាំង និងលំដាប់ជាន់ (Positioning & `z-index`)

## ពន្យល់ឱ្យងាយយល់
ជាធម្មតា HTML រៀបធាតុបន្តបន្ទាប់គ្នា។ **Positioning** អនុញ្ញាតឱ្យអ្នកដាក់ធាតុនៅទីតាំងពិសេស—ដូចជាការបិទស្លាក `"NEW"` នៅជ្រុងកាត, ការទប់ Navbar ឱ្យជាប់ខាងលើពេល Scroll, ឬការបង្ហាញប្រអប់ Popup (Modal) គ្របលើអេក្រង់ទាំងមូល។

ពេលធាតុត្រួតលើគ្នា **`z-index` (`z-10`, `z-50`)** កំណត់ថាធាតុណានៅខាងលើគេ។

---

## ឧទាហរណ៍ជាជំហានៗ

### ១. ការបិទស្លាកនៅជ្រុងកាត (`relative` + `absolute`)
ធាតុមេត្រូវដាក់ `relative` ហើយធាតុកូនដាក់ `absolute` ជាមួយទីតាំង (`top-3 right-3`)។

```html
<div class="relative w-64 bg-white border rounded-xl p-4 shadow-sm">
  <span class="absolute top-3 right-3 bg-rose-500 text-white text-xs font-bold px-2 py-1 rounded-full">
    បញ្ចុះតម្លៃ
  </span>
  <h3 class="font-bold text-lg">Mouse ឥតខ្សែ</h3>
  <p class="text-gray-500 mt-1">$25.00</p>
</div>
```

### ២. Sticky Navbar (`sticky top-0 z-40`)
```html
<header class="sticky top-0 z-40 bg-white/90 backdrop-blur border-b px-6 py-3">
  <span class="font-bold">របារជាប់ខាងលើ</span>
</header>
```

### ៣. ប្រអប់ Modal ពេញអេក្រង់ (`fixed inset-0 z-50`)
```html
<div class="fixed inset-0 z-50 bg-black/50 flex items-center justify-center p-4">
  <div class="bg-white rounded-xl p-6 max-w-sm w-full shadow-xl">
    <h3 class="text-lg font-bold">បញ្ជាក់សកម្មភាព</h3>
    <p class="text-gray-600 text-sm mt-2">តើអ្នកប្រាកដជាចង់បន្តមែនទេ?</p>
    <div class="mt-4 flex justify-end gap-2">
      <button class="px-4 py-2 text-sm rounded-lg border">បោះបង់</button>
      <button class="px-4 py-2 text-sm rounded-lg bg-blue-600 text-white">យល់ព្រម</button>
    </div>
  </div>
</div>
```

---

## តារាងសង្ខេប Positioning និង Layering

| Utility | មុខងារ | ការប្រើប្រាស់ទូទៅ |
| :--- | :--- | :--- |
| `relative` | ជាគោលសម្រាប់ `absolute` ខាងក្នុង | កាត, ប៊ូតុងដែលមានស្លាក |
| `absolute` | ដាក់ទីតាំងធៀបនឹង `relative` ដែលជិតបំផុត | ស្លាកជ្រុងកាត, ម៉ឺនុយ Dropdown |
| `fixed` | ជាប់នឹងអេក្រង់ Browser ជានិច្ច | Modal, ប៊ូតុង Chat អណ្តែត |
| `sticky` | ជាប់នៅគែម (`top-0`) ពេល Scroll ដល់ | Navbar ខាងលើ |
| `inset-0` | `top: 0; right: 0; bottom: 0; left: 0;` | ផ្ទៃងងឹតពេញអេក្រង់ |
| `z-10` .. `z-50` | លំដាប់ជាន់ (លេខធំនៅខាងលើ) | ឱ្យ Modal នៅលើ Navbar |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ:** បើស្លាក `absolute` របស់អ្នកហោះទៅជ្រុងទំព័រទាំងមូល ជំនួសឱ្យជ្រុងកាត នោះគឺអ្នកភ្លេចដាក់ `relative` លើកាតមេហើយ!

> **គន្លឹះ:** `z-index` (`z-50`) ដំណើរការតែលើធាតុដែលមាន `relative`, `absolute`, `fixed`, `sticky` ឬកូនរបស់ `flex`/`grid` ប៉ុណ្ណោះ។

---

## លំហាត់អនុវត្ត
បង្កើត **Product Card ដែលមានស្លាកបញ្ចុះតម្លៃ**:
1. បង្កើតកាត `relative` (`w-64 bg-white rounded-xl border overflow-hidden`)។
2. បន្ថែមប្រអប់រូបភាព (`h-40 bg-slate-200`)។
3. ដាក់ស្លាក `"20% OFF"` នៅជ្រុងខាងលើឆ្វេងដោយប្រើ `absolute top-2 left-2 bg-amber-400 text-amber-950 text-xs font-bold px-2.5 py-1 rounded-md`។
4. បន្ថែម Sticky Header នៅខាងលើដោយប្រើ `sticky top-0 z-30`។
