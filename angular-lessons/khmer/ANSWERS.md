# ចម្លើយលំហាត់ Angular (១០ ចម្លើយពេញលេញ)

ចម្លើយពេញលេញសម្រាប់លំហាត់ទាំង ១០ នៅក្នុង [HOMEWORK.md](HOMEWORK.md) ដោយប្រើ Angular standalone components។

---

## កម្រិតដំបូង (Beginner)

### ចម្លើយទី ១៖ តើ Angular ជាអ្វី និងការដំឡើង

```typescript
// src/app/app.component.ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `
    <main class="container">
      <h1>{{ courseTitle }}</h1>
      <p>Hello, {{ studentName }}! Welcome to Angular.</p>
    </main>
  `,
  styles: [`
    .container {
      text-align: center;
      margin-top: 3rem;
      font-family: system-ui, sans-serif;
    }
    h1 {
      color: #dd0031;
    }
  `]
})
export class AppComponent {
  courseTitle = 'Angular Modern Track';
  studentName = 'Sokha';
}
```

**ការពន្យល់៖** Standalone components មិនត្រូវការ `NgModule` ទេ។ Properties ក្នុង class (`courseTitle`, `studentName`) ត្រូវបានបង្ហាញក្នុង template ដោយប្រើ `{{ ... }}`។

---

### ចម្លើយទី ២៖ Components និង Templates

```typescript
// src/app/user-card/user-card.component.ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-user-card',
  standalone: true,
  template: `
    <div class="card">
      <img [src]="avatarUrl" [alt]="name" width="80" height="80" />
      <h3>{{ name }}</h3>
      <button [disabled]="!isOnline" (click)="onMessage()">
        Send Message
      </button>
      <p>Messages sent: {{ clicks }}</p>
    </div>
  `,
  styles: [`
    .card {
      border: 1px solid #e5e7eb;
      padding: 1rem;
      border-radius: 8px;
      max-width: 240px;
      text-align: center;
    }
  `]
})
export class UserCardComponent {
  name = 'Bopha';
  avatarUrl = 'https://via.placeholder.com/80';
  isOnline = true;
  clicks = 0;

  onMessage(): void {
    this.clicks++;
  }
}
```

**ការពន្យល់៖** `[src]` និង `[disabled]` ភ្ជាប់ property របស់ DOM ទៅនឹងទិន្នន័យ component ចំណែក `(click)` ភ្ជាប់ព្រឹត្តិការណ៍ចុចទៅ `onMessage()`។

---

### ចម្លើយទី ៣៖ Control Flow (`@if` និង `@for`)

```typescript
// src/app/course-list/course-list.component.ts
import { Component } from '@angular/core';

interface Course {
  id: number;
  title: string;
  seats: number;
}

@Component({
  selector: 'app-course-list',
  standalone: true,
  template: `
    <h2>Available Courses</h2>
    <ul>
      @for (course of courses; track course.id) {
        <li>
          <strong>{{ course.title }}</strong> —
          @if (course.seats > 0) {
            <span>Seats left: {{ course.seats }}</span>
          } @else {
            <span>Full</span>
          }
        </li>
      } @empty {
        <li>No courses available.</li>
      }
    </ul>
  `
})
export class CourseListComponent {
  courses: Course[] = [
    { id: 1, title: 'Angular Fundamentals', seats: 12 },
    { id: 2, title: 'TypeScript Deep Dive', seats: 0 },
    { id: 3, title: 'RxJS & Signals', seats: 5 },
  ];
}
```

**ការពន្យល់៖** `@for` ទាមទារ `track` ដើម្បីធ្វើបច្ចុប្បន្នភាព DOM ឱ្យលឿន, `@if`/`@else` គ្រប់គ្រងលក្ខខណ្ឌ, និង `@empty` បង្ហាញពេល array ទទេ។

---

### ចម្លើយទី ៤៖ Forms និង Two-Way Binding

```typescript
// src/app/contact-quick/contact-quick.component.ts
import { Component } from '@angular/core';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-contact-quick',
  standalone: true,
  imports: [FormsModule],
  template: `
    <h2>Quick Contact</h2>
    <form (ngSubmit)="submitForm()">
      <div>
        <input name="name" [(ngModel)]="name" placeholder="Your name" />
      </div>
      <div>
        <input name="email" [(ngModel)]="email" placeholder="Your email" />
      </div>
      <div>
        <textarea name="message" [(ngModel)]="message" placeholder="Message"></textarea>
      </div>
      @if (error) {
        <p style="color: red;">{{ error }}</p>
      }
      <button type="submit">Send</button>
    </form>

    @if (submitted) {
      <p>Thank you, {{ name }}! We will reply to {{ email }}.</p>
    }
  `
})
export class ContactQuickComponent {
  name = '';
  email = '';
  message = '';
  error = '';
  submitted = false;

  submitForm(): void {
    if (!this.name.trim() || !this.email.trim() || !this.message.trim()) {
      this.error = 'All fields are required.';
      this.submitted = false;
      return;
    }
    this.error = '';
    this.submitted = true;
  }
}
```

**ការពន្យល់៖** `FormsModule` បើកដំណើរការ `[(ngModel)]` និង `(ngSubmit)`។ រាល់ `ngModel` ក្នុង `<form>` ត្រូវការ attribute `name`។

---

## កម្រិតមធ្យម (Intermediate)

### ចម្លើយទី ៥៖ Inputs, Outputs និង Components

```typescript
// src/app/star-rating/star-rating.component.ts
import { Component, input, output } from '@angular/core';

@Component({
  selector: 'app-star-rating',
  standalone: true,
  template: `
    <div class="rating">
      <span>{{ label() }}: </span>
      @for (star of stars(); track star) {
        <button type="button" (click)="rated.emit(star)">★ {{ star }}</button>
      }
    </div>
  `
})
export class StarRatingComponent {
  maxStars = input.required<number>();
  label = input<string>('Rating');
  rated = output<number>();

  stars(): number[] {
    return Array.from({ length: this.maxStars() }, (_, i) => i + 1);
  }
}
```

```typescript
// src/app/app.component.ts
import { Component } from '@angular/core';
import { StarRatingComponent } from './star-rating/star-rating.component';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [StarRatingComponent],
  template: `
    <app-star-rating
      [maxStars]="5"
      [label]="'Course Quality'"
      (rated)="onRated($event)"
    />
    @if (selectedRating !== null) {
      <p>Course Quality: {{ selectedRating }} / 5</p>
    }
  `
})
export class AppComponent {
  selectedRating: number | null = null;

  onRated(value: number): void {
    this.selectedRating = value;
  }
}
```

**ការពន្យល់៖** `input.required<number>()` បង្ខំឱ្យ parent បញ្ជូន `[maxStars]` ហើយ `output<number>()` បញ្ជូនតម្លៃផ្កាយដែលបានចុចទៅ `(rated)`។

---

### ចម្លើយទី ៦៖ Services និង Dependency Injection

```typescript
// src/app/services/logger.service.ts
import { Injectable } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class LoggerService {
  logs: string[] = [];

  add(msg: string): void {
    const time = new Date().toLocaleTimeString();
    this.logs.unshift(`[${time}] ${msg}`);
  }

  clear(): void {
    this.logs = [];
  }
}
```

```typescript
// src/app/log-panel/log-panel.component.ts
import { Component, inject } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { LoggerService } from '../services/logger.service';

@Component({
  selector: 'app-log-panel',
  standalone: true,
  imports: [FormsModule],
  template: `
    <h2>Activity Logger</h2>
    <input [(ngModel)]="message" placeholder="Enter action..." />
    <button (click)="logAction()">Log Action</button>
    <button (click)="logger.clear()">Clear</button>

    <ul>
      @for (entry of logger.logs; track $index) {
        <li>{{ entry }}</li>
      } @empty {
        <li>No logs yet.</li>
      }
    </ul>
  `
})
export class LogPanelComponent {
  logger = inject(LoggerService);
  message = '';

  logAction(): void {
    if (!this.message.trim()) return;
    this.logger.add(this.message.trim());
    this.message = '';
  }
}
```

**ការពន្យល់៖** `providedIn: 'root'` បង្កើត instance តែមួយសម្រាប់កម្មវិធីទាំងមូល ហើយ `inject(LoggerService)` ទាញយកវាមកប្រើដោយមិនបាច់សរសេរ constructor។

---

### ចម្លើយទី ៧៖ Routing និង HttpClient

```typescript
// src/app/app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideRouter, Routes } from '@angular/router';
import { provideHttpClient } from '@angular/common/http';
import { HomeComponent } from './home/home.component';
import { PostsComponent } from './posts/posts.component';

export const routes: Routes = [
  { path: '', component: HomeComponent },
  { path: 'posts', component: PostsComponent },
];

export const appConfig: ApplicationConfig = {
  providers: [provideRouter(routes), provideHttpClient()],
};
```

```typescript
// src/app/app.component.ts
import { Component } from '@angular/core';
import { RouterLink, RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [RouterLink, RouterOutlet],
  template: `
    <nav style="display: flex; gap: 1rem; margin-bottom: 1rem;">
      <a routerLink="/">Home</a>
      <a routerLink="/posts">Posts</a>
    </nav>
    <router-outlet />
  `
})
export class AppComponent {}
```

```typescript
// src/app/posts/posts.component.ts
import { Component, OnInit, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';

interface Post {
  id: number;
  title: string;
}

@Component({
  selector: 'app-posts',
  standalone: true,
  template: `
    <h2>Latest Posts</h2>
    @if (loading) {
      <p>Loading posts...</p>
    } @else {
      <ul>
        @for (post of posts; track post.id) {
          <li>{{ post.title }}</li>
        }
      </ul>
    }
  `
})
export class PostsComponent implements OnInit {
  private http = inject(HttpClient);
  posts: Post[] = [];
  loading = true;

  ngOnInit(): void {
    this.http
      .get<Post[]>('https://jsonplaceholder.typicode.com/posts?_limit=5')
      .subscribe({
        next: (data) => {
          this.posts = data;
          this.loading = false;
        },
        error: () => {
          this.loading = false;
        },
      });
  }
}
```

**ការពន្យល់៖** `provideRouter` និង `provideHttpClient` បើកដំណើរការ routing និង HTTP ក្នុង standalone Angular។ `HttpClient.get<Post[]>()` ត្រឡប់ Observable ដែលត្រូវ subscribe ក្នុង `ngOnInit()`។

---

## កម្រិតខ្ពស់ (Advanced)

### ចម្លើយទី ៨៖ Signals និង Computed

```typescript
// src/app/cart-signals/cart-signals.component.ts
import { Component, computed, effect, signal } from '@angular/core';

interface CartItem {
  id: number;
  name: string;
  price: number;
  qty: number;
}

@Component({
  selector: 'app-cart-signals',
  standalone: true,
  template: `
    <h2>Cart ({{ totalItems() }} items) — \${{ totalPrice() }}</h2>
    <ul>
      @for (item of items(); track item.id) {
        <li>
          {{ item.name }} (\${{ item.price }}) × {{ item.qty }}
          <button (click)="decreaseQty(item.id)">-</button>
          <button (click)="increaseQty(item.id)">+</button>
        </li>
      }
    </ul>
  `
})
export class CartSignalsComponent {
  items = signal<CartItem[]>([
    { id: 1, name: 'Notebook', price: 8, qty: 1 },
    { id: 2, name: 'Pen Set', price: 5, qty: 2 },
  ]);

  totalItems = computed(() =>
    this.items().reduce((sum, item) => sum + item.qty, 0)
  );

  totalPrice = computed(() =>
    this.items().reduce((sum, item) => sum + item.price * item.qty, 0)
  );

  constructor() {
    effect(() => {
      console.log('Updated total price:', this.totalPrice());
    });
  }

  increaseQty(id: number): void {
    this.items.update((list) =>
      list.map((item) =>
        item.id === id ? { ...item, qty: item.qty + 1 } : item
      )
    );
  }

  decreaseQty(id: number): void {
    this.items.update((list) =>
      list.map((item) =>
        item.id === id ? { ...item, qty: Math.max(0, item.qty - 1) } : item
      )
    );
  }
}
```

**ការពន្យល់៖** `computed()` គណនា `totalItems` និង `totalPrice` ដោយស្វ័យប្រវត្តិពី `items()`។ `effect()` ដំណើរការរាល់ពេល `totalPrice()` ផ្លាស់ប្តូរ។

---

### ចម្លើយទី ៩៖ Reactive Forms និង Validation

```typescript
// src/app/register-form/register-form.component.ts
import { Component } from '@angular/core';
import { FormControl, FormGroup, ReactiveFormsModule, Validators } from '@angular/forms';

@Component({
  selector: 'app-register-form',
  standalone: true,
  imports: [ReactiveFormsModule],
  template: `
    <h2>Register</h2>
    <form [formGroup]="form" (ngSubmit)="onSubmit()">
      <div>
        <input formControlName="username" placeholder="Username" />
        @if (form.controls.username.invalid && form.controls.username.touched) {
          <small style="color: red;">Username must be at least 3 characters.</small>
        }
      </div>

      <div>
        <input formControlName="email" placeholder="Email" />
        @if (form.controls.email.invalid && form.controls.email.touched) {
          <small style="color: red;">Please enter a valid email.</small>
        }
      </div>

      <div>
        <input type="password" formControlName="password" placeholder="Password" />
        @if (form.controls.password.invalid && form.controls.password.touched) {
          <small style="color: red;">Password must be at least 6 characters.</small>
        }
      </div>

      <button type="submit" [disabled]="form.invalid">Register</button>
    </form>
  `
})
export class RegisterFormComponent {
  form = new FormGroup({
    username: new FormControl('', [Validators.required, Validators.minLength(3)]),
    email: new FormControl('', [Validators.required, Validators.email]),
    password: new FormControl('', [Validators.required, Validators.minLength(6)]),
  });

  onSubmit(): void {
    if (this.form.valid) {
      console.log('Registered:', this.form.value);
    }
  }
}
```

**ការពន្យល់៖** `ReactiveFormsModule` ភ្ជាប់ `[formGroup]` និង `formControlName` ទៅនឹង `FormControl` ដែលមាន `Validators`។

---

### ចម្លើយទី ១០៖ ពង្រីកគម្រោងចុងក្រោយ — Notes App

```typescript
// src/app/services/notes.service.ts
import { Injectable, computed, signal } from '@angular/core';

export interface Note {
  id: number;
  title: string;
  content: string;
  pinned: boolean;
  updatedAt: string;
}

@Injectable({ providedIn: 'root' })
export class NotesService {
  notes = signal<Note[]>([
    {
      id: 1,
      title: 'Angular Signals',
      content: 'Use signal(), computed(), and effect() for reactive state.',
      pinned: true,
      updatedAt: new Date().toISOString(),
    },
    {
      id: 2,
      title: 'Grocery List',
      content: 'Coffee, milk, fruit.',
      pinned: false,
      updatedAt: new Date().toISOString(),
    },
  ]);

  searchQuery = signal('');

  filteredNotes = computed(() => {
    const q = this.searchQuery().trim().toLowerCase();
    return this.notes()
      .filter(
        (n) =>
          !q ||
          n.title.toLowerCase().includes(q) ||
          n.content.toLowerCase().includes(q)
      )
      .sort((a, b) => Number(b.pinned) - Number(a.pinned));
  });

  addNote(title: string, content: string): void {
    this.notes.update((list) => [
      {
        id: Date.now(),
        title,
        content,
        pinned: false,
        updatedAt: new Date().toISOString(),
      },
      ...list,
    ]);
  }

  togglePin(id: number): void {
    this.notes.update((list) =>
      list.map((n) => (n.id === id ? { ...n, pinned: !n.pinned } : n))
    );
  }
}
```

```typescript
// src/app/notes-board/notes-board.component.ts
import { Component, inject } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { NotesService } from '../services/notes.service';

@Component({
  selector: 'app-notes-board',
  standalone: true,
  imports: [FormsModule],
  template: `
    <h1>Notes App</h1>
    <input
      [ngModel]="notesService.searchQuery()"
      (ngModelChange)="notesService.searchQuery.set($event)"
      placeholder="Search notes..."
    />

    <div class="notes-grid">
      @for (note of notesService.filteredNotes(); track note.id) {
        <article class="note-card">
          <h3>{{ note.pinned ? '📌 ' : '' }}{{ note.title }}</h3>
          <p>{{ note.content }}</p>
          <button (click)="notesService.togglePin(note.id)">
            {{ note.pinned ? 'Unpin' : 'Pin' }}
          </button>
        </article>
      } @empty {
        <p>No matching notes.</p>
      }
    </div>
  `
})
export class NotesBoardComponent {
  notesService = inject(NotesService);
}
```

**ការពន្យល់៖** `filteredNotes` គឺជា `computed` signal ដែលច្រោះតាម `searchQuery()` និងតម្រៀបកំណត់ចំណាំដែលបាន Pin នៅខាងលើគេដោយស្វ័យប្រវត្តិ។
