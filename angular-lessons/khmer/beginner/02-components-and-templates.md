# ០២ — Components និង Templates (Components & Templates)

## ពន្យល់ឱ្យងាយយល់
**Component** គឺជាប្លុកសំណង់នៃ UI ដែលអាចប្រើឡើងវិញបាន — ដូចជា Navigation Bar, Product Card ឬប្រអប់ព័ត៌មានអ្នកប្រើប្រាស់។ រាល់ Angular Component មាន ៣ ផ្នែកសំខាន់៖
1. **TypeScript Class** (ទិន្នន័យ និង Logic)
2. **HTML Template** (អ្វីដែលអ្នកប្រើប្រាស់មើលឃើញ)
3. **CSS Styles** (ការរចនាម៉ូដ ដែលប្រើសម្រាប់តែ Component នោះប៉ុណ្ណោះ)

នៅក្នុង HTML Template អ្នកភ្ជាប់ទិន្នន័យ និងសកម្មភាពតាមរយៈ **Interpolation** (`{{ }}`), **Property Binding** (`[ ]`) និង **Event Binding** (`( )`)។

---

## ឧទាហរណ៍ទី ១៖ Interpolation និង Property Binding
Interpolation (`{{ }}`) បង្ហាញអត្ថបទ ចំណែក `[property]` ភ្ជាប់តម្លៃ Dynamic ទៅកាន់ HTML Attribute ឬ DOM Property។

```typescript
// src/app/profile-card/profile-card.component.ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-profile-card',
  standalone: true,
  template: `
    <div class="card">
      <!-- Property binding: [src] និង [alt] អានតម្លៃពី TypeScript -->
      <img [src]="avatarUrl" [alt]="userName" width="80" />

      <!-- Interpolation: {{ }} បំប្លែងតម្លៃទៅជាអត្ថបទ -->
      <h2>{{ userName }}</h2>
      <p>តួនាទី៖ {{ role.toUpperCase() }}</p>

      <!-- បិទប៊ូតុងដោយស្វ័យប្រវត្តិពេល isActive ជា false -->
      <button [disabled]="!isActive">ផ្ញើសារ</button>
    </div>
  `
})
export class ProfileCardComponent {
  userName = 'សុខា តារា';
  role = 'Frontend Developer';
  avatarUrl = 'https://placehold.co/80x80';
  isActive = true;
}
```

---

## ឧទាហរណ៍ទី ២៖ Event Binding និង Methods
ប្រើវង់ក្រចក `(event)` ដើម្បីចាប់យកសកម្មភាពរបស់អ្នកប្រើប្រាស់ ដូចជា `click`, `input`, ឬ `keyup`។

```typescript
// src/app/counter/counter.component.ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-counter',
  standalone: true,
  template: `
    <div class="counter-box">
      <h3>ចំនួន Likes៖ {{ likes }}</h3>

      <!-- Event binding ហៅ Method ពេលចុច -->
      <button (click)="addLike()">+1 Like</button>
      <button (click)="resetLikes()" [disabled]="likes === 0">សម្អាត</button>

      <!-- បញ្ជូន DOM $event object ទៅកាន់ Method -->
      <input
        type="text"
        placeholder="វាយកំណត់ត្រា..."
        (input)="onType($event)"
      />
      <p>មើលជាមុន៖ {{ note }}</p>
    </div>
  `
})
export class CounterComponent {
  likes = 0;
  note = '';

  addLike(): void {
    this.likes++;
  }

  resetLikes(): void {
    this.likes = 0;
  }

  onType(event: Event): void {
    // បំប្លែង EventTarget ទៅជា HTMLInputElement ដើម្បីអាន .value
    const input = event.target as HTMLInputElement;
    this.note = input.value;
  }
}
```

---

## ឧទាហរណ៍ទី ៣៖ ការប្រើ Child Component នៅក្នុង `AppComponent`
ដើម្បីប្រើ `<app-counter>` នៅក្នុង `AppComponent` អ្នកត្រូវ Import `CounterComponent` ចូលទៅក្នុង `imports` array របស់ `AppComponent`។

```typescript
// src/app/app.component.ts
import { Component } from '@angular/core';
import { CounterComponent } from './counter/counter.component';

@Component({
  selector: 'app-root',
  standalone: true,
  // ចុះឈ្មោះ Child standalone component នៅទីនេះ
  imports: [CounterComponent],
  template: `
    <h1>ផ្ទាំងគ្រប់គ្រងរបស់ខ្ញុំ</h1>
    <app-counter />
  `
})
export class AppComponent {}
```

---

## តារាងសង្ខេបរហ័ស

| Syntax | ឈ្មោះ | ទិសដៅ | ឧទាហរណ៍ |
| :--- | :--- | :--- | :--- |
| `{{ value }}` | Interpolation | TS → HTML | `<p>{{ title }}</p>` |
| `[prop]="val"` | Property Binding | TS → HTML | `<img [src]="url" />` |
| `(event)="fn()"` | Event Binding | HTML → TS | `<button (click)="save()">` |
| `[class.active]="cond"` | Class Binding | TS → HTML | `<div [class.active]="isOn">` |
| `[style.color]="col"` | Style Binding | TS → HTML | `<p [style.color]="textColor">` |

---

## កំហុសឆ្គងទូទៅ និងគន្លឹះ

> **គន្លឹះ៖** ការភ្លេចបន្ថែម Child Component ចូលទៅក្នុង `imports: [...]` របស់ Parent នឹងធ្វើឱ្យ Angular បង្ហាញ Error ថា `<app-child>` មិនត្រូវបានស្គាល់។

> **គន្លឹះ៖** ត្រូវប្រើ `[disabled]="isLocked"` ជំនួសឱ្យ `disabled="{{ isLocked }}"`។ ព្រោះ Interpolation បំប្លែង Boolean ទៅជា String (ពាក្យ `"false"` នៅតែមានន័យថាពិតនៅក្នុង HTML Attribute)។

---

## លំហាត់អនុវត្ត
1. បង្កើត Component ឈ្មោះ `product-card` ដោយប្រើ `ng g c product-card`។
2. បន្ថែម Properties `name`, `price`, `imageUrl`, និង `inStock` (boolean) នៅក្នុង `ProductCardComponent`។
3. បង្ហាញព័ត៌មានផលិតផលដោយប្រើ `{{ }}` និង `[src]` ហើយបិទប៊ូតុង "Add to Cart" ពេល `inStock` ជា `false`។
4. បន្ថែម `(click)` handler លើប៊ូតុងដែល Log ពាក្យ `"Added <name> to cart"` និងបង្កើនអថេរ `cartCount`។
