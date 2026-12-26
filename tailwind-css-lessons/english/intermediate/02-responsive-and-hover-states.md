# Intermediate 02: Responsive Design & Hover States

## In Simple Words
Websites are viewed on phones, tablets, and wide monitors. Tailwind is **mobile-first**: unprefixed classes (like `text-sm`) apply to mobile and up, while breakpoint prefixes (`md:text-lg`, `lg:text-xl`) apply at larger screen widths.

Tailwind also makes interactive states effortless—just prefix any utility with `hover:`, `focus:`, `active:`, or `group-hover:`.

---

## Step-by-Step Examples

### 1. Mobile-First Responsive Typography & Layout
```html
<!-- Mobile: stacked column & smaller text. Tablet (md+): horizontal row & larger text -->
<div class="flex flex-col md:flex-row items-center gap-4 p-4 md:p-8">
  <img src="https://via.placeholder.com/120" alt="Course" class="w-full md:w-40 rounded-lg" />
  <div>
    <h2 class="text-xl md:text-3xl font-bold">Responsive Design</h2>
    <p class="text-sm md:text-base text-gray-600 mt-1">
      Adapts smoothly from mobile phones to desktop screens.
    </p>
  </div>
</div>
```

### 2. Interactive Button with `hover:`, `active:`, & `transition`
Adding `transition` (or `transition-all duration-200`) makes color and scale changes animate smoothly instead of snapping abruptly.

```html
<button class="bg-blue-600 text-white px-5 py-2.5 rounded-lg font-medium transition duration-200 hover:bg-blue-700 hover:shadow-md active:scale-95">
  Enroll Now
</button>
```

### 3. Parent-Child Hover with `group` and `group-hover:`
Put `group` on the parent card so hovering anywhere on the card changes a child element's style!

```html
<a href="#" class="group block p-5 bg-white border rounded-xl hover:border-blue-500 transition">
  <h3 class="font-bold text-gray-900 group-hover:text-blue-600 transition">
    Read Article →
  </h3>
  <p class="text-sm text-gray-500 mt-1">Hover anywhere on this card to highlight the title.</p>
</a>
```

---

## Quick Reference: Breakpoints & State Prefixes

| Prefix | Min Width / Trigger | Example |
| :--- | :--- | :--- |
| *(none)* | `0px` (Mobile default) | `grid-cols-1` |
| `sm:` | `640px` and up | `sm:px-6` |
| `md:` | `768px` and up (Tablets) | `md:flex-row` |
| `lg:` | `1024px` and up (Laptops) | `lg:grid-cols-3` |
| `xl:` | `1280px` and up (Desktops) | `xl:max-w-6xl` |
| `hover:` | Mouse hover | `hover:bg-blue-700` |
| `focus:` | Keyboard/input focus | `focus:ring-2` |
| `active:` | While clicking/pressing | `active:scale-95` |

---

## Common Mistakes & Tips

> **Tip:** Don't use `sm:` thinking it means "only small screens"! `sm:bg-red-500` means "`640px` and **larger**". Always design the mobile style first with *no* prefix, then override for larger screens with `md:` and `lg:`.

> **Tip:** Always pair `hover:` effects with `transition duration-200` so the UI feels smooth and responsive.

---

## Mini Exercise
Build a **Responsive Feature Card**:
1. On mobile, stack the icon and text vertically (`flex-col text-center`); on `md:` and up, align them horizontally (`md:flex-row md:text-left`).
2. Add `group` to the card and `hover:shadow-lg hover:-translate-y-1 transition` so the card lifts slightly on hover.
3. Make the card title turn blue (`group-hover:text-blue-600`) when hovering anywhere on the card.
