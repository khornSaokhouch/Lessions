# 03 — Final Project: Notes App

## In Simple Words
Let's put everything you learned together! In this final project, you will build a **Notes App** using:
- **Signals & Computed** for reactive state and search filtering
- **A Service** (`NotesService`) with `localStorage` persistence
- **Parent/Child Components** (`NoteCardComponent` with `input()` and `output()`)
- **Reactive Forms** for adding validated notes
- **Control Flow** (`@for`, `@if`, `@empty`)

---

## Step 1: Create the `NotesService` with Signals
This service manages the list of notes, search query, and `localStorage` syncing.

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

  // Load initial notes from localStorage
  notes = signal<Note[]>(this.loadFromStorage());
  searchQuery = signal('');

  // Automatically filters notes whenever notes() or searchQuery() changes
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

## Step 2: Create the Reusable `NoteCardComponent`
This child component displays a single note and emits its `id` when deleted.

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
        <button (click)="remove.emit(note().id)">Delete</button>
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

## Step 3: Build `AppComponent` with Search & Reactive Form
Now connect `NotesService`, `NoteCardComponent`, and a `ReactiveFormsModule` form in `AppComponent`.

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
      <h1>My Notes ({{ notesService.filteredNotes().length }})</h1>

      <!-- Search input updates signal -->
      <input
        type="search"
        placeholder="Search notes..."
        (input)="onSearch($event)"
      />

      <!-- Add Note Form -->
      <form [formGroup]="noteForm" (ngSubmit)="createNote()">
        <input type="text" formControlName="title" placeholder="Note title" />
        <textarea formControlName="content" placeholder="Write something..."></textarea>
        <button type="submit" [disabled]="noteForm.invalid">Add Note</button>
      </form>

      <!-- Notes List -->
      <section class="grid">
        @for (item of notesService.filteredNotes(); track item.id) {
          <app-note-card
            [note]="item"
            (remove)="notesService.deleteNote($event)"
          />
        } @empty {
          <p>No notes found. Create your first note above!</p>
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

## Quick Reference

| Layer | File | Responsibility |
| :--- | :--- | :--- |
| State & Storage | `notes.service.ts` | `signal()`, `computed()`, `effect()` + `localStorage` |
| UI Item | `note-card.component.ts` | `input.required<Note>()` + `output<number>()` |
| Main Page | `app.component.ts` | `ReactiveFormsModule`, search, `@for` / `@empty` |

---

## Common Mistakes & Tips

> **Tip:** Wrapping `JSON.parse()` in a `try/catch` inside `loadFromStorage()` protects your app if `localStorage` ever contains corrupted data.

> **Tip:** Keep `filteredNotes` as a `computed()` signal instead of a separate array — you never have to remember to re-filter manually when adding or deleting a note!

---

## Mini Exercise
1. Build the 3 files above in a fresh Angular project and run `ng serve`.
2. Add 3 notes, refresh the browser, and verify they persist via `localStorage`.
3. Add a `color` or `category` dropdown (`Work`, `Personal`, `Study`) to `noteForm` and display it as a badge inside `NoteCardComponent`.
4. Add a `"Clear All Notes"` button that confirms with the user and resets `notesService.notes.set([])`.
