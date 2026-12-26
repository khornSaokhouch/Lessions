# Intermediate 03: CSS Grid & Responsive Design

## In Simple Words
While Flexbox is great for 1-dimensional layouts (one row or one column), **CSS Grid** is a 2-dimensional layout system—it handles **rows and columns at the same time**, like a spreadsheet or magazine layout. Combined with **Media Queries** (`@media`), you can make your website adapt cleanly to phones, tablets, and desktops.

---

## Step-by-Step Code Examples

### 1. Creating a 3-Column Grid
Use `display: grid` and `grid-template-columns` with `fr` (fractional) units to divide available space evenly:

```css
.gallery {
  display: grid;
  /* 3 equal-width columns */
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}

.gallery-item {
  background: #e2e8f0;
  padding: 24px;
  border-radius: 8px;
  text-align: center;
}
```

### 2. Responsive Grid Without Media Queries (`auto-fit`)
This single line creates a grid that automatically fits as many `250px` columns as possible and wraps when the screen shrinks:

```css
.responsive-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
}
```

### 3. Media Queries for Mobile vs. Desktop
A **media query** applies CSS rules only when the screen width meets a condition (e.g., `max-width: 768px` for tablets and phones):

```css
/* Desktop layout: sidebar (250px) + main content */
.page-layout {
  display: grid;
  grid-template-columns: 250px 1fr;
  gap: 24px;
}

/* Mobile layout: stack into 1 column when screen is 768px or narrower */
@media (max-width: 768px) {
  .page-layout {
    grid-template-columns: 1fr;
  }
}
```

---

## Quick Reference: Grid & Responsive Tools

| Feature | Syntax | Purpose |
| :--- | :--- | :--- |
| `display: grid` | `display: grid;` | Enables CSS Grid on parent |
| `fr` unit | `1fr 2fr` | Divides remaining space proportionally |
| `repeat()` | `repeat(3, 1fr)` | Shorthand for `1fr 1fr 1fr` |
| `minmax()` | `minmax(250px, 1fr)` | Sets minimum and maximum track size |
| `grid-column` | `grid-column: span 2;` | Makes an item span across 2 columns |
| `@media` | `@media (max-width: 600px)` | Applies styles only on smaller screens |

---

## Common Mistakes & Tips

> **Tip:** Always include `<meta name="viewport" content="width=device-width, initial-scale=1.0" />` in your HTML `<head>`. Without it, mobile browsers zoom out and ignore your `@media` rules!

> **Tip:** Use **Flexbox** for components (navbars, button groups, centering) and **CSS Grid** for overall page structure and card grids. You can even use both together!

> **Tip:** Test responsive layouts using your browser's **Device Toolbar** (in Chrome/Edge DevTools, press `Cmd+Shift+M` on Mac or `Ctrl+Shift+M` on Windows).

---

## Mini Exercise
Build a responsive photo/project gallery:
1. Create a `<div class="grid">` with 6 `<div class="item">` boxes.
2. Style `.grid` with `display: grid`, `grid-template-columns: repeat(3, 1fr)`, and `gap: 16px`.
3. Add a `@media (max-width: 768px)` rule that changes `.grid` to `repeat(2, 1fr)`.
4. Add a `@media (max-width: 480px)` rule that changes `.grid` to `1fr` (single column).
5. Resize your browser to verify it switches smoothly from 3 → 2 → 1 columns!
