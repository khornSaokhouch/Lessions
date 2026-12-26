# Lesson 10: Final Project — Task Tracker

## In Simple Words

Congratulations on reaching the final project! Now we will combine everything you learned in this course—`ref`, `computed`, `v-for`, `v-model`, components (`defineProps` / `defineEmits`), Pinia, and `localStorage` persistence—into a clean, working **Task Tracker** app.

### Project Structure
```text
src/
├── stores/taskStore.js       # Pinia store with tasks, filters & localStorage
├── components/TaskItem.vue   # Reusable task row (props + emits)
└── App.vue                   # Main layout, form input & filter tabs
```

---

## Step 1: Pinia Task Store (`src/stores/taskStore.js`)

This store manages all tasks, calculates remaining counts with `computed`, and saves tasks to `localStorage` with `watch`.

```javascript
// src/stores/taskStore.js
import { ref, computed, watch } from 'vue'
import { defineStore } from 'pinia'

export const useTaskStore = defineStore('tasks', () => {
  const saved = localStorage.getItem('vue_tasks')
  const tasks = ref(saved ? JSON.parse(saved) : [])
  const filter = ref('all') // 'all' | 'active' | 'done'

  // Save automatically whenever tasks change
  watch(tasks, (val) => {
    localStorage.setItem('vue_tasks', JSON.stringify(val))
  }, { deep: true })

  // Computed filtered list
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

## Step 2: Reusable Task Component (`src/components/TaskItem.vue`)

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
    <button @click="emit('delete', task.id)">Delete</button>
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

## Step 3: Main App (`src/App.vue`)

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
      <input v-model="newTaskTitle" placeholder="What needs to be done?" />
      <button type="submit">Add</button>
    </form>

    <div class="filters">
      <button @click="filter = 'all'" :disabled="filter === 'all'">All</button>
      <button @click="filter = 'active'" :disabled="filter === 'active'">Active</button>
      <button @click="filter = 'done'" :disabled="filter === 'done'">Done</button>
    </div>

    <p>{{ remainingCount }} task(s) remaining</p>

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

## Quick Reference

| Course Skill Used | Where It Lives in This Project |
|---|---|
| `ref` & `watch` | `taskStore.js` (`tasks`, `filter`, `localStorage` sync) |
| `computed` | `taskStore.js` (`filteredTasks`, `remainingCount`) |
| `defineProps` & `defineEmits` | `TaskItem.vue` |
| `v-model` & `@submit.prevent` | `App.vue` task creation form |
| Pinia `storeToRefs` | `App.vue` reactive store binding |

---

## Common Mistakes & Tips

> **Tip:** Notice how `TaskItem.vue` does not import Pinia directly—it receives `task` via props and emits `toggle`/`delete`. That keeps `TaskItem.vue` 100% reusable anywhere!

> **Tip:** Always test refreshing the browser after adding a few tasks to confirm your `localStorage` persistence works as expected.

---

## Mini Exercise

1. Build and run the Task Tracker project in your local Vue 3 + Pinia app.
2. Add a **"Clear Completed"** button in `App.vue` that calls a new `clearCompleted()` action in `taskStore.js` to remove all tasks where `done === true`.
3. Add an empty-state message (`"No tasks to show!"`) using `v-if="filteredTasks.length === 0"`.
