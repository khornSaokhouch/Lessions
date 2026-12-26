# Tailwind CSS Homework Answers

Complete HTML/CSS solutions and brief explanations for all 10 problems in [HOMEWORK.md](./HOMEWORK.md).

---

## Beginner

### Answer 1: Setup & Utility Classes
```html
<button class="bg-blue-600 text-white px-5 py-2.5 font-medium rounded-lg">
  Get Started
</button>
```
**Explanation:** Each utility class controls a single CSS property: `bg-blue-600` (background), `text-white` (text color), `px-5`/`py-2.5` (padding), `font-medium` (weight 500), and `rounded-lg` (border radius).

---

### Answer 2: Colors, Spacing & Typography
```html
<div class="bg-emerald-50 text-emerald-900 p-5 rounded-xl">
  <h2 class="text-lg font-bold">New Course Available</h2>
  <p class="mt-1 text-sm text-emerald-700 leading-relaxed">
    Learn Tailwind CSS v4 from scratch with 10 hands-on lessons.
  </p>
</div>
```
**Explanation:** Pairing light background shades (`-50`) with dark text shades (`-900` / `-700`) gives strong contrast, while `mt-1` and `leading-relaxed` improve readability.

---

### Answer 3: Borders, Shadows & Rounded Corners
```html
<div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-md flex items-center gap-4 max-w-sm">
  <div class="size-12 rounded-full bg-indigo-100 text-indigo-700 font-bold flex items-center justify-center">
    AK
  </div>
  <div>
    <h3 class="font-bold text-slate-900">Sokha</h3>
    <p class="text-sm text-slate-500">Frontend Developer</p>
  </div>
</div>
```
**Explanation:** `border border-slate-200` and `shadow-md` separate the card from the page background, and `rounded-full` with equal `size-12` creates a perfect circle.

---

### Answer 4: Sizing — Width & Height
```html
<div class="max-w-4xl mx-auto p-4">
  <div class="flex gap-4">
    <aside class="w-1/3 bg-slate-100 p-4 rounded-lg min-h-48">
      Sidebar
    </aside>
    <main class="w-2/3 bg-white border border-slate-200 p-4 rounded-lg min-h-48">
      Main Content
    </main>
  </div>
</div>
```
**Explanation:** `max-w-4xl mx-auto` caps width and centers the container horizontally. Fractional widths `w-1/3` and `w-2/3` split the flex row into 33% and 67%.

---

## Intermediate

### Answer 5: Flexbox & Grid
```html
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
  <div class="bg-white p-6 rounded-xl border border-slate-200 shadow-sm">
    <h3 class="font-bold text-lg">Fast</h3>
    <p class="text-sm text-slate-600 mt-1">Build interfaces rapidly with utility classes.</p>
  </div>
  <div class="bg-white p-6 rounded-xl border border-slate-200 shadow-sm">
    <h3 class="font-bold text-lg">Responsive</h3>
    <p class="text-sm text-slate-600 mt-1">Mobile-first breakpoints out of the box.</p>
  </div>
  <div class="bg-white p-6 rounded-xl border border-slate-200 shadow-sm">
    <h3 class="font-bold text-lg">Modern</h3>
    <p class="text-sm text-slate-600 mt-1">Clean CSS variables and zero unused styles.</p>
  </div>
</div>
```
**Explanation:** `grid-cols-1` sets the mobile default, then `md:grid-cols-2` and `lg:grid-cols-3` scale up columns at larger viewports.

---

### Answer 6: Responsive Design & Hover States
```html
<div class="flex flex-col md:flex-row items-start md:items-center justify-between gap-4 p-5 bg-white border border-slate-200 rounded-xl transition duration-200 hover:shadow-lg hover:border-blue-400">
  <div>
    <h3 class="font-bold text-lg">Mechanical Keyboard</h3>
    <p class="text-sm text-slate-500">Compact 75% wireless layout</p>
  </div>
  <button class="bg-blue-600 text-white px-4 py-2 rounded-lg transition hover:bg-blue-700 active:scale-95">
    Add to Cart
  </button>
</div>
```
**Explanation:** `flex-col md:flex-row` switches stacking direction at the `md` breakpoint. `transition` ensures `hover:` and `active:scale-95` animate smoothly.

---

### Answer 7: Positioning & `z-index`
```html
<div class="relative bg-white border-2 border-indigo-600 rounded-2xl p-6 max-w-xs mt-4">
  <span class="absolute -top-3 right-4 bg-indigo-600 text-white text-xs font-bold px-3 py-1 rounded-full z-10">
    POPULAR
  </span>
  <h3 class="text-xl font-bold text-slate-900">Pro Plan</h3>
  <p class="text-3xl font-extrabold text-indigo-600 mt-2">$19<span class="text-sm font-normal text-slate-500">/mo</span></p>
  <ul class="mt-4 space-y-2 text-sm text-slate-600">
    <li>Unlimited projects</li>
    <li>Priority support</li>
  </ul>
</div>
```
**Explanation:** `relative` on the card establishes the positioning anchor so `absolute -top-3 right-4` pins the badge right on the top-right edge, with `z-10` keeping it layered on top.

---

## Advanced

### Answer 8: Dark Mode & Custom Theme
```css
/* src/index.css */
@import "tailwindcss";

@theme {
  --color-brand: #4f46e5;
}
```

```html
<div class="bg-white dark:bg-slate-900 text-slate-900 dark:text-slate-100 border border-slate-200 dark:border-slate-700 p-6 rounded-xl max-w-md">
  <h2 class="text-xl font-bold">Theme Ready</h2>
  <p class="text-slate-600 dark:text-slate-400 mt-1">
    Supports both light and dark themes with a custom brand color.
  </p>
  <button class="mt-4 bg-brand text-white px-4 py-2 rounded-lg font-medium">
    Continue
  </button>
</div>
```
**Explanation:** Tailwind v4's `@theme` block automatically generates utility classes like `bg-brand` from `--color-brand`, while `dark:` variants adapt surface, border, and text colors.

---

### Answer 9: Final Project — SaaS Landing Page Section
```html
<nav class="sticky top-0 z-40 bg-white/90 backdrop-blur border-b border-slate-200">
  <div class="max-w-6xl mx-auto px-6 py-4 flex items-center justify-between">
    <span class="text-xl font-bold text-indigo-600">CloudFlow</span>
    <div class="hidden md:flex items-center gap-6 text-sm font-medium text-slate-600">
      <a href="#features" class="hover:text-indigo-600 transition">Features</a>
      <a href="#pricing" class="hover:text-indigo-600 transition">Pricing</a>
      <a href="#faq" class="hover:text-indigo-600 transition">FAQ</a>
    </div>
    <button class="bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-medium px-4 py-2 rounded-lg transition">
      Get Started
    </button>
  </div>
</nav>

<section class="max-w-4xl mx-auto text-center py-20 px-6">
  <h1 class="text-4xl md:text-5xl font-extrabold text-slate-900 tracking-tight">
    Ship Modern Apps Faster
  </h1>
  <p class="mt-4 text-lg text-slate-600 max-w-2xl mx-auto">
    Everything your team needs to build, deploy, and monitor cloud workflows in minutes.
  </p>
  <div class="mt-8 flex flex-wrap justify-center gap-4">
    <button class="bg-indigo-600 hover:bg-indigo-700 text-white font-medium px-6 py-3 rounded-lg transition">
      Start Free
    </button>
    <button class="border border-slate-300 hover:bg-slate-50 text-slate-700 font-medium px-6 py-3 rounded-lg transition">
      Live Demo
    </button>
  </div>
</section>
```
**Explanation:** Combining `sticky top-0 z-40` with `bg-white/90 backdrop-blur` creates a modern translucent header, and the hero uses responsive typography (`text-4xl md:text-5xl`) and centered flex buttons.

---

### Answer 10: Animations & Reusable Components
```html
<!-- 1. Loading Spinner -->
<div class="flex items-center gap-3">
  <div class="size-6 border-2 border-blue-600 border-t-transparent rounded-full animate-spin"></div>
  <span class="text-sm text-slate-600">Loading...</span>
</div>

<!-- 2. Skeleton Card -->
<div class="p-4 border border-slate-200 rounded-xl max-w-sm space-y-3 animate-pulse mt-4">
  <div class="h-4 bg-slate-200 rounded w-3/4"></div>
  <div class="h-4 bg-slate-200 rounded w-1/2"></div>
</div>

<!-- 3. Lifting Hover Card -->
<div class="p-6 bg-white border border-slate-200 rounded-xl shadow-sm transition-all duration-300 hover:-translate-y-1 hover:shadow-lg max-w-sm mt-4">
  <h3 class="font-bold text-lg">Interactive Card</h3>
  <p class="text-sm text-slate-600 mt-1">Hover to see the smooth lift effect.</p>
</div>
```
**Explanation:** `border-t-transparent` leaves one quarter of the border open so `animate-spin` looks like a spinner. `animate-pulse` fades opacity gently, and `hover:-translate-y-1` shifts the card up smoothly over `300ms`.
