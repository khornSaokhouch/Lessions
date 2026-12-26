# កម្រិតដំបូង ០៣: ស៊ុម ស្រមោល និងជ្រុងមូល (Borders, Shadows & Rounded)

## ពន្យល់ឱ្យងាយយល់
ប្រអប់សំប៉ែតធម្មតាលើផ្ទៃពណ៌សមើលទៅមិនសូវទាក់ទាញទេ។ **ស៊ុម (Borders)**, **ជ្រុងមូល (Rounded Corners)** និង **ស្រមោល (Shadows)** ជួយឱ្យកាត ប៊ូតុង និងរូបភាពមើលទៅមានជម្រៅ និងស្អាតទាក់ទាញ។

---

## ឧទាហរណ៍ជាជំហានៗ

### ១. កាតព័ត៌មានអ្នកប្រើប្រាស់ (Profile Card)
```html
<div class="max-w-sm bg-white border border-gray-200 rounded-xl shadow-md p-6">
  <div class="flex items-center space-x-4">
    <!-- rounded-full បម្លែងរូបភាពការ៉េទៅជារង្វង់មូល -->
    <img
      src="https://via.placeholder.com/64"
      alt="រូបភាពតំណាង"
      class="w-16 h-16 rounded-full border-2 border-blue-500"
    />
    <div>
      <h3 class="text-lg font-bold text-gray-900">សុភា ចាន់</h3>
      <p class="text-sm text-gray-500">អ្នករចនា UI/UX</p>
    </div>
  </div>
</div>
```

### ២. បន្ទាត់ខណ្ឌចែកជាមួយ `divide-y`
ជំនួសឱ្យការដាក់ `border-b` លើគ្រប់ `<li>` អ្នកអាចដាក់ `divide-y` លើ `<ul>` តែម្តង។

```html
<ul class="bg-white border border-gray-200 rounded-lg divide-y divide-gray-200">
  <li class="p-3">ការកំណត់គណនី</li>
  <li class="p-3">សារជូនដំណឹង</li>
  <li class="p-3">ឯកជនភាព និងសុវត្ថិភាព</li>
</ul>
```

### ៣. ស៊ុមពន្លឺពេល Focus (`ring-*`)
```html
<input
  type="text"
  placeholder="ស្វែងរក..."
  class="border border-gray-300 rounded-lg px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-500"
/>
```

---

## តារាងសង្ខេប Borders, Shadows & Radius

| ប្រភេទ | Utility | លទ្ធផល |
| :--- | :--- | :--- |
| កម្រាស់ស៊ុម | `border`, `border-2`, `border-b` | `1px` គ្រប់ជ្រុង, `2px` គ្រប់ជ្រុង, `1px` ខាងក្រោម |
| ពណ៌ស៊ុម | `border-gray-200`, `border-red-500` | កំណត់ពណ៌ស៊ុម |
| ជ្រុងមូល | `rounded-md`, `rounded-xl`, `rounded-full` | `6px`, `12px`, រង្វង់មូល |
| ស្រមោល | `shadow-sm`, `shadow-md`, `shadow-lg` | ស្រមោលស្រាល ដល់ក្រាស់ |
| បន្ទាត់ខណ្ឌ | `divide-y divide-gray-200` | បន្ទាត់ផ្ដេករវាងធាតុកូន |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ:** ការសរសេរ `border-gray-300` តែឯងដោយគ្មាន `border` នឹងមិនបង្ហាញស៊ុមឡើយ! ត្រូវដាក់ `border` (ឬ `border-2`) ជាមួយគ្នាជានិច្ច។

> **គន្លឹះ:** ដើម្បីបង្កើតរង្វង់មូលស្អាតដោយប្រើ `rounded-full` ធាតុនោះត្រូវតែមានទទឹង និងកម្ពស់ស្មើគ្នា (ឧ. `w-12 h-12 rounded-full`)។

---

## លំហាត់អនុវត្ត
បង្កើត **Notification Card**:
1. បង្កើត `div` ដែលមាន `bg-white border border-slate-200 rounded-2xl shadow-lg p-5 max-w-sm`។
2. បន្ថែមស៊ុមខាងឆ្វេងពណ៌ខៀវ (`border-l-4 border-l-blue-600`) ឬរង្វង់តូច (`w-10 h-10 rounded-full bg-blue-100`)។
3. បន្ថែមបញ្ជី ៣ ជួរនៅខាងក្នុងដោយប្រើ `divide-y divide-slate-100`។
