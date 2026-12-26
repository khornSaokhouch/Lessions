# ០២ — Services និង Dependency Injection (Services & Dependency Injection)

## ពន្យល់ឱ្យងាយយល់
Components គួរតែផ្តោតលើ **UI** ប៉ុណ្ណោះ មិនមែនលើការរក្សាទុកទិន្នន័យរួម ឬការទាញទិន្នន័យពី API ទេ។ **Service** គឺជា TypeScript Class ធម្មតាដែលមាន `@Injectable()` សម្រាប់ផ្ទុក Logic រួម State ឬការហៅ API។

**Dependency Injection (DI)** គឺជាប្រព័ន្ធចែកចាយរបស់ Angular៖ ជំនួសឱ្យការបង្កើត Service ដោយដៃតាម `new MyService()` អ្នកគ្រាន់តែស្នើសុំពី Angular តាមរយៈ `inject(MyService)` នោះ Angular នឹងផ្តល់ **Instance តែមួយរួមគ្នា** ទៅឱ្យគ្រប់ Component ទាំងអស់។

---

## ឧទាហរណ៍ទី ១៖ ការបង្កើត Singleton Service
`providedIn: 'root'` ប្រាប់ Angular ឱ្យបង្កើត Instance តែមួយគត់សម្រាប់កម្មវិធីទាំងមូល។

```typescript
// src/app/services/cart.service.ts
import { Injectable } from '@angular/core';

export interface CartItem {
  id: number;
  name: string;
  price: number;
}

@Injectable({
  providedIn: 'root'
})
export class CartService {
  private items: CartItem[] = [];

  getItems(): CartItem[] {
    return this.items;
  }

  addItem(item: CartItem): void {
    this.items.push(item);
  }

  getTotal(): number {
    return this.items.reduce((sum, item) => sum + item.price, 0);
  }

  clear(): void {
    this.items = [];
  }
}
```

---

## ឧទាហរណ៍ទី ២៖ ការ Inject Service ចូលក្នុង Component ដោយ `inject()`
Component ណាក៏អាចស្នើសុំ `CartService` ដោយប្រើអនុគមន៍ `inject()` របស់ Angular សម័យថ្មី។

```typescript
// src/app/shop/shop.component.ts
import { Component, inject } from '@angular/core';
import { CartService } from '../services/cart.service';

@Component({
  selector: 'app-shop',
  standalone: true,
  template: `
    <button (click)="addSample()">បន្ថែមសៀវភៅកត់ត្រា ($5)</button>
    <p>ទំនិញក្នុងកន្ត្រក៖ {{ cart.getItems().length }}</p>
    <p>តម្លៃសរុប៖ \${{ cart.getTotal() }}</p>
  `
})
export class ShopComponent {
  // Angular បញ្ជូន CartService instance រួមគ្នាមកទីនេះ
  protected cart = inject(CartService);

  addSample(): void {
    this.cart.addItem({ id: Date.now(), name: 'សៀវភៅកត់ត្រា', price: 5 });
  }
}
```

---

## ឧទាហរណ៍ទី ៣៖ ការចែករំលែក State រវាង Components ពីរផ្សេងគ្នា
ដោយសារ `CartService` មាន `providedIn: 'root'` ទាំង `NavbarComponent` និង `ShopComponent` មើលឃើញទំនិញក្នុងកន្ត្រកដូចគ្នាបេះបិទ។

```typescript
// src/app/navbar/navbar.component.ts
import { Component, inject } from '@angular/core';
import { CartService } from '../services/cart.service';

@Component({
  selector: 'app-navbar',
  standalone: true,
  template: `
    <nav>
      <span>ហាងរបស់ខ្ញុំ</span>
      <span>កន្ត្រក ({{ cart.getItems().length }})</span>
    </nav>
  `
})
export class NavbarComponent {
  protected cart = inject(CartService);
}
```

---

## តារាងសង្ខេបរហ័ស

| គោលគំនិត | Syntax / ពាក្យបញ្ជា | មុខងារ |
| :--- | :--- | :--- |
| បង្កើត Service | `ng generate service services/cart` | បង្កើត File `.service.ts` |
| Root Singleton | `@Injectable({ providedIn: 'root' })` | Instance តែមួយទូទាំងកម្មវិធី |
| Inject ក្នុង Class | `private api = inject(ApiService)` | Syntax DI សម័យថ្មី និងស្អាត |
| Private vs Protected | `protected cart = inject(CartService)` | `protected` អាចប្រើក្នុង HTML Template បាន |

---

## កំហុសឆ្គងទូទៅ និងគន្លឹះ

> **គន្លឹះ៖** កុំសរសេរ `new CartService()` ដោយខ្លួនឯងឱ្យសោះ! ការធ្វើបែបនេះបង្កើតច្បាប់ចម្លងផ្សេងគ្នា ហើយបំផ្លាញការចែករំលែកទិន្នន័យរួម។ ត្រូវប្រើ `inject(CartService)` ជានិច្ច។

> **គន្លឹះ៖** រក្សាទុកការហៅ HTTP និងការគណនា Logic នៅក្នុង Services ដើម្បីឱ្យ Components ច្រើនអាចប្រើឡើងវិញបានដោយមិនបាច់សរសេរកូដដដែលៗ។

---

## លំហាត់អនុវត្ត
1. បង្កើត `LoggerService` ដោយប្រើ `ng g s services/logger`។
2. បន្ថែម `logs: string[]` array និង Methods `add(message: string)` និង `clear()`។
3. Inject `LoggerService` ចូលទៅក្នុង `AppComponent` និង Child Component មួយទៀត។
4. ផ្ញើសារ Log ពី Child Component ហើយបង្ហាញបញ្ជី Log ទាំងមូលនៅក្នុង `AppComponent` ដើម្បីបញ្ជាក់ថាទាំងពីរប្រើ Service តែមួយ។
