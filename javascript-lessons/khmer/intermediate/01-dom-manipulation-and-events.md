# កម្រិតមធ្យម ០១: DOM Manipulation និង Events

## ពន្យល់ឱ្យងាយយល់
**DOM** (Document Object Model) គឺជាដើមឈើនៃធាតុ HTML នៅក្នុង Browser។ ជាមួយ JavaScript អ្នកអាច **ជ្រើសរើស** ធាតុ HTML ណាមួយ **កែប្រែ** អក្សរ ឬ CSS របស់វា និង **រង់ចាំ Events** (ដូចជាការចុចប៊ូតុង ឬការវាយអក្សរ) ដើម្បីធ្វើឱ្យវេបសាយមានអន្តរកម្ម!

---

## ឧទាហរណ៍កូដជាជំហានៗ

### ១. ការជ្រើសរើស និងកែប្រែធាតុ
ប្រើ `document.querySelector()` ដើម្បីចាប់យកធាតុដោយប្រើ CSS selector (`#id`, `.class`, ឬ `tag`)៖

```html
<h1 id="title">សូមស្វាគមន៍</h1>
<p class="status">ក្រៅបណ្តាញ</p>
```

```js
const title = document.querySelector("#title");
const statusText = document.querySelector(".status");

// ប្តូរអក្សរដោយសុវត្ថិភាពជាមួយ textContent
title.textContent = "សូមស្វាគមន៍ការត្រឡប់មកវិញ, សុខា!";

// បន្ថែម ឬបិទ/បើក CSS class
statusText.textContent = "លើបណ្តាញ";
statusText.classList.add("active");
```

### ២. ការរង់ចាំព្រឹត្តិការណ៍ចុច (`addEventListener`)
ដំណើរការកូដរាល់ពេលអ្នកប្រើចុចប៊ូតុង៖

```html
<button id="likeBtn">Likes: 0</button>
```

```js
const likeBtn = document.querySelector("#likeBtn");
let count = 0;

likeBtn.addEventListener("click", () => {
  count++;
  likeBtn.textContent = `Likes: ${count}`;
});
```

### ៣. ការគ្រប់គ្រង Form Submit
ទប់ស្កាត់កុំឱ្យទំព័រ Refresh ពេលចុច Submit ដោយប្រើ `event.preventDefault()`៖

```html
<form id="signupForm">
  <input type="text" id="username" placeholder="បញ្ចូលឈ្មោះ" />
  <button type="submit">ចូលរួម</button>
</form>
<p id="greeting"></p>
```

```js
const form = document.querySelector("#signupForm");
const input = document.querySelector("#username");
const greeting = document.querySelector("#greeting");

form.addEventListener("submit", (event) => {
  event.preventDefault(); // ការពារកុំឱ្យទំព័រ Reload!
  greeting.textContent = `សួស្តី, ${input.value}!`;
  input.value = "";       // សម្អាតប្រអប់ Input
});
```

---

## តារាងសង្ខេប៖ DOM និង Events

| Method / Property | មុខងារ | ឧទាហរណ៍ |
| :--- | :--- | :--- |
| `document.querySelector()` | ជ្រើសរើសធាតុដំបូងដែលត្រូវគ្នា | `document.querySelector(".btn")` |
| `document.querySelectorAll()` | ជ្រើសរើសគ្រប់ធាតុដែលត្រូវគ្នា | `document.querySelectorAll("li")` |
| `.textContent` | អាន/ប្តូរអក្សរធម្មតាដោយសុវត្ថិភាព | `el.textContent = "សួស្តី";` |
| `.classList.toggle()` | បន្ថែម Class បើគ្មាន, លុបបើមាន | `box.classList.toggle("dark")` |
| `.addEventListener()` | ដំណើរការ Function ពេលមាន Event | `btn.addEventListener("click", fn)` |
| `event.preventDefault()` | បញ្ឈប់សកម្មភាពលំនាំដើមរបស់ Browser | ប្រើក្នុង `submit` handler |

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **Tip:** គួរប្រើ `.textContent` ជាង `.innerHTML` ពេលបង្ហាញទិន្នន័យពីអ្នកប្រើប្រាស់ ព្រោះ `.innerHTML` អាចបង្កហានិភ័យសុវត្ថិភាព (XSS)។

> **Tip:** ដាក់ `<script src="app.js" defer></script>` ក្នុង `<head>` (មាន `defer`) ឬដាក់ `<script>` នៅខាងក្រោមបំផុតនៃ `<body>`។ បើមិនដូច្នោះ `querySelector` នឹងត្រឡប់ `null` ព្រោះ HTML មិនទាន់ផ្ទុករួច!

> **Tip:** ពិនិត្យ Selector ឱ្យត្រូវនឹង HTML (`#` សម្រាប់ ID, `.` សម្រាប់ Class)។ បើធាតុជា `null` ការហៅ `.addEventListener()` នឹង Error។

---

## លំហាត់អនុវត្ត
បង្កើតប៊ូតុង **ប្តូរ Theme (Theme Toggle)**៖
១. បង្កើតទំព័រ HTML ដែលមាន `<h1>`, `<p>`, និង `<button id="themeBtn">ប្តូរពណ៌</button>`។
២. ក្នុង CSS បង្កើត Class `.dark-mode` សម្រាប់ `body` ដែលមានផ្ទៃងងឹត (`#0f172a`) និងអក្សរភ្លឺ (`#f8fafc`)។
៣. ក្នុង JS ចាប់យក `#themeBtn` ហើយបន្ថែម `"click"` event listener។
៤. នៅក្នុង listener ដំណើរការ `document.body.classList.toggle("dark-mode")`។
