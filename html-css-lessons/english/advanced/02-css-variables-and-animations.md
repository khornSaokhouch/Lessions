# Advanced 02: CSS Variables & Animations

## In Simple Words
**CSS Variables** (Custom Properties) let you store reusable values—like your brand color or spacing—in one place, so you can update your entire site's theme by changing a single line. **CSS Transitions & Animations** bring your UI to life with smooth hover effects and motion without needing JavaScript.

---

## Step-by-Step Code Examples

### 1. Defining and Using CSS Variables (`:root`)
Define variables inside `:root` so they are available everywhere, and read them with `var(--name)`:

```css
:root {
  --primary: #2563eb;
  --primary-dark: #1d4ed8;
  --bg: #ffffff;
  --text: #0f172a;
  --radius: 8px;
}

body {
  background-color: var(--bg);
  color: var(--text);
}

.btn {
  background-color: var(--primary);
  color: white;
  border-radius: var(--radius);
  padding: 10px 20px;
}
```

### 2. Smooth Hover Effects with `transition`
A `transition` animates changes smoothly between two states (like normal and `:hover`):

```css
.btn {
  background-color: var(--primary);
  transform: translateY(0);
  /* Animate background-color and transform over 0.25 seconds */
  transition: background-color 0.25s ease, transform 0.2s ease;
}

.btn:hover {
  background-color: var(--primary-dark);
  transform: translateY(-2px); /* Slight upward lift on hover */
}
```

### 3. Multi-Step Motion with `@keyframes`
Use `@keyframes` when an animation should run automatically or loop (like a loading spinner or fade-in):

```css
@keyframes fadeSlideUp {
  from {
    opacity: 0;
    transform: translateY(16px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.hero-title {
  animation: fadeSlideUp 0.6s ease-out forwards;
}
```

---

## Quick Reference: Variables & Motion

| Feature | Syntax | Purpose |
| :--- | :--- | :--- |
| Define Variable | `--brand: #2563eb;` | Stores a reusable CSS value (inside `:root`) |
| Use Variable | `color: var(--brand);` | Reads the stored value |
| Fallback Value | `var(--brand, blue)` | Uses `blue` if `--brand` is not defined |
| `transition` | `transition: all 0.3s ease;` | Smoothly animates state changes (`:hover`, `:focus`) |
| `@keyframes` | `@keyframes spin { ... }` | Defines custom animation steps |
| `animation` | `animation: spin 1s linear infinite;` | Plays a `@keyframes` animation |

---

## Common Mistakes & Tips

> **Tip:** Put `transition` on the **base selector** (`.btn`), NOT on `.btn:hover`. If you put it only on `:hover`, the animation will snap back abruptly when the mouse leaves!

> **Tip:** For smooth 60fps animations, prefer animating `transform` and `opacity` instead of `width`, `height`, or `margin`, which force the browser to recalculate the entire layout.

> **Tip:** Respect users who get motion sickness by wrapping animations in `@media (prefers-reduced-motion: reduce) { * { animation: none; transition: none; } }`.

---

## Mini Exercise
Create an animated dark/light theme card:
1. Define `--card-bg`, `--card-text`, and `--accent` inside `:root`.
2. Create a `.card` styled with those variables and a `transition: transform 0.25s ease, box-shadow 0.25s ease`.
3. On `.card:hover`, lift the card with `transform: translateY(-6px)` and add a soft `box-shadow`.
4. Add a `@keyframes pulse` animation to a badge inside the card.
