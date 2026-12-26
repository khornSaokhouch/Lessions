# Beginner 02: Props & Lists

## In Simple Words
If components are LEGO bricks, **Props** (short for *properties*) are the settings you pass into each brick to customize it—just like passing arguments to a JavaScript function. Instead of hardcoding `"Alex"` inside a `UserCard`, you pass `name="Alex"` from the parent component so the same card can display any user.

When you have an array of items (like 10 products or 50 messages), you don't copy-paste `<UserCard />` 50 times. Instead, you use JavaScript's `.map()` method to turn an array of data into a **list** of JSX elements.

---

## Step-by-Step Examples

### 1. Passing and Reading Props
Props are passed like HTML attributes and received as a single object (usually destructured in the parameters).

```jsx
// Destructure { name, role } directly from the props object
function UserCard({ name, role = "Student" }) {
  return (
    <div className="card">
      <h3>{name}</h3>
      {/* If no role is passed, it defaults to "Student" */}
      <p>Role: {role}</p>
    </div>
  );
}

function App() {
  return (
    <div>
      {/* Pass string props with quotes, numbers/booleans with {} */}
      <UserCard name="Sophea" role="Frontend Developer" />
      <UserCard name="Dara" />
    </div>
  );
}

export default App;
```

### 2. Rendering a List with `.map()` and `key`
Every item rendered inside `.map()` needs a unique `key` prop so React can track which items changed, were added, or were removed.

```jsx
function TaskList() {
  const tasks = [
    { id: 1, title: "Learn JSX" },
    { id: 2, title: "Practice Props" },
    { id: 3, title: "Build a Todo App" },
  ];

  return (
    <ul>
      {tasks.map((task) => (
        // Use a stable unique ID for key (avoid array index when list can change)
        <li key={task.id}>{task.title}</li>
      ))}
    </ul>
  );
}

export default TaskList;
```

### 3. Passing `children` Prop
Anything placed *between* a component's opening and closing tags is automatically available as the `children` prop.

```jsx
function AlertBox({ children }) {
  return <div className="alert-box">{children}</div>;
}

function App() {
  return (
    <AlertBox>
      <h4>Heads up!</h4>
      <p>You have 3 unread notifications.</p>
    </AlertBox>
  );
}
```

---

## Quick Reference: Props & Lists

| Concept | Syntax | Purpose |
| :--- | :--- | :--- |
| Pass string prop | `<Card title="Hello" />` | Send text data to child |
| Pass JS value prop | `<Card count={5} active={true} />` | Send numbers, booleans, objects, or functions |
| Read props | `function Card({ title, count })` | Destructure props in child component |
| Default prop value | `function Card({ role = "Guest" })` | Fallback when prop is omitted |
| Render list | `items.map((item) => <Item key={item.id} />)` | Convert data array into JSX |

---

## Common Mistakes & Tips

> **Tip:** Never try to modify a prop inside a child component (e.g., `props.name = "New"`). Props are **read-only**. If data needs to change, use state in the parent component.

> **Tip:** Always put the `key` prop on the outermost element returned by `.map()`. If you forget `key`, React prints a warning in the browser console; if you use the array index (`i`) as a key on a list that gets reordered or filtered, UI bugs can happen.

> **Tip:** Notice the parentheses `=> (...)` vs curly braces `=> { return ... }` in `.map()`. If you use `{}` without `return`, nothing renders!

---

## Mini Exercise
Create a `ProductList` app:
1. Create an array called `products` with 3 objects, each having `id`, `name`, and `price`.
2. Create a `ProductCard` component that accepts `name` and `price` as props and displays them.
3. In `App`, use `products.map()` to render a `<ProductCard />` for each product, passing `key={product.id}`.
4. Bonus: Add a `children` prop to a `Container` wrapper component and wrap your product list inside it.
