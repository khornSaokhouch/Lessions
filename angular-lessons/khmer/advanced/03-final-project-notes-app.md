# ០៣ — គម្រោងចុងក្រោយ៖ កម្មវិធីកំណត់ត្រា (Notes App)

## ពន្យល់ឱ្យងាយយល់
សូមយកអ្វីគ្រប់យ៉ាងដែលអ្នកបានរៀនមកផ្គុំចូលគ្នា! នៅក្នុងគម្រោងចុងក្រោយនេះ អ្នកនឹងបង្កើត **Notes App** ដោយប្រើប្រាស់៖
- **Signals & Computed** សម្រាប់ Reactive state និងការស្វែងរក (Search filtering)
- **Service** (`NotesService`) ជាមួយការរក្សាទុកក្នុង `localStorage`
- **Parent/Child Components** (`NoteCardComponent` ជាមួយ `input()` និង `output()`)
- **Reactive Forms** សម្រាប់បន្ថែមកំណត់ត្រាដែលមាន Validation
- **Control Flow** (`@for`, `@if`, `@empty`)

---

## ជំហានទី ១៖ បង្កើត `NotesService` ជាមួយ Signals
Service នេះគ្រប់គ្រងបញ្ជីកំណត់ត្រា ពាក្យស្វែងរក និងការរក្សាទុកក្នុង `localStorage`។

```typescript
// src/app/services/notes.service.ts
import { Injectable, computed, effect, signal } from '@angular/core';

export interface Note {
  id: number;
  title: string;
  content: string;
  createdAt: string;
}

@Injectable({ providedIn: 'root' })
export class NotesService {
  private readonly STORAGE_KEY = 'angular_notes_app';

  // ទាញយកកំណត់ត្រាដំបូងពី localStorage
  notes = signal<Note[]>(this.loadFromStorage());
  searchQuery = signal('');

  // ច្រោះកំណត់ត្រាដោយស្វ័យប្រវត្តិពេល notes() ឬ searchQuery() ផ្លាស់ប្តូរ
  filteredNotes = computed(() => {
    const q = this.searchQuery().toLowerCase().trim();
    if (!q) return this.notes();
    return this.notes().filter(
      (n) =>
        n.title.toLowerCase().includes(q) ||
        n.content.toLowerCase().includes(q)
    );
  });

  constructor() {
    effect(() => {
      localStorage.setItem(this.STORAGE_KEY, JSON.stringify(this.notes()));
    });
  }

  addNote(title: string, content: string): void {
    const newNote: Note = {
      id: Date.now(),
      title,
      content,
      createdAt: new Date().toLocaleDateString()
    };
    this.notes.update((list) => [newNote, ...list]);
  }

  deleteNote(id: number): void {
    this.notes.update((list) => list.filter((n) => n.id !== id));
  }

  private loadFromStorage(): Note[] {
    const raw = localStorage.getItem(this.STORAGE_KEY);
    return raw ? JSON.parse(raw) : [];
  }
}
```

---

## ជំហានទី ២៖ បង្កើត `NoteCardComponent` ដែលអាចប្រើឡើងវិញបាន
Child Component នេះបង្ហាញកំណត់ត្រាមួយ និងបញ្ចេញ `id` របស់វាពេលចុចលុប។

```typescript
// src/app/components/note-card.component.ts
import { Component, input, output } from '@angular/core';
import { Note } from '../services/notes.service';

@Component({
  selector: 'app-note-card',
  standalone: true,
  template: `
    <article class="note-card">
      <h3>{{ note().title }}</h3>
      <p>{{ note().content }}</p>
      <footer>
        <small>{{ note().createdAt }}</small>
        <button (click)="remove.emit(note().id)">លុប</button>
      </footer>
    </article>
  `
})
export class NoteCardComponent {
  note = input.required<Note>();
  remove = output<number>();
}
```

---

## ជំហានទី ៣៖ បង្កើត `AppComponent` ជាមួយ Search និង Reactive Form
ឥឡូវភ្ជាប់ `NotesService`, `NoteCardComponent`, និង `ReactiveFormsModule` នៅក្នុង `AppComponent`។

```typescript
// src/app/app.component.ts
import { Component, inject } from '@angular/core';
import { ReactiveFormsModule, NonNullableFormBuilder, Validators } from '@angular/forms';
import { NotesService } from './services/notes.service';
import { NoteCardComponent } from './components/note-card.component';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [ReactiveFormsModule, NoteCardComponent],
  template: `
    <main class="container">
      <h1>កំណត់ត្រារបស់ខ្ញុំ ({{ notesService.filteredNotes().length }})</h1>

      <!-- ប្រអប់ស្វែងរកកែប្រែ Signal -->
      <input
        type="search"
        placeholder="ស្វែងរកកំណត់ត្រា..."
        (input)="onSearch($event)"
      />

      <!-- Form បន្ថែមកំណត់ត្រា -->
      <form [formGroup]="noteForm" (ngSubmit)="createNote()">
        <input type="text" formControlName="title" placeholder="ចំណងជើង" />
        <textarea formControlName="content" placeholder="សរសេរខ្លឹមសារ..."></textarea>
        <button type="submit" [disabled]="noteForm.invalid">បន្ថែមកំណត់ត្រា</button>
      </form>

      <!-- បញ្ជីកំណត់ត្រា -->
      <section class="grid">
        @for (item of notesService.filteredNotes(); track item.id) {
          <app-note-card
            [note]="item"
            (remove)="notesService.deleteNote($event)"
          />
        } @empty {
          <p>រកមិនឃើញកំណត់ត្រាទេ។ សូមបង្កើតកំណត់ត្រាដំបូងខាងលើ!</p>
        }
      </section>
    </main>
  `
})
export class AppComponent {
  protected notesService = inject(NotesService);
  private fb = inject(NonNullableFormBuilder);

  noteForm = this.fb.group({
    title: ['', [Validators.required, Validators.minLength(2)]],
    content: ['', [Validators.required]]
  });

  onSearch(event: Event): void {
    const value = (event.target as HTMLInputElement).value;
    this.notesService.searchQuery.set(value);
  }

  createNote(): void {
    if (this.noteForm.valid) {
      const { title, content } = this.noteForm.getRawValue();
      this.notesService.addNote(title, content);
      this.noteForm.reset();
    }
  }
}
```

---

## តារាងសង្ខេបរហ័ស

| ស្រទាប់ | File | តួនាទី |
| :--- | :--- | :--- |
| State & Storage | `notes.service.ts` | `signal()`, `computed()`, `effect()` + `localStorage` |
| UI Item | `note-card.component.ts` | `input.required<Note>()` + `output<number>()` |
| Main Page | `app.component.ts` | `ReactiveFormsModule`, ស្វែងរក, `@for` / `@empty` |

---

## កំហុសឆ្គងទូទៅ និងគន្លឹះ

> **គន្លឹះ៖** ការដាក់ `JSON.parse()` នៅក្នុង `try/catch` ក្នុង `loadFromStorage()` ជួយការពារកម្មវិធីកុំឱ្យគាំង ប្រសិនបើទិន្នន័យក្នុង `localStorage` ខូច។

> **គន្លឹះ៖** រក្សា `filteredNotes` ជា `computed()` signal ជំនួសឱ្យ Array ដាច់ដោយឡែក — អ្នកមិនចាំបាច់ចងចាំ Filter ឡើងវិញដោយដៃពេលបន្ថែម ឬលុបកំណត់ត្រាឡើយ!

---

## លំហាត់អនុវត្ត
1. បង្កើត Files ទាំង ៣ ខាងលើនៅក្នុងគម្រោង Angular ថ្មី រួចដំណើរការ `ng serve`។
2. បន្ថែមកំណត់ត្រា ៣ រួច Refresh Browser ដើម្បីពិនិត្យថាទិន្នន័យនៅរក្សាទុកក្នុង `localStorage`។
3. បន្ថែម Dropdown `category` (`Work`, `Personal`, `Study`) ទៅក្នុង `noteForm` ហើយបង្ហាញវាជា Badge នៅក្នុង `NoteCardComponent`។
4. បន្ថែមប៊ូតុង `"លុបទាំងអស់"` ដែលសួរបញ្ជាក់អ្នកប្រើប្រាស់ ហើយកំណត់ `notesService.notes.set([])`។
