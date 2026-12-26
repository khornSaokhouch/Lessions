# កម្រិតមធ្យម ០២: Responsive Design & Hover States

## 1. Mobile-First Breakpoints
- លំនាំដើម: ទូរស័ព្ទ
- `sm:` (640px+), `md:` (768px+), `lg:` (1024px+), `xl:` (1280px+)

```html
<!-- 1 ជួរលើទូរស័ព្ទ, 2 លើ Tablet, 3 លើកុំព្យូទ័រ -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
  <div>Item 1</div>
  <div>Item 2</div>
  <div>Item 3</div>
</div>
```

## 2. Interactive States (`hover:`, `focus:`, `active:`)
```html
<button class="bg-blue-600 hover:bg-blue-700 active:scale-95 transition text-white px-4 py-2 rounded">
  រក្សាទុក
</button>
```

## លំហាត់អនុវត្ត
បង្កើតប្រអប់ Input ដែលមានស៊ុមពណ៌ខៀវពេលចុចលើវាដោយប្រើ `focus:outline-none focus:ring-2 focus:ring-blue-500`។
