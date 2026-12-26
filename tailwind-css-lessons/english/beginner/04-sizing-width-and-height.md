# Beginner 04: Sizing (Width & Height)

## In Simple Words
Controlling how wide and tall elements are is essential for layouts. Tailwind provides simple utilities for **fixed sizes** (`w-64`, `h-12`), **percentages/fractions** (`w-1/2`, `w-full`), **screen sizes** (`min-h-screen`), and **maximum widths** (`max-w-4xl`) so your content never stretches too wide on big monitors.

---

## Step-by-Step Examples

### 1. Full-Screen Hero Section (`min-h-screen` & `max-w-2xl`)
Use `min-h-screen` (not `h-screen`) for page sections so content can still grow if it's taller than the viewport.

```html
<section class="min-h-screen bg-slate-900 text-white flex items-center justify-center p-6">
  <div class="max-w-2xl w-full text-center space-y-4">
    <h1 class="text-4xl font-bold">Build Fast with Tailwind</h1>
    <p class="text-slate-300">Clean, responsive layouts without leaving your HTML.</p>
  </div>
</section>
```

### 2. Two-Column Layout with Fractions (`w-1/3` and `w-2/3`)
```html
<div class="flex gap-4">
  <aside class="w-1/3 bg-gray-100 p-4 rounded-lg">Sidebar (33%)</aside>
  <main class="w-2/3 bg-white border p-4 rounded-lg">Main Content (66%)</main>
</div>
```

### 3. Square Icons & Avatars with `size-*`
Instead of writing both `w-10 h-10`, Tailwind lets you use `size-10` to set width and height together!

```html
<div class="flex items-center gap-3">
  <div class="size-10 bg-blue-600 text-white rounded-full flex items-center justify-center font-bold">
    A
  </div>
  <span>Alex</span>
</div>
```

---

## Quick Reference: Width & Height Utilities

| Utility | CSS Equivalent | Common Use Case |
| :--- | :--- | :--- |
| `w-full` | `width: 100%;` | Stretch to fill parent width |
| `w-1/2`, `w-1/3` | `width: 50%;`, `width: 33.333%;` | Proportional columns |
| `max-w-md`, `max-w-4xl` | `max-width: 28rem;`, `56rem` | Limit reading/container width |
| `size-12` | `width: 3rem; height: 3rem;` | Square avatars and icons (`48px × 48px`) |
| `min-h-screen` | `min-height: 100vh;` | Full-height page or hero section |
| `w-[350px]` | `width: 350px;` | Arbitrary custom value when needed |

---

## Common Mistakes & Tips

> **Tip:** Prefer `min-h-screen` over `h-screen` for page wrappers. If you use `h-screen` and content overflows on a small phone screen, it can get cut off or overlap the footer.

> **Tip:** Combine `w-full max-w-xl mx-auto` for page containers: on mobile it fills `100%` of the screen, and on desktop it stops at `max-w-xl` and centers itself.

> **Tip:** Need an exact pixel size not in the default scale? Use square brackets for arbitrary values like `w-[420px]` or `h-[72px]`.

---

## Mini Exercise
Create a **Centered Login Box**:
1. Wrap the page in a `min-h-screen bg-gray-100 flex items-center justify-center p-4` container.
2. Inside, create a card with `w-full max-w-sm bg-white p-6 rounded-xl shadow-md space-y-4`.
3. Add a square logo box at the top using `size-12 bg-blue-600 rounded-lg mx-auto`.
4. Add a full-width submit button (`w-full py-2.5 bg-blue-600 text-white rounded-lg`).
