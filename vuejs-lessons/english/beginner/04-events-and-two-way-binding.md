# Lesson 4: Events and Two-Way Binding

## In Simple Words

Websites are not just for reading—users click buttons, type into search boxes, and submit forms. In Vue:
- **Event handling** (`v-on:` or `@`) lets you run a function when the user clicks, types, or submits.
- **Two-way binding** (`v-model`) connects an `<input>`, `<select>`, or `<textarea>` directly to a `ref`. When the user types, the `ref` updates; when your code changes the `ref`, the input box updates automatically!

---

## Example 1: Handling Events with `@` and Modifiers

`@click` is shorthand for `v-on:click`. Vue also gives you handy **event modifiers** like `.prevent` (stops a form from refreshing the page) and `.enter` (runs only when the Enter key is pressed).

```vue
<script setup>
import { ref } from 'vue'

const message = ref('Click a button!')

function greet(name) {
  message.value = `Hello, ${name}!`
}

function handleSubmit() {
  message.value = 'Form submitted without page reload!'
}
</script>

<template>
  <div>
    <p>{{ message }}</p>

    <!-- Passing an argument to a handler -->
    <button @click="greet('Vanna')">Greet Vanna</button>

    <!-- .prevent stops the default browser form refresh -->
    <form @submit.prevent="handleSubmit">
      <button type="submit">Submit Form</button>
    </form>
  </div>
</template>
```

---

## Example 2: Two-Way Binding with `v-model`

`v-model` works with text inputs, checkboxes, radio buttons, and dropdowns.

```vue
<script setup>
import { ref } from 'vue'

const name = ref('')
const subscribed = ref(false)
const role = ref('student')
</script>

<template>
  <div class="form-box">
    <!-- Text input -->
    <label>
      Name:
      <input v-model.trim="name" placeholder="Enter your name" />
    </label>

    <!-- Checkbox (binds to boolean) -->
    <label>
      <input type="checkbox" v-model="subscribed" />
      Subscribe to newsletter
    </label>

    <!-- Select dropdown -->
    <label>
      Role:
      <select v-model="role">
        <option value="student">Student</option>
        <option value="developer">Developer</option>
      </select>
    </label>

    <hr />
    <p>Preview: {{ name || 'Anonymous' }} ({{ role }}) — Subscribed: {{ subscribed }}</p>
  </div>
</template>
```

---

## Example 3: Adding Items to a List on Enter

Combine `@keyup.enter` and `v-model` to build a fast interactive input.

```vue
<script setup>
import { ref } from 'vue'

const newItem = ref('')
const items = ref(['Buy milk', 'Practice Vue'])

function addItem() {
  if (!newItem.value.trim()) return
  items.value.push(newItem.value.trim())
  newItem.value = '' // Clear the input box automatically!
}
</script>

<template>
  <div>
    <input
      v-model="newItem"
      @keyup.enter="addItem"
      placeholder="Type and press Enter"
    />
    <button @click="addItem">Add</button>

    <ul>
      <li v-for="(item, i) in items" :key="i">{{ item }}</li>
    </ul>
  </div>
</template>
```

---

## Quick Reference

| Syntax | Purpose |
|---|---|
| `@click="fn"` | Runs `fn` when clicked (shorthand for `v-on:click`) |
| `@submit.prevent="fn"` | Submits form without reloading the browser |
| `@keyup.enter="fn"` | Runs `fn` only when the Enter key is released |
| `v-model="state"` | Two-way binding between form input and `ref` |
| `v-model.trim="state"` | Automatically trims leading/trailing whitespace |
| `v-model.number="state"` | Automatically converts input string to a number |

---

## Common Mistakes & Tips

> **Tip:** Always use `@submit.prevent` on `<form>` tags! Without `.prevent`, submitting a form reloads the entire page and wipes out all your Vue state.

> **Tip:** When binding a numeric input like `<input type="number" v-model.number="age" />`, add the `.number` modifier so `age.value` stays a JavaScript number instead of becoming a string.

---

## Mini Exercise

1. Build a simple **Tip Calculator** component with two `v-model.number` inputs: `billAmount` and `tipPercent`.
2. Add a `<form @submit.prevent="calculate">` with a button, or display the live tip amount (`billAmount * tipPercent / 100`).
3. Add a "Reset" button with `@click` that sets both inputs back to `0`.
