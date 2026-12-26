# 01 — Inputs, Outputs & Components

## In Simple Words
As your app grows, you split big pages into smaller parent and child components. To make them talk to each other:
- **Parent → Child**: Use `input()` (or `@Input()`) to pass data *down* into a child component.
- **Child → Parent**: Use `output()` (or `@Output()`) to send events *up* when something happens (like clicking a Delete button).

Think of it like a **TV and a remote control**: the TV receives a channel signal (`input`), and the remote sends button-press events (`output`).

---

## Example 1: Passing Data Down with `input()`
Modern Angular provides the `input()` function (signal-based input) for clean, type-safe component inputs.

```typescript
// src/app/user-badge/user-badge.component.ts
import { Component, input } from '@angular/core';

@Component({
  selector: 'app-user-badge',
  standalone: true,
  template: `
    <div class="badge">
      <!-- Signal inputs are read by calling them like a function: name() -->
      <strong>{{ name() }}</strong>
      <span> — {{ role() }}</span>
    </div>
  `
})
export class UserBadgeComponent {
  // Required input: parent MUST pass [name]="..."
  name = input.required<string>();
  // Optional input with a default value
  role = input<string>('Member');
}
```

---

## Example 2: Sending Events Up with `output()`
When a child needs to notify the parent, declare an `output<T>()` and call `.emit(value)`.

```typescript
// src/app/item-row/item-row.component.ts
import { Component, input, output } from '@angular/core';

@Component({
  selector: 'app-item-row',
  standalone: true,
  template: `
    <div class="row">
      <span>{{ title() }}</span>
      <button (click)="onDelete()">Remove</button>
    </div>
  `
})
export class ItemRowComponent {
  id = input.required<number>();
  title = input.required<string>();

  // Emits the item ID to the parent component
  deleted = output<number>();

  onDelete(): void {
    this.deleted.emit(this.id());
  }
}
```

---

## Example 3: Connecting Parent & Child Together
The parent passes `[id]` and `[title]` down, and listens to `(deleted)` using `$event`.

```typescript
// src/app/app.component.ts
import { Component } from '@angular/core';
import { ItemRowComponent } from './item-row/item-row.component';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [ItemRowComponent],
  template: `
    <h2>Shopping List</h2>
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
    { id: 1, title: 'Coffee Beans' },
    { id: 2, title: 'Green Tea' }
  ];

  handleDelete(removedId: number): void {
    this.items = this.items.filter((i) => i.id !== removedId);
  }
}
```

---

## Quick Reference

| Feature | Syntax | Direction | Notes |
| :--- | :--- | :--- | :--- |
| Optional Input | `role = input('User')` | Parent → Child | Read as `role()` in template/TS |
| Required Input | `id = input.required<number>()` | Parent → Child | Compiler error if omitted |
| Output Event | `saved = output<string>()` | Child → Parent | Call `this.saved.emit('ok')` |
| Listen in Parent | `(saved)="onSave($event)"` | Child → Parent | `$event` holds emitted value |

---

## Common Mistakes & Tips

> **Tip:** With `input()`, remember to call it with parentheses `title()` in your template and TypeScript, because it is a signal. Without `()`, you will see `[Function]` instead of the value!

> **Tip:** Keep child components "dumb" (presentational) when possible: let them receive data via `input()` and report actions via `output()`, while the parent manages the list or API call.

---

## Mini Exercise
1. Create a `StarRatingComponent` that accepts `rating = input<number>(0)` and emits `ratingChange = output<number>()`.
2. Render 5 star buttons (`1` to `5`) using `@for`.
3. Clicking star `n` should call `this.ratingChange.emit(n)`.
4. Use `<app-star-rating>` inside `AppComponent`, store `currentRating = 3`, and update `currentRating` when `(ratingChange)` fires.
