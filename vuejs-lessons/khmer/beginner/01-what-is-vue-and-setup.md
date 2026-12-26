# មេរៀនទី ១៖ តើ Vue.js ជាអ្វី និងការដំឡើង

## ពន្យល់ឱ្យងាយយល់

ស្រមៃថាអ្នកកំពុងសង់ផ្ទះដោយប្រើដុំ LEGO ជំនួសឱ្យការឆ្លាក់ពីថ្មធំតែមួយដុំ។ **Vue.js** (អានថា "វ្យូ") គឺជា JavaScript framework សម្រាប់បង្កើត User Interface (UI) ដែលអាចប្រើឡើងវិញបានជាបំណែកតូចៗហៅថា **Components**។

នៅក្នុង HTML/JavaScript ធម្មតា ពេលទិន្នន័យផ្លាស់ប្តូរ អ្នកត្រូវស្វែងរកធាតុក្នុង DOM (`document.getElementById`) ដោយដៃដើម្បីកែប្រែអត្ថបទ។ ប៉ុន្តែនៅក្នុង Vue 3 អ្នកគ្រាន់តែប្រាប់ពីទម្រង់ UI ដោយផ្អែកលើទិន្នន័យ ហើយ Vue នឹងធ្វើបច្ចុប្បន្នភាពលើអេក្រង់ដោយស្វ័យប្រវត្តិពេលទិន្នន័យប្តូរ។

ក្នុងវគ្គនេះ យើងប្រើ **Vue 3** ជាមួយ **Composition API** និង `<script setup>` ដែលជាវិធីសាស្ត្រថ្មី ស្អាត និងត្រូវបានណែនាំជាផ្លូវការ។

---

## ការដំឡើងគម្រោង Vue 3 ថ្មី

ឧបករណ៍ផ្លូវការសម្រាប់បង្កើតគម្រោង Vue 3 គឺ `create-vue` (ដំណើរការលើ Vite ដែលលឿនខ្លាំង)។

```bash
# ១. បង្កើតគម្រោង Vue 3 ថ្មី
npm create vue@latest my-vue-app

# ២. ចូលទៅកាន់ថតគម្រោង
cd my-vue-app

# ៣. ដំឡើងកញ្ចប់កម្មវិធី (dependencies)
npm install

# ៤. ចាប់ផ្តើមម៉ាស៊ីនមេអភិវឌ្ឍន៍ (dev server)
npm run dev
```

ពេលអ្នកបើក URL ដែលបង្ហាញក្នុង Terminal (ជាទូទៅ `http://localhost:5173`) កម្មវិធី Vue របស់អ្នកនឹងដំណើរការភ្លាម!

---

## ឧទាហរណ៍ទី ១៖ រចនាសម្ព័ន្ធ Single-File Component (`App.vue`)

នៅក្នុង Vue ឯកសារ `.vue` មួយមាន ៣ ផ្នែក៖ `<script setup>` (កូដ Logic), `<template>` (HTML) និង `<style scoped>` (CSS)។

```vue
<!-- src/App.vue -->
<script setup>
// កូដ JavaScript ដាក់នៅទីនេះ
const appTitle = 'កម្មវិធី Vue 3 ដំបូងរបស់ខ្ញុំ'
const learnerName = 'សុខា'
</script>

<template>
  <!-- HTML ជាមួយការបង្ហាញតម្លៃ {{ }} -->
  <main class="card">
    <h1>{{ appTitle }}</h1>
    <p>សូមស្វាគមន៍ {{ learnerName }}! អ្នកកំពុងរៀន Vue 3។</p>
  </main>
</template>

<style scoped>
/* "scoped" មានន័យថា CSS នេះអនុវត្តចំពោះតែ component នេះប៉ុណ្ណោះ */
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

## ឧទាហរណ៍ទី ២៖ របៀប Vue ភ្ជាប់ទៅ `index.html` (`src/main.js`)

Vue ចាប់ផ្តើមពី `src/main.js` បង្កើតកម្មវិធីពី `App.vue` ហើយភ្ជាប់វាទៅ `<div id="app"></div>` ក្នុង `index.html`។

```javascript
// src/main.js
import { createApp } from 'vue'
import App from './App.vue'

// បង្កើត Vue instance ហើយភ្ជាប់ទៅ #app ក្នុង index.html
createApp(App).mount('#app')
```

---

## តារាងសង្ខេបរហ័ស

| ឯកសារ / ពាក្យបញ្ជា | មុខងារ |
|---|---|
| `npm create vue@latest` | បង្កើតគម្រោង Vue 3 + Vite ថ្មី |
| `npm run dev` | បើកម៉ាស៊ីនមេសម្រាប់សរសេរកូដ (Hot Reload) |
| `src/main.js` | ចំណុចចាប់ផ្តើមដែលភ្ជាប់ `App.vue` ទៅ `#app` |
| `src/App.vue` | Component មេរបស់កម្មវិធី |
| `<script setup>` | ទម្រង់ Composition API សម្រាប់សរសេរ Logic |
| `<style scoped>` | CSS ដែលប្រើបានតែក្នុង component នេះប៉ុណ្ណោះ |

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** គួរដំឡើង Extension **Vue - Official** (Volar) នៅក្នុង VS Code ដើម្បីឱ្យមានពណ៌កូដស្អាត និងជួយណែនាំកូដក្នុងឯកសារ `.vue`។

> **គន្លឹះ៖** កុំភ្លេចរត់ `npm install` បន្ទាប់ពីបង្កើតគម្រោង! បើអ្នករត់ `npm run dev` មុនពេលដំឡើង packages វានឹង Error ភ្លាម។

> **គន្លឹះ៖** `<style scoped>` ប៉ះពាល់តែ component បច្ចុប្បន្នប៉ុណ្ណោះ។ បើចង់បាន CSS សម្រាប់កម្មវិធីទាំងមូល សូមដាក់ក្នុង `src/assets/main.css`។

---

## លំហាត់អនុវត្ត

1. បង្កើតគម្រោង Vue 3 ថ្មីដោយប្រើ `npm create vue@latest` ហើយបើកវាជាមួយ `npm run dev`។
2. បើក `src/App.vue` ហើយកែប្រែវាទៅជាកាតប្រវត្តិរូបផ្ទាល់ខ្លួន ដែលបង្ហាញឈ្មោះ ភាសាសរសេរកូដដែលអ្នកចូលចិត្ត និងគោលដៅសិក្សារបស់អ្នក។
3. បន្ថែម CSS ក្នុង `<style scoped>` ដើម្បីដាក់ពណ៌ផ្ទៃ គម្លាត (`padding`) និងជ្រុងមូល (`border-radius`) រួចរក្សាទុកដើម្បីមើលលទ្ធផលលើ Browser។
