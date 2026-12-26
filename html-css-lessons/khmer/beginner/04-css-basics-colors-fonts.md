# កម្រិតដំបូង ០៤: មូលដ្ឋាន CSS (ពណ៌ និងពុម្ពអក្សរ)

## ពន្យល់ឱ្យងាយយល់
បើ HTML ជាគ្រោងឆ្អឹងនៃផ្ទះ **CSS** (Cascading Style Sheets) គឺជាថ្នាំលាប ភ្លើង និងការតុបតែង។ CSS គ្រប់គ្រងរូបរាងនៃ HTML៖ ពណ៌អក្សរ ពណ៌ផ្ទៃខាងក្រោយ ប្រភេទពុម្ពអក្សរ ទំហំអក្សរ និងគម្លាត។

---

## ឧទាហរណ៍កូដជាជំហានៗ

### ១. ការភ្ជាប់ឯកសារ CSS ទៅកាន់ HTML
វិធីល្អបំផុតគឺសរសេរ CSS ក្នុងឯកសារ `style.css` ដាច់ដោយឡែក ហើយភ្ជាប់វានៅក្នុង `<head>` នៃ HTML៖

```html
<!-- index.html -->
<!DOCTYPE html>
<html lang="km">
<head>
  <meta charset="UTF-8" />
  <title>ទំព័រមាន CSS</title>
  <!-- ភ្ជាប់ style.css មកកាន់ទំព័រ HTML នេះ -->
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <h1 class="title">សូមស្វាគមន៍មកកាន់ CSS</h1>
  <p id="intro">CSS ធ្វើឱ្យ HTML មើលទៅស្អាតជាងមុន។</p>
</body>
</html>
```

### ២. Selectors, ពណ៌ និងផ្ទៃខាងក្រោយ
នៅក្នុង `style.css` អ្នកជ្រើសរើសធាតុដោយប្រើ **Selector** (ឈ្មោះ Tag, `.class`, ឬ `#id`) ហើយសរសេរ `property: value;` ក្នុង `{ }`៖

```css
/* Tag selector៖ កំណត់លើគ្រប់ <p> ទាំងអស់ */
p {
  color: #333333;            /* ពណ៌ប្រផេះចាស់ (Hex code) */
  background-color: #f4f4f4; /* ផ្ទៃពណ៌ប្រផេះស្រាល */
}

/* Class selector (ផ្តើមដោយសញ្ញាចុច)៖ ប្រើឡើងវិញបានច្រើនដង */
.title {
  color: rgb(37, 99, 235);   /* ពណ៌ខៀវ (RGB) */
  background-color: #eff6ff;
}

/* ID selector (ផ្តើមដោយ #)៖ ប្រើសម្រាប់ធាតុតែមួយគត់ */
#intro {
  color: darkgreen;          /* ឈ្មោះពណ៌ផ្ទាល់ */
}
```

### ៣. ការតុបតែងពុម្ពអក្សរ និងអត្ថបទ
ធ្វើឱ្យអក្សរងាយអានដោយកំណត់ `font-family`, `font-size`, និង `line-height`៖

```css
body {
  /* Browser សាកល្បង Arial មុន បន្ទាប់មក Helvetica ឬ sans-serif */
  font-family: Arial, Helvetica, sans-serif;
  font-size: 16px;
  line-height: 1.6; /* គម្លាតរវាងបន្ទាត់ដើម្បីងាយអាន */
}

h1 {
  font-size: 32px;
  font-weight: bold;
  text-align: center;
  text-transform: uppercase; /* ប្តូរអក្សរឡាតាំងទៅជាអក្សរធំទាំងអស់ */
}
```

---

## តារាងសង្ខេប៖ CSS Selectors និង Properties

| គំនិត | ទម្រង់សរសេរ | មុខងារ |
| :--- | :--- | :--- |
| Tag Selector | `p { ... }` | កំណត់លើគ្រប់ `<p>` |
| Class Selector | `.card { ... }` | កំណត់លើធាតុដែលមាន `class="card"` |
| ID Selector | `#header { ... }` | កំណត់លើធាតុតែមួយដែលមាន `id="header"` |
| `color` | `color: #1e293b;` | កំណត់ពណ៌អក្សរ |
| `background-color` | `background-color: #fff;` | កំណត់ពណ៌ផ្ទៃខាងក្រោយ |
| `font-family` | `font-family: sans-serif;` | កំណត់ប្រភេទពុម្ពអក្សរ |
| `font-size` / `line-height` | `font-size: 18px;` | កំណត់ទំហំអក្សរ និងគម្លាតបន្ទាត់ |

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **Tip:** កុំភ្លេចសញ្ញាក្បៀសចំណុច `;` នៅចុងបន្ទាត់ CSS នីមួយៗ! បើភ្លេចមួយ Browser អាចមិនអានបន្ទាត់បន្ទាប់ទៀត។

> **Tip:** គួរប្រើ **`.class` selectors** ច្រើនជាង `#id` selectors សម្រាប់ការតុបតែង ព្រោះ Class អាចប្រើឡើងវិញលើធាតុច្រើនបាន។

> **Tip:** ត្រូវបញ្ចប់ `font-family` ដោយពុម្ពអក្សរទូទៅដូចជា `sans-serif` ឬ `serif` ជានិច្ច ក្រែងម៉ាស៊ីនអ្នកប្រើគ្មានពុម្ពអក្សរដំបូង។

---

## លំហាត់អនុវត្ត
បង្កើត `profile.html` និង `style.css` ក្នុង Folder តែមួយ៖
១. ភ្ជាប់ `style.css` ក្នុង `profile.html` ដោយប្រើ `<link rel="stylesheet" href="style.css" />`។
២. បន្ថែម `<h1>` ជាឈ្មោះរបស់អ្នក និង `<p class="bio">` ពិពណ៌នាអំពីខ្លួនអ្នក។
៣. ក្នុង `style.css` កំណត់ `body` មាន `background-color: #f8fafc` និង `font-family: Arial, sans-serif`។
៤. កំណត់ `h1` មាន `color: #0f172a`, `font-size: 36px`, និង `text-align: center`។
៥. កំណត់ `.bio` មាន `color: #475569`, `font-size: 18px`, និង `line-height: 1.6`។
