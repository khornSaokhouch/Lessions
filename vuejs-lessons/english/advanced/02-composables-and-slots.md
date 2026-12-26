# Lesson 9: Composables and Slots

## In Simple Words

As you build larger Vue apps, you will want to reuse two different things:
1. **Reusable Logic → Composables:** A composable is a JavaScript function (named `useSomething`) that uses Vue's Composition API (`ref`, `onMounted`, etc.) so you can share stateful logic across multiple components.
2. **Reusable UI Layouts → Slots:** Slots let a parent component pass custom HTML or other components *inside* a child component (like a `<Modal>` or `<Card>` wrapper).

---

## Example 1: Creating and Using a Composable (`useLocalStorage.js`)

Composables let you extract repetitive logic out of components into clean, testable functions.

```javascript
// src/composables/useLocalStorage.js
import { ref, watch } from 'vue'

export function useLocalStorage(key, defaultValue) {
  const saved = localStorage.getItem(key)
  const data = ref(saved ? JSON.parse(saved) : defaultValue)

  // Automatically sync changes back to localStorage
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

Use it in any component with a single line:

```vue
<!-- src/App.vue -->
<script setup>
import { useLocalStorage } from './composables/useLocalStorage'

const username = useLocalStorage('username', 'Visitor')
</script>

<template>
  <input v-model="username" placeholder="Saved automatically!" />
</template>
```

---

## Example 2: Default and Named Slots (`BaseCard.vue`)

Slots let you build flexible wrapper components. Use `<slot>` for default content and `<slot name="...">` for named sections.

```vue
<!-- src/components/BaseCard.vue -->
<template>
  <div class="card">
    <header class="card-header">
      <!-- Named slot with fallback content -->
      <slot name="header">Default Title</slot>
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

Parent component filling the slots with `#slotName` (shorthand for `v-slot:slotName`):

```vue
<!-- src/App.vue -->
<script setup>
import BaseCard from './components/BaseCard.vue'
</script>

<template>
  <BaseCard>
    <template #header>
      <h3>Vue 3 Tip</h3>
    </template>

    <p>Composables share logic; slots share layout!</p>

    <template #footer>
      <small>Updated today</small>
    </template>
  </BaseCard>
</template>
```

---

## Quick Reference

| Pattern | Purpose | Convention / Syntax |
|---|---|---|
| Composable | Reuse stateful JS logic across components | File/function starts with `use...` (`useFetch`) |
| Default Slot | Pass main inner HTML into a child | `<slot />` in child |
| Named Slot | Pass content into specific regions | `<slot name="header" />` + `<template #header>` |
| Fallback Content | Default UI if parent provides nothing | `<slot>Default text</slot>` |

---

## Common Mistakes & Tips

> **Tip:** Always name composables starting with `use` (e.g., `useCounter`, `useAuth`). This is a standard Vue convention so other developers immediately know it uses reactive Vue APIs.

> **Tip:** Call composables **synchronously** at the top level of `<script setup>`, not inside `setTimeout` or `if` blocks, so Vue can properly track lifecycle hooks like `onMounted`.

---

## Mini Exercise

1. Create a composable `src/composables/useCounter.js` that accepts an `initialValue` (default `0`) and returns `{ count, increment, decrement, reset }`.
2. Create a `BaseModal.vue` component with a `#title` named slot and a default `<slot />` for the modal body.
3. Combine both in `App.vue` to display a modal containing a working counter.
