# មេរៀនទី ៣៖ Reactivity៖ `ref` និង `reactive`

## ពន្យល់ឱ្យងាយយល់

អថេរ JavaScript ធម្មតាមិនប្រាប់ Browser ពេលតម្លៃរបស់វាផ្លាស់ប្តូរទេ។ បើអ្នកសរសេរ `let count = 0` ហើយក្រោយមកបូក `count++` អេក្រង់ HTML នៅតែបង្ហាញ `0` ដដែល។

**Reactivity** គឺជាចំណុចខ្លាំងរបស់ Vue៖ ពេលអ្នករុំទិន្នន័យក្នុង `ref()` ឬ `reactive()` នោះ Vue នឹងតាមដានវា។ ពេលទិន្នន័យប្តូរភ្លាម Vue នឹងធ្វើបច្ចុប្បន្នភាពលើអេក្រង់ដោយស្វ័យប្រវត្តិ!

- ប្រើ **`ref()`** សម្រាប់តម្លៃទោល (លេខ អក្សរ Boolean) — ហើយវាក៏ប្រើបានល្អសម្រាប់ Array និង Object ផងដែរ។
- ប្រើ **`reactive()`** សម្រាប់ Object ពេលអ្នកចង់ដាក់ទិន្នន័យពាក់ព័ន្ធជាមួយគ្នាដោយមិនបាច់សរសេរ `.value`។

---

## ឧទាហរណ៍ទី ១៖ ការប្រើ `ref()` សម្រាប់តម្លៃទោល

នៅក្នុង `<script setup>` អ្នកត្រូវអាន ឬកែតម្លៃ `ref` ដោយប្រើ `.value`។ ប៉ុន្តែនៅក្នុង `<template>` Vue ដោះ `.value` ឱ្យដោយស្វ័យប្រវត្តិ ដូច្នេះ **មិនបាច់** សរសេរ `.value` ទេ។

```vue
<script setup>
import { ref } from 'vue'

// បង្កើត reactive state ដោយប្រើ ref()
const count = ref(0)
const username = ref('ដារ៉ា')

function increment() {
  // ត្រូវប្រើ .value ជានិច្ចក្នុង <script setup>
  count.value++
}

function reset() {
  count.value = 0
}
</script>

<template>
  <div>
    <p>អ្នកលេង៖ {{ username }}</p>
    <!-- មិនបាច់សរសេរ .value ក្នុង <template> ទេ -->
    <p>ពិន្ទុ៖ {{ count }}</p>
    <button @click="increment">+1</button>
    <button @click="reset">សារឡើងវិញ</button>
  </div>
</template>
```

---

## ឧទាហរណ៍ទី ២៖ ការប្រើ `reactive()` សម្រាប់ Object

`reactive()` ធ្វើឱ្យ Object ទាំងមូលមាន reactivity។ អ្នកអាចកែប្រែ property របស់វាដោយផ្ទាល់ដោយមិនបាច់ប្រើ `.value`។

```vue
<script setup>
import { reactive } from 'vue'

// ល្អសម្រាប់ដាក់ទិន្នន័យជាក្រុម ដូចជា form ឬ user profile
const user = reactive({
  name: 'បុប្ផា',
  level: 1,
  isOnline: true
})

function levelUp() {
  // មិនបាច់ប្រើ .value ជាមួយ reactive() ទេ
  user.level++
}

function toggleStatus() {
  user.isOnline = !user.isOnline
}
</script>

<template>
  <div>
    <h3>{{ user.name }} (កម្រិត {{ user.level }})</h3>
    <p>ស្ថានភាព៖ {{ user.isOnline ? 'Online' : 'Offline' }}</p>
    <button @click="levelUp">ឡើងកម្រិត</button>
    <button @click="toggleStatus">ប្តូរស្ថានភាព</button>
  </div>
</template>
```

---

## ឧទាហរណ៍ទី ៣៖ ការប្រើ `ref()` ជាមួយ Array

អ្នកអភិវឌ្ឍន៍ Vue ជាច្រើនចូលចិត្តប្រើ `ref()` សម្រាប់គ្រប់យ៉ាង រួមទាំង Array ផងដែរ ព្រោះងាយស្រួលជំនួស Array ទាំងមូល (`items.value = []`)។

```vue
<script setup>
import { ref } from 'vue'

const tasks = ref(['រៀន ref', 'បង្កើត Counter'])

function addTask() {
  tasks.value.push(`កិច្ចការថ្មី #${tasks.value.length + 1}`)
}
</script>

<template>
  <div>
    <button @click="addTask">បន្ថែមកិច្ចការ</button>
    <ul>
      <li v-for="(task, index) in tasks" :key="index">{{ task }}</li>
    </ul>
  </div>
</template>
```

---

## តារាងសង្ខេបរហ័ស

| លក្ខណៈ | `ref()` | `reactive()` |
|---|---|---|
| សាកសមសម្រាប់ | តម្លៃទោល Array ឬគ្រប់ប្រភេទ | Object ដែលមានទិន្នន័យជាក្រុម |
| ការប្រើក្នុង `<script setup>` | `myRef.value` | `myObj.prop` |
| ការប្រើក្នុង `<template>` | `{{ myRef }}` | `{{ myObj.prop }}` |
| ការផ្តល់តម្លៃថ្មីទាំងមូល | `myRef.value = newVal` (ដំណើរការ) | `myObj = newObj` (បាត់បង់ reactivity!) |

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** បើអ្នកភ្លេច `.value` នៅក្នុង `<script setup>` (ឧ. `count++` ជំនួស `count.value++`) កូដនឹងមិនដំណើរការត្រឹមត្រូវទេ។ សូមពិនិត្យ `.value` ជានិច្ច!

> **គន្លឹះ៖** កុំផ្តល់តម្លៃថ្មីឱ្យអថេរ `reactive()` ដោយផ្ទាល់ (`user = { name: 'New' }`) ហើយកុំ destructure វា (`const { name } = user`) ព្រោះវាធ្វើឱ្យបាត់ reactivity។ បើមិនប្រាកដថាគួរប្រើមួយណា **សូមប្រើ `ref()` ជាគោល**។

---

## លំហាត់អនុវត្ត

1. បង្កើត `ref` ឈ្មោះ `likes` ចាប់ផ្តើមពី `0` និង `reactive` object ឈ្មោះ `post` ដែលមាន `title` និង `author`។
2. បង្ហាញ `post.title`, `post.author`, និងចំនួន `likes` នៅក្នុង `<template>`។
3. បន្ថែមប៊ូតុងមួយសម្រាប់បូក `likes.value` ម្តង `1` និងប៊ូតុងមួយទៀតសម្រាប់ប្តូរ `post.title` ពេលចុច។
