# Advanced 01: Context & Custom Hooks

## In Simple Words
When your app grows, passing props down through 4 or 5 layers of components just to reach one button at the bottom becomes messy—this is called **prop drilling**. **React Context** creates a shared "data tunnel" so any component in the tree can read values (like the current user, theme, or language) directly without passing props through every middle component.

**Custom Hooks** let you extract reusable stateful logic (like `useLocalStorage` or `useFetch`) into your own `use...` functions so multiple components can share the same behavior cleanly.

---

## Step-by-Step Examples

### 1. Creating and Using Context (`ThemeContext`)
Three steps: **Create** the context, **Provide** it at a high level, and **Consume** it anywhere below.

```jsx
import { createContext, useContext, useState } from "react";

// 1. Create the Context
const ThemeContext = createContext();

// 2. Create a Provider component to wrap your app
export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");

  function toggleTheme() {
    setTheme((prev) => (prev === "light" ? "dark" : "light"));
  }

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

// 3. Optional custom hook for cleaner usage + safety check
export function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error("useTheme must be used inside a ThemeProvider");
  }
  return context;
}
```

```jsx
// Any deeply nested component can now read and update the theme
function ThemeButton() {
  const { theme, toggleTheme } = useTheme();
  return (
    <button onClick={toggleTheme}>
      Current theme: {theme} (Click to switch)
    </button>
  );
}
```

### 2. Writing a Custom Hook (`useLocalStorage`)
A custom hook is a function starting with `use` that calls built-in React hooks (`useState`, `useEffect`).

```jsx
import { useEffect, useState } from "react";

function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    const saved = localStorage.getItem(key);
    return saved !== null ? JSON.parse(saved) : initialValue;
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
}

// Usage in any component:
function UsernameInput() {
  const [name, setName] = useLocalStorage("username", "");
  return (
    <input
      value={name}
      onChange={(e) => setName(e.target.value)}
      placeholder="Saved automatically..."
    />
  );
}
```

---

## Quick Reference: Context & Custom Hooks

| Tool | Purpose | Key Rule |
| :--- | :--- | :--- |
| `createContext()` | Creates a shared context object | Export a custom hook like `useTheme()` instead of raw context |
| `<Context.Provider value={...}>` | Supplies data to all descendants | Wrap the root or feature section |
| `useContext(Context)` | Reads the nearest Provider value | Re-renders consumer when `value` changes |
| Custom Hook (`use...`) | Reuses stateful logic across components | Must start with `use` so React checks hook rules |

---

## Common Mistakes & Tips

> **Tip:** Don't put *everything* into one giant Context! Every component consuming a Context re-renders whenever its `value` changes. Keep Contexts focused (e.g., `AuthContext`, `ThemeContext`) or split state and dispatch.

> **Tip:** Always start custom hook names with `use` (like `useAuth`, `useFetch`). Without the `use` prefix, React's linter cannot enforce the Rules of Hooks.

> **Tip:** Custom hooks share **logic**, not **state**. Calling `useLocalStorage` in two different components gives each component its own independent state.

---

## Mini Exercise
Build an `AuthContext` + `useAuth` hook:
1. Create `AuthContext` with `user` state (initially `null`), `login(username)`, and `logout()` functions.
2. Wrap your `App` in `<AuthProvider>`.
3. Create a `Navbar` component that calls `useAuth()` to display `"Welcome, <name>"` and a Logout button when logged in, or `"Please sign in"` when logged out.
4. Create a `LoginPanel` component with an input and button that calls `login(name)`.
