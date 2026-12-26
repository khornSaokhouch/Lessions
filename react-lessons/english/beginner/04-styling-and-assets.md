# Beginner 04: Styling & Static Assets

## 1. CSS Files & CSS Modules
```jsx
import "./App.css";
// Or CSS Module: import styles from "./Button.module.css";
```

## 2. Importing Images
```jsx
import logo from "./assets/logo.png";

export default function Header() {
  return <img src={logo} alt="Logo" width={40} />;
}
```
