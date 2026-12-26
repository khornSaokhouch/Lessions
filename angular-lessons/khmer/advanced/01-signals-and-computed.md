# ០១ — Signals និង Computed (Signals & Computed)

## ពន្យល់ឱ្យងាយយល់
**Signal** គឺជាប្រអប់ Reactive ជុំវិញតម្លៃមួយដែលជូនដំណឹងទៅ Angular រាល់ពេលតម្លៃនោះផ្លាស់ប្តូរ។ ជំនួសឱ្យការដែល Angular ត្រូវពិនិត្យ Component Tree ទាំងមូលរាល់ពេលចុចម្តងៗ Signals អនុញ្ញាតឱ្យ Angular កែប្រែ **តែផ្នែក UI ណាដែលពឹងផ្អែកលើទិន្នន័យដែលបានប្តូរប៉ុណ្ណោះ**។

- `signal(initialValue)` បង្កើត Signal ដែលអាចកែប្រែបាន។
- `computed(() => ...)` បង្កើតតម្លៃ Read-only ដែលគណនាដោយស្វ័យប្រវត្តិពី Signals ផ្សេងទៀត។
- `effect(() => ...)` ដំណើរការ Side Effects (ដូចជាការរក្សាទុកក្នុង `localStorage`) ពេល Signals ខាងក្នុងវាផ្លាស់ប្តូរ។

---

## ឧទាហរណ៍ទី ១៖ Writable Signals (`set` និង `update`)
អានតម្លៃ Signal ដោយហៅវាដូច Function `count()`។ កែប្រែវាដោយប្រើ `.set()` ឬ `.update()`។

```typescript
// src/app/signal-counter/signal-counter.component.ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-signal-counter',
  standalone: true,
  template: `
    <h2>ចំនួនរាប់៖ {{ count() }}</h2>
    <button (click)="increment()">+1</button>
    <button (click)="reset()">កំណត់ឡើងវិញ</button>
  `
})
export class SignalCounterComponent {
  // បង្កើត Writable signal ដោយមានតម្លៃដំបូង 0
  count = signal(0);

  increment(): void {
    // update() ទទួលតម្លៃបច្ចុប្បន្ន ហើយត្រឡប់តម្លៃថ្មី
    this.count.update((current) => current + 1);
  }

  reset(): void {
    // set() ជំនួសតម្លៃដោយផ្ទាល់
    this.count.set(0);
  }
}
```

---

## ឧទាហរណ៍ទី ២៖ Derived State ជាមួយ `computed()`
`computed()` គណនាឡើងវិញដោយស្វ័យប្រវត្តិតែពេល Signals នៅខាងក្នុងវាផ្លាស់ប្តូរប៉ុណ្ណោះ ហើយវាក៏ Cache លទ្ធផលទុកផងដែរ។

```typescript
// src/app/price-calc/price-calc.component.ts
import { Component, computed, signal } from '@angular/core';

@Component({
  selector: 'app-price-calc',
  standalone: true,
  template: `
    <p>តម្លៃឯកតា៖ \${{ price() }}</p>
    <p>បរិមាណ៖ {{ quantity() }}</p>
    <p><strong>សរុប៖ \${{ total() }}</strong></p>

    <button (click)="addOne()">បន្ថែមទំនិញ</button>
  `
})
export class PriceCalcComponent {
  price = signal(12);
  quantity = signal(1);

  // កែប្រែដោយស្វ័យប្រវត្តិពេល price() ឬ quantity() ផ្លាស់ប្តូរ
  total = computed(() => this.price() * this.quantity());

  addOne(): void {
    this.quantity.update((q) => q + 1);
  }
}
```

---

## ឧទាហរណ៍ទី ៣៖ ការដំណើរការ Side Effects ជាមួយ `effect()`
ប្រើ `effect()` ដោយប្រុងប្រយ័ត្នសម្រាប់ Side Effects ដូចជាការ Log ឬរក្សាទុកក្នុង `localStorage`។

```typescript
// src/app/theme-switcher/theme-switcher.component.ts
import { Component, effect, signal } from '@angular/core';

@Component({
  selector: 'app-theme-switcher',
  standalone: true,
  template: `
    <p>Theme បច្ចុប្បន្ន៖ {{ theme() }}</p>
    <button (click)="toggleTheme()">ប្តូរ Theme</button>
  `
})
export class ThemeSwitcherComponent {
  theme = signal<'light' | 'dark'>('light');

  constructor() {
    // ដំណើរការដំបូង និងរាល់ពេល theme() ផ្លាស់ប្តូរ
    effect(() => {
      localStorage.setItem('app-theme', this.theme());
      console.log('បានរក្សាទុក theme៖', this.theme());
    });
  }

  toggleTheme(): void {
    this.theme.update((t) => (t === 'light' ? 'dark' : 'light'));
  }
}
```

---

## តារាងសង្ខេបរហ័ស

| API | មុខងារ | អាចកែប្រែបាន? |
| :--- | :--- | :--- |
| `signal(val)` | រក្សាទុក Reactive state | បាទ/ចាស (`.set()`, `.update()`) |
| `mySignal()` | អានតម្លៃបច្ចុប្បន្ន និង Subscribe | ប្រតិបត្តិការអាន |
| `computed(() => ...)` | គណនាតម្លៃពី Signals ផ្សេង | ទេ (Read-only, មាន Cache) |
| `effect(() => ...)` | ដំណើរការ Side effects ពេលប្តូរ | N/A |

---

## កំហុសឆ្គងទូទៅ និងគន្លឹះ

> **គន្លឹះ៖** កុំកែប្រែ Array ឬ Object នៅក្នុង Signal ដោយផ្ទាល់ (ដូចជា `items().push(x)`)។ ផ្ទុយទៅវិញ ត្រូវត្រឡប់ Array ថ្មី៖ `this.items.update(list => [...list, x])`។

> **គន្លឹះ៖** បង្កើត `effect()` នៅក្នុង `constructor()` របស់ Component (ឬ Injection context) កុំបង្កើតវានៅក្នុង Click handlers។

---

## លំហាត់អនុវត្ត
1. បង្កើត `CartSignalsComponent` ដែលមាន `items = signal<{ name: string; price: number }[]>([])`។
2. បន្ថែម `totalPrice = computed(...)` ដែលបូកតម្លៃទំនិញទាំងអស់ និង `itemCount = computed(() => this.items().length)`។
3. បន្ថែមប៊ូតុងសម្រាប់បន្ថែម `"Coffee ($3)"` ឬ `"Sandwich ($6)"` ដោយប្រើ `.update(list => [...list, newItem])`។
4. បន្ថែម `effect()` ដែល Log ពាក្យ `"Cart updated: X items"` រាល់ពេល `itemCount()` ផ្លាស់ប្តូរ។
