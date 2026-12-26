# Vue.js Homework (10 Problems)

Practice each lesson in order. Every problem maps 1-to-1 to the 10 lessons in this course (**4 Beginner**, **3 Intermediate**, **3 Advanced**). Check your solutions in [ANSWERS.md](ANSWERS.md) only after trying them yourself!

---

## Beginner

### Problem 1: Project Setup & First Component (Lesson 01)
**Topic:** What Is Vue and Setup

**Requirements:**
1. Create a new Vue 3 project (using `npm create vue@latest`) or use an existing Vite + Vue 3 setup.
2. Replace `src/App.vue` with a single-file component using `<script setup>`.
3. Declare two constants: `courseName` (`"Vue 3 Mastery"`) and `studentName` (your name).
4. Display a heading (`<h1>`) with `courseName`, a paragraph welcoming `studentName`, and a `<style scoped>` block that centers the text and colors the heading `#42b883`.

**Expected Output:**
The browser displays:
- `Vue 3 Mastery` in Vue green (`#42b883`), centered.
- `Welcome, <your name>! Ready to learn Vue 3.` below the heading.

---

### Problem 2: Template Syntax & Directives (Lesson 02)
**Topic:** Template Syntax and Directives

**Requirements:**
1. Create a `BookShelf.vue` component using `<script setup>`.
2. Define a `books` array with at least 3 objects, each having `id`, `title`, `author`, and `available` (boolean).
3. Use `v-for` with `:key="book.id"` to render each book in a list.
4. Use `v-if` / `v-else` inside each item to show `"In Stock"` when `available` is `true` or `"Checked Out"` when `false`.
5. Bind a dynamic `class` (`:class`) so `"Checked Out"` items appear with a muted/gray style.

**Expected Output:**
A bulleted or card list showing all 3+ books with their titles, authors, and availability badges, where unavailable books are visually dimmed.

---

### Problem 3: Reactivity with `ref` and `reactive` (Lesson 03)
**Topic:** Reactivity: `ref` and `reactive`

**Requirements:**
1. Create a `ProfileCounter.vue` component.
2. Use `ref(0)` for `likes` and `reactive({ name: 'Dara', role: 'Frontend Dev', level: 1 })` for `user`.
3. Add a button `"Like (+1)"` that increments `likes.value`.
4. Add a button `"Level Up"` that increments `user.level`.
5. Add a `"Reset"` button that sets `likes.value` back to `0` and `user.level` back to `1`.

**Expected Output:**
Clicking `"Like (+1)"` updates the like count immediately, `"Level Up"` increments the user's level, and `"Reset"` restores both to their starting values.

---

### Problem 4: Events & Two-Way Binding (Lesson 04)
**Topic:** Events and Two-Way Binding

**Requirements:**
1. Create a `QuickFeedback.vue` component.
2. Use `v-model.trim` on a text input for `author` and `v-model` on a `<select>` for `rating` (`1` to `5`).
3. Add a `<textarea>` bound with `v-model.trim` for `comment`.
4. Handle form submission with `@submit.prevent="submitFeedback"`:
   - If `author` or `comment` is empty, show an inline error message.
   - Otherwise, push the feedback into a `submissions` `ref([])` array and clear the form inputs.
5. Render all submitted feedback items below the form.

**Expected Output:**
Submitting an empty form shows `"Please enter your name and comment."` without reloading the page. Valid submissions appear immediately in the list below and reset the form.

---

## Intermediate

### Problem 5: Components, Props, and Emits (Lesson 05)
**Topic:** Components, Props, and Emits

**Requirements:**
1. Create a child component `ProductCard.vue` that accepts props using `defineProps<{ id: number; name: string; price: number }>()` and declares `defineEmits<{ (e: 'add-to-cart', id: number): void }>()`.
2. Display the product `name`, formatted `price` (`$XX.XX`), and an `"Add to Cart"` button that emits `'add-to-cart'` with `props.id`.
3. In `App.vue`, render at least 3 `ProductCard` components from a `products` array.
4. Listen to `@add-to-cart` in `App.vue` and display a running `cartCount` and total price of added items.

**Expected Output:**
Clicking `"Add to Cart"` on any product card increments the cart count and updates the total price in the parent component.

---

### Problem 6: `computed` and `watch` (Lesson 06)
**Topic:** `computed` and `watch`

**Requirements:**
1. Create an `ExpenseFilter.vue` component with a `searchQuery` `ref('')` and an `expenses` array (`id`, `title`, `amount`).
2. Create a `computed` property `filteredExpenses` that filters `expenses` case-insensitively by `searchQuery`.
3. Create a second `computed` property `totalAmount` that sums the `amount` of `filteredExpenses`.
4. Use `watch(searchQuery, ...)` to log `"Searching for: <newVal>"` to the console whenever `searchQuery` changes, and update a `lastUpdated` timestamp string.

**Expected Output:**
Typing in the search box filters the expense list in real time, recalculates the displayed total automatically, and updates the `lastUpdated` text + console log.

---

### Problem 7: Vue Router and API Fetch (Lesson 07)
**Topic:** Vue Router and API Fetch

**Requirements:**
1. Set up Vue Router (`createRouter`, `createWebHistory`) with two routes:
   - `/` → `UsersListView.vue`
   - `/users/:id` → `UserDetailView.vue`
2. In `UsersListView.vue`, fetch `https://jsonplaceholder.typicode.com/users` inside `onMounted`, tracking `loading` and `error` states.
3. Render each user's name as a `<RouterLink :to="`/users/${user.id}`">`.
4. In `UserDetailView.vue`, read `route.params.id` with `useRoute()`, fetch `https://jsonplaceholder.typicode.com/users/${id}`, and display the user's `name`, `email`, and `company.name`, plus a `"Back"` link to `/`.

**Expected Output:**
Visiting `/` shows a loading state then a list of clickable user names; clicking a user navigates to `/users/<id>` and displays their details without a full page reload.

---

## Advanced

### Problem 8: State Management with Pinia (Lesson 08)
**Topic:** State Management with Pinia

**Requirements:**
1. Create a Pinia store `useCartStore` in `src/stores/cart.js` using `defineStore('cart', () => { ... })` (Setup Store style).
2. Store `items` (`ref([])`) where each item has `{ id, name, price, qty }`.
3. Add getters (`computed`): `totalItems` (sum of `qty`) and `subtotal` (sum of `price * qty`).
4. Add actions: `addItem(product)` (increments `qty` if already in cart, otherwise pushes with `qty: 1`), `removeItem(id)`, and `clearCart()`.
5. Use `storeToRefs(cartStore)` in a component to display `totalItems`, `subtotal`, and buttons to test adding/removing/clearing items.

**Expected Output:**
Adding the same product twice increases its quantity to `2` instead of duplicating the row; `totalItems` and `subtotal` update reactively across components.

---

### Problem 9: Composables and Slots (Lesson 09)
**Topic:** Composables and Slots

**Requirements:**
1. Create a reusable composable `src/composables/useToggle.js` that accepts `initialValue = false` and returns `{ state, toggle, setTrue, setFalse }`.
2. Create a `ModalDialog.vue` component that accepts an `open` boolean prop, emits `'close'`, and provides:
   - A named `<slot name="header">` (with fallback content `"Notice"`).
   - A default `<slot>` for the body.
   - A named `<slot name="footer">` for action buttons.
3. Combine `useToggle` and `ModalDialog` in `App.vue` so clicking `"Open Modal"` opens the dialog with custom header, body, and footer content.

**Expected Output:**
Clicking `"Open Modal"` shows the dialog with custom slotted content; clicking the close button or backdrop closes it via `setFalse()`.

---

### Problem 10: Final Project Extension — Task Tracker (Lesson 10)
**Topic:** Final Project: Task Tracker

**Requirements:**
Extend the Task Tracker architecture (Pinia store + Composables + Router + Components) by adding **Priority & Due-Date Filtering with `localStorage` Persistence**:
1. Update the Pinia task store (`useTaskStore`) so every task has `{ id, title, completed, priority: 'low' | 'medium' | 'high' }`.
2. Add a `priorityFilter` state (`'all' | 'low' | 'medium' | 'high'`) and a `filteredTasks` getter that filters by both completion status and priority.
3. Sync `tasks` automatically to `localStorage` using `watch(..., { deep: true })` and load saved tasks on store initialization.
4. Display a colored priority badge on each `TaskItem` and a priority `<select>` in the add-task form.

**Expected Output:**
Users can create tasks with a priority, filter by priority (`All` / `High` / `Medium` / `Low`), and refresh the browser without losing their tasks.
