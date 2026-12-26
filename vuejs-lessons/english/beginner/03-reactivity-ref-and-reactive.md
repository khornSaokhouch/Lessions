# Lesson 3: Reactivity: `ref` and `reactive`

## In Simple Words

Normal JavaScript variables do not tell the browser when they change. If you write `let count = 0` and later do `count++`, the HTML on the screen stays `0`.

**Reactivity** is Vue's superpower: when you wrap data in `ref()` or `reactive()`, Vue watches it. The moment the data changes, Vue automatically updates every part of the template that uses it!

- Use **`ref()`** for single values (numbers, strings, booleans) — and it also works great for arrays and objects.
- Use **`reactive()`** for objects when you want to group related properties together without `.value`.

---

## Example 1: Using `ref()` for Primitive Values

Inside `<script setup>`, you read or change a `ref` using `.value`. Inside `<template>`, Vue automatically unwraps it, so you do **not** write `.value`.

```vue
<script setup>
import { ref } from 'vue'

// Create reactive state with ref()
const count = ref(0)
const username = ref('Dara')

function increment() {
  // Always use .value inside <script setup>
  count.value++
}

function reset() {
  count.value = 0
}
</script>

<template>
  <div>
    <p>Player: {{ username }}</p>
    <!-- No .value needed in <template> -->
    <p>Score: {{ count }}</p>
    <button @click="increment">+1</button>
    <button @click="reset">Reset</button>
  </div>
</template>
```

---

## Example 2: Using `reactive()` for Objects

`reactive()` makes an entire object reactive. You access and modify its properties directly without `.value`.

```vue
<script setup>
import { reactive } from 'vue'

// Ideal for grouping related fields like a form or user profile
const user = reactive({
  name: 'Bopha',
  level: 1,
  isOnline: true
})

function levelUp() {
  // No .value needed with reactive()
  user.level++
}

function toggleStatus() {
  user.isOnline = !user.isOnline
}
</script>

<template>
  <div>
    <h3>{{ user.name }} (Level {{ user.level }})</h3>
    <p>Status: {{ user.isOnline ? 'Online' : 'Offline' }}</p>
    <button @click="levelUp">Level Up</button>
    <button @click="toggleStatus">Toggle Status</button>
  </div>
</template>
```

---

## Example 3: `ref()` with Arrays

Many Vue developers prefer `ref()` for everything—including arrays—because replacing the whole array is easy (`items.value = []`).

```vue
<script setup>
import { ref } from 'vue'

const tasks = ref(['Learn ref', 'Build a counter'])

function addTask() {
  tasks.value.push(`New Task #${tasks.value.length + 1}`)
}
</script>

<template>
  <div>
    <button @click="addTask">Add Task</button>
    <ul>
      <li v-for="(task, index) in tasks" :key="index">{{ task }}</li>
    </ul>
  </div>
</template>
```

---

## Quick Reference

| Feature | `ref()` | `reactive()` |
|---|---|---|
| Best for | Primitives, arrays, or any type | Objects with grouped properties |
| Access in `<script setup>` | `myRef.value` | `myObj.prop` |
| Access in `<template>` | `{{ myRef }}` | `{{ myObj.prop }}` |
| Reassigning whole value | `myRef.value = newValue` (works) | `myObj = newObj` (breaks reactivity!) |

---

## Common Mistakes & Tips

> **Tip:** If you forget `.value` inside `<script setup>` (e.g., `count++` instead of `count.value++`), JavaScript will fail or not update the ref. Always double-check `.value` in your script!

> **Tip:** Never reassign a `reactive()` variable directly (`user = { name: 'New' }`), and do not destructure it (`const { name } = user`)—both break reactivity. If you are unsure which to use, **default to `ref()`**.

---

## Mini Exercise

1. Create a `ref` called `likes` starting at `0` and a `reactive` object called `post` with `title` and `author`.
2. Display the post title, author, and like count in the template.
3. Add a button that increments `likes.value` by `1` and another button that changes `post.title` when clicked.
