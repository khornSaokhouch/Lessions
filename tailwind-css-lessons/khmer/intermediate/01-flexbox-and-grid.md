# កម្រិតមធ្យម ០១: Flexbox & Grid Layouts

## 1. Flexbox (`flex`)
ល្អសម្រាប់ Navbar និងការតម្រៀបធាតុ៖
```html
<header class="flex items-center justify-between px-6 py-4 bg-white border-b">
  <span class="font-bold text-xl">MyLogo</span>
  <nav class="flex gap-4">
    <a href="#">ទំព័រដើម</a>
    <a href="#">អំពីខ្ញុំ</a>
  </nav>
</header>
```

## 2. CSS Grid (`grid`)
ល្អសម្រាប់តារាង Cards៖
```html
<div class="grid grid-cols-3 gap-4 p-6">
  <div class="bg-white p-4 rounded border">Card 1</div>
  <div class="bg-white p-4 rounded border">Card 2</div>
  <div class="bg-white p-4 rounded border">Card 3</div>
</div>
```

## លំហាត់អនុវត្ត
ដាក់ប្រអប់ Login ឱ្យនៅចំកណ្តាលអេក្រង់ដោយប្រើ `min-h-screen flex items-center justify-center`។
