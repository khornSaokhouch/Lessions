# 02 — Components & Templates

## In Simple Words
A **Component** is a reusable building block of your UI — like a navigation bar, a product card, or a user profile box. Every Angular component has three parts:
1. A **TypeScript class** (data and logic)
2. An **HTML template** (what the user sees)
3. **CSS styles** (how it looks, scoped only to that component)

Inside the HTML template, you connect data and actions using **interpolation** (`{{ }}`), **property binding** (`[ ]`), and **event binding** (`( )`).

---

## Example 1: Interpolation & Property Binding
Interpolation displays text, while `[property]` binds a dynamic value to an HTML attribute or DOM property.

```typescript
// src/app/profile-card/profile-card.component.ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-profile-card',
  standalone: true,
  template: `
    <div class="card">
      <!-- Property binding: [src] and [alt] read TypeScript properties -->
      <img [src]="avatarUrl" [alt]="userName" width="80" />

      <!-- Interpolation: {{ }} converts values into text -->
      <h2>{{ userName }}</h2>
      <p>Role: {{ role.toUpperCase() }}</p>

      <!-- Disable button dynamically based on boolean property -->
      <button [disabled]="!isActive">Message User</button>
    </div>
  `
})
export class ProfileCardComponent {
  userName = 'Sokha Dara';
  role = 'Frontend Developer';
  avatarUrl = 'https://placehold.co/80x80';
  isActive = true;
}
```

---

## Example 2: Event Binding & Methods
Use parentheses `(event)` to listen for user actions like `click`, `input`, or `keyup`.

```typescript
// src/app/counter/counter.component.ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-counter',
  standalone: true,
  template: `
    <div class="counter-box">
      <h3>Likes: {{ likes }}</h3>

      <!-- Event binding calls class methods when clicked -->
      <button (click)="addLike()">+1 Like</button>
      <button (click)="resetLikes()" [disabled]="likes === 0">Reset</button>

      <!-- Passing the DOM $event object -->
      <input
        type="text"
        placeholder="Type a note..."
        (input)="onType($event)"
      />
      <p>Preview: {{ note }}</p>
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
    // Cast EventTarget to HTMLInputElement to read .value safely
    const input = event.target as HTMLInputElement;
    this.note = input.value;
  }
}
```

---

## Example 3: Using a Child Component Inside `AppComponent`
To use `<app-counter>` inside `AppComponent`, import `CounterComponent` into `AppComponent`'s `imports` array.

```typescript
// src/app/app.component.ts
import { Component } from '@angular/core';
import { CounterComponent } from './counter/counter.component';

@Component({
  selector: 'app-root',
  standalone: true,
  // Register child standalone components here
  imports: [CounterComponent],
  template: `
    <h1>My Dashboard</h1>
    <app-counter />
  `
})
export class AppComponent {}
```

---

## Quick Reference

| Syntax | Name | Direction | Example |
| :--- | :--- | :--- | :--- |
| `{{ value }}` | Interpolation | TS → HTML | `<p>{{ title }}</p>` |
| `[prop]="val"` | Property Binding | TS → HTML | `<img [src]="url" />` |
| `(event)="fn()"` | Event Binding | HTML → TS | `<button (click)="save()">` |
| `[class.active]="cond"` | Class Binding | TS → HTML | `<div [class.active]="isOn">` |
| `[style.color]="col"` | Style Binding | TS → HTML | `<p [style.color]="textColor">` |

---

## Common Mistakes & Tips

> **Tip:** Forgetting to add a child component to the parent's `imports: [...]` array causes Angular to complain that `<app-child>` is not a known element.

> **Tip:** Use `[disabled]="isLocked"` instead of `disabled="{{ isLocked }}"`. Interpolation turns booleans into strings (`"false"` is still truthy in HTML attributes!).

---

## Mini Exercise
1. Generate a `product-card` component using `ng g c product-card`.
2. Add properties `name`, `price`, `imageUrl`, and `inStock` (boolean) to `ProductCardComponent`.
3. Display the product details with `{{ }}` and `[src]`, and disable an "Add to Cart" button when `inStock` is `false`.
4. Add a `(click)` handler on the button that logs `"Added <name> to cart"` and increments a `cartCount` property.
