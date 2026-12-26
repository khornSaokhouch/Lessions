# Angular Homework (10 Problems)

Practice each lesson in order. Every problem maps 1-to-1 to the 10 lessons in this course (**4 Beginner**, **3 Intermediate**, **3 Advanced**). Check your solutions in [ANSWERS.md](ANSWERS.md) only after trying them yourself!

---

## Beginner

### Problem 1: What is Angular & Setup (Lesson 01)
**Topic:** What is Angular & Setup

**Requirements:**
1. Create a new standalone Angular project using `ng new my-angular-hw` (or use an existing Angular 17+ project).
2. Update `AppComponent` (`src/app/app.component.ts`) to define `courseTitle = 'Angular Modern Track'` and `studentName` (your name).
3. Render `courseTitle` in an `<h1>` and a welcome paragraph using `{{ studentName }}`.
4. Add inline `styles` on `@Component` to center the layout and color the heading `#dd0031`.

**Expected Output:**
The browser displays `Angular Modern Track` in Angular red (`#dd0031`) and `Hello, <your name>! Welcome to Angular.` centered on the page.

---

### Problem 2: Components & Templates (Lesson 02)
**Topic:** Components & Templates

**Requirements:**
1. Generate or create a standalone `UserCardComponent` (`selector: 'app-user-card'`).
2. Define properties: `name = 'Bopha'`, `avatarUrl = 'https://via.placeholder.com/80'`, `isOnline = true`, and `clicks = 0`.
3. Use property binding `[src]="avatarUrl"` and `[disabled]="!isOnline"` on a `"Send Message"` button.
4. Use event binding `(click)="onMessage()"` to increment `clicks` and display `Messages sent: {{ clicks }}`.

**Expected Output:**
The card shows the user's avatar, name, and `"Send Message"` button. Each click increments the displayed counter; setting `isOnline = false` disables the button.

---

### Problem 3: Control Flow (`@if` & `@for`) (Lesson 03)
**Topic:** Control Flow (`@if` & `@for`)

**Requirements:**
1. Create a `CourseListComponent` with a `showOnlyAvailable` boolean (`false` initially) and a `courses` array of objects (`{ id, title, seats }`).
2. Use `@for (course of courses; track course.id)` to render each course.
3. Inside the loop, use `@if (course.seats > 0)` to show `"Seats left: X"`, and `@else` to show `"Full"`.
4. Add an `@empty` block that displays `"No courses available."` if the array is empty.

**Expected Output:**
All courses render with either their remaining seat count or `"Full"`, and clearing the array shows `"No courses available."`.

---

### Problem 4: Forms & Two-Way Binding (Lesson 04)
**Topic:** Forms & Two-Way Binding

**Requirements:**
1. Create a `ContactQuickComponent` that imports `FormsModule`.
2. Bind `name` and `email` properties to `<input>` fields using `[(ngModel)]`.
3. Bind a `message` `<textarea>` with `[(ngModel)]`.
4. Add a `(ngSubmit)` handler `submitForm()`:
   - If any field is empty after `.trim()`, set `error = 'All fields are required.'`.
   - Otherwise, store the submitted entry in `submitted = true` and display a confirmation summary.

**Expected Output:**
Typing updates the bound preview/state immediately; submitting with blank fields shows an error, while valid submission displays `"Thank you, <name>! We will reply to <email>."`.

---

## Intermediate

### Problem 5: Inputs, Outputs & Components (Lesson 05)
**Topic:** Inputs, Outputs & Components

**Requirements:**
1. Create a child `StarRatingComponent` using modern signal `input.required<number>()` for `maxStars` and `input<string>('Rating')` for `label`.
2. Declare `rated = output<number>()` to emit the selected star value (`1` to `maxStars`).
3. Render clickable star buttons using `@for`.
4. In `AppComponent`, pass `[maxStars]="5"` and `[label]="'Course Quality'"`, listen to `(rated)="onRated($event)"`, and display the chosen rating.

**Expected Output:**
Clicking star 4 emits `4` to `AppComponent`, which displays `"Course Quality: 4 / 5"`.

---

### Problem 6: Services & Dependency Injection (Lesson 06)
**Topic:** Services & Dependency Injection

**Requirements:**
1. Create an `@Injectable({ providedIn: 'root' })` service `LoggerService` with a `logs: string[] = []` array and methods `add(msg: string)` (prepends timestamp) and `clear()`.
2. Create a component that injects `LoggerService` using `inject(LoggerService)`.
3. Add an input + `"Log Action"` button that calls `logger.add(...)` and a `"Clear"` button that calls `logger.clear()`.
4. Render all log entries with `@for`.

**Expected Output:**
Clicking `"Log Action"` adds timestamped messages to the shared service list; `"Clear"` empties the list.

---

### Problem 7: Routing & HttpClient (Lesson 07)
**Topic:** Routing & HttpClient

**Requirements:**
1. Configure `provideRouter(routes)` and `provideHttpClient()` in `app.config.ts` with routes:
   - `''` → `HomeComponent`
   - `'posts'` → `PostsComponent`
2. Add a navigation bar in `AppComponent` with `routerLink="/"` and `routerLink="/posts"` plus `<router-outlet />`.
3. In `PostsComponent`, inject `HttpClient` (`inject(HttpClient)`), fetch `https://jsonplaceholder.typicode.com/posts?_limit=5` inside `ngOnInit()`, and display the post titles with loading state.

**Expected Output:**
Clicking `"Posts"` navigates to `/posts` without a page reload, shows `"Loading posts..."`, and then renders 5 post titles from the API.

---

## Advanced

### Problem 8: Signals & Computed (Lesson 08)
**Topic:** Signals & Computed

**Requirements:**
1. Create a `CartSignalsComponent` using `signal()` and `computed()`.
2. Create a writable signal `items = signal<{ id: number; name: string; price: number; qty: number }[]>([...])` with at least 2 items.
3. Create `totalItems = computed(...)` and `totalPrice = computed(...)`.
4. Add methods `increaseQty(id: number)` and `decreaseQty(id: number)` (minimum `0`, removing or keeping at `0`) using `this.items.update(...)`.
5. Use `effect(() => ...)` to log the updated `totalPrice()` to the console whenever it changes.

**Expected Output:**
Clicking `+` or `-` updates the item quantity, recalculates `totalItems` and `totalPrice` automatically, and logs the new total in the console.

---

### Problem 9: Reactive Forms & Validation (Lesson 09)
**Topic:** Reactive Forms & Validation

**Requirements:**
1. Create a `RegisterFormComponent` importing `ReactiveFormsModule`.
2. Build a `FormGroup` with:
   - `username`: `Validators.required`, `Validators.minLength(3)`
   - `email`: `Validators.required`, `Validators.email`
   - `password`: `Validators.required`, `Validators.minLength(6)`
3. Show specific validation error messages when a control is `invalid && touched`.
4. Disable the `"Register"` button when `form.invalid` and log `form.value` on submit.

**Expected Output:**
The submit button remains disabled until all 3 fields pass validation; touching and leaving an invalid field displays its specific error message.

---

### Problem 10: Final Project Extension — Notes App (Lesson 10)
**Topic:** Final Project: Notes App

**Requirements:**
Extend the Notes App (Signals + Service + Reactive Forms) by adding **Pinned Notes & Search Filtering**:
1. Update the `Note` interface to `{ id: number; title: string; content: string; pinned: boolean; updatedAt: string }`.
2. In `NotesService`, store `notes = signal<Note[]>([])` and `searchQuery = signal('')`.
3. Create a `filteredNotes = computed(...)` signal that filters by `searchQuery()` (matching `title` or `content`) and sorts **pinned notes first**.
4. Add `togglePin(id: number)` in `NotesService` and a `"Pin"` / `"Unpin"` button on each note card.

**Expected Output:**
Users can search notes in real time and pin/unpin notes so pinned notes always appear at the top of the list.
