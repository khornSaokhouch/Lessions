# 03 — Control Flow (`@if` & `@for`)

## In Simple Words
Apps rarely show the exact same HTML all the time. Sometimes you want to **hide or show** a banner depending on whether a user is logged in, or **loop** over a list of products to render a card for each one.

Modern Angular (v17+) has clean, built-in **Control Flow** syntax right inside templates: `@if`, `@else`, `@for`, and `@empty` — no extra imports required!

---

## Example 1: Conditional Rendering with `@if` and `@else`
Use `@if` to include or remove DOM elements based on a condition.

```typescript
// src/app/auth-status/auth-status.component.ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-auth-status',
  standalone: true,
  template: `
    <section>
      @if (isLoggedIn) {
        <p class="welcome">Welcome back, {{ username }}!</p>
        <button (click)="logout()">Log Out</button>
      } @else if (isLoading) {
        <p>Checking your session...</p>
      } @else {
        <p>Please sign in to continue.</p>
        <button (click)="login()">Log In</button>
      }
    </section>
  `
})
export class AuthStatusComponent {
  isLoggedIn = false;
  isLoading = false;
  username = 'Sophea';

  login(): void {
    this.isLoggedIn = true;
  }

  logout(): void {
    this.isLoggedIn = false;
  }
}
```

---

## Example 2: Looping Over Arrays with `@for` and `@empty`
Every `@for` loop **must** include a `track` expression so Angular knows which item is which when the list updates.

```typescript
// src/app/task-list/task-list.component.ts
import { Component } from '@angular/core';

interface Task {
  id: number;
  title: string;
  done: boolean;
}

@Component({
  selector: 'app-task-list',
  standalone: true,
  template: `
    <h2>My Tasks ({{ tasks.length }})</h2>
    <ul>
      <!-- track task.id helps Angular update only changed DOM nodes -->
      @for (task of tasks; track task.id; let i = $index) {
        <li>
          <span>{{ i + 1 }}. {{ task.title }}</span>
          @if (task.done) {
            <strong> (Done)</strong>
          }
          <button (click)="removeTask(task.id)">Delete</button>
        </li>
      } @empty {
        <!-- Shown automatically when tasks array is empty -->
        <li class="empty">No tasks yet. Add one!</li>
      }
    </ul>
  `
})
export class TaskListComponent {
  tasks: Task[] = [
    { id: 1, title: 'Install Angular CLI', done: true },
    { id: 2, title: 'Learn @if and @for', done: false },
    { id: 3, title: 'Build a mini app', done: false }
  ];

  removeTask(id: number): void {
    this.tasks = this.tasks.filter((t) => t.id !== id);
  }
}
```

---

## Example 3: Useful Loop Variables Inside `@for`
Inside `@for`, Angular gives you special variables like `$index`, `$first`, `$last`, `$even`, and `$odd`.

```html
@for (student of students; track student.id; let idx = $index; let isLast = $last) {
  <div [class.highlight]="$even">
    #{{ idx + 1 }} — {{ student.name }}
    @if (isLast) {
      <span> (End of list)</span>
    }
  </div>
}
```

---

## Quick Reference

| Syntax | Purpose | Notes |
| :--- | :--- | :--- |
| `@if (cond) { ... }` | Render block when `cond` is truthy | Supports `@else if` and `@else` |
| `@for (item of list; track item.id)` | Repeat block for each item | `track` is mandatory |
| `@empty { ... }` | Fallback block inside `@for` | Renders when `list` has 0 items |
| `$index` | Current 0-based position | Also `$count`, `$first`, `$last` |
| `$even` / `$odd` | Boolean for alternating rows | Great for zebra-striped tables |

---

## Common Mistakes & Tips

> **Tip:** Always `track` by a unique ID (like `item.id`) whenever objects have IDs. Only use `track $index` for simple static lists of strings or numbers.

> **Tip:** Unlike older Angular (`*ngIf`, `*ngFor`), you do **not** need to import `CommonModule` to use `@if` and `@for`.

---

## Mini Exercise
1. Create a `BookListComponent` with an array of 4 books (`id`, `title`, `author`, `available: boolean`).
2. Render the books using `@for (book of books; track book.id)`.
3. Inside the loop, use `@if (book.available)` to show `"Available"` in green or `"Checked Out"` in red.
4. Add a `"Clear All"` button that sets `books = []` and verify that your `@empty` message appears.
