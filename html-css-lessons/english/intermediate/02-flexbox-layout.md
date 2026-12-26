# Intermediate 02: Flexbox Layout

## In Simple Words
**Flexbox** (Flexible Box Layout) is a 1-dimensional CSS layout system that makes it easy to arrange items in a **row** or a **column**. Before Flexbox, centering things vertically or spacing navigation links evenly was frustrating. With `display: flex`, the parent container controls how its children align, stretch, and wrap.

---

## Step-by-Step Code Examples

### 1. Creating a Navigation Bar
Put `display: flex` on the parent container (`<nav>`), and its direct children automatically line up in a row:

```html
<nav class="navbar">
  <div class="logo">MySite</div>
  <ul class="nav-links">
    <li><a href="#">Home</a></li>
    <li><a href="#">Lessons</a></li>
    <li><a href="#">Contact</a></li>
  </ul>
</nav>
```

```css
.navbar {
  display: flex;
  justify-content: space-between; /* Pushes logo left, links right */
  align-items: center;            /* Centers items vertically */
  padding: 16px 24px;
  background-color: #1e293b;
  color: white;
}

.nav-links {
  display: flex;
  list-style: none;
  gap: 20px; /* Clean spacing between links */
  margin: 0;
  padding: 0;
}
```

### 2. Perfect Centering (Horizontal & Vertical)
Centering a card or spinner in the middle of the screen takes only 3 lines of Flexbox:

```css
.center-screen {
  display: flex;
  justify-content: center; /* Horizontal center */
  align-items: center;     /* Vertical center */
  min-height: 100vh;       /* Full viewport height */
}
```

### 3. Responsive Wrapping Cards
Use `flex-wrap: wrap` so cards automatically drop to the next line on smaller screens, and `flex: 1 1 250px` so they grow/shrink smoothly:

```css
.card-row {
  display: flex;
  flex-wrap: wrap; /* Allows items to wrap to new lines */
  gap: 16px;
}

.card {
  flex: 1 1 250px; /* Grow, shrink, minimum base width of 250px */
  padding: 20px;
  background: #f1f5f9;
  border-radius: 8px;
}
```

---

## Quick Reference: Flexbox Properties

| Property (on Parent) | Common Values | Effect |
| :--- | :--- | :--- |
| `display` | `flex` | Turns element into a flex container |
| `flex-direction` | `row` (default), `column` | Sets main axis (horizontal vs vertical) |
| `justify-content` | `flex-start`, `center`, `space-between`, `space-around` | Aligns items along the **main axis** |
| `align-items` | `stretch`, `center`, `flex-start`, `flex-end` | Aligns items along the **cross axis** |
| `flex-wrap` | `nowrap` (default), `wrap` | Allows items to wrap onto multiple lines |
| `gap` | `16px`, `1rem` | Adds space between flex items |

---

## Common Mistakes & Tips

> **Tip:** `display: flex` only affects **direct children** of the container. Grandchildren are not flex items unless their parent also has `display: flex`.

> **Tip:** When you switch `flex-direction: column`, `justify-content` and `align-items` swap directions! `justify-content` now controls vertical alignment, and `align-items` controls horizontal alignment.

> **Tip:** Use `gap` instead of `margin` on flex items—it only adds space *between* items, never on the outer edges.

---

## Mini Exercise
Build a 3-card pricing section using Flexbox:
1. Create a `<div class="pricing">` containing 3 `<div class="plan">` elements (Basic, Pro, Team).
2. Set `.pricing` to `display: flex`, `flex-wrap: wrap`, `gap: 20px`, and `justify-content: center`.
3. Give each `.plan` `flex: 1 1 220px`, `padding: 24px`, and a light border.
4. Resize your browser window to watch the cards wrap into a column on narrow screens!
