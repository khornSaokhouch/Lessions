# មេរៀនទី ១០៖ គម្រោងបញ្ចប់ — Task Tracker

## ពន្យល់ឱ្យងាយយល់

សូមអបអរសាទរដែលបានមកដល់មេរៀនចុងក្រោយ! ឥឡូវនេះយើងនឹងផ្សំអ្វីគ្រប់យ៉ាងដែលអ្នកបានរៀន—`ref`, `computed`, `v-for`, `v-model`, components (`defineProps` / `defineEmits`), Pinia និងការរក្សាទុកក្នុង `localStorage`—ដើម្បីបង្កើតកម្មវិធី **Task Tracker** ពេញលេញមួយ។

### រចនាសម្ព័ន្ធគម្រោង
```text
src/
├── stores/taskStore.js       # Pinia store សម្រាប់ tasks, filters & localStorage
├── components/TaskItem.vue   # Component ជួរកិច្ចការ (props + emits)
└── App.vue                   # ទំព័រមេ form បន្ថែម និងប៊ូតុង filter
```

---

## ជំហានទី ១៖ Pinia Task Store (`src/stores/taskStore.js`)

Store នេះគ្រប់គ្រងកិច្ចការទាំងអស់ គណនាចំនួននៅសល់ដោយ `computed` និងរក្សាទុកក្នុង `localStorage` ដោយ `watch`។

```javascript
// src/stores/taskStore.js
import { ref, computed, watch } from 'vue'
import { defineStore } from 'pinia'

export const useTaskStore = defineStore('tasks', () => {
  const saved = localStorage.getItem('vue_tasks')
  const tasks = ref(saved ? JSON.parse(saved) : [])
  const filter = ref('all') // 'all' | 'active' | 'done'

  // រក្សាទុកដោយស្វ័យប្រវត្តិពេល tasks ផ្លាស់ប្តូរ
  watch(tasks, (val) => {
    localStorage.setItem('vue_tasks', JSON.stringify(val))
  }, { deep: true })

  // បញ្ជីដែលបានចម្រោះដោយ computed
  const filteredTasks = computed(() => {
    if (filter.value === 'active') return tasks.value.filter((t) => !t.done)
    if (filter.value === 'done') return tasks.value.filter((t) => t.done)
    return tasks.value
  })

  const remainingCount = computed(() =>
    tasks.value.filter((t) => !t.done).length
  )

  function addTask(title) {
    const clean = title.trim()
    if (!clean) return
    tasks.value.push({ id: Date.now(), title: clean, done: false })
  }

  function toggleTask(id) {
    const task = tasks.value.find((t) => t.id === id)
    if (task) task.done = !task.done
  }

  function deleteTask(id) {
    tasks.value = tasks.value.filter((t) => t.id !== id)
  }

  return {
    tasks, filter, filteredTasks, remainingCount,
    addTask, toggleTask, deleteTask
  }
})
```

---

## ជំហានទី ២៖ Component កិច្ចការ (`src/components/TaskItem.vue`)

```vue
<!-- src/components/TaskItem.vue -->
<script setup>
defineProps({
  task: { type: Object, required: true }
})

const emit = defineEmits(['toggle', 'delete'])
</script>

<template>
  <li class="task-item">
    <label :class="{ completed: task.done }">
      <input
        type="checkbox"
        :checked="task.done"
        @change="emit('toggle', task.id)"
      />
      {{ task.title }}
    </label>
    <button @click="emit('delete', task.id)">លុប</button>
  </li>
</template>

<style scoped>
.task-item {
  display: flex;
  justify-content: space-between;
  padding: 0.5rem 0;
  border-bottom: 1px solid #eee;
}
.completed {
  text-decoration: line-through;
  color: #888;
}
</style>
```

---

## ជំហានទី ៣៖ កម្មវិធីមេ (`src/App.vue`)

```vue
<!-- src/App.vue -->
<script setup>
import { ref } from 'vue'
import { storeToRefs } from 'pinia'
import { useTaskStore } from './stores/taskStore'
import TaskItem from './components/TaskItem.vue'

const store = useTaskStore()
const { filter, filteredTasks, remainingCount } = storeToRefs(store)
const newTaskTitle = ref('')

function handleAdd() {
  store.addTask(newTaskTitle.value)
  newTaskTitle.value = ''
}
</script>

<template>
  <main class="container">
    <h1>Vue 3 Task Tracker</h1>

    <form @submit.prevent="handleAdd" class="add-form">
      <input v-model="newTaskTitle" placeholder="តើត្រូវធ្វើអ្វីខ្លះ?" />
      <button type="submit">បន្ថែម</button>
    </form>

    <div class="filters">
      <button @click="filter = 'all'" :disabled="filter === 'all'">ទាំងអស់</button>
      <button @click="filter = 'active'" :disabled="filter === 'active'">កំពុងធ្វើ</button>
      <button @click="filter = 'done'" :disabled="filter === 'done'">រួចរាល់</button>
    </div>

    <p>នៅសល់ {{ remainingCount }} កិច្ចការ</p>

    <ul>
      <TaskItem
        v-for="task in filteredTasks"
        :key="task.id"
        :task="task"
        @toggle="store.toggleTask"
        @delete="store.deleteTask"
      />
    </ul>
  </main>
</template>
```

---

## តារាងសង្ខេបរហ័ស

| ជំនាញក្នុងវគ្គសិក្សា | កន្លែងប្រើក្នុងគម្រោង |
|---|---|
| `ref` & `watch` | `taskStore.js` (`tasks`, `filter`, `localStorage` sync) |
| `computed` | `taskStore.js` (`filteredTasks`, `remainingCount`) |
| `defineProps` & `defineEmits` | `TaskItem.vue` |
| `v-model` & `@submit.prevent` | Form បង្កើតកិច្ចការក្នុង `App.vue` |
| Pinia `storeToRefs` | ភ្ជាប់ store reactive ក្នុង `App.vue` |

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** សង្កេតមើលថា `TaskItem.vue` មិនបាន import Pinia ដោយផ្ទាល់ទេ—វាទទួល `task` តាម props និងផ្ញើ `toggle`/`delete` តាម emits។ វិធីនេះជួយឱ្យ `TaskItem.vue` អាចប្រើឡើងវិញបានគ្រប់ទីកន្លែង!

> **គន្លឹះ៖** សាកល្បង refresh browser ក្រោយពេលបន្ថែមកិច្ចការ ដើម្បីប្រាកដថា `localStorage` រក្សាទុកទិន្នន័យបានត្រឹមត្រូវ។

---

## លំហាត់អនុវត្ត

1. សាងសង់ និងដំណើរការគម្រោង Task Tracker នៅលើម៉ាស៊ីនរបស់អ្នកជាមួយ Vue 3 + Pinia។
2. បន្ថែមប៊ូតុង **"សម្អាតកិច្ចការរួចរាល់"** ក្នុង `App.vue` ដែលហៅ action ថ្មី `clearCompleted()` ក្នុង `taskStore.js` ដើម្បីលុបកិច្ចការដែល `done === true` ទាំងអស់។
3. បន្ថែមសារពេលគ្មានទិន្នន័យ (`"មិនមានកិច្ចការទេ!"`) ដោយប្រើ `v-if="filteredTasks.length === 0"`។
