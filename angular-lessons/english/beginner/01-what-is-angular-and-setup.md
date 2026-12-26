# 01 — What is Angular & Setup

## In Simple Words
**Angular** is a complete web application framework built by Google using **TypeScript**. While a library only helps with one part of a website (like drawing UI), Angular gives you everything in one box: components, routing, forms, HTTP requests, and testing tools.

Think of Angular like a **fully equipped kitchen** — the stove, fridge, sink, and utensils are already organized in a standard way so teams can build large, reliable web apps quickly.

---

## Example 1: Installing the Angular CLI & Creating a Project
The **Angular CLI** (`ng`) is the command-line tool that creates projects, generates files, and runs the dev server.

```bash
# 1. Check that Node.js (v18+ or v20+) is installed
node -v

# 2. Install the Angular CLI globally
npm install -g @angular/cli

# 3. Verify the CLI version
ng version

# 4. Create a new Angular project (standalone is default in modern Angular)
ng new my-first-app

# 5. Move into the project folder and start the development server
cd my-first-app
ng serve --open
```

When `ng serve --open` finishes, your browser opens `http://localhost:4200/` and automatically reloads whenever you save a file.

---

## Example 2: Exploring `src/app/app.component.ts`
Modern Angular uses **standalone components**, which means each component declares its own dependencies without needing an `NgModule`.

```typescript
// src/app/app.component.ts
import { Component } from '@angular/core';

@Component({
  // HTML tag name used in index.html to render this component
  selector: 'app-root',
  // Modern standalone component (default in Angular 17+)
  standalone: true,
  // Inline HTML template for quick learning
  template: `
    <main class="container">
      <h1>Welcome to {{ appName }}!</h1>
      <p>Built with Angular + TypeScript.</p>
    </main>
  `,
  // Scoped CSS styles that only apply to this component
  styles: [`
    .container {
      font-family: system-ui, sans-serif;
      padding: 2rem;
    }
  `]
})
export class AppComponent {
  // Class property available inside the template via {{ appName }}
  appName = 'My First Angular App';
}
```

---

## Example 3: Bootstrapping the App in `src/main.ts`
Every Angular app starts in `main.ts`, which mounts `AppComponent` onto the page.

```typescript
// src/main.ts
import { bootstrapApplication } from '@angular/platform-browser';
import { AppComponent } from './app/app.component';
import { appConfig } from './app/app.config';

// Start the Angular application with AppComponent as the root
bootstrapApplication(AppComponent, appConfig)
  .catch((err) => console.error('App failed to start:', err));
```

---

## Quick Reference

| Command / File | Purpose |
| :--- | :--- |
| `ng new <name>` | Create a new Angular workspace and app |
| `ng serve` | Start local dev server at `http://localhost:4200` |
| `ng generate component <name>` | Create a new component (`ng g c <name>`) |
| `ng build` | Compile the app for production into `dist/` |
| `src/main.ts` | Entry point that boots `AppComponent` |
| `src/app/app.config.ts` | App-wide providers (router, HTTP, etc.) |

---

## Common Mistakes & Tips

> **Tip:** Always run `ng` commands inside your project root folder (where `angular.json` lives), not in a parent directory.

> **Tip:** Avoid editing files inside `node_modules/` or `dist/`. Your source code belongs in `src/app/`.

> **Tip:** If port `4200` is already in use, run `ng serve --port 4300` to use a different port.

---

## Mini Exercise
1. Install `@angular/cli` and create a new project called `hello-angular`.
2. Run `ng serve --open` and confirm you see the starter page at `http://localhost:4200`.
3. Open `src/app/app.component.ts` and change the `title` property to your own name, then save and watch the browser auto-refresh.
4. Run `ng generate component greeting` and inspect the 4 files created inside `src/app/greeting/`.
