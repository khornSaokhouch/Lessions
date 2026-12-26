# Intermediate 01: Flexbox & Grid

## In Simple Words
When you want elements to sit side by side, center perfectly, or form a multi-column card gallery, you need **Flexbox** or **CSS Grid**:
- **Flexbox (`flex`)** is for **1-dimensional** layouts—aligning items in a single row (like a navbar) or a single column.
- **Grid (`grid`)** is for **2-dimensional** layouts—rows and columns at the same time (like a product gallery or dashboard).

---

## Step-by-Step Examples

### 1. Navbar with Flexbox (`flex`, `justify-between`, `items-center`)
```html
<nav class="flex items-center justify-between bg-white border-b px-6 py-4">
  <span class="text-xl font-bold text-blue-600">MyBrand</span>
  <div class="flex items-center gap-6 text-sm font-medium text-gray-700">
    <a href="#">Home</a>
    <a href="#">Courses</a>
    <button class="bg-blue-600 text-white px-4 py-2 rounded-lg">Sign In</button>
  </div>
</nav>
```

### 2. Responsive Card Grid (`grid`, `grid-cols-*`, `gap-*`)
```html
<!-- 1 column on mobile, 2 on tablet (md), 3 on desktop (lg) -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 p-6">
  <div class="bg-white p-5 rounded-xl border shadow-sm">Card 1</div>
  <div class="bg-white p-5 rounded-xl border shadow-sm">Card 2</div>
  <div class="bg-white p-5 rounded-xl border shadow-sm">Card 3</div>
</div>
```

### 3. Spanning Columns in Grid (`col-span-*`)
```html
<div class="grid grid-cols-3 gap-4">
  <div class="col-span-2 bg-blue-100 p-4 rounded-lg">Wide Main Area (2 cols)</div>
  <div class="col-span-1 bg-slate-100 p-4 rounded-lg">Sidebar (1 col)</div>
</div>
```

---

## Quick Reference: Flexbox & Grid

| System | Utility | Behavior |
| :--- | :--- | :--- |
| Flexbox | `flex`, `flex-col`, `flex-wrap` | Enable flex row, vertical column, or wrap lines |
| Flex Alignment | `justify-between`, `justify-center` | Horizontal alignment along main axis |
| Flex Cross-Axis | `items-center`, `items-start` | Vertical alignment (in a row) |
| Grid | `grid grid-cols-3` | 3 equal-width columns |
| Grid Span | `col-span-2` | Item stretches across 2 columns |
| Spacing | `gap-4`, `gap-x-6 gap-y-4` | Space between flex or grid items |

---

## Common Mistakes & Tips

> **Tip:** `justify-center` and `items-center` only work if the parent has `flex` or `grid`! Don't forget to add `flex` first.

> **Tip:** Use `gap-4` instead of margins on child items inside `flex` or `grid`—`gap` only adds space *between* items, never on the outer edges.

> **Tip:** When using `flex-col`, `justify-center` controls **vertical** alignment and `items-center` controls **horizontal** alignment (the axes swap!).

---

## Mini Exercise
Build a **Dashboard Layout**:
1. Create a top navbar using `flex items-center justify-between` with a logo on the left and a user avatar + name on the right.
2. Below the navbar, create a 3-column stats row (`grid grid-cols-1 md:grid-cols-3 gap-4`) showing 3 metric cards (e.g., Users, Revenue, Orders).
3. Below the stats, create a 2-part layout (`grid grid-cols-1 lg:grid-cols-3 gap-6`) where the main chart takes `lg:col-span-2` and recent activity takes `lg:col-span-1`.
