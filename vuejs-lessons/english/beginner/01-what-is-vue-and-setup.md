# Lesson 1: What Is Vue and Setup

## In Simple Words

Imagine building a house with LEGO bricks instead of carving it out of a single stone block. **Vue.js** (pronounced "view") is a progressive JavaScript framework for building interactive user interfaces (UIs) out of small, reusable pieces called **components**.

In plain HTML/JavaScript, when data changes, you have to manually find elements in the DOM (`document.getElementById`) and update their text. In Vue 3, you describe *what* the UI should look like based on your data, and Vue automatically updates the page whenever that data changes.

Today we use **Vue 3** with the **Composition API** and `<script setup>`, which is the modern, clean, and recommended way to write Vue applications.

---

## Setting Up a Vue 3 Project

The official tool to create a Vue 3 project is `create-vue` (powered by Vite, an ultra-fast build tool).

```bash
# 1. Create a new Vue 3 project (answer the interactive prompts)
npm create vue@latest my-vue-app

# 2. Move into the project folder
cd my-vue-app

# 3. Install dependencies
npm install

# 4. Start the development server
npm run dev
```

When you open the local URL shown in your terminal (usually `http://localhost:5173`), your Vue app is live!

---

## Example 1: Anatomy of a Single-File Component (`App.vue`)

In Vue, a component usually lives in a `.vue` file. It has three sections: `<script setup>` (logic), `<template>` (HTML), and `<style scoped>` (CSS).

```vue
<!-- src/App.vue -->
<script setup>
// JavaScript logic goes here
const appTitle = 'My First Vue 3 App'
const learnerName = 'Sokha'
</script>

<template>
  <!-- HTML template with {{ }} interpolation -->
  <main class="card">
    <h1>{{ appTitle }}</h1>
    <p>Welcome, {{ learnerName }}! You are learning Vue 3.</p>
  </main>
</template>

<style scoped>
/* "scoped" means these styles apply ONLY to this component */
.card {
  max-width: 480px;
  margin: 2rem auto;
  padding: 1.5rem;
  border: 2px solid #42b883;
  border-radius: 10px;
  font-family: sans-serif;
}
</style>
```

---

## Example 2: How Vue Mounts to `index.html` (`src/main.js`)

Vue starts in `src/main.js`, creates the app from `App.vue`, and attaches it to `<div id="app"></div>` in `index.html`.

```javascript
// src/main.js
import { createApp } from 'vue'
import App from './App.vue'

// Create the Vue application instance and mount it to #app in index.html
createApp(App).mount('#app')
```

---

## Quick Reference

| File / Command | Purpose |
|---|---|
| `npm create vue@latest` | Scaffolds a new Vue 3 + Vite project |
| `npm run dev` | Starts the local development server with hot reload |
| `src/main.js` | Entry point that mounts `App.vue` to `#app` |
| `src/App.vue` | Root component of your application |
| `<script setup>` | Modern Composition API syntax for component logic |
| `<style scoped>` | Component-only CSS that will not leak to other files |

---

## Common Mistakes & Tips

> **Tip:** Always install the **Vue - Official** (Volar) extension in VS Code for syntax highlighting, autocomplete, and error checking inside `.vue` files.

> **Tip:** Do not forget `npm install` after creating a project! If you run `npm run dev` before installing packages, Vite will fail with a "command not found" error.

> **Tip:** Every `<style scoped>` block only affects the current component. If you want global styles (like resetting `body` margin), put them in `src/assets/main.css` imported by `main.js`.

---

## Mini Exercise

1. Create a new Vue 3 project using `npm create vue@latest` and start the dev server with `npm run dev`.
2. Open `src/App.vue` and replace its contents with a personal profile card showing your name, your favorite programming language, and your learning goal.
3. Add `<style scoped>` rules to give the card a background color, padding, and rounded corners, then save and watch the browser update automatically.
