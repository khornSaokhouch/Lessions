# ០១ — Inputs, Outputs និង Components (Inputs, Outputs & Components)

## ពន្យល់ឱ្យងាយយល់
នៅពេលកម្មវិធីរបស់អ្នកកាន់តែធំ អ្នកត្រូវបំបែកទំព័រធំៗទៅជា Parent និង Child Components តូចៗ។ ដើម្បីឱ្យពួកវាទំនាក់ទំនងគ្នាបាន៖
- **Parent → Child**: ប្រើ `input()` (ឬ `@Input()`) ដើម្បីបញ្ជូនទិន្នន័យ *ចុះក្រោម* ទៅកាន់ Child Component។
- **Child → Parent**: ប្រើ `output()` (ឬ `@Output()`) ដើម្បីផ្ញើ Event *ឡើងលើ* ពេលមានអ្វីមួយកើតឡើង (ដូចជាការចុចប៊ូតុងលុប)។

សូមស្រមៃដូចជា **ទូរទស្សន៍ និងតេឡេបញ្ជា**៖ ទូរទស្សន៍ទទួលសញ្ញាប៉ុស្តិ៍ (`input`) ហើយតេឡេផ្ញើសកម្មភាពចុចប៊ូតុង (`output`)។

---

## ឧទាហរណ៍ទី ១៖ ការបញ្ជូនទិន្នន័យចុះក្រោមដោយ `input()`
Angular សម័យថ្មីផ្តល់នូវអនុគមន៍ `input()` (Signal-based input) ដែលស្អាត និងមានសុវត្ថិភាព Type។

```typescript
// src/app/user-badge/user-badge.component.ts
import { Component, input } from '@angular/core';

@Component({
  selector: 'app-user-badge',
  standalone: true,
  template: `
    <div class="badge">
      <!-- Signal inputs ត្រូវបានអានដោយហៅវាដូច Function: name() -->
      <strong>{{ name() }}</strong>
      <span> — {{ role() }}</span>
    </div>
  `
})
export class UserBadgeComponent {
  // Input ដែលចាំបាច់៖ Parent ត្រូវតែបញ្ជូន [name]="..."
  name = input.required<string>();
  // Input ជម្រើស ដែលមានតម្លៃលំនាំដើម
  role = input<string>('សមាជិក');
}
```

---

## ឧទាហរណ៍ទី ២៖ ការផ្ញើ Event ឡើងលើដោយ `output()`
ពេល Child ត្រូវជូនដំណឹងទៅ Parent សូមប្រកាស `output<T>()` ហើយហៅ `.emit(value)`។

```typescript
// src/app/item-row/item-row.component.ts
import { Component, input, output } from '@angular/core';

@Component({
  selector: 'app-item-row',
  standalone: true,
  template: `
    <div class="row">
      <span>{{ title() }}</span>
      <button (click)="onDelete()">លុបចេញ</button>
    </div>
  `
})
export class ItemRowComponent {
  id = input.required<number>();
  title = input.required<string>();

  // បញ្ចេញ ID របស់ធាតុទៅកាន់ Parent component
  deleted = output<number>();

  onDelete(): void {
    this.deleted.emit(this.id());
  }
}
```

---

## ឧទាហរណ៍ទី ៣៖ ការភ្ជាប់ Parent និង Child ចូលគ្នា
Parent បញ្ជូន `[id]` និង `[title]` ចុះក្រោម ហើយចាំស្តាប់ `(deleted)` ដោយប្រើ `$event`។

```typescript
// src/app/app.component.ts
import { Component } from '@angular/core';
import { ItemRowComponent } from './item-row/item-row.component';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [ItemRowComponent],
  template: `
    <h2>បញ្ជីទិញទំនិញ</h2>
    @for (item of items; track item.id) {
      <app-item-row
        [id]="item.id"
        [title]="item.title"
        (deleted)="handleDelete($event)"
      />
    }
  `
})
export class AppComponent {
  items = [
    { id: 1, title: 'គ្រាប់កាហ្វេ' },
    { id: 2, title: 'តែបៃតង' }
  ];

  handleDelete(removedId: number): void {
    this.items = this.items.filter((i) => i.id !== removedId);
  }
}
```

---

## តារាងសង្ខេបរហ័ស

| មុខងារ | Syntax | ទិសដៅ | កំណត់ចំណាំ |
| :--- | :--- | :--- | :--- |
| Optional Input | `role = input('User')` | Parent → Child | អានជា `role()` ក្នុង Template/TS |
| Required Input | `id = input.required<number>()` | Parent → Child | មាន Error បើមិនបញ្ជូនតម្លៃឱ្យ |
| Output Event | `saved = output<string>()` | Child → Parent | ហៅ `this.saved.emit('ok')` |
| ស្តាប់ក្នុង Parent | `(saved)="onSave($event)"` | Child → Parent | `$event` ផ្ទុកតម្លៃដែលបាន Emit |

---

## កំហុសឆ្គងទូទៅ និងគន្លឹះ

> **គន្លឹះ៖** ជាមួយ `input()` សូមកុំភ្លេចហៅវាជាមួយវង់ក្រចក `title()` នៅក្នុង Template និង TypeScript ព្រោះវាជា Signal។ បើគ្មាន `()` អ្នកនឹងឃើញ `[Function]` ជំនួសឱ្យតម្លៃពិត!

> **គន្លឹះ៖** រក្សា Child Components ឱ្យសាមញ្ញតាមដែលអាចធ្វើបាន៖ ឱ្យវាទទួលទិន្នន័យតាម `input()` និងរាយការណ៍សកម្មភាពតាម `output()` ចំណែក Parent ជាអ្នកគ្រប់គ្រងបញ្ជី ឬការហៅ API។

---

## លំហាត់អនុវត្ត
1. បង្កើត `StarRatingComponent` ដែលទទួល `rating = input<number>(0)` និងបញ្ចេញ `ratingChange = output<number>()`។
2. បង្ហាញប៊ូតុងផ្កាយ ៥ (ពី `1` ដល់ `5`) ដោយប្រើ `@for`។
3. ពេលចុចលើផ្កាយទី `n` ត្រូវហៅ `this.ratingChange.emit(n)`។
4. ប្រើ `<app-star-rating>` នៅក្នុង `AppComponent` រក្សាទុក `currentRating = 3` ហើយកែប្រែ `currentRating` ពេល `(ratingChange)` ដំណើរការ។
