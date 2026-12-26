# Intermediate 02: Responsive Design & Hover States

## 1. Mobile-First Breakpoints
- Default: mobile
- `sm:` (640px+), `md:` (768px+), `lg:` (1024px+), `xl:` (1280px+)

```html
<!-- 1 column on mobile, 2 on tablet, 3 on desktop -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
  <div>Item 1</div>
  <div>Item 2</div>
  <div>Item 3</div>
</div>
```

## 2. Interactive States (`hover:`, `focus:`, `active:`)
```html
<button class="bg-blue-600 hover:bg-blue-700 active:scale-95 transition text-white px-4 py-2 rounded">
  Save
</button>
```

## Mini Exercise
Make an input field that shows a blue ring when focused using `focus:outline-none focus:ring-2 focus:ring-blue-500`.
