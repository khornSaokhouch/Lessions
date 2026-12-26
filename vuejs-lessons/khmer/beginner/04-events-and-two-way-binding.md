# មេរៀនទី ៤៖ Events និង Two-Way Binding

## ពន្យល់ឱ្យងាយយល់

គេហទំព័រមិនមែនសម្រាប់តែអានទេ—អ្នកប្រើប្រាស់ត្រូវចុចប៊ូតុង វាយអក្សរក្នុងប្រអប់ស្វែងរក និងបញ្ជូនទម្រង់ (Form)។ នៅក្នុង Vue៖
- **Event handling** (`v-on:` ឬ `@`) អនុញ្ញាតឱ្យអ្នកដំណើរការ Function ពេលអ្នកប្រើចុច វាយអក្សរ ឬ submit form។
- **Two-way binding** (`v-model`) ភ្ជាប់ `<input>`, `<select>`, ឬ `<textarea>` ទៅនឹង `ref` ដោយផ្ទាល់។ ពេលអ្នកប្រើវាយអក្សរ `ref` នឹងប្តូរតាម ហើយពេលកូដប្តូរ `ref` ប្រអប់ input ក៏ប្តូរតាមដែរ!

---

## ឧទាហរណ៍ទី ១៖ ការចាប់ Events ជាមួយ `@` និង Modifiers

`@click` គឺជាទម្រង់ខ្លីនៃ `v-on:click`។ Vue ក៏មាន **event modifiers** ងាយប្រើដូចជា `.prevent` (ការពារកុំឱ្យ form reload ទំព័រ) និង `.enter` (ដំណើរការពេលចុចគ្រាប់ចុច Enter)។

```vue
<script setup>
import { ref } from 'vue'

const message = ref('សូមចុចប៊ូតុង!')

function greet(name) {
  message.value = `សួស្តី ${name}!`
}

function handleSubmit() {
  message.value = 'បានបញ្ជូន Form ដោយមិនបាច់ reload ទំព័រ!'
}
</script>

<template>
  <div>
    <p>{{ message }}</p>

    <!-- ការបញ្ជូនតម្លៃ (argument) ទៅឱ្យ function -->
    <button @click="greet('វណ្ណា')">សួស្តី វណ្ណា</button>

    <!-- .prevent ការពារកុំឱ្យ browser reload ទំព័រ -->
    <form @submit.prevent="handleSubmit">
      <button type="submit">បញ្ជូន Form</button>
    </form>
  </div>
</template>
```

---

## ឧទាហរណ៍ទី ២៖ Two-Way Binding ជាមួយ `v-model`

`v-model` ដំណើរការជាមួយប្រអប់អក្សរ (text input), checkbox, radio button និង dropdown។

```vue
<script setup>
import { ref } from 'vue'

const name = ref('')
const subscribed = ref(false)
const role = ref('student')
</script>

<template>
  <div class="form-box">
    <!-- ប្រអប់អក្សរ -->
    <label>
      ឈ្មោះ៖
      <input v-model.trim="name" placeholder="បញ្ចូលឈ្មោះរបស់អ្នក" />
    </label>

    <!-- Checkbox (ភ្ជាប់ទៅ Boolean) -->
    <label>
      <input type="checkbox" v-model="subscribed" />
      ទទួលព័ត៌មានថ្មីៗ
    </label>

    <!-- Dropdown -->
    <label>
      តួនាទី៖
      <select v-model="role">
        <option value="student">សិស្ស</option>
        <option value="developer">អ្នកអភិវឌ្ឍន៍</option>
      </select>
    </label>

    <hr />
    <p>លទ្ធផល៖ {{ name || 'មិនមានឈ្មោះ' }} ({{ role }}) — Subscribed: {{ subscribed }}</p>
  </div>
</template>
```

---

## ឧទាហរណ៍ទី ៣៖ ការបន្ថែមទិន្នន័យពេលចុច Enter

ផ្សំ `@keyup.enter` និង `v-model` ដើម្បីបង្កើតប្រអប់បញ្ចូលទិន្នន័យរហ័ស។

```vue
<script setup>
import { ref } from 'vue'

const newItem = ref('')
const items = ref(['ទិញទឹកដោះគោ', 'ហាត់សរសេរ Vue'])

function addItem() {
  if (!newItem.value.trim()) return
  items.value.push(newItem.value.trim())
  newItem.value = '' // សម្អាតប្រអប់ input ដោយស្វ័យប្រវត្តិ!
}
</script>

<template>
  <div>
    <input
      v-model="newItem"
      @keyup.enter="addItem"
      placeholder="វាយរួចចុច Enter"
    />
    <button @click="addItem">បន្ថែម</button>

    <ul>
      <li v-for="(item, i) in items" :key="i">{{ item }}</li>
    </ul>
  </div>
</template>
```

---

## តារាងសង្ខេបរហ័ស

| កូដ | មុខងារ |
|---|---|
| `@click="fn"` | ដំណើរការ `fn` ពេលចុច (ទម្រង់ខ្លីនៃ `v-on:click`) |
| `@submit.prevent="fn"` | បញ្ជូន form ដោយមិន reload browser |
| `@keyup.enter="fn"` | ដំណើរការ `fn` ពេលចុចគ្រាប់ចុច Enter |
| `v-model="state"` | ភ្ជាប់ទិន្នន័យទៅមករវាង input និង `ref` |
| `v-model.trim="state"` | កាត់ដកឃ្លាខាងមុខ និងខាងក្រោយដោយស្វ័យប្រវត្តិ |
| `v-model.number="state"` | បំប្លែងអក្សរពី input ទៅជាលេខដោយស្វ័យប្រវត្តិ |

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** ត្រូវប្រើ `@submit.prevent` លើ `<form>` ជានិច្ច! បើគ្មាន `.prevent` ទេ ការ submit form នឹង reload ទំព័រទាំងមូល ហើយបាត់ទិន្នន័យ Vue ទាំងអស់។

> **គន្លឹះ៖** ពេលប្រើ `<input type="number" v-model.number="age" />` សូមបន្ថែម `.number` ដើម្បីឱ្យ `age.value` រក្សាទុកជាប្រភេទ Number មិនមែន String។

---

## លំហាត់អនុវត្ត

1. បង្កើតកម្មវិធី **គណនាប្រាក់ធីប (Tip Calculator)** ដែលមានប្រអប់ `v-model.number` ចំនួន ២ គឺ `billAmount` និង `tipPercent`។
2. បង្ហាញចំនួនប្រាក់ធីប (`billAmount * tipPercent / 100`) ដោយផ្ទាល់លើអេក្រង់។
3. បន្ថែមប៊ូតុង "Reset" ដោយប្រើ `@click` ដើម្បីកំណត់តម្លៃទាំងពីរត្រឡប់ទៅ `0` វិញ។
