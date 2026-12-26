# ០២ — Reactive Forms និង Validation (Reactive Forms & Validation)

## ពន្យល់ឱ្យងាយយល់
សម្រាប់ Inputs សាមញ្ញ `[(ngModel)]` គឺល្អប្រើ។ ប៉ុន្តែសម្រាប់ Forms ស្មុគស្មាញ (ដូចជាការចុះឈ្មោះ ការទូទាត់ប្រាក់) ដែលត្រូវការលក្ខខណ្ឌផ្ទៀងផ្ទាត់តឹងរ៉ឹង **Reactive Forms** គឺជាជម្រើសល្អបំផុត។

ជាមួយ Reactive Forms អ្នកកំណត់រចនាសម្ព័ន្ធ Form និងច្បាប់ Validation នៅក្នុង **TypeScript** ដោយប្រើ `FormBuilder` រួចភ្ជាប់វាទៅ HTML តាមរយៈ `[formGroup]` និង `formControlName`។

---

## ឧទាហរណ៍ទី ១៖ ការបង្កើត Form ដោយ `FormBuilder` និង `Validators`
Import `ReactiveFormsModule` ហើយ Inject `NonNullableFormBuilder` ដើម្បីទទួលបាន TypeScript Types ច្បាស់លាស់។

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
        <label>ឈ្មោះអ្នកប្រើប្រាស់៖</label>
        <input type="text" formControlName="username" />
        @if (form.controls.username.invalid && form.controls.username.touched) {
          <small class="error">ឈ្មោះត្រូវតែមានយ៉ាងតិច ៣ តួអក្សរ។</small>
        }
      </div>

      <div>
        <label>អ៊ីមែល៖</label>
        <input type="email" formControlName="email" />
        @if (form.controls.email.errors?.['email'] && form.controls.email.touched) {
          <small class="error">សូមបញ្ចូលអ៊ីមែលឱ្យបានត្រឹមត្រូវ។</small>
        }
      </div>

      <button type="submit" [disabled]="form.invalid">បង្កើតគណនី</button>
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
      console.log('ទិន្នន័យ Form៖', this.form.getRawValue());
      this.form.reset();
    }
  }
}
```

---

## ឧទាហរណ៍ទី ២៖ ការសរសេរ Custom Validator Function
Validator គ្រាន់តែជា Function ដែលទទួល `AbstractControl` ហើយត្រឡប់ `null` (ត្រឹមត្រូវ) ឬ Error Object (មិនត្រឹមត្រូវ)។

```typescript
// src/app/validators/no-spaces.validator.ts
import { AbstractControl, ValidationErrors } from '@angular/forms';

export function noSpacesValidator(control: AbstractControl): ValidationErrors | null {
  const value = String(control.value ?? '');
  // ត្រឡប់ Error object បើមានដកឃ្លា បើគ្មានត្រឡប់ null
  return value.includes(' ') ? { noSpaces: true } : null;
}
```

យកវាទៅប្រើក្នុង `FormBuilder` group៖

```typescript
username: ['', [Validators.required, noSpacesValidator]]
```

---

## ឧទាហរណ៍ទី ៣៖ ការតាមដានការផ្លាស់ប្តូរតម្លៃ (`valueChanges`)
អ្នកអាចតាមដានការផ្លាស់ប្តូរភ្លាមៗលើ Control ណាមួយ ឬ Form ទាំងមូលដោយប្រើ `valueChanges`។

```typescript
this.form.controls.username.valueChanges.subscribe((newValue) => {
  console.log('ឈ្មោះបានប្តូរទៅជា៖', newValue);
});
```

---

## តារាងសង្ខេបរហ័ស

| Symbol | មុខងារ |
| :--- | :--- |
| `ReactiveFormsModule` | ត្រូវ Import សម្រាប់ Reactive Forms |
| `NonNullableFormBuilder` | បង្កើត `FormGroup` និង `FormControl` ដែលមាន Type |
| `[formGroup]="form"` | ភ្ជាប់ `<form>` ទៅកាន់ `FormGroup` |
| `formControlName="email"` | ភ្ជាប់ `<input>` ទៅកាន់ Control ក្នុង Group |
| `Validators.required` / `.email` / `.minLength(n)` | ច្បាប់ផ្ទៀងផ្ទាត់ដែលមានស្រាប់ |
| `.touched` និង `.invalid` | បង្ហាញ Error តែក្រោយអ្នកប្រើប៉ះ Input |

---

## កំហុសឆ្គងទូទៅ និងគន្លឹះ

> **គន្លឹះ៖** ត្រូវពិនិត្យ `control.touched` (ឬ `dirty`) ជានិច្ចមុននឹងបង្ហាញសារ Error ដើម្បីកុំឱ្យអ្នកប្រើប្រាស់ឃើញអក្សរក្រហមមុនពេលពួកគេចាប់ផ្តើមវាយអក្សរ។

> **គន្លឹះ៖** ប្រើ `NonNullableFormBuilder` ជំនួសឱ្យ `FormBuilder` ដើម្បីឱ្យ `form.reset()` ត្រឡប់ទៅតម្លៃដើមដូចជា `''` ជំនួសឱ្យ `null`។

---

## លំហាត់អនុវត្ត
1. បង្កើត `LoginComponent` ដោយប្រើ `ReactiveFormsModule` និង `NonNullableFormBuilder`។
2. បន្ថែម `email` (`Validators.required`, `Validators.email`) និង `password` (`Validators.required`, `Validators.minLength(6)`)។
3. បង្ហាញសារ Error ច្បាស់ៗនៅខាងក្រោមវាលនីមួយៗតែពេល `.invalid && .touched` ប៉ុណ្ណោះ។
4. បិទប៊ូតុង Submit ពេល `form.invalid` ហើយ Log `form.getRawValue()` ពេល Submit។
