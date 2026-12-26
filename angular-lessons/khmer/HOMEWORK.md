# លំហាត់ Angular (១០ លំហាត់)

ហ្វឹកហាត់មេរៀននីមួយៗតាមលំដាប់។ លំហាត់នីមួយៗត្រូវគ្នា 1-to-1 ជាមួយមេរៀនទាំង ១០ ក្នុងវគ្គសិក្សានេះ (**កម្រិតដំបូង ៤**, **កម្រិតមធ្យម ៣**, **កម្រិតខ្ពស់ ៣**)។ សូមព្យាយាមដោះស្រាយដោយខ្លួនឯងជាមុន មុនពេលពិនិត្យចម្លើយនៅក្នុង [ANSWERS.md](ANSWERS.md)។

---

## កម្រិតដំបូង (Beginner)

### លំហាត់ទី ១៖ តើ Angular ជាអ្វី និងការដំឡើង (មេរៀនទី ០១)
**ប្រធានបទ៖** តើ Angular ជាអ្វី និងការដំឡើង

**តម្រូវការ៖**
1. បង្កើតគម្រោង Angular standalone ថ្មីដោយប្រើ `ng new my-angular-hw` (ឬប្រើគម្រោង Angular 17+ ដែលមានស្រាប់)។
2. កែប្រែ `AppComponent` (`src/app/app.component.ts`) ដើម្បីកំណត់ `courseTitle = 'Angular Modern Track'` និង `studentName` (ឈ្មោះរបស់អ្នក)។
3. បង្ហាញ `courseTitle` ក្នុង `<h1>` និងកថាខណ្ឌស្វាគមន៍ដោយប្រើ `{{ studentName }}`។
4. បន្ថែម `styles` ក្នុង `@Component` ដើម្បីតម្រឹមអក្សរនៅកណ្តាល និងដាក់ពណ៌ `#dd0031` លើ `<h1>`។

**លទ្ធផលរំពឹងទុក៖**
Browser បង្ហាញ `Angular Modern Track` ពណ៌ក្រហម Angular (`#dd0031`) និង `Hello, <ឈ្មោះរបស់អ្នក>! Welcome to Angular.` នៅកណ្តាលទំព័រ។

---

### លំហាត់ទី ២៖ Components និង Templates (មេរៀនទី ០២)
**ប្រធានបទ៖** Components និង Templates

**តម្រូវការ៖**
1. បង្កើត standalone `UserCardComponent` (`selector: 'app-user-card'`)។
2. កំណត់ properties៖ `name = 'Bopha'`, `avatarUrl = 'https://via.placeholder.com/80'`, `isOnline = true`, និង `clicks = 0`។
3. ប្រើ property binding `[src]="avatarUrl"` និង `[disabled]="!isOnline"` លើប៊ូតុង `"Send Message"`។
4. ប្រើ event binding `(click)="onMessage()"` ដើម្បីបង្កើន `clicks` និងបង្ហាញ `Messages sent: {{ clicks }}`។

**លទ្ធផលរំពឹងទុក៖**
Card បង្ហាញរូបភាព ឈ្មោះ និងប៊ូតុង `"Send Message"`។ ការចុចម្តងៗបង្កើនលេខរាប់; ការកំណត់ `isOnline = false` នឹងបិទប៊ូតុងមិនឱ្យចុចបាន។

---

### លំហាត់ទី ៣៖ Control Flow (`@if` និង `@for`) (មេរៀនទី ០៣)
**ប្រធានបទ៖** Control Flow (`@if` & `@for`)

**តម្រូវការ៖**
1. បង្កើត `CourseListComponent` ដែលមាន array `courses` (`{ id, title, seats }`)។
2. ប្រើ `@for (course of courses; track course.id)` ដើម្បីបង្ហាញវគ្គសិក្សានីមួយៗ។
3. ក្នុង loop ប្រើ `@if (course.seats > 0)` ដើម្បីបង្ហាញ `"Seats left: X"` និង `@else` ដើម្បីបង្ហាញ `"Full"`។
4. បន្ថែម `@empty` ដែលបង្ហាញ `"No courses available."` បើ array ទទេ។

**លទ្ធផលរំពឹងទុក៖**
វគ្គសិក្សាទាំងអស់បង្ហាញចំនួនកៅអីនៅសល់ ឬ `"Full"` ហើយបើ array ទទេ វាបង្ហាញ `"No courses available."`។

---

### លំហាត់ទី ៤៖ Forms និង Two-Way Binding (មេរៀនទី ០៤)
**ប្រធានបទ៖** Forms និង Two-Way Binding

**តម្រូវការ៖**
1. បង្កើត `ContactQuickComponent` ដែល import `FormsModule`។
2. ភ្ជាប់ `name` និង `email` ទៅ `<input>` ដោយប្រើ `[(ngModel)]`។
3. ភ្ជាប់ `message` ទៅ `<textarea>` ដោយប្រើ `[(ngModel)]`។
4. បន្ថែម `(ngSubmit)="submitForm()"`៖
   - បើប្រអប់ណាមួយទទេបន្ទាប់ពី `.trim()` កំណត់ `error = 'All fields are required.'`។
   - បើត្រឹមត្រូវ កំណត់ `submitted = true` និងបង្ហាញសារបញ្ជាក់។

**លទ្ធផលរំពឹងទុក៖**
ការបញ្ជូនទម្រង់ទទេបង្ហាញសារកំហុស; ការបញ្ជូនត្រឹមត្រូវបង្ហាញ `"Thank you, <name>! We will reply to <email>."`។

---

## កម្រិតមធ្យម (Intermediate)

### លំហាត់ទី ៥៖ Inputs, Outputs និង Components (មេរៀនទី ០៥)
**ប្រធានបទ៖** Inputs, Outputs និង Components

**តម្រូវការ៖**
1. បង្កើត `StarRatingComponent` ដោយប្រើ `input.required<number>()` សម្រាប់ `maxStars` និង `input<string>('Rating')` សម្រាប់ `label`។
2. ប្រកាស `rated = output<number>()` ដើម្បី emit តម្លៃផ្កាយដែលបានជ្រើស (`1` ដល់ `maxStars`)។
3. បង្ហាញប៊ូតុងផ្កាយដោយប្រើ `@for`។
4. ក្នុង `AppComponent` បញ្ជូន `[maxStars]="5"` និង `[label]="'Course Quality'"` ស្តាប់ `(rated)="onRated($event)"` និងបង្ហាញពិន្ទុ។

**លទ្ធផលរំពឹងទុក៖**
ការចុចផ្កាយទី ៤ emit លេខ `4` ទៅ `AppComponent` ដែលបង្ហាញ `"Course Quality: 4 / 5"`។

---

### លំហាត់ទី ៦៖ Services និង Dependency Injection (មេរៀនទី ០៦)
**ប្រធានបទ៖** Services និង Dependency Injection

**តម្រូវការ៖**
1. បង្កើត `@Injectable({ providedIn: 'root' })` service `LoggerService` ដែលមាន `logs: string[] = []`, `add(msg: string)` (បន្ថែមម៉ោង), និង `clear()`។
2. បង្កើត component ដែល inject `LoggerService` ដោយប្រើ `inject(LoggerService)`។
3. បន្ថែម input + ប៊ូតុង `"Log Action"` ដែលហៅ `logger.add(...)` និងប៊ូតុង `"Clear"` ដែលហៅ `logger.clear()`។
4. បង្ហាញបញ្ជី log ទាំងអស់ដោយប្រើ `@for`។

**លទ្ធផលរំពឹងទុក៖**
ការចុច `"Log Action"` បន្ថែមសារមានម៉ោងទៅក្នុងបញ្ជី; `"Clear"` លុបបញ្ជីទាំងមូល។

---

### លំហាត់ទី ៧៖ Routing និង HttpClient (មេរៀនទី ០៧)
**ប្រធានបទ៖** Routing និង HttpClient

**តម្រូវការ៖**
1. កំណត់ `provideRouter(routes)` និង `provideHttpClient()` ក្នុង `app.config.ts` ជាមួយ route៖
   - `''` → `HomeComponent`
   - `'posts'` → `PostsComponent`
2. បន្ថែម navigation bar ក្នុង `AppComponent` ជាមួយ `routerLink="/"` និង `routerLink="/posts"` និង `<router-outlet />`។
3. ក្នុង `PostsComponent` inject `HttpClient` (`inject(HttpClient)`), ទាញ `https://jsonplaceholder.typicode.com/posts?_limit=5` ក្នុង `ngOnInit()`, និងបង្ហាញចំណងជើងអត្ថបទជាមួយស្ថានភាព loading។

**លទ្ធផលរំពឹងទុក៖**
ការចុច `"Posts"` ប្តូរទៅ `/posts` ដោយមិន reload ទំព័រ, បង្ហាញ `"Loading posts..."`, រួចបង្ហាញចំណងជើងអត្ថបទ ៥ ពី API។

---

## កម្រិតខ្ពស់ (Advanced)

### លំហាត់ទី ៨៖ Signals និង Computed (មេរៀនទី ០៨)
**ប្រធានបទ៖** Signals និង Computed

**តម្រូវការ៖**
1. បង្កើត `CartSignalsComponent` ដោយប្រើ `signal()` និង `computed()`។
2. បង្កើត signal `items = signal<CartItem[]>([...])` ដែលមានទំនិញយ៉ាងតិច ២។
3. បង្កើត `totalItems = computed(...)` និង `totalPrice = computed(...)`។
4. បន្ថែម `increaseQty(id: number)` និង `decreaseQty(id: number)` ដោយប្រើ `this.items.update(...)`។
5. ប្រើ `effect(() => ...)` ដើម្បី log `totalPrice()` ទៅ console រាល់ពេលតម្លៃសរុបផ្លាស់ប្តូរ។

**លទ្ធផលរំពឹងទុក៖**
ការចុច `+` ឬ `-` ផ្លាស់ប្តូរបរិមាណ គណនា `totalItems` និង `totalPrice` ដោយស្វ័យប្រវត្តិ និង log តម្លៃថ្មីក្នុង console។

---

### លំហាត់ទី ៩៖ Reactive Forms និង Validation (មេរៀនទី ០៩)
**ប្រធានបទ៖** Reactive Forms និង Validation

**តម្រូវការ៖**
1. បង្កើត `RegisterFormComponent` ដែល import `ReactiveFormsModule`។
2. បង្កើត `FormGroup` ដែលមាន៖
   - `username`: `Validators.required`, `Validators.minLength(3)`
   - `email`: `Validators.required`, `Validators.email`
   - `password`: `Validators.required`, `Validators.minLength(6)`
3. បង្ហាញសារកំហុសជាក់លាក់ពេល control មាន `invalid && touched`។
4. បិទប៊ូតុង `"Register"` ពេល `form.invalid` និង log `form.value` ពេល submit។

**លទ្ធផលរំពឹងទុក៖**
ប៊ូតុង submit មិនអាចចុចបានរហូតដល់ទិន្នន័យទាំង ៣ ត្រឹមត្រូវតាម validation; ការចុចចូលហើយចេញពីប្រអប់មិនត្រឹមត្រូវនឹងបង្ហាញសារកំហុស។

---

### លំហាត់ទី ១០៖ ពង្រីកគម្រោងចុងក្រោយ — Notes App (មេរៀនទី ១០)
**ប្រធានបទ៖** គម្រោងចុងក្រោយ៖ Notes App

**តម្រូវការ៖**
ពង្រីក Notes App (Signals + Service) ដោយបន្ថែម **ការ Pin កំណត់ចំណាំ និងការស្វែងរក (Search)**៖
1. កំណត់ interface `Note` ជា `{ id: number; title: string; content: string; pinned: boolean; updatedAt: string }`។
2. ក្នុង `NotesService` រក្សាទុក `notes = signal<Note[]>([])` និង `searchQuery = signal('')`។
3. បង្កើត `filteredNotes = computed(...)` ដែលច្រោះតាម `searchQuery()` និងតម្រៀប **កំណត់ចំណាំដែល Pin នៅខាងលើគេ**។
4. បន្ថែម `togglePin(id: number)` ក្នុង `NotesService` និងប៊ូតុង `"Pin"` / `"Unpin"` លើកំណត់ចំណាំនីមួយៗ។

**លទ្ធផលរំពឹងទុក៖**
អ្នកប្រើប្រាស់អាចស្វែងរកកំណត់ចំណាំភ្លាមៗ និង Pin/Unpin កំណត់ចំណាំឱ្យនៅខាងលើបញ្ជីជានិច្ច។
