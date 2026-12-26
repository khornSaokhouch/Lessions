# 02 — Services & Dependency Injection

## In Simple Words
Components should focus on the **UI**, not on storing shared data or fetching from APIs. A **Service** is a plain TypeScript class marked with `@Injectable()` that holds shared logic, state, or API calls.

**Dependency Injection (DI)** is Angular's built-in delivery system: instead of creating services manually with `new MyService()`, you ask Angular for it via `inject(MyService)`, and Angular gives every component the **same shared instance**.

---

## Example 1: Creating a Singleton Service
`providedIn: 'root'` tells Angular to create one shared instance for the entire application.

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

## Example 2: Injecting a Service into Components with `inject()`
Any component can request `CartService` using Angular's modern `inject()` function.

```typescript
// src/app/shop/shop.component.ts
import { Component, inject } from '@angular/core';
import { CartService } from '../services/cart.service';

@Component({
  selector: 'app-shop',
  standalone: true,
  template: `
    <button (click)="addSample()">Add Notebook ($5)</button>
    <p>Items in cart: {{ cart.getItems().length }}</p>
    <p>Total: \${{ cart.getTotal() }}</p>
  `
})
export class ShopComponent {
  // Angular injects the shared CartService instance
  protected cart = inject(CartService);

  addSample(): void {
    this.cart.addItem({ id: Date.now(), name: 'Notebook', price: 5 });
  }
}
```

---

## Example 3: Sharing State Across Two Different Components
Because `CartService` has `providedIn: 'root'`, a `NavbarComponent` and `ShopComponent` both see the exact same cart items.

```typescript
// src/app/navbar/navbar.component.ts
import { Component, inject } from '@angular/core';
import { CartService } from '../services/cart.service';

@Component({
  selector: 'app-navbar',
  standalone: true,
  template: `
    <nav>
      <span>My Store</span>
      <span>Cart ({{ cart.getItems().length }})</span>
    </nav>
  `
})
export class NavbarComponent {
  protected cart = inject(CartService);
}
```

---

## Quick Reference

| Concept | Syntax / Command | Purpose |
| :--- | :--- | :--- |
| Generate service | `ng generate service services/cart` | Creates `.service.ts` file |
| Root singleton | `@Injectable({ providedIn: 'root' })` | One shared instance app-wide |
| Inject in class | `private api = inject(ApiService)` | Modern, clean DI syntax |
| Private vs Protected | `protected cart = inject(CartService)` | `protected` is usable in HTML template |

---

## Common Mistakes & Tips

> **Tip:** Never write `new CartService()` yourself! That creates a separate copy and breaks shared state across components. Always use `inject(CartService)`.

> **Tip:** Keep HTTP calls and business calculations inside services so multiple components can reuse them without duplicating code.

---

## Mini Exercise
1. Generate a `LoggerService` with `ng g s services/logger`.
2. Add a `logs: string[]` array and methods `add(message: string)` and `clear()`.
3. Inject `LoggerService` into `AppComponent` and another child component.
4. Log messages from the child component and display the full log list in `AppComponent` to prove both share the same service.
