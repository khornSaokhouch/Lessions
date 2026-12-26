# Intermediate 01: Flexbox & Grid Layouts

## 1. Flexbox (`flex`)
Great for navbars, toolbars, and centering items:
```html
<header class="flex items-center justify-between px-6 py-4 bg-white border-b">
  <span class="font-bold text-xl">MyLogo</span>
  <nav class="flex gap-4">
    <a href="#">Home</a>
    <a href="#">About</a>
  </nav>
</header>
```

## 2. CSS Grid (`grid`)
Great for card galleries:
```html
<div class="grid grid-cols-3 gap-4 p-6">
  <div class="bg-white p-4 rounded border">Card 1</div>
  <div class="bg-white p-4 rounded border">Card 2</div>
  <div class="bg-white p-4 rounded border">Card 3</div>
</div>
```

## Mini Exercise
Center a login box both vertically and horizontally using `min-h-screen flex items-center justify-center`.
