# Beginner 03: Borders, Shadows & Rounded Corners

## In Simple Words
Flat rectangles on a white background can look boring or hard to tell apart. **Borders**, **Rounded Corners**, and **Shadows** give your UI depth and structure—making cards, buttons, inputs, and avatars look polished and clickable.

In Tailwind, `border` draws a 1px line, `rounded-*` softens corners, and `shadow-*` lifts an element off the page.

---

## Step-by-Step Examples

### 1. A Polished Profile Card
```html
<div class="max-w-sm bg-white border border-gray-200 rounded-xl shadow-md p-6">
  <div class="flex items-center space-x-4">
    <!-- rounded-full turns a square image into a perfect circle -->
    <img
      src="https://via.placeholder.com/64"
      alt="Avatar"
      class="w-16 h-16 rounded-full border-2 border-blue-500"
    />
    <div>
      <h3 class="text-lg font-bold text-gray-900">Sophea Chan</h3>
      <p class="text-sm text-gray-500">UI/UX Designer</p>
    </div>
  </div>
</div>
```

### 2. Dividing Sections with `border-t` and `divide-y`
You don't have to border all 4 sides—use `border-t`, `border-b`, `border-l`, or `border-r`, or use `divide-y` on a list to put a line *between* items.

```html
<ul class="bg-white border border-gray-200 rounded-lg divide-y divide-gray-200">
  <li class="p-3">Account Settings</li>
  <li class="p-3">Notifications</li>
  <li class="p-3">Privacy & Security</li>
</ul>
```

### 3. Focus Ring for Inputs (`ring-*`)
Rings create an outer outline (great for form inputs or selected cards) without shifting layout size.

```html
<input
  type="text"
  placeholder="Search..."
  class="border border-gray-300 rounded-lg px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-500"
/>
```

---

## Quick Reference: Borders, Shadows & Radius

| Category | Utility | Effect |
| :--- | :--- | :--- |
| Border Width | `border`, `border-2`, `border-b` | `1px` all sides, `2px` all sides, `1px` bottom only |
| Border Color | `border-gray-200`, `border-red-500` | Sets border color |
| Border Radius | `rounded-md`, `rounded-xl`, `rounded-full` | `6px`, `12px`, `9999px` (circle/pill) |
| Box Shadow | `shadow-sm`, `shadow-md`, `shadow-lg` | Subtle to deep drop shadow |
| Dividers | `divide-y divide-gray-200` | Adds horizontal border between child items |

---

## Common Mistakes & Tips

> **Tip:** Writing `border-gray-300` alone without `border` will NOT show a border! You must include `border` (or `border-2`) to set the width.

> **Tip:** To make a perfect circle with `rounded-full`, the element must have equal width and height (e.g., `w-12 h-12 rounded-full`). If it's a wide button, `rounded-full` makes a pill shape instead.

> **Tip:** Prefer subtle borders (`border-gray-200`) combined with soft shadows (`shadow-sm` or `shadow-md`) for a clean, modern look.

---

## Mini Exercise
Create a **Notification Card**:
1. Make a `div` with `bg-white border border-slate-200 rounded-2xl shadow-lg p-5 max-w-sm`.
2. Add a left accent border (`border-l-4 border-l-blue-600`) or a circular badge (`w-10 h-10 rounded-full bg-blue-100`).
3. Add a list of 3 items inside using `divide-y divide-slate-100`.
