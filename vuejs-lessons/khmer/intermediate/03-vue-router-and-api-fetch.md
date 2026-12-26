# មេរៀនទី ៧៖ Vue Router និងការទាញទិន្នន័យ API

## ពន្យល់ឱ្យងាយយល់

កម្មវិធីគេហទំព័រពិតប្រាកដមានទំព័រច្រើន (ដូចជា `/`, `/about`, `/users/42`) និងទាញទិន្នន័យពី Backend APIs។
- **Vue Router** អនុញ្ញាតឱ្យអ្នកប្តូរទំព័រ component ផ្សេងៗដោយមិនបាច់ reload browser ឡើយ (ហៅថា Single-Page Application ឬ SPA)។
- **`onMounted()` + `fetch()`** អនុញ្ញាតឱ្យអ្នកទាញទិន្នន័យពី API ភ្លាមៗពេល component បង្ហាញខ្លួនលើអេក្រង់។

---

## ការដំឡើង Vue Router

```bash
npm install vue-router@4
```

បង្កើត `src/router/index.js` រួចភ្ជាប់វាក្នុង `src/main.js`៖

```javascript
// src/router/index.js
import { createRouter, createWebHistory } from 'vue-router'
import HomeView from '../views/HomeView.vue'
import UsersView from '../views/UsersView.vue'

const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', name: 'home', component: HomeView },
    { path: '/users', name: 'users', component: UsersView }
  ]
})

export default router
```

```javascript
// src/main.js
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'

createApp(App).use(router).mount('#app')
```

---

## ឧទាហរណ៍ទី ១៖ ការប្តូរទំព័រដោយ `<RouterLink>` និង `<RouterView>`

ប្រើ `<RouterLink>` ជំនួស `<a>` ដើម្បីឱ្យ Vue ប្តូរទំព័រភ្លាមៗដោយគ្មានការ reload ទំព័រ។

```vue
<!-- src/App.vue -->
<template>
  <nav class="navbar">
    <RouterLink to="/">ទំព័រដើម</RouterLink> |
    <RouterLink to="/users">អ្នកប្រើប្រាស់</RouterLink>
  </nav>

  <!-- Component នៃទំព័រដែលត្រូវគ្នានឹងបង្ហាញនៅទីនេះ -->
  <main>
    <RouterView />
  </main>
</template>
```

---

## ឧទាហរណ៍ទី ២៖ ការទាញទិន្នន័យ API ក្នុង `onMounted()`

ត្រូវតាមដានស្ថានភាព `loading` និង `error` ជានិច្ច ដើម្បីឱ្យអ្នកប្រើដឹងថាកម្មវិធីកំពុងដំណើរការ។

```vue
<!-- src/views/UsersView.vue -->
<script setup>
import { ref, onMounted } from 'vue'

const users = ref([])
const loading = ref(true)
const error = ref(null)

onMounted(async () => {
  try {
    const res = await fetch('https://jsonplaceholder.typicode.com/users')
    if (!res.ok) throw new Error(`HTTP error: ${res.status}`)
    users.value = await res.json()
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
})
</script>

<template>
  <div>
    <h2>បញ្ជីអ្នកប្រើប្រាស់</h2>
    <p v-if="loading">កំពុងទាញទិន្នន័យ...</p>
    <p v-else-if="error" style="color: red">កំហុស៖ {{ error }}</p>
    <ul v-else>
      <li v-for="user in users" :key="user.id">
        {{ user.name }} ({{ user.email }})
      </li>
    </ul>
  </div>
</template>
```

---

## តារាងសង្ខេបរហ័ស

| API / Component | មុខងារ |
|---|---|
| `createRouter` / `createWebHistory` | កំណត់រចនាសម្ព័ន្ធ routing ក្នុង client |
| `<RouterLink to="/path">` | តំណភ្ជាប់ទំព័រដោយមិន reload |
| `<RouterView />` | កន្លែងបង្ហាញ component នៃទំព័របច្ចុប្បន្ន |
| `useRouter()` | ប្តូរទំព័រតាមកូដ (`router.push('/users')`) |
| `useRoute()` | អាន route params បច្ចុប្បន្ន (`route.params.id`) |
| `onMounted(fn)` | Lifecycle hook រត់ក្រោយពេល component បង្ហាញក្នុង DOM |

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** ត្រូវដាក់ `fetch()` ក្នុង `try / catch / finally` និងពិនិត្យ `if (!res.ok)` ជានិច្ច! `fetch()` មិនបោះ error ដោយស្វ័យប្រវត្តិពេលជួប HTTP 404 ឬ 500 ទេ។

> **គន្លឹះ៖** ប្រើ `<RouterLink>` សម្រាប់ទំព័រខាងក្នុងកម្មវិធី និងប្រើ `<a href="https://...">` សម្រាប់តែគេហទំព័រខាងក្រៅប៉ុណ្ណោះ។

---

## លំហាត់អនុវត្ត

1. ដំឡើង `vue-router@4` ហើយបង្កើត route ២ គឺ `/` (`HomeView.vue`) និង `/posts` (`PostsView.vue`)។
2. នៅក្នុង `PostsView.vue` ទាញអត្ថបទ ៥ ដំបូងពី `https://jsonplaceholder.typicode.com/posts?_limit=5` នៅក្នុង `onMounted`។
3. បង្ហាញសារ `"កំពុងផ្ទុក..."` ពេលរង់ចាំ ដោះស្រាយ error និងបង្ហាញ `title` របស់អត្ថបទនីមួយៗ។
