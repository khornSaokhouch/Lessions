# កម្រិតមធ្យម ០១: The CSS Box Model (Margin, Border និង Padding)

## ពន្យល់ឱ្យងាយយល់
នៅក្នុង CSS **គ្រប់ធាតុ HTML ទាំងអស់គឺជាប្រអប់ចតុកោណកែង**។ **Box Model** ពិពណ៌នាអំពីស្រទាប់ទាំង ៤ នៃប្រអប់នោះពីខាងក្នុងទៅខាងក្រៅ៖
១. **Content**: អក្សរ ឬរូបភាពខាងក្នុង។
២. **Padding**: ចន្លោះ *ខាងក្នុង* ប្រអប់ រវាង Content និង Border។
៣. **Border**: បន្ទាត់ស៊ុមជុំវិញ Padding និង Content។
៤. **Margin**: ចន្លោះ *ខាងក្រៅ* ប្រអប់ ដើម្បីរុញធាតុផ្សេងទៀតឱ្យនៅឆ្ងាយ។

---

## ឧទាហរណ៍កូដជាជំហានៗ

### ១. Padding ទល់នឹង Margin
`padding` បង្កើនចន្លោះខាងក្នុងប្រអប់ ចំណែក `margin` រុញប្រអប់ចេញពីធាតុជិតខាង៖

```css
.card {
  width: 300px;
  background-color: #ffffff;
  border: 2px solid #cbd5e1; /* កម្រាស់, ប្រភេទបន្ទាត់, ពណ៌ */

  padding: 20px;             /* ចន្លោះខាងក្នុងស៊ុម 20px */
  margin: 24px auto;         /* លើ/ក្រោម 24px, "auto" ដាក់នៅកណ្តាលទទឹង */
}
```

### ២. ការសរសេរកាត់ (Shorthand)
អ្នកអាចកំណត់ទាំង ៤ ជ្រុងក្នុងមួយបន្ទាត់ (តាមទ្រនិចនាឡិកា៖ លើ → ស្តាំ → ក្រោម → ឆ្វេង)៖

```css
.box {
  /* ១ តម្លៃ = ទាំង ៤ ជ្រុង */
  padding: 16px;

  /* ២ តម្លៃ = លើ/ក្រោម (10px), ឆ្វេង/ស្តាំ (20px) */
  margin: 10px 20px;

  /* ៤ តម្លៃ = លើ (10px), ស្តាំ (15px), ក្រោម (20px), ឆ្វេង (5px) */
  padding: 10px 15px 20px 5px;

  /* ធ្វើឱ្យជ្រុងមូល */
  border-radius: 12px;
}
```

### ៣. ហេតុអ្វី `box-sizing: border-box` សំខាន់?
តាមលំនាំដើម ការបន្ថែម `padding` និង `border` ធ្វើឱ្យប្រអប់ `300px` រីកធំជាង `300px`។ ការដាក់ `box-sizing: border-box` រក្សាទទឹងសរុបឱ្យនៅ `300px` ដដែល៖

```css
/* គួរដាក់នៅខាងលើបំផុតនៃឯកសារ CSS ជានិច្ច */
* {
  box-sizing: border-box;
}

.panel {
  width: 300px;
  padding: 20px;
  border: 5px solid #3b82f6;
  /* ជាមួយ border-box ទទឹងសរុបនៅតែ 300px ដដែល! */
}
```

---

## តារាងសង្ខេប៖ ស្រទាប់ទាំង ៤ នៃ Box Model

| ស្រទាប់ | ទីតាំង | ថ្លា (Transparent)? | Property ទូទៅ |
| :--- | :--- | :--- | :--- |
| **Content** | ខាងក្នុងបំផុត (អក្សរ/រូបភាព) | N/A | `width`, `height` |
| **Padding** | ខាងក្នុង Border ជុំវិញ Content | ទេ (បង្ហាញផ្ទៃខាងក្រោយ) | `padding: 16px;` |
| **Border** | ស៊ុមជុំវិញ Padding | ទេ (មានពណ៌ផ្ទាល់ខ្លួន) | `border: 1px solid #ccc;` |
| **Margin** | ខាងក្រៅ Border | បាទ/ចាស (ថ្លាជានិច្ច) | `margin: 16px;` |

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **Tip:** ត្រូវដាក់ `* { box-sizing: border-box; }` នៅខាងលើបំផុតនៃ CSS ជានិច្ច ដើម្បីការពារកុំឱ្យ Layout លើសទទឹងពេលបន្ថែម Padding ឬ Border។

> **Tip:** ដើម្បីដាក់ប្រអប់ដែលមាន `width` កំណត់ឱ្យនៅកណ្តាលទទឹង (ឧ. `.card { width: 400px; }`) សូមប្រើ `margin: 0 auto;`។

> **Tip:** Margin បញ្ឈររវាងធាតុ ២ ដែលនៅជាប់គ្នាអាច **ត្រួតលើគ្នា (Collapse)**—បើ Box A មាន `margin-bottom: 20px` និង Box B មាន `margin-top: 30px` គម្លាតរវាងវាគឺ `30px` មិនមែន `50px` ទេ។

---

## លំហាត់អនុវត្ត
បង្កើតប្រអប់ជូនដំណឹង (Notification Card) ដោយប្រើ HTML និង CSS៖
១. បង្កើត `<div class="alert">` ដែលមានចំណងជើង និងសារខ្លីមួយនៅខាងក្នុង។
២. បន្ថែម `* { box-sizing: border-box; }` នៅខាងលើបំផុតនៃ CSS។
៣. កំណត់ `.alert` មាន `width: 350px`, `padding: 20px`, `border: 2px solid #2563eb`, និង `border-radius: 10px`។
៤. ដាក់ប្រអប់នៅកណ្តាលទទឹងដោយប្រើ `margin: 40px auto;`។
៥. បើក Browser DevTools (ចុចស្តាំ → Inspect) ដើម្បីមើលដ្យាក្រាម Box Model របស់ `.alert`!
