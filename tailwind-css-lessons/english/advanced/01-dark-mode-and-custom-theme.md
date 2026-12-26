# Advanced 01: Dark Mode & Custom Theme

## 1. Dark Mode (`dark:`)
Prefix any utility with `dark:` to style dark mode:
```html
<div class="bg-white text-gray-900 dark:bg-gray-900 dark:text-gray-100 p-6 rounded-xl">
  <h2 class="text-xl font-bold">Adaptive Card</h2>
  <p class="text-gray-600 dark:text-gray-400">Looks great in light and dark mode!</p>
</div>
```

## 2. Custom Values (`[...]`) & `@theme`
Need an exact size or color? Use square brackets:
```html
<div class="w-[350px] bg-[#1e293b] text-white p-4">Custom size & hex color</div>
```
In Tailwind v4 (`globals.css`), define custom theme tokens:
```css
@import "tailwindcss";

@theme {
  --color-brand: #2563eb;
}
```
Now you can use `bg-brand` or `text-brand` anywhere!
