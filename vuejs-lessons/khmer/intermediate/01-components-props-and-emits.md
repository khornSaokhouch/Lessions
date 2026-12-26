# មេរៀនទី ៥៖ Components, Props, និង Emits

## ពន្យល់ឱ្យងាយយល់

ពេលកម្មវិធីរបស់អ្នកធំឡើង ការដាក់កូដទាំងអស់ក្នុង `App.vue` នឹងពិបាកគ្រប់គ្រង។ **Components** អនុញ្ញាតឱ្យអ្នកបំបែក UI ទៅជាបំណែកតូចៗដែលអាចប្រើឡើងវិញបាន ដូចជា `<ProductCard>`, `<Navbar>`, ឬ `<UserBadge>`។

Components ទាក់ទងគ្នាតាមទិសដៅច្បាស់លាស់ ២៖
1. **Props (Parent → Child)៖** Component មេ បញ្ជូនទិន្នន័យ *ចុះក្រោម* ទៅឱ្យកូនតាមរយៈ `defineProps`។
2. **Emits (Child → Parent)៖** Component កូន បញ្ជូនព្រឹត្តិការណ៍ (event) *ឡើងលើ* ទៅឱ្យមេតាមរយៈ `defineEmits` ពេលមានអ្វីកើតឡើង (ដូចជាការចុចប៊ូតុង)។

---

## ឧទាហរណ៍ទី ១៖ Component កូនទទួល `props` និងបញ្ជូន `emits`

នៅក្នុង `<script setup>` ទាំង `defineProps` និង `defineEmits` គឺជា compiler macros ស្រាប់ អ្នកមិនបាច់ `import` ពួកវាទេ!

```vue
<!-- src/components/LessonCard.vue -->
<script setup>
// កំណត់ props ដែល component នេះទទួលពីមេ
const props = defineProps({
  id: { type: Number, required: true },
  title: { type: String, required: true },
  completed: { type: Boolean, default: false }
})

// កំណត់ events ដែល component នេះអាចផ្ញើទៅមេ
const emit = defineEmits(['toggle'])

function onToggleClick() {
  // ផ្ញើ event 'toggle' រួមជាមួយ id របស់មេរៀន
  emit('toggle', props.id)
}
</script>

<template>
  <div class="lesson-card">
    <span>{{ title }} — {{ completed ? 'រួចរាល់ ✅' : 'កំពុងរៀន ⏳' }}</span>
    <button @click="onToggleClick">
      {{ completed ? 'ដកវិញ' : 'សម្គាល់ថារួច' }}
    </button>
  </div>
</template>
```

---

## ឧទាហរណ៍ទី ២៖ Component មេប្រើប្រាស់ `<LessonCard>`

Component មេ import `<LessonCard>` បញ្ជូន props ដោយប្រើ `:propName` និងស្តាប់ព្រឹត្តិការណ៍ `@toggle`។

```vue
<!-- src/App.vue -->
<script setup>
import { ref } from 'vue'
import LessonCard from './components/LessonCard.vue'

const lessons = ref([
  { id: 1, title: 'Components', completed: true },
  { id: 2, title: 'Props & Emits', completed: false }
])

function toggleLesson(lessonId) {
  const target = lessons.value.find((item) => item.id === lessonId)
  if (target) target.completed = !target.completed
}
</script>

<template>
  <div>
    <h2>វឌ្ឍនភាពការសិក្សា</h2>
    <LessonCard
      v-for="lesson in lessons"
      :key="lesson.id"
      :id="lesson.id"
      :title="lesson.title"
      :completed="lesson.completed"
      @toggle="toggleLesson"
    />
  </div>
</template>
```

---

## តារាងសង្ខេបរហ័ស

| គោលគំនិត | កូដ | ទិសដៅ |
|---|---|---|
| កំណត់ props | `const props = defineProps({ title: String })` | Parent → Child |
| បញ្ជូន prop | `<Child :title="myTitle" />` | Parent → Child |
| កំណត់ emits | `const emit = defineEmits(['save'])` | Child → Parent |
| ផ្ញើ emit | `emit('save', payload)` | Child → Parent |
| ស្តាប់ emit | `<Child @save="handleSave" />` | Child → Parent |

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** **ហាមកែប្រែ prop ដោយផ្ទាល់** នៅក្នុង component កូន (ឧ. `props.completed = true`)! Props គឺសម្រាប់អានតែប៉ុណ្ណោះ។ ត្រូវផ្ញើ `emit` ដើម្បីស្នើឱ្យ component មេកែទិន្នន័យរបស់ខ្លួន។

> **គន្លឹះ៖** នៅក្នុង `<template>` អ្នកអាចសរសេរ prop ជា kebab-case (`:user-name="name"`) ទោះបីអ្នកប្រកាសវាជា camelCase (`userName`) ក្នុង `defineProps` ក៏ដោយ។

---

## លំហាត់អនុវត្ត

1. បង្កើត component `CounterButton.vue` ដែលទទួល prop `label` (String) និង `step` (Number, default `1`)។
2. ពេលចុច `CounterButton.vue` ត្រូវ `emit('increment', props.step)`។
3. នៅក្នុង `App.vue` បង្ហាញ `<CounterButton>` ចំនួន ២ (`+1` និង `+5`) ដើម្បីបូកបន្ថែមទៅលើ `total` ref រួមមួយ។
