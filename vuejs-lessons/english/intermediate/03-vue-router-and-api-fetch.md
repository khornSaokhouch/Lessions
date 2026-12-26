# Lesson 7: Vue Router and API Fetch

## In Simple Words

Real web apps have multiple pages (like `/`, `/about`, and `/users/42`) and load data from backend APIs.
- **Vue Router** lets you switch between different page components without reloading the browser (a Single-Page Application, or SPA).
- **`onMounted()` + `fetch()`** lets you load data from an API right when a component appears on screen.

---

## Setting Up Vue Router

```bash
npm install vue-router@4
```

Create `src/router/index.js` and register it in `src/main.js`:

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

## Example 1: Navigation with `<RouterLink>` and `<RouterView>`

Use `<RouterLink>` instead of `<a>` so Vue switches pages instantly without a full browser refresh.

```vue
<!-- src/App.vue -->
<template>
  <nav class="navbar">
    <RouterLink to="/">Home</RouterLink> |
    <RouterLink to="/users">Users</RouterLink>
  </nav>

  <!-- Matched route component renders here -->
  <main>
    <RouterView />
  </main>
</template>
```

---

## Example 2: Fetching API Data in `onMounted()`

Always track `loading` and `error` states so the user sees helpful feedback while waiting for the network.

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
    <h2>Users Directory</h2>
    <p v-if="loading">Loading users...</p>
    <p v-else-if="error" style="color: red">Error: {{ error }}</p>
    <ul v-else>
      <li v-for="user in users" :key="user.id">
        {{ user.name }} ({{ user.email }})
      </li>
    </ul>
  </div>
</template>
```

---

## Quick Reference

| API / Component | Purpose |
|---|---|
| `createRouter` / `createWebHistory` | Configures client-side routing |
| `<RouterLink to="/path">` | Navigation link without page reload |
| `<RouterView />` | Placeholder where the active page component renders |
| `useRouter()` | Programmatic navigation (`router.push('/users')`) |
| `useRoute()` | Read current route params (`route.params.id`) |
| `onMounted(fn)` | Lifecycle hook that runs after component mounts to DOM |

---

## Common Mistakes & Tips

> **Tip:** Always wrap `fetch()` inside `try / catch / finally` and check `if (!res.ok)`! `fetch()` does not automatically throw an error on HTTP 404 or 500 responses.

> **Tip:** Use `<RouterLink>` for internal pages and regular `<a href="https://...">` only for external websites.

---

## Mini Exercise

1. Install `vue-router@4` and set up two routes: `/` (`HomeView.vue`) and `/posts` (`PostsView.vue`).
2. In `PostsView.vue`, fetch the first 5 posts from `https://jsonplaceholder.typicode.com/posts?_limit=5` inside `onMounted`.
3. Show a `"Loading..."` message while fetching, handle any errors, and render each post's `title`.
