# Lesson 2: Template Syntax and Directives

## In Simple Words

A Vue `<template>` looks just like regular HTML, but with superpowers! You can display JavaScript values directly inside HTML using double curly braces `{{ ... }}`, and you can attach special attributes called **directives** (which all start with `v-`) to control how elements behave.

Think of directives as instructions to Vue:
- `v-bind` (or `:`) connects an HTML attribute to a JavaScript variable.
- `v-if` / `v-else` decides whether an element should exist on the page.
- `v-for` repeats an element for every item in a list.

---

## Example 1: Text Interpolation and `v-bind` (`:`)

You cannot use `{{ }}` inside HTML attributes like `src` or `href`. Instead, use `v-bind:attr` or its shorthand `:attr`.

```vue
<script setup>
const courseName = 'Vue 3 Essentials'
const logoUrl = 'https://vuejs.org/images/logo.png'
const isDisabled = false
</script>

<template>
  <div>
    <!-- Mustache syntax for text -->
    <h2>{{ courseName.toUpperCase() }}</h2>

    <!-- Shorthand :src is the same as v-bind:src -->
    <img :src="logoUrl" alt="Vue Logo" width="80" />

    <!-- Boolean attribute binding -->
    <button :disabled="isDisabled">Start Learning</button>
  </div>
</template>
```

---

## Example 2: Conditional Rendering (`v-if`, `v-else-if`, `v-else`, `v-show`)

Use `v-if` when an element should be added or removed from the DOM. Use `v-show` when you only want to toggle CSS `display: none`.

```vue
<script setup>
const score = 85
const showHint = true
</script>

<template>
  <div>
    <!-- Conditional blocks -->
    <p v-if="score >= 90">Grade: A (Excellent!)</p>
    <p v-else-if="score >= 75">Grade: B (Great job!)</p>
    <p v-else>Grade: C (Keep practicing!)</p>

    <!-- v-show keeps the element in the DOM but hides it with CSS -->
    <p v-show="showHint">Hint: Remember to check your console.</p>
  </div>
</template>
```

---

## Example 3: List Rendering (`v-for`)

Use `v-for` to loop through an array. Always include a unique `:key` so Vue can track each item efficiently.

```vue
<script setup>
const lessons = [
  { id: 1, title: 'Setup & Vite', done: true },
  { id: 2, title: 'Template Syntax', done: false },
  { id: 3, title: 'Reactivity', done: false }
]
</script>

<template>
  <ul>
    <!-- Always bind a unique :key when using v-for -->
    <li v-for="lesson in lessons" :key="lesson.id">
      {{ lesson.id }}. {{ lesson.title }}
      <span v-if="lesson.done">✅</span>
    </li>
  </ul>
</template>
```

---

## Quick Reference

| Syntax | Full Form | Purpose |
|---|---|---|
| `{{ value }}` | Interpolation | Displays text or simple JS expressions |
| `:href="url"` | `v-bind:href` | Dynamically binds an HTML attribute |
| `v-if="cond"` | Conditional | Adds/removes element from the DOM |
| `v-show="cond"` | Toggle visibility | Toggles CSS `display: none` |
| `v-for="item in list"` | Loop | Renders an element for each array item |
| `:key="item.id"` | Unique key | Helps Vue track list items accurately |

---

## Common Mistakes & Tips

> **Tip:** Never use `v-if` and `v-for` on the exact same HTML element. In Vue 3, `v-if` has higher priority than `v-for`, which can cause errors. Wrap the loop in a `<template v-for="...">` tag and put `v-if` on the inner element instead.

> **Tip:** Avoid using the array index (`(item, index) in list`) as `:key` if the list can be reordered, filtered, or have items deleted. Use a unique `id` whenever possible.

> **Tip:** Choose `v-show` for elements that toggle very frequently (like a dropdown menu) and `v-if` for things that rarely change (like admin-only panels).

---

## Mini Exercise

1. Create an array of 4 favorite foods, each with `id`, `name`, and `spicy` (boolean).
2. Render them in an unordered list (`<ul>`) using `v-for` with `:key="food.id"`.
3. Use `v-if` inside each `<li>` to display a chili emoji (`🌶️`) next to foods where `spicy` is `true`, and bind a dynamic `title` attribute using `:title`.
