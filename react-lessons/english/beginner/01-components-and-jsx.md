# Beginner 01: Components & JSX

## In Simple Words
Think of a React app like building with LEGO bricks. Each **Component** is a reusable LEGO brick—like a button, a navbar, or a profile card. Instead of writing one giant HTML file, you build small components and snap them together.

**JSX (JavaScript XML)** is the syntax React uses to describe what a component looks like on screen. It looks just like HTML, except it lives inside JavaScript functions so you can easily mix in variables, logic, and data.

---

## Step-by-Step Examples

### 1. Creating a React App with Vite
Before writing components, create a project folder using Vite (a fast modern build tool):

```bash
# Create a new React project
npm create vite@latest my-react-app -- --template react

# Move into the project folder and install dependencies
cd my-react-app
npm install

# Start the local development server
npm run dev
```

### 2. Your First Component (`src/App.jsx`)
A React component is simply a JavaScript function whose name starts with a **capital letter** and returns JSX.

```jsx
// Component names MUST start with a capital letter (e.g., Greeting, not greeting)
function Greeting() {
  const name = "Alex";
  const lessonNumber = 1;

  return (
    // Use className instead of class in JSX
    <div className="greeting-box">
      {/* Use curly braces {} to insert JavaScript expressions */}
      <h1>Hello, {name}!</h1>
      <p>Welcome to React Lesson {lessonNumber}.</p>
    </div>
  );
}

export default Greeting;
```

### 3. Composing Multiple Components Together
You can use one component inside another just like custom HTML tags.

```jsx
function Header() {
  return <h1>My Learning Dashboard</h1>;
}

function Footer() {
  return <p>© 2025 React Beginner Course</p>;
}

// App combines Header and Footer into one page
function App() {
  return (
    <>
      {/* <>...</> is a Fragment: groups elements without adding an extra <div> */}
      <Header />
      <main>
        <p>Today we are learning Components and JSX!</p>
      </main>
      <Footer />
    </>
  );
}

export default App;
```

---

## Quick Reference: JSX Rules

| Concept | HTML | JSX in React |
| :--- | :--- | :--- |
| CSS classes | `class="box"` | `className="box"` |
| JavaScript values | Not built-in | `{variableName}` or `{1 + 1}` |
| Self-closing tags | `<img src="...">` or `<br>` | `<img src="..." />` or `<br />` (slash required) |
| Multiple root elements | Allowed anywhere | Must wrap in one parent `<div>` or `<>...</>` |
| Comments | `<!-- comment -->` | `{/* comment */}` |

---

## Common Mistakes & Tips

> **Tip:** Always capitalize your component names (`UserCard`, `Navbar`). If you write `function userCard()`, React treats it as a regular HTML tag instead of a component and nothing will render.

> **Tip:** Returning two sibling tags without a wrapper (like `<h1>Hi</h1><p>Bye</p>`) causes a syntax error. Wrap them in a Fragment `<>...</>` when you don't want an extra `<div>` in the DOM.

> **Tip:** Remember that `{}` in JSX only accepts **expressions** (things that produce a value, like `name`, `2 + 2`, or `isLoggedIn ? "Yes" : "No"`), not statements like `if` or `for`.

---

## Mini Exercise
Build a `ProfileCard` component in `src/App.jsx`:
1. Create a function component named `ProfileCard`.
2. Inside the function, declare variables for `name`, `role`, and `hobby`.
3. Return a `<div>` containing an `<h2>` for the name, a `<p>` for the role, and a `<p>` for the hobby using `{}`.
4. Render `<ProfileCard />` inside your `App` component twice to see how reusable components work!
