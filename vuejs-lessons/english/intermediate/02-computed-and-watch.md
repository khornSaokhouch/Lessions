# Lesson 6: `computed` and `watch`

## In Simple Words

Sometimes you need values that are **calculated** from existing state (like a shopping cart's total price), or you need to **react** when a value changes (like saving to `localStorage` or calling an API).

- **`computed()`** creates a derived, cached value. It only recalculates when its dependencies change.
- **`watch()`** runs a side effect (like logging, fetching data, or saving) whenever a specific `ref` or getter changes.

---

## Example 1: Derived State with `computed()`

Use `computed()` instead of repeating math or filtering logic inside your `<template>`.

```vue
<script setup>
import { ref, computed } from 'vue'

const cart = ref([
  { id: 1, name: 'Notebook', price: 5, qty: 2 },
  { id: 2, name: 'Pen', price: 1.5, qty: 4 }
])

// Automatically updates when cart items or quantities change
const totalPrice = computed(() => {
  return cart.value.reduce((sum, item) => sum + item.price * item.qty, 0)
})

const itemCount = computed(() => {
  return cart.value.reduce((sum, item) => sum + item.qty, 0)
})
</script>

<template>
  <div>
    <h3>Shopping Cart ({{ itemCount }} items)</h3>
    <p>Total: ${{ totalPrice.toFixed(2) }}</p>
  </div>
</template>
```

---

## Example 2: Filtering a List with `computed()`

`computed()` is perfect for live search bars without modifying the original array.

```vue
<script setup>
import { ref, computed } from 'vue'

const searchQuery = ref('')
const students = ref(['Sokha', 'Dara', 'Bopha', 'Vanna', 'Sreyneang'])

const filteredStudents = computed(() => {
  const q = searchQuery.value.toLowerCase().trim()
  if (!q) return students.value
  return students.value.filter((name) => name.toLowerCase().includes(q))
})
</script>

<template>
  <div>
    <input v-model="searchQuery" placeholder="Search students..." />
    <ul>
      <li v-for="student in filteredStudents" :key="student">
        {{ student }}
      </li>
    </ul>
  </div>
</template>
```

---

## Example 3: Side Effects with `watch()`

Use `watch()` when you need to run code in response to a state change—such as persisting a theme setting to `localStorage`.

```vue
<script setup>
import { ref, watch } from 'vue'

const theme = ref(localStorage.getItem('theme') || 'light')

// Runs whenever `theme` changes
watch(theme, (newVal, oldVal) => {
  console.log(`Theme changed from ${oldVal} to ${newVal}`)
  localStorage.setItem('theme', newVal)
})
</script>

<template>
  <button @click="theme = theme === 'light' ? 'dark' : 'light'">
    Current Theme: {{ theme }}
  </button>
</template>
```

---

## Quick Reference

| Feature | `computed()` | `watch()` |
|---|---|---|
| Primary use | Calculate/transform data for display | Perform side effects (API calls, `localStorage`) |
| Returns a value? | Yes (a read-only `Ref`) | No |
| Caching | Cached until dependencies change | Runs every time watched source changes |
| Options | Getter (or `{ get, set }`) | `{ immediate: true, deep: true }` |

---

## Common Mistakes & Tips

> **Tip:** Never perform side effects (like `fetch()` or `localStorage.setItem()`) inside a `computed()` function. Keep `computed()` pure—it should only calculate and return a value.

> **Tip:** If you need `watch()` to also run once immediately when the component loads, pass `{ immediate: true }` as the third argument: `watch(source, callback, { immediate: true })`.

---

## Mini Exercise

1. Create a `price` ref and a `discountPercent` ref (both numbers).
2. Create a `computed` property called `finalPrice` that returns `price * (1 - discountPercent / 100)`.
3. Add a `watch` on `finalPrice` that logs `"Great deal!"` to the console whenever `finalPrice` drops below `20`.
