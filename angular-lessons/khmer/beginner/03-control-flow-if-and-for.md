# ០៣ — Control Flow (`@if` និង `@for`)

## ពន្យល់ឱ្យងាយយល់
កម្មវិធី Web កម្របង្ហាញ HTML ដូចគ្នារហូតណាស់។ ពេលខ្លះអ្នកចង់ **បង្ហាញ ឬលាក់** សារស្វាគមន៍អាស្រ័យលើស្ថានភាព Login របស់អ្នកប្រើប្រាស់ ឬ **បង្កើតបញ្ជីដដែលៗ (Loop)** សម្រាប់ផលិតផលនីមួយៗ។

Angular សម័យថ្មី (v17+) មាន Syntax **Control Flow** ភ្ជាប់មកស្រាប់នៅក្នុង Template គឺ `@if`, `@else`, `@for`, និង `@empty` — មិនចាំបាច់ Import អ្វីបន្ថែមឡើយ!

---

## ឧទាហរណ៍ទី ១៖ ការបង្ហាញតាមលក្ខខណ្ឌជាមួយ `@if` និង `@else`
ប្រើ `@if` ដើម្បីបង្ហាញ ឬដកចេញ DOM Elements ដោយផ្អែកលើលក្ខខណ្ឌ។

```typescript
// src/app/auth-status/auth-status.component.ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-auth-status',
  standalone: true,
  template: `
    <section>
      @if (isLoggedIn) {
        <p class="welcome">សូមស្វាគមន៍ត្រឡប់មកវិញ, {{ username }}!</p>
        <button (click)="logout()">ចាកចេញ</button>
      } @else if (isLoading) {
        <p>កំពុងពិនិត្យគណនីរបស់អ្នក...</p>
      } @else {
        <p>សូមចូលគណនីដើម្បីបន្ត។</p>
        <button (click)="login()">ចូលគណនី</button>
      }
    </section>
  `
})
export class AuthStatusComponent {
  isLoggedIn = false;
  isLoading = false;
  username = 'សុភា';

  login(): void {
    this.isLoggedIn = true;
  }

  logout(): void {
    this.isLoggedIn = false;
  }
}
```

---

## ឧទាហរណ៍ទី ២៖ ការ Loop លើ Array ជាមួយ `@for` និង `@empty`
រាល់ `@for` Loop **ត្រូវតែ** មាន `track` ជានិច្ច ដើម្បីឱ្យ Angular ដឹងថាធាតុណាមួយជាធាតុណា ពេលបញ្ជីមានការផ្លាស់ប្តូរ។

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
    <h2>កិច្ចការរបស់ខ្ញុំ ({{ tasks.length }})</h2>
    <ul>
      <!-- track task.id ជួយឱ្យ Angular កែប្រែតែ DOM ណាដែលប្តូរប៉ុណ្ណោះ -->
      @for (task of tasks; track task.id; let i = $index) {
        <li>
          <span>{{ i + 1 }}. {{ task.title }}</span>
          @if (task.done) {
            <strong> (រួចរាល់)</strong>
          }
          <button (click)="removeTask(task.id)">លុប</button>
        </li>
      } @empty {
        <!-- បង្ហាញដោយស្វ័យប្រវត្តិពេល tasks array ទទេ -->
        <li class="empty">មិនទាន់មានកិច្ចការទេ។ សូមបន្ថែមមួយ!</li>
      }
    </ul>
  `
})
export class TaskListComponent {
  tasks: Task[] = [
    { id: 1, title: 'ដំឡើង Angular CLI', done: true },
    { id: 2, title: 'រៀន @if និង @for', done: false },
    { id: 3, title: 'បង្កើតកម្មវិធីតូចមួយ', done: false }
  ];

  removeTask(id: number): void {
    this.tasks = this.tasks.filter((t) => t.id !== id);
  }
}
```

---

## ឧទាហរណ៍ទី ៣៖ អថេរពិសេសនៅក្នុង `@for`
នៅក្នុង `@for` Angular ផ្តល់អថេរពិសេសដូចជា `$index`, `$first`, `$last`, `$even`, និង `$odd`។

```html
@for (student of students; track student.id; let idx = $index; let isLast = $last) {
  <div [class.highlight]="$even">
    #{{ idx + 1 }} — {{ student.name }}
    @if (isLast) {
      <span> (ចុងបញ្ចប់នៃបញ្ជី)</span>
    }
  </div>
}
```

---

## តារាងសង្ខេបរហ័ស

| Syntax | មុខងារ | កំណត់ចំណាំ |
| :--- | :--- | :--- |
| `@if (cond) { ... }` | បង្ហាញពេល `cond` ពិត | អាចប្រើ `@else if` និង `@else` បាន |
| `@for (item of list; track item.id)` | បង្កើតដដែលៗតាមបញ្ជី | ត្រូវតែមាន `track` ជានិច្ច |
| `@empty { ... }` | បង្ហាញជំនួសនៅក្នុង `@for` | ដំណើរការពេល `list` មាន ០ ធាតុ |
| `$index` | លេខរៀងបច្ចុប្បន្ន (ចាប់ពី 0) | មាន `$count`, `$first`, `$last` ផងដែរ |
| `$even` / `$odd` | Boolean សម្រាប់ជួរគូ/សេស | ល្អសម្រាប់ដាក់ពណ៌ឆ្លាស់គ្នាក្នុងតារាង |

---

## កំហុសឆ្គងទូទៅ និងគន្លឹះ

> **គន្លឹះ៖** ត្រូវ `track` តាមរយៈ ID ពិសេស (ដូចជា `item.id`) ជានិច្ចសម្រាប់ Object។ ប្រើ `track $index` តែសម្រាប់បញ្ជី String ឬលេខសាមញ្ញដែលមិនផ្លាស់ប្តូរប៉ុណ្ណោះ។

> **គន្លឹះ៖** ខុសពី Angular ចាស់ (`*ngIf`, `*ngFor`) អ្នក **មិនចាំបាច់** Import `CommonModule` ដើម្បីប្រើ `@if` និង `@for` ទេ។

---

## លំហាត់អនុវត្ត
1. បង្កើត `BookListComponent` ដែលមាន Array សៀវភៅ ៤ ក្បាល (`id`, `title`, `author`, `available: boolean`)។
2. បង្ហាញសៀវភៅទាំងអស់ដោយប្រើ `@for (book of books; track book.id)`។
3. នៅក្នុង Loop ប្រើ `@if (book.available)` ដើម្បីបង្ហាញពាក្យ `"មានក្នុងស្តុក"` ពណ៌បៃតង ឬ `"ត្រូវបានខ្ចី"` ពណ៌ក្រហម។
4. បន្ថែមប៊ូតុង `"សម្អាតទាំងអស់"` ដែលកំណត់ `books = []` ហើយពិនិត្យមើលថា `@empty` បង្ហាញសារ។
