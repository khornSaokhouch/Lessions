# Advanced 02: Final Project — SaaS Landing Page

## In Simple Words
In this final project, you will combine everything you learned—**Colors, Spacing, Typography, Sizing, Flexbox, Grid, Responsive Breakpoints, Hover States, and Dark Mode**—to build a complete, modern **SaaS Landing Page**.

A great landing page has three clear sections: a sticky **Navbar**, an eye-catching **Hero Section**, and a responsive **Pricing / Feature Grid**.

---

## Step-by-Step Implementation

### 1. Sticky Navigation Bar
```html
<nav class="sticky top-0 z-40 bg-white/90 backdrop-blur border-b border-slate-200">
  <div class="max-w-6xl mx-auto px-6 py-4 flex items-center justify-between">
    <span class="text-xl font-bold text-indigo-600">CloudFlow</span>
    <div class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
      <a href="#features" class="hover:text-indigo-600 transition">Features</a>
      <a href="#pricing" class="hover:text-indigo-600 transition">Pricing</a>
      <a href="#faq" class="hover:text-indigo-600 transition">FAQ</a>
    </div>
    <button class="bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-medium px-4 py-2 rounded-lg transition">
      Get Started
    </button>
  </div>
</nav>
```

### 2. Hero Section
```html
<section class="py-20 px-6 text-center bg-gradient-to-b from-indigo-50 to-white">
  <div class="max-w-3xl mx-auto space-y-6">
    <span class="inline-block bg-indigo-100 text-indigo-700 text-xs font-semibold px-3 py-1 rounded-full">
      Now in v2.0
    </span>
    <h1 class="text-4xl md:text-6xl font-extrabold tracking-tight text-slate-900">
      Ship your projects twice as fast.
    </h1>
    <p class="text-lg text-slate-600 leading-relaxed">
      Manage tasks, collaborate with your team, and deploy with confidence—all in one workspace.
    </p>
    <div class="flex flex-col sm:flex-row justify-center gap-4 pt-2">
      <button class="bg-indigo-600 hover:bg-indigo-700 text-white px-6 py-3 rounded-xl font-semibold shadow-md transition">
        Start Free Trial
      </button>
      <button class="bg-white hover:bg-slate-50 text-slate-700 border border-slate-300 px-6 py-3 rounded-xl font-semibold transition">
        Watch Demo
      </button>
    </div>
  </div>
</section>
```

### 3. Responsive 3-Column Feature Grid
```html
<section id="features" class="max-w-6xl mx-auto px-6 py-16">
  <h2 class="text-3xl font-bold text-center text-slate-900 mb-12">Everything you need</h2>
  <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
    <div class="p-6 bg-white border border-slate-200 rounded-2xl shadow-sm hover:shadow-md transition">
      <div class="size-10 bg-indigo-100 text-indigo-600 rounded-lg flex items-center justify-center font-bold mb-4">
        ⚡
      </div>
      <h3 class="text-lg font-bold text-slate-900">Lightning Fast</h3>
      <p class="text-slate-600 text-sm mt-2 leading-relaxed">
        Instant updates and zero-lag collaboration across devices.
      </p>
    </div>

    <div class="p-6 bg-white border border-slate-200 rounded-2xl shadow-sm hover:shadow-md transition">
      <div class="size-10 bg-emerald-100 text-emerald-600 rounded-lg flex items-center justify-center font-bold mb-4">
        🔒
      </div>
      <h3 class="text-lg font-bold text-slate-900">Secure by Default</h3>
      <p class="text-slate-600 text-sm mt-2 leading-relaxed">
        End-to-end encryption keeps your team's data protected.
      </p>
    </div>

    <div class="p-6 bg-white border border-slate-200 rounded-2xl shadow-sm hover:shadow-md transition">
      <div class="size-10 bg-amber-100 text-amber-600 rounded-lg flex items-center justify-center font-bold mb-4">
        📊
      </div>
      <h3 class="text-lg font-bold text-slate-900">Smart Analytics</h3>
      <p class="text-slate-600 text-sm mt-2 leading-relaxed">
        Track progress and velocity with real-time visual reports.
      </p>
    </div>
  </div>
</section>
```

---

## Quick Reference: Landing Page Checklist

| Section | Key Utilities Used |
| :--- | :--- |
| Navbar | `sticky top-0 z-40 backdrop-blur`, `flex justify-between`, `hidden md:flex` |
| Hero | `bg-gradient-to-b`, `max-w-3xl mx-auto`, `text-4xl md:text-6xl` |
| Feature Grid | `grid grid-cols-1 md:grid-cols-3 gap-8`, `rounded-2xl shadow-sm` |

---

## Common Mistakes & Tips

> **Tip:** Wrap each section's inner content in `max-w-6xl mx-auto px-6` so backgrounds can span full-bleed edge-to-edge while text stays neatly aligned.

> **Tip:** Use `hidden md:flex` on desktop nav links so they don't crowd small mobile screens.

---

## Mini Exercise
Complete the Landing Page by adding a **Footer** and **Dark Mode** support:
1. Add a 3-column `<footer>` at the bottom with `bg-slate-900 text-slate-400 py-12 px-6`.
2. Add `dark:` classes to the Hero and Feature cards so the entire landing page looks great in Dark Mode too.
