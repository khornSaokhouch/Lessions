# 03 — Routing & HttpClient

## In Simple Words
Real web apps have multiple pages (Home, About, User Details) and load live data from a backend API:
- **Angular Router** maps URLs like `/users/42` to components without reloading the browser page.
- **HttpClient** sends `GET`, `POST`, `PUT`, and `DELETE` requests to REST APIs and returns RxJS `Observable` streams.

---

## Example 1: Defining Routes & `RouterOutlet`
Configure routes in `app.routes.ts` and register them in `app.config.ts`.

```typescript
// src/app/app.routes.ts
import { Routes } from '@angular/router';
import { HomeComponent } from './pages/home.component';
import { UsersComponent } from './pages/users.component';
import { UserDetailComponent } from './pages/user-detail.component';

export const routes: Routes = [
  { path: '', component: HomeComponent },
  { path: 'users', component: UsersComponent },
  // Dynamic route parameter (:id)
  { path: 'users/:id', component: UserDetailComponent },
  // Fallback for unknown URLs
  { path: '**', redirectTo: '' }
];
```

```typescript
// src/app/app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideRouter } from '@angular/router';
import { provideHttpClient } from '@angular/common/http';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes),
    // Enables HttpClient across the entire app
    provideHttpClient()
  ]
};
```

---

## Example 2: Navigation Links in Templates
Use `RouterLink` for navigation links and `RouterOutlet` as the placeholder where the active page renders.

```typescript
// src/app/app.component.ts
import { Component } from '@angular/core';
import { RouterLink, RouterLinkActive, RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [RouterOutlet, RouterLink, RouterLinkActive],
  template: `
    <nav>
      <a routerLink="/" routerLinkActive="active" [routerLinkActiveOptions]="{ exact: true }">
        Home
      </a>
      <a routerLink="/users" routerLinkActive="active">Users</a>
    </nav>

    <!-- Active route component renders right here -->
    <router-outlet />
  `
})
export class AppComponent {}
```

---

## Example 3: Fetching API Data with `HttpClient`
Inject `HttpClient` inside a service or component and subscribe to the `Observable` to receive data.

```typescript
// src/app/pages/users.component.ts
import { Component, OnInit, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { RouterLink } from '@angular/router';

interface User {
  id: number;
  name: string;
  email: string;
}

@Component({
  selector: 'app-users',
  standalone: true,
  imports: [RouterLink],
  template: `
    <h2>Users</h2>
    @if (isLoading) {
      <p>Loading users...</p>
    } @else {
      <ul>
        @for (user of users; track user.id) {
          <li>
            <a [routerLink]="['/users', user.id]">{{ user.name }}</a>
            ({{ user.email }})
          </li>
        }
      </ul>
    }
  `
})
export class UsersComponent implements OnInit {
  private http = inject(HttpClient);
  users: User[] = [];
  isLoading = true;

  ngOnInit(): void {
    this.http
      .get<User[]>('https://jsonplaceholder.typicode.com/users')
      .subscribe({
        next: (data) => {
          this.users = data;
          this.isLoading = false;
        },
        error: () => {
          this.isLoading = false;
        }
      });
  }
}
```

---

## Quick Reference

| Tool / Directive | Purpose |
| :--- | :--- |
| `provideRouter(routes)` | Registers app routes in `app.config.ts` |
| `provideHttpClient()` | Enables `HttpClient` in `app.config.ts` |
| `<router-outlet />` | Placeholder where matched route component renders |
| `routerLink="/users"` | Client-side navigation without page reload |
| `http.get<T>(url)` | Sends HTTP GET request, returns `Observable<T>` |
| `ActivatedRoute` | Reads route params like `:id` via `snapshot.paramMap.get('id')` |

---

## Common Mistakes & Tips

> **Tip:** `HttpClient` requests are **lazy** — nothing is sent until you call `.subscribe(...)` (or use `async` pipe / `toSignal()`).

> **Tip:** Always add `provideHttpClient()` to `app.config.ts`, otherwise injecting `HttpClient` throws a `NullInjectorError`.

---

## Mini Exercise
1. Create two standalone page components: `HomeComponent` and `PostsComponent`.
2. Configure routes `/` and `/posts` in `app.routes.ts` and add `<nav>` links with `routerLink`.
3. Enable `provideHttpClient()` in `app.config.ts`.
4. In `PostsComponent`, fetch `https://jsonplaceholder.typicode.com/posts?_limit=5` and display the post titles with `@for`.
