# Lesson 8: State Management with Pinia

## In Simple Words

Passing props down 4 or 5 levels of components ("prop drilling") gets painful fast. **Pinia** is Vue's official state management library. Think of a Pinia store as a shared backpack that *any* component in your app can read from and update directly—whether it is the navbar, a sidebar, or a deep child component.

A Pinia store has three parts:
- **`state`** (`ref`): The shared data.
- **`getters`** (`computed`): Derived data from the state.
- **`actions`** (functions): Methods that update the state (including async API calls).

---

## Setting Up Pinia

```bash
npm install pinia
```

Register Pinia in `src/main.js`:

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

## Example 1: Defining a Setup Store (`src/stores/counter.js`)

In Pinia, "Setup Stores" use the exact same `ref`, `computed`, and functions you already know from `<script setup>`.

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

## Example 2: Using the Store in Any Component

Use `storeToRefs()` when destructuring state or getters so they stay reactive. Actions (functions) can be destructured normally.

```vue
<!-- src/App.vue -->
<script setup>
import { storeToRefs } from 'pinia'
import { useCounterStore } from './stores/counter'

const counterStore = useCounterStore()

// Keep reactivity for state & getters using storeToRefs()
const { count, doubleCount } = storeToRefs(counterStore)
// Actions can be destructured directly
const { increment, reset } = counterStore
</script>

<template>
  <div>
    <p>Count: {{ count }}</p>
    <p>Double: {{ doubleCount }}</p>
    <button @click="increment">+1</button>
    <button @click="reset">Reset</button>
  </div>
</template>
```

---

## Quick Reference

| Concept | Purpose |
|---|---|
| `createPinia()` | Creates Pinia plugin instance for `app.use()` |
| `defineStore('id', () => ...)` | Defines a reusable Setup Store |
| `useXxxStore()` | Accesses the store inside a component |
| `storeToRefs(store)` | Destructures state/getters without losing reactivity |

---

## Common Mistakes & Tips

> **Tip:** Never destructure state directly like `const { count } = useCounterStore()`—that breaks reactivity! Always wrap it in `storeToRefs(store)` or access `counterStore.count`.

> **Tip:** Keep API calls and business logic inside store **actions** rather than inside components, so multiple components can reuse the same logic cleanly.

---

## Mini Exercise

1. Install `pinia` and register `createPinia()` in `src/main.js`.
2. Create `src/stores/user.js` with `name` (`ref('Guest')`), `isLoggedIn` (`computed`), and actions `login(newName)` and `logout()`.
3. Use `useUserStore()` in two different components (e.g., `Navbar.vue` and `ProfileView.vue`) and verify that logging in updates both components instantly.
