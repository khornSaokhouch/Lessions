# Advanced 03: Animations & Reusable Components

## In Simple Words
Small animations—like a spinning loader, a pulsing skeleton placeholder, or a button that gently lifts on hover—make an app feel alive and responsive. Tailwind includes built-in keyframe animations (`animate-spin`, `animate-pulse`, `animate-bounce`) and smooth `transition` utilities.

When you repeat the exact same long list of utility classes on 10 buttons, you can also extract a clean reusable component (in React or using `@apply` in CSS) to keep your code DRY.

---

## Step-by-Step Examples

### 1. Built-in Animations (`animate-spin`, `animate-pulse`, `animate-ping`)
```html
<!-- Loading spinner -->
<div class="flex items-center gap-3">
  <div class="size-5 border-2 border-blue-600 border-t-transparent rounded-full animate-spin"></div>
  <span class="text-sm text-gray-600">Loading data...</span>
</div>

<!-- Skeleton loading card -->
<div class="p-4 border rounded-xl max-w-sm space-y-3 animate-pulse">
  <div class="h-4 bg-slate-200 rounded w-3/4"></div>
  <div class="h-4 bg-slate-200 rounded w-1/2"></div>
</div>
```

### 2. Smooth Hover Transforms (`transition`, `duration-300`, `scale`, `translate`)
```html
<div class="p-6 bg-white border rounded-xl shadow-sm transition-all duration-300 hover:-translate-y-1 hover:shadow-lg">
  <h3 class="font-bold text-lg">Interactive Card</h3>
  <p class="text-gray-600 text-sm mt-1">Lifts up smoothly on hover.</p>
</div>
```

### 3. Reusable Component Pattern (React + Tailwind)
Instead of `@apply`, in React the cleanest way to reuse Tailwind styles is a small component:

```jsx
function Button({ variant = "primary", children, ...props }) {
  const base = "px-4 py-2 rounded-lg font-medium transition active:scale-95";
  const variants = {
    primary: "bg-blue-600 text-white hover:bg-blue-700",
    danger: "bg-red-600 text-white hover:bg-red-700",
    outline: "border border-gray-300 text-gray-700 hover:bg-gray-50",
  };

  return (
    <button className={`${base} ${variants[variant]}`} {...props}>
      {children}
    </button>
  );
}
```

---

## Quick Reference: Animations & Transitions

| Utility | Effect | Use Case |
| :--- | :--- | :--- |
| `animate-spin` | Continuous 360° rotation | Loading spinners |
| `animate-pulse` | Gentle fade in/out | Skeleton loading placeholders |
| `animate-bounce` | Up-and-down bounce | Scroll-down arrow indicator |
| `animate-ping` | Expanding radar ring | Live/online status dot |
| `transition duration-300` | Smoothly animates property changes | Hover colors, shadows, transforms |
| `hover:-translate-y-1` | Moves element up 4px on hover | Interactive cards |

---

## Common Mistakes & Tips

> **Tip:** Put `transition` on the **base** element, NOT only on `hover:`! If you write `hover:transition`, the animation only plays on mouse-enter and snaps back abruptly on mouse-leave.

> **Tip:** In React/Vue, prefer extracting a `<Button />` component over overusing `@apply` in CSS—components keep your markup, logic, and styles together cleanly.

---

## Mini Exercise
Build a **Loading & Interactive Status Demo**:
1. Create a skeleton card using `animate-pulse` with 3 gray bars of different widths (`w-3/4`, `w-full`, `w-1/2`).
2. Create an "Online" badge with a green dot that uses `animate-ping` for a live pulse effect.
3. Build a reusable `<Button variant="primary" | "danger">` component with `transition active:scale-95`.
