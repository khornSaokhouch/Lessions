# 04 — Forms & Two-Way Binding

## In Simple Words
In Lesson 02, we used `[value]` to send data *into* an input and `(input)` to read data *out* of it. Doing both separately gets repetitive.

**Two-way binding** (`[(ngModel)]`) combines them into a single syntax — often called **"banana in a box"** `[( )]`. When the user types in the input, your TypeScript property updates automatically; when your TypeScript code changes the property, the input updates automatically too.

---

## Example 1: Setting Up `FormsModule` & `[(ngModel)]`
To use `ngModel`, you must import `FormsModule` from `@angular/forms` in your standalone component.

```typescript
// src/app/name-editor/name-editor.component.ts
import { Component } from '@angular/core';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-name-editor',
  standalone: true,
  // Required for [(ngModel)] to work
  imports: [FormsModule],
  template: `
    <label for="nameInput">Your Name:</label>
    <input
      id="nameInput"
      type="text"
      [(ngModel)]="fullName"
      placeholder="Enter your name"
    />

    <p>Live greeting: Hello, {{ fullName || 'Guest' }}!</p>
    <button (click)="fullName = ''">Clear</button>
  `
})
export class NameEditorComponent {
  fullName = 'Bopha';
}
```

---

## Example 2: Template-Driven Form with Multiple Fields
When wrapping inputs in a `<form>`, give every `ngModel` input a `name` attribute so Angular can track it.

```typescript
// src/app/contact-form/contact-form.component.ts
import { Component } from '@angular/core';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-contact-form',
  standalone: true,
  imports: [FormsModule],
  template: `
    <!-- (ngSubmit) handles form submission without reloading the page -->
    <form (ngSubmit)="submitForm()" #contactForm="ngForm">
      <div>
        <label>Email:</label>
        <input
          type="email"
          name="email"
          [(ngModel)]="email"
          required
        />
      </div>

      <div>
        <label>Topic:</label>
        <select name="topic" [(ngModel)]="topic">
          <option value="support">Support</option>
          <option value="feedback">Feedback</option>
        </select>
      </div>

      <button type="submit" [disabled]="contactForm.invalid">
        Send Message
      </button>
    </form>

    @if (submitted) {
      <p>Thanks! We received your {{ topic }} message from {{ email }}.</p>
    }
  `
})
export class ContactFormComponent {
  email = '';
  topic = 'support';
  submitted = false;

  submitForm(): void {
    this.submitted = true;
  }
}
```

---

## Example 3: Binding Checkboxes & Radio Buttons
`[(ngModel)]` works with checkboxes (`boolean`) and radio buttons too.

```html
<label>
  <input type="checkbox" name="agree" [(ngModel)]="agreedToTerms" />
  I agree to the terms
</label>

<p>Status: {{ agreedToTerms ? 'Accepted' : 'Pending' }}</p>
```

---

## Quick Reference

| Feature | Syntax | Notes |
| :--- | :--- | :--- |
| Import module | `imports: [FormsModule]` | Needed for `ngModel` |
| Two-way binding | `[(ngModel)]="prop"` | Syncs input and TS property |
| Form submit | `(ngSubmit)="onSave()"` | Prevents full page reload |
| Form reference | `#myForm="ngForm"` | Exposes `.valid` and `.invalid` |
| Input name | `name="username"` | Required inside `<form>` tags |

---

## Common Mistakes & Tips

> **Tip:** If you put `[(ngModel)]` inside a `<form>` without a `name="..."` attribute, Angular throws an error: *"If ngModel is used within a form tag, either the name attribute must be set..."*

> **Tip:** Remember the order of brackets: square brackets outside, parentheses inside — `[(ngModel)]` ("banana in a box"), never `([ngModel])`.

---

## Mini Exercise
1. Create a `TipCalculatorComponent` and import `FormsModule`.
2. Add two numeric inputs bound with `[(ngModel)]`: `billAmount` (default `20`) and `tipPercent` (default `15`).
3. Display the calculated tip and total amount live in the template (`billAmount * (tipPercent / 100)`).
4. Add a `"Reset"` button that restores both values to their defaults.
