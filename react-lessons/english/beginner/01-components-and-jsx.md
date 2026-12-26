# Beginner 01: Components & JSX

## 1. What is React?
**React** is a JavaScript library for building user interfaces out of small, reusable pieces called **Components**.

## 2. Creating a React App with Vite
```bash
npm create vite@latest my-react-app -- --template react
cd my-react-app
npm install
npm run dev
```

## 3. Your First Component (`src/App.jsx`)
```jsx
function Greeting() {
  const name = "Alex";
  return (
    <div>
      <h1>Hello, {name}!</h1>
      <p>Welcome to React.</p>
    </div>
  );
}

export default Greeting;
```
- **JSX** looks like HTML inside JavaScript.
- Use `{}` to put JavaScript variables inside JSX.
- Use `className` instead of `class`.

## Mini Exercise
Create a `ProfileCard` component that displays your name, role, and favorite hobby.
