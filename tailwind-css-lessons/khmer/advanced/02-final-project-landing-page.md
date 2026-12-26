# កម្រិតខ្ពស់ ០២: គម្រោងចុងក្រោយ — Responsive Landing Page

បូកបញ្ចូល Flexbox, Grid, Responsive និង Hover states ទៅជា **Landing Page** ទំនើបមួយ៖

```html
<div class="min-h-screen bg-gray-50 text-gray-900">
  <header class="bg-white border-b">
    <div class="max-w-5xl mx-auto px-6 py-4 flex items-center justify-between">
      <span class="text-xl font-bold text-blue-600">StudyHub</span>
      <a href="#features" class="text-sm font-medium hover:text-blue-600">លក្ខណៈពិសេស</a>
    </div>
  </header>

  <section class="max-w-5xl mx-auto px-6 py-20 text-center">
    <h1 class="text-4xl md:text-5xl font-extrabold tracking-tight">
      រៀនបង្កើតវេបសាយទំនើប
    </h1>
    <p class="mt-4 text-lg text-gray-600 max-w-2xl mx-auto">
      មេរៀនជាជំហានៗជាភាសាអង់គ្លេស និងខ្មែរ ពីសូន្យដល់បង្កើតគម្រោងពិត។
    </p>
    <div class="mt-8 flex justify-center gap-4">
      <a href="#" class="rounded-lg bg-blue-600 px-6 py-3 font-medium text-white hover:bg-blue-700 transition">
        ចាប់ផ្តើមរៀន
      </a>
    </div>
  </section>

  <section id="features" class="max-w-5xl mx-auto px-6 pb-20 grid grid-cols-1 md:grid-cols-3 gap-6">
    <div class="rounded-xl border bg-white p-6 shadow-sm">
      <h3 class="font-bold text-lg">ងាយស្រួលសម្រាប់អ្នកចាប់ផ្តើម</h3>
      <p class="mt-2 text-sm text-gray-600">ពន្យល់ច្បាស់ៗ ងាយយល់។</p>
    </div>
    <div class="rounded-xl border bg-white p-6 shadow-sm">
      <h3 class="font-bold text-lg">គម្រោងពិតប្រាកដ</h3>
      <p class="mt-2 text-sm text-gray-600">បង្កើតកម្មវិធីពិតសម្រាប់ Portfolio របស់អ្នក។</p>
    </div>
    <div class="rounded-xl border bg-white p-6 shadow-sm">
      <h3 class="font-bold text-lg">មានពីរភាសា</h3>
      <p class="mt-2 text-sm text-gray-600">មានទាំងភាសាអង់គ្លេស និងភាសាខ្មែរ។</p>
    </div>
  </section>
</div>
```
