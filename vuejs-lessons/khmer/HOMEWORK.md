# លំហាត់ Vue.js (១០ លំហាត់)

ហ្វឹកហាត់មេរៀននីមួយៗតាមលំដាប់។ លំហាត់នីមួយៗត្រូវគ្នា 1-to-1 ជាមួយមេរៀនទាំង ១០ ក្នុងវគ្គសិក្សានេះ (**កម្រិតដំបូង ៤**, **កម្រិតមធ្យម ៣**, **កម្រិតខ្ពស់ ៣**)។ សូមព្យាយាមដោះស្រាយដោយខ្លួនឯងជាមុន មុនពេលពិនិត្យចម្លើយនៅក្នុង [ANSWERS.md](ANSWERS.md)។

---

## កម្រិតដំបូង (Beginner)

### លំហាត់ទី ១៖ ការដំឡើងគម្រោង និង Component ដំបូង (មេរៀនទី ០១)
**ប្រធានបទ៖** តើ Vue ជាអ្វី និងការដំឡើង

**តម្រូវការ៖**
1. បង្កើតគម្រោង Vue 3 ថ្មី (ដោយប្រើ `npm create vue@latest`) ឬប្រើគម្រោង Vite + Vue 3 ដែលមានស្រាប់។
2. កែប្រែ `src/App.vue` ដោយប្រើ `<script setup>`។
3. ប្រកាសអថេរថេរ (constants) ចំនួន ២៖ `courseName` (`"Vue 3 Mastery"`) និង `studentName` (ឈ្មោះរបស់អ្នក)។
4. បង្ហាញចំណងជើង (`<h1>`) ជាមួយ `courseName`, កថាខណ្ឌស្វាគមន៍ `studentName`, និង `<style scoped>` ដើម្បីតម្រឹមអក្សរនៅកណ្តាល និងដាក់ពណ៌ `#42b883` លើ `<h1>`។

**លទ្ធផលរំពឹងទុក៖**
Browser បង្ហាញ៖
- `Vue 3 Mastery` ពណ៌បៃតង Vue (`#42b883`) នៅកណ្តាល។
- `Welcome, <ឈ្មោះរបស់អ្នក>! Ready to learn Vue 3.` នៅខាងក្រោមចំណងជើង។

---

### លំហាត់ទី ២៖ Template Syntax និង Directives (មេរៀនទី ០២)
**ប្រធានបទ៖** Template Syntax និង Directives

**តម្រូវការ៖**
1. បង្កើត component `BookShelf.vue` ដោយប្រើ `<script setup>`។
2. កំណត់ array `books` ដែលមាន object យ៉ាងតិច ៣ ដោយមាន `id`, `title`, `author`, និង `available` (boolean)។
3. ប្រើ `v-for` ជាមួយ `:key="book.id"` ដើម្បីបង្ហាញសៀវភៅនីមួយៗក្នុងបញ្ជី។
4. ប្រើ `v-if` / `v-else` ដើម្បីបង្ហាញ `"In Stock"` ពេល `available` ជា `true` ឬ `"Checked Out"` ពេល `false`។
5. ភ្ជាប់ dynamic `class` (`:class`) ដើម្បីឱ្យសៀវភៅ `"Checked Out"` មើលទៅស្រអាប់ជាងមុន។

**លទ្ធផលរំពឹងទុក៖**
បញ្ជីសៀវភៅទាំង ៣+ ជាមួយចំណងជើង អ្នកនិពន្ធ និងស្លាកស្ថានភាព ដែលសៀវភៅមិនទំនេរត្រូវបានបន្ថយពន្លឺ។

---

### លំហាត់ទី ៣៖ Reactivity ជាមួយ `ref` និង `reactive` (មេរៀនទី ០៣)
**ប្រធានបទ៖** Reactivity៖ `ref` និង `reactive`

**តម្រូវការ៖**
1. បង្កើត component `ProfileCounter.vue`។
2. ប្រើ `ref(0)` សម្រាប់ `likes` និង `reactive({ name: 'Dara', role: 'Frontend Dev', level: 1 })` សម្រាប់ `user`។
3. បន្ថែមប៊ូតុង `"Like (+1)"` ដើម្បីបង្កើន `likes.value`។
4. បន្ថែមប៊ូតុង `"Level Up"` ដើម្បីបង្កើន `user.level`។
5. បន្ថែមប៊ូតុង `"Reset"` ដើម្បីកំណត់ `likes.value` ទៅ `0` និង `user.level` ទៅ `1` វិញ។

**លទ្ធផលរំពឹងទុក៖**
ការចុច `"Like (+1)"` បង្កើនចំនួន Like ភ្លាមៗ, `"Level Up"` បង្កើន Level, និង `"Reset"` កំណត់តម្លៃទាំងពីរឡើងវិញ។

---

### លំហាត់ទី ៤៖ Events និង Two-Way Binding (មេរៀនទី ០៤)
**ប្រធានបទ៖** Events និង Two-Way Binding

**តម្រូវការ៖**
1. បង្កើត component `QuickFeedback.vue`។
2. ប្រើ `v-model.trim` លើ input សម្រាប់ `author` និង `v-model.number` លើ `<select>` សម្រាប់ `rating` (`1` ដល់ `5`)។
3. បន្ថែម `<textarea>` ភ្ជាប់ជាមួយ `v-model.trim` សម្រាប់ `comment`។
4. គ្រប់គ្រងការបញ្ជូនទម្រង់ដោយ `@submit.prevent="submitFeedback"`៖
   - បើ `author` ឬ `comment` ទទេ បង្ហាញសារកំហុស។
   - បើត្រឹមត្រូវ បញ្ចូលទិន្នន័យទៅក្នុង `submissions` (`ref([])`) ហើយសម្អាតទម្រង់។
5. បង្ហាញបញ្ជីមតិយោបល់ដែលបានបញ្ជូននៅខាងក្រោមទម្រង់។

**លទ្ធផលរំពឹងទុក៖**
ការបញ្ជូនទម្រង់ទទេបង្ហាញសារ `"Please enter your name and comment."` ដោយមិន reload ទំព័រ។ ទិន្នន័យត្រឹមត្រូវនឹងបង្ហាញក្នុងបញ្ជីភ្លាមៗ។

---

## កម្រិតមធ្យម (Intermediate)

### លំហាត់ទី ៥៖ Components, Props, និង Emits (មេរៀនទី ០៥)
**ប្រធានបទ៖** Components, Props, និង Emits

**តម្រូវការ៖**
1. បង្កើត child component `ProductCard.vue` ដែលទទួល props (`id`, `name`, `price`) តាម `defineProps` និងប្រកាស `defineEmits(['add-to-cart'])`។
2. បង្ហាញ `name`, `price` (`$XX.XX`), និងប៊ូតុង `"Add to Cart"` ដែល emit `'add-to-cart'` ជាមួយ `props.id`។
3. ក្នុង `App.vue` បង្ហាញ `ProductCard` យ៉ាងតិច ៣ ពី array `products`។
4. ស្តាប់ `@add-to-cart` ក្នុង `App.vue` ហើយបង្ហាញ `cartCount` និងតម្លៃសរុប។

**លទ្ធផលរំពឹងទុក៖**
ការចុច `"Add to Cart"` លើផលិតផលណាមួយនឹងបង្កើនចំនួនក្នុងកន្ត្រក និងគណនាតម្លៃសរុបក្នុង parent component ភ្លាមៗ។

---

### លំហាត់ទី ៦៖ `computed` និង `watch` (មេរៀនទី ០៦)
**ប្រធានបទ៖** `computed` និង `watch`

**តម្រូវការ៖**
1. បង្កើត `ExpenseFilter.vue` ដែលមាន `searchQuery` (`ref('')`) និង array `expenses` (`id`, `title`, `amount`)។
2. បង្កើត `computed` ឈ្មោះ `filteredExpenses` ដើម្បីច្រោះ `expenses` តាម `searchQuery` (មិនប្រកាន់អក្សរធំ/តូច)។
3. បង្កើត `computed` ទីពីរឈ្មោះ `totalAmount` ដើម្បីបូកសរុប `amount` នៃ `filteredExpenses`។
4. ប្រើ `watch(searchQuery, ...)` ដើម្បី log `"Searching for: <newVal>"` ទៅ console និងធ្វើបច្ចុប្បន្នភាព `lastUpdated`។

**លទ្ធផលរំពឹងទុក៖**
ការវាយពាក្យស្វែងរកនឹងច្រោះបញ្ជីចំណាយភ្លាមៗ គណនាតម្លៃសរុបឡើងវិញ និងធ្វើបច្ចុប្បន្នភាពម៉ោង `lastUpdated`។

---

### លំហាត់ទី ៧៖ Vue Router និងការទាញទិន្នន័យ API (មេរៀនទី ០៧)
**ប្រធានបទ៖** Vue Router និងការទាញទិន្នន័យ API

**តម្រូវការ៖**
1. កំណត់ Vue Router (`createRouter`, `createWebHistory`) ជាមួយ route ២៖
   - `/` → `UsersListView.vue`
   - `/users/:id` → `UserDetailView.vue`
2. ក្នុង `UsersListView.vue` ទាញទិន្នន័យពី `https://jsonplaceholder.typicode.com/users` ក្នុង `onMounted` ដោយគ្រប់គ្រង `loading` និង `error`។
3. បង្ហាញឈ្មោះអ្នកប្រើប្រាស់នីមួយៗជា `<RouterLink :to="`/users/${user.id}`">`។
4. ក្នុង `UserDetailView.vue` អាន `route.params.id` ដោយ `useRoute()`, ទាញទិន្នន័យពី `https://jsonplaceholder.typicode.com/users/${id}`, និងបង្ហាញ `name`, `email`, `company.name` ព្រមទាំងតំណភ្ជាប់ `"Back"` ទៅ `/`។

**លទ្ធផលរំពឹងទុក៖**
ការចូល `/` បង្ហាញស្ថានភាព Loading រួចបញ្ជីអ្នកប្រើប្រាស់; ចុចលើឈ្មោះណាមួយនឹងប្តូរទៅ `/users/<id>` ដោយមិន reload ទំព័រ។

---

## កម្រិតខ្ពស់ (Advanced)

### លំហាត់ទី ៨៖ ការគ្រប់គ្រង State ជាមួយ Pinia (មេរៀនទី ០៨)
**ប្រធានបទ៖** ការគ្រប់គ្រង State ជាមួយ Pinia

**តម្រូវការ៖**
1. បង្កើត Pinia store `useCartStore` ក្នុង `src/stores/cart.js` ដោយប្រើ `defineStore('cart', () => { ... })`។
2. រក្សាទុក `items` (`ref([])`) ដែលមាន `{ id, name, price, qty }`។
3. បន្ថែម getters (`computed`): `totalItems` និង `subtotal`។
4. បន្ថែម actions: `addItem(product)` (បង្កើន `qty` បើមានរួច ឬបន្ថែមថ្មីដោយ `qty: 1`), `removeItem(id)`, និង `clearCart()`។
5. ប្រើ `storeToRefs(cartStore)` ក្នុង component ដើម្បីបង្ហាញ `totalItems`, `subtotal` និងប៊ូតុងសាកល្បង។

**លទ្ធផលរំពឹងទុក៖**
ការបន្ថែមផលិតផលដដែលពីរដងនឹងបង្កើន `qty` ទៅ `2` ជំនួសឱ្យការបង្កើតជួរស្ទួន; `totalItems` និង `subtotal` ផ្លាស់ប្តូរដោយស្វ័យប្រវត្តិ។

---

### លំហាត់ទី ៩៖ Composables និង Slots (មេរៀនទី ០៩)
**ប្រធានបទ៖** Composables និង Slots

**តម្រូវការ៖**
1. បង្កើត composable `src/composables/useToggle.js` ដែលទទួល `initialValue = false` និង return `{ state, toggle, setTrue, setFalse }`។
2. បង្កើត component `ModalDialog.vue` ដែលទទួល prop `open` (Boolean), emit `'close'`, និងមាន៖
   - Named slot `<slot name="header">` (មានអក្សរលំនាំដើម `"Notice"`)
   - Default `<slot>` សម្រាប់ខ្លឹមសារ
   - Named slot `<slot name="footer">` សម្រាប់ប៊ូតុង
3. ប្រើ `useToggle` និង `ModalDialog` រួមគ្នាក្នុង `App.vue`។

**លទ្ធផលរំពឹងទុក៖**
ការចុច `"Open Modal"` បើកផ្ទាំង dialog ជាមួយខ្លឹមសារ slot; ការចុចប៊ូតុងបិទ ឬផ្ទៃខាងក្រោយនឹងបិទវាវិញតាម `setFalse()`។

---

### លំហាត់ទី ១០៖ ពង្រីកគម្រោងបញ្ចប់ — Task Tracker (មេរៀនទី ១០)
**ប្រធានបទ៖** គម្រោងបញ្ចប់៖ Task Tracker

**តម្រូវការ៖**
ពង្រីក Task Tracker (Pinia + Watch + Components) ដោយបន្ថែម **ការច្រោះតាមអាទិភាព (Priority) និងការរក្សាទុកក្នុង `localStorage`**：
1. ធ្វើបច្ចុប្បន្នភាព `useTaskStore` ដើម្បីឱ្យកិច្ចការនីមួយៗមាន `{ id, title, completed, priority: 'low' | 'medium' | 'high' }`។
2. បន្ថែម `priorityFilter` (`'all' | 'low' | 'medium' | 'high'`) និង `filteredTasks` getter ដែលច្រោះទាំងស្ថានភាព និងអាទិភាព។
3. រក្សាទុក `tasks` ទៅ `localStorage` ដោយស្វ័យប្រវត្តិតាម `watch(..., { deep: true })` និងផ្ទុកទិន្នន័យឡើងវិញពេល store ចាប់ផ្តើម។
4. បង្ហាញស្លាកពណ៌អាទិភាពលើកិច្ចការនីមួយៗ និង `<select>` ជ្រើសរើសអាទិភាពក្នុងទម្រង់បន្ថែម។

**លទ្ធផលរំពឹងទុក៖**
អ្នកប្រើប្រាស់អាចបង្កើតកិច្ចការជាមួយអាទិភាព ច្រោះតាមអាទិភាព និង refresh browser ដោយមិនបាត់បង់ទិន្នន័យ។
