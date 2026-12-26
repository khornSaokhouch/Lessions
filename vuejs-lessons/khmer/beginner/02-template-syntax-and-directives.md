# មេរៀនទី ២៖ Template Syntax និង Directives

## ពន្យល់ឱ្យងាយយល់

`<template>` របស់ Vue មើលទៅដូច HTML ធម្មតា ប៉ុន្តែមានសមត្ថភាពពិសេស! អ្នកអាចបង្ហាញតម្លៃ JavaScript ដោយផ្ទាល់ក្នុង HTML ដោយប្រើសញ្ញា `{{ ... }}` និងអាចប្រើ **Directives** (ដែលចាប់ផ្តើមដោយ `v-`) ដើម្បីគ្រប់គ្រងការបង្ហាញធាតុនានា។

Directives សំខាន់ៗរួមមាន៖
- `v-bind` (ឬ `:`) ភ្ជាប់ HTML attribute ទៅនឹងអថេរ JavaScript។
- `v-if` / `v-else` សម្រេចចិត្តថាតើគួរបង្ហាញធាតុលើទំព័រឬអត់។
- `v-for` ធ្វើឡើងវិញនូវធាតុមួយសម្រាប់ទិន្នន័យនីមួយៗក្នុង Array។

---

## ឧទាហរណ៍ទី ១៖ ការបង្ហាញអត្ថបទ និង `v-bind` (`:`)

អ្នកមិនអាចប្រើ `{{ }}` នៅខាងក្នុង attribute ដូចជា `src` ឬ `href` បានទេ។ ត្រូវប្រើ `v-bind:attr` ឬទម្រង់ខ្លី `:attr` ជំនួសវិញ។

```vue
<script setup>
const courseName = 'Vue 3 Essentials'
const logoUrl = 'https://vuejs.org/images/logo.png'
const isDisabled = false
</script>

<template>
  <div>
    <!-- បង្ហាញអត្ថបទជាមួយ {{ }} -->
    <h2>{{ courseName.toUpperCase() }}</h2>

    <!-- :src គឺជាទម្រង់ខ្លីនៃ v-bind:src -->
    <img :src="logoUrl" alt="Vue Logo" width="80" />

    <!-- ភ្ជាប់ attribute ប្រភេទ Boolean -->
    <button :disabled="isDisabled">ចាប់ផ្តើមរៀន</button>
  </div>
</template>
```

---

## ឧទាហរណ៍ទី ២៖ ការបង្ហាញតាមលក្ខខណ្ឌ (`v-if`, `v-else-if`, `v-else`, `v-show`)

ប្រើ `v-if` ពេលចង់បន្ថែម ឬដកធាតុចេញពី DOM។ ប្រើ `v-show` ពេលគ្រាន់តែចង់លាក់វាដោយ CSS (`display: none`)។

```vue
<script setup>
const score = 85
const showHint = true
</script>

<template>
  <div>
    <!-- លក្ខខណ្ឌ v-if -->
    <p v-if="score >= 90">និទ្ទេស A (ល្អឥតខ្ចោះ!)</p>
    <p v-else-if="score >= 75">និទ្ទេស B (ល្អណាស់!)</p>
    <p v-else>និទ្ទេស C (ព្យាយាមបន្តទៀត!)</p>

    <!-- v-show រក្សាធាតុក្នុង DOM ប៉ុន្តែលាក់ដោយ CSS -->
    <p v-show="showHint">គន្លឹះ៖ កុំភ្លេចពិនិត្យ Console។</p>
  </div>
</template>
```

---

## ឧទាហរណ៍ទី ៣៖ ការបង្ហាញបញ្ជី (`v-for`)

ប្រើ `v-for` ដើម្បីរត់ជុំវិញ Array។ ត្រូវដាក់ `:key` ដែលមានតម្លៃខុសៗគ្នាជានិច្ច ដើម្បីឱ្យ Vue តាមដានធាតុនីមួយៗបានត្រឹមត្រូវ។

```vue
<script setup>
const lessons = [
  { id: 1, title: 'ការដំឡើង និង Vite', done: true },
  { id: 2, title: 'Template Syntax', done: false },
  { id: 3, title: 'Reactivity', done: false }
]
</script>

<template>
  <ul>
    <!-- ត្រូវភ្ជាប់ :key ជានិច្ចពេលប្រើ v-for -->
    <li v-for="lesson in lessons" :key="lesson.id">
      {{ lesson.id }}. {{ lesson.title }}
      <span v-if="lesson.done">✅</span>
    </li>
  </ul>
</template>
```

---

## តារាងសង្ខេបរហ័ស

| កូដ | ទម្រង់ពេញ | មុខងារ |
|---|---|---|
| `{{ value }}` | Interpolation | បង្ហាញអត្ថបទ ឬកន្សោម JS ខ្លីៗ |
| `:href="url"` | `v-bind:href` | ភ្ជាប់តម្លៃទៅ HTML attribute |
| `v-if="cond"` | Conditional | បង្ហាញ ឬលុបធាតុចេញពី DOM |
| `v-show="cond"` | Toggle visibility | លាក់/បង្ហាញដោយ CSS `display: none` |
| `v-for="item in list"` | Loop | បង្កើតធាតុសម្រាប់ទិន្នន័យនីមួយៗក្នុង Array |
| `:key="item.id"` | Unique key | ជួយ Vue ចំណាំធាតុក្នុងបញ្ជី |

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** កុំប្រើ `v-if` និង `v-for` នៅលើ HTML tag តែមួយឱ្យសោះ! នៅក្នុង Vue 3 `v-if` មានអាទិភាពខ្ពស់ជាង `v-for` ដែលអាចបង្កកំហុស។ សូមរុំ `v-for` ដោយ `<template v-for="...">` ហើយដាក់ `v-if` នៅខាងក្នុងវិញ។

> **គន្លឹះ៖** ជៀសវាងប្រើ index (`(item, index) in list`) ជា `:key` ប្រសិនបើបញ្ជីអាចបន្ថែម លុប ឬប្តូរលំដាប់បាន។ ប្រើ `id` ដែលមិនស្ទួនគ្នាជានិច្ច។

> **គន្លឹះ៖** ប្រើ `v-show` សម្រាប់ធាតុដែលបិទបើកញឹកញាប់ (ដូចជា Dropdown menu) និងប្រើ `v-if` សម្រាប់ផ្នែកដែលកម្រប្តូរ។

---

## លំហាត់អនុវត្ត

1. បង្កើត Array នៃម្ហូបដែលអ្នកចូលចិត្តចំនួន ៤ មុខ ដែលមាន `id`, `name`, និង `spicy` (Boolean)។
2. បង្ហាញម្ហូបទាំងនោះក្នុង `<ul>` ដោយប្រើ `v-for` និង `:key="food.id"`។
3. ប្រើ `v-if` នៅក្នុង `<li>` ដើម្បីបង្ហាញរូបម្ទេស (`🌶️`) ចំពោះម្ហូបណាដែល `spicy` ស្មើ `true` ហើយភ្ជាប់ attribute `title` ដោយប្រើ `:title`។
