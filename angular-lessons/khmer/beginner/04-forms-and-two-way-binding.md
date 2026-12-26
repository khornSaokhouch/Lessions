# ០៤ — Forms និង Two-Way Binding (Forms & Two-Way Binding)

## ពន្យល់ឱ្យងាយយល់
ក្នុងមេរៀនទី ០២ យើងបានប្រើ `[value]` ដើម្បីបញ្ជូនទិន្នន័យ *ចូល* ទៅ Input និង `(input)` ដើម្បីអានទិន្នន័យ *ចេញ* ពីវា។ ការធ្វើទាំងពីរដាច់ដោយឡែកពីគ្នាអាចសាំញ៉ាំបន្តិច។

**Two-way binding** (`[(ngModel)]`) បញ្ចូលគ្នានូវទិសដៅទាំងពីរទៅជា Syntax តែមួយ — គេនិយមហៅថា **"ចេកក្នុងប្រអប់" (banana in a box)** `[( )]`។ ពេលអ្នកប្រើប្រាស់វាយអក្សរក្នុង Input អថេរ TypeScript នឹងផ្លាស់ប្តូរដោយស្វ័យប្រវត្តិ; ហើយពេលកូដ TypeScript ប្តូរអថេរ Input ក៏ប្តូរតាមដែរ។

---

## ឧទាហរណ៍ទី ១៖ ការដំឡើង `FormsModule` និង `[(ngModel)]`
ដើម្បីប្រើ `ngModel` អ្នកត្រូវតែ Import `FormsModule` ពី `@angular/forms` នៅក្នុង Standalone Component របស់អ្នក។

```typescript
// src/app/name-editor/name-editor.component.ts
import { Component } from '@angular/core';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-name-editor',
  standalone: true,
  // ចាំបាច់ត្រូវមានសម្រាប់ [(ngModel)]
  imports: [FormsModule],
  template: `
    <label for="nameInput">ឈ្មោះរបស់អ្នក៖</label>
    <input
      id="nameInput"
      type="text"
      [(ngModel)]="fullName"
      placeholder="បញ្ចូលឈ្មោះរបស់អ្នក"
    />

    <p>សួស្តី៖ {{ fullName || 'ភ្ញៀវ' }}!</p>
    <button (click)="fullName = ''">សម្អាត</button>
  `
})
export class NameEditorComponent {
  fullName = 'បុប្ផា';
}
```

---

## ឧទាហរណ៍ទី ២៖ Template-Driven Form ដែលមានវាលច្រើន
ពេលដាក់ Inputs នៅក្នុង `<form>` ត្រូវដាក់ `name` Attribute ឱ្យគ្រប់ `ngModel` Input ដើម្បីឱ្យ Angular អាចតាមដានវាបាន។

```typescript
// src/app/contact-form/contact-form.component.ts
import { Component } from '@angular/core';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-contact-form',
  standalone: true,
  imports: [FormsModule],
  template: `
    <!-- (ngSubmit) គ្រប់គ្រងការផ្ញើ Form ដោយមិន Reload ទំព័រ -->
    <form (ngSubmit)="submitForm()" #contactForm="ngForm">
      <div>
        <label>អ៊ីមែល៖</label>
        <input
          type="email"
          name="email"
          [(ngModel)]="email"
          required
        />
      </div>

      <div>
        <label>ប្រធានបទ៖</label>
        <select name="topic" [(ngModel)]="topic">
          <option value="support">ជំនួយ</option>
          <option value="feedback">មតិកែលម្អ</option>
        </select>
      </div>

      <button type="submit" [disabled]="contactForm.invalid">
        ផ្ញើសារ
      </button>
    </form>

    @if (submitted) {
      <p>អរគុណ! យើងបានទទួលសារអំពី {{ topic }} ពី {{ email }} ហើយ។</p>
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

## ឧទាហរណ៍ទី ៣៖ ការភ្ជាប់ Checkboxes និង Radio Buttons
`[(ngModel)]` ក៏ដំណើរការជាមួយ Checkboxes (`boolean`) និង Radio Buttons ផងដែរ។

```html
<label>
  <input type="checkbox" name="agree" [(ngModel)]="agreedToTerms" />
  ខ្ញុំយល់ព្រមតាមលក្ខខណ្ឌ
</label>

<p>ស្ថានភាព៖ {{ agreedToTerms ? 'បានយល់ព្រម' : 'កំពុងរង់ចាំ' }}</p>
```

---

## តារាងសង្ខេបរហ័ស

| មុខងារ | Syntax | កំណត់ចំណាំ |
| :--- | :--- | :--- |
| Import Module | `imports: [FormsModule]` | ត្រូវការសម្រាប់ `ngModel` |
| Two-way binding | `[(ngModel)]="prop"` | ធ្វើសមកាលកម្ម Input និងអថេរ TS |
| Form submit | `(ngSubmit)="onSave()"` | ការពារកុំឱ្យទំព័រ Reload |
| Form reference | `#myForm="ngForm"` | ផ្តល់ `.valid` និង `.invalid` |
| ឈ្មោះ Input | `name="username"` | ចាំបាច់នៅក្នុង `<form>` tags |

---

## កំហុសឆ្គងទូទៅ និងគន្លឹះ

> **គន្លឹះ៖** ប្រសិនបើអ្នកដាក់ `[(ngModel)]` នៅក្នុង `<form>` ដោយគ្មាន `name="..."` Attribute នោះ Angular នឹងបង្ហាញ Error ថា *"If ngModel is used within a form tag, either the name attribute must be set..."*។

> **គន្លឹះ៖** ចងចាំលំដាប់វង់ក្រចក៖ វង់ក្រចកជ្រុងនៅខាងក្រៅ វង់ក្រចកមូលនៅខាងក្នុង — `[(ngModel)]` មិនមែន `([ngModel])` ទេ។

---

## លំហាត់អនុវត្ត
1. បង្កើត `TipCalculatorComponent` ហើយ Import `FormsModule`។
2. បន្ថែម Numeric Inputs ចំនួន ២ ភ្ជាប់ជាមួយ `[(ngModel)]`៖ `billAmount` (លំនាំដើម `20`) និង `tipPercent` (លំនាំដើម `15`)។
3. បង្ហាញប្រាក់ Tip និងចំនួនសរុបភ្លាមៗនៅក្នុង Template (`billAmount * (tipPercent / 100)`)។
4. បន្ថែមប៊ូតុង `"កំណត់ឡើងវិញ"` ដែលត្រឡប់តម្លៃទាំងពីរទៅលំនាំដើមវិញ។
