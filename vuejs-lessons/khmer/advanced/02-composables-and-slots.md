# មេរៀនទី ៩៖ Composables និង Slots

## ពន្យល់ឱ្យងាយយល់

ពេលបង្កើតកម្មវិធី Vue កាន់តែធំ អ្នកនឹងចង់ប្រើឡើងវិញនូវរឿង ២ យ៉ាង៖
1. **ប្រើ Logic ឡើងវិញ → Composables៖** Composable គឺជា JavaScript function (ដាក់ឈ្មោះផ្តើមដោយ `use...`) ដែលប្រើ Vue Composition API (`ref`, `onMounted` ។ល។) ដើម្បីចែករំលែក stateful logic រវាង component ច្រើន។
2. **ប្រើ UI Layout ឡើងវិញ → Slots៖** Slots អនុញ្ញាតឱ្យ component មេ បញ្ជូន HTML ឬ component ផ្សេងៗ *ចូលទៅខាងក្នុង* component កូន (ដូចជា `<Modal>` ឬ `<Card>`)។

---

## ឧទាហរណ៍ទី ១៖ ការបង្កើត និងប្រើ Composable (`useLocalStorage.js`)

Composables ជួយឱ្យអ្នកទាញយកកូដដដែលៗចេញពី component មកដាក់ជា function ស្អាតមួយ។

```javascript
// src/composables/useLocalStorage.js
import { ref, watch } from 'vue'

export function useLocalStorage(key, defaultValue) {
  const saved = localStorage.getItem(key)
  const data = ref(saved ? JSON.parse(saved) : defaultValue)

  // រក្សាទុកទៅ localStorage ដោយស្វ័យប្រវត្តិពេលទិន្នន័យប្តូរ
  watch(
    data,
    (newValue) => {
      localStorage.setItem(key, JSON.stringify(newValue))
    },
    { deep: true }
  )

  return data
}
```

ប្រើវាក្នុង component ណាមួយដោយសរសេរតែ ១ បន្ទាត់៖

```vue
<!-- src/App.vue -->
<script setup>
import { useLocalStorage } from './composables/useLocalStorage'

const username = useLocalStorage('username', 'អ្នកទស្សនា')
</script>

<template>
  <input v-model="username" placeholder="រក្សាទុកដោយស្វ័យប្រវត្តិ!" />
</template>
```

---

## ឧទាហរណ៍ទី ២៖ Default និង Named Slots (`BaseCard.vue`)

Slots ជួយអ្នកបង្កើត wrapper component ដែលបត់បែនបាន។ ប្រើ `<slot>` សម្រាប់ខ្លឹមសារទូទៅ និង `<slot name="...">` សម្រាប់ផ្នែកដែលមានឈ្មោះជាក់លាក់។

```vue
<!-- src/components/BaseCard.vue -->
<template>
  <div class="card">
    <header class="card-header">
      <!-- Named slot ជាមួយអត្ថបទបម្រុង -->
      <slot name="header">ចំណងជើងដើម</slot>
    </header>

    <div class="card-body">
      <!-- Default slot -->
      <slot />
    </div>

    <footer class="card-footer">
      <slot name="footer" />
    </footer>
  </div>
</template>
```

Component មេបញ្ចូលទិន្នន័យទៅក្នុង slots ដោយប្រើ `#slotName` (ទម្រង់ខ្លីនៃ `v-slot:slotName`)៖

```vue
<!-- src/App.vue -->
<script setup>
import BaseCard from './components/BaseCard.vue'
</script>

<template>
  <BaseCard>
    <template #header>
      <h3>គន្លឹះ Vue 3</h3>
    </template>

    <p>Composables ចែករំលែក logic; Slots ចែករំលែក layout!</p>

    <template #footer>
      <small>បានធ្វើបច្ចុប្បន្នភាពថ្ងៃនេះ</small>
    </template>
  </BaseCard>
</template>
```

---

## តារាងសង្ខេបរហ័ស

| ទម្រង់ | មុខងារ | ទម្លាប់ដាក់ឈ្មោះ / កូដ |
|---|---|---|
| Composable | ប្រើ stateful JS logic ឡើងវិញ | ឯកសារ/function ផ្តើមដោយ `use...` (`useFetch`) |
| Default Slot | បញ្ជូន HTML ធម្មតាចូលក្នុងកូន | `<slot />` ក្នុង component កូន |
| Named Slot | បញ្ជូនខ្លឹមសារចូលកន្លែងជាក់លាក់ | `<slot name="header" />` + `<template #header>` |
| Fallback Content | UI បម្រុងបើមេមិនបានបញ្ជូនអ្វីមក | `<slot>អត្ថបទបម្រុង</slot>` |

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** ត្រូវដាក់ឈ្មោះ composables ផ្តើមដោយ `use` ជានិច្ច (ឧ. `useCounter`, `useAuth`)។ នេះជាស្តង់ដាររបស់ Vue ដើម្បីឱ្យអ្នកដទៃដឹងភ្លាមថាវាប្រើ reactive APIs។

> **គន្លឹះ៖** ហៅ composables នៅជាន់ខាងលើបំផុតនៃ `<script setup>` ដោយផ្ទាល់ កុំហៅនៅក្នុង `setTimeout` ឬ `if` blocks ដើម្បីឱ្យ Vue អាចតាមដាន lifecycle hooks ដូចជា `onMounted` បានត្រឹមត្រូវ។

---

## លំហាត់អនុវត្ត

1. បង្កើត composable `src/composables/useCounter.js` ដែលទទួល `initialValue` (default `0`) ហើយ return `{ count, increment, decrement, reset }`។
2. បង្កើត component `BaseModal.vue` ដែលមាន named slot `#title` និង default `<slot />` សម្រាប់តួខ្លឹមសារ modal។
3. ផ្សំទាំងពីរក្នុង `App.vue` ដើម្បីបង្ហាញ modal ដែលមាន counter ដំណើរការនៅខាងក្នុង។
