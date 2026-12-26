# 01 — Signals & Computed

## In Simple Words
A **Signal** is a reactive wrapper around a value that notifies Angular whenever that value changes. Instead of Angular checking your entire component tree on every click, Signals let Angular update **only the exact piece of UI** that depends on the changed data.

- `signal(initialValue)` creates a writable signal.
- `computed(() => ...)` creates a read-only value automatically derived from other signals.
- `effect(() => ...)` runs side effects (like saving to `localStorage`) whenever its signals change.

---

## Example 1: Writable Signals (`set` and `update`)
Read a signal by calling it as a function `count()`. Change it with `.set()` or `.update()`.

```typescript
// src/app/signal-counter/signal-counter.component.ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-signal-counter',
  standalone: true,
  template: `
    <h2>Count: {{ count() }}</h2>
    <button (click)="increment()">+1</button>
    <button (click)="reset()">Reset</button>
  `
})
export class SignalCounterComponent {
  // Create a writable signal with initial value 0
  count = signal(0);

  increment(): void {
    // update() receives the current value and returns the new value
    this.count.update((current) => current + 1);
  }

  reset(): void {
    // set() replaces the value directly
    this.count.set(0);
  }
}
```

---

## Example 2: Derived State with `computed()`
`computed()` automatically recalculates only when the signals inside it change, and caches the result.

```typescript
// src/app/price-calc/price-calc.component.ts
import { Component, computed, signal } from '@angular/core';

@Component({
  selector: 'app-price-calc',
  standalone: true,
  template: `
    <p>Unit Price: \${{ price() }}</p>
    <p>Quantity: {{ quantity() }}</p>
    <p><strong>Total: \${{ total() }}</strong></p>

    <button (click)="addOne()">Add Item</button>
  `
})
export class PriceCalcComponent {
  price = signal(12);
  quantity = signal(1);

  // Automatically updates whenever price() or quantity() changes
  total = computed(() => this.price() * this.quantity());

  addOne(): void {
    this.quantity.update((q) => q + 1);
  }
}
```

---

## Example 3: Running Side Effects with `effect()`
Use `effect()` sparingly for side effects like logging or syncing to `localStorage`.

```typescript
// src/app/theme-switcher/theme-switcher.component.ts
import { Component, effect, signal } from '@angular/core';

@Component({
  selector: 'app-theme-switcher',
  standalone: true,
  template: `
    <p>Current theme: {{ theme() }}</p>
    <button (click)="toggleTheme()">Toggle Theme</button>
  `
})
export class ThemeSwitcherComponent {
  theme = signal<'light' | 'dark'>('light');

  constructor() {
    // Runs initially and whenever theme() changes
    effect(() => {
      localStorage.setItem('app-theme', this.theme());
      console.log('Saved theme:', this.theme());
    });
  }

  toggleTheme(): void {
    this.theme.update((t) => (t === 'light' ? 'dark' : 'light'));
  }
}
```

---

## Quick Reference

| API | Purpose | Mutable? |
| :--- | :--- | :--- |
| `signal(val)` | Store reactive state | Yes (`.set()`, `.update()`) |
| `mySignal()` | Read current value & subscribe | Read operation |
| `computed(() => ...)` | Derive value from signals | No (read-only, cached) |
| `effect(() => ...)` | Run side effects on change | N/A |

---

## Common Mistakes & Tips

> **Tip:** Never mutate an array or object inside a signal directly (like `items().push(x)`). Instead, return a new array: `this.items.update(list => [...list, x])`.

> **Tip:** Create `effect()` inside the component `constructor()` (or an injection context), not inside click handlers.

---

## Mini Exercise
1. Create a `CartSignalsComponent` with `items = signal<{ name: string; price: number }[]>([])`.
2. Add a `totalPrice = computed(...)` that sums all item prices, and `itemCount = computed(() => this.items().length)`.
3. Add buttons to add a `"Coffee ($3)"` or `"Sandwich ($6)"` using `.update(list => [...list, newItem])`.
4. Add an `effect()` that logs `"Cart updated: X items"` whenever `itemCount()` changes.
