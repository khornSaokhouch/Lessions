# Lesson 5: Components, Props, and Emits

## In Simple Words

As your app grows, putting everything into `App.vue` becomes messy. **Components** let you split your UI into small, reusable building blocks—like `<ProductCard>`, `<Navbar>`, or `<UserBadge>`.

Components communicate in two clear directions:
1. **Props (Parent → Child):** The parent passes data *down* to the child using `defineProps`.
2. **Emits (Child → Parent):** The child sends an event *up* to the parent using `defineEmits` when something happens (like a button click).

---

## Example 1: Child Component Receiving `props` and Sending `emits`

In `<script setup>`, `defineProps` and `defineEmits` are built-in compiler macros—you do not even need to import them!

```vue
<!-- src/components/LessonCard.vue -->
<script setup>
// Declare the props this component accepts from its parent
const props = defineProps({
  id: { type: Number, required: true },
  title: { type: String, required: true },
  completed: { type: Boolean, default: false }
})

// Declare custom events this component can emit to its parent
const emit = defineEmits(['toggle'])

function onToggleClick() {
  // Send the 'toggle' event along with this lesson's id
  emit('toggle', props.id)
}
</script>

<template>
  <div class="lesson-card">
    <span>{{ title }} — {{ completed ? 'Done ✅' : 'Pending ⏳' }}</span>
    <button @click="onToggleClick">
      {{ completed ? 'Undo' : 'Mark Done' }}
    </button>
  </div>
</template>
```

---

## Example 2: Parent Component Using `<LessonCard>`

The parent imports `<LessonCard>`, passes props with `:propName`, and listens to `@toggle`.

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
    <h2>My Course Progress</h2>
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

## Quick Reference

| Concept | Syntax | Direction |
|---|---|---|
| Define props | `const props = defineProps({ title: String })` | Parent → Child |
| Pass a prop | `<Child :title="myTitle" />` | Parent → Child |
| Define emits | `const emit = defineEmits(['save'])` | Child → Parent |
| Trigger an emit | `emit('save', payload)` | Child → Parent |
| Listen to emit | `<Child @save="handleSave" />` | Child → Parent |

---

## Common Mistakes & Tips

> **Tip:** **Never mutate a prop directly** inside the child component (e.g., `props.completed = true`). Props are read-only! Always emit an event to ask the parent to update its own state.

> **Tip:** In templates, you can write props in kebab-case (`:user-name="name"`) even if you declared them in camelCase (`userName`) in `defineProps`.

---

## Mini Exercise

1. Create a `CounterButton.vue` component that accepts a `label` prop (String) and a `step` prop (Number, default `1`).
2. When clicked, `CounterButton.vue` should `emit('increment', props.step)`.
3. In `App.vue`, render two `<CounterButton>` components (`+1` and `+5`) that update a shared `total` ref.
