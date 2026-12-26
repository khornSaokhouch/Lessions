# React Homework (10 Problems)

Practice what you learned across all **10 lessons**! Build each component or hook, then verify your solution in [ANSWERS.md](./ANSWERS.md).

---

## Beginner (4 Problems)

### Problem 1: Components & JSX (Lesson: Beginner 01)
Create a `WelcomeCard` functional component:
1. Define two variables inside the component: `studentName = "Dara"` and `course = "React"`.
2. Return JSX with a `<div className="welcome-card">` containing an `<h2>` greeting (`Welcome, Dara!`) and a `<p>` reading `You are learning React.` using `{}` expressions.

**Expected Output:**
- Renders `Welcome, Dara!` and `You are learning React.` inside a single root `<div>`.

---

### Problem 2: Props & Lists (Lesson: Beginner 02)
Create a `ProductCard` component and render a list of products:
1. `ProductCard` accepts `name` and `price` props and renders `<h3>{name}</h3>` and `<p>${price}</p>`.
2. In `App`, define an array `products = [{ id: 1, name: "Mouse", price: 25 }, { id: 2, name: "Keyboard", price: 65 }]`.
3. Render the array using `.map()`, passing `key={item.id}` and the props to `<ProductCard />`.

**Expected Output:**
- Displays 2 product cards (`Mouse` `$25`, `Keyboard` `$65`) with no React `key` warning in the console.

---

### Problem 3: Conditional Rendering (Lesson: Beginner 03)
Create a `StatusBanner` component that accepts `isLoggedIn` (boolean) and `unreadCount` (number):
1. Use a ternary operator (`? :`) to show `Welcome back!` when `isLoggedIn` is `true`, or `Please log in.` when `false`.
2. Use `&&` to render `<span>You have {unreadCount} new messages</span>` only when `unreadCount > 0`.

**Expected Output:**
- When `isLoggedIn={true}` and `unreadCount={3}`, both `Welcome back!` and `You have 3 new messages` appear. When `unreadCount={0}`, the message span is not rendered.

---

### Problem 4: Styling & Assets (Lesson: Beginner 04)
Create a styled `Alert` component using CSS Modules:
1. Create `Alert.module.css` with `.box` (padding, border-radius) and `.success` (green background and dark green text).
2. Import `styles` from `./Alert.module.css` in `Alert.jsx`.
3. Render `<div className={`${styles.box} ${styles.success}`}>{message}</div>`.

**Expected Output:**
- The alert renders with scoped CSS Module classes that cannot clash with other stylesheets.

---

## Intermediate (3 Problems)

### Problem 5: State & Events (Lesson: Intermediate 01)
Build a `Counter` component with `useState`:
1. Initialize `count` at `0`.
2. Add an `Increment` button (`+1`), a `Decrement` button (`-1`, disabled when `count === 0`), and a `Reset` button (`0`).
3. Use functional state updates (`prev => prev + 1`) in the handlers.

**Expected Output:**
- Clicking `+1` increases the displayed count; `-1` decreases it down to `0` and disables at `0`; `Reset` sets it back to `0`.

---

### Problem 6: `useEffect` & Data Fetching (Lesson: Intermediate 02)
Create a `UserList` component that fetches users on mount:
1. Manage `users` (`[]`), `loading` (`true`), and `error` (`null`) with `useState`.
2. Inside `useEffect(..., [])`, fetch `https://jsonplaceholder.typicode.com/users`.
3. Handle `loading`, `error`, and render the user names in a `<ul>` once loaded.

**Expected Output:**
- Shows `Loading...` initially, then displays the list of fetched user names (or an error message if the request fails).

---

### Problem 7: Forms & Validation (Lesson: Intermediate 03)
Build a controlled `LoginForm` component:
1. Store `email` and `password` in a single `form` state object.
2. On `onSubmit`, call `e.preventDefault()`, validate that `email` includes `"@"` and `password.length >= 6`.
3. Show field error messages if invalid, or display `Login successful!` if valid.

**Expected Output:**
- Submitting invalid input shows clear validation errors; submitting valid input clears errors and shows `Login successful!`.

---

## Advanced (3 Problems)

### Problem 8: Context & Custom Hooks (Lesson: Advanced 01)
Create a `useLocalStorage` custom hook:
1. Accept `(key, initialValue)`.
2. Initialize `useState` by reading and `JSON.parse`-ing `localStorage.getItem(key)` (falling back to `initialValue`).
3. Use `useEffect` to save `JSON.stringify(value)` to `localStorage` whenever `key` or `value` changes.
4. Return `[value, setValue]`.

**Expected Output:**
- Updating state via `setValue` persists across page reloads in `localStorage`.

---

### Problem 9: Final Project — Debounced Search Hook (Lesson: Advanced 02)
Create a `useDebounce` custom hook and use it in a search input:
1. `useDebounce(value, delay = 400)` stores `debouncedValue` in state and updates it inside `useEffect` after `setTimeout(..., delay)`, returning a cleanup function `clearTimeout(timer)`.
2. In `SearchBox`, bind an `<input>` to `query` state and display `Searching for: {debouncedQuery}` using `useDebounce(query, 400)`.

**Expected Output:**
- Typing rapidly does not update `debouncedQuery` until 400ms after the user stops typing.

---

### Problem 10: `useReducer` & `useMemo` (Lesson: Advanced 03)
Build a filterable counter/list or cart reducer + memoized calculation:
1. **Part A (`useReducer`):** Write a `cartReducer(state, action)` supporting `"ADD_ITEM"` (pushes `action.payload` to `state`), `"REMOVE_ITEM"` (filters by `id !== action.payload`), and `"CLEAR"` (returns `[]`).
2. **Part B (`useMemo`):** Given `items` in state, compute `totalPrice` with `useMemo(() => items.reduce((sum, item) => sum + item.price, 0), [items])`.

**Expected Output:**
- Dispatching `"ADD_ITEM"`, `"REMOVE_ITEM"`, and `"CLEAR"` updates the cart immutably, and `totalPrice` only recalculates when `items` changes.
