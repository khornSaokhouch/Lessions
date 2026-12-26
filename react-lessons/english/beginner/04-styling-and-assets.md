# Beginner 04: Styling & Assets

## In Simple Words
A React app needs colors, spacing, fonts, and images just like any website. In React, you can style components in three main ways:
1. **External CSS files** (`import "./Button.css"`) — familiar standard CSS.
2. **CSS Modules** (`import styles from "./Button.module.css"`) — scoped CSS so class names never clash between components.
3. **Inline `style` objects** (`style={{ color: "blue" }}`) — great for dynamic values calculated in JavaScript.

For **images and assets**, importing them directly in JavaScript (`import logo from "./assets/logo.png"`) lets Vite bundle and optimize them automatically.

---

## Step-by-Step Examples

### 1. External CSS & Dynamic `className`
Import a `.css` file at the top of your component file, and use `className` in JSX.

```css
/* src/components/Alert.css */
.alert {
  padding: 12px 16px;
  border-radius: 8px;
  font-weight: 500;
}
.alert-success {
  background-color: #dcfce7;
  color: #166534;
}
.alert-error {
  background-color: #fee2e2;
  color: #991b1b;
}
```

```jsx
// src/components/Alert.jsx
import "./Alert.css";

function Alert({ type = "success", message }) {
  // Combine static and dynamic class names with a template literal
  return <div className={`alert alert-${type}`}>{message}</div>;
}

export default Alert;
```

### 2. CSS Modules (Scoped Styles)
Files ending in `.module.css` generate unique class names automatically, preventing accidental style overrides.

```css
/* src/components/Card.module.css */
.card {
  border: 1px solid #e5e7eb;
  padding: 20px;
  border-radius: 12px;
}
.title {
  font-size: 1.25rem;
  color: #111827;
}
```

```jsx
// src/components/Card.jsx
import styles from "./Card.module.css";

function Card({ title, children }) {
  return (
    <div className={styles.card}>
      <h3 className={styles.title}>{title}</h3>
      <div>{children}</div>
    </div>
  );
}
```

### 3. Importing Images & Using Inline Styles
Inline styles use a JavaScript object where CSS properties are written in **camelCase** (`backgroundColor`, not `background-color`).

```jsx
import avatarImg from "../assets/avatar.png";

function UserBadge({ name, highlightColor = "#3b82f6" }) {
  return (
    <div
      style={{
        display: "flex",
        alignItems: "center",
        gap: "12px",
        borderLeft: `4px solid ${highlightColor}`,
        paddingLeft: "12px",
      }}
    >
      <img src={avatarImg} alt={`${name}'s avatar`} width={48} height={48} />
      <span>{name}</span>
    </div>
  );
}
```

---

## Quick Reference: Styling Options

| Approach | File / Syntax | Best For |
| :--- | :--- | :--- |
| Standard CSS | `import "./App.css"` + `className="box"` | Global styles, simple projects |
| CSS Modules | `import s from "./Box.module.css"` + `className={s.box}` | Component-scoped styles without name collisions |
| Inline `style` | `style={{ backgroundColor: color }}` | Dynamic values from props or state |
| Local Images | `import img from "./assets/photo.jpg"` | Images in `src/assets/` bundled by Vite |
| Public Assets | `<img src="/favicon.ico" />` | Static files placed in the `public/` folder |

---

## Common Mistakes & Tips

> **Tip:** In inline `style={{ ... }}`, the outer `{}` enters JavaScript mode in JSX, and the inner `{}` is a JavaScript object. Always use camelCase property names (`fontSize`, `marginTop`) and put string values in quotes (`"16px"`).

> **Tip:** Don't put `src/assets/` paths as plain strings like `<img src="./assets/logo.png" />`—when Vite builds your app for production, that path can break. Always `import` images from `src/assets/` or place them in `public/` and reference them from `/`.

> **Tip:** Always include a meaningful `alt` attribute on `<img>` tags for accessibility and screen readers.

---

## Mini Exercise
Style a `TeamMember` card:
1. Create `TeamMember.module.css` with classes `.card`, `.avatar`, and `.role`.
2. Create `TeamMember.jsx` and import the CSS module as `styles`.
3. Import a local image (or use a placeholder image URL) for the `<img>` `src` and apply `styles.avatar`.
4. Add an inline `style` prop to highlight the card border using a `color` prop passed from `App`.
