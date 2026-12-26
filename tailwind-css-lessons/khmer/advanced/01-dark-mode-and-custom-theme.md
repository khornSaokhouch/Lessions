# កម្រិតខ្ពស់ ០១: Dark Mode & Custom Theme

## 1. Dark Mode (`dark:`)
ដាក់ `dark:` ពីមុខ class ណាមួយសម្រាប់ Dark mode៖
```html
<div class="bg-white text-gray-900 dark:bg-gray-900 dark:text-gray-100 p-6 rounded-xl">
  <h2 class="text-xl font-bold">Adaptive Card</h2>
  <p class="text-gray-600 dark:text-gray-400">ស្អាតទាំង Light និង Dark mode!</p>
</div>
```

## 2. តម្លៃផ្ទាល់ខ្លួន (`[...]`) និង `@theme`
```html
<div class="w-[350px] bg-[#1e293b] text-white p-4">ទំហំ និងពណ៌ផ្ទាល់ខ្លួន</div>
```
ក្នុង Tailwind v4 (`globals.css`)៖
```css
@import "tailwindcss";

@theme {
  --color-brand: #2563eb;
}
```
ឥឡូវអ្នកអាចប្រើ `bg-brand` ឬ `text-brand` បានគ្រប់ទីកន្លែង!
