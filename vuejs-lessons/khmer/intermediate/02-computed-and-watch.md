# មេរៀនទី ៦៖ `computed` និង `watch`

## ពន្យល់ឱ្យងាយយល់

ពេលខ្លះអ្នកត្រូវការតម្លៃដែល **គណនា** ចេញពីទិន្នន័យដែលមានស្រាប់ (ដូចជាតម្លៃសរុបក្នុងកន្ត្រកទំនិញ) ឬអ្នកត្រូវការ **ឆ្លើយតប** ពេលទិន្នន័យមួយផ្លាស់ប្តូរ (ដូចជាការរក្សាទុកក្នុង `localStorage` ឬហៅ API)។

- **`computed()`** បង្កើតតម្លៃថ្មីដែលគណនាចេញពី state ហើយរក្សាទុកក្នុង cache។ វាគណនាឡើងវិញតែពេលទិន្នន័យដើមរបស់វាប្តូរប៉ុណ្ណោះ។
- **`watch()`** ដំណើរការ side effect (ដូចជា log, ទាញ API, ឬរក្សាទុកទិន្នន័យ) រាល់ពេល `ref` ឬ getter ដែលវាតាមដានមានការផ្លាស់ប្តូរ។

---

## ឧទាហរណ៍ទី ១៖ ការគណនាទិន្នន័យជាមួយ `computed()`

ប្រើ `computed()` ជំនួសឱ្យការសរសេរគណនាលេខស្មុគស្មាញនៅក្នុង `<template>`។

```vue
<script setup>
import { ref, computed } from 'vue'

const cart = ref([
  { id: 1, name: 'សៀវភៅ', price: 5, qty: 2 },
  { id: 2, name: 'ប៊ិច', price: 1.5, qty: 4 }
])

// ធ្វើបច្ចុប្បន្នភាពដោយស្វ័យប្រវត្តិពេលទំនិញ ឬចំនួនផ្លាស់ប្តូរ
const totalPrice = computed(() => {
  return cart.value.reduce((sum, item) => sum + item.price * item.qty, 0)
})

const itemCount = computed(() => {
  return cart.value.reduce((sum, item) => sum + item.qty, 0)
})
</script>

<template>
  <div>
    <h3>កន្ត្រកទំនិញ ({{ itemCount }} មុខ)</h3>
    <p>សរុប៖ ${{ totalPrice.toFixed(2) }}</p>
  </div>
</template>
```

---

## ឧទាហរណ៍ទី ២៖ ការចម្រោះបញ្ជី (Filter) ជាមួយ `computed()`

`computed()` សាកសមបំផុតសម្រាប់ប្រអប់ស្វែងរក (search bar) ដោយមិនប៉ះពាល់ Array ដើមឡើយ។

```vue
<script setup>
import { ref, computed } from 'vue'

const searchQuery = ref('')
const students = ref(['សុខា', 'ដារ៉ា', 'បុប្ផា', 'វណ្ណា', 'ស្រីនាង'])

const filteredStudents = computed(() => {
  const q = searchQuery.value.toLowerCase().trim()
  if (!q) return students.value
  return students.value.filter((name) => name.toLowerCase().includes(q))
})
</script>

<template>
  <div>
    <input v-model="searchQuery" placeholder="ស្វែងរកឈ្មោះសិស្ស..." />
    <ul>
      <li v-for="student in filteredStudents" :key="student">
        {{ student }}
      </li>
    </ul>
  </div>
</template>
```

---

## ឧទាហរណ៍ទី ៣៖ ការប្រើ `watch()` សម្រាប់ Side Effects

ប្រើ `watch()` ពេលអ្នកចង់ដំណើរការកូដឆ្លើយតបនឹងការផ្លាស់ប្តូរ state ដូចជាការរក្សាទុក theme ក្នុង `localStorage`។

```vue
<script setup>
import { ref, watch } from 'vue'

const theme = ref(localStorage.getItem('theme') || 'light')

// ដំណើរការរាល់ពេល `theme` ផ្លាស់ប្តូរ
watch(theme, (newVal, oldVal) => {
  console.log(`Theme បានប្តូរពី ${oldVal} ទៅ ${newVal}`)
  localStorage.setItem('theme', newVal)
})
</script>

<template>
  <button @click="theme = theme === 'light' ? 'dark' : 'light'">
    Theme បច្ចុប្បន្ន៖ {{ theme }}
  </button>
</template>
```

---

## តារាងសង្ខេបរហ័ស

| មុខងារ | `computed()` | `watch()` |
|---|---|---|
| ការប្រើប្រាស់ចម្បង | គណនា/បំប្លែងទិន្នន័យសម្រាប់បង្ហាញ | ដំណើរការ side effects (API, `localStorage`) |
| ត្រឡប់តម្លៃវិញឬទេ? | បាទ/ចាស (ជា read-only `Ref`) | ទេ |
| Caching | រក្សាទុកក្នុង cache រហូតទិន្នន័យដើមប្តូរ | រត់រាល់ពេលទិន្នន័យដែលតាមដានប្តូរ |
| ជម្រើសបន្ថែម | Getter (ឬ `{ get, set }`) | `{ immediate: true, deep: true }` |

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** កុំដំណើរការ side effects (ដូចជា `fetch()` ឬ `localStorage.setItem()`) នៅខាងក្នុង `computed()` ឱ្យសោះ។ រក្សា `computed()` ឱ្យបរិសុទ្ធ—សម្រាប់តែគណនា និង return តម្លៃប៉ុណ្ណោះ។

> **គន្លឹះ៖** បើអ្នកចង់ឱ្យ `watch()` រត់ភ្លាមៗមួយដងពេល component ទើបដំណើរការ សូមបន្ថែម `{ immediate: true }` ជា parameter ទី ៣៖ `watch(source, callback, { immediate: true })`។

---

## លំហាត់អនុវត្ត

1. បង្កើត `price` ref និង `discountPercent` ref (ទាំងពីរជាលេខ)។
2. បង្កើត `computed` property ឈ្មោះ `finalPrice` ដែលគណនា `price * (1 - discountPercent / 100)`។
3. បន្ថែម `watch` លើ `finalPrice` ដើម្បី `console.log("តម្លៃល្អណាស់!")` រាល់ពេល `finalPrice` ធ្លាក់ចុះក្រោម `20`។
