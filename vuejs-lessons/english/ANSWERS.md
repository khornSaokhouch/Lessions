# Vue.js Homework Answers (10 Solutions)

Complete, working solutions for all 10 problems in [HOMEWORK.md](HOMEWORK.md) using Vue 3 Composition API (`<script setup>`).

---

## Beginner

### Answer 1: Project Setup & First Component

```vue
<!-- src/App.vue -->
<script setup>
const courseName = 'Vue 3 Mastery'
const studentName = 'Sokha'
</script>

<template>
  <main class="welcome-box">
    <h1>{{ courseName }}</h1>
    <p>Welcome, {{ studentName }}! Ready to learn Vue 3.</p>
  </main>
</template>

<style scoped>
.welcome-box {
  text-align: center;
  margin-top: 3rem;
  font-family: system-ui, sans-serif;
}

h1 {
  color: #42b883;
}
</style>
```

**Explanation:** `<script setup>` exposes top-level `const` bindings directly to the `<template>`, where `{{ ... }}` interpolates them as text. `<style scoped>` restricts the CSS rules to this component only.

---

### Answer 2: Template Syntax & Directives

```vue
<!-- src/components/BookShelf.vue -->
<script setup>
const books = [
  { id: 1, title: 'Clean Code', author: 'Robert C. Martin', available: true },
  { id: 2, title: 'You Don’t Know JS', author: 'Kyle Simpson', available: false },
  { id: 3, title: 'Vue.js in Action', author: 'Erik Hanchett', available: true },
]
</script>

<template>
  <section>
    <h2>Library Shelf</h2>
    <ul class="book-list">
      <li
        v-for="book in books"
        :key="book.id"
        :class="{ 'checked-out': !book.available }"
      >
        <strong>{{ book.title }}</strong> — {{ book.author }}
        <span v-if="book.available" class="badge in-stock">In Stock</span>
        <span v-else class="badge out">Checked Out</span>
      </li>
    </ul>
  </section>
</template>

<style scoped>
.book-list {
  list-style: none;
  padding: 0;
}
.book-list li {
  padding: 0.5rem 0;
  border-bottom: 1px solid #e5e7eb;
}
.checked-out {
  opacity: 0.55;
}
.badge {
  margin-left: 0.5rem;
  font-size: 0.85rem;
  padding: 0.15rem 0.45rem;
  border-radius: 4px;
}
.in-stock {
  background: #dcfce7;
  color: #166534;
}
.out {
  background: #f3f4f6;
  color: #4b5563;
}
</style>
```

**Explanation:** `v-for` renders each item with a unique `:key`, `v-if`/`v-else` toggles the status badge, and `:class` conditionally applies `.checked-out` when `book.available` is `false`.

---

### Answer 3: Reactivity with `ref` and `reactive`

```vue
<!-- src/components/ProfileCounter.vue -->
<script setup>
import { ref, reactive } from 'vue'

const likes = ref(0)
const user = reactive({
  name: 'Dara',
  role: 'Frontend Dev',
  level: 1,
})

function addLike() {
  likes.value++
}

function levelUp() {
  user.level++
}

function resetAll() {
  likes.value = 0
  user.level = 1
}
</script>

<template>
  <div class="card">
    <h2>{{ user.name }} ({{ user.role }})</h2>
    <p>Level: {{ user.level }} | Likes: {{ likes }}</p>
    <div class="actions">
      <button @click="addLike">Like (+1)</button>
      <button @click="levelUp">Level Up</button>
      <button @click="resetAll">Reset</button>
    </div>
  </div>
</template>

<style scoped>
.actions {
  display: flex;
  gap: 0.5rem;
}
</style>
```

**Explanation:** Primitive values use `ref()` (accessed via `.value` in `<script setup>`, unwrapped automatically in `<template>`). Objects use `reactive()`, whose properties are mutated directly (`user.level++`).

---

### Answer 4: Events & Two-Way Binding

```vue
<!-- src/components/QuickFeedback.vue -->
<script setup>
import { ref } from 'vue'

const author = ref('')
const rating = ref(5)
const comment = ref('')
const error = ref('')
const submissions = ref([])

function submitFeedback() {
  if (!author.value || !comment.value) {
    error.value = 'Please enter your name and comment.'
    return
  }

  submissions.value.push({
    id: Date.now(),
    author: author.value,
    rating: rating.value,
    comment: comment.value,
  })

  author.value = ''
  rating.value = 5
  comment.value = ''
  error.value = ''
}
</script>

<template>
  <section>
    <h2>Quick Feedback</h2>
    <form @submit.prevent="submitFeedback" class="form">
      <input v-model.trim="author" placeholder="Your name" />
      <select v-model.number="rating">
        <option v-for="n in 5" :key="n" :value="n">{{ n }} Stars</option>
      </select>
      <textarea v-model.trim="comment" placeholder="Write a comment..."></textarea>
      <p v-if="error" class="error">{{ error }}</p>
      <button type="submit">Submit</button>
    </form>

    <ul>
      <li v-for="item in submissions" :key="item.id">
        <strong>{{ item.author }}</strong> ({{ item.rating }}/5): {{ item.comment }}
      </li>
    </ul>
  </section>
</template>

<style scoped>
.form {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  max-width: 360px;
}
.error {
  color: #dc2626;
  margin: 0;
}
</style>
```

**Explanation:** `@submit.prevent` stops the browser from reloading the page, `v-model.trim` strips leading/trailing spaces, and `v-model.number` keeps `rating` as a number.

---

## Intermediate

### Answer 5: Components, Props, and Emits

```vue
<!-- src/components/ProductCard.vue -->
<script setup>
const props = defineProps({
  id: { type: Number, required: true },
  name: { type: String, required: true },
  price: { type: Number, required: true },
})

const emit = defineEmits(['add-to-cart'])
</script>

<template>
  <div class="product-card">
    <h3>{{ props.name }}</h3>
    <p>${{ props.price.toFixed(2) }}</p>
    <button @click="emit('add-to-cart', props.id)">Add to Cart</button>
  </div>
</template>

<style scoped>
.product-card {
  border: 1px solid #e5e7eb;
  padding: 1rem;
  border-radius: 8px;
}
</style>
```

```vue
<!-- src/App.vue -->
<script setup>
import { ref } from 'vue'
import ProductCard from './components/ProductCard.vue'

const products = [
  { id: 1, name: 'Mechanical Keyboard', price: 79.99 },
  { id: 2, name: 'Wireless Mouse', price: 34.5 },
  { id: 3, name: 'USB-C Hub', price: 24.0 },
]

const cartCount = ref(0)
const cartTotal = ref(0)

function handleAddToCart(productId) {
  const found = products.find((p) => p.id === productId)
  if (!found) return
  cartCount.value++
  cartTotal.value += found.price
}
</script>

<template>
  <main>
    <header>
      <h1>Shop</h1>
      <p>Cart: {{ cartCount }} items — Total: ${{ cartTotal.toFixed(2) }}</p>
    </header>
    <div class="grid">
      <ProductCard
        v-for="item in products"
        :key="item.id"
        :id="item.id"
        :name="item.name"
        :price="item.price"
        @add-to-cart="handleAddToCart"
      />
    </div>
  </main>
</template>
```

**Explanation:** Data flows down via `defineProps` and events flow up via `defineEmits`. The parent listens with `@add-to-cart` and updates the cart summary.

---

### Answer 6: `computed` and `watch`

```vue
<!-- src/components/ExpenseFilter.vue -->
<script setup>
import { ref, computed, watch } from 'vue'

const searchQuery = ref('')
const lastUpdated = ref('Not searched yet')

const expenses = ref([
  { id: 1, title: 'Coffee', amount: 3.5 },
  { id: 2, title: 'Internet Bill', amount: 25.0 },
  { id: 3, title: 'Lunch', amount: 6.75 },
  { id: 4, title: 'Cloud Hosting', amount: 12.0 },
])

const filteredExpenses = computed(() => {
  const q = searchQuery.value.trim().toLowerCase()
  if (!q) return expenses.value
  return expenses.value.filter((e) => e.title.toLowerCase().includes(q))
})

const totalAmount = computed(() =>
  filteredExpenses.value.reduce((sum, e) => sum + e.amount, 0)
)

watch(searchQuery, (newVal) => {
  console.log(`Searching for: ${newVal}`)
  lastUpdated.value = new Date().toLocaleTimeString()
})
</script>

<template>
  <section>
    <h2>Expenses</h2>
    <input v-model="searchQuery" placeholder="Filter expenses..." />
    <p><small>Last updated: {{ lastUpdated }}</small></p>

    <ul>
      <li v-for="exp in filteredExpenses" :key="exp.id">
        {{ exp.title }} — ${{ exp.amount.toFixed(2) }}
      </li>
    </ul>

    <p><strong>Total: ${{ totalAmount.toFixed(2) }}</strong></p>
  </section>
</template>
```

**Explanation:** `computed` caches derived state (`filteredExpenses` and `totalAmount`) and only recalculates when `searchQuery` or `expenses` changes. `watch` runs side effects (logging and updating the timestamp) whenever `searchQuery` changes.

---

### Answer 7: Vue Router and API Fetch

```js
// src/router/index.js
import { createRouter, createWebHistory } from 'vue-router'
import UsersListView from '../views/UsersListView.vue'
import UserDetailView from '../views/UserDetailView.vue'

export default createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', component: UsersListView },
    { path: '/users/:id', component: UserDetailView },
  ],
})
```

```vue
<!-- src/views/UsersListView.vue -->
<script setup>
import { ref, onMounted } from 'vue'

const users = ref([])
const loading = ref(true)
const error = ref('')

onMounted(async () => {
  try {
    const res = await fetch('https://jsonplaceholder.typicode.com/users')
    if (!res.ok) throw new Error('Failed to load users')
    users.value = await res.json()
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
})
</script>

<template>
  <section>
    <h1>Users</h1>
    <p v-if="loading">Loading users...</p>
    <p v-else-if="error">{{ error }}</p>
    <ul v-else>
      <li v-for="user in users" :key="user.id">
        <RouterLink :to="`/users/${user.id}`">{{ user.name }}</RouterLink>
      </li>
    </ul>
  </section>
</template>
```

```vue
<!-- src/views/UserDetailView.vue -->
<script setup>
import { ref, onMounted } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()
const user = ref(null)
const loading = ref(true)
const error = ref('')

onMounted(async () => {
  try {
    const res = await fetch(`https://jsonplaceholder.typicode.com/users/${route.params.id}`)
    if (!res.ok) throw new Error('User not found')
    user.value = await res.json()
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
})
</script>

<template>
  <section>
    <RouterLink to="/">← Back to Users</RouterLink>
    <p v-if="loading">Loading details...</p>
    <p v-else-if="error">{{ error }}</p>
    <div v-else-if="user">
      <h2>{{ user.name }}</h2>
      <p>Email: {{ user.email }}</p>
      <p>Company: {{ user.company.name }}</p>
    </div>
  </section>
</template>
```

**Explanation:** `onMounted` runs the `fetch` call once the component mounts, `RouterLink` performs client-side navigation without page reloads, and `useRoute().params.id` extracts the dynamic `:id` segment.

---

## Advanced

### Answer 8: State Management with Pinia

```js
// src/stores/cart.js
import { ref, computed } from 'vue'
import { defineStore } from 'pinia'

export const useCartStore = defineStore('cart', () => {
  const items = ref([])

  const totalItems = computed(() =>
    items.value.reduce((sum, item) => sum + item.qty, 0)
  )

  const subtotal = computed(() =>
    items.value.reduce((sum, item) => sum + item.price * item.qty, 0)
  )

  function addItem(product) {
    const existing = items.value.find((i) => i.id === product.id)
    if (existing) {
      existing.qty++
    } else {
      items.value.push({ ...product, qty: 1 })
    }
  }

  function removeItem(id) {
    items.value = items.value.filter((i) => i.id !== id)
  }

  function clearCart() {
    items.value = []
  }

  return { items, totalItems, subtotal, addItem, removeItem, clearCart }
})
```

```vue
<!-- src/components/CartSummary.vue -->
<script setup>
import { storeToRefs } from 'pinia'
import { useCartStore } from '../stores/cart'

const cart = useCartStore()
const { items, totalItems, subtotal } = storeToRefs(cart)

const sampleProduct = { id: 101, name: 'Vue Mug', price: 15 }
</script>

<template>
  <section>
    <h2>Cart ({{ totalItems }} items) — ${{ subtotal.toFixed(2) }}</h2>
    <button @click="cart.addItem(sampleProduct)">Add Vue Mug</button>
    <button @click="cart.clearCart()">Clear Cart</button>
    <ul>
      <li v-for="item in items" :key="item.id">
        {{ item.name }} × {{ item.qty }}
        <button @click="cart.removeItem(item.id)">Remove</button>
      </li>
    </ul>
  </section>
</template>
```

**Explanation:** Using `storeToRefs()` preserves reactivity when destructuring state (`items`) and getters (`totalItems`, `subtotal`), while actions (`addItem`, `removeItem`, `clearCart`) are called directly on the store instance.

---

### Answer 9: Composables and Slots

```js
// src/composables/useToggle.js
import { ref } from 'vue'

export function useToggle(initialValue = false) {
  const state = ref(initialValue)
  const toggle = () => { state.value = !state.value }
  const setTrue = () => { state.value = true }
  const setFalse = () => { state.value = false }
  return { state, toggle, setTrue, setFalse }
}
```

```vue
<!-- src/components/ModalDialog.vue -->
<script setup>
defineProps({
  open: { type: Boolean, required: true },
})
const emit = defineEmits(['close'])
</script>

<template>
  <div v-if="open" class="backdrop" @click.self="emit('close')">
    <div class="modal">
      <header class="modal-header">
        <slot name="header">Notice</slot>
        <button @click="emit('close')">×</button>
      </header>
      <div class="modal-body">
        <slot />
      </div>
      <footer class="modal-footer">
        <slot name="footer" />
      </footer>
    </div>
  </div>
</template>

<style scoped>
.backdrop {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.45);
  display: grid;
  place-items: center;
}
.modal {
  background: #fff;
  padding: 1.25rem;
  border-radius: 8px;
  min-width: 320px;
}
.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
</style>
```

```vue
<!-- src/App.vue -->
<script setup>
import ModalDialog from './components/ModalDialog.vue'
import { useToggle } from './composables/useToggle'

const { state: isOpen, setTrue: openModal, setFalse: closeModal } = useToggle(false)
</script>

<template>
  <main>
    <button @click="openModal">Open Modal</button>

    <ModalDialog :open="isOpen" @close="closeModal">
      <template #header>
        <h3>Confirm Action</h3>
      </template>

      <p>Are you sure you want to publish this lesson?</p>

      <template #footer>
        <button @click="closeModal">Cancel</button>
        <button @click="closeModal">Confirm</button>
      </template>
    </ModalDialog>
  </main>
</template>
```

**Explanation:** `useToggle` encapsulates boolean state logic cleanly, while named slots (`#header`, `#footer`) and the default slot make `ModalDialog` flexible for any content.

---

### Answer 10: Final Project Extension — Task Tracker

```js
// src/stores/tasks.js
import { ref, computed, watch } from 'vue'
import { defineStore } from 'pinia'

const STORAGE_KEY = 'vue-task-tracker'

export const useTaskStore = defineStore('tasks', () => {
  const saved = localStorage.getItem(STORAGE_KEY)
  const tasks = ref(saved ? JSON.parse(saved) : [])
  const statusFilter = ref('all')     // 'all' | 'active' | 'completed'
  const priorityFilter = ref('all')   // 'all' | 'low' | 'medium' | 'high'

  watch(
    tasks,
    (newTasks) => {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(newTasks))
    },
    { deep: true }
  )

  const filteredTasks = computed(() => {
    return tasks.value.filter((task) => {
      const matchesStatus =
        statusFilter.value === 'all' ||
        (statusFilter.value === 'active' && !task.completed) ||
        (statusFilter.value === 'completed' && task.completed)

      const matchesPriority =
        priorityFilter.value === 'all' || task.priority === priorityFilter.value

      return matchesStatus && matchesPriority
    })
  })

  function addTask(title, priority = 'medium') {
    tasks.value.push({
      id: Date.now(),
      title,
      completed: false,
      priority,
    })
  }

  function toggleTask(id) {
    const task = tasks.value.find((t) => t.id === id)
    if (task) task.completed = !task.completed
  }

  function deleteTask(id) {
    tasks.value = tasks.value.filter((t) => t.id !== id)
  }

  return {
    tasks,
    statusFilter,
    priorityFilter,
    filteredTasks,
    addTask,
    toggleTask,
    deleteTask,
  }
})
```

```vue
<!-- src/components/TaskTracker.vue -->
<script setup>
import { ref } from 'vue'
import { storeToRefs } from 'pinia'
import { useTaskStore } from '../stores/tasks'

const store = useTaskStore()
const { filteredTasks, priorityFilter } = storeToRefs(store)

const title = ref('')
const priority = ref('medium')

function handleAdd() {
  if (!title.value.trim()) return
  store.addTask(title.value.trim(), priority.value)
  title.value = ''
  priority.value = 'medium'
}
</script>

<template>
  <section class="tracker">
    <h1>Task Tracker</h1>

    <form @submit.prevent="handleAdd" class="row">
      <input v-model="title" placeholder="New task..." />
      <select v-model="priority">
        <option value="low">Low</option>
        <option value="medium">Medium</option>
        <option value="high">High</option>
      </select>
      <button type="submit">Add</button>
    </form>

    <div class="row">
      <label>Filter Priority:</label>
      <select v-model="priorityFilter">
        <option value="all">All</option>
        <option value="high">High</option>
        <option value="medium">Medium</option>
        <option value="low">Low</option>
      </select>
    </div>

    <ul>
      <li v-for="task in filteredTasks" :key="task.id" class="task-item">
        <input
          type="checkbox"
          :checked="task.completed"
          @change="store.toggleTask(task.id)"
        />
        <span :class="{ done: task.completed }">{{ task.title }}</span>
        <span :class="['badge', task.priority]">{{ task.priority }}</span>
        <button @click="store.deleteTask(task.id)">Delete</button>
      </li>
    </ul>
  </section>
</template>

<style scoped>
.row {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 0.75rem;
}
.done {
  text-decoration: line-through;
  opacity: 0.6;
}
.badge {
  font-size: 0.75rem;
  padding: 0.15rem 0.45rem;
  border-radius: 4px;
  text-transform: uppercase;
}
.high { background: #fee2e2; color: #b91c1c; }
.medium { background: #fef3c7; color: #b45309; }
.low { background: #dbeafe; color: #1d4ed8; }
</style>
```

**Explanation:** `watch(tasks, ..., { deep: true })` persists every nested mutation (including toggling `completed`) to `localStorage`, and `filteredTasks` combines status and priority filters in one reactive `computed` getter.
