# កិច្ចការផ្ទះ React (១០ លំហាត់)

អនុវត្តអ្វីដែលអ្នកបានរៀនពីមេរៀនទាំង **១០**! សូមសរសេរ Component ឬ Hook នីមួយៗ ហើយផ្ទៀងផ្ទាត់ចម្លើយនៅក្នុង [ANSWERS.md](./ANSWERS.md)។

---

## កម្រិតដំបូង (៤ លំហាត់)

### លំហាត់ទី ១: Components និង JSX (មេរៀន៖ កម្រិតដំបូង ០១)
បង្កើត Functional Component ឈ្មោះ `WelcomeCard`៖
1. កំណត់អថេរ ២ នៅក្នុង Component៖ `studentName = "Dara"` និង `course = "React"`។
2. ត្រឡប់ JSX ដែលមាន `<div className="welcome-card">` ផ្ទុក `<h2>` (`Welcome, Dara!`) និង `<p>` (`You are learning React.`) ដោយប្រើ `{}`។

**លទ្ធផលរំពឹងទុក៖**
- បង្ហាញ `Welcome, Dara!` និង `You are learning React.` នៅក្នុង `<div>` តែមួយ។

---

### លំហាត់ទី ២: Props និង Lists (មេរៀន៖ កម្រិតដំបូង ០២)
បង្កើត `ProductCard` Component និងបង្ហាញបញ្ជីផលិតផល៖
1. `ProductCard` ទទួល props `name` និង `price` ហើយបង្ហាញ `<h3>{name}</h3>` និង `<p>${price}</p>`។
2. នៅក្នុង `App` កំណត់ Array `products = [{ id: 1, name: "Mouse", price: 25 }, { id: 2, name: "Keyboard", price: 65 }]`។
3. ប្រើ `.map()` ដើម្បីបង្ហាញផលិតផលទាំងអស់ ដោយបញ្ជូន `key={item.id}` និង props ទៅ `<ProductCard />`។

**លទ្ធផលរំពឹងទុក៖**
- បង្ហាញកាតផលិតផល ២ (`Mouse` `$25`, `Keyboard` `$65`) ដោយគ្មានការព្រមាន `key` ក្នុង Console។

---

### លំហាត់ទី ៣: Conditional Rendering (មេរៀន៖ កម្រិតដំបូង ០៣)
បង្កើត `StatusBanner` Component ដែលទទួល `isLoggedIn` (boolean) និង `unreadCount` (number)៖
1. ប្រើ Ternary operator (`? :`) ដើម្បីបង្ហាញ `Welcome back!` ពេល `isLoggedIn` ជា `true` ឬ `Please log in.` ពេល `false`។
2. ប្រើ `&&` ដើម្បីបង្ហាញ `<span>You have {unreadCount} new messages</span>` តែនៅពេល `unreadCount > 0` ប៉ុណ្ណោះ។

**លទ្ធផលរំពឹងទុក៖**
- ពេល `isLoggedIn={true}` និង `unreadCount={3}` វាបង្ហាញទាំងពីរ។ ពេល `unreadCount={0}` វាមិនបង្ហាញសារ `new messages` ឡើយ។

---

### លំហាត់ទី ៤: Styling និង Assets (មេរៀន៖ កម្រិតដំបូង ០៤)
បង្កើត `Alert` Component ដោយប្រើ CSS Modules៖
1. បង្កើត `Alert.module.css` ដែលមាន `.box` (padding, border-radius) និង `.success` (ផ្ទៃពណ៌បៃតងខ្ចី និងអក្សរបៃតងចាស់)។
2. Import `styles` ពី `./Alert.module.css` នៅក្នុង `Alert.jsx`។
3. បង្ហាញ `<div className={`${styles.box} ${styles.success}`}>{message}</div>`។

**លទ្ធផលរំពឹងទុក៖**
- Alert បង្ហាញជាមួយ CSS Module classes ដែលមិនជាន់គ្នាជាមួយឯកសារផ្សេង។

---

## កម្រិតមធ្យម (៣ លំហាត់)

### លំហាត់ទី ៥: State និង Events (មេរៀន៖ កម្រិតមធ្យម ០១)
បង្កើត `Counter` Component ដោយប្រើ `useState`៖
1. កំណត់តម្លៃដំបូង `count` ស្មើ `0`។
2. បង្កើតប៊ូតុង `+1`, `-1` (បិទដំណើរការ `disabled` ពេល `count === 0`) និង `Reset` (`0`)។
3. ប្រើ Functional state update (`prev => prev + 1`)។

**លទ្ធផលរំពឹងទុក៖**
- ចុច `+1` បង្កើនលេខ ចុច `-1` បន្ថយដល់ `0` ហើយប៊ូតុងត្រូវបានបិទ នៅពេល `count === 0` និង `Reset` ត្រឡប់ទៅ `0`។

---

### លំហាត់ទី ៦: `useEffect` និងការទាញទិន្នន័យ (មេរៀន៖ កម្រិតមធ្យម ០២)
បង្កើត `UserList` Component ដែលទាញទិន្នន័យអ្នកប្រើប្រាស់ពេលផ្ទុកដំបូង៖
1. គ្រប់គ្រង `users` (`[]`), `loading` (`true`) និង `error` (`null`) ដោយ `useState`។
2. នៅក្នុង `useEffect(..., [])` ទាញទិន្នន័យពី `https://jsonplaceholder.typicode.com/users`។
3. បង្ហាញ `Loading...`, សារកំហុស (បើមាន) ឬបញ្ជីឈ្មោះអ្នកប្រើប្រាស់ក្នុង `<ul>`។

**លទ្ធផលរំពឹងទុក៖**
- បង្ហាញ `Loading...` ដំបូង រួចបង្ហាញបញ្ជីឈ្មោះអ្នកប្រើប្រាស់ពេលទាញទិន្នន័យរួច។

---

### លំហាត់ទី ៧: Forms និង Validation (មេរៀន៖ កម្រិតមធ្យម ០៣)
បង្កើត Controlled `LoginForm` Component៖
1. រក្សាទុក `email` និង `password` ក្នុង `form` state object តែមួយ។
2. នៅក្នុង `onSubmit` ហៅ `e.preventDefault()` រួចពិនិត្យថា `email` មាន `"@"` និង `password.length >= 6`។
3. បង្ហាញសារកំហុសប្រសិនបើមិនត្រឹមត្រូវ ឬបង្ហាញ `Login successful!` ប្រសិនបើត្រឹមត្រូវ។

**លទ្ធផលរំពឹងទុក៖**
- ពេលបញ្ចូលទិន្នន័យខុស វាបង្ហាញសារកំហុសច្បាស់លាស់។ ពេលត្រឹមត្រូវ វាបង្ហាញ `Login successful!`។

---

## កម្រិតខ្ពស់ (៣ លំហាត់)

### លំហាត់ទី ៨: Context និង Custom Hooks (មេរៀន៖ កម្រិតខ្ពស់ ០១)
បង្កើត Custom Hook ឈ្មោះ `useLocalStorage`៖
1. ទទួល `(key, initialValue)`។
2. កំណត់តម្លៃដំបូងក្នុង `useState` ដោយអាន និង `JSON.parse` ពី `localStorage.getItem(key)` (ឬប្រើ `initialValue` បើគ្មាន)។
3. ប្រើ `useEffect` ដើម្បីរក្សាទុក `JSON.stringify(value)` ទៅ `localStorage` រាល់ពេល `key` ឬ `value` ផ្លាស់ប្តូរ។
4. ត្រឡប់ `[value, setValue]`។

**លទ្ធផលរំពឹងទុក៖**
- ការកែប្រែ State តាមរយៈ `setValue` នឹងរក្សាទុកក្នុង `localStorage` ទោះបី Refresh ទំព័រក៏ដោយ។

---

### លំហាត់ទី ៩: គម្រោងចុងក្រោយ — `useDebounce` Hook (មេរៀន៖ កម្រិតខ្ពស់ ០២)
បង្កើត `useDebounce` Hook ហើយប្រើក្នុងប្រអប់ស្វែងរក៖
1. `useDebounce(value, delay = 400)` រក្សាទុក `debouncedValue` ក្នុង state និងធ្វើបច្ចុប្បន្នភាពវាក្នុង `useEffect` ក្រោយ `setTimeout(..., delay)` ព្រមទាំងត្រឡប់ cleanup `clearTimeout(timer)`។
2. ក្នុង `SearchBox` ភ្ជាប់ `<input>` ទៅ `query` state ហើយបង្ហាញ `Searching for: {debouncedQuery}`។

**លទ្ធផលរំពឹងទុក៖**
- ពេលវាយអក្សរលឿនៗ `debouncedQuery` មិនផ្លាស់ប្តូរភ្លាមទេ រហូតដល់អ្នកឈប់វាយរយៈពេល 400ms។

---

### លំហាត់ទី ១០: `useReducer` និង `useMemo` (មេរៀន៖ កម្រិតខ្ពស់ ០៣)
បង្កើតកន្ត្រកទំនិញដោយប្រើ `useReducer` និងគណនាតម្លៃសរុបដោយប្រើ `useMemo`៖
1. **ផ្នែក ក (`useReducer`)៖** សរសេរ `cartReducer(state, action)` ដែលគាំទ្រ `"ADD_ITEM"`, `"REMOVE_ITEM"` (ច្រោះ `id !== action.payload`) និង `"CLEAR"` (`[]`)។
2. **ផ្នែក ខ (`useMemo`)៖** គណនា `totalPrice` ដោយប្រើ `useMemo(() => items.reduce((sum, item) => sum + item.price, 0), [items])`។

**លទ្ធផលរំពឹងទុក៖**
- ការហៅ `dispatch` ធ្វើបច្ចុប្បន្នភាពកន្ត្រកបានត្រឹមត្រូវ ហើយ `totalPrice` គណនាឡើងវិញតែនៅពេល `items` ផ្លាស់ប្តូរប៉ុណ្ណោះ។
