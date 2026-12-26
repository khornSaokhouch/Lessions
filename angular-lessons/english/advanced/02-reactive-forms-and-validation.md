# 02 — Reactive Forms & Validation

## In Simple Words
For simple inputs, `[(ngModel)]` is great. For complex forms (registration, checkout, multi-step wizards) with strict validation rules, **Reactive Forms** are the best choice.

With Reactive Forms, you define the form structure and validation rules in **TypeScript** using `FormBuilder`, then connect them to HTML using `[formGroup]` and `formControlName`.

---

## Example 1: Building a Form with `FormBuilder` & `Validators`
Import `ReactiveFormsModule` and inject `NonNullableFormBuilder` for strict TypeScript types.

```typescript
// src/app/register/register.component.ts
import { Component, inject } from '@angular/core';
import { ReactiveFormsModule, NonNullableFormBuilder, Validators } from '@angular/forms';

@Component({
  selector: 'app-register',
  standalone: true,
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="form" (ngSubmit)="onSubmit()">
      <div>
        <label>Username:</label>
        <input type="text" formControlName="username" />
        @if (form.controls.username.invalid && form.controls.username.touched) {
          <small class="error">Username must be at least 3 characters.</small>
        }
      </div>

      <div>
        <label>Email:</label>
        <input type="email" formControlName="email" />
        @if (form.controls.email.errors?.['email'] && form.controls.email.touched) {
          <small class="error">Please enter a valid email.</small>
        }
      </div>

      <button type="submit" [disabled]="form.invalid">Create Account</button>
    </form>
  `
})
export class RegisterComponent {
  private fb = inject(NonNullableFormBuilder);

  form = this.fb.group({
    username: ['', [Validators.required, Validators.minLength(3)]],
    email: ['', [Validators.required, Validators.email]]
  });

  onSubmit(): void {
    if (this.form.valid) {
      console.log('Form Data:', this.form.getRawValue());
      this.form.reset();
    }
  }
}
```

---

## Example 2: Writing a Custom Validator Function
A validator is just a function that takes an `AbstractControl` and returns `null` (valid) or an error object (invalid).

```typescript
// src/app/validators/no-spaces.validator.ts
import { AbstractControl, ValidationErrors } from '@angular/forms';

export function noSpacesValidator(control: AbstractControl): ValidationErrors | null {
  const value = String(control.value ?? '');
  // Return error object if value contains any space, otherwise null
  return value.includes(' ') ? { noSpaces: true } : null;
}
```

Use it in your `FormBuilder` group:

```typescript
username: ['', [Validators.required, noSpacesValidator]]
```

---

## Example 3: Reacting to Value Changes
You can listen to live changes on any control or the whole form using `valueChanges`.

```typescript
this.form.controls.username.valueChanges.subscribe((newValue) => {
  console.log('Username changed to:', newValue);
});
```

---

## Quick Reference

| Symbol | Purpose |
| :--- | :--- |
| `ReactiveFormsModule` | Required import for Reactive Forms |
| `NonNullableFormBuilder` | Creates typed `FormGroup` & `FormControl` |
| `[formGroup]="form"` | Binds `<form>` to a `FormGroup` |
| `formControlName="email"` | Binds `<input>` to a control in the group |
| `Validators.required` / `.email` / `.minLength(n)` | Built-in validation rules |
| `.touched` & `.invalid` | Show errors only after user interacts |

---

## Common Mistakes & Tips

> **Tip:** Always check `control.touched` (or `dirty`) before showing error messages, so users don't see red errors before they even start typing.

> **Tip:** Use `NonNullableFormBuilder` instead of `FormBuilder` so `form.reset()` restores initial values like `''` instead of `null`.

---

## Mini Exercise
1. Create a `LoginComponent` using `ReactiveFormsModule` and `NonNullableFormBuilder`.
2. Add `email` (`Validators.required`, `Validators.email`) and `password` (`Validators.required`, `Validators.minLength(6)`).
3. Show clear error messages below each field only when `.invalid && .touched`.
4. Disable the Submit button while `form.invalid`, and log `form.getRawValue()` on submit.
