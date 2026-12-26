# Beginner 01: Setup & Utility Classes

## 1. What is Tailwind CSS?
Instead of writing separate `.css` files, Tailwind gives you small **utility classes** right inside HTML/JSX `className` (like `p-4`, `bg-blue-600`, `text-white`).

## 2. Quick Setup (Vite or Next.js)
In Next.js, Tailwind is included automatically!
For Vite/React:
```bash
npm install tailwindcss @tailwindcss/vite
```

## 3. Your First Styled Button
```html
<button class="bg-blue-600 text-white px-4 py-2 rounded-lg font-medium">
  Click Me
</button>
```
- `bg-blue-600`: blue background
- `text-white`: white text
- `px-4 py-2`: padding left/right `16px`, top/bottom `8px`
- `rounded-lg`: rounded corners

## Mini Exercise
Create a red "Delete" button with rounded corners and white bold text.
