# មេរៀនទី ៨៖ ការគ្រប់គ្រង State ជាមួយ Pinia

## ពន្យល់ឱ្យងាយយល់

ការបញ្ជូន props ចុះទៅ component កូន ៤ ឬ ៥ ជាន់ ("prop drilling") ធ្វើឱ្យកូដរញ៉េរញ៉ៃ។ **Pinia** គឺជាបណ្ណាល័យគ្រប់គ្រង state ផ្លូវការរបស់ Vue។ ស្រមៃថា Pinia store ដូចជាកាបូបរួមមួយដែល component *ណាមួយ* ក្នុងកម្មវិធីអាចអាន និងកែប្រែទិន្នន័យដោយផ្ទាល់បាន មិនថាជា Navbar, Sidebar ឬ component ជាន់ជ្រៅឡើយ។

Pinia store មាន ៣ ផ្នែក៖
- **`state`** (`ref`)៖ ទិន្នន័យរួម។
- **`getters`** (`computed`)៖ ទិន្នន័យដែលគណនាចេញពី state។
- **`actions`** (functions)៖ មុខងារសម្រាប់កែប្រែ state (រួមទាំងការហៅ API)។

---

## ការដំឡើង Pinia

```bash
npm install pinia
```

ចុះឈ្មោះ Pinia ក្នុង `src/main.js`៖

```javascript
// src/main.js
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'

const app = createApp(App)
app.use(createPinia())
app.mount('#app')
```

---

## ឧទាហរណ៍ទី ១៖ ការបង្កើត Setup Store (`src/stores/counter.js`)

នៅក្នុង Pinia "Setup Stores" ប្រើ `ref`, `computed`, និង functions ដូចគ្នាបេះបិទនឹង `<script setup>` ដែលអ្នកបានរៀនរួចមកហើយ។

```javascript
// src/stores/counter.js
import { ref, computed } from 'vue'
import { defineStore } from 'pinia'

export const useCounterStore = defineStore('counter', () => {
  // State
  const count = ref(0)

  // Getters
  const doubleCount = computed(() => count.value * 2)

  // Actions
  function increment() {
    count.value++
  }

  function reset() {
    count.value = 0
  }

  return { count, doubleCount, increment, reset }
})
```

---

## ឧទាហរណ៍ទី ២៖ ការប្រើ Store ក្នុង Component ណាមួយ

ប្រើ `storeToRefs()` ពេល destructure state ឬ getters ដើម្បីរក្សា reactivity។ ចំពោះ Actions (functions) អាច destructure ធម្មតាបាន។

```vue
<!-- src/App.vue -->
<script setup>
import { storeToRefs } from 'pinia'
import { useCounterStore } from './stores/counter'

const counterStore = useCounterStore()

// រក្សា reactivity សម្រាប់ state & getters ដោយប្រើ storeToRefs()
const { count, doubleCount } = storeToRefs(counterStore)
// Actions អាច destructure ដោយផ្ទាល់បាន
const { increment, reset } = counterStore
</script>

<template>
  <div>
    <p>ចំនួន៖ {{ count }}</p>
    <p>គុណពីរ៖ {{ doubleCount }}</p>
    <button @click="increment">+1</button>
    <button @click="reset">សារឡើងវិញ</button>
  </div>
</template>
```

---

## តារាងសង្ខេបរហ័ស

| គោលគំនិត | មុខងារ |
|---|---|
| `createPinia()` | បង្កើត Pinia plugin instance សម្រាប់ `app.use()` |
| `defineStore('id', () => ...)` | បង្កើត Setup Store ដែលអាចប្រើឡើងវិញបាន |
| `useXxxStore()` | ហៅប្រើ store នៅក្នុង component |
| `storeToRefs(store)` | Destructure state/getters ដោយមិនបាត់បង់ reactivity |

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** កុំ destructure state ដោយផ្ទាល់ដូច `const { count } = useCounterStore()` ព្រោះវាធ្វើឱ្យបាត់ reactivity! ត្រូវប្រើ `storeToRefs(store)` ជានិច្ច ឬសរសេរ `counterStore.count`។

> **គន្លឹះ៖** គួរទុកការហៅ API និង business logic នៅក្នុង store **actions** ជាជាងដាក់ក្នុង component ដើម្បីឱ្យ component ច្រើនអាចប្រើរួមគ្នាបានស្អាត។

---

## លំហាត់អនុវត្ត

1. ដំឡើង `pinia` ហើយចុះឈ្មោះ `createPinia()` ក្នុង `src/main.js`។
2. បង្កើត `src/stores/user.js` ដែលមាន `name` (`ref('ភ្ញៀវ')`), `isLoggedIn` (`computed`), និង actions `login(newName)` ព្រមទាំង `logout()`។
3. ប្រើ `useUserStore()` នៅក្នុង component ២ ផ្សេងគ្នា (ឧ. `Navbar.vue` និង `ProfileView.vue`) ហើយពិនិត្យមើលថាការ login ធ្វើឱ្យ component ទាំងពីរ update ព្រមគ្នាភ្លាម។
