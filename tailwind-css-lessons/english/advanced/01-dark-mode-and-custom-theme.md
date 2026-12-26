# Advanced 01: Dark Mode & Custom Theme

## In Simple Words
Modern apps almost always support **Dark Mode** and custom brand colors. In Tailwind, you can style dark mode right inline using the `dark:` prefix (for example, `bg-white dark:bg-slate-900`).

And with **Tailwind v4**, customizing your theme (brand colors, custom fonts) doesn't even require a separate JS config file—you can define CSS variables directly inside `@theme` in your CSS file!

---

## Step-by-Step Examples

### 1. Styling Light & Dark Mode with `dark:`
By default, `dark:` follows the user's operating system preference (`prefers-color-scheme: dark`).

```html
<div class="bg-white dark:bg-slate-900 text-slate-900 dark:text-slate-100 p-6 rounded-xl border border-slate-200 dark:border-slate-700">
  <h2 class="text-xl font-bold">Dark Mode Ready</h2>
  <p class="text-slate-600 dark:text-slate-400 mt-1">
    Background, text, and borders all adapt automatically.
  </p>
</div>
```

### 2. Toggling Dark Mode Manually with a `dark` Class
If you want a Dark Mode toggle button in your app, configure Tailwind v4 to watch for a `.dark` class on `<html>`:

```css
/* src/index.css */
@import "tailwindcss";

/* Enable class-based dark mode */
@custom-variant dark (&:where(.dark, .dark *));
```

```js
// Toggle dark mode in JavaScript / React
function toggleDarkMode() {
  document.documentElement.classList.toggle("dark");
}
```

### 3. Defining Custom Brand Colors & Fonts with `@theme` (Tailwind v4)
```css
/* src/index.css */
@import "tailwindcss";

@theme {
  --color-brand: #6366f1;
  --color-brand-dark: #4f46e5;
  --font-display: "Poppins", sans-serif;
}
```

Now you can use `bg-brand`, `hover:bg-brand-dark`, and `font-display` anywhere in your HTML/JSX!

```html
<button class="bg-brand hover:bg-brand-dark text-white font-display px-5 py-2.5 rounded-lg">
  Custom Brand Button
</button>
```

---

## Quick Reference: Dark Mode & Theme

| Feature | Syntax | Purpose |
| :--- | :--- | :--- |
| Dark Mode utility | `dark:bg-slate-900 dark:text-white` | Applies styles when dark mode is active |
| Class-based dark mode | `@custom-variant dark (&:where(.dark, .dark *));` | Lets a JS button toggle `.dark` on `<html>` |
| Custom theme color | `@theme { --color-brand: #6366f1; }` | Generates `bg-brand`, `text-brand`, `border-brand` |
| Custom font | `@theme { --font-display: "Poppins", sans-serif; }` | Generates `font-display` |

---

## Common Mistakes & Tips

> **Tip:** Don't forget to pair `dark:bg-*` with `dark:text-*` and `dark:border-*`! If you only change the background to dark slate, dark gray text will become unreadable.

> **Tip:** Using `bg-slate-900` or `bg-zinc-900` instead of pure `#000000` (`bg-black`) looks much more natural and reduces eye strain in dark mode.

---

## Mini Exercise
Build a **Theme-Aware Profile Card**:
1. Add `@custom-variant dark` and a custom `--color-brand` inside `@theme` in your CSS.
2. Style a card with light/dark classes (`bg-white dark:bg-slate-800 text-slate-900 dark:text-white`).
3. Add a button styled with `bg-brand text-white` that toggles the `dark` class on `document.documentElement`.
