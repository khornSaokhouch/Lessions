# Beginner 01: Setup & Utility Classes

## In Simple Words
In traditional CSS, you write HTML in one file and CSS rules in another file, inventing class names like `.primary-blue-button`. **Tailwind CSS** takes a different approach called **utility-first**: it gives you tiny, single-purpose classes (like `bg-blue-600`, `text-white`, `px-4`, `rounded-lg`) that you apply directly in your HTML or JSX `className`.

Think of it like cooking with pre-measured spices instead of mixing a custom sauce from scratch every time—you build UI much faster and your styles stay consistent.

---

## Step-by-Step Examples

### 1. Quick Setup with Vite + Tailwind v4
```bash
# Install Tailwind CSS and its Vite plugin
npm install tailwindcss @tailwindcss/vite
```

```css
/* src/index.css — Import Tailwind with a single line */
@import "tailwindcss";
```

*(For quick practice without installing anything, you can also add `<script src="https://cdn.tailwindcss.com"></script>` inside `<head>` of an HTML file.)*

### 2. Building Your First Styled Button
Each class does exactly one job:

```html
<!-- bg-blue-600 = background color, text-white = text color, px-4 py-2 = padding -->
<button class="bg-blue-600 text-white px-4 py-2 rounded-lg font-medium">
  Click Me
</button>
```

### 3. Composing a Simple Alert Banner
Combine multiple utility classes to style a complete component without writing any custom CSS:

```html
<div class="bg-green-100 text-green-800 px-4 py-3 rounded-md font-semibold">
  ✅ Your profile has been saved!
</div>
```

---

## Quick Reference: Essential Utility Classes

| Class | CSS Equivalent | Meaning |
| :--- | :--- | :--- |
| `bg-blue-600` | `background-color: #2563eb;` | Blue background (shade 600) |
| `text-white` | `color: #ffffff;` | White text color |
| `px-4` | `padding-left: 1rem; padding-right: 1rem;` | Horizontal padding (`16px`) |
| `py-2` | `padding-top: 0.5rem; padding-bottom: 0.5rem;` | Vertical padding (`8px`) |
| `rounded-lg` | `border-radius: 0.5rem;` | Rounded corners (`8px`) |
| `font-medium` | `font-weight: 500;` | Medium-bold text |

---

## Common Mistakes & Tips

> **Tip:** Tailwind uses a **4px spacing scale**: `1` unit = `0.25rem` = `4px`. So `p-4` is `16px`, `p-6` is `24px`, and `p-8` is `32px`.

> **Tip:** Never build Tailwind class names dynamically with string concatenation like `` `bg-${color}-500` ``! Tailwind scans your source files for complete class names at build time, so partial strings won't be generated. Always write full class names (e.g., `isError ? "bg-red-500" : "bg-green-500"`).

> **Tip:** In React (`.jsx`), remember to use `className="..."` instead of `class="..."`.

---

## Mini Exercise
Create a **"Delete"** button and an **"Info"** badge in HTML or JSX:
1. Make a red button (`bg-red-600`) with white bold text (`text-white font-bold`), `px-5 py-2.5`, and rounded corners (`rounded-lg`).
2. Below it, create a light-blue info box (`bg-sky-100 text-sky-900`) with padding `p-4` and `rounded-md`.
