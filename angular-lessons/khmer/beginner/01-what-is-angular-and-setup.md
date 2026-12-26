# ០១ — តើ Angular ជាអ្វី និងការដំឡើង (What is Angular & Setup)

## ពន្យល់ឱ្យងាយយល់
**Angular** គឺជា Web Application Framework ពេញលេញមួយដែលបង្កើតឡើងដោយ Google ដោយប្រើប្រាស់ **TypeScript**។ ខុសពី Library ធម្មតាដែលជួយតែផ្នែក UI មួយមុខ Angular ផ្តល់ឱ្យអ្នកនូវអ្វីៗគ្រប់យ៉ាងនៅក្នុងកញ្ចប់តែមួយ៖ Components, Routing, Forms, HTTP Requests និងឧបករណ៍សាកល្បង (Testing)។

សូមស្រមៃថា Angular ដូចជា **ផ្ទះបាយដែលមានឧបករណ៍គ្រប់មុខ** — ចង្ក្រាន ទូទឹកកក និងសម្ភារៈផ្សេងៗត្រូវបានរៀបចំតាមស្តង់ដាររួចជាស្រេច ដើម្បីឱ្យក្រុមអ្នកអភិវឌ្ឍន៍អាចសាងសង់កម្មវិធីធំៗបានយ៉ាងឆាប់រហ័ស និងមានរបៀបរៀបរយ។

---

## ឧទាហរណ៍ទី ១៖ ការដំឡើង Angular CLI និងបង្កើតគម្រោងថ្មី
**Angular CLI** (`ng`) គឺជាឧបករណ៍ Command-line សម្រាប់បង្កើតគម្រោង បង្កើត File និងបើក Server អភិវឌ្ឍន៍។

```bash
# ១. ពិនិត្យមើលថា Node.js (v18+ ឬ v20+) ត្រូវបានដំឡើងរួចហើយ
node -v

# ២. ដំឡើង Angular CLI ជាលក្ខណៈ Global
npm install -g @angular/cli

# ៣. ពិនិត្យមើលកំណែរបស់ Angular CLI
ng version

# ៤. បង្កើតគម្រោង Angular ថ្មី (Standalone ជាលំនាំដើមក្នុង Angular សម័យថ្មី)
ng new my-first-app

# ៥. ចូលទៅកាន់ថតគម្រោង រួចបើក Development Server
cd my-first-app
ng serve --open
```

ពេល `ng serve --open` ដំណើរការចប់ Browser របស់អ្នកនឹងបើក `http://localhost:4200/` ហើយវានឹង Refresh ដោយស្វ័យប្រវត្តិរាល់ពេលអ្នករក្សាទុក File។

---

## ឧទាហរណ៍ទី ២៖ ស្វែងយល់ពី `src/app/app.component.ts`
Angular សម័យថ្មីប្រើ **Standalone Components** ដែលមានន័យថា Component នីមួយៗអាចគ្រប់គ្រង Dependencies ដោយខ្លួនឯង មិនចាំបាច់មាន `NgModule` ទេ។

```typescript
// src/app/app.component.ts
import { Component } from '@angular/core';

@Component({
  // ឈ្មោះ HTML tag ដែលប្រើក្នុង index.html ដើម្បីបង្ហាញ Component នេះ
  selector: 'app-root',
  // Standalone component (លំនាំដើមក្នុង Angular 17+)
  standalone: true,
  // កូដ HTML Template នៅខាងក្នុងផ្ទាល់
  template: `
    <main class="container">
      <h1>សូមស្វាគមន៍មកកាន់ {{ appName }}!</h1>
      <p>បង្កើតឡើងដោយ Angular + TypeScript។</p>
    </main>
  `,
  // CSS សម្រាប់តែ Component នេះប៉ុណ្ណោះ
  styles: [`
    .container {
      font-family: system-ui, sans-serif;
      padding: 2rem;
    }
  `]
})
export class AppComponent {
  // អថេររបស់ Class ដែលអាចយកទៅបង្ហាញក្នុង Template តាមរយៈ {{ appName }}
  appName = 'កម្មវិធី Angular ដំបូងរបស់ខ្ញុំ';
}
```

---

## ឧទាហរណ៍ទី ៣៖ ការចាប់ផ្តើមកម្មវិធីក្នុង `src/main.ts`
រាល់កម្មវិធី Angular ទាំងអស់ចាប់ផ្តើមដំណើរការពី `main.ts` ដែលភ្ជាប់ `AppComponent` ទៅលើទំព័រ Web។

```typescript
// src/main.ts
import { bootstrapApplication } from '@angular/platform-browser';
import { AppComponent } from './app/app.component';
import { appConfig } from './app/app.config';

// ចាប់ផ្តើមកម្មវិធី Angular ដោយយក AppComponent ជា Component មេ
bootstrapApplication(AppComponent, appConfig)
  .catch((err) => console.error('ការចាប់ផ្តើមកម្មវិធីមានបញ្ហា៖', err));
```

---

## តារាងសង្ខេបរហ័ស

| ពាក្យបញ្ជា / File | មុខងារ |
| :--- | :--- |
| `ng new <name>` | បង្កើតគម្រោង Angular ថ្មី |
| `ng serve` | បើក Local Dev Server នៅ `http://localhost:4200` |
| `ng generate component <name>` | បង្កើត Component ថ្មី (`ng g c <name>`) |
| `ng build` | Compile កម្មវិធីសម្រាប់ Production ដាក់ក្នុង `dist/` |
| `src/main.ts` | ចំណុចចាប់ផ្តើមដែល Boot `AppComponent` |
| `src/app/app.config.ts` | កន្លែងកំណត់ Providers ទូទាំងកម្មវិធី (Router, HTTP...) |

---

## កំហុសឆ្គងទូទៅ និងគន្លឹះ

> **គន្លឹះ៖** ត្រូវដំណើរការពាក្យបញ្ជា `ng` នៅក្នុងថតគម្រោងជានិច្ច (កន្លែងដែលមាន File `angular.json`) កុំដំណើរការនៅថតខាងក្រៅ។

> **គន្លឹះ៖** ជៀសវាងការកែប្រែ File នៅក្នុង `node_modules/` ឬ `dist/`។ កូដរបស់អ្នកត្រូវសរសេរនៅក្នុង `src/app/`។

> **គន្លឹះ៖** ប្រសិនបើ Port `4200` កំពុងជាប់រវល់ អ្នកអាចប្តូរ Port ដោយប្រើ `ng serve --port 4300`។

---

## លំហាត់អនុវត្ត
1. ដំឡើង `@angular/cli` ហើយបង្កើតគម្រោងថ្មីមួយឈ្មោះថា `hello-angular`។
2. ដំណើរការ `ng serve --open` ហើយពិនិត្យមើលថា Browser បើកទំព័រដំបូងនៅ `http://localhost:4200`។
3. បើក File `src/app/app.component.ts` រួចប្តូរអថេរ `title` ទៅជាឈ្មោះរបស់អ្នក ហើយ Save ដើម្បីមើលវា Refresh ដោយស្វ័យប្រវត្តិ។
4. ដំណើរការពាក្យបញ្ជា `ng generate component greeting` ហើយពិនិត្យមើល File ទាំង ៤ ដែលត្រូវបានបង្កើតនៅក្នុង `src/app/greeting/`។
