# ០៣ — Routing និង HttpClient (Routing & HttpClient)

## ពន្យល់ឱ្យងាយយល់
កម្មវិធី Web ពិតប្រាកដមានទំព័រច្រើន (Home, About, User Details) និងទាញទិន្នន័យផ្ទាល់ពី Backend API៖
- **Angular Router** ភ្ជាប់ URL ដូចជា `/users/42` ទៅកាន់ Components ដោយមិនចាំបាច់ Reload ទំព័រ Browser ឡើយ។
- **HttpClient** ផ្ញើ `GET`, `POST`, `PUT`, និង `DELETE` Requests ទៅកាន់ REST APIs ហើយត្រឡប់មកវិញជា RxJS `Observable`។

---

## ឧទាហរណ៍ទី ១៖ ការកំណត់ Routes និង `RouterOutlet`
កំណត់ Routes នៅក្នុង `app.routes.ts` ហើយចុះឈ្មោះវានៅក្នុង `app.config.ts`។

```typescript
// src/app/app.routes.ts
import { Routes } from '@angular/router';
import { HomeComponent } from './pages/home.component';
import { UsersComponent } from './pages/users.component';
import { UserDetailComponent } from './pages/user-detail.component';

export const routes: Routes = [
  { path: '', component: HomeComponent },
  { path: 'users', component: UsersComponent },
  // ប៉ារ៉ាម៉ែត្រ Dynamic ក្នុង Route (:id)
  { path: 'users/:id', component: UserDetailComponent },
  // បញ្ជូនទៅទំព័រដើមសម្រាប់ URL ដែលមិនស្គាល់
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
    // បើកដំណើរការ HttpClient ទូទាំងកម្មវិធី
    provideHttpClient()
  ]
};
```

---

## ឧទាហរណ៍ទី ២៖ តំណភ្ជាប់ Navigation នៅក្នុង Templates
ប្រើ `RouterLink` សម្រាប់តំណភ្ជាប់ និង `RouterOutlet` ជាកន្លែងសម្រាប់បង្ហាញទំព័រដែលកំពុងសកម្ម។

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
        ទំព័រដើម
      </a>
      <a routerLink="/users" routerLinkActive="active">អ្នកប្រើប្រាស់</a>
    </nav>

    <!-- Component របស់ Route ដែលសកម្មនឹងបង្ហាញនៅទីនេះ -->
    <router-outlet />
  `
})
export class AppComponent {}
```

---

## ឧទាហរណ៍ទី ៣៖ ការទាញទិន្នន័យ API ដោយ `HttpClient`
Inject `HttpClient` នៅក្នុង Service ឬ Component ហើយហៅ `.subscribe()` លើ `Observable` ដើម្បីទទួលទិន្នន័យ។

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
    <h2>បញ្ជីអ្នកប្រើប្រាស់</h2>
    @if (isLoading) {
      <p>កំពុងទាញទិន្នន័យ...</p>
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

## តារាងសង្ខេបរហ័ស

| ឧបករណ៍ / Directive | មុខងារ |
| :--- | :--- |
| `provideRouter(routes)` | ចុះឈ្មោះ Routes ក្នុង `app.config.ts` |
| `provideHttpClient()` | បើកដំណើរការ `HttpClient` ក្នុង `app.config.ts` |
| `<router-outlet />` | កន្លែងបង្ហាញ Component ដែលត្រូវនឹង URL |
| `routerLink="/users"` | ផ្លាស់ប្តូរទំព័រដោយមិន Reload Browser |
| `http.get<T>(url)` | ផ្ញើ HTTP GET request ត្រឡប់ជា `Observable<T>` |
| `ActivatedRoute` | អានប៉ារ៉ាម៉ែត្រ URL ដូចជា `:id` តាម `snapshot.paramMap.get('id')` |

---

## កំហុសឆ្គងទូទៅ និងគន្លឹះ

> **គន្លឹះ៖** សំណើ `HttpClient` មានលក្ខណៈ **Lazy** — គ្មាន Request ណាត្រូវបានផ្ញើឡើយរហូតទាល់តែអ្នកហៅ `.subscribe(...)` (ឬប្រើ `async` pipe / `toSignal()`)។

> **គន្លឹះ៖** ត្រូវបន្ថែម `provideHttpClient()` ទៅក្នុង `app.config.ts` ជានិច្ច បើមិនដូច្នោះទេការ Inject `HttpClient` នឹងបង្ហាញ Error `NullInjectorError`។

---

## លំហាត់អនុវត្ត
1. បង្កើត Standalone Page Components ចំនួន ២ គឺ `HomeComponent` និង `PostsComponent`។
2. កំណត់ Routes `/` និង `/posts` នៅក្នុង `app.routes.ts` ហើយបន្ថែមតំណភ្ជាប់ `<nav>` ដោយប្រើ `routerLink`។
3. បើកដំណើរការ `provideHttpClient()` នៅក្នុង `app.config.ts`។
4. នៅក្នុង `PostsComponent` ទាញទិន្នន័យពី `https://jsonplaceholder.typicode.com/posts?_limit=5` ហើយបង្ហាញចំណងជើងអត្ថបទដោយប្រើ `@for`។
