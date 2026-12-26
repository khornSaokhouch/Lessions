# កម្រិតដំបូង ០៤: ទំហំ ទទឹង និងកម្ពស់ (Sizing: Width & Height)

## ពន្យល់ឱ្យងាយយល់
ការគ្រប់គ្រងទទឹង (Width) និងកម្ពស់ (Height) គឺសំខាន់ណាស់សម្រាប់ប្លង់គេហទំព័រ។ Tailwind ផ្តល់នូវ class ងាយស្រួលសម្រាប់ **ទំហំថេរ** (`w-64`, `h-12`), **ភាគរយ/ប្រភាគ** (`w-1/2`, `w-full`), **ទំហំអេក្រង់** (`min-h-screen`) និង **ទទឹងអតិបរមា** (`max-w-4xl`) ដើម្បីកុំឱ្យអត្ថបទលាតវែងពេកលើអេក្រង់ធំ។

---

## ឧទាហរណ៍ជាជំហានៗ

### ១. ផ្នែក Hero ពេញអេក្រង់ (`min-h-screen` និង `max-w-2xl`)
```html
<section class="min-h-screen bg-slate-900 text-white flex items-center justify-center p-6">
  <div class="max-w-2xl w-full text-center space-y-4">
    <h1 class="text-4xl font-bold">បង្កើតគេហទំព័រលឿនជាមួយ Tailwind</h1>
    <p class="text-slate-300">ប្លង់ស្អាត និង Responsive ដោយមិនចាំបាច់ចាកចេញពី HTML។</p>
  </div>
</section>
```

### ២. ប្លង់ ២ ជួរដោយប្រើប្រភាគ (`w-1/3` និង `w-2/3`)
```html
<div class="flex gap-4">
  <aside class="w-1/3 bg-gray-100 p-4 rounded-lg">របារចំហៀង (33%)</aside>
  <main class="w-2/3 bg-white border p-4 rounded-lg">ខ្លឹមសារចម្បង (66%)</main>
</div>
```

### ៣. រូបតំណាងការ៉េជាមួយ `size-*`
ជំនួសឱ្យការសរសេរ `w-10 h-10` អ្នកអាចប្រើ `size-10` ដើម្បីកំណត់ទទឹង និងកម្ពស់ក្នុងពេលតែមួយ!

```html
<div class="flex items-center gap-3">
  <div class="size-10 bg-blue-600 text-white rounded-full flex items-center justify-center font-bold">
    A
  </div>
  <span>សុខា</span>
</div>
```

---

## តារាងសង្ខេប Width & Height

| Utility | កូដ CSS ស្មើនឹង | ការប្រើប្រាស់ទូទៅ |
| :--- | :--- | :--- |
| `w-full` | `width: 100%;` | ពេញទទឹងធាតុមេ |
| `w-1/2`, `w-1/3` | `width: 50%;`, `width: 33.333%;` | ចែកជួរឈរតាមភាគរយ |
| `max-w-md`, `max-w-4xl` | `max-width: 28rem;`, `56rem` | កំណត់ទទឹងអតិបរមា |
| `size-12` | `width: 3rem; height: 3rem;` | Avatar និង Icon រាងការ៉េ (`48px × 48px`) |
| `min-h-screen` | `min-height: 100vh;` | កម្ពស់យ៉ាងតិចពេញអេក្រង់ |
| `w-[350px]` | `width: 350px;` | តម្លៃកំណត់ដោយខ្លួនឯង (Arbitrary value) |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ:** គួរប្រើ `min-h-screen` ជំនួស `h-screen` សម្រាប់ទំព័រ។ បើប្រើ `h-screen` ហើយមាតិកាច្រើនលើសអេក្រង់ទូរស័ព្ទ វាអាចនឹងដាច់ ឬជាន់លើ Footer។

> **គន្លឹះ:** ផ្សំ `w-full max-w-xl mx-auto` សម្រាប់ប្រអប់ទំព័រ៖ លើទូរស័ព្ទវាពេញ 100% ហើយលើកុំព្យូទ័រវាឈប់ត្រឹម `max-w-xl` និងនៅកណ្តាល។

---

## លំហាត់អនុវត្ត
បង្កើត **ប្រអប់ Login នៅកណ្តាលអេក្រង់**:
1. ខ្ចប់ទំព័រដោយ `min-h-screen bg-gray-100 flex items-center justify-center p-4`។
2. នៅខាងក្នុង បង្កើតកាត `w-full max-w-sm bg-white p-6 rounded-xl shadow-md space-y-4`។
3. បន្ថែមប្រអប់ឡូហ្គោការ៉េនៅខាងលើដោយប្រើ `size-12 bg-blue-600 rounded-lg mx-auto`។
4. បន្ថែមប៊ូតុងពេញទទឹង (`w-full py-2.5 bg-blue-600 text-white rounded-lg`)។
